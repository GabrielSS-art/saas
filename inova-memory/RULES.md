# Regras de escrita (valem para todos os agentes)

1. **Nunca registrar segredos**: senhas, tokens, chaves de API, cookies, IDs de credenciais,
   dados bancários ou documentos pessoais. Referencie o cofre/variável de ambiente pelo nome.
2. **Nada de dados pessoais de leads/clientes** (e-mail, telefone, CPF) — esses ficam no CRM.
3. **Toda alteração via branch + pull request.** Nunca commit direto na `main`.
   Nome da branch: `memory/<agente>/<assunto>` (ex.: `memory/claude/n8n-webhook`).
4. **Cada registro tem cabeçalho** (ver `_templates/`): `data`, `agente`, `status`, `fonte`.
5. **Fatos, não suposições.** Se for hipótese, marque `status: hipotese`.
6. **Atualize em vez de duplicar.** Procure um arquivo existente antes de criar outro.
   Quando um fato mudar, edite-o e registre o anterior em "Histórico".
7. **Produção é sagrada.** Mudanças em workflows/infra de produção exigem autorização
   humana explícita, registrada no PR.
8. **Um assunto por arquivo**, nomes em `kebab-case`, conteúdo em português.
