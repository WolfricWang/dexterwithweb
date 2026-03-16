# Dexter 🤖

Dexter is an autonomous financial research agent that thinks, plans, and learns as it works. It performs analysis using task planning, self-reflection, and real-time market data. Think Claude Code, but built specifically for financial research.

<img width="1098" height="659" alt="Screenshot 2026-01-21 at 5 25 10 PM" src="https://github.com/user-attachments/assets/3bcc3a7f-b68a-4f5e-8735-9d22196ff76e" />

## Table of Contents

- [👋 Overview](#-overview)
- [✨ Recent Optimizations](#-recent-optimizations)（本项目近期优化）
- [✅ Prerequisites](#-prerequisites)
- [💻 How to Install](#-how-to-install)
- [🚀 How to Run](#-how-to-run) (CLI + Web UI)
- [📊 How to Evaluate](#-how-to-evaluate)
- [🐛 How to Debug](#-how-to-debug)
- [📱 How to Use with WhatsApp](#-how-to-use-with-whatsapp)
- [🤝 How to Contribute](#-how-to-contribute)
- [📄 License](#-license)


## 👋 Overview

Dexter takes complex financial questions and turns them into clear, step-by-step research plans. It runs those tasks using live market data, checks its own work, and refines the results until it has a confident, data-backed answer.  

**Key Capabilities:**
- **Intelligent Task Planning**: Automatically decomposes complex queries into structured research steps
- **Autonomous Execution**: Selects and executes the right tools to gather financial data
- **Self-Validation**: Checks its own work and iterates until tasks are complete
- **Real-Time Financial Data**: Access to income statements, balance sheets, and cash flow statements
- **Safety Features**: Built-in loop detection and step limits to prevent runaway execution

[![Twitter Follow](https://img.shields.io/twitter/follow/virattt?style=social)](https://twitter.com/virattt) [![Discord](https://img.shields.io/badge/Discord-Join%20Server-5865F2?style=social&logo=discord)](https://discord.gg/jpGHv2XB6T)

<img width="1042" height="638" alt="Screenshot 2026-02-18 at 12 21 25 PM" src="https://github.com/user-attachments/assets/2a6334f9-863f-4bd2-a56f-923e42f4711e" />


## ✨ Recent Optimizations

基于 [CHANGELOG.md](CHANGELOG.md) 记录，本项目在 Web UI 与运维方面做了以下优化：

| 日期 | 优化内容 |
|------|----------|
| **2026-03-04** | **用户权限系统**：支持 `admin` / `user` 角色，admin 可管理用户与 API Key，user 仅对话与切换模型；**扩展模型列表**：OpenAI/OpenRouter 预设增加 GPT-4o、Gemini、Kimi、Qwen、Claude、DeepSeek 等，并支持自定义模型 ID；**OpenRouter 路由修复**：自定义模型名（如 `google/gemini-3.1-pro-preview`）不再报 "model id invalid"；**Bun 超时修复**：`idleTimeout` 设为 255 秒，避免 LLM 长响应被截断。 |
| **2026-03-03** | **中英双语 i18n**：完整国际化（`locales.ts` + `useI18n()`），默认英文，可切换 中文/EN，语言偏好持久化。 |
| **2026-03-02** | **登录与用户管理**：登录页、默认账号 `admin`/`admin123`、SHA-256 密码存储、24h Token、多用户对话隔离；**亮色/暗色主题**：顶栏切换、偏好持久化、全组件适配；**新建对话 Bug 修复**：`sessionId` 变化时正确清空/加载会话。 |

**部署与运维**（详见 CHANGELOG）：

- **Nginx 反代**：与现有站点共用 80 端口，按 `server_name` 分流，示例配置见 `nginx-dexter.conf.example`。
- **后台运行**：使用 `screen` + 日志输出到 `dexter.log`，断开 SSH 不退出。
- **配置要点**：`WEB_PORT`、`WEB_CORS_ORIGINS`（域名访问时）、`.dexter/web-users.json` 用户数据、默认登录 `admin` / `admin123`。

## ✅ Prerequisites

- [Bun](https://bun.com) runtime (v1.0 or higher)
- OpenAI API key (get [here](https://platform.openai.com/api-keys))
- Financial Datasets API key (get [here](https://financialdatasets.ai))
- Exa API key (get [here](https://exa.ai)) - optional, for web search

#### Installing Bun

If you don't have Bun installed, you can install it using curl:

**macOS/Linux:**
```bash
curl -fsSL https://bun.com/install | bash
```

**Windows:**
```bash
powershell -c "irm bun.sh/install.ps1|iex"
```

After installation, restart your terminal and verify Bun is installed:
```bash
bun --version
```

## 💻 How to Install

1. Clone the repository:
```bash
git clone https://github.com/virattt/dexter.git
cd dexter
```

2. Install dependencies with Bun:
```bash
bun install
```

3. Set up your environment variables:
```bash
# Copy the example environment file
cp env.example .env

# Edit .env and add your API keys (if using cloud providers)
# OPENAI_API_KEY=your-openai-api-key
# ANTHROPIC_API_KEY=your-anthropic-api-key (optional)
# GOOGLE_API_KEY=your-google-api-key (optional)
# XAI_API_KEY=your-xai-api-key (optional)
# OPENROUTER_API_KEY=your-openrouter-api-key (optional)

# Institutional-grade market data for agents; AAPL, NVDA, MSFT are free
# FINANCIAL_DATASETS_API_KEY=your-financial-datasets-api-key

# (Optional) If using Ollama locally
# OLLAMA_BASE_URL=http://127.0.0.1:11434

# Web Search (Exa preferred, Tavily fallback)
# EXASEARCH_API_KEY=your-exa-api-key
# TAVILY_API_KEY=your-tavily-api-key

# Web UI server port (default 3002)
# WEB_PORT=3002
```

## 🚀 How to Run

### CLI (interactive)

Run Dexter in interactive mode:
```bash
bun start
```

Or with watch mode for development:
```bash
bun dev
```

### Web UI

Dexter includes a web chat interface with login, multi-turn conversations, model/settings, and i18n (English / 简体中文).

**Production (single process, serves API + static frontend):**
```bash
# Build frontend once
bun run web:build

# Start server (default port 3002, set WEB_PORT in .env to change)
bun run web
```

Then open `http://localhost:3002` in your browser. Create a user in **Settings → Users** if needed (no default account hint in UI).

**Development (hot reload for frontend):**
```bash
# Terminal 1: backend
bun run web

# Terminal 2: Vite dev server
bunx --bun vite --config src/web/client/vite.config.ts
```

Open `http://localhost:5173`; API calls are proxied to the backend. See [CHANGELOG.md](CHANGELOG.md) for the full development and maintenance guide.

## 📊 How to Evaluate

Dexter includes an evaluation suite that tests the agent against a dataset of financial questions. Evals use LangSmith for tracking and an LLM-as-judge approach for scoring correctness.

**Run on all questions:**
```bash
bun run src/evals/run.ts
```

**Run on a random sample of data:**
```bash
bun run src/evals/run.ts --sample 10
```

The eval runner displays a real-time UI showing progress, current question, and running accuracy statistics. Results are logged to LangSmith for analysis.

## 🐛 How to Debug

Dexter logs all tool calls to a scratchpad file for debugging and history tracking. Each query creates a new JSONL file in `.dexter/scratchpad/`.

**Scratchpad location:**
```
.dexter/scratchpad/
├── 2026-01-30-111400_9a8f10723f79.jsonl
├── 2026-01-30-143022_a1b2c3d4e5f6.jsonl
└── ...
```

Each file contains newline-delimited JSON entries tracking:
- **init**: The original query
- **tool_result**: Each tool call with arguments, raw result, and LLM summary
- **thinking**: Agent reasoning steps

**Example scratchpad entry:**
```json
{"type":"tool_result","timestamp":"2026-01-30T11:14:05.123Z","toolName":"get_income_statements","args":{"ticker":"AAPL","period":"annual","limit":5},"result":{...},"llmSummary":"Retrieved 5 years of Apple annual income statements showing revenue growth from $274B to $394B"}
```

This makes it easy to inspect exactly what data the agent gathered and how it interpreted results.

## 📱 How to Use with WhatsApp

Chat with Dexter through WhatsApp by linking your phone to the gateway. Messages you send to yourself are processed by Dexter and responses are sent back to the same chat.

**Quick start:**
```bash
# Link your WhatsApp account (scan QR code)
bun run gateway:login

# Start the gateway
bun run gateway
```

Then open WhatsApp, go to your own chat (message yourself), and ask Dexter a question.

For detailed setup instructions, configuration options, and troubleshooting, see the [WhatsApp Gateway README](src/gateway/channels/whatsapp/README.md).

## 🤝 How to Contribute

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

**Important**: Please keep your pull requests small and focused.  This will make it easier to review and merge.


## 📄 License

This project is licensed under the MIT License.
