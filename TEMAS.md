# Temas, modos e limites de personalização

Contrato obrigatório de [G5](RCF.md), em conjunto com [C7.1 e C8](CONTRATOS.md) e [G6](OTIMIZACAO.md). As funções desta norma recebem nomes, tipos, valores e escopos no [registro de variáveis CSS](VARIAVEIS.md). A existência de um nome normativo não comprova sua publicação.

## 1. Unidade de entrega

Há dois temas do projeto, cada qual com modo claro e escuro. Linha e Acervo são as referências dos esboços de conjunto, ainda sujeitas a aprovação. **Todo outro tema é sempre fornecido pelo consumidor ou autor em um arquivo CSS próprio, separado e externo ao projeto.** Um arquivo por identidade e versão reúne os dois modos. Não embutir, mesclar ao pacote, importar automaticamente, gerar catálogo de terceiros, espelhar no CDN da organização ou exigir que o autor altere o repositório. A fonte de autoria escolhida pelo terceiro fica com ele. A fronteira de uso é o arquivo CSS final.

A instalação mínima funciona com os padrões sem depender de rede externa, script, gerador ou serviço. Sem seleção de terceiros, nenhuma busca, pré-carga, byte no pacote ou pedido por tema externo. O consumidor pode ligar diretamente sua folha ou habilitá-la pela integração do próprio site. O projeto oferece o contrato e as regiões já preparadas. Não distribui ou executa instalador de tema.

| Decisão | Dono | Unidade estável |
|---|---|---|
| Quais partes existem, seus papéis, estados e relações | Produtor da superfície | Contrato do item e versão de estrutura |
| Aparência padrão, herança permitida e reservas | Produto | Dois temas, dois modos por tema e papéis da versão |
| Valores e ajustes do tema adicional | Autor externo | Arquivo próprio com identificador e versão independentes |
| Qual folha é confiável, quando ligá-la, persistir escolha ou voltar | Consumidor | Escopo, escolha e política de recursos |
| Preferência clara ou escura, contraste e movimento | Pessoa e ambiente | Preferências respeitadas em todos os níveis |

Separar identidade do tema, modo, densidade, estado e categoria de uso do componente. Uma paleta aplicada a um tema de geometria distinta deve identificar a base pretendida. Um tema simples não muda silenciosamente a família de métricas ao alternar modo. Nenhum nível tem significado comercial.

## 2. Três níveis cumulativos

| Nível | O autor pode modificar | O produto já resolve | Limite que exige reclassificação ou recusa |
|---|---|---|---|
| Simples · paleta | Pares de cores por função e modo, incluindo texto, fundo, ações, foco, mensagens e séries. Apenas as diferenças autorizadas. | Tipografia, posição, componentes, estados e escolha do papel por parte. | Comprimento, fonte, seletor de parte, animação, regra de layout ou imagem externa não pertencem a uma paleta. |
| Avançado · métricas | Além da paleta, escala tipográfica autorizada, espessura, raio, espaço, densidade, elevação, alinhamento e posição dentro dos encaixes. | Os mesmos grupos e as mesmas relações espaciais estruturais. Estados e interação permanecem com o item. | Alterar distribuição das regiões ou a topologia visual requer nível pleno. Nenhum deslocamento pode romper ordem lógica, foco ou acesso. |
| Pleno · composição | Além dos anteriores, malha, colunas, faixas, áreas nomeadas, proporções, empilhamento e arranjo responsivo das partes públicas existentes. | Identidade, hierarquia semântica, ações, conteúdo, seleção, formulários, ordem de leitura e ciclo de vida. | Exigir novo elemento, trocar pai lógico, mudar papel, remover ação, clonar foco, mudar rota ou criar estado de negócio excede qualquer tema. |

Classificar pelo efeito máximo permitido no arquivo, inclusive em consultas de mídia e de contêiner. Declarar o menor nível que suporta a proposta. Não promover um caso por número de cores, tamanho do arquivo ou fornecedor. Um ajuste local de espessura permanece avançado. Um novo arranjo de regiões já é pleno, mesmo com poucas declarações.

**Viabilidade do redesenho sem mudar HTML.** É possível quando as regiões necessárias já existem, podem participar do arranjo permitido e continuam semanticamente corretas na ordem de origem. Não existe promessa de redesenho arbitrário. Uma tabela pode mudar a distribuição de seus controles periféricos. Não pode se tornar por CSS uma coleção editável com outro modelo de foco. Se o mesmo DOM não bastar, registrar lacuna de composição no titular, manter o último desenho compatível e exigir revisão própria de estrutura. Não resolver esse caso com pseudoconteúdo funcional, ordem invertida ou script de tema.

## 3. Dicionário e resolução

O registro de autoria DEVE distinguir quatro camadas. Só materializar no navegador o que participa do contrato e do perfil selecionados.

1. **Referências de autoria** — valores de paleta, escalas, famílias tipográficas e intervalos. Podem ser numerosos no material de design. Não publicar toda a escala por conveniência. Resolver constantes privadas no build quando não houver edição em execução.
2. **Funções de sistema** — significado observável comum como fundo de superfície, texto principal, contorno de controle, ritmo e foco. Formam a primeira escolha de personalização pública. Uma troca deve alcançar todos os consumidores intencionais.
3. **Famílias** — variação com semântica própria compartilhada, por exemplo altura de campo ou separador de linhas. Criar apenas com consumidores e casos documentados. Não criar automaticamente o produto cartesiano de funções, famílias e modos.
4. **Partes locais** — exceção com necessidade independente, por exemplo espessura da alça de B032 ou grade de A033. Ponto de ajuste na própria parte ou no contêiner da instância. A existência de um componente não exige um novo conjunto de variáveis.

### Registro obrigatório de cada ponto público

Chave lógica estável, nome de exposição com prefixo do produto e compatibilidade de versão, tipo, unidade, função, titular, regiões e estados consumidores, alcance de herança, modo, valor de reserva ou origem da reserva, limites, nível mínimo, aliados e pares de contraste, custo e caso de prova. Definir alias de migração e janela de remoção quando necessário. Uma nova chave pública requer necessidade de modificação independente ou repetição semântica comprovada. Nunca promover uma constante apenas porque dois valores atuais coincidem.

Nomes públicos não dependem de índice de descoberta, hash variável, nome de framework nem ordem de importação. Mapas curtos internos só são admissíveis sem romper arquivos externos anteriores. O produtor declara as chaves públicas ainda lidas por modos, partes, conteúdo tardio e estados. O otimizador não renomeia nem elimina um contrato ativo só por não encontrar folha de terceiro durante o build.

### Regras de cascata, alcance e retorno

- A raiz padrão é a região do produto, não o elemento raiz do documento. Só o hospedeiro que controla o documento inteiro pode optar por aquele alcance. Não afetar irmãos, elementos externos ou outra versão. Identidade, idioma e modo seguem o escopo real de origem, inclusive se um painel for renderizado fora dele.
- No mesmo escopo e função aplicar, do menor para o maior, fundamentos internos, padrão e modo resolvidos, substituição externa habilitada, ajustes explícitos permitidos do consumidor. Predefinir a mesma ordem de camadas antes do primeiro uso em cada entrada independente. Tratar declarações externas sem camada, estilo inline concorrente e importância forçada como conflito de integração a verificar. Não recorrer a escalada de especificidade. Preservar preferências do usuário, foco perceptível e cores forçadas.
- Para uma mesma parte, consultar primeiro exceção local autorizada, depois família, função do sistema e por último a reserva tipada. Se não houver demanda local, consumir diretamente o nível aplicável. Não criar cadeias em todas as propriedades. Manter o valor aplicado perto do consumidor quando a referência pode ser substituída dentro de um descendente.
- Escopo sem identidade própria herda a escolha permitida. Ao iniciar identidade independente, restabelecer a base daquele tema e modo, inclusive para funções não substituídas. Um arquivo simples pode ser pequeno porque a base está no produto. Não depender da presença de outro tema externo. Não deixar cores de um pai externo preencherem acidentalmente uma base interna.
- A escolha local explícita de modo vence o modo herdado. Na ausência de ambos, usar preferência do ambiente e, se indisponível, a reserva clara do padrão configurado. Automático é política de escolha, não terceiro modo. Informar o esquema de cor aos controles nativos. Definir os dois modos na mesma folha externa e garantir que a troca não faça novo pedido. Ao remover apenas a folha, permanecer no modo atual da base escolhida. Remover o escopo deliberadamente restaura herança.
- Valores vazios, desconhecidos, de tipo errado ou cíclicos não são ausência. Uma reserva em referência CSS não valida o tipo do valor substituído. Validar referências e resolver os modos antes da aceitação. Registros tipados de CSS podem ser avaliados para casos específicos, mas não são catálogo global obrigatório. Verificar efeito de herança e valor inicial no mecanismo de reserva.
- O produto conserva dois padrões completos. O consumidor escolhe uma base compatível antes da aplicação de qualquer folha adicional. Identidade de terceiro não substitui ou renomeia essa base. Se a folha faltar, a base continua funcionando. Para tema pleno incompatível não aceitar uma aplicação parcial que deixe a superfície inutilizável. Validar antes da ativação e conservar a versão anterior para retorno.

## 4. O que é padronizável

### Paleta de autoria

| Conjunto | Funções mínimas a resolver nos dois modos | Relações de prova |
|---|---|---|
| Superfície | fundo de página, superfície, superfície elevada, preenchimento sutil, fundo invertido | texto, ícone, contorno e sombra sobre cada substrato permitido |
| Leitura | texto principal, secundário, invertido, link e link visitado | selecionar, ampliar e distinguir link sem depender apenas de tom |
| Ação | ação principal e secundária, conteúdo sobre ação, destaque de seleção, foco, estados sobrevoado e pressionado | normal, ativo, pressionado, selecionado, foco simultâneo, espera e desabilitado |
| Comunicação | neutro, informação, sucesso, atenção, perigo e erro de entrada | em cada intenção, separar fundo, conteúdo e contorno. Preservar texto e símbolo |
| Delimitação | linha sutil, linha estrutural, borda de controle, borda inválida, alça e anel visível | ambos os lados da linha quando combinam superfícies distintas |
| Dados e mídia | série categórica, escala sequencial, escala divergente, sem valor, sobreposição e conteúdo sobre mídia | legenda, rótulos, valores nulos, sinais, padrões e alternativa tabular |

O autor simples seleciona somente os pares que deseja alterar. O produtor mantém um mapa de partes e estados para essas funções. A base supre o restante. Para uma cor isolada proposta pelo autor, verificar o par resultante em todas as superfícies reais. Se falhar, exigir par adequado ou usar a base aprovada integralmente. Não adivinhar contraste por inversão, porcentagem fixa de clareamento ou algoritmo automático sem prova. Não gerar automaticamente as combinações de intenção por componente.

### Bordas e geometria

| Função | Onde deve viver | Quando liberar ajuste adicional |
|---|---|---|
| Espessura comum de contorno | Função de sistema do escopo. Uma dimensão relativa não negativa. | Se o produto precisa mudar o peso geral sem alterar a geometria individualmente. |
| Contorno externo de controle | Referência comum da família de campos e ações. | Distinguir superfície de entrada de cartão, mesmo se a largura inicial coincidir. |
| Borda de superfície | Referência de recipientes, painéis e cartões. | Quando distinguir superfície elevada de área de entrada. |
| Separador interno | Função própria de lista, grupo ou tabela. Não ampliar automaticamente junto com a borda exterior. | Um único dono por aresta compartilhada evita linha dupla. |
| Início, fim, acima e abaixo | Usar direções lógicas na parte responsável. | Criar ajuste por lado somente se houver propósito diferente, como marcador de navegação ativa. |
| Foco | Espessura, afastamento e cor independentes. | A ausência de borda decorativa nunca elimina foco. Conferir recorte e sobreposição nos dois fundos. |
| Erro e seleção | Alterar função de cor, símbolo ou traço sem mudar o espaço reservado. | Se mudar espessura for intencional, prever reserva do maior estado e validar geometria. |
| Alça, cursor, eixo e grade de dados | Escopo da parte operável ou da visualização. | Separar largura visível, área de interação e densidade. O desenho fino não reduz o alvo. |
| Raio | Escala de cantos para superfície, controles e grupos. | Pontas externas do grupo têm dono. Círculos, cápsulas e meios indicadores preservam forma funcional. |

Não expor espessura, tipo, cor e raio de cada lado de cada estado de cada componente na raiz. Planejar uma propriedade por decisão que se queira alterar separadamente. Não publicar ao mesmo tempo um atalho composto e suas partes com precedência indefinida. Troca de modo não muda posição, tamanho, borda ou família tipográfica por padrão. Uma exceção por acessibilidade deve ser deliberada e demonstrada no formato atingido.

### Demais famílias

| Família | Contrato de ajuste | Invariante |
|---|---|---|
| Tipografia | família disponível e reserva local, escala relativa, peso, altura de linha e espaçamento de leitura | não trocar nível de título, identidade, idioma ou legibilidade. Evitar carregamento de fonte pelo tema |
| Espaçamento | ritmo, espaços internos e externos, distância entre partes, densidade e limite de leitura | texto a 200%, alvo útil e continuidade em contêiner estreito |
| Tamanho | dimensão preferida, mínimo de interação, limite intrínseco e proporção por função | sem confundir tamanho de fonte, capacidade de campo e área de toque |
| Posição | alinhamento lógico, afastamento de painel, limites de colisão, áreas de composição no nível pleno | não alterar vínculo de propriedade, leitura, retorno de foco ou operação por teclado |
| Elevação | sombra, preenchimento, sobreposição e ordem visual permitida pelo produtor | fundo modal, disponibilidade de ações e pilha de foco não são decisões do tema |
| Movimento | duração, curva, intensidade e alternativa sem movimento | sem condicionar confirmação ao término de animação, sem iniciar reprodução ou cronômetro |
| Estados | aparência refletida do estado confirmado e sua combinação com foco, erro, espera, leitura e indisponibilidade | não mudar valor, validade, papel, exclusão mútua, eventos, dados enviados ou regras de negócio |

## 5. Aceite e limites da garantia

A padronização é viável para o conjunto de valores e regiões publicados. Uma folha CSS arbitrária ligada por um hospedeiro pode sobrepor regras. As camadas disciplinam a cascata, não isolam código de origem desconhecida. O compromisso de compatibilidade cobre pares de versão, perfis, estados e valores verificados. A simples inclusão de um arquivo não o certifica.

| Etapa | Evidência obrigatória | Recusa |
|---|---|---|
| Autoria | identidade própria, base, dois modos, compatibilidade, nível, destinos, valores e dependências permitidas | escopo global alheio, importação em cadeia, recurso remoto implícito, acesso a estrutura privada ou recurso fora do nível |
| Resolução | valores efetivos no pai, filho, vizinho e painel deslocado, ausência, falha e retirada da folha | ciclo, chave ausente, alias congelado, chave sem efeito ou divergência por ordem |
| Percepção | WCAG 2.2 AA segundo C7. Conferir 4,5 para 1 em texto regular, 3 para 1 em texto grande e elementos gráficos essenciais quando aplicável. Avaliar composição real de transparências e sobreposições | estado por cor apenas, foco não distinguível, falta de contraste ou perda de informação em cores forçadas |
| Geometria | todos os testes G5, duas direções, zoom, texto estendido, área de toque, alinhamento de bordas e sequência de leitura | deslocamento de ação, sobreposição, perda de destino, operação escondida ou divergência de ordem lógica |
| Interação | executar a mesma intenção antes, durante e depois da troca, inclusive edição, envio, progressão, foco e retorno | nova montagem, perda de dado, envio, evento ou alteração de estado pela troca |
| Distribuição | verificar três formatos aplicáveis, produto sem folha, uma folha, múltiplos escopos, cache, erro e reversão. Comparar [custos medidos](MEDICOES-TEMAS.md) com o perfil compatível anterior | regressão confirmada, dependência externa obrigatória, arquivo de terceiro dentro do produto ou envio de opcionais não escolhidos |

Cada teste deve registrar versão da base, revisão da folha externa mantida pelo consumidor, navegador, superfície, estado, condição, resultado e retorno. Falha recusa a combinação afetada. Não remendar localmente a folha externa em outro repositório nem declarar que o produto corrigirá automaticamente qualquer CSS.

## 6. Estudos de referência e decisões

Leitura comparada das fontes primárias. As decisões de arquitetura nesta tabela são do projeto. A evidência de tamanho e de comportamento está nos [ensaios separados](MEDICOES-TEMAS.md).

| Caso observado | Aplicação e limite |
|---|---|
| [Material Web](https://material-web.dev/theming/material-theming/) distingue referências, sistema e componente. [Spectrum](https://spectrum.adobe.com/page/design-tokens/) e [Fluent](https://fluent2.microsoft.design/design-tokens) dão significado contextual a valores reutilizados. | Manter a escala no material de autoria. O autor externo escolhe papéis sem procurar todas as ocorrências de uma cor. Interpor família quando há uma decisão intermediária real. |
| [Web Awesome](https://webawesome.com/docs/tokens/borders/) oferece ajuste conjunto de espessura e [grupos de controles](https://webawesome.com/docs/tokens/component-groups/). | Um ritmo de borda reduz o trabalho de autoria. Limitar multiplicação por função para não apagar separadores essenciais, o anel de foco ou a diferença entre marcas de seleção. |
| [Ant Design](https://ant.design/docs/react/customize-theme/) deriva valores de sementes e mapas. | Permitir derivação na autoria. Reprovar a saída se um par não passar em algum estado, mesmo que a semente passe. Dispensar motor de derivação e dependência de framework no consumidor. |
| [Tailwind](https://tailwindcss.com/docs/theme) seleciona por uso e [Open Props](https://open-props.style/) admite subconjuntos. | Selecionar por entrada, inclusive conteúdo tardio. A ausência do arquivo externo na árvore é esperada. Preservar as leituras públicas de todos os estados alcançáveis da seleção. |
| [daisyUI](https://daisyui.com/docs/themes/) trata escopos aninhados e preferências. [Shoelace](https://shoelace.style/getting-started/themes) mostra a aplicação por classe em regiões. | Uma região pode ter identidade e modo próprios. Exigir o ensaio com dois irmãos, filho de modo oposto e painel fora do pai. Distribuir cada identidade externa em folha própria, jamais no pacote do projeto. |
| [Zag](https://zagjs.com/guides/styling) expõe partes e sinais de estado para estilo. | Projetar pontos semânticos estáveis. Uma parte visual não passa a controlar transições. Respeitar a [ordem de leitura em Grid](https://www.w3.org/TR/css-grid-1/#order-accessibility) em toda composição plena. |

O [formato](https://www.designtokens.org/tr/2025.10/format/) e o [resolver](https://www.designtokens.org/tr/2025.10/resolver/) do Design Tokens Community Group são referências opcionais para tipos, aliases e contextos na autoria. Não exigem segundo arquivo para consumo. Uma ferramenta pode resolver os contextos antes da entrega. Validar cada combinação e rejeitar ciclos mesmo entre fontes distintas.

A resolução antes da herança e o risco de invalidade no valor computado motivam testes de substituição local conforme [CSS Variables](https://www.w3.org/TR/css-variables-1/). Confrontar [registro de propriedades](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@property), [ordem de camadas](https://www.w3.org/TR/css-cascade-5/) e [cores do ambiente](https://www.w3.org/TR/css-color-adjust-1/) no alvo real. A avaliação de [WCAG 2.2](https://www.w3.org/TR/WCAG22/) inclui uso e percepção além do contraste nominal.
