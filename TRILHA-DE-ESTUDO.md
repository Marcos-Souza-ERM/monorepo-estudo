# Trilha de estudo do monorepo

Este guia organiza os documentos copiados para estudo. Siga as etapas na ordem. As etapas sobre o produto de campo e o kit são opcionais, conforme o seu objetivo.

## Diagrama do caminho

```mermaid
flowchart TD
    A["1. README: visão geral"] --> B["2. CONTRIBUTING: fluxo de trabalho"]
    B --> C["3. KB: índice e mapa do código"]
    C --> D["4. Guia visual e arquitetura"]
    D --> E["5. Tooling e comandos"]
    E --> F["6. Branches, versões e deploy"]
    F --> G["7. Produto de campo (opcional)"]
    A -. "Projeto em repositório separado" .-> H["Kit de convenções (opcional)"]
    A -. "Trabalho com frontend" .-> I["Frontend React (opcional)"]
```

## Etapas

### 1. Conhecer o monorepo

Leia [README.md](README.md).

**Objetivo:** entender que `apps/` executa, `products/` contém regras de um produto e `libs/` guarda componentes reutilizáveis.

### 2. Aprender o fluxo de contribuição

Leia [CONTRIBUTING.md](CONTRIBUTING.md), começando por preparação da máquina e mapa do repositório. Depois estude issue, branch, testes, PR, versões e deploy.

**Objetivo:** saber como uma mudança vai da issue até a revisão e o merge.

### 3. Aprender a consultar a base de conhecimento

Leia a [KB da plataforma](docs/kb/README.md), o [mapa do código](docs/kb/mapa-codigo.md) e o [mapa das fontes](docs/kb/fontes/README.md).

**Objetivo:** encontrar rapidamente a pasta ou o documento certo antes de explorar o código.

### 4. Entender a arquitetura

Comece pelo [guia visual convertido para Markdown](docs/onboarding/br-automation-por-dentro.md). Depois leia a [referência de arquitetura](docs/ARQUITETURA.md) e aprofunde-se na [aula de arquitetura](docs/onboarding/arquitetura-monorepo.md).

**Objetivo:** entender as dependências entre unidades e as camadas dentro de cada unidade.

### 5. Conhecer as ferramentas de desenvolvimento

Leia o [README do tooling](tooling/README.md).

**Objetivo:** saber para que servem os comandos `uv run dev`, como verificar o estado do repositório e como simular a criação de uma unidade com `--dry-run`.

### 6. Entender o caminho até a entrega

Leia a [estratégia de branches](docs/branch-strategy.md) e o [guia de versionamento e deploy](docs/versionamento-e-deploy.md).

**Objetivo:** entender branches, PRs, versões independentes, releases e promoção do artefato para o Fabric.

### 7. Aprofundar no produto de campo (opcional)

Se você for trabalhar no produto de campo, leia o [README do produto](products/field-automation/README.md), o [estado atual](products/field-automation/docs/estado-atual.md) e a [KB do produto](products/field-automation/docs/kb/README.md).

**Objetivo:** separar as regras específicas do campo das regras gerais da plataforma.

## Trilhas opcionais

- **Repositório separado:** veja no [README.md](README.md) a seção sobre copiar o kit. Esse caminho é secundário; projetos `davbr` da mesma stack pertencem ao monorepo.
- **Frontend:** consulte no [README.md](README.md) a seção de frontend React e identidade ERM.

## Arquivos incluídos

Os documentos foram copiados mantendo a estrutura de pastas do repositório. O guia visual HTML foi convertido para Markdown; sua versão interativa original não foi copiada.

Estas cópias servem para estudo. Para confirmar o conteúdo mais recente, consulte o [repositório original](../Br-Automation/README.md).
