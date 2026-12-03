# inova-memory

Memória unificada dos agentes da **Inova AI Simples** (Claude, OpenAI/Codex, Gemini).
Fonte única de verdade para contexto técnico e decisões. Todos os agentes leem daqui
antes de agir e propõem atualizações por **pull request**.

> ⚠️ **Este repositório é PÚBLICO enquanto não for tornado privado.**
> Até lá, registre apenas informações que podem ser públicas.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `decisoes/` | Decisões técnicas (ADRs), uma por arquivo: `AAAA-MM-DD-titulo.md` |
| `infra/` | Ambientes e serviços (n8n, Cloudflare, Docker, Ollama, Vercel) — sem segredos |
| `projetos/` | Um arquivo por projeto: objetivo, status, próximos passos |
| `clientes/` | Contexto comercial por cliente — **somente após o repo ser privado** |
| `_templates/` | Modelos para novos registros |

Instruções por agente: [`CLAUDE.md`](CLAUDE.md), [`AGENTS.md`](AGENTS.md), [`GEMINI.md`](GEMINI.md).
Regras comuns: [`RULES.md`](RULES.md).
