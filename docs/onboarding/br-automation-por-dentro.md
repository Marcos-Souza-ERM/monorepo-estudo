# Guia visual do monorepo (versao Markdown)

> Conversao do guia visual interativo. O texto estatico foi convertido; filtros, exploracao por clique e conteudo inserido por JavaScript foram omitidos.
> Fonte original: `docs/onboarding/br-automation-por-dentro.html`.

Br-Automation por dentro

Plataforma de automação · ERM Brasil · novembro de 2026

# Br-Automation  por dentro

Como o monorepo está organizado depois da refatoração, quais regras ele cobra, como contribuir sem quebrar nada, em que pé está o projeto e onde ainda dá para melhorar. Feito para quem vai trabalhar no código a partir de agora.

 **13**  unidades: 1 app, 1 produto, 11 libs

 **4.191**  testes na suíte do dia a dia

 **23**  contratos de importação no CI

 **RM-00 a RM-60**  specs da refatoração feitas no código

 [O mapa](#mapa) [As pastas](#pastas) [As unidades](#unidades) [As regras](#regras) [Uma rodada do job](#rodada) [Como contribuir](#contribuir) [Versão e entrega](#entrega) [Onde estamos](#estado) [Oportunidades](#oportunidades) [Para ler depois](#leitura)

1 · O mapa

## Três lugares, e a dependência só desce

Antes, o mesmo comportamento estava espalhado em 9 pacotes  `davbr*`  que misturavam motor genérico com o negócio de campo. Agora cada pasta tem um papel só, e quanto mais embaixo, mais genérico e mais estável.

appapps/<produto>/<app>/

O que sobe sozinho: lê o ambiente, escolhe os adapters, monta e executa. Único que importa tudo.
 `field-sync-job`

depende de ↓

productproducts/<produto>/

As regras e o vocabulário de um produto. Produto não importa produto.
 `field-automation`

depende de ↓

domainlibs/domains/

Regra de negócio genérica, com estado. Usa integração só na camada  `adapters/` .
 `workflow-execution`  `incremental-processing`  `artifact-lifecycle`

capabilitylibs/capabilities/

Mecanismo técnico sem dono de negócio.
 `document-rendering`  `tabular-export`  `templating`

integrationlibs/integrations/

Cliente de UM sistema externo; não sabe o que é regra de negócio.
 `arcgis`  `fabric`  `notifications`

platformlibs/platform/

O que todo app usa: configuração, log, http, relógio.
 `platform`

 **Fora das unidades:**   `tooling/`  (a CLI  `uv run dev`  e os modelos do  `dev new` ),  `deploy/fabric/`  (BOM, instalador, publicação),  `tests/`  (arquitetura, paridade, deploy),  `scripts/`  e  `docs/` . Há também uma unidade TypeScript,  `libs/web/erm-design-system` , a identidade ERM para sites.

2 · As pastas, pelo produto de campo

## Cada pasta responde a uma pergunta

O jeito mais rápido de entender a estrutura é andar por ela com o produto que já existe. Primeiro o que o produto faz; depois cada pasta, com o que mora nela e por quê; por fim uma peça real atravessando as pastas e as perguntas para decidir onde o seu código vai.

### O produto de campo em 30 segundos

Técnicos preenchem fichas no  **Survey123**  (ArcGIS). De 5 em 5 minutos o job olha o que mudou em cada survey e, para cada  **workflow**  configurado, gera as saídas: o PDF do relatório, o Excel, o CSV de volta para o ArcGIS e o e-mail para a equipe ou o cliente. Guarda até onde já leu (checkpoint), não roda duas vezes ao mesmo tempo (lease) e registra cada arquivo gerado (rastreio).

Tem também a  **manutenção de surveys** : um painel e um vigia para quando alguém altera um survey no ArcGIS (desligar o workflow, avançar o checkpoint, reprocessar sem e-mail, religar).

### O que é um workflow, e por que isso é um produto

Um workflow é um arquivo  `workflow_*.json` : "quando o survey X mudar, gere o relatório Y e mande para Z".  **Relatório novo é JSON novo, não código novo.**  Os workflows reais moram no OneLake, nunca no git.

Survey, layer, ficha, repeat, workflow de campo: é vocabulário de um negócio. Por isso o código que fala essa língua mora em  `products/field-automation/` , e o que serviria a qualquer automação (checkpoint, lease, PDF, cliente do ArcGIS) desceu para  `libs/` .

### Explore as pastas

- apps/ app

- field-automation/field-sync-job/

- src/field_sync_job/

- wiring/

- maintenance/

- notebooks/

- products/field-automation/ produto

- src/davbr_field_automation/

- domain/

- ports/

- application/

- adapters/

- workflows/

- pipeline.py

- tests/

- workflows/

- docs/

- libs/ libs

- domains/

- capabilities/

- integrations/

- platform/

- web/erm-design-system/

- tooling/ regras

- deploy/fabric/ entrega

- .releases/ entrega

- tests/ repositório

- docs/

- scripts/

- dev/pdf_generator/

- storage/

-  fora do git

### Uma peça atravessando as pastas: o checkpoint

O checkpoint guarda até onde o job já leu cada layer de cada survey. Ele passa por seis lugares, e cada um tem um motivo para estar onde está.

-
 apps/field-automation/field-sync-job/src/field_sync_job/wiring/persistence.py   **O app escolhe o motor.**   `build_checkpoint_store`  devolve  `DeltaCheckpointStore`  no Fabric com  `FABRIC_ENGINE=spark`  (o padrão),  `DeltaRsCheckpointStore`  com  `FABRIC_ENGINE=delta-rs`  e  `SQLite3CheckpointStore`  na máquina;  `build_update_checkpoint`  põe o cache e a ponte do campo por cima. Por que aqui: só o app sabe em que ambiente está.

-
 products/…/application/sync_changes/checkpoint_policy.py   **O caso de uso lê e grava pela porta.**  Decide quando avançar o checkpoint, sem saber se atrás há Delta ou SQLite. Por que aqui: é orquestração de um passo da rodada, na etapa  `sync_changes` .

-
 products/…/ports/update_checkpoint.py   **A porta, no vocabulário do campo.**   `UpdateCheckpointPort.get_checkpoint(survey_id, table_id, workflow_id)` . Por que aqui: é o que o caso de uso precisa; nos testes, um falso implementa a mesma porta.

-
 products/…/domain/sync_changes/checkpoint_key.py   **A regra pura: o formato da chave.**   `build_checkpoint_key`  monta  `wf_<workflow>_survey_<id>_layer_<n>` , única fonte da verdade desse formato. Por que aqui: é regra do campo e se testa só com valores.

-
 products/…/adapters/incremental_processing/update_checkpoint_store.py   **A ponte entre o campo e o motor genérico.**  Converte  `UpdateCheckpoint`  (survey, layer, último EditDate) em  `Checkpoint`  (source_id, stream_id, cursor) e volta, com a chave do  `LegacyCheckpointKeyCodec` . Por que aqui: é adapter que conhece survey e layer, então é do produto, e mantém a linha gravada igual à de produção.

-
 libs/domains/incremental-processing/   **O motor genérico.**   `Checkpoint` ,  `CheckpointStorePort`  e um adapter por tecnologia:  `delta_rs/` ,  `spark/` ,  `sqlite/` ,  `azure_sql/` ,  `memory/` , com escrita condicional (CAS). Por que aqui: "processar só o que mudou desde a última vez" serve a qualquer automação; não sabe o que é survey.

### Onde vai o meu código? Pergunte nesta ordem

 Lê variável de ambiente, segredo, ou escolhe entre implementações?  o app: settings.py, vaults.py, wiring/

 É tela, comando de CLI ou célula de notebook?  o app: maintenance/, commands/, cli.py (o notebook só chama)

 Serviria a outro produto, sem palavra do campo na API?  libs/ (as quatro perguntas da ADR 008 decidem o tipo)

 Toca o mundo: disco, Delta, ArcGIS, e-mail?  products/…/adapters/

 Coordena passos usando portas?  products/…/application/<etapa>/ (e a porta nova em ports/)

 Dá para testar só com valores, sem relógio nem I/O?  products/…/domain/

3 · As unidades

## Cada unidade tem manifesto, dono e versão

Uma unidade é uma pasta com  `unit.yaml` : um pacote, testes próprios, README e versão própria. O manifesto declara o tipo e de quem ela pode depender; o  `.importlinter`  e o  `CODEOWNERS`  são gerados dele.

|  | Unidade
 | Tipo
 | Pacote
 | Versão
 | Linhas (src)
 | Arq. de teste
 | Ciclo

|  |  `field-sync-job`
 | app
 |  `field_sync_job`
 | 0.2.33
 | 3.944
 | 27
 |  production

|  |  `field-automation`
 | product
 |  `davbr_field_automation`
 | 0.7.0
 | 21.119
 | 83
 |  pilot

|  |  `workflow-execution`
 | domain
 |  `davbr_workflow_execution`
 | 0.4.0
 | 5.032
 | 22
 |  pilot

|  |  `incremental-processing`
 | domain
 |  `davbr_incremental_processing`
 | 0.3.0
 | 2.314
 | 11
 |  pilot

|  |  `artifact-lifecycle`
 | domain
 |  `davbr_artifact_lifecycle`
 | 0.3.0
 | 1.457
 | 11
 |  pilot

|  |  `document-rendering`
 | capability
 |  `davbr_document_rendering`
 | 0.4.0
 | 7.283
 | 7
 |  pilot

|  |  `tabular-export`
 | capability
 |  `davbr_tabular_export`
 | 0.2.0
 | 274
 | 3
 |  pilot

|  |  `templating`
 | capability
 |  `davbr_templating`
 | 0.2.0
 | 272
 | 3
 |  pilot

|  |  `arcgis`
 | integration
 |  `davbr_arcgis`
 | 0.2.0
 | 3.110
 | 11
 |  pilot

|  |  `fabric`
 | integration
 |  `davbr_fabric`
 | 0.2.0
 | 1.003
 | 6
 |  pilot

|  |  `notifications`
 | integration
 |  `davbr_notifications`
 | 0.3.0
 | 1.102
 | 5
 |  pilot

|  |  `platform`
 | platform
 |  `davbr_platform`
 | 0.3.0
 | 1.206
 | 8
 |  pilot

Versões de 2026-11-12; linhas e testes medidos em 2026-11-05. A lista viva:  `uv run dev version` . Produção ainda roda a versão antiga (0.2.32, pacotes  `davbr*` , notebook Python com delta-rs); a nova está em homologação no Spark Runtime 2.0.

4 · As regras

## Fiscalizadas por ferramenta, não por boa vontade

O  `uv run dev check`  roda o mesmo no hook de pre-push e no CI: valida o manifesto, os arquivos gerados, os contratos de importação e o mypy. Se ele reprova, o PR não entra.

### Entre unidades (regra D1)

|  | A unidade é…
 | …pode depender de

|  |  `platform`
 | platform

|  |  `integration`
 | platform

|  |  `capability`
 | platform, capability

|  |  `domain`
 | platform, capability, integration (só em  `adapters/` )

|  |  `product`
 | platform, capability, integration, domain

|  |  `app`
 | tudo, menos outro app

E nunca: produto importando produto; integração ou capability importando domain; ciclo.

### Dentro de domain e product

 **adapters/**  fala com o mundo: Spark, delta-rs, SQLite, disco, ArcGIS, e-mail

 **application/**  os casos de uso: orquestram portas, não sabem de onde o dado vem

 **ports/**  os contratos (Protocol/ABC) que a application usa

 **domain/**  a regra pura: sem relógio, sem I/O, sem integração

Uma camada só importa as de baixo. O relógio chega por parâmetro: o  `domain/`  recebe  `now` , nunca chama  `datetime.now` .

### As etapas do produto

O  `field-automation`  divide a  `application/`  em etapas, e uma etapa não importa a de cima:  `maintenance`  →  `sync_changes`  →  `build_outputs`  →  `commit_outputs` . Buscar mudança no ArcGIS, montar documento e e-mail, devolver CSV; a manutenção de surveys fica acima de todas porque usa o reprocessamento e lê checkpoint.

 **Quando um código vai para  `libs/` ?**  Quando responde "sim" às quatro perguntas da ADR 008: a API não carrega vocabulário de produto; outro tipo de produto usaria; dá para testar sozinho; tem dono. Cuidado com o "é genérico, vai para a platform": é assim que nascia o antigo  `davbrcore` .

5 · Uma rodada do job

## De 5 em 5 minutos, atravessando o código

O que acontece quando o agendamento do Fabric dispara o notebook de produção.

-
 **O notebook só instala e chama.**   `jobs/field_sync_job.ipynb`  (kernel PySpark, Spark Runtime 2.0) instala os wheels pelo BOM com o  `pip_install`  (conferindo o sha256), aponta os cofres do Key Vault e a pasta de workflows, e chama  `field_sync_job.main.run()` .

-
 **O app monta.**   `settings.py`  é o único que lê ambiente;  `wiring/`  escolhe os adapters pelo  `FABRIC_ENGINE`  (Spark no Fabric, SQLite e disco na máquina) e entrega as portas ao produto.

-
 **A sonda pergunta "tem trabalho?".**  Antes de gravar lease e log, uma consulta só de leitura ao ArcGIS. Em 96% das rodadas não há mudança, e o ciclo vazio caiu de 260 s para 25 s no notebook Python (no Spark há ainda o tempo de abrir a sessão).

-
 ** `sync_changes`  busca as mudanças**  desde o checkpoint de cada layer ( `davbr_arcgis`  para a consulta,  `davbr_incremental_processing`  para o checkpoint com CAS).

-
 ** `build_outputs`  monta as saídas:**  o PDF pelo  `davbr_document_rendering` , o Excel pelo  `davbr_tabular_export` , o e-mail pelo  `davbr_notifications`  (AWS com reserva no Power Automate), e o rastreio em  `generated_files` .

-
 **O checkpoint avança**  e o ciclo deixa a linha  `run_cycle`  em  `flow_step_logs` , que é o sinal de vida do agendador.

6 · Como contribuir

## Trunk-based, PR pequeno, gate único

Todo trabalho começa numa issue. A branch sai da  `origin/main`  e volta para a  `main`  por PR com squash; não existem mais  `develop`  nem  `testing` . O CI só roda em PR: para vê-lo antes de pedir revisão, abra o PR em draft. Para entrar, o  `CI OK`  verde e a aprovação de um dono. O passo a passo inteiro, com cada barreira e como resolvê-la, está no  `CONTRIBUTING.md` .

### O dia a dia

```text
 `uv sync --group dev --group test   # sempre com os grupos
pre-commit install                 # uma vez: liga os hooks
pre-commit install --hook-type pre-push
uv run dev check                   # manifesto, contratos, mypy
uv run dev affected                # o que a branch afeta
uv run dev test --affected         # os testes disso
uv run dev test -q -m "not real_api and not azure_sql"
uv run pytest -m paridade          # o job continua igual`
```

### Criar uma unidade

```text
 `uv run dev new capability pdf-x \
  --depends-on platform --dry-run
uv run dev new app campo/api \
  --runtime fastapi-api
uv run dev gen                     # .importlinter, CODEOWNERS`
```

Modelos:  `python-lib` ,  `fabric-job` ,  `fastapi-api` ,  `react-web` . Nasce com o nome final  `davbr_<nome>` .

|  | Quero…
 | Vai em…

|  | mudar uma regra do campo
 |  `products/field-automation/src/.../domain/`  (regra pura) ou  `application/<etapa>/`  (caso de uso)

|  | falar com um sistema novo
 | um cliente em  `libs/integrations/`  e o adapter no  `adapters/`  de quem usa

|  | algo que outro produto também usaria
 | uma lib nova ou existente (as quatro perguntas)

|  | escolher adapter, ler variável de ambiente
 | o app:  `settings.py`  e  `wiring/`

|  | uma tela ou célula do Fabric
 | o app; o notebook só importa e chama (teste de arquitetura trava)

|  | um workflow de cliente
 | fora do git: OneLake ( `WORKFLOWS_DIR` ); no repo só o schema e exemplos saneados

### Mover sem reescrever

Ao tirar código de um lugar (notebook, app) para outro: primeiro um teste de caracterização que prende o comportamento atual, com os valores esperados tirados do código antigo; depois o corpo vai como está, e muda só o que a camada exige (relógio injetado, I/O atrás de porta), dito no commit; o mesmo teste roda contra o código novo. O exemplo completo é a caracterização da manutenção de surveys (SPEC-RM-52).

### Regras que valem para todos

Identificadores em inglês; comentários, docs e commits em português. Conventional Commits. Nunca crédito de IA nem emoji em commit, PR ou comentário. Nenhum dado ou nome de cliente no repositório (ADR 014). Teste do dia a dia não fala com serviço real: ArcGIS, e-mail, checkpoint e Key Vault entram por falsos.

7 · Versão e entrega

## Cada unidade sobe sozinha; o app só no release

Mexeu numa unidade, sobe só ela ( `dev bump` ). O  `dev check`  reprova  `src/`  mudado sem bump. O app muda de versão no  `dev release` , que testa o fecho antes.

-
 `uv run dev release field-sync-job patch`  testa o fecho e a paridade, sobe o app, ensaia o build e grava o manifesto em  `.releases/field-sync-job.json`  (versões, sem hash).

-
PR com o bump e o manifesto. O CI constrói os wheels  **uma vez** , em Linux, e simula a promoção. Na  `main` , o  `release.yml`  não constrói nada: acha o artefato da árvore, confere os hashes e cria a tag  `field-sync-job@X.Y.Z`  e o GitHub Release.

-
Homologação e produção (manuais, a partir do GitHub Release): os wheels vão para Resources → Built-in e o smoke instala pelo BOM e confere o sha256.

8 · Onde estamos

## A refatoração do código terminou; falta a ida ao Fabric

As specs RM-00 a RM-60 estão feitas no código, em commits que ainda vão virar PR. O que falta não é código: PR, ambientes, release e os testes no Fabric.

 **Ondas 0–1**
Decisões (ADRs 008 a 018), baseline e paridade, segurança, poda inicial, Python 3.13, trunk-based, manifesto  `unit.yaml` , build por fecho e BOM. RM-00 a RM-07

 **Ondas 2–4**
As libs: platform, arcgis, fabric, notifications, templating, tabular-export, document-rendering (entrada neutra), e os três domínios. RM-10 a RM-32

 **Onda 5**
O produto  `davbr_field_automation`  composto e os arquivos grandes divididos. RM-40, RM-41

 **Onda 6**
O app em  `apps/field-automation/`  com  `wiring/` ; a lib web; a manutenção de surveys fora do notebook. RM-50, RM-51, RM-52

 **Onda 7**
Os 9 pacotes antigos e o que sobrava na raiz saíram; a documentação e a KB foram reescritas e separadas por produto. RM-60

  **Esperando decisão**
A poda do código que existe mas não roda em produção (RM-03, itens M01 a M11): o recebimento por webhook, o polling simples, o ETL Bronze/Silver/Gold, a sincronização de lookup e outros pedaços menores. Para cada um: remover, manter como piloto com teste de ponta a ponta, ou manter.

9 · Oportunidades

## Onde ainda dá para melhorar

Levantadas no código, com o tamanho do esforço. Nenhuma bloqueia a ida ao Fabric. As marcadas como decisão precisam de alguém escolher antes de alguém codar.

 Todas Pequenas Médias Grandes ou decisão

  **Um motor Delta só** Spark e delta-rs vivem lado a lado em cada domínio  grande · decisão

Cada domínio tem  `adapters/spark/`  e  `adapters/delta_rs/`  (e o checkpoint ainda SQLite e Azure SQL). Produção antiga roda delta-rs; a versão nova vai de Spark, porque o notebook Python do Fabric não tem Python 3.13. Escolher um só corta a manutenção pela metade, mas muda produção: é decisão com medição, não refatoração (ADR 016, D9 da RM-70).

  **A poda M01 a M11** quatro classes sem ninguém que as instancie, e mais  decisão

 `WebhookProcessor` ,  `PollingProcessor` ,  `CsvUpdateOrchestrator`  e  `AttachmentPipeline`  têm zero instanciações (recontado em 2026-11-06); o ETL e o lookup também não são montados. Código que ninguém executa apodrece sem avisar: o mypy já achou dois defeitos dentro dessa lista. Ver  `docs/kb/codigo-que-ninguem-liga.md` .

  **Os testes do motor de PDF moram no produto** 7.283 linhas e 7 arquivos de teste na lib  média

A maior parte do que exercita o  `davbr_document_rendering`  está em  `products/field-automation/tests/`  ( `reports/`  e os testes de layout e paginação). Uma mudança no motor só é pega pelos testes do produto. Trazer para a lib os que não dependem do campo deixa o motor testável sozinho, que é uma das quatro perguntas.

  **Arquivos acima de 600 linhas** cinco arquivos no limite  média

 `pdf/report_pdf_renderer.py`  (786),  `maintenance/panel.py`  do app (731, as quatro telas),  `renderers/barcodes.py`  (656),  `timer_update_check_orchestrator.py`  (611; o  `_check_and_sync`  tem cerca de 450 linhas) e  `email_delivery_service.py`  (603). O painel divide fácil, uma tela por módulo. Os orquestradores pedem caracterização antes.

  **Defeitos antigos do campo** A06 a A19, da lista de achados  média

A renovação do token do ArcGIS (A06), o lookback aplicado uma vez só (A07), anexos e metadados sem o  `retry_session`  (A08), o  `workflow_id`  no  `list_checkpoints`  do Azure SQL (A16), a partição no  `MERGE`  de  `workflow_execution_logs`  (A17), o fuso explícito no templating (A19). Cada um é pequeno; juntos estão na RM-70.

  **O produto depende de todas as libs** e por isso não tem contrato de dependência  pequena

O  `unit.yaml`  do  `field-automation`  declara as 10 libs Python, então não sobra nada para o  `.importlinter`  proibir. Vale conferir se todas são usadas fora de  `adapters/` ; tirar uma declaração que sobra devolve o contrato.

  **Lógica que ainda mora em notebook** dois notebooks de manutenção com funções próprias  pequena

 `maintenance/manutencao_tabelas.ipynb`  (3 funções) e  `maintenance/reduzir_delta_log.ipynb`  (2) ficaram fora da RM-52. O padrão já existe: caracterizar, mover para o app ou para  `davbr_fabric.delta` , o notebook só chama.

  **Nomes privados reexportados pelo app**  `field_sync_job.workflow_check`   pequena

A lógica do  `check-workflow`  foi para o produto ( `workflows/validation` ,  `blank_templates` ), mas o app ainda reexporta nomes com  `_`  porque testes e notebooks os usam. Trocar os consumidores para a API pública do produto e fechar a fachada.

  **Testes de repositório soltos** 16 arquivos em  `tests/unit`  e  `tests/integration`   pequena

Testes que vieram da estrutura antiga e não pertencem a nenhuma unidade. Os que testam uma unidade só vão para a pasta dela, e passam a rodar no  `dev test --affected`  certo.

  **Hook e CI checam docstring diferente** o  `flake8-docstrings`  só existe no hook  pequena

O CI roda o flake8 sem o plugin, então os códigos  `D***`  são invisíveis lá (450 violações medidas em 2026-09). Alinhar é decisão: ligar no CI reprovaria a build hoje; tirar do hook perde a checagem. Ver  `docs/kb/hook-e-ci-precisam-checar-a-mesma-coisa.md` .

10 · Para ler depois

## Onde está cada explicação

Arquitetura

-  docs/ARQUITETURA.md  (a referência curta)

-  docs/onboarding/arquitetura-monorepo.md  (a aula, com o porquê de cada regra)

-  docs/kb/decisoes/  (ADRs 008 a 018)

Trabalhar no código

-  CONTRIBUTING.md

-  AGENTS.md  e  products/field-automation/AGENTS.md

-  docs/kb/mapa-codigo.md

Entregar

-  docs/versionamento-e-deploy.md

-  deploy/fabric/README.md

-  products/field-automation/docs/validacao-e-substituicao.md  (testar e trocar o job)

Estado e conhecimento

-  products/field-automation/docs/estado-atual.md

-  docs/kb/  e  products/field-automation/docs/kb/

-  docs/planning/refatoracao-monorepo/specs/README.md  (status das specs)

Br-Automation · monorepo da plataforma de automação da ERM Brasil · retrato do código em 2026-11-12. O passo a passo para contribuir está no CONTRIBUTING.md.
