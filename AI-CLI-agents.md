# CLI Agents

* 2021 [**openai/codex**](https://github.com/openai/codex) [Rust]: cloud (OpenAI+codex-1+codex-mini/AzureOpenAI/LiteLLM) or local (Ollama/LMStudio) [autonomous/multimodal] [$0-200/mo]
* 2023 [TheR1D/shell_gpt](https://github.com/TheR1D/shell_gpt) [Python]: local (Ollama) or OpenAI [**shell**/one-shot]
* 2023 [Aider-AI/aider](https://github.com/Aider-AI/aider) [Python]: local (Ollama/LiteLLM) or cloud (Anthropic/OpenAI/DeepSeek/Google) [agentic/autonomous/multimodal]
* 2023 [Significant-Gravitas/AutoGPT](https://github.com/significant-gravitas/autogpt) [Python]: local (Docker/Ollama) or cloud (OpenAI/Anthropic) [agentic/autonomous/multimodal] [$0-200/mo]
* 2024 [aws/amazon-q-developer-cli](https://github.com/aws/amazon-q-developer-cli) [Rust]: cloud (Anthropic) [chat] [$0-19/mo]
* 2024 [github/gh-copilot](https://github.com/github/gh-copilot) [TS]: cloud (OpenAI/Anthropic/Google/xAI) [chat/multimodal] [$0-39/mo] [models](https://docs.github.com/en/copilot/reference/ai-models/model-comparison)
* 2025 [smol-ai/developer](https://github.com/smol-ai/developer) [Python]: cloud (OpenAI/LiteLLM) or local (Ollama) [agentic/semi-autonomous/one-shot/multimodal]
* 2025 [block/goose](https://github.com/block/goose) [Rust/TS]: local (Ollama/LiteLLM) or cloud (Anthropic/OpenAI/Google) [agentic/autonomous]
* 2025 [**anomalyco/opencode**](https://github.com/anomalyco/opencode) [TS]: local (Ollama/LSP) or cloud (75+ providers/Zen) [agentic/autonomous/multimodal]
* 2025 [**anthropics/claude-code**](https://github.com/anthropics/claude-code) [Shell/Python/TS]: cloud (Anthropic) [agentic/autonomous/multi-modal] [$0-200/mo]
  - vibe coded
  - context bloat
  - v2.1.88 shipped Axios v1.14.1 (N.Korean Remote Access Trojan) live for 20 hours; Socket flagged this in 6 minutes...
  - leak own source code
  - stability/uptime issues
  - price go up
  - coding is solved?
* 2025 [All-Hands-AI/OpenHands](https://github.com/All-Hands-AI/OpenHands) [Python]: local (LiteLLM) or cloud (Anthropic/Google/DeepSeek/OpenAI) [agentic/autonomous/multimodal]
* 2025 [**google-gemini/gemini-cli**](https://github.com/google-gemini/gemini-cli) [TS]: cloud (Google) [agentic/autonomous/multimodal] [$0-45/mo]
* 2025 [cline/cline](https://github.com/cline/cline) [TS]: local (Ollama/LMStudio) or cloud (Anthropic/OpenAI/xAI/Google) [agentic/autonomous/multimodal]
* 2025 [**Cursor** Agent CLI](https://cursor.com/en/cli) [?]: cloud (OpenAI/Anthropic/Google/xAI) or local (workaround) [agentic/autonomous]
* 2025 [charmbracelet/crush](https://github.com/charmbracelet/crush) [Go]: local (Ollama/LMStudio) or cloud (Anthropic/OpenAI/Groq/OpenRouter) [agentic/multimodal]
* 2025 [**badlogic/pi-mono/coding-agent**](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent) [TS]: local (Ollama/LMStudio/vLLM) or cloud (Anthropic/OpenAI/Google/Azure/Bedrock) [agentic/autonomous/multimodal]
  - minimal functionality
  - minimal context
* 2026 [**NousResearch/hermes-agent**](https://github.com/nousresearch/hermes-agent) [Python]: local (Ollama/llama.cpp) or cloud (Nous Portal/OpenRouter/OpenAI/Anthropic) [agentic/autonomous/multimodal]
* 202? ❓⚡💡 _pretty saturated already_

_cloud: $ per API call (key required)_

contributions ideas
* support additional local LLM runners
* support additional LLM gateways
* add multimodal support
* improve autonomy

_⚠️ DO NOT: modify BUSL (Business Source License) agents to work with other LLMs (even if free), functionality likely considered bypassing core functionality to work with competitive products_

# Local runners

- Ollama
- LM Studio
- llama.cpp
- vLLM

# AI Gateway / Proxy

- Lite LLM

# Orchestrators

- [n8n-io/n8n](https://github.com/n8n-io/n8n)
- [langgenius/dify](https://github.com/langgenius/dify)
- [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)
- [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)
- [steveyegge/gastown](https://github.com/steveyegge/gastown)
- [anthropics/claude-code > agent teams](https://code.claude.com/docs/en/agent-teams)
- [openai codex app](https://openai.com/codex/)
- [warpdotdev oz](https://www.warp.dev/oz)
- [AutoMaker-Org/automaker](https://github.com/AutoMaker-Org/automaker)
- ~~[microsoft/autogen](https://github.com/microsoft/autogen)~~ [ag2ai/ag2](https://github.com/ag2ai/ag2)
- ~~[eastlondoner/vibe-tools](https://github.com/eastlondoner/vibe-tools)~~

| Tool | Category | Sandboxing | Risk | Core Strength |
| :--- | :--- | :--- | :--- | :--- |
| [Claude Web](https://code.claude.com) | Agentic App (Web) | Full (Ephemeral VM) | **Lowest** | Mobile-friendly remote tasks & 'teleportation' |
| [Warp Oz](https://www.warp.dev) | Cloud Orchestrator | Full (Cloud Env) | **Lowest** | Managing multi-repo agents at scale |
| [Gas Town](https://gastown.ai) | Agent Orchestrator | Full (Remote VM) | **Lowest** | Orchestrating parallel 'swarms' of agents |
| [Copilot Workspace](https://github.com) | Agentic Env (Cloud) | Full (GH Codespace) | **Lowest** | Task-centric planning & cloud-native execution |
| [n8n](https://n8n.io) | Low-Code App | High (Server-side) | **Low** | Production business & AI workflows |
| [OpenHands](https://docs.openhands.dev) | OSS Dev Agent | High (Docker) | **Low** | Autonomous PR/issue resolution |
| [AutoGen](https://microsoft.github.io) | OSS Framework | High (Docker) | **Low** | Research & autonomous 'debates' |
| [Claude Code](https://code.claude.com) | Agentic App (CLI) | Medium (Native) | **Medium** | Local refactoring via OS isolation |
| [Goose](https://block.github.io) | Agentic App (CLI/GUI) | Medium (macOS Sandbox) | **Medium** | Extensible local engineering tasks |
| [Codex App](https://openai.com) | Agentic App (GUI) | Partial (Worktrees) | **Medium** | Parallel feature-branch coding |
| [Dify](https://dify.ai) | Low-Code App | Optional (Self-host) | **Medium** | Rapid UI-based agent prototyping |
| [CrewAI](https://www.crewai.com) | OSS Framework | Optional (Manual) | **Variable** | Process-driven 'teams' of dev-bots |
| [LangGraph](https://www.langchain.com) | OSS Framework | Optional (Manual) | **Variable** | High-precision enterprise agent loops |
| [Cline](https://cline.bot) | IDE Extension | None (Local OS) | **High** | VS Code-native full-stack coding |

Documents
- [run-llama/llama_index](https://github.com/run-llama/llama_index)
