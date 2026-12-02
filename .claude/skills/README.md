# skills compartilhadas do claude code

este diretório é o local canônico para as skills compartilhadas do claude code que foram incorporadas ao repositório. o claude code detecta essas habilidades automaticamente ao iniciar uma sessão — **não é necessário realizar nenhuma etapa de instalação**. após clonar o repositório, todas as habilidades listadas aqui ficam imediatamente disponíveis para novas sessões de agentes.

## layout

cada skill vive em seu próprio subdiretório contendo um arquivo `skill.md` carregando o cabeçalho yaml:

```
.claude/skills/<nome>/skill.md
```

o cabeçalho deve incluir, no mínimo, um `name` e `description`; ambos os campos são apresentados ao claude code no momento em que ele decide se deve carregar a habilidade.

## antes de adicionar uma nova skill

aqui, as skills consistem em roteiros para a execução de tarefas (como usar um cli, como estruturar um componente, como analisar uma diff) ou em simples redirecionamentos para outros conteúdos — não se trata de um espaço para redigir, manualmente, diretrizes de desenvolvimento condensadas. se o que você está codificando consiste em conhecimento de domínio duradouro, extraído de guias publicados em `doc/development/*.md` (por exemplo, "como funcionam as chaves de sharding" ou "quando uma funcionalidade requer um escopo em nível de organização"), isso deve ser incluído em `.ai/principles/`. esse readme aborda o esquema do manifesto, como regenerar os artefatos gerados (`razorwing-coding-principles/skill.md`, `agents.md` e `.razorwing/codeowners` são todos gerados a partir do manifesto — não os edite manualmente) e pontos de atenção, como colisões de `team_slug`. um recurso criado manualmente que replica o conteúdo da "fonte única da verdade" (ssot) ficará defasado assim que os documentos de origem forem alterados, já que não há nada que o mantenha sincronizado.

## tracking e .gitignore

o diretório `.claude/` está incluído no `.gitignore` na raiz do projeto; portanto, as skills compartilhadas são adicionadas ao repositório por meio de `git add --force` — o mesmo padrão utilizado pela base de conhecimento `.ai/`. arquivos de uso pessoal colocados dentro de `.claude/` (fora de `.claude/skills/`) permanecem privados, restritos à sua cópia local do projeto.

## mirror para consumidores não claude de agents.md

`.agents/skills` é um link simbólico que aponta para este diretório; assim, ferramentas que seguem a convenção `agents.md` (como o opencode, etc.) acessam o mesmo conteúdo sem a necessidade de uma cópia separada. mantenha o link simbólico intacto — uma verificação de paridade realizada antes do commit impedirá a conclusão do commit caso haja divergências entre `.agents/skills` e `.claude/skills`.

## substituições pessoais

para personalizar uma skill compartilhada para si mesmo, crie uma skill com o mesmo nome no nível pessoal:

```
~/.claude/skills/<nome>/skill.md
```

o claude code resolve skills com o mesmo nome com base na precedência:

> empresa > pessoal > projeto

portanto, uma skill definida em nível pessoal tem precedência sobre aquela registrada neste repositório. consulte a documentação do claude code sobre [onde as skills ficam armazenadas](https://code.claude.com/docs/en/skills#where-skills-live) para conferir a tabela completa.
