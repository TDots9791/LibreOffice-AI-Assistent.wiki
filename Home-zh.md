**[Главная (Русский)](Home)** · [Home (English)](Home-en) · **[首页 (中文)](Home-zh)**

---

# AI Assistant for LibreOffice — 维基

可访问文档的 LibreOffice AI 智能体：**自行读取和编辑文档**——用自然语言请求即可构建
图表和数据透视表、写入公式、修改文本。支持 Writer 和 Calc，界面有俄语、英语和中文。

> ⚠ **隐私：** 在智能体模式下以及启用文档上下文时，文档内容会被发送到所选的 AI
> 服务商——模型会看到您文档中的个人信息。请提前对文档进行脱敏：
> [Incognito Web](https://iustitia.tech/incognito/demo/) ·
> [Incognito Desktop](https://iustitia.tech/incognito/)。

## 快速开始

1. 安装扩展 —— 见 [README ▸ 安装](https://github.com/TDots9791/LibreOffice-AI-Assistent#安装)
   （工具 ▸ 扩展管理器 ▸ 添加 → `.oxt` 文件 → 重启 LibreOffice）。
2. **AI 助手 ▸ 设置…** —— 选择预设（Z.ai、Claude、OpenAI、Gemini、Ollama 等，共 17 个），
   粘贴密钥，**Test connection** → **Save**。
3. **AI 助手 ▸ 打开面板…** —— 面板停靠在窗口右侧栏位置。
4. 直接提需求：“根据 B:D 列构建图表”、“按经理生成销售数据透视表”、“改进第二段”。
   勾选 **“操作文档（智能体）”** 启用智能体模式——模型会自行读取和编辑文档。

## 参考

- **[智能体工具](Agent-Tools-zh)** —— 完整的工具列表（Calc 和 Writer）、参数和请求示例：
  [Русский](Agent-Tools) · [English](Agent-Tools-en)。
- 功能、服务商和安全的详细说明 —— 见
  [README](https://github.com/TDots9791/LibreOffice-AI-Assistent#readme)
  ([Русский](https://github.com/TDots9791/LibreOffice-AI-Assistent/blob/main/README.md),
  [English](https://github.com/TDots9791/LibreOffice-AI-Assistent/blob/main/README.en.md))。
- 问题和建议 —— [Issues](https://github.com/TDots9791/LibreOffice-AI-Assistent/issues)。

## 小贴士

- 智能体的每次编辑都是普通的 LibreOffice 操作：**Ctrl+Z** 撤销。
- 每个请求最多 12 个智能体步骤（可在 config.json 中通过 `agent_max_steps` 配置）。
- 密钥仅保存在本地（config.json，权限 0600）。
- 已在 Linux、LibreOffice 26.8.1.1 (flatpak) 上测试。Windows/macOS —— 支持通过扩展
  管理器安装。
