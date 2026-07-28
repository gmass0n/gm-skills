# Setup — `jira:review`

Cinco minutos, uma vez por máquina. Sem isso a skill não roda.

## Por que variáveis de ambiente, e não o MCP do Jira

A skill precisa dos PRs vinculados à issue, que vivem no **painel de
desenvolvimento** (a integração Jira↔Bitbucket/GitHub). Esse painel é servido
por um endpoint GraphQL interno (`/gateway/api/graphql`) que o MCP do Jira não
expõe — ele oferece leitura de issue e *remote links*, que são outra coisa. Por
isso o acesso ao painel é feito por `curl` com token.

O review dos PRs em si continua usando os MCPs de Bitbucket/GitHub, via
`prs-review`.

## 1. Token do Jira

1. Acesse https://id.atlassian.com/manage-profile/security/api-tokens
2. **Create API token**, dê um nome (ex.: `claude-jira-review`), copie o valor —
   ele só aparece uma vez.

## 2. Variáveis de ambiente

No `~/.zshrc` (ou `~/.bashrc`):

```bash
export JIRA_BASE_URL="https://suaempresa.atlassian.net"   # sem barra no final
export JIRA_EMAIL="voce@empresa.com"                      # o e-mail da conta Atlassian
export JIRA_API_TOKEN="<token do passo 1>"
```

Recarregue: `source ~/.zshrc`.

> Se você já usa o `make-rc`, essas três variáveis já estão configuradas — é o
> mesmo conjunto.

## 3. MCP da plataforma dos PRs

O review dos PRs é feito pelo `prs-review`, que exige o MCP da plataforma:

- **Bitbucket:** MCP do Bitbucket instalado e autenticado.
- **GitHub:** veja `plugins/prs-review/skills/prs-review/references/github-mcp-install.md`.

Sem o MCP correspondente, o `prs-review` bloqueia o review em vez de entregar um
resultado parcial.

## 4. Verificar

```bash
# 1) credencial e conexão — deve imprimir a chave da issue
curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" \
  "$JIRA_BASE_URL/rest/api/3/issue/SUA-123" | jq -r '.key // .errorMessages'

# 2) painel de desenvolvimento — deve imprimir um cloudId (UUID)
curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" \
  "$JIRA_BASE_URL/_edge/tenant_info" | jq -r .cloudId
```

Ambos respondendo, rode: `$jira:review SUA-123`

## Problemas comuns

| Sintoma | Causa |
|---|---|
| `401 Unauthorized` | Token expirado/revogado, ou `JIRA_EMAIL` não é o e-mail da conta Atlassian. |
| `404` numa issue que existe | Sua conta não tem permissão no projeto, ou `JIRA_BASE_URL` aponta para outro site. |
| `cloudId` vazio | `JIRA_BASE_URL` com barra no final, ou não é uma instância Atlassian Cloud (Server/Data Center não têm esse endpoint). |
| Nenhum PR encontrado | O PR não foi vinculado à issue: a chave (`SUA-123`) precisa estar no nome do branch ou no título do PR. Confirme no painel *Development* da issue. |
| `🚫 Review blocked: ... MCP` | Falta o MCP do Bitbucket/GitHub — veja o passo 3. |
