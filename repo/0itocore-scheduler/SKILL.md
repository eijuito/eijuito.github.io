---
name: 0itocore-scheduler
service: 0itocore-scheduler
version: 0.1.0
kind: service
description: Agendador universal multi-serviço por contexto Nexus com séries recorrentes (cron, interval, one_shot), edição/cancelamento individual de ocorrências, compartilhamento, políticas de sobreposição/misfire e motor de dependências (depends_on / WAITING_DEPS).
capabilities:
  - scheduler.series.create
  - scheduler.series.update
  - scheduler.series.delete
  - scheduler.series.trigger
  - scheduler.occurrence.override
  - scheduler.occurrence.complete
  - scheduler.dependencies.wait
base_url_env: 0ITO_SCHEDULER_URL
skill_endpoint: /skill.md
docs_endpoint: /docs
health_endpoint: /health
---

# Skill: `0itocore-scheduler`

Use este serviço para criar, alterar, compartilhar, pausar ou cancelar agendamentos recorrentes ou pontuais no contexto do `0itonexus` ativo, com garantia de ordem entre tarefas dependentes (`depends_on`).

## Endpoints Principais
- `GET /api/v1/schedules` — lista todas as séries de agendamento (filtro opcional `?owner=...` ou `?shared_with=...`).
- `POST /api/v1/schedules` — cria nova `ScheduleSeries` (`cron` | `interval` | `one_shot`, `depends_on`, `overlap_policy`, `misfire_policy`, `shared_with`).
- `PUT /api/v1/schedules/{series_id}` — atualiza série (e rematerializa ocorrências futuras não customizadas).
- `DELETE /api/v1/schedules/{series_id}` — remove série e cancela ocorrências futuras.
- `POST /api/v1/schedules/{series_id}/trigger` — dispara ocorrência imediata sob demanda.
- `GET /api/v1/occurrences` — lista ocorrências materializadas (filtro opcional `?series_id=...&status=...`).
- `PATCH /api/v1/occurrences/{occurrence_id}` — altera **apenas 1 ocorrência** (adiar `scheduled_at_utc`, alterar `override_payload`, cancelar ou pular) sem afetar o restante da série.
- `POST /api/v1/occurrences/{occurrence_id}/complete` — marca ocorrência como concluída (destravando dependentes em `waiting_deps`).
- `POST /api/v1/occurrences/{occurrence_id}/fail` — marca ocorrência como falha (aplicando `on_dep_failure` nos dependentes).
