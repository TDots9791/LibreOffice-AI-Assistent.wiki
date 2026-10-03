**[Home (Русский)](Home)** · **[Home (English)](Home-en)** · [Home (中文)](Home-zh)

---

# AI Assistant for LibreOffice — wiki

An AI agent with access to the document for LibreOffice: **it reads and edits documents
by itself** — builds charts and pivot tables, writes formulas, edits text from a
plain-language request. Works in Writer and Calc; the UI speaks Russian, English and
Chinese.

> ⚠ **Privacy:** in agent mode and whenever document context is enabled, the document
> content is sent to the selected AI provider — the model sees personal data from your
> documents. De-identify the document first: [Incognito Web](https://iustitia.tech/incognito/demo/)
> · [Incognito Desktop](https://iustitia.tech/incognito/).

## Getting started

1. Install the extension — see the [README ▸ Installation](https://github.com/TDots9791/LibreOffice-AI-Assistent#installation)
   (Tools ▸ Extension Manager ▸ Add → the `.oxt` file → restart LibreOffice).
2. **AI Assistant ▸ Settings…** — pick a preset (Z.ai, Claude, OpenAI, Gemini, Ollama
   and more — 17 in total), paste your key, **Test connection** → **Save**.
3. **AI Assistant ▸ Open Panel…** — the panel docks over the right-hand column.
4. Just ask: “build a chart from columns B:D”, “make a pivot table of sales by manager”,
   “improve the second paragraph”. The **“Work with the document (agent)”** checkbox
   enables agent mode — the model reads and edits the document on its own.

## Reference

- **[Agent tools](Agent-Tools-en)** — the full list of tools (Calc and Writer), their
  parameters and example requests: [Русский](Agent-Tools) · [中文](Agent-Tools-zh).
- Full description of features, providers and security — in the
  [README](https://github.com/TDots9791/LibreOffice-AI-Assistent#readme)
  ([Русский](https://github.com/TDots9791/LibreOffice-AI-Assistent/blob/main/README.md),
  [中文](https://github.com/TDots9791/LibreOffice-AI-Assistent/blob/main/README.zh-CN.md)).
- Issues and ideas — [Issues](https://github.com/TDots9791/LibreOffice-AI-Assistent/issues).

## Good to know

- Every agent edit is an ordinary LibreOffice operation: undo with **Ctrl+Z**.
- Up to 12 agent steps per request (configurable, `agent_max_steps` in config.json).
- Keys are stored locally only (config.json, permissions 0600).
- Tested on Linux, LibreOffice 26.8.1.1 (flatpak). Windows/macOS — installation via the
  Extension Manager is supported.
