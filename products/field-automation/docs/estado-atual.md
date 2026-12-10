# Estado atual do produto de campo

> Só olha para a frente: o que roda hoje, o que falta para fechar a refatoração e o que está
> esperando decisão. O histórico (a absorção do `automacao-campo`, as fases, o handoff de 2026-08)
> está em [docs/legado/absorcao/](../../../docs/legado/absorcao/). O status de cada spec da
> refatoração está na tabela de [specs/README.md](../../../docs/planning/refatoracao-monorepo/specs/README.md).
>
> Atualizado em 2026-11-05, ao fim da SPEC-RM-60 no código.

## 1. O que existe hoje

| Peça | Onde | Versão |
|---|---|---|
| O produto | `products/field-automation` (`davbr_field_automation`) | 0.6.0, `pilot` |
| O job do campo, agendado no Fabric | `apps/field-automation/field-sync-job` (`field_sync_job`) | 0.2.32, `production` |
| O painel de manutenção e o vigia (notebooks Python) | `apps/field-automation/field-sync-job/notebooks/maintenance/` | vêm no wheel do app |
| As libs que o produto usa | `libs/` (platform, arcgis, fabric, notifications, document-rendering, tabular-export, templating, workflow-execution, incremental-processing, artifact-lifecycle) | cada uma a sua; `uv run dev version` |

O job roda com dois motores Delta, Spark e delta-rs, como adapters irmãos de cada domínio
([ADR 016](../../../docs/kb/decisoes/016-dois-motores-delta-ate-decisao.md)); escolher um só é
decisão com medição, depois da refatoração.

A refatoração do código terminou: as specs RM-00 a RM-60 estão feitas no código, os pacotes antigos
(`packages/`) saíram, e os notebooks só importam e chamam o app.

## 2. O que falta para fechar a refatoração (nada disso é código)

O passo a passo de testar e trocar o job em produção está em
[validacao-e-substituicao.md](validacao-e-substituicao.md). Na ordem em que faz sentido:

1. **Os PRs.** O trabalho das specs está em commits locais; o push e os PRs são seus.
2. **A virada para trunk-based (RM-05)**, no dia combinado com o time: último PR `develop → main`,
   `scripts/setup-rulesets.sh --apply`, arquivar `develop` e `testing`, tirar a `develop` do gatilho
   do CI, `scripts/setup_github_trabalho.py --apply` e criar o projeto pela interface.
3. **Os ambientes do Fabric (RM-07):** o `release.yml` não tem job de homologação nem de produção, e
   a publicação no Built-in e o smoke são manuais. Automatizar isso (ambientes no GitHub e service
   principal) fica para quando a infraestrutura estiver pronta. O desenho está em
   [deploy/fabric/README.md](../../../deploy/fabric/README.md).
4. **O release de teste** (`uv run dev release field-sync-job patch`), que é o primeiro com o BOM só
   de unidades novas. Depois dele, o painel e o vigia precisam ser importados de novo no workspace, e
   o antigo `manutencao_definicoes` apagado de lá.
5. **Os smokes no Fabric**, que fecham as specs que dependem deles:
   - Python 3.13 no notebook (RM-04), e se o Metadata 2.4 (`hatchling==1.31.0`) ainda é exigido;
   - `davbr_fabric` em homologação (RM-12);
   - os adapters Spark de execução, checkpoint e rastreio (RM-30 a RM-32);
   - o produto e o job, com os dois motores (RM-40, RM-50);
   - o painel de manutenção ponta a ponta, com um survey de teste (RM-52): declarar sem desligar,
     desligar, prévia do avanço, avançar, reprocessar, conferir, religar, e o vigia com uma janela
     vencida. No mesmo smoke, confirmar se o ArcGIS aceita o GUID sem chaves na subida do repeat até
     a resposta.
6. **Limpeza no Fabric, depois do primeiro release de produção sem os pacotes antigos (RM-60):**
   apagar do Built-in de homologação e de produção os wheels antigos (`davbrcore`, `davbrgis` e os
   outros), preservando os de terceiro; e marcar como `lifecycle: production` as unidades que
   passaram pelo release de produção.

## 3. Esperando decisão do dono

- **A poda do código sem uso (RM-03, M01 a M11).** Funcionalidades que existem no código mas não
  rodam em produção. Para cada uma: remover, manter como piloto (com teste de ponta a ponta) ou
  manter. A lista, com o que cada item é, está em
  [achados-do-codigo.md, seção 3](../../../docs/planning/refatoracao-monorepo/achados-do-codigo.md);
  os maiores são o recebimento por webhook (M01), o ETL em camadas Bronze/Silver/Gold (M03) e a
  sincronização de lookup (M04). O M12 já não existe.
- **Notebooks fora do repositório que importam os pacotes antigos (RM-01, C1).** Os pacotes `davbr*`
  sem sublinhado saíram do repositório e do fecho do app. Um notebook do workspace que ainda os
  importe quebra quando os wheels antigos saírem do Built-in (item 6 acima). Conferir antes de
  apagá-los.
- **Confidencialidade de cliente (ADR 014, D7):** a resposta de PM/Legal.
- **Dois itens em aberto na KB da plataforma** ([gotchas.md](../../../docs/kb/gotchas.md)): a chave
  `signature` no lugar de `signature_field`, que faz o visto da ficha de temperatura de sondagem não
  sair no PDF (as duas correções mudam o impresso); e a medição no Fabric do cache do histórico de
  arquivos.

## 4. Depois da refatoração (RM-70, backlog)

Evolução, não refatoração. Detalhe em
[SPEC-RM-70](../../../docs/planning/refatoracao-monorepo/specs/SPEC-RM-70-pos-refatoracao.md):

- **Um motor Delta só (D9)**, decidido com medição;
- **defeitos antigos do campo:** a renovação do token do ArcGIS (A06), o lookback aplicado uma vez
  (A07), anexos e metadados pelo `retry_session` (A08), o `workflow_id` no `list_checkpoints` do
  Azure SQL (A16), a partição no `MERGE` de `workflow_execution_logs` (A17), o fuso explícito no
  `davbr_templating` (A19), entre outros;
- **Python 3.14** como padrão e liberar o pino do `hatchling`, quando o Fabric aceitar;
- **o segundo produto** entrando no monorepo, com o plano próprio.

## 5. Restrições de ambiente que continuam valendo

- `uv sync --group dev --group test`, sempre com os grupos: o `uv sync` puro desinstala o grupo de
  teste ([nota](../../../docs/kb/ambiente-local-no-windows.md)).
- Um `VIRTUAL_ENV` de outro projeto ativo na sessão vira o ambiente do `uv run`; rode
  `unset VIRTUAL_ENV` (ou abra outro terminal) antes.
- Os testes que falam com serviço real ficam atrás dos marcadores `real_api` e `azure_sql`; a suíte
  do dia a dia é `uv run pytest -m "not real_api and not azure_sql"`.
