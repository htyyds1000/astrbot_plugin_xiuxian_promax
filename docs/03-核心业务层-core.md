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
