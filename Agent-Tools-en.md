**Reference → [Agent tools](Agent-Tools-en)** · [Русский](Agent-Tools) · [中文](Agent-Tools-zh)

---

# Agent tools

In agent mode (the “Work with the document” checkbox) the model receives this set of
tools and calls them itself; the result of every call is returned to the model. Bad
arguments do not break anything — the model receives the error text and corrects itself.
All edits can be undone with **Ctrl+Z**.

## Calc

| Tool | Parameters | What it does |
|---|---|---|
| `calc_info` | — | workbook sheets, used ranges, active sheet |
| `read_range` | `range` (required), `sheet`, `formulas`, `max_rows` | cell values of a range; optionally formulas |
| `write_range` | `range`, `values` (required), `sheet` | write a 2D array of values (shape = range shape) |
| `set_formula` | `range`, `formulas` (required), `sheet` | formulas into a range (2D array of strings) |
| `sort_range` | `range`, `keys` (required), `has_header`, `sheet` | sorting; keys = `[{"column": "B", "ascending": true}]` |
| `format_range` | `range` (required), `sheet`, `bold`, `italic`, `bg_color`, `font_color`, `number_format` | formatting (hex colors, formats like `"0.00%"`) |
| `create_chart` | `data_range` (required), `sheet`, `chart_type`, `title`, `position_cell` | charts: column, bar, line, pie, area, scatter |
| `create_pivot` | `source_range` (required), `source_sheet`, `row_fields`, `col_fields`, `data_fields`, `target_sheet`, `target_cell` | pivot table; data_fields = `[{"field": "Sales", "function": "sum"}]`; functions: sum, count, average, min, max, product |
| `find_replace` | `find` (required), `replace`, `sheet`, `all_sheets` | find and replace in cells |

## Writer

| Tool | Parameters | What it does |
|---|---|---|
| `writer_info` | — | statistics: paragraphs, characters, tables |
| `read_document` | `max_chars` | the full text of the document |
| `read_selection` | — | the current selection |
| `replace_selection` | `text` (required) | overwrite the selection with new text |
| `insert_at_cursor` | `text` (required) | insert text at the cursor position |
| `writer_find_replace` | `find` (required), `replace` | find and replace across the document |

## Example requests → agent actions

| You say | The agent does |
|---|---|
| “build a sales chart from columns B:D” | `calc_info` → `read_range` → `create_chart(data_range="B1:D13", chart_type="column", title="Sales")` |
| “make a pivot: managers in rows, sum of sales” | `read_range` → `create_pivot(source_range="A1:F30", row_fields=["Manager"], data_fields=[{"field": "Sales", "function": "sum"}])` |
| “make the totals bold and add a percent format to column E” | `format_range(range="E2:E20", number_format="0.00%")` → `format_range(range="A20:F20", bold=true)` |
| “translate the document into English” (Writer) | `read_document` → `replace_selection` / `insert_at_cursor` in parts |

## Limits

- A single read/write call covers at most 20,000 cells (the agent splits the range into
  subranges by itself).
- A tool result is truncated to 4,000 characters (the agent reads the rest in subranges).
- Agent mode requires a provider with function calling (OpenAI-compatible styles;
  Claude/Codex currently run in plain chat mode).
