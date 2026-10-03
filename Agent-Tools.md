**Справочник → [Инструменты агента](Agent-Tools)** · [English](Agent-Tools-en) · [中文](Agent-Tools-zh)

---

# Инструменты агента

В агентном режиме (галочка «Работать с документом») модель получает этот набор
инструментов и вызывает их сама; результат каждого вызова возвращается модели.
Ошибочные аргументы не ломают работу — модель получает текст ошибки и исправляется.
Все правки откатываются через **Ctrl+Z**.

## Calc

| Инструмент | Параметры | Что делает |
|---|---|---|
| `calc_info` | — | листы книги, занятые диапазоны, активный лист |
| `read_range` | `range` (обяз.), `sheet`, `formulas`, `max_rows` | значения ячеек диапазона; опционально формулы |
| `write_range` | `range`, `values` (обяз.), `sheet` | запись 2D-массива значений (форма = форма диапазона) |
| `set_formula` | `range`, `formulas` (обяз.), `sheet` | формулы в диапазон (2D-массив строк) |
| `sort_range` | `range`, `keys` (обяз.), `has_header`, `sheet` | сортировка; keys = `[{"column": "B", "ascending": true}]` |
| `format_range` | `range` (обяз.), `sheet`, `bold`, `italic`, `bg_color`, `font_color`, `number_format` | форматирование (цвета в hex, формат типа `"0.00%"`) |
| `create_chart` | `data_range` (обяз.), `sheet`, `chart_type`, `title`, `position_cell` | диаграмма: column, bar, line, pie, area, scatter |
| `create_pivot` | `source_range` (обяз.), `source_sheet`, `row_fields`, `col_fields`, `data_fields`, `target_sheet`, `target_cell` | сводная таблица; data_fields = `[{"field": "Продажи", "function": "sum"}]`; функции: sum, count, average, min, max, product |
| `find_replace` | `find` (обяз.), `replace`, `sheet`, `all_sheets` | поиск и замена в ячейках |

## Writer

| Инструмент | Параметры | Что делает |
|---|---|---|
| `writer_info` | — | статистика: абзацы, символы, таблицы |
| `read_document` | `max_chars` | весь текст документа |
| `read_selection` | — | текущее выделение |
| `replace_selection` | `text` (обяз.) | заменить выделение новым текстом |
| `insert_at_cursor` | `text` (обяз.) | вставить текст в позицию курсора |
| `writer_find_replace` | `find` (обяз.), `replace` | поиск и замена по всему документу |

## Примеры запросов → действий агента

| Вы говорите | Агент делает |
|---|---|
| «построй график продаж по столбцам B:D» | `calc_info` → `read_range` → `create_chart(data_range="B1:D13", chart_type="column", title="Продажи")` |
| «сделай сводную: менеджеры в строках, суммы продаж» | `read_range` → `create_pivot(source_range="A1:F30", row_fields=["Менеджер"], data_fields=[{"field": "Продажи", "function": "sum"}])` |
| «выдели итоги жирным и добавь процентный формат в столбец E» | `format_range(range="E2:E20", number_format="0.00%")` → `format_range(range="A20:F20", bold=true)` |
| «переведи документ на английский» (Writer) | `read_document` → `replace_selection` / `insert_at_cursor` по частям |

## Ограничения

- Диапазон чтения/записи — не более 20 000 ячеек за один вызов (агент сам разобьёт на
  поддиапазоны).
- Результат вызова обрезается до 4000 символов (агент прочитает остаток поддиапазонами).
- Агентный режим требует провайдера с function calling (OpenAI-совместимые стили;
  Claude/Codex пока работают в обычном чат-режиме).
