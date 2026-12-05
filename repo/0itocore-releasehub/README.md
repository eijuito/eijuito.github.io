# `0itocore-releasehub` (`v0.1.0`) — Update Control Plane Permanente

- **URL Pública Permanente Oficial**: `https://upd.eiju.org` (`POST https://upd.eiju.org/v1/check` | OTA direto `GET https://upd.eiju.org/d/{short_id}`)
- **Documentação Pública**: `https://docs.eiju.org` (`eijuito/eijuito.github.io`)

Control Plane unificado em **Rust nativo** (SQLite WAL + Ed25519) para distribuição de atualizações, licenciamento, telemetria de frota e descarte seguro de artefatos (GC) do ecossistema 0ito — compatível desde servidores Linux/Windows até microcontroladores **ESP8266 e Arduino**.

## Endpoints Principais
- **`POST /v1/check`** — Protocolo permanente v1.0 (JSON completo, JSON compacto `compact: true` e `Accept: text/plain` para IoT).
- **`GET /d/{short_id}`** — Download direto sem redirect 302 com suporte a HTTP `Range` (`206 Partial Content`).
- **`GET /v1/public-key`** — Chave pública Ed25519 para validação Zero-Trust nos clientes.
- **`GET /v1/catalog`** — Catálogo dinâmico de plugins.
- **`POST /api/v1/releases/publish`** — Ingestão de builds do CI/Runner (calcula SHA-256 + assina Ed25519 + cache local + GitHub Releases API + notificação `0itonexus`).
- **`GET /api/v1/admin/fleet`**, **`GET /api/v1/admin/stats`**, **`GET /api/v1/admin/gc/candidates`** — Frota ativa, MRR, taxas de rollback e candidatos seguros para GC.
- **`GET /`** (Web UI), **`GET /health`**, **`GET /docs`**, **`GET /skill.md`**.
