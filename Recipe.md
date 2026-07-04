# Recipe 系统

`thelemalib` 在原版配方的基础上，新增了一系列带有 `t_` 前缀的配方类型，包括：

- `t_shaped`（有序合成）
- `t_shapeless`（无序合成）
- `t_smelting`（熔炼）
- `t_blasting`（高炉）
- `t_smoking`（烟熏）
- `t_campfire_cooking`（营火）

这些配方保留了原版的所有字段（`ingredients`、`result`、`experience`、`cookingtime` 等），并额外增加了一个 **`handle`** 列表项。

**`handle` 的作用**：允许根据合成时的输入物品，动态决定输出结果。例如，可以修改物品的属性、添加 NBT、改变输出物品，甚至实现条件分支。

---

## 示例：一个简单的 `t_shapeless` 配方

```json
{
  "type": "thelemalib:t_shapeless",
  "ingredients": [
    { "tag": "thelemalib:any_armor" },
    { "item": "thrive:moss_callus" }
  ],
  "result": { "id": "minecraft:dirt" },
  "handle": [
    {
      "type": "branch_sync",
      "condition": [
        { "type": "tag", "tag": "thelemalib:any_armor" },
        { "type": "custom_data", "key": "thrive_moss", "op": "=", "value": true, "reverse": true }
      ],
      "true": [
        { "type": "modify_armor", "slot": "auto", "op": "+", "value": 1 },
        { "type": "modify_custom_data", "key": "thrive_moss", "op": "=", "value": true },
        { "type": "set_result" },
        { "type": "sound", "sound_id": "minecraft:entity.slime.squish" }
      ]
    }
  ]
}
```

在这个例子中：
- `result` 只是一个模板，实际输出由 `handle` 决定。
- `handle` 中的 `branch_sync` 会检测输入的盔甲是否已有 `thrive_moss` 标记。
- 如果没有，则为其增加护甲值、添加 NBT 标记，并播放音效，最终输出修改后的盔甲。

---

## 进一步了解

- **Handle 操作列表**：请参阅 [Handle 操作手册](handle-operations.md)（链接）
- **条件系统**：请参阅 [条件系统](conditions.md)（链接）

---

## 注意事项

- 所有 `t_` 配方都需要在 `type` 字段中指定正确的 `thelemalib:t_xxx`。
- `handle` 是可选字段，如果不提供，行为与原版配方相同。
- 输出必须通过 `set_result` 操作显式设置，否则将使用 `result` 中定义的物品。