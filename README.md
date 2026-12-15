> **Traducción en curso:** esta rama todavía no está completamente traducida al español.
> Por ahora están traducidos `TRILHA-DE-ESTUDO.md`, `tooling/README.md` y
> `products/field-automation/docs/kb/README.md`; los demás documentos siguen en portugués.

<p align="center">
  <img src="libs/web/erm-design-system/public/brand/hero/erm_brazil_001.jpg" alt="ERM Brasil" width="100%"/>
</p>

<p align="center">
  <img src="libs/web/erm-design-system/public/brand/ERM_Symbol_Master_RGB.svg" alt="Logo ERM" width="72" height="72"/>
</p>

<h1 align="center">Br-Automation</h1>
<p align="center"><strong>Monorepo do time de automação da ERM Brasil — biblioteca <code>davbr</code> + convenções de projeto</strong></p>

## O que é este repositório

`Br-Automation` é **a plataforma viva** de automação da ERM Brasil: **um monorepo só**, onde
produtos, apps e as bibliotecas `davbr_*` crescem lado a lado e compartilham o mesmo código.
Projeto novo da família **não vira um repositório novo** — vira uma **unidade nova aqui dentro**
(`uv run dev new`), herdando tudo o que já existe.

Ele **também carrega** um kit de convenções reaproveitáveis — base de conhecimento, protocolo de
decisão, branch/CI e um frontend com a identidade ERM. Elas nasceram aqui e ficam disponíveis para
**copiar** quando um trabalho realmente precisar viver num repositório à parte.

> **Duas naturezas, uma principal.** O coração deste repo é a **plataforma viva** — cresce no
> próprio lugar. As convenções são o **secundário**: um kit para *copiar* quando um projeto for
> genuinamente separado (outra linguagem, deploy ou produto à parte).

## A plataforma (monorepo davbr) — o principal

Todo projeto da família `davbr` que compartilha a stack **vive neste monorepo**, dividido em três
tipos de lugar:

| Pasta | O que guarda | Hoje |
|---|---|---|
| `apps/<produto>/<app>/` | o que sobe sozinho (job, API, CLI, site): lê o ambiente, monta e executa | `field-automation/field-sync-job`, o job do campo no Fabric |
| `products/<produto>/` | as regras e o vocabulário de um produto | `field-automation` (`davbr_field_automation`) |
| `libs/` | o que é reutilizável entre produtos: plataforma, integrações, capacidades e domínios genéricos | 10 libs Python `davbr_*` e o design system ERM |

A dependência só desce (app → produto → libs), fiscalizada por ferramenta. Cada unidade tem
**versão própria** e sobe sozinha; o app só muda de versão no release, depois dos testes.

- **Comece por aqui:** [CONTRIBUTING.md](CONTRIBUTING.md), o passo a passo de ponta a ponta
  (máquina, issue, branch, PR, barreiras, versão, deploy no Fabric), e o guia visual
  [docs/onboarding/br-automation-por-dentro.html](docs/onboarding/br-automation-por-dentro.html):
  o mapa das pastas, as regras e uma rodada do job, numa página interativa. O GitHub não desenha
  HTML: baixe o arquivo (ou abra pelo clone) e abra no navegador.
- **Arquitetura** (tipos de unidade, regra entre eles, camadas, quem fiscaliza):
  [docs/ARQUITETURA.md](docs/ARQUITETURA.md). A explicação longa, com o porquê de cada regra:
  [docs/onboarding/arquitetura-monorepo.md](docs/onboarding/arquitetura-monorepo.md).
- **Versão, release e deploy** (versão por unidade, release do app com teste, BOM com hash,
  homologação e produção): [docs/versionamento-e-deploy.md](docs/versionamento-e-deploy.md).
- **Onde fica cada coisa:** [docs/kb/mapa-codigo.md](docs/kb/mapa-codigo.md).
- **O produto de campo** (estado, KB, guia de agente):
  [products/field-automation/README.md](products/field-automation/README.md).

```bash
uv sync --group dev --group test               # o ambiente (sempre com os grupos)
uv run dev new <kind> <id> --depends-on <ids>  # unidade nova (ver tooling/README.md)
uv run dev check                               # manifesto, gerados, import-linter e mypy
uv run dev affected                            # unidades que a sua branch afeta
uv run dev test --affected                     # os testes dessas unidades
uv run dev bump <unidade> patch                # sobe SÓ essa unidade
uv run dev release <app> patch                 # prova o prato (testes) e empacota para deploy
```

## Visão de futuro

Hoje a plataforma é um **monolito modular**: unidades instaláveis, isoladas por fronteira de código
travada por `import-linter`, todas no mesmo runtime, sem rede entre elas. Isso é **estratégia
deliberada**: construir com fronteiras bem definidas primeiro e só extrair um serviço de rede
quando houver motivo concreto (escala, time dono, cadência de deploy ou tecnologia diferente).
Microsserviço é uma opção de extração, não uma meta
([ADR 003](docs/kb/decisoes/003-microservico-e-opcao-nao-meta.md)).

O que já aponta para esse caminho: cada **app** já é um processo implantável à parte; as **portas**
já separam quem chama de quem implementa; e o **produto** não importa outro produto. O que faltaria
para extrair um serviço (fronteira de dado no Lakehouse, contrato de rede no lugar da porta em
memória) está na [aula de arquitetura](docs/onboarding/arquitetura-monorepo.md), seção 12.

## As convenções reaproveitáveis (kit) — o secundário

Quatro peças que a plataforma já usa e que **um repositório novo e separado** pode copiar para
nascer com o mesmo padrão ERM, em vez de reconstruí-las do zero:

1. **Base de conhecimento destilada** (`docs/kb/`) — o resumo que a IA lê primeiro em vez de
   reexplorar o código a cada sessão, e que uma pessoa nova lê antes do doc longo.
2. **Protocolo de decisão auditável** (`.github/agents/`, `.claude/`) — todo gotcha, decisão ou
   caminho não óbvio passa por um rito de dupla checagem antes de virar nota, em vez de depender do
   palpite de quem estava plugado na hora.
3. **Convenção de branch/CI pronta** (`.github/workflows/`, `scripts/`) — trunk-based, com a `main`
   protegida por ruleset e PR obrigatório desde o primeiro commit, sem precisar reabrir essa
   discussão a cada repositório novo.
4. **Identidade ERM para sites** (`libs/web/erm-design-system`) e um **template de site React**
   (`tooling/templates/react-web`): shell de navegação, tokens de design, logos e ícones oficiais
   já extraídos da Plataforma Unificada ERM, para o projeto nascer parecendo ERM em vez de
   genérico. Site novo: `uv run dev new app <produto>/<app> --runtime react-web`.

A instalação dessas convenções num repositório separado está em [Como copiar o kit para um repositório separado](#como-copiar-o-kit-para-um-repositório-separado).

## Visão geral

```mermaid
flowchart TB
    subgraph REPO["Br-Automation — plataforma viva (monorepo davbr)"]
        direction LR
        UNITS["apps/ · products/ · libs/<br/>as unidades crescem aqui"]
        TOOL["tooling/ (uv run dev)<br/>scaffold · check · bump · release"]
        KIT["convenções (kit)<br/>docs/kb · .claude · .github · libs/web"]
    end
    NEW["Projeto davbr<br/>mesma stack"] -->|"vira uma unidade aqui dentro"| UNITS
    REPO -. "copiar as convenções" .-> SEP["Repositório separado<br/>outra linguagem / produto à parte"]
```

## O que tem aqui

```
apps/field-automation/field-sync-job/   o job do campo (composition root) e os notebooks do Fabric
products/field-automation/              o produto de campo: domínio, portas, casos de uso, adapters
  docs/                                 a KB, o estado atual e o legado do produto
  AGENTS.md                             o guia de quem trabalha no produto (pessoa ou IA)
libs/
  platform/                             davbr_platform: configuração, log, http, tempo
  integrations/                         davbr_arcgis, davbr_fabric, davbr_notifications
  capabilities/                         davbr_document_rendering, davbr_tabular_export, davbr_templating
  domains/                              davbr_workflow_execution, davbr_incremental_processing, davbr_artifact_lifecycle
  web/erm-design-system/                @davbr/erm-design-system: a identidade ERM (SPEC-RM-51)
tooling/                                `uv run dev`: manifesto unit.yaml, gates, afetados, scaffold, build, release
  templates/                            os modelos do `dev new`: python-lib, fabric-job, fastapi-api, react-web
deploy/fabric/                          BOM, instalador (bom_install.py) e publicação no Built-in
tests/                                  testes do repositório: arquitetura, paridade, deploy
scripts/                                templates em branco, validador de workflows, rulesets e GitHub
.releases/                              o BOM de cada release de app
pyproject.toml, uv.lock                 o workspace uv (Python 3.13) e o lock único
.importlinter, .github/CODEOWNERS       GERADOS dos unit.yaml por `uv run dev gen`
package.json, pnpm-workspace.yaml       o workspace Node: libs/web, o template e os sites

docs/
  ARQUITETURA.md                        tipos de unidade, regra entre eles, camadas, quem fiscaliza
  versionamento-e-deploy.md             versão por unidade, release do app, BOM, ambientes
  onboarding/arquitetura-monorepo.md    a aula de arquitetura, com o porquê de cada regra
  onboarding/br-automation-por-dentro.html  o guia visual: pastas, regras, rodada do job (abrir no navegador)
  branch-strategy.md                    trunk-based: o modelo de branches e o gate por CI
  kb/                                   a base de conhecimento da PLATAFORMA (índice: kb/README.md)
    decisoes/                           as ADRs (001 a 018, menos as do produto)
  planning/                             os planos e as specs da refatoração (refatoracao-monorepo/)
  examples/                             o uso do app como biblioteca
  legado/                               histórico: a absorção do campo e o resumo antigo

.claude/                                o hook de frescor da KB e o comando /kb-sync
.github/
  agents/                               o agente e o protocolo de decisão A → B → C
  prompts/kb-sync.prompt.md             o /kb-sync no Copilot Chat
  workflows/ci.yml, release.yml         a CI (agregada no check "CI OK") e o release por app
```

## Como copiar o kit para um repositório separado

> Este é o caminho **secundário** — só quando o trabalho for genuinamente um repositório à parte
> (outra linguagem, produto ou deploy separado). Projeto Python `davbr` da mesma stack **não** faz
> isto: vira um pacote aqui mesmo (ver [A plataforma](#a-plataforma-monorepo-davbr--o-principal)).

1. Copie as pastas `docs/kb/`, `.claude/` e `.github/agents/` inteiras para a raiz do repositório
   novo. Se o projeto já tiver `.claude/settings.json` ou `.github/agents/`, **funda o conteúdo** em
   vez de sobrescrever — não descarte hooks/agentes que já existam lá.
2. O hook de frescor **já funciona nos dois**: a documentação oficial do Copilot lista
   `.claude/settings.json` como um dos locais que o próprio hook system dele lê (ao lado de
   `.github/hooks/*.json`), então `kb-freshness.sh` roda igual em Claude Code e em Copilot no VS
   Code — não precisa duplicar nem adaptar. O que **não** é compartilhado é o comando de barra:
   `.claude/commands/kb-sync.md` só existe para o Claude Code. Por isso o kit já traz
   `.github/prompts/kb-sync.prompt.md` — mesmo conteúdo, no formato que o Copilot Chat reconhece
   como `/kb-sync`.
3. Cole o bloco abaixo no `CLAUDE.md` (ou equivalente) do projeto novo — é o que faz alguém (ou a
   IA) *usar* a KB em vez de só ela existir parada no repositório:

   ```markdown
   ## A regra da fonte destilada

   `docs/kb/` é a **fonte destilada**: leia-a primeiro e só vá ao código ou aos docs longos quando
   ela não responder. Ela não substitui `docs/` — resume e aponta. Quando divergirem, o **código**
   vale; corrija a nota. Mapa das fontes longas: [docs/kb/fontes/README.md](docs/kb/fontes/README.md).

   ## A regra de captura

   Ao terminar uma tarefa que produziu conhecimento não óbvio — um gotcha, uma decisão, um caminho
   que custou para achar — **escreva a nota e avise depois**, em lista curta. Não pergunte se pode.
   O diff do PR é onde se revisa, como em qualquer código.

   **O que substitui a aprovação é o protocolo, não o palpite.** Decidir *se* vira nota, *qual* nota
   e *onde* ela vai passa obrigatoriamente pelo rito A → B → C de
   [.github/agents/skills/decision-protocol.md](.github/agents/skills/decision-protocol.md), com o
   papel das empresas feito por
   [.github/agents/software-engineer.agent.md](.github/agents/software-engineer.agent.md). Só depois
   do protocolo é que se escreve.

   A Empresa B tem **três perguntas obrigatórias** neste contexto:

   1. **Está fundamentada no código, ou só em outro documento?** Nota destilada de destilado é
      repetição que envelhece em dobro. Se o assunto não foi verificado na fonte, o veredito é ler o
      código primeiro — não escrever mais rápido.
   2. **A KB já cobre isso?** Antes de declarar buraco, abra as notas vizinhas.
   3. **Isso é conhecimento ou é mapa?** Documento que só precisa ser encontrado vira linha em
      `docs/kb/fontes/README.md`, não nota. O número certo de notas novas é frequentemente zero.

   Toda nota leva `cobre:` no frontmatter, com o caminho mais estreito que ainda a representa, e uma
   linha no índice `docs/kb/README.md`; use o modelo em `docs/kb/templates/nota-padrao.md` (ou
   `docs/kb/templates/decisao-padrao.md` para ADR).

   **Nunca** ponha em nota: valor de variável de ambiente, credencial, token, connection string, ID
   de recurso/ambiente, caminho absoluto de máquina ou e-mail de pessoa. Notas vão para o git. Cite
   o **nome** da variável, nunca o valor.
   ```

   O rito A → B → C por trás desse parágrafo, resumido:

   ```mermaid
   sequenceDiagram
       participant Dev as Pessoa/IA
       participant A as Empresa A (proposta)
       participant B as Empresa B (auditoria cética)
       participant C as Empresa C (arbitragem)
       Dev->>A: Formula a solução inicial
       A->>B: Envia para auditoria
       alt Convergência
           B-->>Dev: Valida — segue para entrega
       else Divergência
           B->>C: Reporta a falha ou o caminho alternativo
           C-->>Dev: Decide entre A e B, com base em dados
       end
   ```

4. Preencha `docs/kb/glossario.md`, `docs/kb/gotchas.md`, `docs/kb/mapa-codigo.md` e
   `docs/kb/fontes/README.md` conforme o projeto novo ganhar conteúdo real — eles nascem vazios de
   propósito.

## Convenção de branches e CI

Todo projeto novo nasce trunk-based: só a `main`, que recebe mudança apenas por PR — nunca push
direto. Passo a passo completo em [docs/branch-strategy.md](docs/branch-strategy.md); resumo:

1. Copie `.github/workflows/ci.yml`, `scripts/setup-rulesets.sh` e `docs/branch-strategy.md` para o
   repositório novo.
2. Depois de criar o repositório no GitHub, rode `scripts/setup-rulesets.sh --apply` (exige
   [GitHub CLI](https://cli.github.com/) instalada e autenticada com conta admin). Ele deixa só o
   squash merge e cria os rulesets da `main` (PR, `CI OK`, revisão de CODEOWNERS, sem force-push) e
   das tags de release `*@*`.
3. Edite `.github/workflows/ci.yml`: no `Br-Automation` ele é a **CI real da plataforma** (lint,
   import-linter, testes em Python 3.13 (3.14 informativo), segurança e build dos wheels do Fabric). Num
   repositório separado, adapte os jobs à stack de destino — o esqueleto que vale copiar é o
   agregado `CI OK` (job `ci-ok`), o único check que o ruleset exige.

## Frontend (React + MVVM, identidade ERM)

<p align="center">
  <img src="libs/web/erm-design-system/public/brand/hero/erm_brazil_004.jpg" alt="Hero ERM Brasil" width="49%"/>
  <img src="libs/web/erm-design-system/public/brand/hero/erm_brazil_013.jpg" alt="Hero ERM Brasil" width="49%"/>
</p>

Scaffold de frontend extraído do frontend da Plataforma Unificada ERM (leitura only — nenhuma
modificação foi feita lá): mesma identidade visual, mesmo shell de navegação, mesma arquitetura
MVVM. **A identidade ERM (cores, logos, tipografia, ícones) é sempre literal** — não genericize a
marca; troque só o que é específico do negócio de origem.

Composição do shell (`app/App.tsx`):

```mermaid
flowchart TB
    TopBar["TopBar — faixa da marca"] --> AppRail["AppRail — rail de serviços (NAV_ITEMS)"]
    AppRail --> Sidebar["Sidebar — itens do serviço ativo"]
    Sidebar --> AppSheet["AppSheet — folha elevada com o conteúdo"]
    AppSheet --> Screen["Screen — tela real do serviço (ex.: ExampleView)"]
    HomeHub["HomeHub — home quando nenhum serviço está ativo"] -.-> AppSheet
```

### O que veio literal (marca ERM)

- **Tokens de design** (`styles/erm.css` da lib): paleta oficial (verdes + Mint), tipografia
  Cambria/Verdana, radius, sombras, todos com o motivo do valor documentado (contraste medido,
  WCAG) — copiados sem alteração.
- **Logos** (5 SVG) e **182 ícones oficiais** da biblioteca ERM em `public/brand/` da lib —
  numerados (`General_001.svg` … `General_182.svg`), sem nome semântico. Escolha visualmente os
  que fizerem sentido, ponha no `brand-icons.json` do site e rode `pnpm icons` para gerar o mapa
  tipado.
- **6 fotos de hero** (`public/brand/hero/`) usadas na faixa de entrada da home.

### O que veio como padrão, não como cópia literal

- **Shell de navegação** (`TopBar` + `AppRail` + `Sidebar` + `AppSheet` + `HomeHub`): rail de
  ícones que no desktop fica na lateral e no celular (≤900px) vira barra fixa no rodapé — o mesmo
  conceito do SharePoint/Minerva da ERM. A quantidade de ícones é dirigida por `lib/nav.ts`
  (`NAV_ITEMS`): 1 item = 1 ícone; sem RBAC embutido, os componentes só recebem a lista já pronta.
- **Arquitetura MVVM**: `models/` (contratos), `views/` (telas), `lib/` (regras puras/config),
  `i18n/` (catálogo + provider). Sem router e sem lib de UI — navegação é estado, do jeito que o
  projeto de origem decidiu (evita dependência grande para um shell de poucos componentes).
- **Tela de exemplo** (`views/example/ExampleView.tsx`) e a navegação de exemplo (`lib/nav.ts`)
  existem só para o padrão ficar visível rodando — apague e substitua pelas telas reais do projeto.

### O que **não** veio (decisão registrada)

- **RBAC de renderização** (`Subject`, filtro de visibilidade por papel, porta `AuthProvider`) não
  foi escafoldado — os papéis do projeto de origem são de negócio e não generalizam. O padrão fica
  **recomendado** para quem for implementar autorização de verdade:
  [docs/kb/decisoes/001-rbac-de-renderizacao-recomendado.md](docs/kb/decisoes/001-rbac-de-renderizacao-recomendado.md).

### Como começar um site novo

1. `uv run dev new app <produto>/<app> --runtime react-web` (com `--dry-run` antes, para ver os
   arquivos). O site nasce em `apps/<produto>/<app>`, ligado à `@davbr/erm-design-system`.
2. `pnpm install` na raiz e `pnpm --filter @davbr/<app> build`: confirma que o site compila antes
   de mexer.
3. Edite `src/lib/nav.ts`: troque `NAV_ITEMS` pelos serviços e telas reais. Escolha os ícones
   olhando os SVGs em `libs/web/erm-design-system/public/brand/icons/`, ponha no
   `brand-icons.json` e rode `pnpm icons`.
4. Apague `src/views/example/` e crie as views reais em `src/views/<dominio>/`.
5. Se o projeto precisar de autorização de renderização, implemente o padrão da ADR 001 **do
   zero, com os papéis do próprio projeto** — não copie um `authz.ts` de outro lugar.
