# `0itocore-gates-secrets`

Serviço soberano em **Rust nativo** para gerenciamento de secrets e credenciais com isolamento estrito por instância e compatibilidade **KDBX v4** (`cofre.kdbx` + `cofre.keyx` / KeePassXC).

## Recursos
- **Isolamento por Instância**: Tokens escopados por `(pillar, app, instance_id)` impedem que uma instância acesse secrets de outra.
- **Cofre KDBX v4**: Leitura e gravação em `.kdbx` com `.keyx` e/ou senha mestra.
- **Integração com `0itocore-supervisor`**: Consulta prévia de secrets associadas antes de eliminar qualquer instância.
- **Web UI & Endpoints**: `/health`, `/docs`, `/`, `/api/v1/secrets`, `/api/v1/admin/secrets/...`.
