# instruções de ia do razorwing

este diretório contém arquivos de instruções de agente ia modular para o projeto razorwing. esses arquivos são referenciados a partir de `agents.md` no root do repositório via os paths `.ai/...`.

## como funciona

- **`agents.md`** no root do repositório (e opcionalmente em levels de sub-diretório) é o ponto de entrada.
- cada `agents.md` possui um `claude.md` próximo a ele que contém apenas o import `@agents.md`. o claude code pula o `agents.md` quando um `claude.md` ou `claude.local.md` existe, então o import mantém um set de instruções para todas as ferramentas. insira instruções em `agents.md`, e não em `claude.md`. quando você adiciona um `agents.md`, um `claude.md` é adicionado também.
- quando você inicia o claude code em um sub-diretório, os imports nos arquivos `claude.md` parente são externos do diretório de trabalho. aprove-os quando o claude code pedir. o claude code pede apenas uma vez por projeto. se você recusar, ou se uma sessão não-interativa não possuir aprovação anterior, o claude code não carrega as instruções parentais. inicie runs scriptadas, assim como `claude -p`, no root do repositório. uma sessão não-interativa não pode mostrar o diálogo de aprovação.
- o ponto de entrada referencia os arquivos de módulo em `.ai/` via `.ai/<módulo>.md`.
- a pattern `.ai/*` é ignorada pelo git, então você pode adicionar arquivos de instruções pessoais aqui sem serem commitadas. módulos commitados foram adicionados com `git add --force`. arquivos já localizados pelo git (adicionados à força) continuarão sendo rastreados, apesar da pattern do gitignore — apenas novos arquivos não rastreados criados por você em `.ai/` são automaticamente ignorados.

## estrutura

```
.ai/
  ci-cd.md                      # instruções para pipeline de ci/cd
  git.md                        # instruções para workflow git
  merge-requests.md             # instruções para workflow de merge request
  code-review.md                # metodologia e princípios de revisão de código
  principles/                   # princípios de desenvolvimento derivado de ssot
    manifest.yml                # manifesto: paths de doc, filtros de arquivo, baselines
    distilled/                  # arquivos de princípio auto-gerado (um por entrada de manifesto)
    baselines/                  # regras selecionadas manualmente ainda não constadas em docs.razorw.ing
.claude/
  skills/<nome>/skill.md        # skills do claude code compartilhadas (auto-descobertas)
.agents/
  skills -> ../.claude/skills   # link simbólico, então outros agentes, como o duo e opencode escolhem
                                # skills no início da sessão
```

## como as instruções são carregadas

- **`agents.md` root**: a seção context loading roteia tipos de tasks para os módulos temáticos elaborados manualmente (`.ai/git.md`, `.ai/merge-requests.md`, `.ai/ci-cd.md`) e aponta para o trabalho específico de domínio na skill `razorwing-coding-principles`.
- **`agents.md` escopados em diretório**: arquivos em diretórios alvo (e.g., `doc/agents.md`, `workhorse/agents.md`) fornecem guias específicos de diretório. funciona com qualquer ferramenta ia que respeite arquivos `agents.md` escopados em diretório.
- **claude code**: utiliza a skill de escopo de projeto em `.claude/skills/razorwing-coding-principles/skill.md`, auto-descoberto em `.claude/skills/`.
- **opencode e outras ferramentas que reconhecem o arquivo agents.md**: utiliza o mesmo arquivo via o link simbólico `.agents/skills`, que aponta para `.claude/skills`. sem segunda cópia para manter em sincronia.

## skills compartilhadas do claude code

skills são auto-descobertas pelo claude code à partir do diretório `.claude/skills/` no root do projeto — **não requer passo de instalação**. após a clonagem, cada skill commitada estará imediatamente disponível. o mesmo diretório é exposto para outras ferramentas via o link simbólico `.agents/skills`.

`.claude/` é ignorado pelo git no root do projeto, então as skills compartilhadas são commitadas com `git add --force` — a mesma pattern utilizada para tudo em `.ai/`. veja `.claude/skills/readme.md` para o layout e convenções de diretório.

### sobreposições pessoais

para personalizar uma skill compartilhada para si mesmo sem tocar na versão do time, crie uma cópia de **nível pessoal** com o mesmo nome de skill no seu diretório home:

```
~/.claude/skills/<nome>/skill.md
```

o claude code resolve skills de mesmo nome em diferentes níveis com base na precedência:

> empresa > pessoal > projeto

uma skill de nível pessoal toma precedência sobre um commitado de nível de projeto neste repositório. veja a documentação do claude code sobre [onde as skills vivem e como a precedência funciona](https://code.claude.com/docs/en/skills#where-skills-live) para tabela completa.

> **por que não "sobrepor" no nível de projeto editando o arquivo diretamente no local?** os arquivos de nível de projeto em `.claude/skills/` são localizados pelo git via `git add --force`. uma vez que o path é localizado, `.gitignore` não o protege mais: editando a cópia da árvore de trabalho é uma mudança não-commitada ordinária, e qualquer futuro `git pull` que avançar o mesmo path é recusado com `error: your local changes ... would be overwritten by merge` até que você commite, stash, ou descarte. utilize o path de nível pessoal — é um arquivo diferente, então o git nunca verá um conflito e a regra de precedência do claude code escolherá sua versão.

## adicionando arquivos de instruções pessoais

crie qualquer arquivo `.md` em `.ai/` — isso será ignorado pelo git automaticamente:

```shell
# exemplo: adicione preferências de teste pessoais

echo "# minhas notas de teste" > .ai/meu-teste.md
```

se desejar, você pode criar esses arquivos em um projeto controlado na fonte separado, e symlinkar eles neste repositório.

## commitando novos módulos compartilhados

para adicionar um novo módulo compartilhado em que todos os contribuidores tenham benefício:

1. crie o arquivo em `.ai/` (e.g., `.ai/novo-modulo.md`)
2. adicione-o à força: `git add --force .ai/novo-modulo.md`
3. referencie-o em `agents.md`
4. faça o commit
