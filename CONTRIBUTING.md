# Guia de contribuição — Br-Automation

Este é o passo a passo **completo** para trabalhar neste repositório: da máquina zerada até o código
rodando em produção no Fabric. Foi escrito para quem está começando. Se você seguir as seções na
ordem, não precisa adivinhar nada.

> **Autoridades.** Este guia é o "como fazer". O "por quê" de cada regra mora em:
> [AGENTS.md](AGENTS.md) (convenções, vale para pessoa e IA),
> [docs/branch-strategy.md](docs/branch-strategy.md) (branches, CI, CODEOWNERS),
> [docs/versionamento-e-deploy.md](docs/versionamento-e-deploy.md) (versão, release, Fabric),
> [docs/ARQUITETURA.md](docs/ARQUITETURA.md) (unidades e fronteiras) e
> [docs/kb/](docs/kb/README.md) (gotchas já descobertos). Quando este guia e uma delas divergirem,
> **o código vale**: avise no canal do time e corrija o documento num PR.
>
> **Cuidado com `docs/template-ia/`.** É um kit de modelos genéricos reaproveitado de outros
> projetos (fala de Ruff, ESLint, MSAL, Harness, cobertura de 80%). **Não** são as regras deste
> repositório. As regras daqui são as deste guia.

## Sumário

1. [Regras inegociáveis](#1-regras-inegociáveis)
2. [Preparar a máquina (uma vez)](#2-preparar-a-máquina-uma-vez)
3. [O mapa do repositório em 2 minutos](#3-o-mapa-do-repositório-em-2-minutos)
4. [Do problema ao merge: o fluxo completo](#4-do-problema-ao-merge-o-fluxo-completo)
5. [As barreiras: o que barra você, onde e como resolver](#5-as-barreiras-o-que-barra-você-onde-e-como-resolver)
6. [CODEOWNERS: quem pode aprovar o quê](#6-codeowners-quem-pode-aprovar-o-quê)
7. [Versionamento](#7-versionamento)
8. [Análise para deploy e release](#8-análise-para-deploy-e-release)
9. [Operação no Microsoft Fabric](#9-operação-no-microsoft-fabric)
10. [Testes](#10-testes)
11. [Padrões de código](#11-padrões-de-código)
12. [Erros comuns e como sair deles](#12-erros-comuns-e-como-sair-deles)
13. [Pontos em aberto (o que ainda não protege)](#13-pontos-em-aberto-o-que-ainda-não-protege)
14. [Ajuda, segurança e base de conhecimento](#14-ajuda-segurança-e-base-de-conhecimento)

---

## 1. Regras inegociáveis

Valem para **toda** mensagem de commit, título e descrição de PR, issue e comentário, feitos por
pessoa **ou por IA**:

1. **Nunca commite nem dê push direto na `main`.** Todo trabalho sai de uma branch nova a partir da
   `origin/main` e volta por PR, com squash merge.
2. **Nunca credite IA como co-autora.** Proibido `Co-authored-by:` de Copilot, Claude, GPT e afins.
   `Co-authored-by:` é só para pessoas. Se a sua ferramenta de IA acrescentar essa linha sozinha,
   apague antes de commitar.
3. **Divulgar uso de IA é obrigatório; creditar autoria é proibido.** A divulgação vai na seção
   "Uso de IA" do template de PR.
4. **Sem emojis ou ícones** em commit, PR, issue ou comentário.
5. **Idioma:** identificadores de código (variáveis, funções, classes) em **inglês**; comentários,
   docstrings, documentação e mensagens de commit em **português**. Um teste reprova notebook com
   variável em português.
6. **Nunca pule hook** com `git commit --no-verify` ou `git push --no-verify`. Se um hook travar por
   algo que não é seu, peça ajuda (seção 14). O CI roda as mesmas checagens e reprova do mesmo jeito.
7. **Nunca commite segredo** (senha, token, connection string, chave) nem **valor** de variável de
   ambiente, ID de workspace/lakehouse, caminho absoluto da sua máquina ou e-mail de pessoa. Cite o
   **nome** da variável. O `.env` nunca vai para o git. Vazou? Siga o [SECURITY.md](SECURITY.md),
   não abra issue.
8. **Não espalhe nome de cliente** pelo código, nome de arquivo, commit ou nota
   ([ADR 014](docs/kb/decisoes/014-confidencialidade-de-cliente-no-repositorio.md)).
9. **Não rode teste autenticado por rotina.** Os testes marcados `real_api` e `azure_sql` falam com
   serviço real. Sempre filtre com `-m "not real_api and not azure_sql"` (seção 10).
10. **Quem abre o PR responde por cada linha**, inclusive pelas que a IA escreveu. Se você não
    consegue explicar um trecho, ele não entra (seção 4.9).

---

## 2. Preparar a máquina (uma vez)

O time usa Windows corporativo. Os comandos abaixo são para o **PowerShell**. Se algo travar, leia
[docs/kb/ambiente-local-no-windows.md](docs/kb/ambiente-local-no-windows.md): ela cobre a política
`AllSigned`, o `uv` fora do PATH e os outros atritos conhecidos.

### 2.1 Ferramentas

| Ferramenta | Para quê | Como instalar | Como conferir |
|---|---|---|---|
| Git | versionamento | `winget install --id Git.Git -e` | `git --version` |
| uv | Python, dependências, comandos do projeto | `winget install --id=astral-sh.uv -e` | `uv --version` |
| Python 3.13 | versão oficial do repositório ([ADR 010](docs/kb/decisoes/010-python-3-13-e-lock-unico.md)) | `uv python install 3.13` | `uv run python --version` |
| pre-commit | os hooks locais (seção 5) | `uv tool install pre-commit` e depois `uv tool update-shell` (põe `%USERPROFILE%\.local\bin` no PATH) | `pre-commit --version`, num terminal **novo** |
| GitHub CLI | issue, branch ligada a issue, PR | **sem admin**: o zip da seção 2.1.1 (o `winget` pede admin e falha com `1602`); depois `gh auth login` | `gh auth status`, num terminal **novo** |
| Node 20+ e pnpm 9 | **só** se for mexer no frontend (`libs/web/`) | `winget install OpenJS.NodeJS.LTS` e depois `corepack enable` | `pnpm --version` |

Depois de instalar, **feche e reabra o VS Code inteiro**: ele herda o PATH do momento em que abriu.

#### 2.1.1 GitHub CLI sem administrador

O `winget install --id GitHub.cli` usa o instalador MSI, que instala para todos os usuários e por
isso pede administrador. Sem admin ele termina com `Installer failed with exit code: 1602` ("You
cancelled the installation"). O caminho que funciona é a versão portátil, no seu perfil, no
PowerShell comum:

```powershell
$versao = "2.103.3"   # a mais nova em https://github.com/cli/cli/releases
$destino = "$env:LOCALAPPDATA\Programs\gh"
$zip = "$env:TEMP\gh.zip"
Invoke-WebRequest "https://github.com/cli/cli/releases/download/v$versao/gh_${versao}_windows_amd64.zip" -OutFile $zip
Expand-Archive $zip -DestinationPath $destino -Force
Remove-Item $zip

$bin = "$destino\bin"
$path = [Environment]::GetEnvironmentVariable("Path", "User")
if (($path -split ';') -notcontains $bin) {
    [Environment]::SetEnvironmentVariable("Path", "$path;$bin", "User")
}
```

Feche e reabra o terminal (ou o VS Code inteiro) e rode:

```powershell
gh --version
gh auth login     # GitHub.com -> HTTPS -> Login with a web browser
```

Para atualizar depois, rode o mesmo bloco com a versão nova. Sem o `gh`, todo o fluxo da seção 4
também funciona pelo site do GitHub.

No VS Code, desligue a ativação automática do venv (`settings.json` do usuário). Ela gera um aviso
de segurança a cada terminal, e o projeto não precisa dela, porque tudo roda por `uv run`:

```json
"python.terminal.activateEnvironment": false
```

### 2.2 Clonar e instalar

```powershell
git clone https://github.com/ERMInc/Br-Automation.git
cd Br-automation

uv sync --group dev --group test
```

> **Sempre com os dois grupos.** `uv sync` sem argumento **desinstala** o grupo `test`, e os testes
> que dependem dele passam a ser **pulados em silêncio**: você vê tudo verde sem ter testado.

### 2.3 Ligar os hooks (o passo que todo mundo esquece)

Sem isto, nenhuma barreira local roda e você só descobre o erro no CI, depois do push:

```powershell
pre-commit install
pre-commit install --hook-type pre-push
```

Para conferir, a pasta `.git/hooks/` precisa ter os arquivos `pre-commit` e `pre-push` (sem
`.sample` no nome).

### 2.4 Variáveis de ambiente

```powershell
Copy-Item .env.sample .env
```

Preencha só o que a sua tarefa precisa. Para a maior parte do trabalho, o `.env` pode ficar
**vazio**: os testes de rotina não usam credencial.

### 2.5 Conferir que está tudo de pé

```powershell
uv run dev check --no-mypy
uv run dev test -q -m "not real_api and not azure_sql"
```

Os dois têm que terminar sem falha. O primeiro confere manifestos e fronteiras; o segundo roda a
suíte inteira mais a paridade (alguns minutos). Pulados (`skipped`) são normais: são os testes que
exigem Fabric ou serviço real.

---

## 3. O mapa do repositório em 2 minutos

O repositório é um **monolito modular**: várias unidades Python (e uma web) num só lugar, cada uma
com fronteira travada por gate. Para ver o mapa clicando nas pastas, abra no navegador o guia visual
[docs/onboarding/br-automation-por-dentro.html](docs/onboarding/br-automation-por-dentro.html)
(o GitHub não desenha HTML: abra o arquivo do seu clone). A aula completa, em texto:
[docs/onboarding/arquitetura-monorepo.md](docs/onboarding/arquitetura-monorepo.md).

| Pasta | O que tem | Exemplo |
|---|---|---|
| `apps/` | os **apps**: o que roda de verdade. Só o app lê ambiente e monta adapters | `apps/field-automation/field-sync-job/` (o job do Fabric e os notebooks) |
| `products/` | a regra de negócio de um produto | `products/field-automation/` |
| `libs/` | bibliotecas compartilhadas: `platform`, `integrations`, `capabilities`, `domains`, `web` | `libs/integrations/arcgis/` |
| `tooling/` | a ferramenta `uv run dev ...` | |
| `deploy/fabric/` | o que vai para o Fabric: instalador pelo BOM, publicação, validação | `bom_install.py` |
| `.releases/` | o manifesto versionado de cada release de app (versões, sem hash) | |
| `tests/` | a suíte central (arquitetura, paridade, unitários antigos) | |
| `docs/` | arquitetura, decisões (ADR), base de conhecimento | `docs/kb/decisoes/` |

Cada unidade tem um **`unit.yaml`**: o manifesto com `id`, `kind`, `owners` e `depends_on`. É dele
que saem as fronteiras, o CODEOWNERS e o fecho de cada release. **Uma unidade só pode importar o que
declara em `depends_on`.**

Onde pôr um arquivo novo? Use a árvore de decisão da seção 4.4 da
[aula de arquitetura](docs/onboarding/arquitetura-monorepo.md#44-a-árvore-de-decisão-onde-ponho-este-arquivo).

---

## 4. Do problema ao merge: o fluxo completo

```text
1. Issue        o que fazer, em qual unidade, com critério de aceite
2. Branch       sai da origin/main, com o número da issue no nome
3. Código       pequeno, com teste, dentro da unidade certa
4. Commit       Conventional Commits, hooks de pre-commit rodam
5. Push         hooks de pre-push rodam (mypy, testes)
6. PR draft     o CI roda; ninguém é chamado para revisar ainda
7. Ready        CI verde -> "Ready for review"; o CODEOWNERS chama o revisor
8. Revisão      ajustes em commits novos na mesma branch
9. Squash merge a branch some, a issue fecha sozinha
10. Release     só quando o código precisa chegar ao Fabric (seção 8)
```

### 4.0 As branches e onde o CI roda

**Só existe uma branch permanente: a `main`.** Todo o resto é branch de trabalho, de vida curta, que
nasce da `origin/main` e morre no squash merge. **Não existem `develop` nem `testing`** (o modelo
antigo saiu com a [decisão 009](docs/kb/decisoes/009-trunk-based-e-release-por-app.md)). Se você
ainda vê essas branches no GitHub, a aposentadoria não terminou: não crie branch a partir delas nem
abra PR para elas. O checklist da aposentadoria está em
[docs/branch-strategy.md](docs/branch-strategy.md#transição-do-fluxo-antigo-aposentar-develop-e-testing).

| Branch | Quem cria | Vida | Para onde vai |
|---|---|---|---|
| `main` | já existe | permanente, protegida | ninguém empurra nela |
| `feat/<issue>-<resumo>`, `fix/...`, `chore/...`, `docs/...` | você | dias, não semanas | PR para a `main` |
| `chore/release-<app>` | quem faz o release | horas | PR para a `main` (seção 8) |
| `arquivo/...` | a plataforma | permanente, só leitura | nenhum lugar: é histórico |

**Onde o CI roda:**

- **Em todo PR para a `main`, inclusive em draft**, a cada push na branch do PR. É assim que você
  testa: abra o PR em draft logo no primeiro push.
- **Na aba Actions -> CI -> Run workflow**, numa branch sem PR, se precisar.
- **Nunca em push sem PR.** Branch empurrada sem PR não roda nada.
- O `release.yml` roda sozinho quando um PR de release entra na `main`.

**Branch longa é o risco principal do modelo.** Sem `develop` no meio, o PR vai direto para a base
de todo mundo. Se a sua branch passou de uma semana ou de umas 400 linhas, quebre em PRs menores.

### 4.1 Abrir a issue

**Todo trabalho começa numa issue**, inclusive correção pequena: é ela que diz o que é "pronto".

1. No GitHub, aba **Issues** -> **New issue**. Escolha o modelo:
   - **Tarefa**: feature, refatoração, documentação, chore;
   - **Relato de bug**: algo que funcionava e quebrou;
   - **Dúvida**: não abra issue, siga o [SUPPORT.md](SUPPORT.md);
   - **Segurança ou segredo vazado**: **nunca** issue, siga o [SECURITY.md](SECURITY.md).
2. Preencha **todos** os campos obrigatórios:
   - **Unidade**: o `id` do `unit.yaml` que a tarefa altera. Em dúvida, marque "nao sei" e pergunte
     antes de começar.
   - **Tipo**: `feat`, `fix`, `chore` ou `docs`.
   - **Objetivo**, **Escopo** (dentro e fora) e **Critérios de aceite**: frases que alguém consegue
     conferir com sim ou não.
3. **Título** curto e no imperativo, sem prefixo: "Permitir workflow sem e-mail", não
   "feat: workflow".
4. **Labels**: o modelo de Tarefa **não** aplica label sozinho. Aplique na barra lateral:
   - `tipo:feat`, `tipo:fix`, `tipo:chore` ou `tipo:docs`;
   - `unidade:<id>` (a mesma do campo Unidade);
   - `produto:field-automation`, se for do produto de campo.
5. **Regra de tamanho: uma issue, um PR, uma unidade.** Se a tarefa mexe em duas unidades (uma lib
   e o app, por exemplo), quebre em duas issues. A exceção é quando a mudança precisa entrar junta
   para nada quebrar no meio; nesse caso, diga isso na issue.
6. **Pronta para começar** quando: objetivo claro, unidade definida, critério de aceite conferível e
   ninguém mais trabalhando nela. Atribua a issue a você (**Assignees**) antes de criar a branch.

Pela linha de comando, o mesmo:

```powershell
gh issue create --title "Permitir workflow sem e-mail" --label "tipo:feat,unidade:field-automation,produto:field-automation"
```

(o `gh` abre o editor para o corpo; copie os campos do modelo de Tarefa.)

### 4.2 Criar a branch

A branch **sempre** sai da `origin/main` (a do servidor), nunca da sua `main` local, que pode estar
velha. Nome: `<tipo>/<numero-da-issue>-<resumo-curto>`.

O jeito recomendado, que já liga a branch à issue:

```powershell
gh issue develop 123 --name feat/123-workflow-sem-email --base main --checkout
```

Sem o `gh`:

```powershell
git fetch origin
git switch -c feat/123-workflow-sem-email origin/main
```

Tipos de branch: `feat/`, `fix/`, `chore/`, `docs/`. Não trabalhe com a `main` em checkout; o hook
`no-commit-to-protected-branch` recusa o commit se você tentar.

### 4.3 Desenvolver

- **Fique dentro da unidade da issue.** Precisou mexer em outra? Pare e pergunte: provavelmente é
  outra issue.
- **Respeite as camadas** (seção 11). O gate reprova import proibido, mas é mais barato acertar de
  primeira.
- **Escreva o teste junto.** Correção de bug começa por um teste que falha mostrando o bug.
- **PR pequeno.** O ideal é que alguém revise em 20 minutos. Trabalho grande entra em partes,
  desligado no app ou atrás de configuração, até ficar completo.
- **Mudou o `src/` de uma lib, produto ou do app?** Leia a seção 7 antes de abrir o PR: talvez a
  versão precise subir.

### 4.4 Commitar

Formato [Conventional Commits](docs/template-ia/git/commit-conventions.md), em português, no
imperativo. O **escopo** é o `id` da unidade (ou `notebooks`, `fabric`, `ci`, `docs`):

```text
feat(field-automation): permite workflow sem saida de e-mail
fix(arcgis): repete a consulta quando o token expira no meio da pagina
test(incremental-processing): cobre o checkpoint com CAS concorrente
docs: explica o fluxo de issue no CONTRIBUTING
chore(release): field-sync-job 0.2.34
```

| Tipo | Quando |
|---|---|
| `feat` | comportamento novo |
| `fix` | corrige comportamento errado |
| `refactor` | muda a estrutura sem mudar o comportamento |
| `test` | só testes |
| `docs` | só documentação |
| `chore` | versão, dependência, ferramental |
| `ci` | workflows do GitHub |

Corpo do commit: **o porquê**, não o que (o diff já mostra o que). Nada de linha de IA no rodapé.

```powershell
git add <arquivos>
git commit
```

Os hooks de pre-commit rodam agora (seção 5.1). Se um deles **corrigir** um arquivo (espaço no fim
da linha, isort, black), o commit falha de propósito: confira o que mudou, rode `git add` de novo e
commite outra vez.

### 4.5 Validar antes do push

```powershell
uv run dev affected                                        # o que a sua branch afeta
uv run dev test --affected -q -m "not real_api and not azure_sql"
uv run dev check                                           # manifesto, versões, fronteiras e mypy
```

### 4.6 Push e PR em draft

```powershell
git push -u origin feat/123-workflow-sem-email
```

**O que acontece ao dar `git push`:** antes de enviar qualquer coisa ao GitHub, o Git roda os
hooks de pre-push **na sua máquina** (mypy, validação do deploy e testes; leva alguns minutos, e o
terminal parece parado enquanto isso). Os hooks de pre-push apenas verificam: correções automáticas
de whitespace, line ending, Black e isort rodam no pre-commit, para um push após rebase não
reescrever arquivos históricos da branch.

```text
git push
   |
   v
hooks de pre-push na sua máquina
   |-- algum falhou?   -> o push é CANCELADO, nada vai para o GitHub.
   |                      Corrija, commite e rode o git push de novo.
   |-- todos passaram? -> os commits são enviados ao GitHub.
```

O que roda em cada hook está na seção 5.2. Eles só existem se você fez a seção 2.3; sem ela, o push
sai sem checagem e o erro só aparece no CI.

**Depois do push, abra o PR.** O push só manda o código; o CI do GitHub começa quando o PR existe:

```powershell
gh pr create --base main --draft --fill
```

Ou pelo site: **Compare & pull request** -> setinha do botão -> **Create draft pull request**.

No PR:

1. **Título** em Conventional Commits, porque ele vira a mensagem do commit na `main`:
   `feat(field-automation): permite workflow sem saida de e-mail`.
2. **Descrição**: preencha o template. As seções que importam de verdade aqui:
   - **Resumo** e **Escopo** (dentro e fora);
   - **Uso de IA**: marque e responda as perguntas por escrito, se houve (seção 4.9);
   - **Testes executados**, com o comando que você rodou;
   - **Build, deploy e rollback**, se a mudança vai para o Fabric (seção 8);
   - a linha `Closes #123`, que fecha a issue no merge.
   Itens do template que não se aplicam a este repositório (Harness, Security Champion, métricas)
   podem ficar desmarcados: escreva "não se aplica".
3. Espere o **`CI OK`** ficar verde. O draft é a pista livre: empurre quantas vezes precisar.

### 4.7 Pedir revisão e responder

1. CI verde -> **autorrevisão** -> **Ready for review**. Na autorrevisão, leia o diff inteiro na aba
   **Files changed** do GitHub (não no editor) e comente você mesmo os trechos que acharia estranhos
   num PR alheio. Depois disso o GitHub chama os donos do CODEOWNERS sozinho (seção 6).
2. O revisor comenta. Responda **com commits novos na mesma branch**, nunca com branch nova.
3. **Todo push novo derruba a aprovação anterior** (regra do ruleset), e quem empurrou por último
   não pode aprovar. Depois de ajustar, peça a revisão de novo (botão de reciclar ao lado do nome do
   revisor).
4. A `main` andou e deu conflito? Atualize a **sua** branch:

   ```powershell
   git fetch origin
   git rebase origin/main
   # resolva os conflitos, git add, git rebase --continue
   git push --force-with-lease
   ```

   `--force-with-lease` só na **sua** branch de trabalho. Na `main` o servidor recusa qualquer
   force-push.

### 4.8 Merge e depois

- O merge é **só squash**. Quem clica é o autor, depois da aprovação e do `CI OK` verde.
- A branch remota é apagada sozinha e a issue fecha pelo `Closes #123`.
- Na sua máquina: `git fetch --prune` e apague a branch local (`git branch -d <nome>`).
- O merge **não** publica nada no Fabric. Publicar é release (seção 8).

### 4.9 Revisão de código gerado por IA

O checklist do template de PR é o resumo do processo inteiro e continua valendo. Esta seção explica
o que está por trás dos itens de IA: os erros que a IA comete com mais frequência e que o CI **não**
pega. Vale para o autor (na autorrevisão) e para o revisor.

**O que não gastar tempo revisando:** formatação, lint, tipos, fronteiras entre unidades, testes
rodando, bandit e pip-audit. Os hooks e o `CI OK` já cobrem (seção 5).

**O que revisar, em ordem de prioridade:**

1. **Teste que não testa nada.** É o mais perigoso, porque o CI fica verde. Desconfie de:
   - teste **existente** alterado no mesmo PR que o código (a IA tende a ajustar o teste até ele
     passar, em vez de corrigir o código);
   - `assert` enfraquecido ou trocado por "não deu erro";
   - `skip`, `xfail` ou mudança de marcador sem explicação;
   - mock que só confere a si mesmo (o teste chama o mock e verifica que o mock foi chamado).

   Teste de mesa: quebre o código de propósito e rode o teste. Ele precisa falhar.
2. **Coisa plausível que não existe ou não funciona no ambiente real.** Função, parâmetro, flag ou
   comportamento de biblioteca que parece certo e não é. Caso real deste repositório:
   `%pip install {lista}` funciona no notebook Python do Fabric e **não** no kernel PySpark, que
   recebe o texto `{lista}` literal. Tudo que roda fora do pytest (Fabric, ArcGIS, e-mail, Azure)
   precisa de evidência de execução real ou de link para a documentação oficial.
3. **Barreira enfraquecida.** A IA remove obstáculos para "fazer funcionar". Cada item abaixo exige
   justificativa escrita no PR:
   - `# noqa`, `# type: ignore`, `# nosec`;
   - `except Exception:` amplo, `pass` em bloco de erro, fallback silencioso;
   - validação removida;
   - mudança em `.github/`, `.pre-commit-config.yaml`, `CODEOWNERS`, `unit.yaml` ou `tooling/`.
4. **Atalho no fluxo.** A IA conhece o caminho curto e usa. Caso real: versão de app subida com
   `dev bump` em vez de `dev release` (seção 7.3), e wheels com a mesma versão e conteúdo diferente
   chegando ao Fabric. Pergunta do revisor: "isso seguiu este CONTRIBUTING ou deu a volta?"
5. **Efeito colateral fora do repositório.** Gravar no ArcGIS, mandar e-mail, apagar dado, mexer em
   checkpoint, chamar API com credencial, logar dado pessoal ou segredo. Para a IA é uma linha
   qualquer; para o negócio é a mais cara. Leia cada uma dessas chamadas com calma.
6. **Afirmação sem prova.** Na descrição do PR, na documentação ou em comentário: "testes
   passando", "o gate protege", "compatível com produção". Caso real: a documentação dizia que o
   gate de versão estava ativo, e ele estava inerte (seção 13). Toda afirmação de que algo funciona
   vem com o comando rodado e a saída colada.
7. **Escopo e reinvenção.** Arquivo que a issue não pede, refatoração desnecessária, helper novo
   quando já existe um parecido, dependência nova.

**Tamanho do PR (recomendação, não bloqueio):** mire em até **cerca de 400 linhas** alteradas de
código escrito (à mão ou por IA). Arquivo gerado (`uv.lock`, `CODEOWNERS`, wheels, saídas de
`uv run dev gen`) não conta. Acima disso, prefira dividir em PRs menores; se não fizer sentido
dividir, explique na descrição por quê. Diff grande gerado por IA não se revisa de verdade, só se
folheia.

**Revisão por IA complementa, não substitui.** Rodar uma revisão automática antes de abrir o PR
ajuda a pegar erro bobo, mas a aprovação do CODEOWNER é humana e obrigatória. O revisor pode pedir
"rode isto e cole a saída" em qualquer ponto, e "foi a IA que escreveu" não é resposta para "por que
isso está aqui?".

---

## 5. As barreiras: o que barra você, onde e como resolver

São cinco camadas. Cada uma tem um motivo real: quase todas nasceram de um incidente.

```text
pre-commit (cada commit)  ->  pre-push (cada push)  ->  CI "CI OK" (cada PR)
      ->  ruleset do GitHub (merge na main)  ->  release.yml + instalador do Fabric (deploy)
```

### 5.1 Hooks de pre-commit (no `git commit`)

| Hook | O que barra | Como resolver |
|---|---|---|
| `no-commit-to-protected-branch` | commit com a `main` em checkout | `git switch -c feat/...` e commite lá |
| `trailing-whitespace`, `end-of-file-fixer`, `mixed-line-ending` | espaço no fim, falta de quebra de linha, CRLF | já corrigem sozinhos: `git add` e commite de novo |
| `check-yaml`, `check-json` | YAML/JSON quebrado | corrija a sintaxe |
| `check-added-large-files` | arquivo acima de 500 KB | não versione binário grande (planilha, PDF, dump) |
| `check-merge-conflict`, `check-case-conflict` | marcador de conflito esquecido, nomes que só diferem em maiúscula | resolva o conflito / renomeie |
| `black`, `isort` | formatação e ordem de imports | já corrigem sozinhos: `git add` e commite de novo |
| `flake8` (com `flake8-docstrings`) | estilo e docstring | corrija o que ele aponta |
| `validate-deployment-structure` | estrutura de deploy do Fabric quebrada | leia a mensagem; envolve `deploy/` ou notebook |
| `dev-check` | `unit.yaml` inválido, `.importlinter`/CODEOWNERS desatualizados, import proibido entre unidades, **versão que não subiu** | a mensagem traz o comando (`uv run dev gen` ou `uv run dev bump <unidade> patch`) |
| `check-workflow-json` | JSON de workflow fora do schema | corrija o JSON |

### 5.2 Hooks de pre-push (no `git push`)

| Hook | O que barra |
|---|---|
| `no-commit-to-protected-branch` | push para a `main` |
| `validate-deployment-runtime` | imports e `dry_run` do deploy do Fabric |
| `mypy` (`uv run dev check`) | erro de tipo |
| `pytest-unit` | teste quebrado |

### 5.3 CI (no PR): um check só, o `CI OK`

O `.github/workflows/ci.yml` tem vários jobs, e o ruleset exige **um**: o `CI OK`, que só fica verde
se todos os outros passarem.

| Job | O que confere |
|---|---|
| Lint | `isort`, `flake8` e `mypy` |
| Manifesto e fronteiras | `uv run dev check --no-mypy` |
| Unidades afetadas + Testes | os testes das unidades que a branch toca, mais os consumidores delas, em Python 3.13 (o 3.14 é informativo) |
| Paridade | o comportamento do job continua igual ao de antes da refatoração |
| Frontend | `pnpm build` e `pnpm test`, se tocou na parte web |
| Segurança | `bandit` (reprova), busca de credencial do ArcGIS no código (reprova), `pip-audit` (informativo) |
| Estrutura do Fabric | `deploy/fabric/validate_structure.py` |
| Workflows | JSONs de workflow contra o schema |
| Build dos wheels | os wheels saem com `Metadata-Version: 2.4`, a que o Fabric aceita |

> **Hook e CI não são idênticos hoje.** O `black` e o `flake8-docstrings` rodam **só** no hook (o
> CI não tem o `black` e roda o `flake8` sem o plugin). O `bandit` e o `pip-audit` rodam **só** no
> CI. Se o CI reprovar algo que o hook deixou passar, a correção é a mesma: rode a ferramenta que o
> CI aponta. O motivo de cada diferença está em
> [docs/kb/hook-e-ci-precisam-checar-a-mesma-coisa.md](docs/kb/hook-e-ci-precisam-checar-a-mesma-coisa.md).

### 5.4 Ruleset do GitHub (no merge)

Configurado por `scripts/setup-rulesets.sh` (detalhes em
[docs/branch-strategy.md](docs/branch-strategy.md#checklist-para-repositório-novo)). Na `main`:

- push direto, force-push e deleção: **recusados** no servidor;
- merge só por **PR**, só **squash**, histórico linear;
- exige o **`CI OK`** verde;
- exige **1 aprovação de CODEOWNER** (seção 6);
- **push novo derruba aprovação** anterior;
- **quem fez o último push não pode aprovar**;
- **ninguém** na lista de bypass, nem administrador.

Nas tags `*@*` (release): só o GitHub Actions cria, move ou apaga.

### 5.5 Release e instalação no Fabric (no deploy)

- O CI do PR constrói os wheels **uma vez**, em Linux. O `release.yml` não constrói nada: ele
  **promove** esse artefato, depois de conferir que é o da árvore de arquivos que entrou na `main` e
  que cada wheel bate com o BOM. Só então cria a tag e o GitHub Release.
- O notebook no Fabric instala pelo BOM e **para** (`PARE: ...`) se faltar wheel ou se algum tiver
  sha256 diferente. Wheel solto subido à mão não entra.

---

## 6. CODEOWNERS: quem pode aprovar o quê

### 6.1 Como funciona

- O arquivo [.github/CODEOWNERS](.github/CODEOWNERS) diz quem é dono de cada pasta. Ele é **gerado**
  por `uv run dev gen` a partir do campo `owners` de cada `unit.yaml` e do
  [tooling/repo.yaml](tooling/repo.yaml). **Nunca edite à mão**: o `dev check` reprova o
  CODEOWNERS que não bate com o gerado.
- Quando um PR toca uma pasta, o GitHub pede a revisão dos donos dela. O ruleset exige a aprovação
  de **pelo menos um** dono.
- **Os próprios `unit.yaml` e o ferramental são da plataforma** (`platform_owners` no
  `tooling/repo.yaml`): `.github/`, `tooling/`, `deploy/`, `scripts/`, `.releases/`,
  `pyproject.toml`, `uv.lock`, `.pre-commit-config.yaml`, `.importlinter`. Isso impede alguém de se
  pôr como dono de uma unidade e aprovar o próprio PR
  ([ADR 012](docs/kb/decisoes/012-manifesto-unit-yaml.md)).

### 6.2 O que isso significa para quem não é dono

- **Você pode** criar branch, commitar, abrir PR e mexer em qualquer arquivo **na sua branch**. O
  gate não impede editar; ele impede **entrar na `main`** sem aprovação.
- **Você não consegue** mergear sem a aprovação de um dono da pasta que tocou, nem com o CI
  vermelho, nem por push direto.
- **Ninguém aprova o próprio PR** (regra do GitHub), e quem empurrou o último commit também não
  aprova o PR em que empurrou.

### 6.3 Como está hoje

Os três donos (`@moura-erm`, `@samuel-matos-erm`, `@Yuri-Stavel`) são donos de **tudo**. Na prática,
qualquer PR precisa da aprovação de um deles. Quando o time crescer, cada unidade pode ganhar donos
próprios:

1. abra uma issue `chore` para a plataforma;
2. no PR, edite o `owners` do `unit.yaml` da unidade e rode `uv run dev gen`;
3. commite o `unit.yaml` **e** o CODEOWNERS regenerado. Como o `unit.yaml` é da plataforma, um dos
   donos da plataforma precisa aprovar.

Dono novo precisa ser **colaborador** do repositório. Usuário com nome errado no `owners` é
ignorado pelo GitHub **sem aviso**. Depois de trocar, abra um PR de teste e confira se o GitHub
chamou o dono certo.

---

## 7. Versionamento

### 7.1 Cada unidade tem a sua versão

A versão de cada lib, produto e app está no `pyproject.toml` dela. Mexer numa unidade sobe **só a
versão dela** ([ADR 002](docs/kb/decisoes/002-versionamento-independente-por-pacote.md)).

```powershell
uv run dev version                          # versão de cada unidade
uv run dev bump arcgis patch                # 0.2.0 -> 0.2.1, só ela
```

### 7.2 Quando subir a versão (regra do time)

Todas as unidades ainda estão em `0.x`. A regra:

| Parte | Quando | Exemplo |
|---|---|---|
| `patch` (0.2.0 -> 0.2.1) | correção ou ajuste interno, sem mudar o que outras unidades importam | corrigir parsing de data |
| `minor` (0.2.0 -> 0.3.0) | função, classe ou adapter novo, **ou** mudança no que outras unidades importam (em `0.x`, quebra também é `minor`) | adapter Spark novo; parâmetro novo obrigatório |
| `major` (0.x -> 1.0.0) | só por decisão registrada em ADR | estabilizar a API pública |

**Quando é obrigatório:** sempre que o `src/` de uma unidade que vai para o Fabric mudou desde o
último release. Teste, README e `unit.yaml` não contam: não mudam o que o Fabric instala.

**Por que é obrigatório:** o Fabric decide o que instalar pelo **número**. Mesmo número com outro
conteúdo já derrubou produção (2026-09-01, `ImportError`): o Fabric manteve o wheel antigo.

**Em que PR:** o bump vai **no mesmo PR** da mudança de código.

### 7.3 O app só sobe no release

A versão do **app** (`field-sync-job`) **não** se sobe com `dev bump`. Ela sobe no
`uv run dev release`, que primeiro prova que o conjunto inteiro funciona (seção 8).

### 7.4 Dependências

- Entre unidades: **sem pino** (`"davbr-arcgis"`, nunca `"davbr-arcgis==0.2.0"`).
- De terceiros: em **faixa** (`"requests>=2,<3"`). A trava de verdade é o `uv.lock`, que é um só
  para o repositório inteiro.
- Dependência nova: `uv add --package <distribuição> "<pacote>>=X,<Y"`. Commite o `pyproject.toml`
  e o `uv.lock` juntos e justifique no PR. Se ela precisar ir para o Fabric e não existir lá, tem que
  entrar nos `terceiros` do [deploy/fabric/apps.yaml](deploy/fabric/apps.yaml) (como o `reportlab`);
  pergunte antes.

---

## 8. Análise para deploy e release

Merge na `main` não muda nada no Fabric. Para o código chegar lá, alguém faz um **release**. Esta
seção é o roteiro de quem faz.

### 8.1 Precisa de release?

Sim, se o PR mudou **qualquer** destes:

- `src/` de uma unidade do fecho do app (veja o `depends_on` do `unit.yaml` do app);
- um notebook em `apps/field-automation/field-sync-job/notebooks/`;
- `deploy/fabric/` (o instalador vai para o Built-in).

Mudança só em teste, docs ou CI não precisa de release.

### 8.2 Antes do release: as perguntas da análise

Responda por escrito na seção "Build, deploy e rollback" do PR de release:

| Pergunta | Se a resposta for sim |
|---|---|
| Muda o schema de alguma tabela Delta (coluna nova, tipo novo)? | plano de migração e de volta, **antes** do release; fale com a plataforma |
| Muda variável de ambiente ou segredo do Key Vault? | atualize o notebook e o `.env.sample`, e avise quem opera |
| Muda notebook? | reimporte no Fabric (o notebook não vem no wheel) |
| Muda workflow JSON ou template? | confira com `scripts/validate_workflows.py` e no dry-run |
| Muda e-mail ou destinatário? | rode em `DRY_RUN = True` e confira o destinatário antes |
| Precisa de terceiro novo no Fabric? | `deploy/fabric/apps.yaml` e o wheel no Built-in |
| Dá para voltar? | escreva o plano de volta: qual versão, quais arquivos |

### 8.3 O release, passo a passo

```powershell
git fetch origin
git switch -c chore/release-field-sync-job origin/main

uv run dev check                                       # tudo em dia? (versões, fronteiras, mypy)
uv run dev release field-sync-job patch --dry-run      # mostra o fecho e o que mudou desde o último release
```

Leia a saída do dry-run: a lista de unidades com versão nova tem que bater com o que entrou desde
o último release. Unidade com código novo e **mesmo** número é bug: suba com `dev bump`.

```powershell
uv run dev release field-sync-job patch
```

Ele roda, em ordem: os testes do fecho e a paridade; o gate de versão e fronteiras; o bump do app;
um ensaio do build em `dist/field-sync-job/`; a gravação de `.releases/field-sync-job.json` (o
manifesto: o app, a versão e a versão de cada unidade, **sem sha256**). Falhou em qualquer etapa,
para tudo.

> O build local é só um ensaio: se ele quebra, o CI quebraria. **O pacote oficial é o que o CI do PR
> constrói em Linux.** Por isso o hash não vai para o git: o wheel feito no Windows tem sha256
> diferente do feito no Linux, e nenhum dos dois é o que importa depois do merge.

> O `dev release` roda os testes **sem** o filtro de marcador. Rode-o com o `.env` sem credencial
> real de ArcGIS ou de Azure SQL, para não disparar teste autenticado.

Depois:

1. Commit `chore(release): field-sync-job X.Y.Z` com o `pyproject.toml` do app, o `uv.lock` e o
   `.releases/field-sync-job.json`. Abra o PR como na seção 4.
2. No CI do PR, o job **Build dos wheels** constrói e guarda os wheels (`release-candidate-<árvore>`).
   Como o PR muda o manifesto, o mesmo job **simula a promoção**: acha o artefato, baixa, confere
   cada wheel contra o BOM e o BOM contra o manifesto, e prepara a publicação sem criar nada. Se
   falhar, o erro aparece **no PR**, antes do merge.
3. **Antes do merge, confira que o CI rodou sobre a `main` atual.** O release só publica o conteúdo
   exatamente testado: se a `main` andou depois do CI, ele não acha o artefato e falha. O CI avisa
   isso num PR de release; se o aviso aparecer, atualize a branch e rode o CI de novo.
4. No merge, o `release.yml` só promove (`scripts/release_promote.py`): acha o artefato pela árvore do
   commit, confere e cria a tag `field-sync-job@X.Y.Z` e o GitHub Release juntos.
5. Homologação e produção: seção 9. Não há job de ambiente: a publicação e o smoke são manuais.

Release que falhou **antes** de criar a tag (por exemplo, sem artefato): o número não foi
publicado, e o caminho é um novo `uv run dev release` com a versão seguinte, num novo PR.

### 8.4 Promoção e volta

- **Mesmo artefato** em homologação e produção. Nunca gere outro build para produção.
- **Produção só depois de a homologação passar** no roteiro de
  [validacao-e-substituicao.md](products/field-automation/docs/validacao-e-substituicao.md).
- **Plano de volta:** republicar no Built-in os arquivos do release anterior (eles estão no GitHub
  Release da tag anterior) e reimportar os notebooks daquela tag.

---

## 9. Operação no Microsoft Fabric

### 9.1 O ambiente

- **Notebooks em kernel PySpark, Spark Runtime 2.0** (Python 3.13). O notebook "Python puro" do
  Fabric só tem até Python 3.12 e **não** instala as nossas unidades, que exigem 3.13
  ([nota](docs/kb/notebook-python-do-fabric.md), [ADR 010](docs/kb/decisoes/010-python-3-13-e-lock-unico.md)).
- O motor das tabelas vem de `FABRIC_ENGINE` (`spark` nos notebooks PySpark).
- **Nunca deixe dois jobs agendados ao mesmo tempo** sobre o mesmo Lakehouse (por exemplo, o job
  Spark e o antigo em notebook Python).

### 9.2 O que vai no Built-in de cada notebook

Em *Resources -> Built-in*, de **cada** notebook que importa o app (job, painel, vigia, smoke,
setup):

- todos os arquivos de `dist/field-sync-job/` (ou do GitHub Release): os wheels, o
  `field-sync-job.bom.json` e o `bom_install.py`;
- o `reportlab-*.whl`, que não sai do build e precisa continuar lá.

Apague as versões antigas dos **nossos** wheels; não apague o `reportlab`. O comando
`python deploy/fabric/publish.py plan|sync` faz essa conta numa pasta espelho
([deploy/fabric/README.md](deploy/fabric/README.md)).

### 9.3 Rodar um notebook depois de trocar wheels

1. **Pare a sessão** (o módulo antigo fica em memória; reinstalar não troca).
2. Rode do começo. A célula de instalação imprime a versão do app e a lista de wheels. Confira o
   número.
3. Notebooks PySpark instalam com `pip_install` (do `bom_install.py`). **Não** troque por `%pip
   install {lista}`: no kernel PySpark o `%pip` não expande variável. Há teste para isso.
4. O job começa em `DRY_RUN = True`. Só passe para `False` depois de conferir a saída.

### 9.4 Os notebooks

| Pasta | Para quê |
|---|---|
| `jobs/` | o job agendado (`field_sync_job.ipynb`, PySpark) |
| `setup/` | preparar o Lakehouse e validar o ambiente, uma vez por workspace |
| `smoke/` | validar o ambiente antes de agendar o job |
| `maintenance/` | painel para pausar um survey com segurança e o vigia que avisa janela esquecida ([README](apps/field-automation/field-sync-job/notebooks/maintenance/README.md)) |
| `diagnostics/`, `validacao/` | investigação e medições pontuais |

O roteiro completo de homologação e troca em produção, com o que esperar de cada saída:
[products/field-automation/docs/validacao-e-substituicao.md](products/field-automation/docs/validacao-e-substituicao.md).

---

## 10. Testes

```powershell
# Rotina: só o que a branch afeta, sem teste autenticado
uv run dev test --affected -q -m "not real_api and not azure_sql"

# A suíte inteira, mais a paridade
uv run dev test -q -m "not real_api and not azure_sql"

# Um arquivo
uv run pytest caminho/do/test_coisa.py -v
```

| Marcador | O que é | Roda por rotina? |
|---|---|---|
| `real_api` | fala com o ArcGIS de verdade | **não** |
| `azure_sql` | fala com um Azure SQL de teste | **não** |
| `fabric` | precisa de PySpark/Delta do Fabric | pula sozinho fora do Fabric |
| `paridade` | o job continua se comportando como antes | sim, o `dev test` roda sempre |

Onde pôr o teste: dentro da unidade (`libs/.../tests/`, `products/.../tests/`,
`apps/.../tests/`). A pasta `tests/` da raiz é a suíte central (arquitetura, paridade e os testes
antigos).

---

## 11. Padrões de código

### 11.1 Fronteiras entre unidades

| Tipo | Onde | Pode depender de |
|---|---|---|
| **platform** | `libs/platform/` | `platform` |
| **integration** | `libs/integrations/` | `platform` |
| **capability** | `libs/capabilities/` | `platform`, `capability` |
| **domain** | `libs/domains/` | `platform`, `capability`, `integration` (só em `adapters/`) |
| **product** | `products/` | `platform`, `capability`, `integration`, `domain` |
| **app** | `apps/` | tudo, menos outro app. É o único que lê ambiente e monta adapters |

Dentro de domain e produto, a ordem das camadas é `adapters -> application -> ports -> domain`. A
camada `domain/` não importa integração, não lê relógio nem disco. O `uv run dev check` reprova o
que fugir disso. Detalhes: [docs/ARQUITETURA.md](docs/ARQUITETURA.md).

### 11.2 Gerados: nunca à mão

`.importlinter` e `.github/CODEOWNERS` saem de `uv run dev gen`. Mudou um `unit.yaml`? Rode o
`dev gen` e commite os dois juntos.

### 11.3 Unidade nova

Projeto Python da mesma stack **não** vira repositório novo; vira uma unidade aqui:

```powershell
uv run dev new <platform|integration|capability|domain|product> <id> --depends-on <ids> --dry-run
uv run dev new app <produto>/<app> --runtime <fabric-job|fastapi-api|react-web> --dry-run
```

Sem o `--dry-run`, cria de verdade. Abra issue antes: unidade nova muda a arquitetura e passa pela
plataforma. Modelos: [tooling/README.md](tooling/README.md).

---

## 12. Erros comuns e como sair deles

| Sintoma | Causa | O que fazer |
|---|---|---|
| Teste "passa", mas devia falhar | `uv sync` sem os grupos apagou o grupo `test` e os testes foram pulados | `uv sync --group dev --group test` |
| `dev check`: "o src/ mudou ... e a versao continua X" | código mudou sem bump | `uv run dev bump <unidade> patch` (ou `minor`, seção 7.2) |
| `dev check`: gerados desatualizados | mexeu em `unit.yaml` sem regenerar | `uv run dev gen` e commite |
| `dev check`: contrato quebrado (`BROKEN`) | import proibido entre unidades ou camadas | mova o código ou declare o `depends_on`; pergunte antes de mexer em `unit.yaml` |
| Hook não rodou no commit | hooks não instalados | seção 2.3 |
| Commit falhou depois de o hook "consertar" | o hook alterou o arquivo | `git add` e commite de novo |
| PR sem botão de merge | falta `CI OK` ou aprovação, ou o PR é draft | veja os checks e o "Ready for review" |
| Aprovação sumiu | push novo derruba aprovação | peça a revisão de novo |
| Fabric: `unexpected keyword argument` ou `ImportError` | o Built-in tem wheel velho | confira as versões na célula de instalação; republique o release |
| Fabric: `PARE: o Built-in nao bate com o BOM` | wheel faltando ou com conteúdo diferente | republique os arquivos do mesmo release, todos juntos |
| Fabric: `Invalid requirement: '{lista}'` | `%pip` com variável no kernel PySpark | use o `pip_install` (seção 9.3) |
| PowerShell: "executar software de fornecedor não confiável" | política `AllSigned` | seção 2.1 e a [nota do Windows](docs/kb/ambiente-local-no-windows.md) |
| `'pre-commit' is not recognized`, mas o `uv tool install` diz "already installed" | a pasta de ferramentas do uv (`%USERPROFILE%\.local\bin`) não está no PATH | `uv tool update-shell` e abra um terminal novo |
| `winget install --id GitHub.cli` termina com `exit code: 1602` | o instalador MSI pede administrador | instale o zip portátil (seção 2.1.1) |

---

## 13. Pontos em aberto (o que ainda não protege)

Esta seção diz onde a proteção descrita acima **ainda não está completa**, para ninguém confiar
num gate que não existe. Cada item tem dono na plataforma.

1. **Gate de versão desligado até o primeiro release novo.** O `dev check` compara o `src/` com o
   último `.releases/field-sync-job.json`. Esse arquivo ainda não existe: só o retrato antigo
   (`.releases/field_sync_job.json`, com os nomes de pacote anteriores à refatoração). Sem ele, o
   gate **pula o app em silêncio** e imprime "Versoes em dia". Até o primeiro
   `uv run dev release field-sync-job` entrar na `main`, **confira o bump à mão** (seção 7.2).
2. **Hooks dependem de cada pessoa instalar.** Nada obriga o `pre-commit install`. O CI é a rede de
   segurança; a seção 2.3 é obrigatória para o time.
3. **Hook e CI ainda divergem** em `black`, `flake8-docstrings`, `bandit` e `pip-audit`
   (seção 5.3). Não há varredura de segredo genérica (como `gitleaks`): o CI só procura credencial
   do ArcGIS.
4. **Ruleset: confirme que está aplicado.** O `scripts/setup-rulesets.sh` sem argumento mostra o
   estado; em *Settings -> Rules -> Rulesets* tem que aparecer `main` e `tags-de-release`, ativos.
5. **A aposentadoria da `develop` e da `testing` não terminou.** As duas ainda existem no GitHub e a
   `develop` ainda está no gatilho do CI. Os passos que faltam, com os comandos, estão em
   [docs/branch-strategy.md](docs/branch-strategy.md#transição-do-fluxo-antigo-aposentar-develop-e-testing).
   Até lá: não crie branch a partir delas nem abra PR para elas.
6. **A publicação no Built-in é manual** e não há job de homologação nem de produção no GitHub: a
   infraestrutura ainda não está pronta. Ver [deploy/fabric/README.md](deploy/fabric/README.md).

---

## 14. Ajuda, segurança e base de conhecimento

- **Dúvida ou travou:** [SUPPORT.md](SUPPORT.md). Antes de perguntar, procure em
  [docs/kb/](docs/kb/README.md) e nas [decisões](docs/kb/decisoes/README.md).
- **Vulnerabilidade ou segredo vazado:** [SECURITY.md](SECURITY.md). **Nunca** issue pública.
- **Convivência:** [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- **Descobriu algo que custou para achar** (um gotcha, uma decisão)? Escreva a nota na KB no
  mesmo PR, seguindo a [regra de captura](AGENTS.md#a-regra-de-captura-da-kb). Nunca ponha valor de
  variável, credencial, ID de recurso ou caminho da sua máquina em nota.
