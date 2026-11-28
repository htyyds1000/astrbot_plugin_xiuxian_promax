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
