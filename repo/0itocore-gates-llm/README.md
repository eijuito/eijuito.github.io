# 0itocore-gates-llm

Gateway de IA **CLI-first** em Rust nativo do ecossistema **0ito**.

## Destaques (`v0.1.0`)
- **Gemini CLI em subprocesso controlado**: aproveita sua assinatura/cota gratuita do `@google/gemini-cli` sem pagar caro por token na API.
- **Privacidade `LOCAL_ONLY` (Fail-Closed)**: roteia para **Ollama** local; se offline, bloqueia com `403 PRIVACY_VIOLATION` sem jamais vazar dados para a nuvem.
- **2 Modos de Execução**: `chat` (com sessões persistidas em SQLite WAL) e `workspace` (agente de código com `cwd` restrito à allowlist `allowed_workspaces` e `approval_mode` configurável).
- **Resiliência de Cota**: semáforo de concorrência (`max_concurrent`), timeout com kill automático do subprocesso (`504`) e fallback automático de modelo em erro `429`/quota (`gemini-2.5-pro` → `gemini-2.5-flash`).
- **Streaming SSE**: `POST /api/v1/generate/stream` + Web UI embutida com Playground em tempo real (`GET /`).
- **Auto-descritivo**: `GET /health`, `GET /docs`, `GET /skill.md` e registro automático SSE no `0itonexus`.
