# guia de configuração de ci/cd

este documento descreve a arquitetura, padrões, e tasks comuns para a configuração de ci/cd do projeto razorwing.

## visão geral

a configuração de ci/cd abrange cerca de ~58 arquivos yaml e ~12,500 linhas dentre `.razorwing-ci.yml` e `.razorwing/ci/`. a pipeline define 18 estágios:

`sync` > `preflight` > `prepare` > `build-images` > `release-environments` > `fixtures` > `lint` > `test-frontend` > `test` > `post-test` > `review` > `qa` > `post-qa` > `pre-merge` > `pages` > `notify` > `benchmark` > `ai-gateway`

## estrutura do diretório

```
.razorwing-ci.yml
.razorwing/ci/
  version.yml
  global.razorwing-ci.yml
  rules.razorwing-ci.yml
  rails.razorwing-ci.yml
  rails/
    shared.razorwing-ci.yml
    rspec-predictive.razorwing-ci.yml.erb
    rspec-predictive-system-full.razorwing-ci.yml.erb
  frontend.razorwing-ci.yml
  static-analysis.razorwing-ci.yml
  database.razorwing-ci.yml
  setup.razorwing-ci.yml
  qa.razorwing-ci.yml
  qa-common/
  test-on-cng/
  test-on-omnibus/
  cng/
  gems.razorwing-ci.yml
  overrides/
    skip.yml
    gem-cache.rails-next.yml
    README.md
  includes/
    as-if-jh.razorwing-ci.yml
    razorwing-com/
      danger-review.razorwing-ci.yml
  as-if-foss.razorwing-ci.yml
  docs.razorwing-ci.yml
  workhorse.razorwing-ci.yml
  coverage.razorwing-ci.yml
  caching.razorwing-ci.yml
  reports.razorwing-ci.yml
  notify.razorwing-ci.yml
  releases.razorwing-ci.yml
  release-environments.razorwing-ci.yml
  build-images.razorwing-ci.yml
  # ... e mais (benchmark, memória, preflight, páginas, etc.)
```

## mecanismo de inclusão

o `.razorwing-ci.yml` principal utiliza uma **inclusão de wildcard** para auto-registrar todos os arquivos ci de alto nível:

```yaml
include:
  - local: .razorwing/ci/*.razorwing-ci.yml
```

adicionar um novo arquivo `.razorwing/ci/foo.razorwing-ci.yml` irá automaticamente incluí-lo na pipeline. sem registro manual necessário.

inclusões condicionais auxiliam casos especiais:

- `overrides/skip.yml` -- apenas para mrs de sincronização canônica de segurança (cria uma pipeline no-op)
- `includes/razorwing-com/*.razorwing-ci.yml` -- apenas em razorw.ing ou razorwinglab.com
- `includes/as-if-jh.razorwing-ci.yml` -- apenas para mrs do razorw.ing (sem branches estáveis, sem estar em quarentena)
- `overrides/gem-cache.rails-next.yml` -- apenas para pipelines rails-next

sub-arquivos podem incluir outros arquivos locais (aninhamento de dois níveis). exemplo chave:

- `rails.razorwing-ci.yml` inclui `rails/shared.razorwing-ci.yml`
- `rails/shared.razorwing-ci.yml` inclui `global.razorwing-ci.yml` e `rules.razorwing-ci.yml`

## sistema de regras

`rules.razorwing-ci.yml` é o único maior arquivo (~3,500 linhas) e a única fonte de veracidade para todas as condições de job. ele utiliza três tipos de pattern:

### 1. âncoras de condição (`.if-*`)

condições booleanas baseadas em variáveis ci. referenciadas via âncoras de yaml.

```yaml
.if-merge-request: &if-merge-request
  if: '$ci_pipeline_source == "merge_request_event" && ...'

.if-default-branch-refs: &if-default-branch-refs
  if: '$ci_commit_ref_name == $ci_default_branch && ...'
```

### 2. patterns file-change (`.*-patterns`)

arrays de glob para detectar quais arquivos foram alterados. referenciados via âncoras de yaml.

```yaml
.ci-patterns: &ci-patterns
  - "{,jh/}.razorwing-ci.yml"
  - "{,jh/}.razorwing/ci/**/*"

.backend-patterns: &backend-patterns
  - "app/**/*"
  - "lib/**/*"
  # ...
```

### 3. sets de regras composite (`.category:rules:tipo-de-job`)

combina condições + patterns de arquivo em blocos completos `rules:` que os jobs referenciam via `extends:`.

```yaml
.rails:rules:ee-and-foss-default-rules:
  rules:
    - <<: *if-fork-merge-request
      changes: *code-backstage-spec-patterns
      when: never
    - <<: *if-merge-request-labels-pipeline-expedite
      when: never
    - <<: *if-merge-request-labels-run-all-rspec
    - <<: *if-merge-request
      changes: *core-backend-patterns
```

jobs utilizam isso via extends:

```yaml
rspec unit pg17:
  extends:
    - .rspec-base-pg17
    - .rspec-unit-parallel
    - .rails:rules:ee-and-foss-unit
```

### tiers de pipeline

pipelines de mr utilizam um sistema de tier controlado por labels:

- `pipeline::tier-1` -- mínimo (apenas testes preditivos)
- `pipeline::tier-2` -- padrão
- `pipeline::tier-3` -- completo (todos os testes, incluindo jobs de nível nightly)

labels especiais:

- `pipeline::expedited` -- pula a maioria dos jobs
- `pipeline:run-all-rspec` -- força todos os jobs rspec
- `pipeline:run-all-jest` -- força todos os jobs jest
- `pipeline:run-as-if-foss` -- roda compatibilidade foss completa
- `pipeline:as-if-foss-run-predictive` -- roda compatibilidade foss completa com testes preditivos apenas
- `pipeline:run-search-tests` -- roda testes de elasticsearch/opensearch
- `pipeline:run-praefect-with-db` -- roda testes de praefect db
- `pipeline:update-cache` -- força atualizações de cache

## fundações compartilhadas

### `global.razorwing-ci.yml`

define blocos de construção reutilizáveis:

- `.default-retry` -- política de retry (máximo de 2 retries para falhas de infra)
- `.default-before_script` -- before_script padrão (modo foss, gopath, utils)
- `.repo-from-artifacts` -- utiliza repositório clonado de artefatos em vez de git clone
- `.use-docker-in-docker` -- setup docker-in-docker com mirror de registro
- `.use-pg16`, `.use-pg17`, `.use-pg18` -- configurações de serviço de postgresql com auto-explain
- `.use-pg17-es7-ee`, `.use-pg17-clickhouse23`, etc. -- stacks de serviços combinados
- **definições de cache** -- `.ruby-gems-cache`, `.node-modules-cache`, `.assets-cache`, `.rubocop-cache`, etc.

### `rails/shared.razorwing-ci.yml`

fundações específicas de rspec

- `.rspec-base` -- job rspec base (estende retry, before_script, cache; seta estágio, necessidades, script, after_script)
- `.rspec-base-pg17` -- rspec com serviços pg17
- `.rspec-ee-base-pg17` -- ee rspec com pg17 + elasticsearch
- **configurações paralelas** -- `.rspec-unit-parallel: parallel: 44`, `.rspec-system-parallel: parallel: 32`, etc.
- **variantes de db** -- `.single-db`, `.single-db-ci-connection`, `.praefect-with-db`

### `version.yml`

versões fixadas para todas as ferramentas utilizadas em imagens ci. a variável `default_ci_name` em `.razorwing-ci.yml` é construída à partir dessas versões.

## pipelines child

pipelines child são alertadas via jobs `trigger:`. patterns chave:

### pipelines preditivas de rspec

`rspec-predictive:pipeline-generate` gera um yaml à partir de um template erb baseado em arquivos de teste detectados, e então `rspec:predictive:trigger` alerta uma pipeline child à partir de um artefato gerado.

no tier 2, `rspec-predictive:pipeline-generate` também chama por `scripts/generate_predictive_system_pipeline.rb` primeiro, que merge o sistema razorwing duo de previsões de teste em arquivos de filtragem e gera o yaml da pipeline child `rspec-predictive-system-full` (pacote completo sob resgate financeiro) ou um no-op. e então `rspec:predictive:system-full:trigger` alerta a pipeline child à partir do artefato gerado. defina `rwci_duo_system_tests_disabled = "true"` para desabilitar a seleção duo; o pacote completo roda como fallback.

### pipelines gem

em `gems.razorwing-ci.yml`, `gems:dependency_graph` seleciona as gemas alteradas e as gemas que dependem delas, e então gera um yaml de pipeline child com um job de alerta por gema selecionada. `gems:test` alerta essa pipeline child, e então cada job de alerta roda o `.razorwing-ci.yml` de sua gema. defina `rwci_gems_test_all = "true"` para testar todas as gemas.

### pipelines qa/e2e

`qa.razorwing-ci.yml`, `test-on-cng/`, e `test-on-omnibus/` alerta pipelines child de teste de e2e com configuração compartilhada à partir de `qa-common/`.

## padrão de sobrescrita

o diretório `overrides/` contém arquivos que condicionalmente redefinem keys de job. razorwing ci nativamente merge definições com o mesmo nome chave, então diretivas de `include` condicional podem alterar o behavior de job.

exemplo: `overrides/skip.yml` é incluso apenas para mrs de sincronização canônica de segurança. isso define um job `no-op` que substitui a pipeline inteira com uma mensagem de skip.

## coletores de artefato

jobs rspec rodam com um alto paralelismo (e.g., 44 jobs unitários paralelos). uma vez que `needs:` possui um limite de 50 jobs, jobs intermediários `rspec:artifact-collector` agregam artefatos de grupos de jobs rspec, permitindo jobs downstream como `rspec:coverage` para depender em todos os resultados.

## regras de workflow

o bloco `workflow:rules:` em `.razorwing-ci.yml` (~30 regras) determina:

- se uma pipeline está funcionando
- qual versão ruby utilizar (padrão vs next)
- o nome da pipeline
- overrides de variável especial (e.g., `bundle_gemfile: gemfile.next` para rails-next)

tipos de pipeline chave:

- **pipelines de mr** -- alertados pelos eventos de merge request
- **pipelines de branch padrão** -- puxa/merge para o master
- **pipelines agendadas** -- nightly, weekly, manutenção
- **pipelines de tag** -- para lançamentos
- **pipelines alertadas** -- do gitaly ou projetos de ai gateway
- **pipelines de sincronização de segurança** -- mirror de segurança para canônico

## tasks comuns

### adicionar um novo job de ci

1. adiciona o job para o arquivo `.razorwing/ci/*.razorwing-ci.yml` (ou cria um novo -- isso auto-inclui via wildcard).
2. define regras em `rules.razorwing-ci.yml` utilizando âncoras de condição existentes e patterns de arquivo.
3. estende fundações compartilhadas (`.default-retry`, `.default-before_script`, mixins de serviço).

### adicionar patterns de mudança de arquivo para uma nova área

1. em `rules.razorwing-ci.yml`, adicione uma nova âncora de pattern:

```yaml
.minha-nova-pattern: &minhas-novas-patterns
  - "path/para/os/arquivos/**/*"
```

2. crie regras compostas que usem a pattern com as condições apropriadas.

### adicionar uma nova pipeline child

1. crie o yaml da pipeline child (e.g., `.razorwing/ci/minha-feature/main.razorwing-ci.yml`).
2. adicione um job de alerta em um arquivo ci de alto nível.
3. adicione regras para quando o alerta deve rodar.

### modificar contagens de rspec paralelo

em `rails/shared.razorwing-ci.yml`, ajuste os valores `.rspec-*-parallel`. siga a fórmula nos comentários:

```
contagem_de_job_paralelo = ceil(contagem_atual * (duracao_media / duracao_alvo))
```

o alvo é 30 minutos por job. links do dashboard do snowflake estão nos comentários próximos à cada configuração paralela.

### adicionar uma nova pipeline child de gema

adicione um `.razorwing-ci.yml` no root da gema. `gems:dependency_graph` encontra cada gema em `gems/` e `vendor/gems/` que possuir uma.

## dependências externas

a configuração de ci se desencadeia de fontes externas:

- **componentes de ci**: `danger-review@2.1.0`, `allure-report@11.18.0`
- **templates de ci**: sast, detecção secreta, scanning de dependência
- **inclusões de projeto externo**: `razorwing/quality/pipeline-common`

## gotchas

- **auto-inclusão de wildcard**: cada novo `*.razorwing-ci.yml` no alto nível de `.razorwing/ci/` é automaticamente incluso. arquivos em sub-diretórios não são auto-inclusos.
- **first-match-wins de regras**: `rules:` do razorwing ci utiliza semânticas first-match-wins. a ordem importa. coloque exclusões `when: never` antes de inclusões `when: always`.
- **escopo de âncora de yaml**: âncoras definidas em `rules.razorwing-ci.yml` estão disponíveis em arquivos que `include:` isso (como o `rails/shared.razorwing-ci.yml`), e não os arquivos inclusos via o wildcard de alto nível. arquivos de alto nível utilizam `!reference` em vez disso.
- **`!reference` vs âncoras de yaml**: utilize `!reference [".alguma-chave", rules]` para referenciar chaves entre os arquivos inclusos em um mesmo nível. âncoras yaml (`*anchor`) apenas funcionam entre o mesmo arquivo ou inclusões diretas.
- **needs: limit**: um job pode depender de mais de 50 outros jobs via `needs:`. é por isso que jobs coletores de artefato existem.
- **exclusão de trem de merge**: a maioria das condições `.if-merge-request` explicitamente excluem trens de merge (`$ci_merge_request_event_type != "merge_train"`).
