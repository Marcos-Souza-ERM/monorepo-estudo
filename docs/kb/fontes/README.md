---
tags: [fontes, processo]
status: ativo
escopo: plataforma
resumo: La regla de la fuente destilada y el mapa de los documentos extensos del proyecto
cobre: []
---

# Fuentes

## La regla

`docs/kb/` es la **fuente destilada**. Quien vaya a responder algo lee primero la KB y solo abre el
documento extenso o el código cuando esta no responde.

Tres consecuencias prácticas:

1. **La KB resume y señala, no copia.** Si un fragmento de un documento extenso debe leerse completo,
   la nota debe indicar *qué* documento y *qué* sección, no reproducirlo. El texto duplicado envejece
   el doble.
2. **Cuando difieran, prevalece el código.** El documento y la nota son derivados. Si encuentras una
   diferencia, corrige la nota y registra la fecha.
3. **Nada de secretos en la KB.** Las notas van a git y se convierten en contexto para IA. Cita el
   **nombre** de la variable de entorno, nunca el valor; nada de credenciales, tokens, cadenas de
   conexión, ID de recursos o entornos ni correos de personas. Nunca se cita `.env`; `.env.sample` es
   el documento de referencia.

## Mapa de las fuentes extensas

Una línea por documento extenso, que apunta a la nota de la KB que lo resume.

| Documento | Cuándo abrirlo | Nota/decisión de la KB |
|---|---|---|
| [docs/legado/absorcao/roadmap-da-absorcao.md](../../legado/absorcao/roadmap-da-absorcao.md) | cualquier duda sobre «qué fase es esta» o qué falta de la absorción de `automacao-campo`: **es el mapa canónico de las fases** | [glossario](../glossario.md), entrada *Fase* |
| [docs/legado/absorcao/fase-2-backlog.md](../../legado/absorcao/fase-2-backlog.md) | tomar el próximo trabajo de la absorción; cada elemento incluye la evidencia que lo originó | — |
| [docs/ARQUITETURA.md](../../ARQUITETURA.md) | crear o clasificar un paquete nuevo (taxonomía, ports, límites) | [mapa-codigo](../mapa-codigo.md) |
| [docs/versionamento-e-deploy.md](../../versionamento-e-deploy.md) | versionar un paquete, empaquetar o publicar en Fabric | [decisiones/002](../decisoes/002-versionamento-independente-por-pacote.md) |
| [docs/branch-strategy.md](../../branch-strategy.md) | modelo de ramas (trunk-based), draft PR, CODEOWNERS y los rulesets de `main`: **abrir antes de añadir un job a `ci.yml`**, sección *La comprobación agregada y las dos trampas* | [gotchas](../gotchas.md), sección *CI y gates* |
| [docs/planning/plano-reprocessamento-historico.md](../../planning/plano-reprocessamento-historico.md) | entender **por qué** `reprocess` es como es: las salvaguardas, los 9 riesgos y las decisiones revertidas durante la implementación | [gotchas](../gotchas.md), sección *Informes PDF* |
| [docs/planning/plano-painel-de-geracao.md](../../planning/plano-painel-de-geracao.md) | modificar el panel de generación (`notebooks/generation/`): quién lo usa, las reglas acordadas con el responsable, las 20 salvaguardas con el error que evita cada una y lo que quedó fuera | [notebook-python-do-fabric](../notebook-python-do-fabric.md), secciones 5 y 6 |
| [docs/planning/plano-agentes-board-github.md](../../planning/plano-agentes-board-github.md) | revisar la propuesta de gestión de issues por chat: preguntas, límites de autonomía, reanudación de sesiones y plantillas de issue; no es una automatización implementada ni una regla aprobada | — |
| [docs/planning/modelos-issues-piloto/](../../planning/modelos-issues-piloto/README.md) | escribir o revisar una issue del piloto del board: una plantilla por tipo nativo, ejemplos simple, medio y complejo y el guion del ensayo en vivo; es una propuesta, no una plantilla activa de GitHub | — |
| [docs/planning/onboarding-agentes-board-github.md](../../planning/onboarding-agentes-board-github.md) | incorporar a una persona al uso del agente del board: alcances de `gh`, rol en el repositorio, escritura en el board y etiquetas, con la comprobación `scripts/check_board_agent_setup.py`; la configuración de la máquina está en CONTRIBUTING | [ambiente-local-no-windows](../ambiente-local-no-windows.md) |
| `docs/template-ia/` | referencias de plantillas de la plataforma (arquitectura, CI/CD, pruebas, gobernanza) | — |
| [docs/planning/refatoracao-monorepo/](../../planning/refatoracao-monorepo/README.md) | refactorización al monorepositorio multiproducto: decisión de diseño, guía de carpetas, informe de lo que hace cada código, hallazgos y las specs RM-00 a RM-70: **abrir antes de mover cualquier archivo de `packages/` o `apps/`** | — |

## Fuentes que ya no son válidas

Cuando un documento antiguo sea sustituido pero no eliminado del repositorio, regístralo aquí para
que nadie (persona o IA) lo siga por error.

| Carpeta / documento | Qué es | Riesgo |
|---|---|---|
| _`docs/old_version/`_ | _ejemplo: versión anterior de la arquitectura, conservada por motivos históricos_ | _alto: los comandos parecen válidos y no lo son_ |
