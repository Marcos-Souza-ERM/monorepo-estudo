# Ruta de estudio del monorepositorio

Esta guía organiza los documentos copiados para estudiar. Sigue las etapas en orden. Las etapas sobre el producto de campo y el kit son opcionales, según tu objetivo.

## Diagrama del recorrido

```mermaid
flowchart TD
    A["1. README: visión general"] --> B["2. CONTRIBUTING: flujo de trabajo"]
    B --> C["3. KB: índice y mapa del código"]
    C --> D["4. Guía visual y arquitectura"]
    D --> E["5. Herramientas y comandos"]
    E --> F["6. Ramas, versiones y despliegue"]
    F --> G["7. Producto de campo (opcional)"]
    A -. "Proyecto en repositorio separado" .-> H["Kit de convenciones (opcional)"]
    A -. "Trabajo con frontend" .-> I["Frontend React (opcional)"]
```

## Etapas

### 1. Conocer el monorepositorio

Lee [README.md](README.md).

**Objetivo:** entender que `apps/` ejecuta, `products/` contiene reglas de un producto y `libs/` guarda componentes reutilizables.

### 2. Aprender el flujo de contribución

Lee [CONTRIBUTING.md](CONTRIBUTING.md), empezando por la preparación de la máquina y el mapa del repositorio. Después estudia las issues, ramas, pruebas, PR, versiones y despliegue.

**Objetivo:** saber cómo pasa un cambio desde la issue hasta la revisión y el merge.

### 3. Aprender a consultar la base de conocimiento

Lee la [KB de la plataforma](docs/kb/README.md), el [mapa del código](docs/kb/mapa-codigo.md) y el [mapa de las fuentes](docs/kb/fontes/README.md).

**Objetivo:** encontrar rápidamente la carpeta o el documento adecuado antes de explorar el código.

### 4. Entender la arquitectura

Empieza por la [guía visual convertida a Markdown](docs/onboarding/br-automation-por-dentro.md). Después lee la [referencia de arquitectura](docs/ARQUITETURA.md) y profundiza en la [clase de arquitectura](docs/onboarding/arquitetura-monorepo.md).

**Objetivo:** entender las dependencias entre unidades y las capas dentro de cada unidad.

### 5. Conocer las herramientas de desarrollo

Lee el [README de tooling](tooling/README.md).

**Objetivo:** saber para qué sirven los comandos `uv run dev`, cómo verificar el estado del repositorio y cómo simular la creación de una unidad con `--dry-run`.

### 6. Entender el camino hasta la entrega

Lee la [estrategia de ramas](docs/branch-strategy.md) y la [guía de versionado y despliegue](docs/versionamento-e-deploy.md).

**Objetivo:** entender las ramas, los PR, las versiones independientes, los releases y la promoción del artefacto a Fabric.

### 7. Profundizar en el producto de campo (opcional)

Si vas a trabajar en el producto de campo, lee el [README del producto](products/field-automation/README.md), el [estado actual](products/field-automation/docs/estado-atual.md) y la [KB del producto](products/field-automation/docs/kb/README.md).

**Objetivo:** separar las reglas específicas de campo de las reglas generales de la plataforma.

## Rutas opcionales

- **Repositorio separado:** consulta en [README.md](README.md) la sección sobre copiar el kit. Este camino es secundario; los proyectos `davbr` de la misma stack pertenecen al monorepositorio.
- **Frontend:** consulta en [README.md](README.md) la sección de frontend React e identidad ERM.

## Archivos incluidos

Los documentos se copiaron conservando la estructura de carpetas del repositorio. La guía visual HTML se convirtió a Markdown; su versión interactiva original no se copió.

Estas copias sirven para estudiar. Para confirmar el contenido más reciente, consulta el [repositorio original](../Br-Automation/README.md).
