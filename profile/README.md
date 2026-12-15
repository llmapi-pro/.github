# LLMAPI (`llmapi.pro`)

**Reliable, low-latency Anthropic & OpenAI-compatible API gateway built for AI coding workflows.**  
专为 AI 编程工作流打造的低延迟、高可用 Claude / OpenAI / Gemini 兼容 API 网关。

[Website](https://llmapi.pro) · [Documentation](https://llmapi.pro/docs) · [Claude Code Setup](https://llmapi.pro/docs/claude-code) · [Models & Pricing](https://llmapi.pro/plans) · [Blog & Guides](https://llmapi.pro/blog) · [`llms.txt`](https://llmapi.pro/llms.txt)

---

## Quick Start (Claude Code / Anthropic SDK)

```bash
export ANTHROPIC_BASE_URL="https://llmapi.pro"
export ANTHROPIC_AUTH_TOKEN="your-llmapi-key"
claude
```

Works out-of-the-box with **Claude Code**, **Codex CLI**, **Cursor**, **Cline**, **Roo Code**, **Cherry Studio**, **Antigravity**, **OpenCode**, and **Hermes Agent**.

## Supported Protocols & Clients

| Client / SDK | Protocol | Setup Guide |
|---|---|---|
| **Claude Code CLI** | Anthropic Messages (`/v1/messages`) | [Claude Code Guide](https://llmapi.pro/docs/claude-code) · [`claude-code-setup`](https://github.com/llmapi-pro/claude-code-setup) |
| **Codex CLI / OpenAI SDK** | OpenAI Responses & Chat (`/v1/responses`, `/v1/chat/completions`) | [API Setup Tool](https://llmapi.pro/tools/api-setup) |
| **Cursor / Cline / Roo Code** | Anthropic / OpenAI-compatible | [Integrations](https://llmapi.pro/integrations) · [`ai-coding-api-configs`](https://github.com/97wow/ai-coding-api-configs) |
| **Antigravity / Cherry Studio** | Multi-model routing | [Antigravity Docs](https://llmapi.pro/docs/antigravity) |
| **Hermes Agent** | Anthropic Messages | [`hermes-setup`](https://github.com/llmapi-pro/hermes-setup) |

## Open-Source Repositories

| Repository | Description |
|---|---|
| [`claude-code-setup`](https://github.com/llmapi-pro/claude-code-setup) | One-line installer and bilingual setup guide for Claude Code CLI |
| [`awesome-claude-code-china`](https://github.com/llmapi-pro/awesome-claude-code-china) | Curated Claude Code resources, tools, and guides for Chinese developers |
| [`claude-md-templates`](https://github.com/llmapi-pro/claude-md-templates) | Opinionated `CLAUDE.md` templates for Next.js, FastAPI, Go, Express |
| [`claude-next`](https://github.com/llmapi-pro/claude-next) | One-key handoff for deep Claude Code sessions |
| [`hermes-setup`](https://github.com/llmapi-pro/hermes-setup) | One-shot setup for using llmapi as Hermes Agent backend |
| [`journal`](https://github.com/llmapi-pro/journal) | Production engineering notes, protocol patches, and postmortems from running llmapi.pro |
| [`97wow/ai-coding-api-configs`](https://github.com/97wow/ai-coding-api-configs) | Copy-pasteable API configs & troubleshooting matrix for Claude Code, Codex, Cursor, Cline |

---

Need help or enterprise/team seats? Visit [llmapi.pro/plans](https://llmapi.pro/plans) or contact `support@llmapi.pro`.
