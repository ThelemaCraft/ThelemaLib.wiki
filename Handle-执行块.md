# Handle 执行块

`handle` 是一个操作列表，按顺序执行。每个操作都是一个 JSON 对象，通过 `type` 字段指定操作类型。

---

## 元信息字段

以下字段可用于控制操作的执行上下文，**所有操作都支持**：

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `range` | string | 否 | `"inputs"` | 搜索范围：`"inputs"` / `"outputs"` / `"both"` |
| `input` | object/array | 否 | - | 通过条件匹配从池中选择输入物品 |
| `input_new_item` | object | 否 | - | 直接创建新物品作为输入（优先级最高） |

**优先级**：`input_new_item` > `input` > `ctx.current`