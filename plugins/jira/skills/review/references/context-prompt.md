# Prompt: subagente de contexto do Jira

Use este prompt ao spawnar o subagente da fase 2. Ele lê **apenas o Jira** —
nunca clona repositório, nunca lê diff, nunca abre PR. Substitua `<KEY>`.

---

Colete o contexto de review da issue `<KEY>`. Autentique com
`JIRA_EMAIL:JIRA_API_TOKEN` em Basic auth (`curl -u "$JIRA_EMAIL:$JIRA_API_TOKEN"`),
contra `$JIRA_BASE_URL`. Não use MCP para o painel de desenvolvimento: ele não
expõe esse endpoint.

## 1. A issue

`GET $JIRA_BASE_URL/rest/api/3/issue/<KEY>?expand=names`

Extraia: `key`, `id` (numérico — necessário na etapa 3), `fields.summary`,
`fields.status.name`, `fields.issuetype.name`, `fields.description` (ADF: junte
recursivamente todo `.text` e `.attrs.href`), e qualquer campo cujo *display
name* em `.names` contenha `Critério`, `Aceite`, `Acceptance` ou `Roteiro`.

## 2. Subtasks e comentários

- Subtasks: `fields.subtasks[]` → para cada uma, busque `summary`, `status` e
  `description` (mesma extração de ADF).
- Comentários: `GET .../issue/<KEY>/comment?maxResults=100` — extraia autor,
  data e corpo.

**Filtre os comentários.** Retorne apenas os que carregam decisão: uma regra de
negócio, uma mudança de critério de aceite, uma restrição, um número acordado,
um "não pode X". Descarte ruído operacional ("subi em homolog", "@fulano pode
olhar?", "up", status de deploy). Marque cada comentário retornado com a data,
porque decisão mais recente vence a descrição original.

## 3. Os PRs vinculados — painel de desenvolvimento primeiro

O caminho canônico é o painel de desenvolvimento: todo PR criado é vinculado à
issue automaticamente. O custom field "Pull Requests" está **depreciado** e só
serve para tickets antigos.

**3a. cloudId:**
`GET $JIRA_BASE_URL/_edge/tenant_info` → `.cloudId`.

**3b. Painel de desenvolvimento** — `POST $JIRA_BASE_URL/gateway/api/graphql`
com `Content-Type: application/json` e o corpo:

```json
{"query":"query devDetail($id: ID!) { developmentInformation(issueId: $id) { details { instanceTypes { type danglingPullRequests { id name url status } repository { name pullRequests { id name url status } } } } } }","variables":{"id":"ari:cloud:jira:<CLOUD_ID>:issue/<ISSUE_NUMERIC_ID>"}}
```

Colha PRs de **ambos** os baldes: `repository[].pullRequests[]` **e**
`danglingPullRequests[]` (PRs cujo branch não está vinculado ao painel aparecem
só no segundo — ignorá-lo perde PRs reais).

**Derive sempre o slug do repositório e o workspace da URL do PR**, nunca de
`repository[].name`: algumas instâncias reportam ali o UUID opaco do Bitbucket
(`{07d4...}`), que o `git clone` aceita mas a REST API 2.0 rejeita. A URL é a
única fonte confiável. Não presuma um workspace fixo — extraia o que a URL traz.

**3c. Fallback (só se 3b retornar zero PRs):** o custom field depreciado. Em
`.names`, ache toda chave cujo display name contenha `Pull Request`; no valor
correspondente (string ou ADF), faça scan de
`https?://(bitbucket\.org|github\.com)/\S*?(pull-requests|pull)/\d+`.

## 4. Retorno

Retorne JSON, sem prosa:

```json
{
  "key": "...", "summary": "...", "status": "...", "type": "...",
  "description": "<texto plano>",
  "acceptance_criteria": ["..."],
  "subtasks": [{"key":"...","summary":"...","status":"...","description":"..."}],
  "decision_comments": [{"author":"...","date":"...","body":"..."}],
  "prs": [{"url":"...","platform":"bitbucket|github","workspace":"...","repo":"...","id":"...","status":"OPEN|MERGED|DECLINED"}],
  "pr_source": "dev-panel | custom-field | none",
  "warnings": ["..."]
}
```

Regras de retorno:

- **Revise apenas PRs `OPEN`.** Liste os `MERGED`/`DECLINED` em `warnings`
  identificando-os, mas mantenha-os fora de `prs`.
- Zero PRs nos dois caminhos → `"prs": []` e `"pr_source": "none"`. Não invente
  PR a partir de nome de branch, de commit ou de menção em comentário.
- Falha real — `cloudId` vazio, 401/403, timeout, GraphQL com `errors` — é
  reportada em `warnings` com a causa e o endpoint. Nunca silencie uma falha
  como "nenhum PR encontrado": as duas coisas levam a decisões opostas.
- Issue inexistente ou sem permissão: retorne apenas
  `{"error":"<status> <causa>"}`.
