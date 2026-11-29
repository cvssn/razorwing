# guia de revisão de código

## metodologia de revisão

trabalhar entre esses layers em orden quando revisar qualquer mudança:

1. **escopo e intenção** — entender o que as mudanças estão tentando fazer antes de avaliar como elas fazem isso
2. **arquitetura** — a abordagem se encaixa nos padrões estabelecidos na base de código? isso gera alguma dívida?
3. **bloqueadores** — regressões, problemas de segurança, ausência de handling de erro, lacunas em code coverage, violações de padrões, código inalcançável
4. **melhorias** — sugestões que não impedem o prosseguimento, mas que são relevantes e vale a pena apresentar
5. **detalhes insignificantes** — estilo, nomeação, inconsistências mínimas — classifique-os explicitamente como observações de menor importância para que o autor saiba que não se trata de impedimentos

## veredito

- qualquer bloqueador presente → **solicite mudanças**. não aprová-las com bloqueadores não resolvidos.
- apenas detalhes insignificantes → **aprovar** (anote-os, mas não bloqueie-os)
- sem problemas → **aprovar**

## princípio de mudança mínima

prefira as menores mudanças que resolvam corretamente o problema. ao revisar, sinalize expansão de escopos desnecessários — alterações em arquivos ou layers que não são necessárias para a correção trazem riscos sem oferecer benefícios. se uma alteração abrange mais do que a tarefa exige, questione se cada mudança adicional é, de fato, essencial.

## revisão durante debugging

quando um bug resistir à 1-2 tentativas de correção, pare de especular apenas analisando o código. peça ao autor ou ao usuário que verifique o estado em tempo de execução diretamente: saídas no console, inspeção de elementos nas ferramentas do desenvolvedor (devtools), estilos computados ou requisições de rede. formule perguntas precisas ("quais classes estão neste elemento?", "qual é o valor registrado por esta variável?") — uma observação direcionada resolve o que muitas tentativas baseadas em suposições sobre o código não conseguem solucionar.
