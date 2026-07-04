# `handle` 执行块

`handle` 是一个操作列表，按顺序执行。每个操作通过 `type` 字段指定操作类型。

## 配方上下文

每个 `handle` 操作都运行在以下上下文中：

| 字段 | 类型 | 说明 |
|------|------|------|
| `inputs` | `List<ItemStack>` | 全部输入物品 |
| `outputs` | `List<ItemStack>` | 输出列表，0号位为物品模板 |
| `current` | `ItemStack` | 当前选中物品，初始为物品模板 |

## 元信息字段

可写在任意执行块

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `range` | string | 否 | `"inputs"` | 确定搜索范围：`"inputs"` / `"outputs"` / `"both"` |
| `input` | object/array | 否 | - | 从搜索范围条件匹配以选择物品作为执行项的输入，匹配多个，随机选一个 |
| `input_new_item` | object | 否 | - | 直接创建新物品作为执行项的输入 |

**优先级**：`input_new_item` > `input` > `ctx.current`(初始化时默认输入模板)

```json
{
  // 从输入列表，输出列表选择属于thelemalib:any_armor的盔甲物品，若有多个盔甲物品，随机选一个
  "range": "both",
  "input": { "type": "tag", "tag": "thelemalib:any_armor" }
},
{
  // 创建 2颗钻石，作为输入
  "input_new_item": { "id": "minecraft:diamond", "count": 2 }
}
```

---

### 指针与输出控制

| 操作 | 参数 | 说明 |
|------|------|------|
| `set_current` | - | 把输入设为当前执行对象 |
| `copy_to_set_current` | - | 把输入的**副本**设为当前执行对象 |
| `set_result` | - | 把当前执行对象设为输出（0号位） |
| `add_result` | `pos`: `"head"` / `"tail"` / 数字索引 | 把当前执行对象插入输出列表指定位置 |
| `copy_to_add_result` | `pos`: `"head"` / `"tail"` / 数字索引 | 把当前执行对象的**副本**插入输出列表指定位置 |


### 分支控制

| 操作 | 参数 | 说明 |
|------|------|------|
| `branch` | `condition`, `true`, `false` | 匹配成功则执行 `true` 分支，否则执行 `false` 分支 |
| `branch_with_set_current` | `condition`, `true`, `false` | 匹配后将**选中物品**，匹配成功则执行 `true` 分支，否则执行 `false` 分支 |
| `branch_with_copy_to_set_result` | `condition`, `true`, `false` | 匹配后将**复制物品再选中**，匹配成功则执行 `true` 分支，否则执行 `false` 分支|

```json
{
  "type": "branch",
  "condition": { "type": "tag", "tag": "minecraft:planks" },
  "true": [ { "type": "modify_count", "op": "+", "value": 1 } ],
  "false": [ { "type": "modify_count", "op": "-", "value": 1 } ]
}
```


### 数值修改

| 操作 | 参数 | 说明 |
|------|------|------|
| `modify_damage` | `op`, `value` | 修改耐久损耗值 |
| `modify_max_damage` | `op`, `value` | 修改最大耐久值 |
| `modify_count` | `op`, `value` | 修改数量（限制在 1 ~ 最大堆叠数） |

- `op`: `+` `-` `*` `/` `=`（别名：`add` `sub` `muti` `multiple` `divide` `set`）


### 属性修改（盔甲/工具）

| 操作 | 参数 | 说明 |
|------|------|------|
| `modify_armor` | `slot`, `op`, `value` | 修改盔甲值 |
| `modify_armor_toughness` | `slot`, `op`, `value` | 修改盔甲韧性 |
| `modify_attack_damage` | `slot`, `op`, `value` | 修改攻击伤害 |
| `modify_attack_speed` | `slot`, `op`, `value` | 修改攻击速度 |

- `op`: 同数值修改
- `slot`: 属性生效的装备槽位
  - `"auto"`：自动检测（仅对盔甲有效）
  - `"head"` / `"chest"` / `"legs"` / `"feet"` / `"body"`
  - `"mainhand"` / `"offhand"` / `"hand"`
  - `"any"`：所有槽位

```json
{ "type": "modify_armor", "slot": "auto", "op": "+", "value": 1 }
```

### 数据组件操作

| 操作 | 参数 | 说明 |
|------|------|------|
| `copy_data_component` | `source`, `target`, `key`, `copy_all` | 从源物品复制组件到目标物品 |
| `remove_data_component` | `key`, `remove_all` | 移除指定组件 |

- `source` / `target`: 指定源和目标物品，格式同元信息字段（支持 `input` / `input_new_item`），不指定则默认为当前执行对象
- `key`: 要操作的组件 ID 列表（字符串数组）
- `copy_all` / `remove_all`: 是否复制/移除所有组件（布尔值，慎用）

```json
{
  "type": "copy_data_component",
  "source": { "input": { "type": "tag", "tag": "minecraft:planks" } },
  "target": { "input_new_item": { "id": "minecraft:dirt" } },
  "key": ["minecraft:custom_name"]
}
```

### NBT 操作

| 操作 | 参数 | 说明 |
|------|------|------|
| `modify_custom_data` | `key`, `op`, `value` | 修改 `CUSTOM_DATA` 组件 |
| `remove_custom_data` | `key` | 移除 `CUSTOM_DATA` 中的键 |
| `modify_block_entity_data` | `key`, `op`, `value` | 修改 `BLOCK_ENTITY_DATA`（放置后保留） |
| `remove_block_entity_data` | `key` | 移除 `BLOCK_ENTITY_DATA` 中的键 |

- `key`: NBT 路径，支持点分隔（如 `"player.hp"`）
- `op`: `=`（赋值）/ `+` `-` `*` `/`（数值运算）
- `value`: 要设置的值（布尔/数字/字符串）

```json
{ "type": "modify_custom_data", "key": "my_key", "op": "=", "value": true }
```

### `rename`

| 操作 | 参数 | 说明 |
|------|------|------|
| `rename` | `text` | 重命名物品 |

- `text`: 新名称（支持颜色代码）

```json
{ "type": "rename", "text": "§6§l超级盔甲" }
```

### `sound`

| 操作 | 参数 | 说明 |
|------|------|------|
| `sound` | `sound_id`, `volume`, `pitch` | 播放音效 |

- `sound_id`: 音效 ID
- `volume`: 音量，默认 1.0
- `pitch`: 音调，默认 1.0

```json
{ "type": "sound", "sound_id": "minecraft:entity.slime.squish", "volume": 1.0 }
```

