# 0itocore-devstudio

PWA **Mobile-First** de engenharia em Rust nativo do ecossistema **0ito**, rodando no `server-miku` sobre o **`0itocore-gates-llm`**.

## Destaques (`v0.1.0`)
- **Instalável no Android (PWA)**: abra via Tailscale (ou pelo Supervisor) e toque em *Adicionar à tela inicial* — navegação por abas inferiores (**Projetos**, **Chat**, **Diff**, **Testes/Git**).
- **Descoberta Automática de Projetos**: escaneia `workspaces_root` (ex: `/opt/0itodev`), identifica repositórios Git e stack (`Rust` / `Go`) e permite clonar novos repositórios pela UI.
- **Chat Streaming SSE com Modo Seguro (`plan` vs `auto_edit`)**: conversa em tempo real usando o **`0itocore-gates-llm`** (Gemini CLI / Ollama).
- **Diff Colorido & Testes SSE**: visualize adições/remoções linha a linha, execute `cargo test` / `go test ./...` ao vivo e dê **Commit** / **Push** somente com seu toque explícito (HITL).
- **Segurança**: contenção estrita em `workspaces_root` e proteção opcional por `X-DevStudio-Token` (imune ao reverse-proxy do Supervisor).
