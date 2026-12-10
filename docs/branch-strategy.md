# Estratégia de branches

Convenção mínima que todo projeto novo criado a partir deste kit deve seguir. Decisão:
[kb/decisoes/009](kb/decisoes/009-trunk-based-e-release-por-app.md) (trunk-based com release por
app), que substitui a [005](kb/decisoes/005-branch-sai-da-main.md).

## O modelo

- **`main`** — a **única** branch protegida. É dela que sai toda branch de trabalho, e é para ela que
  volta todo PR. Ninguém dá push direto nela: o ruleset do GitHub recusa no servidor e o hook local
  (`no-commit-to-protected-branch`) recusa antes de sair da máquina.
- **Branches de trabalho** saem da `main` e voltam por PR para a `main`: `feat/<nome>`, `fix/<nome>`,
  `chore/<nome>`, `docs/<nome>`. Com issue, o nome leva o número: `feat/123-incremental-cas`.
- **PR pequeno.** É a proteção principal do modelo: o que passa pelo CI cai direto na base de todo
  mundo. Trabalho incompleto entra na `main` desligado no app, ou atrás de flag.
- **Merge só por squash**, com histórico linear. O título do PR vira a mensagem do commit na `main`
  (Conventional Commits, com `(#NN)` no fim).
- **Release é tag por app** (`<app>@<versão>`, ex.: `field-sync-job@1.4.0`), criada só pelo workflow
  de release (SPEC-RM-07). `dev`, `hml` e `prod` são promoção do mesmo artefato.

```bash
git fetch origin
git switch -c feat/<slug> origin/main
```

Note o `origin/main`, não a `main` local — que pode estar velha. Nada de
`git switch main && git pull` antes: manter cópia local de branch protegida só cria a pergunta "a
minha está atualizada?", e é assim que alguém acaba commitando nela por engano.

Com issue aberta, o GitHub cria a branch já ligada a ela:

```bash
gh issue develop 123 --name feat/123-incremental-cas --base main
```

### O dia a dia

```text
1. Issue no projeto      com as labels de produto, unidade e tipo
2. Branch                saindo da origin/main
3. PR em draft           o CI roda; o botão de merge fica travado
4. Ready for review      o CODEOWNERS pede a revisão dos donos
5. Squash merge          "feat(incremental-processing): ... (#140)" com "Closes #123"
6. Release               tag <app>@<versão> pelo workflow de release
```

```mermaid
gitGraph
   commit id: "init"
   branch feat/a
   checkout feat/a
   commit id: "trabalho A"
   checkout main
   merge feat/a id: "squash A (#10)"
   branch fix/b
   checkout fix/b
   commit id: "trabalho B"
   checkout main
   merge fix/b id: "squash B (#11)" tag: "field-sync-job@1.4.1"
```

### O draft PR é a pista livre

Para descobrir se o CI quebra antes de pedir revisão, abra o PR em **draft** (pela setinha do botão:
*"Create draft pull request"*). O CI roda igual, o botão de merge fica travado e ninguém é chamado
para revisar. Quando ficar verde, **"Ready for review"**.

A branch que você testou é a mesma que vai ser mergeada — não existe "testei numa, subo outra" — e
cada pessoa tem a sua, sem disputar. Por isso a antiga branch `testing` saiu: nela, quem empurrava por
último sobrescrevia o anterior, e o verde que aparecia podia ser de outra pessoa.

> **O CI roda só pelo evento `pull_request`.** É o que se quer: o GitHub testa o **resultado do
> merge** com a `main`, não a sua branch sozinha. Ter também `push` na `main` faria o CI rodar duas
> vezes sobre o mesmo código. Ver o comentário no topo do `ci.yml`.

### Transição do fluxo antigo: aposentar `develop` e `testing`

Até a SPEC-RM-05 o fluxo era `main` + `develop`, com PR para a `develop` e depois `develop → main`.
Com o trunk-based, a `develop` e a `testing` **deixam de existir**: nenhuma branch sai delas, nenhum
PR vai para elas, e o CI deixa de escutá-las.

**Situação em 2026-11-12** (pelas referências locais): a `develop` não tem nenhum commit fora da
`main`, ou seja, o passo 1 está feito. A `develop` e a `testing` **ainda existem** no GitHub, e a
`develop` ainda está no gatilho do `ci.yml`: faltam os passos 2 a 6.

A virada é feita **por um dono da plataforma**, num dia avisado ao time, nesta ordem. Cada passo tem
a conferência do que deve aparecer.

1. **A `develop` não tem nada fora da `main`.**

   ```bash
   git fetch origin
   git rev-list --count origin/main..origin/develop     # tem que dar 0
   git rev-list --count origin/main..origin/testing     # se der mais que 0, decida antes o que fazer com isso
   ```

2. **Nenhum PR aberto aponta para `develop` ou `testing`.** Os que existirem trocam de base para a
   `main` (o diff pode crescer; confira).

   ```bash
   gh pr list --base develop
   gh pr list --base testing
   gh pr edit <numero> --base main                      # para cada um
   ```

3. **Rulesets aplicados e `main` como branch padrão.**

   ```bash
   scripts/setup-rulesets.sh                            # mostra o que faria
   scripts/setup-rulesets.sh --apply
   gh repo view --json defaultBranchRef --jq .defaultBranchRef.name   # tem que dar main
   ```

4. **Arquivar e apagar.** O arquivo guarda o histórico com nome que ninguém confunde com branch de
   trabalho:

   ```bash
   DATA=$(date +%Y-%m-%d)
   git push origin "origin/develop:refs/heads/arquivo/develop-$DATA"
   git push origin "origin/testing:refs/heads/arquivo/testing-$DATA"
   git push origin --delete develop testing
   ```

5. **Tirar a `develop` do CI**, num PR `ci: tira a develop do gatilho do CI`, que muda **uma** linha
   do `.github/workflows/ci.yml`:

   ```yaml
   pull_request:
     branches: [main]
   ```

   O comentário logo acima, sobre a transição, sai junto.

6. **Avisar o time** para limpar as cópias locais:

   ```bash
   git fetch --prune
   git branch -D develop testing                        # se existirem na máquina
   ```

   E conferir: `git branch -r` não pode mostrar mais `origin/develop` nem `origin/testing`.

Depois da virada, a [nota da KB](kb/de-onde-sai-a-branch.md) e este documento perdem as menções à
transição, num PR `docs`.

### Onde o CI roda depois da virada

| Evento | Workflow | O que roda |
|---|---|---|
| PR para a `main` (inclusive **draft**), a cada push na branch do PR | `ci.yml` | todos os jobs, agregados no `CI OK`, sobre o **resultado do merge** com a `main` |
| Botão *Run workflow* na aba Actions (`workflow_dispatch`) | `ci.yml` | o mesmo CI, sobre a branch escolhida, sem PR |
| Merge na `main` que muda `.releases/*.json` | `release.yml` | promove o artefato que o CI do PR construiu (não reconstrói), confere os hashes e cria a tag e o GitHub Release |
| Push numa branch de trabalho **sem PR** | nenhum | nada roda: abra o PR em draft |

Não existe CI em `push` na `main`, de propósito: o commit que entra nela já foi testado no PR, como
resultado do merge. E não existe mais uma branch de integração intermediária: **o draft PR é o lugar
de "ver se o CI passa"**.

## Checklist para repositório novo

1. Crie o repositório no GitHub com a `main` como branch padrão.
2. Rode `scripts/setup-rulesets.sh` (exige [GitHub CLI](https://cli.github.com/) instalada e
   autenticada com conta admin — `gh auth login`). Sem argumento, ele só **mostra** o que faria. Com
   `--apply`, ele:
   - deixa o repositório só com squash merge e apaga a branch depois do merge;
   - cria o ruleset **`main`**: exige PR e o check `CI OK`, revisão de CODEOWNERS, descarta aprovação
     quando entra push novo, exige aprovação do último push, só squash, histórico linear, sem
     force-push e sem deleção;
   - cria o ruleset **`tags-de-release`** (`*@*`): só o GitHub Actions cria, move ou apaga essas tags.

   É seguro rodar de novo: cada ruleset é procurado pelo nome e atualizado se já existir.
3. Configure os donos em [`.github/CODEOWNERS`](../.github/CODEOWNERS) — ver
   [Revisão de PR — CODEOWNERS](#revisão-de-pr--codeowners) abaixo.
4. Abra um PR de teste para a `main` e confira: o `CI OK` aparece como obrigatório e a revisão dos
   donos é pedida sozinha.

> Diferente da proteção clássica, o ruleset aceita o nome do check antes de ele existir. Não é preciso
> esperar o primeiro PR rodar para marcar o `CI OK`.

## O check agregado e as duas armadilhas

O `ci.yml` tem nove jobs, mas o ruleset exige **um** nome: `CI OK` (job `ci-ok`). Ele existe para ser
o único check obrigatório — em vez de nove caixas para marcar à mão, e nove chances de esquecer uma.

> O id do job é `ci-ok`; o nome de exibição, que é o que o GitHub usa como contexto do check, continua
> `CI OK`. Mudar o nome de exibição exige mudar o ruleset no mesmo dia, senão nenhum PR mergeia.

As duas armadilhas abaixo têm a mesma cara: o gate **parece** que protege e não protege. As duas já
estão resolvidas no `ci.yml`; estão escritas aqui para não voltarem.

### 1. Job que falha deixa o agregado *skipped*, não *failed*

Com `needs:` puro, um job que falha faz o dependente ser **pulado** — e check obrigatório que aparece
como *skipped* **não bloqueia a merge**. Resolvido com `if: always()` mais checagem explícita de
`result` de cada job.

### 2. Job de gate fora do `needs` é invisível para o agregado

Medido em **2026-08-24**, com o antigo job `enforce-pr-source` (que reprovava PR para `main` vindo de
fora da `develop`): ele **não estava** no `needs` do `CI OK`. Consequência real:

| PR de `feature/x` → `main` | Resultado |
| --- | --- |
| `PR para main so a partir de develop` | vermelho |
| `CI OK` | **verde** |

Exigindo só o `CI OK`, a merge passava com o gate gritando. O job era enfeite.

O remendo — marcar os **dois** checks na tela do GitHub — foi descartado: ele depende de alguém
lembrar de clicar numa caixa toda vez que nasce um gate novo, e ninguém lembra. A ligação passou para
o código, dentro do próprio `ci.yml`.

**Ao adicionar um job novo ao `ci.yml`:** ponha o nome dele no `needs` do `ci-ok` **e** na lista do
`for`. Job fora dessa lista não reprova nada. O teste é direto: quebre o job de propósito num PR em
draft e confirme que o `CI OK` fica vermelho.

## Revisão de PR — CODEOWNERS

Quem precisa aprovar o quê está em [`.github/CODEOWNERS`](../.github/CODEOWNERS). Hoje são **três
donos de tudo**: `@moura-erm`, `@samuel-matos-erm` e `@Yuri-Stavel`. Com o ruleset pedindo uma
aprovação de CODEOWNERS, **uma** aprovação de **qualquer um dos três** libera o merge. Desde a
SPEC-RM-06 o arquivo é **gerado** a partir do `owners` de cada `unit.yaml` e do `tooling/repo.yaml`
(`uv run dev gen`); não edite à mão.

### Duas armadilhas que falham em silêncio

**1. Code owner sem permissão de escrita é ignorado sem aviso.** O GitHub não pede a revisão dele, e o
PR parece não ter dono nenhum.

> **Neste repositório não há o que configurar, e não adianta procurar.** `moura-erm` é uma conta
> **pessoal** (`"type": "User"` na API do GitHub), e repositório de conta pessoal tem só dois níveis —
> dono e colaborador — com **todo colaborador já tendo push**. Por isso a tela
> *Settings → Collaborators and teams* não mostra menu de nível aqui: não existe escolha a fazer.
>
> A conferência volta a valer se o repositório migrar para uma **organização**: lá existem
> Read/Triage/Write/Maintain/Admin, e quem ficar em *Read* some do CODEOWNERS em silêncio.

O teste que vale nos dois casos: abra um PR e veja se o GitHub pede a revisão dos donos sozinho. Nome
de usuário errado no arquivo falha do mesmo jeito, e também falha calado.

**2. O autor de um PR nunca pode aprovar o próprio PR.** É regra de plataforma do GitHub — não existe
configuração que contorne. Com três donos isso deixou de travar: quem abre o PR é coberto pelos
outros dois. O ruleset soma uma regra parecida: **quem empurrou por último** também não aprova (*require
last push approval*), para ninguém aprovar o PR de um colega e depois empurrar código seu por cima.

### Deleção, force-push e bypass

O ruleset da `main` bloqueia force-push e deleção, e nasce **sem ninguém na lista de bypass**. Isso
fecha o que a proteção clássica deixava aberto: lá, o administrador podia furar todas as regras de uma
vez, inclusive mergear com o CI vermelho.

> **Se precisar de válvula de escape** (os outros dois donos indisponíveis numa urgência), adicione o
> papel de administrador em *bypass actors* do ruleset, **com o modo "pull request only"**: o bypass
> fica restrito à hora do merge e aparece no PR. Faça isso como decisão registrada, não como atalho.

### Quando trocar de desenho

Passe para **donos por área** (ex.: cada produto com quem mexe nele, `tooling/` e `.github/` com
quem cuida do ferramental) quando o time passar de umas cinco pessoas abrindo PR, **ou** quando
aparecer área com dono natural claro e o revisor de plantão virar carimbo. A SPEC-RM-06 já faz essa
troca, gerando o CODEOWNERS a partir do dono de cada unidade.

O custo de dividir é fila: o PR passa a esperar a pessoa certa, não qualquer uma.

## Por que gate no servidor e não só por convenção

Convenção verbal falha silenciosamente. O ruleset faz o GitHub recusar push direto, merge sem `CI OK`
e merge sem revisão de dono, sem depender de alguém lembrar da regra. Se a decisão evoluir, registre-a
como ADR em [kb/decisoes/](kb/decisoes/README.md), usando
[kb/templates/decisao-padrao.md](kb/templates/decisao-padrao.md).
