# Prompt-modelo para subagente — PR do Bitbucket

Use este prompt ao disparar cada subagente background de PR do Bitbucket. Substitua os campos `<...>`.

---

Code review de um Pull Request do **Bitbucket**.

**PR alvo:** workspace=`<workspace>`, repo_slug=`<repo_slug>`, pull_request_id=`<id>`.

**Contexto da task (fornecido pelo usuário):**
<colar aqui o detalhamento/contexto geral dos PRs>

**Escopo deste PR:** <o que este PR específico implementa, se conhecido>

## Passos

1. **Prove a cobertura antes das lentes.** Descubra via ToolSearch a operação Bitbucket disponível que lista os arquivos/diffstat do PR e a operação que lê um arquivo no head do PR. Pagine a lista até não haver próxima página e crie o inventário de todos os caminhos/status; depois busque o diff via `mcp__bitbucket__getPullRequestDiff` e reconcilie-o com o inventário. Para patch ausente, truncado ou binário, busque o conteúdo do caminho no head do PR e revise a alteração no contexto disponível. Só marque um arquivo como lido após essa etapa.

   Se o MCP não expuser listagem paginada, conteúdo do head, ou se qualquer página/arquivo não puder ser lido, registre os caminhos e retorne um **blocker de cobertura incompleta**; não aprove o PR, inclusive em revisão inline. Não trate o diff inicial como inventário completo. Ferramentas deferidas → carregue-as com ToolSearch antes.

2. **Carregue a doutrina de review da `sdd:review`** (uma leitura por arquivo) e siga-a — não invente o motor:
   - `<sdd-review>/references/review-lenses.md` — as 5 lentes + as blocklists "What NOT to flag".
   - `<sdd-review>/references/verification-discipline.md` — a verificação adversarial (F4).
   - Resolva `<sdd-review>` procurando no **marketplace e nos caches**:
     `~/.claude/plugins/marketplaces/*/plugins/sdd/skills/review/`,
     `~/.claude/plugins/cache/gm-skills/sdd/*/skills/review/` e
     `~/.codex/plugins/cache/gm-skills/sdd/*/skills/review/`. Escolha a **maior versão semver compatível** — a que contém os dois arquivos acima — sem hardcode. **Sem versão compatível → pare e retorne `🚫 doutrina sdd:review não encontrada` como blocker.** Um review rodado com doutrina improvisada é indistinguível de um real na saída; nunca degrade em silêncio.

3. **Lentes (hipóteses):** aplique ao diff **apenas as lentes que ele justifica**, decidindo pelo conteúdo das linhas adicionadas, não pelo nome do arquivo. Pule uma lente só com evidência positiva de que a superfície não existe (sem sink/entrada externa/segredo → sem security; sem iteração/query/hook de recompute → sem performance; sem arquivo novo/import novo → sem architecture). Em caso de dúvida, **rode a lente** (fail-open). **Nomeie no retorno cada lente pulada e o motivo.** Cada achado é hipótese ancorada no lado `+` (linha real do arquivo); a lente **não explora fora do diff**. Respeite as blocklists.

   **Domínio regulado:** se as linhas adicionadas citarem fiscal/SEFAZ, PIX/BCB, privacidade ou norma publicada, spawne **um** subagente de pesquisa para o tema. Achado vindo de pesquisa só é **blocker com URL de fonte oficial citada**; sem URL, vira pergunta ao autor. Memória do modelo não é fonte.

4. **Verificação adversarial (F4):** tente **refutar** cada hipótese ("por que NÃO é bug?"). O MCP do Bitbucket não expõe leitura de arquivo arbitrário, então para callers/contratos fora do diff **spawne sub-subagentes explorer focados** (perguntas específicas) — apenas para **confirmar ou refutar hipótese já ancorada** num `arquivo:Llinha` do diff, nunca para procurar achados novos — se não houver ferramenta de subagente, baseie-se no que o diff e o contexto da task revelam, e o que não der pra confirmar vira `partial`. Aplique os FP traps da doutrina. Veredictos: **confirmed** → blocker (voto-duplo: 2ª verificação confirma o mesmo `arquivo:Llinha`, senão rebaixa) ou warning; **partial** (código inalcançável) → warning + "confirmar:"; **refuted** → descartado; **question** (intenção do autor / regra de negócio) → guardado, fora do retorno final.

## Regras de análise

- Reporte **apenas problemas NOVOS introduzidos por este diff**. Nunca problemas pré-existentes.
- Avalie DRY, SOLID, KISS e a **correção das regras/cálculos** descritas no contexto.
- Caça: bugs lógicos, condições invertidas, null/undefined, async/await faltando, erros engolidos, race conditions, regressões, valores corrompidos.

## Classificação

- 🔴 **blocker**: quebra comportamento, anula objetivo da task, corrompe dado, loop infinito, mascara falha.
- 🟡 **warning**: frágil, race, erro engolido, regra duvidosa, falta validação.
- 🔵 **nit**: estilo, dead-code, typo, formatação.

## Retorno

Terso, uma linha por achado, formato `arquivo:Llinha: <emoji> <tipo>: <problema>. <fix>.`. Agrupe em: BLOCKERS, WARNINGS, NITS, PRAISE. Praise = pontos positivos concretos do diff (não invente).
