# `0itocore-scheduler` (`v0.1.0`) — Agendador Universal Multi-Serviço

Serviço independente em **Rust nativo** (SQLite WAL embutido) plugado por contexto no `0itonexus` (`personal` vs `engineer`).

## Principais Recursos
- **2 Camadas (iCalendar)**: `ScheduleSeries` (regra `cron`, `interval`, `one_shot`) + `ScheduleOccurrence` (edição, adiamento ou cancelamento individual sem afetar a série).
- **Compartilhamento**: `owner_service` + `shared_with` para coordenação entre serviços do mesmo Nexus.
- **Dependências (`depends_on`)**: se a tarefa anterior atrasou, a dependente entra em `waiting_deps` e dispara assim que a anterior concluir (ou aplica `on_dep_failure`: `skip` | `fail_and_alert` | `run_anyway`).
- **Sobreposição & Misfire**: `skip_if_running`, `queue_one`, `coalesce_latest`, `allow_parallel` + `misfire_policy` informando `scheduled_at`, `dispatched_at`, `delay_secs` e `misfire: true`.
- **Auto-Descritivo & Presença Instantânea**: `GET /` (Web UI), `GET /health`, `GET /docs`, `GET /skill.md` e sessão SSE no `0itonexus`.

## Exemplo `curl` (Criar Série com Dependência)
```bash
curl -X POST http://127.0.0.1:9005/api/v1/schedules \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Resumo Diário Financeiro",
    "owner_service": "personal-finance",
    "shared_with": ["personal-telegram"],
    "target_service": "personal-finance",
    "topic": "finance.summary.run",
    "schedule_kind": "cron",
    "cron_expr": "30 8 * * *",
    "depends_on": ["series-financeimport"],
    "on_dep_failure": "skip",
    "overlap_policy": "skip_if_running",
    "payload": {"report": "daily"}
  }'
```
