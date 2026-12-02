# 05 · 业务核心 core

文件：`server/sghy_server/game/core.py`（约 6500 行）

`core.py` 是整个服务端的**业务编排中枢**：定义 opcode 常量、维护运行时
`PLAYER_DATA`、实现 `dispatch` 路由、组合各业务子系统、提供 GM 与在线推送。

## 1. 模块组成（按代码段落）

| 区段 | 内容 |
|---|---|
| 顶部导入 | `game_config`、`growth`、`lottery_config`、`collect_config`、`battle_validate`、`buy`、`mission`、`mail`、`ensign`、`economy`、`level_run`、`daily_token`、`challenge`、`mission_achieve`、`mission_periodic`、`proto_map` |
| 请求级缓存 | `_REQ_CACHE`、`req_cache_clear()`、`_req_cache_get/put` |
| 属性/战力入口 | `hero_attrs()`、`team_power()` |
| 存档加载 | `_DEFAULT_PLAYER_DATA`、`_init_all_heroes()`、`load_player_data()`、`save_player_data()`、`flush_now()`、`PLAYER_DATA` |
| 协议常量 | `OP_*`、`MAGIC=10008` |
| 字节级编解码 | `_varint`、`f_int`、`f_bytes`、`f_str`、`f_msg`、`_read_varint_field`、`_read_string_field` 等 |
| 角色/账号 | `apply_player_data`、`compute_character_brief`、`build_new_player_data`、改名 |
| 数据构造 | `build_character_data`、`build_hero_data`、`build_equip_data`、`build_enter_game`…（多数委托 `builders_pb`） |
| 武将养成 | `do_star_up`、`do_grade_up`、`do_awaken`、`do_advance_exp`、`do_change_hero_position` |
| 道具 | `add_item`、`item_count`、`migrate_card_items`、`do_use_gift`、`do_use_exp_item` |
| 装备 | `do_strengthen`、`do_grade_up_equip`、`do_star_up_equip`、`do_reform_equip`、`do_wear_equip`、`do_down_equip`、`do_decompose_equips`、`do_synthesize` |
| 缘分 | `fate_store`、`fate_bonuses_for`、`do_fasten_fate` |
| 抽卡 | `do_lottery`、`lottery_records_snapshot`、`_create_hero_instance`、`_create_equip_instance` |
| 图鉴 | `collect_snapshot`、`collect_progress`、`do_receive_collection_award` |
| 战斗 | `remember_battle_record`、`get_battle_record`、`_challenge_level_end` |
| GM | `gm_grant_item/equip/hero/flag_*`、`gm_set_*`、`gm_console_execute` |
| 推送 | `LIVE_SESSIONS`、`broadcast`、`push_hero_attr`、`push_mail`、`push_buy_prop_record` |
| 路由 | `dispatch()` |

## 2. 运行时数据模型：PLAYER_DATA

`core.PLAYER_DATA` 是一个嵌套 dict，启动时由 `SaveStore` 接管。

```python
{
  "player": {
    "name": str, "lv": int, "exp": int, "coin": int, "diamond": int,
    "ep": int, "vigour": int, "vip": int, "guide_index": int,
    "register_time": int, "ep_time": int,
    # 抽卡记录与图鉴挂在 player 下（随 player.extra_json 持久化）
    "lottery": {"101": {...}, ...},
    "collect": {"heroes": [...], "equips": [...], "awards": {...}},
    ...
  },
  "heroes": {
    "<实例id>": {
      "id", "type", "lv", "exp", "grade", "grade_exp", "awaken",
      "star", "position", "can_break",
      "name", "avatar", "avatar_type", "spine",
      "equips": [装备实例id...],
      "maxHP", "attack", "defence", "speed",
      "comboRate", "blockRate", "counterRate", "critRate", "critDamage",
      ...
    }
  },
  "equips": {
    "<实例id>": {
      "id", "type", "host"(穿戴者武将id,0=未穿),
      "strengthen", "grade", "grade_exp", "en_crit",
      "assist", "pending_assist", ...
    }
  },
  "items": { "<type>": count },          # 普通道具堆叠
  "item_cards": { "<uid>": type },        # 卡类实例（每张唯一 id）
  "item_card_seq": int,
  "fate": { "<fateId>": {...} },
  "levels": { "<levelId>": {"star","leftTimes","buyTimes"} },
  "level_records": { "<levelId>": {...} },
  # 业务顶层键（自动纳入 _top 持久化）：
  "activity", "mission_main", "mission_achieve", "mission_periodic",
  "mails", "mail_seq", "buy_props", "buy_prop_seq", "buy_power",
  "daily_token", "challenge", "sign",
  "flags", "flag_parts", "squad_flags", "warbook", "level_daily", ...
}
```

> `lottery` 与 `collect` 不是顶层键，而是 `PLAYER_DATA["player"]` 下的子键，
> 随 `player` 的 `extra_json` 自动持久化。

### 2.1 道具的两套存储

- **普通道具**：`items[type] = count`（按 type 堆叠）。
- **卡类道具**（武将卡/定缘卡，`ItemConfig.Unit=1`）：`item_cards[uid] = type`，
  每张一个唯一实例 id（从 `CARD_UID_BASE=9000000` 起）。
  - `add_item(type, count)` 对卡类逐张创建实例并广播 `401 NewItem`；
  - `resolve_item_type(uid)` 把实例 id 解析回卡 type；
  - `item_count(type)` = 堆叠数量 + 卡实例张数；
  - `migrate_card_items()` 启动时把旧存档的堆叠卡拆成实例、把非法实例并回/丢弃。

### 2.2 顶层键自动持久化

`repo.save()` 把 `player`/`heroes`/`items`/`equips`/`fate`/`levels`/
`level_records` 之外的顶层键统一收进 `player.extra_json["_top"]`，
`repo.load()` 再提升回顶层。因此新增业务顶层键**无需登记**迁移逻辑。

## 3. 请求级缓存与数值入口

### 3.1 请求级缓存

```python
_REQ_CACHE = {}

def req_cache_clear(): ...
def _req_cache_get(key): ...
def _req_cache_put(key, val): ...
```

- 边界：`dispatch()` 开头清空，`save_player_data()` 也清空。
- 目的：一次请求内大量重复计算（`EnterGame` 打包数百武将，每个都要
  `on_field_groups`/`squad_flag_bonuses`/`hero_attrs`）复用结果。
- 不跨请求复用，避免脏读。

### 3.2 武将属性 / 战力

| 函数 | 说明 |
|---|---|
| `hero_attrs(type_id, lv=1, grade=0, quality=None)` | 服务端统一属性入口，内部调 `growth.hero_attrs` 并叠加缘分/军旗加成 |
| `team_power(only_positioned=True, extra_bonuses=None, include_squad_flag=True)` | 队伍战力（可含军旗加成） |

客户端只负责显示，数值口径以服务端为准。

## 4. 字节级编解码（历史兼容）

虽然读写主路径已切 protobuf，`core.py` 仍保留手写 wire 编解码工具，
供旧 handler / 兜底使用：

| 函数 | 用途 |
|---|---|
| `_varint(n)` | 编码 varint |
| `_tag(field, wire)` | 编码 tag |
| `f_int/f_bytes/f_str/f_msg` | 构造字段 |
| `_read_varint(buf,pos)` | 读 varint |
| `_read_varint_field(buf,field)` | 读整数字段 |
| `_read_varint_fields(buf,field)` | 读 repeated 整数 |
| `_read_string_field(buf,field)` | 读 string 字段 |

> 新代码应优先用 `proto_map.req_*` 与 `builders_pb.build_*`。

## 5. 数据构造

`core` 暴露大量 `build_*`，多数直接委托 `builders_pb`，保证线上写路径统一：

| 函数 | 对应消息 |
|---|---|
| `build_login_ok(characters)` | `LoginOK` |
| `build_login_character_data()` | `LoginCharacterData` |
| `build_create_character_ok(info)` | `CreateCharacterOK` |
| `build_character_data()` / `update_character_body()` | `CharacterData` |
| `build_hero_data(...)` | `HeroData` |
| `build_equip_data(eq)` | `EquipData` |
| `build_item_data(...)` | `ItemData` |
| `build_formation_data(...)` | 阵法 |
| `build_battle_*` | 战斗编队/队伍/关卡 |
| `build_level_record_data(...)` | 关卡记录 |
| `build_award_spec` / `build_award_result` | 奖励展示 |
| `build_mission_data` / `build_mission_success` | 任务 |
| `build_mail_data` | 邮件 |
| `build_enter_game()` | `EnterGame` 大包 |

`build_enter_game()` 内部会先 `req_cache_clear()`，一次构建内共享计算。

### 5.1 角色摘要

`compute_character_brief(data, char_id)`：为 `LoginOK.characters` 提供
`LoginCharacterData`（id/name/lv/vip/power 等），需要载入该角色存档
计算战力。

## 6. 武将养成

| 函数 | 规则要点 |
|---|---|
| `do_advance_exp(hero)` | 一键提炼：消耗经验符升级 |
| `do_grade_up(hero, mats)` | 升阶：消耗材料，累加 `grade_exp`，每阶 100 点 |
| `do_awaken(hero, mat)` | 突破：提升等级上限（`+5`/次） |
| `do_star_up(hero, mat)` | 升星：满级 + 满阶 + 圣兽材料，换 type |
| `do_change_hero_position(hero_id, position)` | 上阵/下阵/换位 |
| `_refresh_hero_type(hero,new_type)` | 升星后刷新 type/属性/图鉴 |

核心公式在 `growth.py`（见 [07 · 游戏子系统](07-游戏子系统.md)）。

## 7. 装备系统

| 函数 | 说明 |
|---|---|
| `do_strengthen(equip_id, times)` | 强化，可能暴击突破等级上限 |
| `do_grade_up_equip(equip_id, mat_ids)` | 升阶（消耗同星装备） |
| `do_star_up_equip(equip_id, mat_ids)` | 升星（消耗同星装备） |
| `do_reform_equip(equip_id, slot, player_lv)` | 洗练副属性（消耗洗练石） |
| `do_save_reform` / `do_giveup_reform` | 保存/放弃洗练结果 |
| `do_wear_equip(equip_id, hero_id)` | 穿戴（更新 host 与 hero.equips） |
| `do_down_equip(equip_id)` | 卸下 |
| `do_decompose_equips(ids)` | 分解返还铜钱/洗练石 |
| `do_synthesize(frag_id, player_lv)` | 碎片合成装备 |
| `do_unlock_assistant(equip_id, slot, player_lv)` | 解锁副属性（300 元宝） |
| `equip_additions_for(hero)` | 汇总装备属性加成 |

## 8. 缘分

| 函数 | 说明 |
|---|---|
| `fate_store()` | `PLAYER_DATA["fate"]` |
| `fate_progress(fate_id)` | 当前进度 |
| `on_field_groups()` | 在上阵武将的分组集合（用于缘分激活判定） |
| `fate_bonuses_for(hero)` | 该武将可用的缘分加成 |
| `apply_fate_to_stats(stats, hero, extra)` | 把缘分加成叠到属性 |
| `do_fasten_fate(owner_hero, mat_id)` | 强化缘分（消耗替身卡） |
| `build_fate_info()` | `FateFastenInfo`（EnterGame.28） |

## 9. 招募 / 寻宝

协议：`5041` 记录、`5040` 抽卡。

| 函数 | 说明 |
|---|---|
| `do_lottery(record_id, use_item=False)` | 抽卡主流程：校验资源/冷却 → 掷取 → 创建实例 → 组包 |
| `lottery_records_snapshot()` | 10 条记录（101/102/103/104/129 + 201~205） |
| `lottery_discount_info()` / `gm_set_lottery_discount` | 十连折扣 |
| `builders_lottery_records()` | 记录回包 |
| `_create_hero_instance(hero_type)` | 创建武将实例 |
| `_create_equip_instance(equip_type)` | 创建装备实例 |

奖池解析在 `lottery_config.py`（`LotterySetConfig` + `AwardsConfig`）。

## 10. 图鉴 / 收集

| 函数 | 说明 |
|---|---|
| `_collect_store()` | `PLAYER_DATA["player"]["collect"]` |
| `collect_snapshot()` / `init_collection_records()` | 启动补种与登录下发 |
| `_record_hero_collect` / `_record_equip_collect` | 实时点亮并推送 560/565 |
| `collect_progress(type, sub_type)` | 分组进度（不同 type 数） |
| `do_receive_collection_award(type, sub_type, milestone)` | 领取里程碑奖励 |

分组：武将按 `Origin` 1~4，装备按 `Part` 1~4；里程碑来自
`CollectionAwardConfig`。失败仍回 `10115` + `5002`（客户端靠 10115 清请求态）。

## 11. 战斗结算与校验

### 11.1 战报

| 函数 | 说明 |
|---|---|
| `remember_battle_record(lid, record_msg, result, star, use_time)` | 保存最近战报（客户端「战报」按钮） |
| `get_battle_record(key)` | 按 battleID 取回（5070） |
| `_set_battle_in_progress(flag)` | 战斗进行中标记（重连回战斗） |
| `on_login_packet(reconnect)` | 登录时根据 reconnect/战斗标记决定回主界面或战斗 |

### 11.2 校验

`dispatch` 在 `5031 / 6008` 结算前调用 `battle_validate.validate_level_end`：

| 规则 | 判定 |
|---|---|
| `level_exists` | 关卡在 LevelSetConfig 有敌人配置 |
| `result_domain` | `result ∈ {0,1}` |
| `star_domain` | `star ∈ {0,1}`；失败不得报星 |
| `time_range` | 胜利用时 ∈ [1, 3600] 秒 |
| `damage_range` | 伤害 ∈ [敌血×0.3, 敌血×20 + 10万 + 服务端战力×20] |
| `lineup` | 上阵 ≤5 人且英雄属于本人；上报战力偏差 ≤50% |

拒绝时：回 `5002` 原因 + 零奖励 `LevelResult`（按失败处理）。

### 11.3 挑战副本

`_challenge_level_end(session, opcode, lid, result, star, tmsg)` 处理
圣兽岛/金银岛/阵营副本结算：扣次数、发奖、队伍经验、成就计数、定星、回包。

## 12. GM

| 函数 | 说明 |
|---|---|
| `gm_grant_item(item_id,count)` | 发道具 |
| `gm_grant_equip(type,count)` | 发装备 |
| `gm_grant_hero(type,count)` | 发武将（广播 404） |
| `gm_grant_flag_part/suit` | 发军旗部件/套装 |
| `gm_set_vip(vip)` | 设 VIP |
| `gm_set_resource(coin,diamond,lv,add_diamond)` | 改资源 |
| `gm_set_total_pay(value)` | 设本轮累计充值 |
| `gm_set_lottery_discount(percent,times)` | 抽卡折扣 |
| `gm_collect_fill(type,sub_type)` | 图鉴补满（测试） |
| `gm_console_execute(text)` | 游戏内命令台解析 |

## 13. 在线推送

| 函数 | 说明 |
|---|---|
| `LIVE_SESSIONS` | 在线会话集合 |
| `broadcast(opcode, body)` | 广播给全部在线 |
| `push_hero_attr(hero_id)` | 推 453 |
| `push_equip_host(session, eq)` | 推装备归属 |
| `push_item_count(session, item_id, count)` | 推 451 |
| `push_mail(mid)` | 推 300 |
| `push_buy_prop_record(rec, is_new)` | 推 590/591 |
| `push_lottery_activity(session)` | 推 5318 |
| `push_warbook(session)` | 推 5371 |
| `push_total_consume(session)` | 累计消费同步 |
| `push_game_error(session, code, msg)` | 推 5002 |

推送顺序有若干硬性要求（例如换头像必须先推 200 再回 107），
详见代码注释。

## 14. dispatch 路由结构

`dispatch(session, opcode, pb)` 是巨型 `if/elif` 链，按业务分组：

1. **前置**：缓存清理、周期任务 tick、typed 解析、战斗标记。
2. **挑战副本查询/扫荡**：5034/5037/5327/5329/6009。
3. **邮件**：5003/5004/5005/5006。
4. **改名/换头像**：104/105/107。
5. **选角**：10001 → 主线同步/月卡结算/推邮件/EnterGame。
6. **关卡**：5030/6007 开战扣体力；5031/6008 结算校验发奖；5032 扫荡；
   6004 买次数；5070 战报。
7. **编队**：20412/20413。
8. **军旗**：5346~5356、31204~31209、5371。
9. **武将养成**：5023/5024/5028/5027/5008。
10. **装备**：5012/5013/5014/5016/6021/6023/6024/6025-6027/20210/5020。
11. **活动**：5210 月卡、10003/10004 签到、31100 转盘、5311 活动组、
    5312/5313/5314/5322/5323/5324/5357 等。
12. **抽卡/图鉴**：5041/5040/10115。
13. **任务**：10100。
14. **经济**：10050/10051。
15. **GM**：8000。

每个分支的一般模式：

```python
elif opcode == OP_XXX:
    args = req_xxx(tmsg, pb, _read_varint_field)   # typed-first
    ok, reason, ... = do_xxx(args)
    if not ok:
        session.send(5002, f_int(1, 0) + f_str(2, reason))
        return
    save_player_data(PLAYER_DATA)                  # 标记脏 → 防抖落库
    session.send(OP_XXX, build_xxx(...))           # 回包
```

## 15. 存档写点与落库挂钩

`core` 中约 29 处业务写点调用 `save_player_data(PLAYER_DATA)`：

- 启动时该函数写 JSON 文件；
- `__main__` 接管后替换为 `store.mark_dirty()`，只标记脏 + 防抖落库；
- `flush_now()` 替换为 `store.flush_soon()`，用于充值/邮件/装备养成等
  不能丢的操作。

因此业务代码无需感知 SQLite 的存在。

## 16. 关键常量

| 常量 | 值 | 说明 |
|---|---|---|
| `MAGIC` | 10008 | 请求帧 magic |
| `CHAR_ID` | 1001 | 旧档角色 id |
| `CARD_UID_BASE` | 9000000 | 卡实例 id 起点 |
| `UNLOCK_ASSIST_COST` | 300 | 解锁副属性元宝 |
| `TICK_SECONDS` | 10 | 后台巡检间隔（`__main__`） |
| `FATE_COIN_COST` | 按星级 | 强化缘分铜币消耗 |
