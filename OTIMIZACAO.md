# G6 · Da fonte à resposta entregue

Anexo normativo de [G6](RCF.md), aplicável a todos os produtores, geradores e distribuidores. Origem em [#5](https://github.com/Appmite/RCF-transversal/issues/5). Uma biblioteca só passa quando o custo é aceitável por item e no conjunto. O protocolo também se aplica a ferramentas, configurações e linguagens introduzidas depois desta revisão.

## Procedimento obrigatório

Para cada linguagem e etapa, o titular DEVE registrar versão, alvo, opções, perfil de entrada e hipótese. Comparar uma referência sem a transformação proposta com a alternativa, mantendo as demais opções. Identificar o ponto onde a duplicação nasce, cresce, desaparece ou se desloca. Relacionar fonte, intermediário, arquivo final e resposta de rede com o mesmo cenário de consumo.

| Etapa | Hipótese e alternativa a examinar | O que invalida a seleção |
|---|---|---|
| Fonte | Microfunções, classes, macros e geradores compartilhados diminuem o número de definições. Contar expansões e comparar complexidade por ponto de uso. | Uma alteração requer correções em múltiplas cópias manuais ou cria mais passos sem benefício verificável. |
| Sass e CSS | [Mixins](https://sass-lang.com/documentation/at-rules/mixin/) parametrizam declarações. [Placeholders e extensão](https://sass-lang.com/documentation/at-rules/extend/) podem aumentar combinações de seletores. Comparar com propriedades customizadas por escopo. | A regra consolidada altera ordem, especificidade, herança, camada, estado dinâmico, RTL, media query ou correspondência no DOM. |
| Pós-processamento | Comparar compilado original, minificado e otimizado. [Duplicação exata](https://cssnano.github.io/cssnano/docs/optimisations/discardduplicates/) difere de equivalência contextual. Confirmar classes geradas em execução antes de remover o que parece inativo. | Desaparece estado tardio, classe do consumidor ou tema. Um teste limitado à tela inicial não aprova remoção. |
| JS e TS | Comparar [eliminação por alcançabilidade](https://esbuild.github.io/api/#tree-shaking), código morto, efeitos de registro, [concatenação de módulos](https://webpack.js.org/plugins/module-concatenation-plugin/) e [divisão por entrada](https://webpack.js.org/guides/code-splitting/). Conferir duplicatas por versão e por caminho resolvido no grafo emitido. | Export público some, registro necessário é eliminado, opcional vaza ou novo pedido atrasa o primeiro uso. Avaliar importação dinâmica e caminho inicial em separado. |
| Outras linguagens | Quando aplicável, comparar expansão de macros, instanciações de templates, símbolos e seções retidas, mapas de link, especialização, inlining e [otimização entre unidades por LTO](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html). | Mudança de ABI, diagnóstico, semântica, licença, portabilidade ou aumento de custo de construção sem ganho no cenário. Documentar inaplicabilidade quando não houver etapa de link. |
| Transporte | Medir tamanho gravado, representação codificada, corpo transferido, cabeçalhos, requisições, revalidação e cache. Conferir [Content-Encoding](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.4) recebido. | Simulação gzip ou Brotli informada como tráfego observado. Compressão não elimina o trabalho de interpretar bytes descomprimidos. |

A prova DEVE incluir perfil mínimo, item isolado, dois itens juntos, perfil completo, primeira carga, segunda visita e falha de opcional. Comparar grafo, bytes e hashes com ambiente fixado. Para métricas instáveis, alternar ordem das execuções, registrar amostras, mediana, p95 e dispersão por dispositivo e declarar o limite de ruído antes de medir. Acima do limite ou sob tendência cumulativa adversa, investigar contra a referência histórica. Resultado insuficiente não autoriza promoção. Exigir zero divergência semântica, zero opcional alheio e nenhuma piora demonstrada por cenário. Não compensar regressão em um perfil com ganho em outro.

## Caso E1 · dois importadores reais

Base [Appmite 833d3ed](https://github.com/Appmite/Appmite/tree/833d3ed/src/scripts/components), Node 22.21.0 e esbuild 0.25.11 instalados na árvore. Compilar em memória as entradas ButtonX/ButtonX.tsx e MenuX/MenuX.tsx de src/scripts/components, nessa ordem, em uma única chamada por linha. Usar plataforma browser, formato ESM, bundle e metafile habilitados, diretório lógico bench, write falso, alias react para preact/compat, tsconfig do projeto e carregadores CSS/SCSS vazios. Alterar apenas minify e splitting. Somar comprimentos de cada saída, depois gzipSync e brotliCompressSync por arquivo com os padrões do Node. Não executar o bundle.

| Separar dependências | Minificar | Arquivos | Bytes JS | gzip local | Brotli local |
|---|---|---:|---:|---:|---:|
| Não | Não | 2 | 746589 | 155693 | 111739 |
| Não | Sim | 2 | 291967 | 88779 | 76316 |
| Sim | Não | 3 | 377275 | 79188 | 57194 |
| Sim | Sim | 3 | 148172 | 45458 | 39154 |

No consumo das duas entradas minificadas, o compartilhamento economizou 143795 bytes, cerca de 49,25%. Para ButtonX sozinho sem cache, a entrada de 63 bytes mais o módulo comum de 144475 somam 144538, contra 144013 no arquivo independente. São 525 bytes adicionais e uma segunda solicitação potencial. Para MenuX, 3634 + 144475 superam 147954 em 155 bytes. A distribuição deve distinguir perfis. Não habilitar uma divisão universal com base apenas na soma.

A medição não inclui CSS, navegador, latência, CPU nem hospedagem. A disponibilidade de módulos no ambiente local não prova instalação reproduzível. Os arquivos JS não foram gravados ou publicados.

## Caso E2 · expansão de temas

O [ensaio de componentes](https://github.com/Appmite/componentes/blob/df43861/ESTUDO.md) compara MenuX nos dois repositórios. Em Appmite, src/scss/global/_variables.scss inclui generate-theme-vars no escopo raiz e para cada tema. Usando Dart Sass 1.93.2 em modo compressed diretamente em src/scss/main.scss e src/scss/global/_variables.scss, ambas as entradas pararam em _config.scss, linha 12, por ausência de $__AUTO_VAR_MAP__. O custo expandido dessas entradas permanece indeterminado. Não contar falha como zero nem presumir que o pipeline com geração prévia falha da mesma maneira. Medir por tema e por combinação após materializar o insumo pelo processo oficial.

## Decisão

Na [comparação de custo de temas](MEDICOES-TEMAS.md) separar os dois padrões internos e cada folha externa, inclusive no relatório por perfil. Medir produto sozinho, produto com um tema externo, duas regiões com temas diferentes, novo modo do mesmo tema, remoção, troca de versão e falha de carga. Medir a parcela incremental e o total observado. Não deslocar para o consumidor o custo de registrar exceções vazias nem usar a economia de concatenar temas externos como justificativa para incorporá-los ao produto.

O produtor DEVE apresentar para cada versão o registro de hipótese, alternativas descartadas, resultado por perfil e estratégia de retorno. O canal verifica os bytes efetivamente recebidos e a documentação identifica as combinações provadas. Mudança de compilador, geração, hospedagem, dependência ou prática relevante reabre a comparação, mesmo sem mudança funcional aparente.

## Primeira referência e não regressão

Aplicar nas etapas 4, 7, 8 e 9 de [Engenharia](ENGENHARIA.md). Cada produtor registra, antes do ensaio, a tarefa equivalente, limite de cada métrica, unidade, aparelho, rede, amostras, dispersão admissível, distinção entre custo essencial e adicional e responsável pela decisão. Fundamentar os limites em requisito de uso, medição disponível e alternativa comparável. Estimativa documental ou tamanho de outra biblioteca não substitui orçamento do perfil.

1. Se houver entrega anterior, congelar a referência histórica e a última aceita. Se um resultado faltar, recuperar o artefato ou reproduzir sua revisão no mesmo ambiente. Não tratar falha de build como tamanho zero nem trocar a base por outra mais lenta.
2. Para uma capacidade genuinamente inédita, registrar por que não há antecessor. Antes de autorizar construção, definir um percurso mínimo equivalente e os orçamentos independentes do candidato. Antes do aceite, medi-lo e comparar ao candidato nas mesmas condições, incluindo a operação hospedeira anterior sem o novo recurso. O percurso de controle pode ser nativo ou uma referência isolada validada. A comparação com o hospedeiro sem o recurso mede interferência e custo incremental. Não exigir que uma nova tarefa custe zero nem aceitar custo adicional em quem não a escolheu.
3. Registrar a primeira entrega aprovada como referência histórica imutável e última aceita inicial somente após cumprir orçamento, equivalência, controle de impacto e demais critérios. Não usar o candidato como controle de si mesmo. Ausência de referência válida ou orçamento mantém a promoção bloqueada. Uma funcionalidade existente com novo nome, target ou empacotamento não se torna inédita.
4. Para métricas determinísticas comparar valores exatos por entrada equivalente. Para tempo e memória alternar ordem, declarar antes as regras de descarte, repetir sob condições controladas e relatar mediana, p95 quando sustentado e dispersão. Se não for possível distinguir ruído de regressão, resultado inconclusivo. Ruído não é franquia acumulável. Avaliar tendência contra a referência histórica e a última versão. Um ganho agregado não quita piora confirmada em item, modo ou perfil.
5. Se o escopo mudar, manter o ensaio do recorte antigo e isolar o adicional exigido. Reavaliar o orçamento da nova capacidade com o titular antes do teste. Não alterar o critério depois de ver um resultado desfavorável. Preservar para retorno o conjunto anterior completo e a evidência que permite reconstruí-lo.
