# HYSG 服务端 Code Wiki

本目录是对 **HYSG（三国的后裔 / youguTV）自建服务端** 的结构化代码文档。
面向需要接手、排障或扩展该服务端的工程师，内容覆盖：整体架构、模块职责、
关键类与函数、依赖关系、运行与部署方式。

> 本仓库只包含**后端代码、Docker 构建与 CI/CD 配置**；客户端资源、编辑用 Excel、
> 完整配置管线在主仓库 `t1longlive/hysg`。

## 阅读顺序

| # | 文档 | 内容 |
|---|---|---|
| 01 | [项目概览](01-项目概览.md) | 项目定位、技术栈、能力边界、仓库结构 |
| 02 | [整体架构](02-整体架构.md) | 分层架构、启动流程、会话生命周期、并发模型、关键设计决策 |
| 03 | [网络与协议](03-网络与协议.md) | TCP 帧格式、登录首包、opcode 总表、HTTP 接口、protobuf 双路解析 |
| 04 | [会话与账号](04-会话与账号.md) | `GameSession`、登录鉴权、多角色、切档、建号、注销、重连 |
| 05 | [业务核心 core](05-业务核心-core.md) | `dispatch` 路由中枢、请求读取助手、数据构造、GM、推送 |
| 06 | [数据持久化](06-数据持久化.md) | ORM 模型、仓储 diff 落库、`SaveStore` 防抖刷库、迁移 |
| 07 | [游戏子系统](07-游戏子系统.md) | 成长/装备/缘分/抽卡/图鉴/关卡/挑战/军旗/任务/活动/邮件/月卡/经济 |
| 08 | [配置系统](08-配置系统.md) | Lua 配置解析、`game_config`、`activities.json`、缓存与热重载 |
| 09 | [部署与运维](09-部署与运维.md) | 本地运行、Docker Compose、环境变量、CI/CD、存档与日志 |
| 10 | [测试与工具](10-测试与工具.md) | `tools/` 回归脚本分类、黄金测试、端到端测试策略 |
| 11 | [依赖关系与调用链](11-依赖关系与调用链.md) | 模块依赖图、关键调用链、扩展新功能的位置指引 |

## 30 秒速览

```
客户端 (quick-cocos2d-x 2.2.6 + Lua，零改动)
        │
        ├── HTTP :8000   serverlist / 公告 / 热更新 / 邮件台 / GM
        └── TCP  :2724   游戏协议（小端长度帧 + protobuf）
                        │
              ┌─────────▼─────────┐
              │  net/ (aiohttp +  │
              │  asyncio TCP)     │
              └─────────┬─────────┘
                        │
              ┌─────────▼─────────┐
              │ game/session.py   │ 登录首包、鉴权、建号/选角、帧泵
              └─────────┬─────────┘
                        │ dispatch(session, opcode, pb)
              ┌─────────▼─────────┐
              │ game/core.py      │ opcode 路由 + 业务编排 + GM + 推送
              └─────────┬─────────┘
         ┌──────────────┼───────────────────┐
         ▼              ▼                   ▼
   game/* 子系统    builders_pb/proto_map   data/ (SQLite 持久化)
```

## 关键事实

- **入口**：`python -m sghy_server`（Python 3.13，asyncio 单进程）。
- **端口**：TCP `2724`（游戏）、HTTP `8000`（网关）。
- **协议**：客户端→服务端请求帧 `[4B 10008][4B len][4B opCode][4B protoIndex][pb]`；
  服务端→客户端响应帧 `[4B len][4B opCode][pb]`；登录首包是裸 `Base64(JSON+"\n")`。
- **存档**：SQLite（`server/data/sghy.db`，可配置），SQLAlchemy 2.0 async；
  首次空库从 `env/player_data.json` 一次性迁移，之后数据库是唯一真相。
- **写策略**：业务侧 `mark_dirty()` → 默认 0.5s 防抖 → 单事务 diff upsert；
  关键操作走 `flush_now()` / `store.flush_soon()` 立即落库。
- **配置**：服务端直接解析 Lua 配置表（`SGHY_CONFIG_DIR`，默认 `env/_work/rt_all`）；
  `server/sghy_server/config/activities.json` 是运营活动配置。
- **回包构造**：`builders_pb.py` 用 protoc 生成类构造；`legacy_builders.py`
  保留字节级快照作黄金测试对照。

## 代码地图（顶层）

```
server/
├── Dockerfile                 运行镜像
├── docker-entrypoint.sh       首次启动从 /seed-db 导入 SQLite
├── requirements.txt           运行依赖
├── proto/ps_protobuf.proto    协议定义
├── sghy_server/
│   ├── __main__.py            启动入口（存档 → 账号 → 预热 → HTTP → TCP）
│   ├── settings.py            端口/路径/环境变量
│   ├── net/                   framing / tcp_server / http_gateway
│   ├── game/                  session / core / builders_pb / 各业务子系统
│   ├── data/                  models / db / repo / store
│   ├── proto/                 ps_protobuf_pb2.py（生成代码）
│   ├── config/                activities.json + legacy_json 兜底配置
│   └── web/mail_admin.html    发信台页面
└── tools/                     回归测试与运维脚本
```
