# 0itocore-devstudio

PWA **Mobile-First** de engenharia em Rust nativo do ecossistema **0ito**, rodando no `server-miku` sobre o **`0itocore-gates-llm`**.

## Destaques (`v0.1.3`)
- **Instalável no Android (PWA)**: abra via Tailscale (ou pelo Supervisor) e toque em *Adicionar à tela inicial* — navegação por abas inferiores (**Projetos**, **Chat**, **Diff**, **Testes/Git**).
- **Descoberta Automática, Tamanho em Disco & Gestão de Projetos**: escaneia `workspaces_root` (ex: `/opt/0itodev`), identifica repositórios Git, stack (`Rust` / `Go`) e tamanho em disco no servidor (`size_bytes`), permite clonar repositórios do GitHub em 1 toque, abrir direto na aba **Chat** (`✓ Abrir`) e apagar repositórios clonados com segurança (`🗑️`).
- **Chat Streaming SSE com Modo Seguro (`plan` vs `auto_edit`)**: conversa em tempo real usando o **`0itocore-gates-llm`** (`agy` CLI / Gemini CLI / Ollama).
- **Diff Colorido & Testes SSE**: visualize adições/remoções linha a linha, execute `cargo test` / `go test ./...` ao vivo e dê **Commit** / **Push** somente com seu toque explícito (HITL).
- **Segurança**: contenção estrita em `workspaces_root` (inclusive para exclusão) e proteção opcional por `X-DevStudio-Token` (imune ao reverse-proxy do Supervisor).
