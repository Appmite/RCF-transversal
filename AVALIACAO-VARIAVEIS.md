# Variáveis CSS · auditoria de regras e prontidão competitiva

Registro histórico da revisão 08. Para a decisão vigente sobre raiz, isolamento, referência inicial, ordem de engenharia e alternativas sem script, consultar a [revisão 09](CICLO-09.md). O diagnóstico de fonte permanece até correção e nova evidência.

Revisão 08 de [impacto](IMPACTO.md). Escopo de planejamento. [Registro avaliado](VARIAVEIS.md) e [matriz de 180 IDs](https://github.com/Appmite/componentes/blob/dev/VARIAVEIS.md). Os fatos sobre a fonte referem-se a Appmite a0e08b6. As conclusões sobre o produto são decisões de projeto, não alegações de execução, aprovação dos temas ou superioridade comercial.

## Parecer

**A especificação já orienta autoria e revisão de um tema. A equivalência prática com produtos utilizáveis permanece sem prova.** O avanço relevante é poder decidir por parte o que alterar, com que nome, em quais escopos e como avaliar a retirada. O maior risco é prometer simultaneamente personalização total, CSS puro integral e custo mínimo em superfícies com tarefas muito diferentes. Um catálogo mais extenso não resolve o uso de teclado de uma grade ou o custo da primeira instalação.

## 1. Falhas, colisões e decisões

| Impacto | Constatação e consequência | Decisão, titular e verificação para liberar |
|---|---|---|
| Bloqueia a geração pelo caminho observado | [config.scss.ts](https://github.com/Appmite/Appmite/blob/a0e08b6/scripts/InjectionHooks/config.scss.ts) coleta o primeiro grupo da expressão, o delimitador de aspas, em lugar da chave no segundo grupo. A função Sass [get](https://github.com/Appmite/Appmite/blob/a0e08b6/src/scss/global/_config.scss) procura o nome semântico. | Appmite, FT-015. Antes de homologar, obter os nomes efetivos sem colisão no fluxo oficial e comparar cada chave declarada, gerada e lida. Preservar artefato anterior. Correção de código pendente. |
| Bloqueia estabilidade externa | O mesmo gerador numera chaves conforme descoberta e usa prefixo th. Mesmo corrigida a leitura, uma inserção anterior pode mudar a correspondência. Em [_themes.scss](https://github.com/Appmite/Appmite/blob/a0e08b6/src/scss/_themes.scss) existe outra convenção com nomes genéricos. Sua presença não prova uso simultâneo. | Nomes públicos fixos e versionados. Congelar o mapa de compatibilidade de cada artefato antigo, testar inserir e reordenar chaves e reutilizar uma folha anterior sem editar. Não assumir equivalência de índices ou promover nomes genéricos. |
| Bloqueia coerência de tema | A [base](https://github.com/Appmite/Appmite/blob/a0e08b6/src/scss/global/_variables.default.scss) e [main.scss](https://github.com/Appmite/Appmite/blob/a0e08b6/src/scss/main.scss) usam background. As [duas skins](https://github.com/Appmite/Appmite/tree/a0e08b6/src/scss/global/skins) usam background-color. A chamada dark atribui vermelho e red atribui azul. O [gerador](https://github.com/Appmite/Appmite/blob/a0e08b6/scripts/InjectionHooks/variables.scss.ts) descobre arquivos por diretório. | Não classificar esses arquivos como Linha e Acervo nem interpretar cor como modo. Distinguir página de superfície, conferir os quatro resultados computados e selecionar exclusivamente as duas identidades aprovadas. Nenhuma migração automática ou exclusão. |
| Bloqueia isolamento e offline | [main.scss](https://github.com/Appmite/Appmite/blob/a0e08b6/src/scss/main.scss) importa fonte remota e alcança corpo e documento. [_variables.scss](https://github.com/Appmite/Appmite/blob/a0e08b6/src/scss/global/_variables.scss) emite na raiz e vincula a troca à relação entre rádio e contêiner. O requisito de raiz de #2 conflita com uma integração sem autoridade sobre a página se aplicado indiscriminadamente. | Documento com adesão e região incorporada com a mesma interface. Biblioteca não toma posse da página. Fonte local com reserva. Ensaiar página offline, raiz sem rádio, dois irmãos, aninhamento, duas versões e painel deslocado. Manter #2 pendente até aceite. |
| Bloqueia promessa de paridade | #6 pede uso integral sem script e simultaneamente prevê classes de suporte. CSS não executa a [escrita programática na área de transferência](https://www.w3.org/TR/clipboard-apis/#dom-clipboard-writetext) nem controla a [captura por fluxo de câmera](https://www.w3.org/TR/mediacapture-streams/#dom-mediadevices-getusermedia). | Manter meta e classificações G3. Em B007 provar seleção manual e distinguir escrita automática. Em A041 distinguir escolha de arquivo de controle de câmera. A033 precisa demonstrar navegação, edição e fonte remota por função. Sem evidência, não publicar equivalência nem rebaixar a exigência por conveniência. |
| Alto, conflito de autoridade | Folha simples quer trocar uma peça isolada. Estilo pleno quer substituir HTML, mover foco ou reordenar dados. Ajuste específico de grade pode congelar a referência ao separador do pai. | A paleta muda papéis compartilhados. A ficha fecha o conjunto de partes. A leitura da exceção e de sua reserva ocorre no consumidor. Testar o mesmo separador no pai e no filho, e a estrutura intacta de E015 e A033. |
| Alto, perda silenciosa | Arquivo externo ausente durante o build, valores inválidos, camada declarada tarde e escopo independente que herda diferenças do pai. Uma regra válida de CSS pode violar o contrato. | Consumidor verifica compatibilidade antes da ativação, inclusive sem gerador obrigatório. Produtor preserva leituras públicas, mesma ordem de camadas, reserva tipada e retirada. CDN compara nomes e efeito. Não garantir contenção de CSS arbitrário. |
| Alto, incompatibilidade de layout | Densidade menor pode encobrir erro em E017, eliminar curso em E028 ou desalinhar a janela de A035. Escala de borda comum pode duplicar linhas ou apagar foco. | Exigir geometria após resolução, testar 320 px, texto ampliado, orientação, teclado virtual e RTL. Em E028, largura interna maior que a pega, altura suficiente e marcas de estado legíveis. Em A035, tamanho efetivo compatível com a medição ou recusa da combinação. |
| Alto, custo acumulado | Gerar todas as chaves por item ou contar somente o pacote central favorece falso ganho. Quatro contextos não justificam quatro cópias de métricas. | Medição por entrada e cenário, incluindo consumidor e extras escolhidos. Conservar somente decisões alcançáveis, distinguir custo de fonte, CSS interpretado, rede e recálculo. Nenhum orçamento universal inferido da contagem. |
| Alto, disponibilidade comercial | O catálogo inclui equivalentes de funcionalidades de edições pagas. Um registro de cores não prova que filtros, exportação, editor ou séries mistas sejam utilizáveis. | Preservar o [escopo ampliado](https://github.com/Appmite/componentes/blob/dev/especificacoes/AMPLIADO.md) sem barreira de pagamento. Comparar tarefa a tarefa por formato e versão, com erro e recuperação. Não alegar acesso ou execução privada. |

### Reprodução da falha de leitura

No mesmo checkout percorrer o arquivo de valores padrão e as duas skins selecionadas pela regra do gerador. Contar os pares de grupos de sua expressão de extração, sem executar a aplicação e sem alterar o gerador. Resultado de 12 entradas de base e uma por skin. Das 14 ocorrências, o segundo grupo distingue 13 nomes, enquanto o primeiro produz **um único valor**, a aspa simples. Faltam os 13 nomes esperados nesse conjunto. O [Vite](https://github.com/Appmite/Appmite/blob/a0e08b6/vite.config.ts) registra os dois ganchos. Esta caracterização não equivale a executar o build. Distinguir da falha anterior de [Sass sem injeção](OTIMIZACAO.md).

Roteiro de migração futura para o titular. Capturar mapa e consumidores por revisão entregue. Confrontar font-family com font, global-font-size com size, primary-text-color com ink e background com page. São candidatos, sujeitos a comparação. Não converter automaticamente global-line-height de comprimento para fator, border-radius-base de unidade absoluta para relativa, spacing em todos os espaços ou alturas do cabeçalho e rodapé em dimensões dos controles. Simular atualização e reversão com uma folha antiga. A remoção permanece bloqueada até comprovar equivalência.

## 2. Teste de contraste e contato

Partir dos [quatro desenhos de formulário](https://github.com/Appmite/componentes/tree/9e3df50/docs/prototipos/ampliacao). As cores de página, superfície, marca usada como ação, texto principal e erro retomam, nessa ordem, os dois fundos iniciais, a marca, o título e o contorno de erro. O raio de controle toma 5 e 16 unidades como referências relativas a uma base de projeto de 16 unidades por rem. A conversão é uma decisão de autoria, sem assumir o tamanho real da fonte do usuário. Os demais valores são propostas de sistema. O desenho não certifica o resultado no navegador.

Cálculo sobre os valores opacos da tabela, sem renderização, em cada um dos quatro contextos. Aplicar [luminância relativa e razão de contraste](https://www.w3.org/TR/WCAG22/#dfn-relative-luminance) com canais sRGB normalizados, limiar 0,04045, pesos 0,2126, 0,7152 e 0,0722 e acréscimo de 0,05 a cada luminância. Decisão sem arredondamento. A convenção de 3 para 1 nas linhas gráficas é um piso de projeto para os pares examinados. Verificar a aplicabilidade de cada critério e a composição real no aceite.

| Prova por modo | Conjuntos cruzados pelos sufixos do registro | Casos nos quatro contextos | Menor razão |
|---|---|---:|---:|
| Texto, mínimo 4,5 | ink, muted, link, visited e seis intenções sobre page, surface, raised e subtle. Acrescentar on-inverse no inverso, on-action em action, hover e press, on-disabled em disabled, on-selected em selected, on-status nas seis intenções e on-media em media | 212 | 6,236 em on-disabled sobre disabled, Acervo claro |
| Gráficos, mínimo 3 | focus, border, line, action e handle nos quatro fundos anteriores e selected. Somar handle e action em track e as seis séries e seis papéis de escala e ausência sobre surface e raised | 204 | 4,136 em low sobre surface, Linha claro |

As seis intenções são neutral, info, success, warning, danger e invalid. Os 416 pares passam no modelo. O exercício seguinte contesta a conclusão de que a paleta sozinha seria suficiente.

| Contato direto indevido | Linha claro | Linha escuro | Acervo claro | Acervo escuro | Solução exigida |
|---|---:|---:|---:|---:|---|
| focus com action | 1,404 | 1,226 | 1,350 | 1,137 | Anel externo com separação de superfície |
| handle com action | 1,404 | 1,517 | 1,312 | 1,283 | Aro de superfície no encontro com o trecho ativo |
| track com surface | 1,369 | 1,660 | 1,408 | 1,670 | Delimitar com border e manter marca de valor |
| series-1 com series-2 | 1,079 | 1,060 | 1,041 | 1,093 | Separação, formas e legendas inequívocas |

Os 16 contatos falham se forem o único meio de distinção. Conferidos também os dois lados propostos. Na separação de superfície, o menor contraste entre as duas primeiras séries, foco, ação ou pega e a superfície é 7,076. Borda sobre trilha alcança no mínimo 4,442 e borda sobre superfície supera 3 nos quatro contextos. Revalidar espessura, continuidade, encontro de áreas, cores forçadas, mistura com transparência e imagens reais. Não aplicar os resultados de uma superfície opaca ao véu modal.

## 3. Quanto custa o registro

Modelo aritmético em memória dos nomes e valores documentados, sem gerar CSS. Por linha de ID unir sufixos dos conjuntos de cor, métricas, composição e dependências condicionais da matriz. Incluir as quatro chaves de leitura comum para T, duas de foco para F e reservas transitivas. Deduplicar nomes completos. O recorte considera todas as variantes próprias, sem acrescentar filhos. É uma estimativa de autoria, não a lista que o build deve emitir.

| Seleção | Cores | Métricas | Pleno | Chaves | Linha claro, B | Quatro cópias, B | Por diferenças, B |
|---|---:|---:|---:|---:|---:|---:|---:|
| E001 | 18 | 12 | 1 | 31 | 647 | 2566 | 1867 |
| E001 E003 | 25 | 17 | 1 | 43 | 908 | 3622 | 2662 |
| E019 E020 | 15 | 13 | 2 | 30 | 632 | 2496 | 1738 |
| B032 | 11 | 10 | 2 | 23 | 496 | 1978 | 1313 |
| A033 | 24 | 14 | 2 | 40 | 823 | 3290 | 2451 |
| A053 | 24 | 10 | 2 | 36 | 792 | 3174 | 2432 |
| A062 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 42 essenciais | 33 | 51 | 2 | 86 | 1812 | 7224 | 4720 |
| 180 componentes | 47 | 66 | 2 | 115 | 2432 | 9726 | 6408 |

Para cada valor literal contar bytes ASCII do nome completo, do valor como impresso e dois delimitadores. Referências por seta não geram declaração própria de reserva. Seus nomes contam na interface e o custo de leitura fica fora desta estimativa. Na coluna por diferenças considerar Linha claro, mudanças de Linha escuro contra Linha claro, mudanças de Acervo claro contra Linha claro e mudanças de Acervo escuro contra Acervo claro. São deltas de autoria. Cada base deve ser completa e independente na entrega, inclusive quando aninhada. Não transformar a conta em dependência de Linha por Acervo.

A diferença de 3.318 bytes no catálogo indica onde investigar repetição. Não mede seletores, camadas, reinicializações de escopo, leituras, compressão, folhas de terceiros, tempo, memória ou tráfego. A referência anterior de [medições sintéticas](MEDICOES-TEMAS.md) mede outra coisa. Não somar resultados. A062 sem chave própria continua tendo requisitos funcionais e de acessibilidade. Exigir o protocolo G6 no artefato real antes de escolher extração ou aprovar ganho.

## 4. Casos de mercado e decisões

Revisão focada em autoria, distribuição e uso. Complementa o [acervo de versões e licenças](ACERVO.md) e os [relatos locais](https://github.com/Appmite/componentes/blob/dev/especificacoes/CASOS.md). Fontes primárias públicas. Os relatos documentam cenários a reproduzir e não constituem diagnóstico sobre versões atuais inteiras. A última coluna expressa a decisão do projeto.

| Referência | Evidência consultada | Decisão e contraprova Appmite |
|---|---|---|
| [Web Awesome](https://webawesome.com/docs/tokens/borders/) | Escalas de borda e raio. Na [discussão 1267](https://github.com/shoelace-style/webawesome/discussions/1267), um ajuste de espaçamento com unidade confundiu o uso de multiplicador. A [versão 3.16.0](https://github.com/shoelace-style/webawesome/releases/tag/v3.16.0) registra correção de edição desabilitada em seletor de cor. | Usar comprimentos onde o autor pensa em tamanho. Reservar número puro a fator, peso e razão. Em B034 variar o contorno sem alterar amostra nem permitir edição desabilitada. |
| [Adobe Spectrum](https://spectrum.adobe.com/page/design-tokens/) | Papéis e referências com significado. O [relato 6861](https://github.com/adobe/spectrum-web-components/issues/6861) aponta entrelinha substituída em localidades CJK. As [notas de versão](https://github.com/adobe/spectrum-web-components/releases) também registram ajustes de contraste em ações. | Em B038 comparar a entrelinha efetiva, aplicando fator do produto em português, japonês, chinês e coreano. Uma adaptação local não pode anular silenciosamente o valor autorizado. Em E001 rever conteúdo sobre fundos reais. |
| [Material Web](https://material-web.dev/theming/material-theming/) | Distingue referência, papel de sistema e decisão de componente. | Manter a ligação conceitual, medir onde uma cadeia adicional é desnecessária. Ajustar um papel de ação uma vez, depois só a borda de campo, e verificar irmãos. |
| [Tailwind CSS](https://tailwindcss.com/docs/theme) | Seleção das variáveis em uso e alternativa de emissão integral. | Preservar a interface alcançável com tema externo ausente na construção. Exigir um caso com estado tardio e comparar com a versão integral. Não exigir a ferramenta na entrega. |
| [daisyUI](https://daisyui.com/docs/themes/) e [Shoelace](https://shoelace.style/getting-started/themes) | Identidade atribuída a regiões e tematização por folha de estilo. | Duas versões vizinhas, filho de modo oposto e painel deslocado. Confirmar retirada independente do arquivo externo, inclusive ao inverter a ordem das folhas. |
| [Zag](https://zagjs.com/guides/styling) | Partes identificáveis e estado refletido para apresentação. | Separar os direitos da região das teclas, do foco e da visibilidade funcional. Em E003 a redistribuição do atalho não muda o nível aberto. |
| [AG Grid](https://www.ag-grid.com/javascript-data-grid/theming-parameters/) | Parâmetros associados a propriedades CSS e validação na API. | Dar ao autor uma relação navegável entre nome, tipo e parte, sem exigir JS para consumir CSS. Em A033 redimensionar uma coluna e trocar densidade mantendo coordenada e edição. |
| [Fluent](https://fluent2.microsoft.design/design-tokens) | Nomes semânticos. O [relato 37255](https://github.com/microsoft/fluentui/issues/37255) registra linha de gráfico difícil de ver e cor divergente da legenda. | Em A053 comparar a mesma chave de série sobre área vazia, barras e legenda. Exigir marca adicional, leitura textual e tabela equivalente. |

Fundamentos técnicos para recusa e herança nas especificações de [propriedades personalizadas](https://www.w3.org/TR/css-variables-1/), [registro tipado](https://www.w3.org/TR/css-properties-values-api-1/) e [ordem de camadas](https://www.w3.org/TR/css-cascade-5/). Repetir o caso de alias resolvido antes da herança, o valor existente de tipo incorreto e a precedência das camadas. O [ensaio anterior de ativação](MEDICOES-TEMAS.md) demonstra por que validar a ordem. Não presumir que toda versão de navegador corrigirá um contrato defeituoso.

## 5. Como decidir se é competitivo na prática

Executar o mesmo pedido, no mesmo dispositivo, com documentação pública, instalação limpa, versões fixadas, capacidades e licenças comparáveis. Registrar o que cada produto oferece de origem ou exige de extensão. Comparar uma tarefa por vez. Separar o ensaio com autores novos do realizado por mantenedores. Não pontuar uma tarefa indisponível como zero custo.

| Uso e comparação | Tarefa comum | Evidência de prontidão |
|---|---|---|
| Site e blog, Web Awesome e Shoelace | Encontrar a chave certa e adaptar link, foco e título em duas identidades sem invadir a página. | Tempo até primeiro resultado correto, consultas ao manual, erros de escopo, declarações necessárias e retorno sem editar produto. |
| Aplicação, Spectrum e Material | Entregar E017, E019, E025 e E032 com validação, lista remota em erro e retorno ao mesmo valor após troca. | Conclusão por teclado e toque, tentativas, anúncios duplicados, perda de foco ou dados, tempo de correção e número de exceções. |
| Dashboard, AG Grid e Fluent | A033 com coluna fixada, filtros, edição e A053 com duas séries, valor ausente e legenda. | Integridade de dados, legibilidade, estado após ajuste, bytes da entrada, tempo até interação, recálculo e consumo de memória. |
| Integrador, daisyUI, Tailwind e Zag conforme tarefa | Trocar tema em escopo aninhado, omitir módulo não utilizado, usar painel fora da origem e perder a folha. | Conteúdo utilizável sem extensão, estabilidade da interface, pedidos evitáveis, custo adicional e previsibilidade da retirada. |

Antes de testar, fixar tarefas, participantes, ambiente, versão, referência comparável, margens de ruído, critérios de êxito e teto de custo por perfil. Registrar falhas por tarefa, taxa de conclusão sem ajuda, mediana e p95 quando houver amostra adequada. Bloquear promoção por perda de operação, dados, foco, acesso, integridade da entrega ou regressão contra G6. Para alegar vantagem publicar método, tamanho de amostra, diferenças observadas e incerteza. Se faltar correspondência entre tarefas ou prova de campo, manter comparação inconclusiva.

**Ordem recomendada de prova.** Primeiro verificar a extração, a raiz, a reversão e o conjunto visual dos dois padrões. Em seguida comparar autoria simples e controles de formulário. Depois testar os caminhos críticos de grade, editor, mídia, gráficos e integrações de maior custo. Essas prioridades não dispensam as demais fichas, a cobertura G5 nem a aprovação explícita. A maior lacuna para uso por terceiros é a ausência de versão entregue com recorte público comprovado e exemplos executáveis por formato.
