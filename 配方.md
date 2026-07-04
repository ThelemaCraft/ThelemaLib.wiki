# T系列 Recipe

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

# 配方示例

```json
{
  "type": "thelemalib:t_shapeless",
  "ingredients": [
    { "item": "minecraft:stick" }
  ],
  "result": { "id": "minecraft:stick" }, // 物品模板，不写时使用 thelemalib:no_template
  "handle": [
    // 上下文初始化：
    // 输入列表inputs(含全部的输入物品)
    // 输出列表outputs(0号位为物品模板)
    // 当前选中物品current(初始选中物品模板)
    { "type": "modify_count", "op": "+", "value": 1 }  // 当前选中物品的数量+1，即 stick 数量变为2
  ]
}
```

result为空，默认使用使用 thelemalib:no_template