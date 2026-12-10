# Base de conhecimento da plataforma

Conhecimento **destilado** do monorepo inteiro: o que a IA lê no começo de cada sessão em vez de
re-explorar o código, e o que uma pessoa nova lê antes de abrir a documentação longa.

Não substitui a documentação longa — resume e aponta. Regra completa e mapa das fontes longas:
[fontes/README.md](fontes/README.md).

## Duas KBs: a da plataforma e a de cada produto

O `Br-Automation` é um monorepo: unidades de plataforma em `libs/`, produtos em `products/` e apps
em `apps/`. A KB acompanha essa divisão desde a SPEC-RM-60:

| KB | O que guarda |
|---|---|
| `docs/kb/` (esta) | o que vale para o monorepo inteiro: Fabric, Delta, deploy, ferramental, fluxo de trabalho e as decisões de arquitetura |
| [`products/field-automation/docs/kb/`](../../products/field-automation/docs/kb/README.md) | o que só faz sentido no produto de campo: layers de um survey, checkpoint, e-mail do campo, templates em branco e as decisões do produto |

Na dúvida, a nota fica aqui. Notas como [delta-log-nao-se-limpa.md](delta-log-nao-se-limpa.md) usam
exemplos do campo, mas o mecanismo que descrevem vale para qualquer projeto que use delta-rs. A
pergunta que decide é: **um segundo produto precisaria desta nota?** Se sim, é da plataforma.

Cada nota declara isso no frontmatter:

```yaml
escopo: plataforma     # vale para o monorepo inteiro
escopo: field-sync     # so faz sentido dentro do produto de campo
```

## As notas

Preencha esta tabela conforme a KB crescer. **Nota nova sem linha aqui fica invisível.**

| Nota | Escopo | Para quê | Que gasto evita |
|---|---|---|---|
| [mapa-codigo.md](mapa-codigo.md) | plataforma | onde fica cada coisa, quem pode importar quem | varrer o repositório inteiro para achar um módulo |
| [glossario.md](glossario.md) | plataforma | termos de negócio e siglas do domínio | deduzir termo a partir do código |
| [gotchas.md](gotchas.md) | plataforma | defeitos já pagos: sintoma → causa → solução — inclui **três itens em aberto**: a chave `signature` (em vez de `signature_field`) faz o visto da ficha de temperatura de sondagem não sair no PDF, e as duas correções possíveis mudam o impresso; a medição no Fabric do cache do histórico de arquivos, que sobe depois da janela da poeira; e a sessão de mais de 1 hora, em que os tokens do ArcGIS e do OneLake vencem sem renovação (issue 159 do repositório anterior, não migrada) | redebugar o mesmo bug, apagar uma chave de layout que o aviso do log diz ignorar mas o renderizador lê, ler no painel o histórico de antes da última gravação do job, deixar uma sessão de painel passar de 1 hora, ou ler o `Afetadas:` de um PR com bump como o escopo da mudança |
| [ambiente-local-no-windows.md](ambiente-local-no-windows.md) | plataforma | os 4 atritos de montar e usar o ambiente no Windows corporativo: política `AllSigned`, `uv` fora do PATH, `uv sync` puro que apaga os grupos, e o `python` do PATH que não enxerga os pacotes do repositório | perder uma tarde no setup, trabalhar com metade das dependências sem perceber, ou concluir que um comando do app está quebrado quando é o interpretador errado |
| [o-tool-mente-que-deu-certo.md](o-tool-mente-que-deu-certo.md) | plataforma | o padrão de defeito mais caro do ferramental, e a pergunta que ele obriga a fazer | achar o quinto buraco do scaffolder do jeito difícil |
| [notebook-python-do-fabric.md](notebook-python-do-fabric.md) | plataforma | as 6 armadilhas do notebook Python: ordem das células, lakehouse cross-workspace, wheels em `builtin/`, o `%run` que exige célula exclusiva — nem comentário junto, ao contrário do `%pip` —, o `widgets.Output` que não mostra nada, nem o erro, e o nome de quem roda, que sai de `runtime.context["userName"]` e nunca de variável de ambiente | perder uma rodada de smoke por configuração apagada em silêncio, não entender por que `%run` falha enquanto `%pip` convive com código, montar tela com botão que roda e não mostra nada, ou registrar autor que qualquer um pode forjar |
| [secret-do-key-vault-usa-hifen.md](secret-do-key-vault-usa-hifen.md) | plataforma | por que o secret do Key Vault vai com hífen e a variável de ambiente continua com underscore, o único ponto onde traduzir `_` por `-`, os três cofres (um por sistema) e por que quem busca é o app e não o notebook | renomear `ARCGIS_USERNAME` em dezenas de arquivos, quebrar a env var com hífen, procurar o segredo no cofre errado, ou transformar segredo ausente em alarme falso de 5 em 5 minutos |
| [delta-log-nao-se-limpa.md](delta-log-nao-se-limpa.md) | plataforma | por que o `_delta_log` cresce, o que de fato encolhe (medido em 2026-09-06: −76% de arquivos, −51% no tempo de gravação) e o modelo de custo de escrita | culpar a manutenção das 04:00, que estruturalmente não trata disso; ou concluir que limpar não vale, a partir de um teste feito em tabela pequena |
| [de-onde-sai-a-branch.md](de-onde-sai-a-branch.md) | plataforma | trunk-based: branch de trabalho sai da `main` e volta para a `main` por PR pequeno com squash; `develop` e `testing` foram arquivadas; draft PR é a pista livre | abrir PR para a `develop` por hábito antigo, ou mandar PR grande achando que ainda existe amortecedor antes da `main` |
| [codigo-que-ninguem-liga.md](codigo-que-ninguem-liga.md) | plataforma | cinco pedaços que nenhum composition root instancia, e a busca de 1 linha que revela isso — **pergunta aberta**, com issue própria: trabalho futuro ou código morto? | investir uma tarde consertando, testando ou apagando código que ninguém executa, sem saber qual dos dois casos é |
| [hook-e-ci-precisam-checar-a-mesma-coisa.md](hook-e-ci-precisam-checar-a-mesma-coisa.md) | plataforma | por que hook e CI têm que rodar a mesma versão, alcance, plugins e config — e os 4 casos medidos em 2026-09 (mypy 1.8 contra 2.x, lote contra alvo fixo, D401 que não lê português, e `args:` no hook silenciando o `.flake8`) | perder tempo achando que a própria mudança quebrou algo, quando o hook barra por linha alheia que o CI nunca viu |
| [products/field-automation/docs/kb/](../../products/field-automation/docs/kb/README.md) | field-sync | a KB do produto de campo: layers de um survey, `last_poll_utc` que não é batimento, o conector de e-mail, templates em branco e as decisões 006 e 007 | procurar aqui o que é só do campo |
| [fontes/README.md](fontes/README.md) | plataforma | a regra da fonte destilada e o mapa dos documentos longos | reler doc longo que já tem nota, ou não achar o doc que ainda não tem |
| _exemplo:_ [runbooks/\<nome\>.md](runbooks/README.md) | — | _passo a passo operacional_ | _reler o doc longo inteiro_ |
| [decisoes/001-rbac-de-renderizacao-recomendado.md](decisoes/001-rbac-de-renderizacao-recomendado.md) | plataforma | por que RBAC de renderização é recomendado, não escafoldado | reintroduzir papéis de outro projeto como se fossem genéricos |
| [decisoes/002-versionamento-independente-por-pacote.md](decisoes/002-versionamento-independente-por-pacote.md) | plataforma | por que cada pacote versiona sozinho e o app só sobe no release | reintroduzir lockstep e republicar os 9 por causa de 1 |
| [decisoes/003-microservico-e-opcao-nao-meta.md](decisoes/003-microservico-e-opcao-nao-meta.md) | plataforma | por que microserviço é opção de extração, não meta; critério de quando extrair | fragmentar por princípio e cair no monólito distribuído |
| [decisoes/004-failover-de-email-so-em-falha-confirmada.md](decisoes/004-failover-de-email-so-em-falha-confirmada.md) | plataforma | rota de reserva de e-mail só entra em recusa respondida, nunca em timeout; anexo acima do teto sai com aviso no corpo; e o contrato do **Email Gateway V2** desde 2026-09-16 (`To` em lista, teto medido de 25 MiB, `messageId` no sucesso, `/Health` para checar a rota sem gastar e-mail) | "melhorar" o failover para cair também em timeout e duplicar e-mail; mandar destinatários colados num campo `To` e tomar `502` sem causa; confiar em teto de anexo informado em vez de medido |
| [decisoes/005-branch-sai-da-main.md](decisoes/005-branch-sai-da-main.md) | plataforma | **substituída pela 009.** Por que a branch de trabalho passou a sair da `main`, o que essa escolha custava quando a `develop` estava à frente, e por que o gate de CI não precisou mudar | reabrir a discussão sem saber o que já foi pesado, ou mexer no `enforce-pr-source` achando que ele bloqueia a origem |
| [decisoes/008-estrutura-apps-products-libs.md](decisoes/008-estrutura-apps-products-libs.md) | plataforma | estrutura `apps/`, `products/`, `libs/` e o critério de promoção para `libs/` por potencial de reúso (as quatro perguntas) | criar `core` ou `persistence` global, pasta `adapters/` de topo, ou esperar o segundo produto para extrair o que já é genérico |
| [decisoes/009-trunk-based-e-release-por-app.md](decisoes/009-trunk-based-e-release-por-app.md) | plataforma | trunk-based com tag por app e ambientes como promoção do mesmo artefato; substitui a 005 na SPEC-RM-05 | voltar a ter `develop` compartilhada e travar o release de um produto pelo outro |
| [decisoes/010-python-3-13-e-lock-unico.md](decisoes/010-python-3-13-e-lock-unico.md) | plataforma | Python 3.13 oficial e mínimo (TI proíbe abaixo); um `uv.lock` para o monorepo | pinar versão exata num membro e quebrar a resolução do workspace; subir Python junto com mudança de pasta |
| [decisoes/011-tooling-proprio-antes-de-moon.md](decisoes/011-tooling-proprio-antes-de-moon.md) | plataforma | `dev` CLI próprio para afetados, build e release; gatilho para avaliar moon | adotar orquestrador novo sem o gatilho, mantendo dois grafos |
| [decisoes/012-manifesto-unit-yaml.md](decisoes/012-manifesto-unit-yaml.md) | plataforma | `unit.yaml` por unidade, schema v1, e o que é gerado dele | editar `.importlinter` ou `CODEOWNERS` à mão; inflar o schema com campos sem uso |
| [decisoes/013-granularidade-de-pacotes.md](decisoes/013-granularidade-de-pacotes.md) | plataforma | um pacote por lib, `davbr_platform` consolidado, um pacote por produto | quebrar o produto em pacotes sem release independente e encher o Built-in de wheels |
| [decisoes/014-confidencialidade-de-cliente-no-repositorio.md](decisoes/014-confidencialidade-de-cliente-no-repositorio.md) | plataforma | nenhum dado de cliente versionado, configuração de cliente fora do código, repositório próprio só por contrato | versionar workflow de produção ou fixture real de cliente |
| [decisoes/015-nomes-finais-na-onda.md](decisoes/015-nomes-finais-na-onda.md) | plataforma | unidade nasce com o nome `davbr_` final e os consumidores trocam o import no mesmo PR | mover sem renomear e refatorar cada consumidor duas vezes |
| [decisoes/016-dois-motores-delta-ate-decisao.md](decisoes/016-dois-motores-delta-ate-decisao.md) | plataforma | Spark e delta-rs como adapters irmãos até a decisão com medição | apagar um motor no meio da refatoração estrutural |
| [decisoes/017-poda-antes-de-mover.md](decisoes/017-poda-antes-de-mover.md) | field-sync | código que não roda em produção é apagado antes de mover, com tag `pre-poda-refatoracao` | migrar fluxo dormente e carregar defeito não percebido |
| [decisoes/018-excecao-porta-publicada-pelo-canal.md](decisoes/018-excecao-porta-publicada-pelo-canal.md) | plataforma | `davbr_notifications` publica o `EmailSenderPort`; exceção única à regra da porta do consumidor | estender a exceção a outras libs, ou repetir o contrato de e-mail em cada produto |

## Como manter

- **Escrever nota nova:** copie [templates/nota-padrao.md](templates/nota-padrao.md) (nota comum) ou
  [templates/decisao-padrao.md](templates/decisao-padrao.md) (ADR) e preencha o frontmatter.
- **`cobre:`** é o que faz a detecção automática funcionar: liste o caminho mais **estreito** que
  ainda representa a nota. Caminho largo dispara em todo commit e vira ruído; alerta ruidoso é
  alerta ignorado. `cobre: []` para a nota que deliberadamente não deriva de código (glossário,
  gotchas, fontes).
- **Detecção automática:** `.claude/scripts/kb-freshness.sh` roda no início de cada sessão (hook
  `SessionStart`, só leitura, registrado em `.claude/settings.json`) e avisa quando um caminho
  coberto recebeu commit depois da nota.
- **Auditoria:** `/kb-sync` (definido em `.claude/commands/kb-sync.md`) confere a KB inteira contra
  o código, decide pelo protocolo A → B → C
  ([decision-protocol.md](../../.github/agents/skills/decision-protocol.md), com o papel das
  empresas feito pelo agente [software-engineer.agent.md](../../.github/agents/software-engineer.agent.md))
  e aplica. Bom hábito: antes de abrir PR. Ele **não pede aprovação** — relata no fim, e o diff do
  PR é onde se revisa.
- **Falso alarme deixa rastro:** o detector zera o sinal quando a **nota** recebe commit. Auditou e
  concluiu que não há o que corrigir? Registre numa seção `## Revisões` no fim da nota, com data e o
  porquê. Sem isso o mesmo alerta volta em toda sessão, e alerta que não pede ação nenhuma é o que
  faz a pessoa ignorar todos. Falso alarme **não** se resolve mexendo no `cobre:`.

## Regra inegociável

Nenhuma nota pode conter valor de variável de ambiente, credencial, token, connection string, ID de
recurso/ambiente, caminho absoluto de máquina ou e-mail de pessoa. Elas vão para o git e viram
contexto de IA. Cite o **nome** da variável; `.env.sample` é a referência, `.env` nunca.
