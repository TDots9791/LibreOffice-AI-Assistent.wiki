**参考 → [智能体工具](Agent-Tools-zh)** · [Русский](Agent-Tools) · [English](Agent-Tools-en)

---

# 智能体工具

在智能体模式下（勾选“操作文档”），模型会获得这组工具并自行调用；每次调用的结果都
会返回给模型。参数错误不会破坏任何东西——模型会收到错误文本并自行修正。所有编辑
均可通过 **Ctrl+Z** 撤销。

## Calc

| 工具 | 参数 | 作用 |
|---|---|---|
| `calc_info` | — | 工作簿的工作表、已用区域、活动工作表 |
| `read_range` | `range`（必填）、`sheet`、`formulas`、`max_rows` | 读取区域的单元格值；可选公式 |
| `write_range` | `range`、`values`（必填）、`sheet` | 将二维值数组写入区域（形状=区域形状） |
| `set_formula` | `range`、`formulas`（必填）、`sheet` | 向区域写入公式（二维字符串数组） |
| `sort_range` | `range`、`keys`（必填）、`has_header`、`sheet` | 排序；keys = `[{"column": "B", "ascending": true}]` |
| `format_range` | `range`（必填）、`sheet`、`bold`、`italic`、`bg_color`、`font_color`、`number_format` | 格式化（十六进制颜色、`"0.00%"` 等格式） |
| `create_chart` | `data_range`（必填）、`sheet`、`chart_type`、`title`、`position_cell` | 图表：柱形、条形、折线、饼图、面积、散点 |
| `create_pivot` | `source_range`（必填）、`source_sheet`、`row_fields`、`col_fields`、`data_fields`、`target_sheet`、`target_cell` | 数据透视表；data_fields = `[{"field": "销售额", "function": "sum"}]`；函数：sum、count、average、min、max、product |
| `find_replace` | `find`（必填）、`replace`、`sheet`、`all_sheets` | 在单元格中查找替换 |

## Writer

| 工具 | 参数 | 作用 |
|---|---|---|
| `writer_info` | — | 统计：段落、字符、表格数量 |
| `read_document` | `max_chars` | 文档全文 |
| `read_selection` | — | 当前选区 |
| `replace_selection` | `text`（必填） | 用新文本覆盖选区 |
| `insert_at_cursor` | `text`（必填） | 在光标位置插入文本 |
| `writer_find_replace` | `find`（必填）、`replace` | 全文档查找替换 |

## 请求示例 → 智能体动作

| 您说 | 智能体做 |
|---|---|
| “根据 B:D 列构建销售图表” | `calc_info` → `read_range` → `create_chart(data_range="B1:D13", chart_type="column", title="销售额")` |
| “生成数据透视表：经理在行，销售额求和” | `read_range` → `create_pivot(source_range="A1:F30", row_fields=["经理"], data_fields=[{"field": "销售额", "function": "sum"}])` |
| “把合计行加粗，并给 E 列加百分比格式” | `format_range(range="E2:E20", number_format="0.00%")` → `format_range(range="A20:F20", bold=true)` |
| “把文档翻译成英文” (Writer) | `read_document` → 分段 `replace_selection` / `insert_at_cursor` |

## 限制

- 单次读/写调用最多覆盖 20,000 个单元格（智能体会自行拆分为子区域）。
- 工具结果截断为 4,000 个字符（智能体会按子区域读取剩余部分）。
- 智能体模式需要支持 function calling 的服务商（OpenAI 兼容风格；Claude/Codex 目前
  以普通聊天模式运行）。
