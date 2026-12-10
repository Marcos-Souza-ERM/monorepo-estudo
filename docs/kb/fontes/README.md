---
tags: [fontes, processo]
status: ativo
escopo: plataforma
resumo: A regra da fonte destilada e o mapa dos documentos longos do projeto
cobre: []
---

# Fontes

## A regra

`docs/kb/` é a **fonte destilada**. Quem for responder alguma coisa lê a KB primeiro e só abre o
documento longo ou o código quando ela não responde.

Três consequências práticas:

1. **A KB resume e aponta, não copia.** Se um trecho de doc longo precisa ser lido inteiro, a nota
   deve dizer *qual* documento e *qual* seção, não reproduzi-lo. Texto duplicado envelhece em dobro.
2. **Quando divergirem, o código vale.** Doc e nota são derivados. Achou divergência: conserte a
   nota e registre a data.
3. **Nada de segredo na KB.** Notas vão para o git e viram contexto de IA. Cite o **nome** da
   variável de ambiente, nunca o valor; nada de credencial, token, connection string, ID de
   recurso/ambiente ou e-mail de pessoa. `.env` nunca é citado — `.env.sample` é o documento de
   referência.

## Mapa das fontes longas

Uma linha por documento longo, apontando a nota da KB que o resume.

| Documento | Quando abrir | Nota/decisão da KB |
|---|---|---|
| [docs/legado/absorcao/roadmap-da-absorcao.md](../../legado/absorcao/roadmap-da-absorcao.md) | qualquer dúvida sobre "que fase é essa" ou o que falta da absorção do `automacao-campo` — **é o mapa canônico das fases** | [glossario](../glossario.md), verbete *Fase* |
| [docs/legado/absorcao/fase-2-backlog.md](../../legado/absorcao/fase-2-backlog.md) | pegar o próximo trabalho da absorção; cada item traz a evidência que o levantou | — |
| [docs/ARQUITETURA.md](../../ARQUITETURA.md) | criar/classificar um pacote novo (taxonomia, ports, fronteiras) | [mapa-codigo](../mapa-codigo.md) |
| [docs/versionamento-e-deploy.md](../../versionamento-e-deploy.md) | versionar um pacote, empacotar ou publicar no Fabric | [decisões/002](../decisoes/002-versionamento-independente-por-pacote.md) |
| [docs/branch-strategy.md](../../branch-strategy.md) | modelo de branches (trunk-based), draft PR, CODEOWNERS e os rulesets da `main` — **abrir antes de adicionar job ao `ci.yml`**, seção *O check agregado e as duas armadilhas* | [gotchas](../gotchas.md), seção *CI e gates* |
| [docs/planning/plano-reprocessamento-historico.md](../../planning/plano-reprocessamento-historico.md) | entender **por que** o `reprocess` é do jeito que é: as travas de segurança, os 9 riscos e as decisões que foram revertidas durante a implementação | [gotchas](../gotchas.md), seção *Relatórios PDF* |
| [docs/planning/plano-painel-de-geracao.md](../../planning/plano-painel-de-geracao.md) | mexer no painel de geração (`notebooks/generation/`): quem usa, as regras fechadas com o dono, as 20 travas com o erro que cada uma evita e o que ficou de fora | [notebook-python-do-fabric](../notebook-python-do-fabric.md), seções 5 e 6 |
| [docs/planning/plano-agentes-board-github.md](../../planning/plano-agentes-board-github.md) | revisar a proposta de operação de issues pelo chat: perguntas, limites de autonomia, retomada de sessões e modelos de issue; não é automação implementada nem regra aprovada | — |
| [docs/planning/modelos-issues-piloto/](../../planning/modelos-issues-piloto/README.md) | escrever ou revisar uma issue do piloto do board: um modelo por tipo nativo, exemplos simples, médio e complexo e o roteiro do ensaio ao vivo; proposta, não template ativo do GitHub | — |
| [docs/planning/onboarding-agentes-board-github.md](../../planning/onboarding-agentes-board-github.md) | pôr uma pessoa para usar o agente do board: escopos do `gh`, papel no repositório, escrita no board e etiquetas, com a conferência `scripts/check_board_agent_setup.py`; o setup da máquina fica no CONTRIBUTING | [ambiente-local-no-windows](../ambiente-local-no-windows.md) |
| `docs/template-ia/` | referências de template da plataforma (arquitetura, CI/CD, testes, governança) | — |
| [docs/planning/refatoracao-monorepo/](../../planning/refatoracao-monorepo/README.md) | refatoração para o monorepo multiproduto: decisão de desenho, guia das pastas, relatório do que cada código faz, achados e as specs RM-00 a RM-70 — **abrir antes de mover qualquer arquivo de `packages/` ou `apps/`** | — |

## Fontes que não valem mais

Quando um documento antigo for substituído mas não apagado do repositório, registre aqui — para que
ninguém (pessoa ou IA) o siga por engano.

| Pasta / documento | O que é | Risco |
|---|---|---|
| _`docs/old_version/`_ | _exemplo: versão anterior da arquitetura, mantida por histórico_ | _alto — os comandos parecem válidos e não são_ |
