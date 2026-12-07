---
name: 0itocore-gates-secrets
service: 0itocore-gates-secrets
version: 0.3.5
kind: gate
description: Cofre soberano de credenciais e secrets em KDBX v4 (.kdbx + .keyx obrigatório) com isolamento estrito por escopo (pillar/app/instance_id) e backup automático opcional no Google Drive.
capabilities:
  - secrets.scoped.get
  - secrets.scoped.put
  - secrets.scoped.list
base_url_env: 0ITO_SECRETS_URL
skill_endpoint: /skill.md
docs_endpoint: /docs
health_endpoint: /health
---

# Skill: `0itocore-gates-secrets`

Use este serviço para ler ou gravar secrets pertencentes exclusivamente ao **seu próprio escopo** `(pillar, app, instance_id)` usando o Bearer token injetado em `0ITO_SECRETS_TOKEN`.

## Regras de Segurança para Agentes de IA
1. **Nunca exponha valores de secrets** em logs, respostas de chat ou prompts externos.
2. **Isolamento estrito**: cada token só lê/escreve no escopo para o qual foi emitido — tentativas de acessar outro `instance_id` retornam `403 Forbidden`.
3. **Nunca manipule `.keyx`**: o keyfile permanece estritamente local; apenas o `.kdbx` criptografado é enviado no backup para o Google Drive.

## Endpoints Escopados (`Authorization: Bearer $0ITO_SECRETS_TOKEN`)
- `GET /api/v1/secrets` — lista nomes das chaves do seu escopo (sem revelar valores).
- `GET /api/v1/secrets/{key}` — lê o valor de uma chave do seu escopo.
- `PUT /api/v1/secrets/{key}` — cria ou rotaciona uma chave do seu escopo (`{"value": "..."}`).
- `GET /health` — saúde, versão e autodescoberta (`skill_url`).
