---
name: 0itocore-releasehub
service: 0itocore-releasehub
version: 0.1.0
kind: service
description: Control Plane permanente de atualizações, assinatura Ed25519, licenciamento, telemetria de frota, Kill Switch (yanked/rollback), descarte seguro (GC) e perfil IoT embarcado (ESP8266/Arduino).
capabilities:
  - releasehub.updates.check
  - releasehub.releases.publish
  - releasehub.releases.promote
  - releasehub.releases.yank
  - releasehub.fleet.stats
  - releasehub.gc.candidates
  - releasehub.licenses.manage
base_url_env: 0ITO_RELEASEHUB_URL
skill_endpoint: /skill.md
docs_endpoint: /docs
health_endpoint: /health
---

# Skill: `0itocore-releasehub`

- **URL Permanente Oficial de Clientes**: `https://upd.eiju.org/v1/check` (e download direto IoT em `https://upd.eiju.org/d/{short_id}`).

Use este serviço para publicar novos releases, promover versões (`canary` → `beta` → `stable`), acionar Kill Switch (`yanked`), consultar estatísticas de frota/MRR e identificar versões antigas seguras para descarte (GC).

## Endpoints Principais
- `POST /v1/check` — protocolo permanente de verificação de updates (suporta JSON completo, JSON compacto `compact: true` e `Accept: text/plain` para ESP8266/Arduino).
- `GET /d/{short_id}` — download direto sem redirects com suporte a `Range: bytes=start-end` (`206 Partial Content`).
- `GET /v1/public-key` — chave pública Ed25519 oficial para validação de assinaturas.
- `GET /v1/catalog` — catálogo compatível de plugins ativos.
- `POST /api/v1/releases/publish` — publica novos binários, calcula SHA-256 + Ed25519 e notifica `0itonexus`.
- `POST /api/v1/admin/releases/{app_id}/{version}/state` — altera estado (`canary` | `beta` | `stable` | `yanked` | `deprecated`).
- `GET /api/v1/admin/fleet` e `GET /api/v1/admin/stats` — inventário de frota, adoção de versões e MRR.
- `GET /api/v1/admin/gc/candidates` — releases seguros para descarte (`0` clientes ativos).
