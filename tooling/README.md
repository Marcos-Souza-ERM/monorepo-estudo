# `tooling` — a ferramenta de desenvolvimento do monorepo

`uv run dev <comando>`. Decisão: [011](../docs/kb/decisoes/011-tooling-proprio-antes-de-moon.md).

## O que faz

- **Manifesto** ([decisão 012](../docs/kb/decisoes/012-manifesto-unit-yaml.md)): lê e valida os
  `unit.yaml` contra [schema/unit.schema.json](schema/unit.schema.json) e contra as regras que o schema
  não alcança — ids únicos, `depends_on` existente, grafo sem ciclo, regra de dependência da D1,
  `production` sem depender de `prototype`, `pyproject.toml` coerente com o `depends_on` e toda
  unidade resolvida do workspace (nunca do PyPI).
- **Gerados** (`dev gen`): `.importlinter` e `.github/CODEOWNERS`. Nunca se editam à mão; o
  `dev check` reprova quando o commitado diverge do gerado.
- **Gate único** (`dev check`): manifesto, gerados em dia, import-linter e mypy. O mesmo no hook e no
  CI.
- **Afetados** (`dev affected`, `dev test --affected`): arquivos alterados → unidades → consumidores.
- **Unidade nova** (`dev new`): a partir de [templates/](templates/). Valida o id antes de escrever,
  compila o gerado e revalida o manifesto; se algo falhar, desfaz tudo. App aceita
  `<produto>/<app>` e `--runtime fabric-job|fastapi-api|react-web`; `--dry-run` só lista. O
  `react-web` é um site que roda de verdade (entra no `pnpm -r build`): o `dev new` copia a pasta e
  troca o nome do pacote e o título. App Python entra pelo caminho nos `members` do workspace,
  porque o glob `apps/*` exigiria `pyproject.toml` em `apps/<produto>/`.
- **Versão, build e release** (`dev version`, `dev bump`, `dev build`, `dev release`):
  - `dev build <app>` gera o fecho do app em `dist/<app>/`: os wheels, o `requirements.lock`, o
    BOM com sha256 e o instalador do notebook;
  - `dev release <app> <parte> [--dry-run]` testa o fecho e a paridade, sobe o app e grava o BOM
    em `.releases/<app>.json`. A tag sai do `release.yml` (SPEC-RM-07).
- **Gate de versão** (dentro do `dev check`): o `src/` de uma unidade mudou desde o último release
  de um app que a usa, e a versão não subiu? Falha. Precisa do histórico do git (no CI,
  `fetch-depth: 0`).

Configuração que não pertence a nenhuma unidade (donos padrão e da plataforma, caminhos globais do
cálculo de afetados): [repo.yaml](repo.yaml).

## O que NÃO faz

- Não publica nada: a tag `<app>@<versão>`, o GitHub Release e o deploy são do `release.yml` e de
  [deploy/fabric/](../deploy/fabric/README.md).
- Não roda flake8 e isort: eles continuam no pre-commit e no job de lint do CI, com os plugins
  fixados lá.
- Não entra no deploy do Fabric: é ferramenta de desenvolvimento, fora de `libs/` e `products/`.
