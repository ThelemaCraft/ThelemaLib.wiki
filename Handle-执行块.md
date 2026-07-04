`handle` 是一个操作列表，按顺序执行。每个操作都是一个 JSON 对象，通过 `type` 字段指定操作类型。

---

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
```json

```markdown
## 操作列表

### 指针与输出控制

| 操作 | 说明 |
|------|------|
| `set_current` | 将选中物品设为当前执行对象 |
| `copy_to_set_current` | 将选中物品的**副本**设为当前执行对象 |
| `set_result` | 将当前执行对象设为最终输出（**必须调用才生效**） |
| `add_result` | 将当前执行对象插入输出列表指定位置 |
| `copy_to_add_result` | 将选中物品的**副本**插入输出列表指定位置 |

```json
{ "type": "set_current" }
{ "type": "set_result" }
{ "type": "add_result", "pos": "head" }
```
- `pos`: `"head"` / `"tail"` / 数字索引


### 分支控制

| 操作 | 说明 |
|------|------|
| `branch` | 条件匹配则执行 `true` 分支，否则执行 `false` 分支 |
| `branch_sync` | 匹配后将选中物品设为当前执行对象，再执行 `true` 分支 |
| `branch_sync_with_copy` | 同上，但设为副本 |

```json
{
  "type": "branch",
  "condition": { "type": "tag", "tag": "minecraft:planks" },
  "true": [ { "type": "modify_count", "op": "+", "value": 1 } ],
  "false": [ { "type": "modify_count", "op": "-", "value": 1 } ]
}
```


### 数值修改

| 操作 | 说明 |
|------|------|
| `modify_damage` | 修改耐久损耗值 |
| `modify_max_damage` | 修改最大耐久值 |
| `modify_count` | 修改数量（限制在 1 ~ 最大堆叠数） |

```json
{ "type": "modify_max_damage", "op": "*", "value": 1.2 }
```
- `op`: `+` `-` `*` `/` `=`（别名：`add` `sub` `muti` `multiple` `divide` `set`）


### 属性修改（盔甲/工具）

| 操作 | 属性 |
|------|------|
| `modify_armor` | `ARMOR` |
| `modify_armor_toughness` | `ARMOR_TOUGHNESS` |
| `modify_attack_damage` | `ATTACK_DAMAGE` |
| `modify_attack_speed` | `ATTACK_SPEED` |

```json
{ "type": "modify_armor", "slot": "auto", "op": "+", "value": 1 }
```
- `slot`: `"auto"` / `"head"` / `"chest"` / `"legs"` / `"feet"` / `"body"` / `"mainhand"` / `"offhand"` / `"hand"` / `"any"`


### 数据组件操作

| 操作 | 说明 |
|------|------|
| `copy_data_component` | 从源物品复制组件到目标物品 |
| `remove_data_component` | 移除指定组件 |

```json
{
  "type": "copy_data_component",
  "source": { "input": { "type": "tag", "tag": "minecraft:planks" } },
  "target": { "input_new_item": { "id": "minecraft:dirt" } },
  "key": ["minecraft:custom_name"]
}
```


### NBT 操作

| 操作 | 说明 |
|------|------|
| `modify_custom_data` | 修改 `CUSTOM_DATA` 组件 |
| `remove_custom_data` | 移除 `CUSTOM_DATA` 中的键 |
| `modify_block_entity_data` | 修改 `BLOCK_ENTITY_DATA`（放置后保留） |
| `remove_block_entity_data` | 移除 `BLOCK_ENTITY_DATA` 中的键 |

```json
{ "type": "modify_custom_data", "key": "my_key", "op": "=", "value": true }
```


### 反馈

| 操作 | 说明 |
|------|------|
| `rename` | 重命名物品 |
| `sound` | 播放音效 |

```json
{ "type": "rename", "text": "§6§l超级盔甲" }
{ "type": "sound", "sound_id": "minecraft:entity.slime.squish", "volume": 1.0 }
```


## 条件系统

`condition` 支持以下类型，所有条件支持 `reverse: true` 取反：

| 类型 | 说明 |
|------|------|
| `tag` | 匹配标签 |
| `item_id` | 匹配物品 ID |
| `damage` | 比较耐久损耗 |
| `max_damage` | 比较最大耐久 |
| `custom_data` | 比较 `CUSTOM_DATA` 中的 NBT |
| `block_entity_data` | 比较 `BLOCK_ENTITY_DATA` 中的 NBT |
| `random` | 随机概率，`chance` 取值 0~1 |

```json
{ "type": "tag", "tag": "minecraft:planks" }
{ "type": "custom_data", "key": "level", "op": "=", "value": 5 }
{ "type": "random", "chance": 0.5 }
```


## 注意事项

- `set_result` **必须调用**才能输出修改后的物品
- `branch_sync` 会自动设置 `ctx.current`，无需再调用 `set_current`
- 若不提供 `handle`，配方行为与原版一致
```