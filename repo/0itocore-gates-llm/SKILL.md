---
name: 0itocore-gates-llm
service: 0itocore-gates-llm
version: 0.1.0
kind: plugin
description: Gateway de IA CLI-first (Gemini CLI em subprocesso controlado + Ollama local para privacidade LOCAL_ONLY) com sessões persistentes, modo workspace seguro, fallback de cota 429, semáforo de concorrência e streaming SSE.
capabilities:
  - llm.generate
  - llm.generate.stream
  - llm.workspace.run
  - llm.sessions.list
  - llm.providers.status
base_url_env: OITO_LLM_GATE_URL
skill_endpoint: /skill.md
---

# 0itocore-gates-llm — Skill para Agentes de IA

Gateway central de inferência do ecossistema 0ito, otimizado para **custo zero/baixo via Gemini CLI** e **privacidade estrita (`LOCAL_ONLY` via Ollama)**.

## Endpoints Principais

### 1. Gerar Resposta (Síncrono JSON)
`POST /api/v1/generate`
```json
{
  "prompt": "Resuma os logs de erro abaixo em 3 tópicos.",
  "provider": "auto",
  "model": "gemini-2.5-pro",
  "privacy_tier": "STANDARD",
  "mode": "chat",
  "session_id": "opcional-uuid-ou-nome",
  "task_id": "opcional-para-rastreamento",
  "cwd": null,
  "approval_mode": "plan",
  "timeout_secs": 300
}
```
- `privacy_tier`: `"LOCAL_ONLY"` (força Ollama local; retorna `403 PRIVACY_VIOLATION` se offline), `"ZERO_RETENTION"`, `"STANDARD"`.
- `mode`: `"chat"` (prompt/conversa com sessão) ou `"workspace"` (agente de código com `cwd` obrigatoriamente dentro de `allowed_workspaces`).
- `approval_mode`: `"plan"` (somente leitura/planejamento), `"default"`, `"auto_edit"`, `"yolo"`.

### 2. Gerar Resposta com Streaming SSE
`POST /api/v1/generate/stream`
Mesmo payload de `/api/v1/generate`. Retorna `Content-Type: text/event-stream` com eventos:
- `event: meta` → `{ "run_id", "session_id", "provider", "model" }`
- `event: chunk` → `{ "text": "..." }`
- `event: done` → `{ "run_id", "session_id", "provider", "model_used", "fallback_used", "duration_ms" }`
- `event: error` → `{ "error": "..." }`

### 3. Histórico, Sessões e Diagnóstico
- `GET /health` — Saúde, status do binário `gemini` CLI e conectividade do Ollama local.
- `GET /api/v1/providers` — Lista adaptadores configurados, modelo padrão, fallbacks e disponibilidade.
- `GET /api/v1/sessions` — Lista sessões recentes com contagem de turnos.
- `GET /api/v1/runs?limit=50` — Histórico auditável de execuções (latência, modelo, fallback, status).

## Códigos de Erro
- `400 Bad Request`: prompt vazio ou modo/parâmetro inválido.
- `403 Forbidden`: violação de `privacy_tier: LOCAL_ONLY` (`PRIVACY_VIOLATION`) ou `cwd` fora de `allowed_workspaces`.
- `502 Bad Gateway`: falha irrecuperável no subprocesso CLI ou Ollama.
- `504 Gateway Timeout`: subprocesso excedeu `timeout_secs` e foi encerrado.
