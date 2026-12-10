# Base de conhecimento do produto de campo

Conhecimento destilado que só faz sentido no `davbr_field_automation` e no app `field-sync-job`.
O que vale para o monorepo inteiro (Fabric, Delta, deploy, ferramental, decisões de arquitetura)
fica na KB da plataforma, em [`docs/kb/`](../../../../docs/kb/README.md), que também traz as regras
de escrita, o `cobre:` e a auditoria (`/kb-sync`). As duas KBs seguem as mesmas regras.

Separada na SPEC-RM-60. Na dúvida se uma nota é daqui ou da plataforma: **um segundo produto
precisaria dela?** Se sim, é da plataforma.

## As notas

Nota nova sem linha aqui fica invisível.

| Nota | Escopo | Para quê | Que gasto evita |
|---|---|---|---|
| [conector-mail-5-emails-por-5-minutos.md](conector-mail-5-emails-por-5-minutos.md) | field-sync | o fluxo de e-mail usa o conector Mail, que aceita 5 chamadas por 5 minutos **por conexão** (e 100 por 24h); por que multiplicar fluxos não move o teto, o teto de anexo de 10 MB, e os dois modos de perder e-mail em silêncio | propor mais fluxos do Power Automate achando que resolve vazão, gastar a janela com uma chamada por destinatário, ou investigar "e-mail que não chegou" sem olhar o `429` |
| [last-poll-nao-e-batimento.md](last-poll-nao-e-batimento.md) | field-sync | o `last_poll_utc` do checkpoint responde "há quanto tempo este survey está quieto", **não** "o job está rodando" — a gravação só-carimbo foi desligada por custo (96% das rodadas não têm mudança, 15–30 s cada); quem responde pelo agendador é `run_cycle` em `flow_step_logs` | concluir que o job parou olhando o campo errado, como já aconteceu em 2026-09 — o erro bloqueou uma camada inteira do plano de edição em massa |
| [layers-de-um-survey.md](layers-de-um-survey.md) | field-sync | as 3 coisas que enganam ao ler as layers de um survey: mexer no repeat não carimba o `EditDate` do main, contar linha não é contar documento (`base_layer` de repeat + `split_by_record`), e a identidade da layer é o `table_id`, não o apelido — que muda de um workflow para outro no mesmo survey | somar linhas e achar que são fichas, montar lista de reprocessamento que perde correção em repeat, ou consolidar layers por nome e inventariar layer que não existe |
| [templates-em-branco-nao-alteram-producao.md](templates-em-branco-nao-alteram-producao.md) | field-sync | por que a geração de PDF em branco lê `production/` mas nunca escreve nele, os dois fluxos de customização (companheiro estreito vs duplicata custom), por que foto de anexo e página de códigos somem no blank e por que o construtor do exportador vence o JSON do layout | reintroduzir configuração de impressão dentro do workflow que espelha o Lakehouse, duplicar todo workflow por padrão e reabrir risco de deriva, ou deixar uma chave nova de `global.styles` sobrepor a escolha do app e encher o impresso de placeholder |
| [decisoes/006-copia-de-email-por-horario.md](decisoes/006-copia-de-email-por-horario.md) | field-sync | por que a copia de e-mail por horario vive num arquivo so na pasta de workflows, por que ela vai no `To` (o swagger da v2 nao tem `Cc` nem `Bcc`, conferido em 2026-09-20) e por que arquivo invalido nunca derruba o envio | repetir a regra nos 12 JSONs de workflow; ler a janela em UTC e errar 3 horas; resolver a lista dentro do adapter e mandar o mesmo e-mail para plateias diferentes na segunda tentativa |
| [decisoes/007-codigo-de-barras-do-id-da-amostra.md](decisoes/007-codigo-de-barras-do-id-da-amostra.md) | field-sync | por que os QRs ficam em página nova do COC, com Nº Documento e WO no topo de **cada** folha e QRs de ID e Data/Hora na mesma linha; na água, data e hora são campos separados e precisam formar o mesmo texto na COC e no QR | perder o Nº Documento ou a WO quando a lista transborda; associar o QR de Data/Hora à amostra errada; imprimir uma hora e codificar outra; mexer nas páginas já aprovadas sem necessidade |

## Legado

A documentação do campo de antes da absorção (arquitetura antiga, guias, erros conhecidos, a KB
antiga) está em [`../legado/`](../legado/README.md). É histórico: descreve o pacote `automacao.campo`,
que não existe mais.
