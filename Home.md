**[Главная](Home)** · [English](Home-en) · [中文](Home-zh)

---

# AI Assistant for LibreOffice — wiki

AI-агент с доступом к документу для LibreOffice: **читает и редактирует документы сам** —
по запросу обычным языком строит диаграммы и сводные таблицы, пишет формулы, правит текст.
Работает в Writer и Calc, интерфейс на русском, английском и китайском.

> ⚠ **Приватность:** в агентном режиме и при включённом контексте содержимое документа
> уходит выбранному AI-провайдеру — модель видит ПДн из ваших документов. Обезличьте
> документ заранее: [Incognito Web](https://iustitia.tech/incognito/demo/) ·
> [Incognito Desktop](https://iustitia.tech/incognito/).

## С чего начать

1. Установите расширение — см. [README ▸ Установка](https://github.com/TDots9791/LibreOffice-AI-Assistent#установка)
   (Сервис ▸ Управление расширениями ▸ Добавить → `.oxt` → перезапуск LibreOffice).
2. **AI-ассистент ▸ Настройки…** — выберите пресет (Z.ai, Claude, OpenAI, Gemini,
   Ollama и др. — всего 17), вставьте ключ, **Test connection** → **Save**.
3. **AI-ассистент ▸ Открыть панель…** — панель прижмётся к правой колонке окна.
4. Пишите запрос: «построй график по столбцам B:D», «сделай сводную таблицу продаж
   по менеджерам», «улучши второй абзац». Галочка **«Работать с документом (агент)»**
   включает агентный режим — модель сама читает и правит документ.

## Справочник

- **[Инструменты агента](Agent-Tools)** — полный список инструментов (Calc и Writer),
  их параметры и примеры запросов: [English](Agent-Tools-en) · [中文](Agent-Tools-zh).
- Подробное описание возможностей, провайдеров и безопасности — в
  [README](https://github.com/TDots9791/LibreOffice-AI-Assistent#readme)
  ([English](https://github.com/TDots9791/LibreOffice-AI-Assistent/blob/main/README.en.md),
  [中文](https://github.com/TDots9791/LibreOffice-AI-Assistent/blob/main/README.zh-CN.md)).
- Проблемы и пожелания — [Issues](https://github.com/TDots9791/LibreOffice-AI-Assistent/issues).

## Полезно знать

- Каждая правка агента — обычная операция LibreOffice: откат через **Ctrl+Z**.
- До 12 ходов агента на запрос (настраивается, `agent_max_steps` в config.json).
- Ключи хранятся только локально (config.json, права 0600).
- Протестировано: Linux, LibreOffice 26.8.1.1 (flatpak). Windows/macOS — установка
  поддерживается через Extension Manager.
