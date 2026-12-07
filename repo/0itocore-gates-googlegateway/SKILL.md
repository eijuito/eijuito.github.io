---
name: 0itocore-gates-googlegateway
service: 0itocore-gates-googlegateway
version: 0.3.4
kind: gate
description: API HTTP genérica e determinística para acesso autenticado ao Google Workspace (Sheets, Calendar, Gmail e Drive) via OAuth2 de Usuário, isolada por contexto de Nexus e sem regras de negócio.
capabilities:
  - google.sheets.read
  - google.sheets.append
  - google.calendar.list
  - google.calendar.create
  - google.gmail.list
  - google.gmail.read
  - google.drive.upload
  - google.drive.download
  - google.drive.list
base_url_env: 0ITO_GOOGLEGATEWAY_URL
skill_endpoint: /skill.md
docs_endpoint: /docs
health_endpoint: /health
---

# Skill: `0itocore-gates-googlegateway`

Use este serviço sempre que precisar ler ou gravar dados no **Google Workspace** (Google Sheets, Google Calendar, Gmail ou Google Drive) em nome do contexto/Nexus ao qual você está conectado.

## Regras de Uso para Agentes de IA
1. **Zero Regras de Negócio no Gate**: Este serviço fornece apenas primitivas genéricas de transporte. Toda lógica de domínio (ex.: formato de planilha financeira, categorização de e-mails, política de backup) pertence ao agente, workflow ou skill de domínio.
2. **Isolamento por Nexus**: Sempre utilize a URL injetada em `0ITO_GOOGLEGATEWAY_URL` (ou anunciada pelo `0itonexus` do seu contexto). Nunca tente acessar instâncias de outro Nexus (ex.: `personal` vs `engineer`).
3. **Sem Credenciais no Prompt**: O gateway gerencia automaticamente o `access_token` e o `refresh_token` via `0itocore-gates-secrets`. Nunca solicite nem exponha tokens OAuth2 do usuário.
4. **Verificação Prévia**: Antes de executar uma sequência de chamadas, você pode verificar `GET /health` e `GET /auth/status` para confirmar que `authenticated: true`.

---

## Descoberta & Saúde

### `GET /health`
Retorna versão, backend de segredos e metadados de autodescoberta (`skill_url`).

### `GET /auth/status`
Retorna `{"authenticated": true|false, "has_client": true|false, "redirect_uri": "..."}`.
- Se `authenticated` for `false`, **pare** e informe ao usuário que é necessário autenticar o Google Gateway pela Web UI.

### `GET /skill.md` e `GET /docs`
- `GET /skill.md`: Esta especificação operacional para agentes de IA.
- `GET /docs`: Documentação técnica completa (incluindo reautenticação OAuth2 via túnel SSH).

---

## Endpoints da API Genérica

Todos os endpoints de operação usam `POST` com `Content-Type: application/json` e retornam JSON.

### 1. Google Sheets

#### `POST /api/v1/sheets/read`
Lê um intervalo de células de uma planilha.
```json
{
  "spreadsheet_id": "1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms",
  "range": "Página1!A1:D20"
}
```
Resposta: objeto JSON nativo da Google Sheets API (`{"range": "...", "values": [[...]]}`).

#### `POST /api/v1/sheets/append`
Adiciona novas linhas ao final de um intervalo (`valueInputOption=USER_ENTERED`).
```json
{
  "spreadsheet_id": "1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms",
  "range": "Página1!A1",
  "values": [
    ["2026-11-30", "Descrição", 125.50]
  ]
}
```
Resposta: objeto JSON nativo da Google Sheets API (`{"updates": {"updatedRows": 1, ...}}`).

---

### 2. Google Calendar

#### `POST /api/v1/calendar/events`
Lista próximos eventos de um calendário.
```json
{
  "calendar_id": "primary",
  "time_min": "2026-11-30T00:00:00Z",
  "max_results": 10
}
```
- `calendar_id` (opcional, padrão `"primary"`), `time_min` (opcional, RFC3339), `max_results` (opcional, padrão `10`).

#### `POST /api/v1/calendar/create`
Cria um novo evento no calendário.
```json
{
  "calendar_id": "primary",
  "summary": "Reunião de Alinhamento",
  "description": "Pauta da semana",
  "start": { "dateTime": "2026-12-01T14:00:00-03:00" },
  "end":   { "dateTime": "2026-12-01T14:30:00-03:00" }
}
```
- Para eventos de dia inteiro, use `"date": "2026-12-01"` em `start` e `end`.

---

### 3. Gmail (Somente Leitura)

#### `POST /api/v1/gmail/messages`
Lista IDs de mensagens aplicando a sintaxe de busca padrão do Gmail.
```json
{
  "query": "is:unread newer_than:7d",
  "max_results": 10
}
```

#### `POST /api/v1/gmail/read`
Lê os detalhes de uma mensagem específica pelo `message_id` retornado na listagem.
```json
{
  "message_id": "18f3a9c2b1d4e5f6"
}
```

---

### 4. Google Drive (Arquivos por Caminho — Escopo `drive.file`)

> Opera sobre caminhos relativos à raiz do Google Drive (ex.: `"0ito/backups/relatorio.json"`), criando pastas intermediárias automaticamente no upload.

#### `POST /api/v1/drive/upload`
Envia ou sobrescreve (atualização in-place) um arquivo em base64 no caminho especificado.
```json
{
  "path": "0ito/exports/resumo.txt",
  "content_base64": "T2zDoSBtdW5kbw=="
}
```
Resposta:
```json
{
  "file_id": "1abc...",
  "name": "resumo.txt",
  "path": "0ito/exports/resumo.txt",
  "updated": false,
  "size_bytes": 10
}
```

#### `POST /api/v1/drive/download`
Baixa o conteúdo em base64 de um arquivo pelo caminho.
```json
{
  "path": "0ito/exports/resumo.txt"
}
```
Resposta:
```json
{
  "file_id": "1abc...",
  "path": "0ito/exports/resumo.txt",
  "content_base64": "T2zDoSBtdW5kbw==",
  "size_bytes": 10
}
```

#### `POST /api/v1/drive/list`
Lista arquivos dentro de uma pasta do Google Drive (`"path": ""` lista a raiz).
```json
{
  "path": "0ito/exports"
}
```
Resposta:
```json
{
  "files": [
    {
      "file_id": "1abc...",
      "name": "resumo.txt",
      "mime_type": "application/octet-stream",
      "modified_time": "2026-11-30T22:00:00Z",
      "size": "10"
    }
  ]
}
```

---

## Tratamento de Erros Padrão
- `400 Bad Request`: JSON inválido, campo obrigatório ausente ou `content_base64` malformado.
- `401 Unauthorized`: Instância ainda não autenticada ou `refresh_token` revogado — oriente o usuário a reautenticar na Web UI.
- `502 Bad Gateway`: Erro retornado pela API upstream do Google (ex.: permissão negada, escopo insuficiente, `spreadsheet_id` inexistente ou cota excedida).
