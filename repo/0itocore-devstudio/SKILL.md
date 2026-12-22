---
name: 0itocore-devstudio
service: 0itocore-devstudio
version: 0.1.4
kind: plugin
description: PWA Mobile-First de engenharia rodando sobre 0itocore-gates-llm para descobrir projetos Git, conversar com agente em modo Plan/Auto-Edit (SSE), revisar diffs coloridos, rodar testes (cargo/go test) e realizar commit/push com aprovação explícita (HITL).
capabilities:
  - devstudio.projects.list
  - devstudio.projects.clone
  - devstudio.projects.delete
  - devstudio.chat.stream
  - devstudio.git.diff
  - devstudio.git.commit
  - devstudio.git.push
  - devstudio.tests.stream
base_url_env: OITO_DEVSTUDIO_URL
skill_endpoint: /skill.md
---

# 0itocore-devstudio — Skill para Agentes de IA

Interface PWA Mobile-First e API de engenharia HITL do ecossistema 0ito.

## Autenticação
Quando `admin_token` está configurado no `config.json`, envie o header **`X-DevStudio-Token: <token>`** (ou `Authorization: Bearer <token>` em chamadas diretas) em todas as rotas `/api/v1/*`.

## Endpoints Principais
- `GET /api/v1/projects` — Lista todos os repositórios Git descobertos dentro de `workspaces_root` (incluindo `stack`, `branch`, `dirty_files` e `size_bytes`).
- `POST /api/v1/projects/clone` — Clona um repositório Git (`{ "repo_url", "subdir" }`) dentro de `workspaces_root`.
- `POST /api/v1/projects/delete` — Apaga com segurança um repositório clonado dentro de `workspaces_root` (`{ "project_rel_path" }`).
- `POST /api/v1/chat/stream` — Envia prompt SSE para `0itocore-gates-llm` (`{ "project_rel_path", "prompt", "approval_mode": "plan"|"auto_edit", "session_id", "model", "privacy_tier" }`).
- `GET /api/v1/git/diff?project=<rel_path>` — Retorna `branch`, `status_lines`, `diff` unificado e arquivos alterados.
- `POST /api/v1/git/commit` — Faz `git add -A` e `git commit -m <message>` (`{ "project_rel_path", "message" }`).
- `POST /api/v1/git/push` — Faz `git push` explícito (`{ "project_rel_path" }`).
- `POST /api/v1/git/discard` — Descarta alterações não commitadas (`git checkout -- .`).
- `POST /api/v1/tests/stream` — Executa `cargo test` ou `go test ./...` com streaming SSE (`{ "project_rel_path" }`).
- `GET /manifest.webmanifest` & `GET /icon.svg` — Suporte nativo a PWA instalável no Android.
