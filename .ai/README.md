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
