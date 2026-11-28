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
