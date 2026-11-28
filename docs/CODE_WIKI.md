# 修仙插件 Code Wiki（单文件合并版）

> 本文件由 docs/ 目录下 01~10 章节自动合并生成，便于单文件分发与检索。


<!-- ============ README.md ============ -->

# 修仙插件 Code Wiki

> **astrbot_plugin_xiuxian_promax** 是一套为 [AstrBot](https://github.com/AstrBotDevs/AstrBot) 设计的**文字修仙放置游戏插件**，玩家可在聊天群中体验从凡人到飞升的完整仙途。

- **当前版本**：`v3.55.1`（数据库 Schema `v29`）
- **代码规模**：约 4.3 万行 Python，145 个源码文件
- **功能规模**：272 条指令 · 87 个玩法管理器 · 31 个指令处理器 · 25+ 玩法系统 · 227 项自动化测试
- **许可证**：AGPL-3.0

---

## 📚 文档导航

| 章节 | 内容 | 文件 |
|:---|:---|:---|
| 01 | 项目总览与整体架构、分层设计、数据流、目录结构、依赖关系 | [01-项目总览与架构.md](./01-项目总览与架构.md) |
| 02 | 数据层与并发模型（DataBase / DatabaseExtended / Migration / 写门闸） | [02-数据层与并发模型.md](./02-数据层与并发模型.md) |
| 03 | 核心业务层 core（突破 / 修炼 / 装备 / 丹药 / 商店 / 储物戒） | [03-核心业务层-core.md](./03-核心业务层-core.md) |
| 04 | 数据模型与配置（models / models_extended / config_manager / JSON） | [04-数据模型与配置.md](./04-数据模型与配置.md) |
| 05 | 指令处理器层 handlers（31 个 Handler） | [05-指令处理器层-handlers.md](./05-指令处理器层-handlers.md) |
| 06 | 玩法管理器层 managers（87 个 Manager） | [06-玩法管理器层-managers.md](./06-玩法管理器层-managers.md) |
| 07 | 工具 / 测试 / 脚本（utils / tests / scripts） | [07-工具测试脚本.md](./07-工具测试脚本.md) |
| 08 | 运行与开发指南（安装 / 配置 / 扩展 / 测试） | [08-运行与开发指南.md](./08-运行与开发指南.md) |
| 09 | 关键函数与算法详解（战斗 / 修炼 / 突破 / 原子原语 / 写门闸） | [09-关键函数与算法详解.md](./09-关键函数与算法详解.md) |
| 10 | 核心业务流程时序（突破 / 闭关 / 决斗 / 银行 / 原子闭环） | [10-核心业务流程时序.md](./10-核心业务流程时序.md) |

---

## 🧭 快速定位（按需求）

| 你想了解… | 去看… |
|:---|:---|
| 整个项目是怎么分层的 | [01-项目总览与架构.md](./01-项目总览与架构.md) |
| 指令是如何被注册和路由的 | [01](./01-项目总览与架构.md) + [05](./05-指令处理器层-handlers.md) |
| 数据库表结构 / 迁移机制 | [02-数据层与并发模型.md](./02-数据层与并发模型.md) |
| 并发安全 / 防双花 / 原子原语 | [02-数据层与并发模型.md](./02-数据层与并发模型.md) |
| 战斗公式 / 修炼倍率 / 突破成功率的精确算法 | [09-关键函数与算法详解.md](./09-关键函数与算法详解.md) |
| 突破 / 天劫 / 修炼倍率怎么算 | [03-核心业务层-core.md](./03-核心业务层-core.md) |
| 玩家有哪些字段、配置在哪 | [04-数据模型与配置.md](./04-数据模型与配置.md) |
| 某个玩法（镇妖塔/宗门/灵兽…）在哪实现 | [06-玩法管理器层-managers.md](./06-玩法管理器层-managers.md) |
| 如何启动 / 跑测试 / 加新指令 | [08-运行与开发指南.md](./08-运行与开发指南.md) |

<!-- ============ 01-项目总览与架构.md ============ -->

# 01 · 项目总览与架构

## 1. 项目定位

这是一个运行在 AstrBot 聊天机器人框架上的**放置类文字修仙游戏插件**。玩家在群聊中通过指令（如 `/我要修仙`、`/闭关`、`/突破`）创建角色、挂机修炼、突破境界、炼丹炼器、加入宗门、参与全服事件，最终飞升轮回。

灵感源自《想不想修真》《一念逍遥》等放置修仙游戏，并结合群聊社交场景重构了各系统的交互方式。

## 2. 技术栈与外部依赖

| 依赖 | 版本 | 用途 |
|:---|:---|:---|
| Python | 3.10+ | 运行语言 |
| AstrBot | 3.4+ | 宿主聊天机器人框架 |
| `aiosqlite` | ≥0.19.0 | 异步 SQLite 驱动 |
| `Pillow` | ≥9.0.0 | 图片卡片渲染 |

> 完整依赖见 [`requirements.txt`](../requirements.txt)。

## 3. 分层架构

项目采用清晰的**四层架构**，从上到下依次为：指令入口层 → 处理器层 → 管理器/业务层 → 数据层。

```
┌─────────────────────────────────────────────────────────────┐
│                     main.py  (XiuXianPlugin)                │
│   指令注册入口：272 个 handle_* 方法 + 定时任务调度 + 插件生命周期   │
├─────────────────────────────────────────────────────────────┤
│                    handlers/  (31 个 Handler)               │
│   指令处理层：解析参数 → 守卫校验(@player_required) → 委托 Manager   │
├─────────────────────────────────────────────────────────────┤
│        core/ (6)  +  managers/ (87)   —— 业务逻辑层           │
│   core：突破/修炼/装备/丹药/商店/储物戒（基础数值演算）            │
│   managers：87 个玩法系统（战斗/宗门/经济/探索/世界事件…）          │
├─────────────────────────────────────────────────────────────┤
│   config_manager.py + models.py  —— 配置与模型层             │
│   加载 config/*.json；定义 Player/Item/Sect 等 dataclass       │
├─────────────────────────────────────────────────────────────┤
│                    data/  —— 数据访问层                      │
│   DataBase(基础CRUD) → DatabaseExtended(扩展CRUD+原子原语)     │
│   MigrationManager(v29 建表/迁移)   +   SQLite (WAL 模式)      │
└─────────────────────────────────────────────────────────────┘
```

### 各层职责速览

| 层 | 目录/文件 | 职责 |
|:---|:---|:---|
| 指令入口 | `main.py` | 插件主类 `XiuXianPlugin(Star)`，注册全部指令、装配 Handler/Manager、启动后台定时任务 |
| 指令处理 | `handlers/` | 每个 Handler 对应一类业务，方法以 `handle_*` 命名，负责参数解析与结果渲染 |
| 业务逻辑 | `core/` + `managers/` | `core` 承载基础数值系统，`managers` 承载各玩法系统 |
| 配置模型 | `config_manager.py` + `models.py` + `models_extended.py` | 加载/标注配置，定义数据结构 |
| 数据访问 | `data/` | 数据库连接、CRUD、迁移、并发原子原语 |

## 4. 核心类关系（依赖注入）

`main.py` 的 `XiuXianPlugin.__init__` 是**依赖装配中心**：它创建 `DataBase`、`ConfigManager`，然后依次实例化所有 Handler 与 Manager，并互相注入依赖。

```
XiuXianPlugin
├── ConfigManager(base_dir)            # 加载 config/*.json
├── DataBase(db_path)                   # SQLite 连接（写门闸代理）
│   └── DatabaseExtended(conn)          # 扩展 CRUD + 原子原语
├── 基础处理器
│   ├── PlayerHandler(db, config, config_manager)
│   ├── EquipmentHandler(db, config_manager)
│   ├── BreakthroughHandler(db, config_manager, config)
│   ├── PillHandler(db, config_manager) → PillManager
│   ├── ShopHandler(db, config, config_manager) → ShopManager
│   └── StorageRingHandler(db, config_manager)
├── 管理器（部分示例）
│   ├── CombatManager()                  # 无 db，纯计算
│   ├── SectManager(db, config_manager)
│   ├── RiftManager(db, config_manager, storage_ring_mgr)
│   ├── RankingManager(db, combat_mgr, config_manager)
│   └── …（共 87 个，详见 06 章）
└── 后台任务（asyncio.Task）
    ├── _schedule_boss_spawn / loan_check / demon_check / spirit_eye_spawn
    ├── _schedule_bounty_check / tide_check / restock / lichao
    └── terminate() 时统一 cancel + gather + close
```

## 5. 一次指令的完整数据流（以 `/闭关` 为例）

```
用户发送 "/闭关"
  │
  ▼
AstrBot 事件 → XiuXianPlugin.handle_start_cultivation(event)
  │
  ▼
player_handler.handle_start_cultivation(player, event)
  │  @player_required 装饰器已注入 player，并完成
  │  「存在→未封禁→未逾期→状态空闲」四层守卫
  ▼
PlayerHandler 调用 CultivationManager.calculate_cultivation_exp(...)
  │  整合灵根倍率 / 心法 / 丹药 / 仙缘 / 品阶加成
  ▼
DataBase.ext.set_user_busy(...) 写入 user_cd 表（状态=闭关中）
  ▼
返回文本 → send_text_card() 可选渲染为图片卡片
```

## 6. 目录结构

```
astrbot_plugin_xiuxian_promax/
├── main.py                    # 插件主类：指令注册 + 装配 + 定时任务 (4605 行)
├── config_manager.py          # 配置加载器 (166 行)
├── models.py                  # 核心数据模型 Player/Item (243 行)
├── models_extended.py         # 扩展模型 Sect/Boss/Rift 等 (185 行)
├── metadata.yaml              # 插件元信息（名称/版本/作者）
├── requirements.txt           # Python 依赖
├── core/                      # 核心业务层 (7 文件)
│   ├── breakthrough_manager.py  # 突破/天劫/贷款
│   ├── cultivation_manager.py   # 修炼/灵根/倍率
│   ├── equipment_manager.py     # 装备穿脱/五行/套装
│   ├── pill_manager.py          # 丹药使用/背包/图鉴
│   ├── shop_manager.py          # 商店三阁/上货
│   └── storage_ring_manager.py  # 储物戒容量/附魔
├── data/                      # 数据层 (5 文件)
│   ├── data_manager.py          # DataBase 基础 CRUD + 写门闸
│   ├── database_extended.py     # DatabaseExtended 扩展 CRUD + 原子原语
│   ├── migration.py             # 建表/迁移 v1→v29
│   └── default_configs.py       # 内置默认配置
├── handlers/                  # 指令处理器 (35 文件, 31 Handler)
├── managers/                  # 玩法管理器 (88 文件, 87 Manager)
├── utils/                     # 工具 (config_loader / image_generator)
├── config/                    # 游戏数值 JSON (17 文件)
├── resources/                 # 图片资源（字体 + 背景图）
├── tests/                     # 测试套件 (11 文件)
└── scripts/                   # 开发脚本 (语法检查/图生成/最终体检)
```

## 7. 依赖关系总览

| 依赖方向 | 说明 |
|:---|:---|
| `main.py` → `handlers/*` + `managers/*` + `core/*` + `data/*` | 主类装配一切 |
| `handlers/*` → `managers/*` / `core/*` | Handler 委托 Manager 执行业务 |
| `handlers/utils.py` → `models` + `data` | `@player_required` 守卫 |
| `managers/*` → `data.DataBase` + `core.StorageRingManager` | 管理器读写库 + 操作背包 |
| `core/*` → `data.DataBase` + `config_manager` | 核心层读写库 + 读配置 |
| `data/*` → `models` + `models_extended` | 数据层映射 dataclass |
| `config_manager.py` → `data.default_configs` | 配置缺省值（注意循环导入已在 migration.py 中打破） |

**关键设计约定**：
- **Handler 一对一绑定 Manager**：构造参数即注入点，`player_handler`/`shop_handler` 等少数 Handler 因逻辑独立只依赖 `db` + `ConfigManager`。
- **`CombatManager` 是纯计算类**（无 db），供 `RankingManager`、`EscortManager` 等复用战斗公式。
- **`StorageRingManager`（core 层）被大量 Manager 注入**，作为统一物品背包操作入口。

## 8. 指令体系概览

272 条指令按功能域分组（详见 [05 章](./05-指令处理器层-handlers.md) 与项目 README）：

| 功能域 | 示例指令 |
|:---|:---|
| 基础角色 | `/我要修仙` `/闭关` `/出关` `/突破` `/签到` `/我的信息` |
| 战斗竞技 | `/决斗` `/心魔挑战` `/天梯` `/除妖` `/镇妖塔` `/世界Boss` |
| 炼丹炼器 | `/炼丹` `/强化` `/洗练` `/储物戒` `/丹药图鉴` |
| 经济交易 | `/银行` `/坊市` `/拍卖行` `/天道盘` `/红包` `/云游商人` |
| 宗门社交 | `/创建宗门` `/双修` `/结契` `/拜师` `/传功` |
| 飞升长线 | `/飞升` `/轮回天赋` `/称号` `/洗髓灵根` `/悬赏行会` |
| 天道事件 | `/仙界日历` `/仙界黄历` `/魔潮` `/灵潮` `/巢穴` `/斗法台` |
| 管理员 | `/仙界管理` `/开启魔潮` `/开启天魔入侵` |

<!-- ============ 02-数据层与并发模型.md ============ -->

# 02 · 数据层与并发模型

数据层位于 `data/` 目录，是插件的持久化与并发安全核心，采用 **SQLite (WAL 模式) + 单共享连接 + 原子原语** 的架构。

```
data/
├── __init__.py          # 导出 DataBase、MigrationManager
├── data_manager.py      # DataBase：基础 CRUD + 写门闸 (739 行)
├── database_extended.py # DatabaseExtended：扩展 CRUD + 原子原语 (1085 行)
├── migration.py         # MigrationManager：建表/迁移 v1→v29 (1008 行)
└── default_configs.py   # 内置默认配置（宗门/Boss/秘境/炼丹）
```

---

## 1. DataBase —— 基础数据访问类

定义于 `data/data_manager.py`，是玩家、商店数据的核心 CRUD 入口。

| 方法 | 职责 |
|:---|:---|
| `connect()` | 建立 `aiosqlite` 连接，设置 WAL / busy_timeout / synchronous，并包上**写门闸代理** |
| `close()` / `reconnect()` | 关闭 / 重连 |
| `ensure_connection()` | 探活 `SELECT 1`，失效自动重连 |
| `ensure_performance_indexes()` | 迁移后创建高频查询索引 |
| `create_player(player)` / `get_player_by_id` / `get_player_by_name` | 玩家创建与查询 |
| `update_player(player)` | 全字段更新（旧式，易并发覆盖，已逐步被增量方法替代） |
| `update_player_fields(user_id, **fields)` | **增量字段更新**（只更新指定列，避免覆盖并发修改） |
| `add_player_gold(user_id, ±n)` | 原子增减灵石（`MAX(0, gold+?)` 钳 0） |
| `add_player_exp(user_id, ±n)` | 原子增减修为 |
| `deduct_player_gold_if(user_id, amount)` | 条件原子扣款（仅当余额足够） |
| `spend_player_gold_for_fields(...)` | 条件扣款 + 写字段（单语句原子） |
| `delete_player_cascade(user_id)` | 级联删除玩家及全部关联数据 |
| `get_all_players` / `get_all_player_ids` | 全量/轻量查询（全服发奖用） |
| `get_shop_data` / `update_shop_data` / `decrement_shop_item_stock` / `increment_shop_item_stock` | 商店数据与库存原子扣减/回滚 |

> **重点**：`begin_immediate()` 是全项目唯一的事务开启入口，内部已接入写门闸（见 §4）。

---

## 2. DatabaseExtended —— 扩展数据访问类

定义于 `data/database_extended.py`，承载宗门、Boss、秘境、银行、悬赏、赠予、日常任务等**新系统 CRUD**，以及**并发原子原语**。

### 2.1 各业务域 CRUD

| 业务域 | 关键方法 |
|:---|:---|
| 宗门 | `create_sect` / `get_sect_by_id` / `get_sect_by_owner` / `update_sect` / `donate_to_sect` / `update_sect_materials` / `get_sect_members` |
| Buff | `create_buff_info` / `get_buff_info` / `update_buff_info` / `update_user_main_buff` / `update_user_sec_buff` |
| Boss | `create_boss` / `get_active_boss` / `get_boss_by_id` / `update_boss` / `defeat_boss` |
| 秘境 | `create_rift` / `get_rift_by_id` / `get_all_rifts` |
| 传承 | `create_impart_info` / `get_impart_info` / `update_impart_info` |
| 用户 CD | `create_user_cd` / `get_user_cd` / `set_user_busy` / `set_user_free` / `claim_user_free_if_type` |
| 银行 | `get_bank_account` / `update_bank_account` / `get_active_loan` / `create_loan` / `close_loan` / `mark_loan_overdue` / `get_overdue_loans` / `add_bank_transaction` / `get_bank_transactions` / `get_deposit_ranking` |
| 悬赏 | `ensure_bounty_tables` / `get_active_bounty` / `create_bounty` / `update_bounty_progress` / `complete_bounty` / `cancel_bounty` |
| 系统配置 | `get_system_config` / `set_system_config` / `delete_system_config` |
| 赠予 | `create_pending_gift` / `get_pending_gift` / `delete_pending_gift` / `cleanup_expired_gifts` |
| 日常任务 | `get_user_active_tasks` / `create_daily_task` / `add_task_progress` / `complete_daily_task` |

### 2.2 玩家扩展字段更新

`update_player_hp_mp`、`update_player_sect_info`、`update_player_sect_contribution`、`increment_sect_task_count`、`reset_sect_tasks`、`reset_sect_elixir_get` 等。

---

## 3. 原子原语（并发安全核心）

位于 `DatabaseExtended`，动机是「读快照 → 内存改 → 整体覆写」模式跨 `await` 边界存在并发窗口，因此将「检查 + 登记」压缩为单条 SQL：

| 原语 | 签名 | 语义 |
|:---|:---|:---|
| CAS | `syscfg_cas(key, new, expect_old)` | 比较并交换；`expect_old=None` 表示抢占语义 |
| 数值增减 | `syscfg_adjust_number(key, Δ)` | 原子数值增减，返回新值 |
| 条件扣减 | `syscfg_spend(key, amount)` | 仅当当前值 ≥ amount 时扣减成功 |
| 限次认领 | `syscfg_claim_slot(key, limit)` | 计数 +1，仅当计数 < limit 时成功 |
| 读数值 | `syscfg_get_number(key)` | 异常/缺失/非数字返回 0 |
| 清理日键 | `purge_dated_config_keys(days)` | 清理 `_YYYYMMDD` 后缀的过期键 |

**设计原则**：`检查 → CAS 抢占 → 条件扣款 → 发奖`，任一步失败即原子退款回滚，不产生半状态。

---

## 4. 写门闸（Write Gate）—— v3.52.9 架构级加固

> 问题背景：全项目共用一条 `aiosqlite` 连接（`isolation_level=None` 真 autocommit）。协程 A 开启显式事务期间，协程 B 的普通写语句会落入同一连接的打开事务——随 A 提交/回滚，B 的语义被「裹挟」，回滚可吞掉 B 已承诺的扣款。

`data_manager.py` 中实现了三个协作类：

| 类 | 职责 |
|:---|:---|
| `_WriteGate` | 门闸状态：`asyncio.Lock` + 事务持有者协程标记 `_owner` |
| `_GateOp` | 门闸感知的 awaitable，延迟创建底层操作，同时支持 `await` 与 `async with` 两种消费 |
| `_ConnProxy` | 连接代理，拦截 `execute/commit/rollback`，其余属性透传 |

**拦截规则**：
- `BEGIN*` → 获取门闸锁并标记持有者（事务开启）
- `COMMIT/ROLLBACK` → 持有者提交后释放锁（事务结束）
- 其他语句 → 持有者直通；非持有者先排队获取锁再执行（绝不落入他人事务窗口）
- 等待上限 **15 秒**，超时快速失败，防长事务泄漏演变为全局挂死。

---

## 5. 数据库迁移（MigrationManager）

定义于 `data/migration.py`，采用**装饰器注册 + 版本递增**机制。

| 元素 | 说明 |
|:---|:---|
| `LATEST_DB_VERSION = 29` | 当前 Schema 版本（v29: NPC 道侣 + 师徒系统） |
| `@migration(version)` | 装饰器，将迁移函数注册进 `MIGRATION_TASKS` 字典 |
| `MigrationManager.migrate()` | 检测 `db_info` 表；全新安装走 `_create_all_tables_v2`，旧库按版本逐级升级 |
| `_add_column_if_missing()` | 幂等加列（全新建表已含最新列时不报错） |
| `_ensure_latest_columns()` | **终极兜底**：无论哪条路径，确保 v27–v29 新增列/表全部存在 |

**迁移历史摘要**（`v1 → v29`）：

| 版本 | 主题 |
|:---|:---|
| v1–v4 | 玩家基础 / 属性系统 / 闭关 / 签到 |
| v5–v7 | 装备 / 丹药 / 丹药扩展 |
| v8–v11 | 商店 / 体修 / 清理废弃字段 / 储物戒 |
| v12–v15 | 完整修仙系统（宗门/Boss/秘境/战斗）/ 道号限次 / 银行悬赏 / 秘境数据 |
| v16–v20 | 洞天/灵田/双修/灵眼 / 赠予 / 贷款 / 银行修复 / CD 扩展 |
| v21–v24 | 日常任务/世界Boss / 护府令 / 飞升转生 / 灵兽 |
| v25–v29 | 称号 / 坊市 / 灵田肥力 / 功德生活职业装修建筑 / NPC道侣师徒 |

### 核心数据表

| 表 | 用途 |
|:---|:---|
| `players` | 玩家主表（约 55 列，含大量 JSON 字符串列） |
| `sects` | 宗门 |
| `buff_info` | 功法 Buff |
| `boss` / `world_boss` / `world_boss_damage` | 普通 Boss / 世界 Boss / 伤害统计 |
| `rifts` | 秘境 |
| `impart_info` | 传承 |
| `user_cd` | 用户状态/CD |
| `shop` | 商店货架 |
| `pending_gifts` | 赠予请求 |
| `bank_accounts` / `bank_loans` / `bank_transactions` | 银行三表 |
| `bounty_tasks` | 悬赏任务 |
| `daily_tasks` | 日常任务 |
| `blessed_lands` / `spirit_farms` / `spirit_eyes` | 洞天 / 灵田 / 灵眼 |
| `dual_cultivation` / `dual_cultivation_requests` | 双修 |
| `combat_cooldowns` | 战斗冷却 |
| `player_pets` | 灵兽 |
| `auction_items` | 坊市拍卖 |
| `npc_partners` / `master_relations` | NPC 道侣 / 师徒 |
| `system_config` | 键值系统配置（原子原语依赖） |

---

## 6. 数据访问约定

- **JSON 字符串列**：`techniques`、`pills_inventory`、`storage_ring_items`、`permanent_bonus`、`active_pill_effects` 等以 JSON 文本存储，通过 `Player` dataclass 的 getter/setter 序列化。
- **行→模型**：`row_to_model(cls, row)`（在 `models_extended.py`）过滤表中存在但模型没有的列，避免迁移提前加列导致 `TypeError`。
- **事务内调用**：多个方法提供 `commit=False` / `external_transaction=True` 参数，避免在外层事务中提前 `commit` 击穿事务（典型：`set_system_config(commit=False)`、`create_pending_gift(commit=False)`、`decrement_shop_item_stock(external_transaction=True)`）。

<!-- ============ 03-核心业务层-core.md ============ -->

# 03 · 核心业务层（core）

`core/` 承载**基础数值系统**（突破 / 修炼 / 装备 / 丹药 / 商店 / 储物戒），是插件最底层、被 `handlers` 与大量 `managers` 复用的业务演算模块。

```
core/
├── __init__.py              # 导出 6 个 Manager
├── breakthrough_manager.py  # BreakthroughManager 突破/天劫/贷款 (690 行)
├── cultivation_manager.py   # CultivationManager 修炼/灵根/倍率 (194 行)
├── equipment_manager.py     # EquipmentManager 装备穿脱/五行 (257 行)
├── pill_manager.py          # PillManager 丹药使用/背包 (925 行)
├── shop_manager.py          # ShopManager 商店三阁 (701 行)
└── storage_ring_manager.py  # StorageRingManager 储物戒 (397 行)
```

---

## 1. BreakthroughManager —— 突破管理器

`core/breakthrough_manager.py`，构造 `(db, config_manager, config)`。

| 方法 | 职责 |
|:---|:---|
| `check_breakthrough_requirements(player)` | 校验当前/下一境界修为需求 |
| `calculate_breakthrough_success_rate(...)` | 计算成功率：基础成功率 + 临时丹药 + 功德/业力 + 破境丹 + 天象/黄历乘数 |
| `get_breakthrough_cost(player)` | 突破消耗 |
| `execute_breakthrough(...)` | 执行突破主流程（含保底/贷款/发奖） |
| `_record_breakthrough(...)` | 记录突破心得 |
| `get_breakthrough_stats(player)` | 突破心得录 |
| `_tribulation(...)` | **天劫系统**（存活率/护体符/淬体/损失） |
| `_handle_breakthrough_loan_repay(...)` | 突破贷款还款联动 |

---

## 2. CultivationManager —— 修炼管理器

`core/cultivation_manager.py`，构造 `(config, config_manager)`。

| 方法 | 职责 |
|:---|:---|
| `_calculate_base_stats(level_index, cultivation_type)` | 按境界生成角色基础属性 |
| `_get_random_spiritual_root()` | 随机灵根 |
| `generate_new_player_stats(user_id, cultivation_type)` | 生成新玩家 `Player` 对象 |
| `get_spiritual_root_speed(player)` | 灵根修炼速度倍率 |
| `calculate_cultivation_exp(...)` | **闭关修为计算**：灵根倍率 × 心法 × 丹药 × 仙缘 × 品阶 |

---

## 3. EquipmentManager —— 装备管理器

`core/equipment_manager.py`，构造 `(db, config_manager, storage_ring_manager)`。

| 方法 | 职责 |
|:---|:---|
| `get_combat_effects(player)` | 计算装备战斗加成 |
| `parse_item_from_name(name, items_data, weapons_data)` | 物品名 → `Item` 模型 |
| `get_equipped_items(player, ...)` | 获取已装备物品列表 |
| `check_equipment_level_requirement(player, item)` | 装备境界要求校验 |
| `equip_item(player, item)` | 穿装备（旧装备自动入储物戒） |
| `unequip_item(player, slot_or_name)` | 卸装备 |
| `_try_store_old_equipment(...)` | 换装时旧装备回收 |

> 五行属性标注由 `ConfigManager._annotate_elements()` 完成，装备五行相克参与战斗演算。

---

## 4. PillManager —— 丹药管理器

`core/pill_manager.py`，构造 `(db, config_manager)`，是体量最大的核心模块。

| 方法 | 职责 |
|:---|:---|
| `get_pill_by_name(pill_name)` | 按名查丹药 |
| `get_pill_kind(pill_data)` | 丹药分类（突破/修为/功能/临时/永久/回生/即时） |
| `update_temporary_effects(player)` | 刷新临时丹药效果 |
| `use_pill(player, pill_name)` | **服用丹药主入口**（丹药锁内串行，防并发白嫖） |
| `_use_legacy_pill` / `_use_exp_pill` / `_use_resurrection_pill` / `_use_temporary_pill` / `_use_permanent_pill` / `_use_instant_pill` | 六类丹药各自的服用逻辑 |
| `handle_resurrection(player)` | 回生丹触发 |
| `calculate_pill_attribute_effects(player)` | 丹药属性加成 |
| `get_breakthrough_modifiers(player)` | 突破相关丹药修正 |
| `consume_breakthrough_effects(player)` | 突破后消耗丹药效果 |
| `add_pill_to_inventory(player, pill_name, count)` | 丹药入库 |
| `get_pill_inventory_display(player)` | 丹药背包展示 |

> v3.53.0 起挂载 `codex_mgr`（`PillCodexManager`），服用时自动收录丹药图鉴。

---

## 5. ShopManager —— 商店管理器

`core/shop_manager.py`，构造 `(config, config_manager)`。

| 方法 | 职责 |
|:---|:---|
| `generate_shop_items(count)` | 按权重随机生成商品 |
| `should_refresh_shop(last_refresh_time, refresh_hours)` | 判断是否需刷新 |
| `generate_pavilion_items(item_getter, count)` | 生成三阁商品 |
| `get_pills_for_display` / `get_weapons_for_display` / `get_all_items_for_display` | 丹阁/兵阁/宝阁展示 |
| `find_item_by_name(name)` | 物品查找 |
| `format_pavilion_display(...)` | 商店面板格式化 |
| `describe_item_by_name(name)` / `get_item_details(item_data)` | 物品详情描述 |
| `_calculate_stock(weight)` / `_weighted_random_choice(...)` | 库存/加权随机 |

> 商店分「三阁」：丹阁、兵阁、宝阁；`_schedule_restock` 定时任务负责自动上货。

---

## 6. StorageRingManager —— 储物戒管理器

`core/storage_ring_manager.py`，构造 `(db, config_manager)`，是**统一背包操作入口**，被大量 Manager 注入。

| 方法 | 职责 |
|:---|:---|
| `get_storage_ring_config(ring_name)` | 储物戒配置 |
| `get_enchant_bonus(player)` | 附魔加成 |
| `get_total_capacity(player)` | 总容量（基础 + 附魔） |
| `enchant_ring(player, stone_count)` | 储物戒附魔 |
| `get_ring_capacity(ring_name)` / `_get_item_volume(name)` | 容量与物品体积 |
| `get_used_slots` / `get_available_slots` / `get_space_warning` | 空间占用/预警 |
| `can_store_item(item_name)` | 可存入校验 |
| `store_item(player, item_name, count, ...)` | 存物（事务感知） |
| `retrieve_item(player, item_name, count, ...)` | 取物 |
| `discard_item(player, item_name, count)` | 丢弃 |
| `check_upgrade_requirement` / `upgrade_ring` | 升级储物戒 |
| `get_storage_ring_info` / `get_all_storage_rings` | 信息展示 |
| `get_item_count` / `has_item` | 数量查询 |

---

## 依赖关系

```
core.CultivationManager ──依赖──▶ config_manager
core.EquipmentManager  ──依赖──▶ db, config_manager, StorageRingManager
core.BreakthroughManager ──依赖─▶ db, config_manager, config
core.PillManager       ──依赖──▶ db, config_manager (+ PillCodexManager)
core.ShopManager       ──依赖──▶ config, config_manager
core.StorageRingManager ──依赖─▶ db, config_manager
```

<!-- ============ 04-数据模型与配置.md ============ -->

# 04 · 数据模型与配置

## 1. 数据模型（dataclass）

### 1.1 `models.py` —— 核心模型

| 模型 | 用途 | 关键字段 |
|:---|:---|:---|
| `Item` | 装备物品模型 | `item_id`、`name`、`item_type`（weapon/armor/main_technique/technique）、`rank`（品级）、`weapon_category`、五行与攻防加成、`exp_multiplier`（心法） |
| `Player` | 玩家数据模型（约 50 字段） | `user_id`、`level_index`、`spiritual_root`、`cultivation_type`、`experience`、`gold`、`state`、装备栏、战斗属性（HP/MP/ATK）、宗门、丹药、储物戒、轮回、功德、师徒等 |

**`Item` 关键方法**：`get_attribute_display()` 生成属性加成文本。

**`Player` 关键方法**：

| 方法 | 用途 |
|:---|:---|
| `get_level(config_manager)` | 取境界名 |
| `get_required_exp(config_manager)` | 取下一境界所需修为 |
| `get_techniques_list()` / `set_techniques_list()` | 功法列表序列化 |
| `get_active_pill_effects()` / `set_active_pill_effects()` | 临时丹药效果 |
| `get_permanent_pill_gains()` / `set_permanent_pill_gains()` | 永久丹药增益 |
| `get_pills_inventory()` / `set_pills_inventory()` | 丹药背包 |
| `get_storage_ring_items()` / `set_storage_ring_items()` | 储物戒物品 |
| `get_total_attributes(equipped_items, pill_multipliers)` | **汇总总属性**（含装备 + 丹药） |

### 1.2 `models_extended.py` —— 扩展模型与枚举

| 模型/枚举 | 用途 |
|:---|:---|
| `row_to_model(cls, row)` | 数据库行 → dataclass（过滤多余列，防迁移提前加列报错） |
| `UserStatus(IntEnum)` | 用户状态枚举：空闲/闭关/历练/探索/宗门任务/渡劫/押镖/掠夺/宗门大比，含 `get_name()` |
| `Sect` | 宗门模型（主/辅 Buff、建筑 JSON） |
| `BuffInfo` | 功法 Buff 模型 |
| `Boss` | 普通 Boss 模型 |
| `Rift` | 秘境模型（奖励 JSON） |
| `ImpartInfo` | 传承信息模型 |
| `UserCd` | 用户 CD 模型（含 `extra_data` JSON） |
| `DailyTask` | 日常任务模型 |
| `WorldBoss` | 世界 Boss 模型 |

---

## 2. 配置管理（ConfigManager）

`config_manager.py`，构造 `(base_dir: Path)`，加载 `config/` 目录下全部 JSON。

### 2.1 加载的数据

| 属性 | 来源文件 | 说明 |
|:---|:---|:---|
| `level_data` | `level_config.json` | 36 级灵修境界 |
| `body_level_data` | `body_level_config.json` | 体修境界 |
| `items_data` | `items.json` | 材料/装备/消耗品 |
| `weapons_data` | `weapons.json` | 武器 |
| `pills_data` | `pills.json` | 突破丹 |
| `exp_pills_data` | `exp_pills.json` | 修为丹 |
| `utility_pills_data` | `utility_pills.json` | 功能丹 |
| `storage_rings_data` | `storage_rings.json` | 储物戒 |
| `techniques_data` | `techniques.json` | 功法 |
| `sect_config` | `sect_config.json` | 宗门（含默认值 `SECT_CONFIG`） |
| `boss_config` | `boss_config.json` | Boss（默认 `BOSS_CONFIG`） |
| `rift_config` | `rift_config.json` | 秘境（默认 `RIFT_CONFIG`） |
| `alchemy_config` | `alchemy_config.json` | 炼丹（默认 `ALCHEMY_CONFIG`） |
| `alchemy_recipes` | `alchemy_recipes.json` | 炼丹配方 |
| `game_config` | `game_config.json` | 全局参数 |

### 2.2 关键方法

| 方法 | 职责 |
|:---|:---|
| `get_level_data(cultivation_type)` | 按修炼类型返回境界数据（灵修/体修） |
| `_load_items_data(file_path)` | 兼容 list/dict 两种物品 JSON 结构 |
| `_load_config_with_default(file_path, default)` | 缺文件时写入默认；损坏时回退默认并留痕 |
| `_annotate_elements()` | **五行属性标注**：按名称关键词推断五行（雷属木、冰属水等），运行时标注不写回 |
| `get_item_element(item_name)` | 取物品五行 |
| `is_pill(item_name)` / `get_all_pill_names()` | 丹药判定与全量丹药名（带缓存） |
| `invalidate_cache()` | 清缓存 |

> **五行变体映射**：雷/风→木，冰/暗→水，光/阳→火 等，见 `ELEMENT_KEYWORDS`。

---

## 3. 游戏数值 JSON（`config/`，17 文件）

| 文件 | 内容 |
|:---|:---|
| `level_config.json` | 36 级境界（修为/成功率/属性增益） |
| `body_level_config.json` | 体修境界 |
| `pills.json` | 突破丹（26 种） |
| `exp_pills.json` | 修为丹（30 种） |
| `utility_pills.json` | 功能丹（120+ 种） |
| `weapons.json` | 武器（五行/品阶/词条） |
| `items.json` | 材料/装备/消耗品 |
| `techniques.json` | 功法 |
| `storage_rings.json` | 储物戒 |
| `alchemy_config.json` | 炼丹配置 |
| `alchemy_recipes.json` | 炼丹配方 |
| `sect_config.json` | 宗门配置 |
| `boss_config.json` | Boss 配置 |
| `rift_config.json` | 秘境配置 |
| `adventure_config.json` | 历练路线 |
| `bounty_templates.json` | 悬赏模板 |
| `game_config.json` | 全局参数 |

> 修改 JSON 后重启 AstrBot 生效；物品 JSON 支持 list 或 dict 结构。

---

## 4. 插件元信息（metadata.yaml）

```yaml
name: astrbot_plugin_xiuxian_promax
display_name: 模拟修仙
version: v3.55.1
author: 云兮 (三改) / xiaojuwa (原作)
repo: https://github.com/uuapi/astrbot_plugin_xiuxian_promax
```

> 版本号需与 `README.md`、`metadata.yaml` 同步维护（项目规范）。

---

## 5. WebUI 配置分组（AstrBot 面板）

13 个配置分组，覆盖：图片卡片（21 项）、访问控制（3 项）、核心数值（10 项）、镇妖塔、除妖、天劫、贡献商店、图鉴、红包、灵根品阶、灵根速度（16 项）、灵根权重（10 项）、文件路径。详见 [08 章运行与开发指南](./08-运行与开发指南.md)。

<!-- ============ 05-指令处理器层-handlers.md ============ -->

# 05 · 指令处理器层（handlers）

`handlers/` 是**指令处理层**，每个 Handler 对应一类业务，方法以 `handle_*` 命名。它们被 `main.py` 中的 `XiuXianPlugin` 指令方法调用，负责**参数解析 → 守卫校验 → 委托 Manager → 渲染结果**。

共 **31 个 Handler**（`handlers/__init__.py` 统一导出），另有 `utils.py` 提供公共装饰器。

---

## 1. 公共工具（handlers/utils.py）

### `@player_required` 装饰器

这是**所有需要登录的指令的统一守卫**，实现四层拦截：

1. **玩家存在**：未创建角色 → 提示「发送 /我要修仙」
2. **未封禁**：`admin_ban_{uid}` 配置为 `1` → 拒绝
3. **未逾期**：贷款逾期触发银行追杀，级联删除玩家数据
4. **状态空闲**：处于忙碌状态（闭关/历练/渡劫等）时，非白名单指令拦截

装饰器会把 `player` 对象注入到方法第一个参数，并在指令执行后附加还款提醒。

### `BUSY_STATE_ALLOWED_COMMANDS` 白名单

约 40 条忙碌状态下仍可执行的指令（查信息/收菜/领奖/关状态/社交回应），见 `handlers/utils.py`。

---

## 2. Handler 清单（按功能域分组）

### 2.1 基础角色

| 文件 | 类 | 职责 | 关键方法 |
|:---|:---|:---|:---|
| `player_handler.py` | `PlayerHandler` | 玩家核心生命周期 | `handle_start_xiuxian` / `handle_player_info` / `handle_start_cultivation` / `handle_end_cultivation` / `handle_check_in` / `handle_rebirth` |
| `misc_handler.py` | `MiscHandler` | 帮助/黄历/日常引导/解卡 | `handle_help` / `handle_almanac` / `handle_daily_helper` / `handle_force_unlock` |
| `equipment_handler.py` | `EquipmentHandler` | 装备穿脱 | `handle_show_equipment` / `handle_equip_item` / `handle_unequip_item` |
| `breakthrough_handler.py` | `BreakthroughHandler` | 境界突破 | `handle_breakthrough_info` / `handle_breakthrough` |
| `nickname_handler.py` | `NicknameHandler` | 修改道号 | `handle_change_nickname` |

### 2.2 炼丹炼器

| 文件 | 类 | 职责 | 关键方法 |
|:---|:---|:---|:---|
| `pill_handler.py` | `PillHandler` | 丹药使用/图鉴 | `handle_use_pill` / `handle_pill_codex` / `handle_show_pills` / `handle_pill_info` |
| `shop_handler.py` | `ShopHandler` | 商店三阁 | `handle_pill_pavilion` / `handle_weapon_pavilion` / `handle_treasure_pavilion` / `handle_buy` / `handle_item_info` |
| `storage_ring_handler.py` | `StorageRingHandler` | 储物戒（最复杂，11 方法） | `handle_storage_ring` / `handle_store_item` / `handle_retrieve_item` / `handle_discard_item` / `handle_gift_item` / `handle_accept_gift` / `handle_reject_gift` / `handle_upgrade_ring` / `handle_search_item` / `handle_store_all` / `handle_retrieve_all` |

### 2.3 宗门与战斗

| 文件 | 类 | 职责 | 关键方法 |
|:---|:---|:---|:---|
| `sect_handlers.py` | `SectHandlers` | 宗门创建/入退/任务/战 | `handle_create_sect` / `handle_join_sect` / `handle_leave_sect` / `handle_my_sect` / `handle_sect_list` / `handle_donate` / `handle_kick_member` / `handle_transfer` / `handle_position_change` / `handle_sect_task` / `handle_finish_sect_task` / `handle_sect_battle` |
| `combat_handlers.py` | `CombatHandlers` | 玩家对战/心魔 | `handle_duel` / `handle_spar` / `handle_xinmo` / `handle_xinmo_board` |
| `ranking_handlers.py` | `RankingHandlers` | 六类排行榜 | `handle_rank_level` / `handle_rank_power` / `handle_rank_wealth` / `handle_rank_sect` / `handle_rank_deposit` / `handle_rank_sect_contribution` |

### 2.4 探索与副业

| 文件 | 类 | 职责 | 关键方法 |
|:---|:---|:---|:---|
| `rift_handlers.py` | `RiftHandlers` | 秘境探索 | `handle_rift_list` / `handle_rift_explore` / `handle_rift_complete` / `handle_rift_exit` |
| `adventure_handlers.py` | `AdventureHandlers` | 历练冒险 | `handle_adventure_info` / `handle_start_adventure` / `handle_complete_adventure` / `handle_adventure_status` |
| `alchemy_handlers.py` | `AlchemyHandlers` | 炼丹 | `handle_recipes` / `handle_craft` |
| `impart_handlers.py` | `ImpartHandlers` | 传承 | `handle_impart_info` |

### 2.5 经济与特殊系统

| 文件 | 类 | 职责 | 关键方法 |
|:---|:---|:---|:---|
| `bank_handlers.py` | `BankHandlers` | 银行存取/贷款/利息/流水 | `handle_bank_info` / `handle_deposit` / `handle_withdraw` / `handle_claim_interest` / `handle_loan` / `handle_repay` / `handle_transactions` / `handle_breakthrough_loan` |
| `bounty_handlers.py` | `BountyHandlers` | 悬赏任务 | `handle_bounty_list` / `handle_accept_bounty` / `handle_bounty_status` / `handle_complete_bounty` / `handle_abandon_bounty` |
| `impart_pk_handlers.py` | `ImpartPkHandlers` | 传承 PK | `handle_impart_challenge` / `handle_impart_ranking` |
| `blessed_land_handlers.py` | `BlessedLandHandlers` | 洞天福地 | `handle_blessed_land_info` / `handle_purchase` / `handle_upgrade` / `handle_collect` / `handle_advance` |
| `spirit_farm_handlers.py` | `SpiritFarmHandlers` | 灵田种植 | `handle_farm_info` / `handle_create_farm` / `handle_plant` / `handle_harvest` / `handle_upgrade_farm` |
| `dual_cultivation_handlers.py` | `DualCultivationHandlers` | 双修 | `handle_dual_request` / `handle_accept` / `handle_reject` |
| `spirit_eye_handlers.py` | `SpiritEyeHandlers` | 灵眼 | `handle_spirit_eye_info` / `handle_claim` / `handle_collect` / `handle_release` |

### 2.6 v6.x 扩展

| 文件 | 类 | 职责 | 关键方法 |
|:---|:---|:---|:---|
| `daily_task_handlers.py` | `DailyTaskHandlers` | 每日任务 | `handle_task_board` / `handle_accept_task` / `handle_claim_reward` |
| `world_boss_handlers.py` | `WorldBossHandlers` | 世界 Boss | `handle_challenge` / `handle_query` |
| `robbery_handlers.py` | `RobberyHandlers` | 劫道 | `handle_use_shield` / `handle_rob` |
| `reincarnation_handlers.py` | `ReincarnationHandlers` | 轮回/飞升/仙缘兑换 | `handle_reincarnate` / `handle_unseal` / `handle_fate_shop` / `handle_fate_exchange` |
| `gamble_handlers.py` | `GambleHandlers` | 赌石/黑市 | `handle_cut_stone` / `handle_market` / `handle_buy_market` |
| `forge_handlers.py` | `ForgeHandlers` | 装备强化/洗练 | `handle_enhance` / `handle_wash` |
| `demon_invasion_handlers.py` | `DemonInvasionHandlers` | 天魔入侵 | `handle_start` / `handle_catch` / `handle_status` |
| `pet_handlers.py` | `PetHandlers` | 灵兽养成 | `handle_my_pet` / `handle_adopt` / `handle_feed` / `handle_release` / `handle_devour` |
| `auction_handlers.py` | `AuctionHandlers` | 坊市拍卖 | `handle_list` / `handle_list_item` / `handle_buy` / `handle_cancel` |

### 2.7 内部服务

| 文件 | 类 | 说明 |
|:---|:---|:---|
| `boss_handlers.py` | `BossHandlers` | 内部服务（非指令层），供 WorldBossHandlers / 定时任务调用 |
| `tutorial_handlers.py` | —（无类） | 新手引导，由 TutorialManager 自行触发 |

---

## 3. 架构要点

- **Handler → Manager 一对一**：几乎每个 Handler 绑定同业务域 Manager（构造参数即注入点）。
- **`player_handler` / `shop_handler` / `equipment_handler` / `breakthrough_handler` 等少数 Handler 逻辑独立**，只依赖 `db` + `ConfigManager`。
- **统一守卫**：所有需登录方法都用 `@player_required` 装饰器。
- **`storage_ring_handler.py` 体量最大**（580+ 行、11 方法），承载背包全部业务。
- **`main.py` 中部分指令直接内联实现**（未下沉到 Handler 的轻量指令），如 `handle_breakthrough`、`handle_use_pill` 等在 `main.py` 中作为薄包装调用对应 Handler。

---

## 4. 依赖关系

```
handlers/*.py
├── handlers/utils.py  →  models.Player, models_extended.UserStatus, data
├── PlayerHandler      →  db, config, config_manager (+ social_mgr/enlighten_mgr/title_hooks/first_week 等引用)
├── CombatHandlers     →  db, combat_mgr, config_manager (+ ladder_mgr, xinmo_mgr)
├── ShopHandler        →  db, config, config_manager (→ core.ShopManager)
├── PillHandler        →  db, config_manager (→ core.PillManager)
├── StorageRingHandler →  db, config_manager
└── 其余 → 各自的 Manager
```

<!-- ============ 06-玩法管理器层-managers.md ============ -->

# 06 · 玩法管理器层（managers）

`managers/` 是插件**玩法系统的业务逻辑层**，共 **87 个 Manager 类**（88 个文件）。每个 Manager 承载一个玩法系统，被对应 Handler 或 `main.py` 直接调用。

`managers/__init__.py` 导出核心 Manager，其余通过 `from .xxx_manager import XxxManager` 在 `main.py` 中延迟导入。

---

## 1. 战斗与数值

| 文件 | 类 | 职责 | 依赖 |
|:---|:---|:---|:---|
| `combat_manager.py` | `CombatManager` | **战斗核心**：五行克制、HP/MP/ATK、伤害减免、暴击、连击、吸血、灵兽协战 | 无（纯计算） |
| `combat_manager.py` | `CombatStats` | 战斗属性统计结构 | — |
| `ranking_manager.py` | `RankingManager` | 境界/战力/财富排行榜、战力公式 | `db, combat_mgr, config_manager` |
| `impart_pk_manager.py` | `ImpartPkManager` | 传承 PK 挑战 | `db, combat_mgr` |
| `pet_battle_manager.py` | `PetBattleManager` | 灵兽对战 | `db` |
| `ladder_manager.py` | `LadderManager` | 段位天梯（6 段位积分） | `db` |

---

## 2. 修炼与养成

| 文件 | 类 | 职责 | 依赖 |
|:---|:---|:---|:---|
| `root_grade_manager.py` | `RootGradeManager` | 灵根品阶（洗髓升级） | `db` |
| `enlighten_manager.py` | `EnlightenManager` | 顿悟与道心 | `db` |
| `mentor_manager.py` | `MentorManager` | 仙府传功（老带新） | 无 |
| `impart_manager.py` | `ImpartManager` | 传承信息 | `db` |
| `reincarnation_manager.py` | `ReincarnationManager` | 飞升转生 | `db, config_manager, storage_ring_mgr` |
| `samsara_manager.py` | `SamsaraManager` | 轮回天赋树 | `db` |
| `tutorial_manager.py` | `TutorialManager` | 新手引导 | `db` |
| `first_week.py` | `FirstWeekManager` | 新手七日仙途 | `db` |
| `next_step.py` | `NextStepAdvisor` | 智能下一步提示 | `db` |
| `weekly_report_manager.py` | `WeeklyReportManager` | 修炼周报 | `db` |
| `memoir_manager.py` | `MemoirManager` | 仙途回忆录 | `db` |
| `achievement_manager.py` | `AchievementManager` | 成就系统 | `db` |
| `life_skill_manager.py` | `LifeSkillManager` | 生活职业（炼器/符箓/阵法） | `db, storage_ring_mgr` |
| `exit_manager.py` | `ExitManager` | 提前退出挂机 | `db` |

---

## 3. 炼丹炼器

| 文件 | 类 | 职责 | 依赖 |
|:---|:---|:---|:---|
| `alchemy_manager.py` | `AlchemyManager` | 炼丹（配方标准化/丹炉加成） | `db, config_manager, storage_ring_mgr` |
| `pill_synth_manager.py` | `PillSynthManager` | 丹药合成（三丹归一） | `db, pill_manager` |
| `pill_codex_manager.py` | `PillCodexManager` | 丹药图鉴（收集+档位奖励） | `db, config, config_manager` |
| `forge_manager.py` | `ForgeManager` | 炼器强化/洗练 | `db, config_manager, storage_ring_mgr` |
| `enhance_systems.py` | `EquipSetManager` | 装备套装效果 | `db` |
| `enhance_systems.py` | `MailboxManager` | 离线信箱 | `db` |

---

## 4. 宗门与社交

| 文件 | 类 | 职责 | 依赖 |
|:---|:---|:---|:---|
| `sect_manager.py` | `SectManager` | 宗门基础（权限/建筑/捐献） | `db, config_manager` |
| `sect_shop_manager.py` | `SectShopManager` | 宗门贡献商店 | `db, storage_ring_mgr` |
| `sect_tech_manager.py` | `SectTechManager` | 宗门科技树 | `db` |
| `sect_raid_manager.py` | `SectRaidManager` | 宗门秘境 Boss | `db, config_manager, storage_ring_mgr` |
| `sect_coop.py` | `SectCoopManager` | 宗门协作 | `db` |
| `sect_coop.py` | `BountyAssist` | 悬赏助力 | `db` |
| `social_manager.py` | `SocialManager` | NPC 道侣 + 师徒 | `db` |
| `marriage_manager.py` | `MarriageManager` | 玩家结契/道侣 | `db, storage_ring_mgr` |
| `dual_cultivation_manager.py` | `DualCultivationManager` | 双修 | `db` |
| `couple_quest_manager.py` | `CoupleQuestManager` | 道侣任务 | `db` |

---

## 5. 经济系统

| 文件 | 类 | 职责 | 依赖 |
|:---|:---|:---|:---|
| `bank_manager.py` | `BankManager` | 银行（存取/利息/贷款） | `db, config` |
| `auction_manager.py` | `AuctionManager` | 坊市交易（上架/购买/税） | `db, storage_ring_mgr, config_manager` |
| `loot_auction_manager.py` | `LootAuctionManager` | Boss 掉落竞拍 | `db` |
| `dao_bet_manager.py` | `DaoBetManager` | 天道盘（全服赌盘） | `db` |
| `redpacket_manager.py` | `RedPacketManager` | 灵石红包 | `db` |
| `title_auction_manager.py` | `TitleAuctionManager` | 封号台（月度竞拍） | `db` |
| `wander_merchant_manager.py` | `WanderMerchantManager` | 云游商人（限时特惠） | `db, storage_ring_mgr, pill_manager` |
| `gamble_manager.py` | `GambleManager` | 赌石/黑市 | `db, config_manager, storage_ring_mgr` |
| `merit_manager.py` | `MeritManager` | 功德善堂（功德兑换） | `db, storage_ring_mgr` |
| `game_store.py` | `GameStore` | 游戏商店底层 | — |
| `fortune_stick_manager.py` | `FortuneStickManager` | 求签 | `db` |

---

## 6. 探索收集

| 文件 | 类 | 职责 | 依赖 |
|:---|:---|:---|:---|
| `adventure_manager.py` | `AdventureManager` | 历练冒险（路线/事件/掉落） | `db, storage_ring_mgr` |
| `rift_manager.py` | `RiftManager` | 秘境探索 | `db, config_manager, storage_ring_mgr` |
| `rift_enhance.py` | `RiftEnhanceManager` | 秘境词缀轮换 | `db` |
| `encounter_manager.py` | `EncounterManager` | 奇遇系统 | `db, storage_ring_mgr` |
| `hunt_manager.py` | `HuntManager` | 除妖（野外战斗） | `db, config_manager, storage_ring_mgr` |
| `collection_manager.py` | `CollectionManager` | 收集图鉴 | `db, title_mgr` |
| `treasure_map_manager.py` | `TreasureMapManager` | 秘境藏宝图 | `db, storage_ring_mgr` |
| `treasure_hunt_manager.py` | `TreasureHuntManager` | 夺宝/天材地宝 | `db` |
| `escort_manager.py` | `EscortManager` | 押镖劫道 | `db, combat_mgr, storage_ring_mgr` |
| `robbery_manager.py` | `RobberyManager` | 洞府掠夺 | `db, storage_ring_mgr` |
| `stronghold_manager.py` | `StrongholdManager` | 据点/洞府 | `db` |
| `spirit_eye_manager.py` | `SpiritEyeManager` | 灵眼探查点 | `db` |
| `spirit_farm_manager.py` | `SpiritFarmManager` | 灵田种植 | `db, storage_ring_mgr` |
| `group_garden_manager.py` | `GroupGardenManager` | 群聊灵植园 | `db` |
| `blessed_land_manager.py` | `BlessedLandManager` | 洞天福地 | `db` |
| `pet_manager.py` | `PetManager` | 灵兽养成 | `db, storage_ring_mgr` |

---

## 7. 任务与悬赏

| 文件 | 类 | 职责 | 依赖 |
|:---|:---|:---|:---|
| `daily_task_manager.py` | `DailyTaskManager` | 每日任务 | `db` |
| `bounty_manager.py` | `BountyManager` | 系统悬赏 | `db, storage_ring_mgr` |
| `player_bounty_manager.py` | `PlayerBountyManager` | 玩家悬赏 | `db` |
| `checkin_milestone.py` | `CheckinMilestoneManager` | 签到里程碑 | `db` |
| `quiz_manager.py` | `QuizManager` | 科举答题 | `db` |

---

## 8. 世界事件与天象

| 文件 | 类 | 职责 | 依赖 |
|:---|:---|:---|:---|
| `world_boss_manager.py` | `WorldBossManager` | 世界 Boss（全服协作） | `db, config_manager, storage_ring_mgr` |
| `boss_manager.py` | `BossManager` | 普通 Boss 内部服务 | — |
| `calamity_manager.py` | `CalamityManager` | 魔潮天灾 | `db` |
| `demon_invasion_manager.py` | `DemonInvasionManager` | 天魔入侵 | `db` |
| `spirit_tide_manager.py` | `SpiritTideManager` | 灵潮事件 | `db` |
| `nest_defense_manager.py` | `NestDefenseManager` | 妖兽巢穴入侵 | `db, config_manager, storage_ring_mgr` |
| `tournament_manager.py` | `TournamentManager` | 斗法台（每周淘汰赛） | `db` |
| `weather_manager.py` | `WeatherManager` | 天象系统 | `db` |
| `season_manager.py` | `SeasonManager` | 季节系统 | `db` |
| `almanac_manager.py` | `AlmanacManager` | 仙界黄历（每日宜忌） | `db` |
| `tribulation_bet.py` | `TribulationBetManager` | 渡劫押注 | `db` |
| `xinmo_manager.py` | `XinmoManager` | 心魔挑战（PVE 影子） | `db` |

---

## 9. 长线养成与称号

| 文件 | 类 | 职责 | 依赖 |
|:---|:---|:---|:---|
| `title_manager.py` | `TitleManager` | 称号系统 | `db` |
| `title_hooks.py` | `TitleHooks` | 称号钩子（自动授予/计数） | `db` |
| `title_forge_manager.py` | `TitleForgeManager` | 称号熔炼 | `db, title_mgr` |
| `ascension_project_manager.py` | `AscensionProjectManager` | 登仙台（世界工程） | `db` |
| `group_chronicle_manager.py` | `GroupChronicleManager` | 修仙群史 | `db` |
| `lucky_wheel_manager.py` | `LuckyWheelManager` | 幸运轮盘 | `db` |

---

## 10. 依赖关系要点

- **最常注入的依赖**：`db`（几乎所有）、`storage_ring_mgr`（涉及物品/奖励的）、`config_manager`（读数值配置）、`combat_mgr`（战斗演算）。
- **纯计算/无状态 Manager**：`CombatManager`、`MentorManager`（无 db 构造参数）。
- **跨系统引用**：`CollectionManager` 依赖 `title_mgr`；`WanderMerchantManager` 依赖 `pill_manager`；`TitleForgeManager` 依赖 `title_mgr`。
- **`main.py` 装配顺序**：先基础（combat/sect/rift/rank/adventure/alchemy/impart/bank/bounty），再按版本批次（Phase4 → v6.1 → v6.2+ → v3.26+ → v3.19–3.22 批次），最后将 Manager 引用挂回 `player_handler` / `combat_handlers` / `misc_handler` 等（如 `social_mgr_ref`、`weather_ref`、`season_ref`、`title_hooks`）。

<!-- ============ 07-工具测试脚本.md ============ -->

# 07 · 工具 / 测试 / 脚本

## 1. 工具层（utils/）

```
utils/
├── __init__.py           # 空导出
├── config_loader.py      # ConfigLoader 通用配置加载器 (28 行)
└── image_generator.py    # 图片卡片渲染器 (661 行)
```

### 1.1 ConfigLoader

`utils/config_loader.py`，构造 `(config_dir)`。`load_config(filename, default_config)`：文件不存在则创建默认，损坏则回退默认。是 `ConfigManager` 早期通用加载逻辑的雏形（当前 `ConfigManager` 已内联类似逻辑）。

### 1.2 image_generator —— 图片卡片渲染

`utils/image_generator.py`，将文本面板渲染为**国风仙侠图片卡片**（依赖 Pillow + `resources/` 字体与背景图）。

| 函数/类 | 职责 |
|:---|:---|
| `set_card_flags(flags)` | 下发图片卡片开关（读取 WebUI `IMAGE_CARDS` 配置） |
| `card_enabled(name)` | 判断指定卡片是否启用 |
| `render_card(...)` | 主渲染函数，生成图片卡片，失败返回 `None` |
| `render_card_async(...)` | 异步包装，供 AstrBot 事件线程调用不阻塞 |

> 卡片的启用开关在 `main.py` 的 `initialize()` 中读取并下发；`main.py` 的 `send_text_card()` 调用 `card_enabled()` + `render_card_async()`，失败时回退为纯文本并记录日志。

---

## 2. 测试套件（tests/）

共 11 个测试文件，覆盖单元 / 集成 / 边界 / 并发四类，使用**真实临时 SQLite 数据库**（migration v29 全量建表）验证完整业务闭环而非 mock。

| 文件 | 覆盖内容 |
|:---|:---|
| `test_atomic_primitives.py` | CAS 抢占 · 原子扣减防双花 · 限次认领 · 竞态交错 |
| `test_core_logic.py` | 战斗公式 · 五行克制 · 银行利息 · 配置推断 · 称号池 |
| `test_gameplay_managers.py` | 25+ 玩法管理器的单元/集成/边界/并发测试 |
| `test_command_flows.py` | 指令 E2E 流程测试（含图片卡片渲染路径） |
| `test_concurrency_race.py` | 并发竞态回归 |
| `test_bugfix_v3_52_7.py` | v3.52.7 缺陷修复回归 |
| `test_bugfix_v3_52_8.py` | v3.52.8 缺陷修复回归 |
| `test_bugfix_v3_52_9.py` | v3.52.9 写门闸并发回归 |
| `test_xinmo.py` | 心魔挑战 |
| `test_pill_codex.py` | 丹药图鉴 |
| `test_almanac.py` | 仙界黄历 |

---

## 3. 开发脚本（scripts/）

| 文件 | 用途 |
|:---|:---|
| `check_syntax.py` | 全局 Python 语法检查（遍历所有 `.py`） |
| `gen_graph.py` | 生成依赖/结构图（开发辅助） |
| `_final_check.py` | 最终体检：语法 + 指令与帮助文档一致性 + metadata 版本号 |
| `1500个物品全自动生成器.html` | 物品数据批量生成器（浏览器工具） |

---

## 4. 资源（resources/）

| 目录/文件 | 用途 |
|:---|:---|
| `*.ttf` / `*.otf` | 中文字体（思源宋体 / 楷体 / 马善政 / OpenMoji） |
| `backgrouds/*.jpg` | 各类面板背景图（战斗/商店/宗门/灵兽/秘境/社交等） |

---

## 5. CI（.github/workflows/）

| 工作流 | 用途 |
|:---|:---|
| `ci.yml` | 持续集成（语法检查 + 测试 + lint） |
| `readme-showcase.yml` | README 展示 |

<!-- ============ 08-运行与开发指南.md ============ -->

# 08 · 运行与开发指南

## 1. 环境要求

| 项 | 要求 |
|:---|:---|
| Python | 3.10+ |
| AstrBot | 3.4+ |
| 依赖 | `aiosqlite>=0.19.0`、`Pillow>=9.0.0`（见 [`requirements.txt`](../requirements.txt)） |

## 2. 安装与启动

```bash
# 1. 克隆插件到 AstrBot 插件目录
cd AstrBot/data/plugins
git clone https://github.com/uuapi/astrbot_plugin_xiuxian_promax.git

# 2. 安装依赖
pip install -r requirements.txt

# 3. 重启 AstrBot（自动建表 v29 + 生成配置文件）

# 4. 开始修仙
/我要修仙    # 创建角色
/闭关        # 挂机修炼
/出关        # 领取修为
/突破        # 境界提升
```

> 首次启动时 `MigrationManager.migrate()` 会自动建表并生成 `config/*.json` 与数据库文件（默认 `xiuxian_data_lite.db`，可通过 WebUI「文件路径」分组配置 `DATABASE_FILE` 覆盖）。

## 3. 插件生命周期

| 阶段 | 方法 | 动作 |
|:---|:---|:---|
| 初始化 | `XiuXianPlugin.__init__` | 加载配置、实例化全部 Handler/Manager、读取白名单 |
| 启动 | `initialize()` | 连接数据库 → 迁移建表 → 建索引 → 下发卡片开关 → 启动 8 个后台任务 |
| 卸载 | `terminate()` | 取消并等待后台任务退出 → 关闭数据库 |

### 后台定时任务

| 任务 | 方法 | 用途 |
|:---|:---|:---|
| Boss 生成 | `_schedule_boss_spawn` | 定时刷普通 Boss |
| 贷款检查 | `_schedule_loan_check` | 逾期贷款处理（银行追杀） |
| 天魔检查 | `_schedule_demon_check` | 天魔入侵周期 |
| 灵眼生成 | `_schedule_spirit_eye_spawn` | 灵眼刷新 |
| 悬赏检查 | `_schedule_bounty_check` | 悬赏过期清理 |
| 魔潮检查 | `_schedule_tide_check` | 魔潮状态推进 |
| 商店上货 | `_schedule_restock` | 商店自动刷新 |
| 灵潮事件 | `_schedule_lichao` | 全服灵潮窗口 |

## 4. 测试

```bash
# 运行全部测试
python -m unittest discover -s tests

# 语法检查
python scripts/check_syntax.py

# 最终体检（语法 + 指令一致性 + 版本号）
python scripts/_final_check.py

# Lint
ruff check . --select F821,F823,F401,F841,B007,E722,E711,E712,E731,E741,F541,E401
```

> 测试使用真实临时 SQLite，无外部 mock；提交前需全部通过。

## 5. 配置

### 5.1 WebUI 配置分组（13 组）

| 分组 | 项数 | 说明 |
|:---|:---|:---|
| 图片卡片 | 21 | 各面板是否渲染图片卡片 |
| 访问控制 | 3 | 白名单群号 + Boss/商店管理员 |
| 核心数值 | 10 | 初始灵石/修为速率/签到/死亡概率/商店/银行 |
| 镇妖塔 | 3 | 挑战/扫荡次数/收益 |
| 除妖 | 2 | 次数/碎片掉落率 |
| 天劫 | 5 | 触发节点/存活率/护体符/淬体/损失 |
| 贡献商店 | 1 | 启用/禁用 |
| 图鉴 | 1 | 集齐奖励 |
| 红包 | 3 | 上限/份数/有效期 |
| 灵根品阶 | 1 | 洗髓基础费用 |
| 灵根速度 | 16 | 各灵根修炼速度倍率 |
| 灵根权重 | 10 | 抽取概率 |
| 文件路径 | 1 | 数据库文件名 |

### 5.2 游戏数值 JSON

`config/` 目录 17 个 JSON，修改后重启生效。详见 [04 章](./04-数据模型与配置.md)。

## 6. 扩展新玩法（开发模式）

新增一个玩法系统通常需要四步：

```
1. managers/          # 新增 XxxManager，实现业务逻辑（注入 db / storage_ring_mgr 等）
2. handlers/          # 新增 XxxHandlers，方法用 @player_required 装饰
3. main.py            # 实例化 manager + handler，新增 handle_* 指令方法
4. metadata.yaml 版本号 + README 更新（项目规范）
```

### 规范要点（见 AGENTS.md）

- **版本号同步**：功能更新 / BUG 修复时，需在 `README.md`、`metadata.yaml`、`misc_handler.py` 等处更新版本号，并在 README 记录本次变更。
- **指令文档同步**：新增指令需在 `misc_handler.py` 的 `/修仙帮助` 命令中更新。
- **数据库变更**：新增表/字段需在 `data/migration.py` 增加 `@migration(新版本)` 并提升 `LATEST_DB_VERSION`。
- **并发安全**：涉及资金/次数/限次认领，优先使用原子原语（`syscfg_cas` / `syscfg_spend` / `syscfg_claim_slot` / `deduct_player_gold_if`），避免「读快照→内存改→整行覆写」。
- **事务感知**：事务内调用请传 `commit=False` / `external_transaction=True`，避免击穿外层事务。

## 7. 常见问题

| 问题 | 说明 |
|:---|:---|
| 全新安装启动报「players 表不存在」 | 性能索引创建必须在迁移建表之后（`ensure_performance_indexes` 已调整顺序） |
| 改了配置不生效 | JSON 损坏会静默回退默认值；检查 AstrBot 日志中的解析错误留痕 |
| 并发扣款异常 | 优先排查是否用了全字段 `update_player` 而非增量/原子方法 |
| 旧数据目录 | 插件会自动从 `astrbot_plugin_xiuxian` / `astrbot_plugin_monixiuxian2` 迁移旧数据 |

<!-- ============ 09-关键函数与算法详解.md ============ -->

# 09 · 关键函数与算法详解

本文档深入解析插件中**最关键、最常被修改/咨询的算法函数**，包含真实签名、公式与行为说明。覆盖：战斗系统、修炼倍率、突破成功率、数据层原子原语、写门闸、指令守卫。

---

## 1. 战斗系统（managers/combat_manager.py）

### 1.1 五行克制

```python
ELEMENT_OVERCOMES = {"金": "木", "木": "土", "土": "水", "水": "火", "火": "金"}
ELEMENT_ADVANTAGE_MULT = 1.3    # 克制方伤害 +30%
ELEMENT_DISADVANTAGE_MULT = 0.8 # 被克制方伤害 -20%

@classmethod
def element_multiplier(attacker_element, defender_element) -> float
```

| 场景 | 倍率 |
|:---|:---|
| 攻击方克制防御方 | `1.3` |
| 攻击方被克制 | `0.8` |
| 无属性 / 无克制关系 | `1.0` |

### 1.2 战斗属性计算

```python
@staticmethod
def calculate_hp_mp(experience, hp_buff=0.0, mp_buff=0.0) -> Tuple[int, int]
# base_hp = experience // 2 ; base_mp = experience
# 最终 = base * (1 + buff)

@staticmethod
def calculate_atk(experience, atkpractice=0, atk_buff=0.0,
                  physical_damage=0, magic_damage=0, cultivation_type="灵修") -> int
```

攻击力公式：

```
base_atk       = experience // 10
practice_bonus = atkpractice * 0.04        # 每级攻击修炼 +4%
class_multiplier: 剑修 1.5 / 魔修 1.3 / 佛修 0.6 / 其他 1.0
total_atk = base_atk * (1 + practice_bonus + atk_buff) * class_multiplier
            + physical_damage + magic_damage   （下限 1）
```

### 1.3 伤害减免（递减公式）

```python
@staticmethod
def apply_damage_reduction(damage, defense=0) -> int
# reduction_rate = defense / (defense + 100)
# final = max(1, damage * (1 - reduction_rate))
```

防御越高减伤收益递减，最终伤害下限 1。

### 1.4 单次攻击 `_execute_attack`（核心）

执行顺序（返回 `最终伤害, 日志, 吸血量`）：

```
1. 基础伤害   = round(uniform(0.95, 1.05), 2) * atk
2. 五行克制    = damage * element_multiplier
3. 暴击判定    = randint(0,99) < (crit_rate + effects["crit_rate"])
               → 伤害 × effects["crit_damage"]（默认 1.5）
4. 连击判定    = randint(0,99) < effects["combo_rate"] → 追加 50% 伤害
5. 防御减伤    = apply_damage_reduction(damage, defender.defense)
6. 吸血        = final_damage * effects["lifesteal"] / 100
7. 灵兽协战    = effects["pet_damage_mult"] > 0 时追加
               pet_damage = atk * mult（再经防御减伤）
```

### 1.5 PVP 胜负判定

`player_vs_player` 最多 **5 回合**；胜负规则：

| 情况 | 判定 |
|:---|:---|
| 一方 HP≤0 另一方存活 | 存活方胜 |
| 双方 HP≤0 | 平局 |
| 打满回合未死 | 按剩余血量百分比 `hp/max_hp` 较高者胜 |

### 1.6 天道压制 PVP

`player_vs_player_balanced`：强制拉平基础属性（HP 锁定 10000、ATK 500 起、DEF 100），仅保留装备/词条/灵兽特殊加成，退出前恢复调用方传入的属性对象（`finally` 块保证）。

---

## 2. 修炼系统（core/cultivation_manager.py）

### 2.1 灵根池与权重

`_get_random_spiritual_root()` 按 `SPIRIT_ROOT_WEIGHTS` 配置构建加权池，10 个池（默认权重）：

| 池 | 灵根 | 默认权重 |
|:---|:---|:---|
| PSEUDO | 伪 | 1 |
| QUAD | 四灵根 | 10 |
| TRI | 三灵根 | 30 |
| DUAL | 双灵根 | 100 |
| WUXING | 单五行 | 200 |
| VARIANT | 雷/冰/风/暗/光 | 20 |
| HEAVENLY | 天金/天木/… | 5 |
| LEGENDARY | 阴阳/融合 | 2 |
| MYTHIC | 混沌 | 1 |
| DIVINE_BODY | 先天道体/神圣体质 | 1 |

### 2.2 闭关修为计算 `calculate_cultivation_exp`

```python
def calculate_cultivation_exp(player, minutes,
    technique_bonus=0.0, pill_multipliers=None) -> int
```

**倍率链公式**（五个乘数相乘）：

```
total_multiplier = root_speed          # 灵根倍率（SPIRIT_ROOT_SPEEDS 配置）
                 × (1 + technique_bonus)   # 心法倍率
                 × cultivation_pill_bonus  # 丹药倍率
                 × global_mult             # 仙缘永久加速(permanent_bonus)
                 × root_grade_mult         # 灵根品阶(凡→天: 1.0/1.1/1.2/1.35/1.5)
total_exp = base_exp_per_minute × minutes × total_multiplier
```

> `base_exp_per_minute` 默认 100（`VALUES.BASE_EXP_PER_MINUTE`）；灵根品阶倍率取自 `permanent_bonus["root_grade"]`，映射 `[1.0, 1.1, 1.2, 1.35, 1.5]`。

---

## 3. 突破系统（core/breakthrough_manager.py）

### 3.1 条件校验 `check_breakthrough_requirements`

返回 `(是否满足, 错误信息)`：满级拒绝；修为 `< 下一境界 exp_needed` 拒绝。

### 3.2 成功率 `calculate_breakthrough_success_rate`

```python
async def calculate_breakthrough_success_rate(player, pill_name=None, temp_bonus=0.0) -> Tuple[float, str]
```

**加成链**：

```
final_rate = base_success_rate + temp_bonus            # 基础 + 临时丹药
+ karma_bonus            # 功德/业力：每点 ±1%，上限 ±10%
+ breakthrough_bonus     # 破境丹加成（受 max_success_rate 限制）
× weather_multiplier     # 天象（突破上限 0.98）
× almanac_multiplier     # 黄历宜忌（上限 0.98）
final_rate = clamp(0, final_rate, max_rate)
```

### 3.3 突破资费 `get_breakthrough_cost`

```python
cost = 1000 + level_index * 800 + int(next_required_exp * 0.002)
```

境界越高越贵（后期主要经济回收，渡劫期约 26 万灵石）；**无论成败资费皆消耗**。

### 3.4 连败保底（pity）

连败 3 次后提升成功率：基础成功率 `≥5%` 的境界固定 `+15%`；`<5%` 的境界 `×3 倍基础成功率`（如混元 0.01% → 0.04%），避免保底击穿末期设计概率。真正的兜底是**渡劫道韵**（满 100 必成）体系。

### 3.5 执行要点 `execute_breakthrough`

1. 条件校验 → 2. 扣资费（先校验灵石足够）→ 3. 扣破境丹（先校验丹有效且 target_level 匹配，再扣背包）→ 4. 计算成功率 → 5. 仙缘突破卷自动消耗 +8% → 6. 判定结果。

---

## 4. 数据层原子原语（data/database_extended.py）

> 动机：将「读快照 → 内存改 → 整体覆写」压缩为单条 SQL，消除检查-发奖竞态。

| 原语 | SQL 语义 | 返回值 |
|:---|:---|:---|
| `syscfg_cas(key, new, expect_old)` | `expect_old=None` → 抢占（仅空时写）；否则 `WHERE value=expect_old` | 是否成功 |
| `syscfg_adjust_number(key, Δ)` | `value = MAX(0, CAST(value AS INT) + Δ)` | 调整后新值 |
| `syscfg_spend(key, amount)` | `WHERE CAST(value AS INT) >= amount` 时扣减 | 是否成功 |
| `syscfg_claim_slot(key, limit)` | `value+1 WHERE value < limit` | 是否成功（限次认领） |
| `syscfg_get_number(key)` | 读取，异常/非数字返回 0 | int |

**对应玩家侧**（`data/data_manager.py`）：

| 方法 | SQL 语义 |
|:---|:---|
| `add_player_gold(user_id, ±n)` | `gold = MAX(0, gold + ?)` |
| `add_player_exp(user_id, ±n)` | `experience = MAX(0, experience + ?)` |
| `deduct_player_gold_if(user_id, amount)` | `gold = gold - ? WHERE gold >= ?` |
| `spend_player_gold_for_fields(user_id, cost, **fields)` | 单语句扣款 + 写字段，`WHERE gold >= cost` |

---

## 5. 写门闸 Write Gate（data/data_manager.py）

**解决**：共享单连接 `isolation_level=None` 下，协程 A 开启显式事务期间，协程 B 的普通写语句会落进 A 的事务随其提交/回滚（「事务裹挟」）。

**三组件**：

| 组件 | 职责 |
|:---|:---|
| `_WriteGate` | `asyncio.Lock` + `_owner`（事务持有者协程标记） |
| `_GateOp` | 门闸感知 awaitable，支持 `await` 与 `async with` |
| `_ConnProxy` | 连接代理，拦截 `execute/commit/rollback` |

**拦截规则**：

```
BEGIN*        → 获取门闸锁 + 标记持有者
COMMIT/ROLLBACK → 持有者提交后释放锁
其他写语句      → 持有者直通；非持有者排队占闸执行
等待上限 15s     → 超时 RuntimeError（防长事务泄漏挂死全局）
```

---

## 6. 指令守卫 @player_required（handlers/utils.py）

所有需登录指令的统一装饰器，**四层拦截**：

```
1. 玩家存在    → 未创建提示「发送 /我要修仙」
2. 未封禁      → admin_ban_{uid} == "1" 拒绝
3. 未逾期      → 贷款逾期触发银行追杀（delete_player_cascade 级联删除）
4. 状态空闲    → 忙碌状态且非白名单指令 → 拦截
```

同时：注入 `player` 到方法第一参数；执行后附加贷款还款提醒。

**白名单** `BUSY_STATE_ALLOWED_COMMANDS`（约 40 条）：查信息 / 收菜 / 领奖 / 关状态 / 社交回应，忙碌状态下仍可执行。

---

## 7. 关键算法速查表

| 场景 | 公式 |
|:---|:---|
| 攻击力 | `(exp//10) × (1 + atkpractice×0.04 + atk_buff) × 职业系数 + 物伤 + 法伤` |
| 五行克制 | 克制 ×1.3 / 被克 ×0.8 / 无 ×1.0 |
| 伤害减免 | `defense / (defense + 100)`，下限 1 |
| HP/MP | `HP = exp//2 ×(1+hp_buff)`，`MP = exp ×(1+mp_buff)` |
| 闭关修为 | `基础修为/分 × 分钟 × 灵根 ×(1+心法) × 丹药 × 仙缘 × 品阶` |
| 突破资费 | `1000 + level_index×800 + 下一门槛×0.2%` |
| 功德修正 | `每点 ±1%，上限 ±10%` |

<!-- ============ 10-核心业务流程时序.md ============ -->

# 10 · 核心业务流程时序

本文档以**时序图 + 分步说明**拆解插件最核心的端到端业务闭环，便于理解各层（Handler → Manager → Data）如何协作，以及并发安全在何处介入。

---

## 1. 突破境界流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant H as BreakthroughHandler
    participant BM as BreakthroughManager
    participant DB as DataBase/Ext
    participant WM as Weather/Almanac

    U->>H: /突破 [破境丹]
    H->>BM: execute_breakthrough(player, pill_name)
    BM->>BM: check_breakthrough_requirements() 满级/修为不足?
    BM->>BM: get_breakthrough_cost() 计算资费
    BM->>DB: deduct_player_gold_if(cost) 条件扣款
    alt 灵石不足
        BM-->>U: 提示资费不足
    end
    BM->>BM: 校验破境丹(target_level 匹配) → 扣背包丹
    BM->>WM: weather.get_multiplier("breakthrough") + almanac
    BM->>BM: calculate_breakthrough_success_rate() 成功率
    BM->>DB: update_player_fields() 写境界/属性
    BM-->>U: 成功/失败 + 心得录记录
```

**关键点**：
- **资费先缴、无论成败不退**：先 `deduct_player_gold_if` 再判定。
- **破境丹先校验再扣**：校验 `subtype == breakthrough` 且 `target_level_index` 匹配，防止扣丹无加成。
- **成功率是同步口径**：`calculate_breakthrough_success_rate` 同时用于 `/突破信息` 展示与实际结算，避免两处公式漂移。
- **天象/黄历在结算点接入**：`weather.get_multiplier` / `almanac.get_multiplier`，突破上限 `0.98`。

---

## 2. 闭关 / 出关流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant PH as PlayerHandler
    participant CM as CultivationManager
    participant DB as DataBase

    U->>PH: /闭关
    PH->>DB: get_player_by_id() + @player_required 守卫
    PH->>DB: set_user_busy(闭关中) 写 user_cd
    PH->>CM: calculate_cultivation_exp(minutes)
    CM-->>PH: 修为(五乘数倍率链)
    PH->>DB: update_player_fields(cultivation_start_time)
    U->>PH: /出关
    PH->>DB: claim_user_free_if_type(闭关) 原子结算门禁
    PH->>DB: add_player_exp(修为) 原子发奖
    PH-->>U: 领取结果
```

**关键点**：
- **状态门禁**：`claim_user_free_if_type(expected_type)` 单条 SQL「仅当当前状态=闭关中才置空闲」，防并发双交双拿。
- **修为发放用 `add_player_exp`**：原子增量（`MAX(0, exp+?)`），不整行覆写。

---

## 3. PVP 决斗流程

```mermaid
flowchart LR
    A[/决斗 @人/] --> B[读取双方玩家]
    B --> C[组装 CombatStats: HP/MP/ATK/DEF/五行/effects]
    C --> D{战斗类型}
    D -- 普通切磋 --> E[player_vs_player<br/>最多5回合]
    D -- 斗法台 --> F[player_vs_player_balanced<br/>天道压制拉平属性]
    E --> G[_execute_attack 每回合]
    F --> G
    G --> H[暴击/连击/五行克制/吸血/反伤/灵兽协战]
    H --> I[判定胜负: 击杀或血量百分比]
    I --> J[结算: 天梯积分/奖励落库]
```

**关键点**：`CombatManager` 是纯计算类（无 db），战斗结果由调用方（`CombatHandlers`/`LadderManager`/`EscortManager`）负责落库与奖励结算。

---

## 4. 银行利息 / 贷款逾期追杀流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant BH as BankHandlers
    participant BK as BankManager
    participant DB as DataBase/Ext

    U->>BH: /领取利息
    BH->>DB: get_bank_account() 读余额/上次计息时间
    BK->>BK: 计算复利 = balance × rate × 天数
    BH->>DB: update_bank_account() 复利入账
    BH->>DB: add_bank_transaction() 记流水

    Note over U,DB: 逾期追杀(任意指令触发)
    U->>BH: 任意指令
    BH->>DB: @player_required → _check_loan_status()
    alt 已逾期
        DB->>DB: delete_player_cascade() 级联删除
        DB->>DB: mark_loan_overdue() + 记流水 bank_kill
        DB-->>U: 💀 银行追杀令
    else 未逾期
        DB-->>U: 附加还款提醒
    end
```

**关键点**：逾期追杀在 `handlers/utils.py::_check_loan_status` 中执行，用 `begin_immediate()` 事务保护，重新校验贷款状态防并发误杀。

---

## 5. 原子「检查-抢占-发奖」通用闭环

多数限次/资金玩法遵循同一模板（以红包抢份额为例）：

```mermaid
flowchart TD
    S[检查: 读当前值] --> C{CAS/限次 抢占}
    C -- 抢占成功 --> D[条件扣款: gold>=cost?]
    C -- 抢占失败 --> X[返回失败]
    D -- 余额足够 --> E[发奖/入账]
    D -- 余额不足 --> R[原子退款回滚]
    E --> F[提交 commit]
    R --> F
```

**关键点**：任一步失败即原子退款回滚，不产生半状态。对应原语 `syscfg_claim_slot` / `syscfg_spend` / `deduct_player_gold_if`，见 [09 章](./09-关键函数与算法详解.md)。

---

## 6. 数据流分层总览

```
用户指令
   │
   ▼
main.py (XiuXianPlugin) ── 薄包装，转发到 Handler
   │
   ▼
handlers/* (带 @player_required 守卫)
   │  委托业务
   ▼
core/* / managers/* (业务演算 + 原子操作编排)
   │  读写
   ▼
data/* (DataBase + DatabaseExtended + 写门闸)
   │
   ▼
SQLite (WAL, 单共享连接, BEGIN IMMEDIATE 事务)
```
