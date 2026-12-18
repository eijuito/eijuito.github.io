---
name: 0itocore-orchestrator
service: 0itocore-orchestrator
version: 0.1.0
kind: plugin
description: Motor de workflows declarativos (Job -> Step) com Context Store em 3 niveis (SQLite WAL), aprovacoes HITL (Human-in-the-Loop), retentativas com DLQ + Replay e integracao nativa com 0itocore-gates-llm, 0itocore-gates-googlegateway e 0itocore-gates-telegram.
capabilities:
  - orchestrator.workflows.manage
  - orchestrator.workflows.run
  - orchestrator.hitl.decide
  - orchestrator.dlq.replay
  - orchestrator.context.rw
base_url_env: OITO_ORCHESTRATOR_URL
skill_endpoint: /skill.md
---

# 0itocore-orchestrator — Skill para Agentes de IA

Motor de execução e memória de contexto do ecossistema 0ito.

## Endpoints Principais
- `GET /api/v1/workflows` — Lista todos os workflows cadastrados (inclui o template `briefing-diario`).
- `POST /api/v1/workflows` — Cria ou atualiza um workflow declarativo (`WorkflowDefinition`).
- `DELETE /api/v1/workflows/:id` — Remove um workflow.
- `POST /api/v1/workflows/:id/run` — Executa um workflow (`{ "input": { ... } }`) e retorna o `JobRun`.
- `GET /api/v1/runs?limit=50` — Lista execuções recentes (`completed`, `waiting_hitl`, `dlq`, `cancelled`).
- `GET /api/v1/runs/:run_id` — Detalhes e saídas de cada passo de uma execução.
- `GET /api/v1/hitl` — Lista aprovações HITL pendentes.
- `POST /api/v1/hitl/:approval_id/decide` — Aprova ou rejeita (`{ "decision": "approved" | "rejected", "decided_by": "admin" }`), retomando automaticamente o workflow.
- `GET /api/v1/dlq` — Lista falhas na Dead-Letter Queue.
- `POST /api/v1/dlq/:dlq_id/replay` — Reprocessa um job da DLQ a partir do passo que falhou.
- `GET /api/v1/context/:scope` — Lista chaves de contexto de um escopo (`global`, `domain:<nome>`, `session:<id>`).
- `PUT /api/v1/context/:scope/:key` — Grava valor JSON (`{ "value": ... }`) no Context Store.
- `DELETE /api/v1/context/:scope/:key` — Remove uma chave de contexto.

## Tipos de Step Suportados
- `http_call`: chama `service` (`google_gateway`, `llm_gate`, `telegram_gate` ou URL completa) + `method` + `path` + `body_template`.
- `llm_prompt`: chama `POST /api/v1/generate` no `0itocore-gates-llm` com interpolação de `prompt`.
- `telegram_notify`: envia mensagem via `0itocore-gates-telegram` (`channel`, `message`).
- `hitl_gate`: pausa a execução em `waiting_hitl` até aprovação humana.
- `context_write` / `context_read`: grava ou lê no Context Store em 3 níveis.
