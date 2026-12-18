# 0itocore-orchestrator

Orquestrador declarativo de workflows em Rust nativo (**SQLite WAL**) do ecossistema **0ito**, com **Context Store em 3 níveis**, **HITL (Human-in-the-Loop)**, **DLQ + Replay** e template pronto de **Briefing Diário**.

## Destaques (`v0.1.0`)
- **Workflows Declarativos (`Job → Step`)**: encadeia chamadas a `0itocore-gates-googlegateway`, `0itocore-gates-llm`, `0itocore-gates-telegram` e qualquer serviço HTTP com interpolação `{{input.*}}`, `{{steps.*}}` e `{{context.*}}`.
- **Context Store em 3 Níveis**: escopos `global`, `domain:<nome>` e `session:<id>` persistidos em SQLite WAL.
- **HITL**: pausa workflows críticos em `waiting_hitl` aguardando aprovação na Web UI (ou Telegram) antes de prosseguir.
- **DLQ & Replay**: falhas após `max_retries` vão para a Dead-Letter Queue e podem ser reprocessadas do ponto exato de falha.
- **Web UI Embutida (`GET /`)**: gestão de workflows, execução com 1 clique, aprovações HITL, DLQ e Context Store; além de `GET /health`, `GET /docs`, `GET /skill.md` e presença SSE no `0itonexus`.
