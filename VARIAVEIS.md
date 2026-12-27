# Variáveis CSS públicas · contrato de projeto 1

Especialização de [Temas §3–5](TEMAS.md), [C7.1](CONTRATOS.md) e [G6](OTIMIZACAO.md). Este é o registro canônico de nomes e valores iniciais propostos para validação. Não há folha publicada por este registro. Linha e Acervo continuam referências de projeto sujeitas a aprovação visual. Consultar [vínculos dos 180 controles](https://github.com/Appmite/componentes/blob/dev/VARIAVEIS.md), [auditoria e medições](AVALIACAO-VARIAVEIS.md) e [guia do autor](https://github.com/Appmite/docs_site/blob/dev/AUTORIA-TEMAS.md).

## 1. Identidade e autoridade

- Reservar exatamente o prefixo `--am1-` para Appmite, contrato maior 1. Após o prefixo usar função estável em inglês, letras ASCII minúsculas e segmentos separados por hífen. Apenas as séries enumeradas têm índice, estável por categoria. Grafia literal e sensível à caixa. Não incorporar fabricante, tema, modo, breakpoint, framework, posição de descoberta ou ID da ficha. O nome completo de cada linha é a chave pública. Uma chave tem um único significado, tipo, nível e proprietário em todas as saídas.
- O contrato transversal é titular dos nomes comuns. Componentes responde pelos consumidores da matriz, exceções locais e partes de composição. Layout responde apenas por suas próprias superfícies. Uma função igual com valor diferente usa escopo. Funções distintas com valor igual mantêm identidades distintas. Não expor escala bruta, duplicata abreviada, atalho composto concorrente ou variável de estado de negócio.
- A versão maior é do contrato visual, independente do pacote. Adição compatível exige reserva e declaração dos perfis. Mudança de sentido, tipo, herança ou remoção exige nova versão maior, coexistência e tabela de transição. Conservar leitura de nome substituído até o fim da versão maior suportada, documentar início e fim por release e dar prioridade ao nome atual no mesmo escopo. Proibir referências de retorno. Não há alias legado aprovado nesta edição. Verificar o mapa de cada distribuição anterior antes de declarar equivalência.
- Os dois padrões resolvem todo o conjunto alcançável. Cada terceiro escolhe uma base compatível e entrega um único arquivo CSS externo por identidade e versão com os dois modos. Não faz parte das fontes, pacote, CDN, exemplos ou seleção automática. A extensão declara diferenças, nunca exige segunda folha de terceiro. Ao usar mais de uma identidade, separar os escopos.

## 2. Alcance, precedência e herança

| Marca | Onde se estabelece | Leitura e término |
|---|---|---|
| S · sistema | Raiz de tema do produto. Inclui todas as cores. | Herança deliberada nos descendentes da mesma identidade e modo. Nova identidade ou versão repõe a base antes das diferenças. |
| F · família | Raiz de tema para o padrão comum ou raiz declarada de uma família ou instância habilitada. | Consumir apenas em papéis autorizados pela matriz. Substituição restrita à família termina na próxima fronteira independente, inclusive em filho composto de outro tipo. |
| L · local | Instância ou parte pública indicada para o ID. | Reserva aplicada no ponto de uso. Não propagar a outra instância aninhada. Nunca preencher a raiz inteira com exceções. |
| P · pleno | Grupo de regiões liberado pela ficha. Peso pode ser dado à região participante. | Só afeta composição local. Não atravessa outro grupo nem comanda comportamento. |

1. **Documento e incorporação.** Atender à raiz obrigatória de [#2](https://github.com/Appmite/RCF-transversal/issues/2) na entrada de documento, com `:root` condicionado à adesão explícita do hospedeiro. A distribuição de UI deve oferecer esse percurso. Quando a aplicação possui o documento, usá-lo para a base de página. Em incorporação, a raiz da região vinculada estabelece a mesma interface local sem adesão global. Não escrever no documento de terceiros por simples importação. Provar os dois percursos e a ausência de efeito da entrada de documento sem adesão. A distinção resolve a aplicação conjunta de G2 e G5. Não constitui aceite de #2.
2. **Escolha.** Seleção explícita da região, depois herança consentida. Sem identidade definida adotar Linha como reserva de planejamento. Modo explícito local, depois herdado, preferência do ambiente e claro. O modo automático é uma política. Mudar de modo recompõe só as cores daquela identidade, inclusive controles nativos, e não dispara pedido adicional. Um filho de modo oposto precisa resolver novamente a paleta da identidade ativa. Um filho independente não herda diferenças não declaradas do pai. Respeitar contraste, cores forçadas e redução de movimento do usuário.
3. **Cascata.** Reservar, na mesma ordem de declarações normais, as camadas `am1-foundation`, `am1-base`, `am1-theme` e `am1-consumer`. Estabelecer a ordem antes do primeiro uso em toda entrada que possa chegar primeiro. Uma única extensão ativa por fronteira. No mesmo elemento e chave vence a última camada autorizada. Declaração local válida vence herança. Não redeclarar padrões em todo descendente. Não permitir importância forçada, disputa sem camada ou desempate pela ordem de rede. Identificar conflito com estilo inline em vez de prometer precedência absoluta.
4. **Herança física e lógica.** Propriedades CSS comuns herdam pelo DOM. As marcas F, L e P são obrigações de contenção do produtor. Não cessam por nome ou por camada. Restabelecer a reserva nas fronteiras que não admitem passagem e testar duas instâncias aninhadas. Para painel deslocado restabelecer identidade, modo e exceções permitidas no destino. Sem transporte confiável, preferir painel no escopo de origem. Proibir herança acidental do hospedeiro, inclusive no retorno. Conferir estilos computados do irmão e do pai.
5. **Reservas.** A seta na tabela é uma consulta à chave indicada com o mesmo prefixo, no consumidor final, se não houver ajuste específico. Não declarar o alias já resolvido no ancestral. Exemplo de precedência entre chaves distintas para A033, primeiro largura local da grade, depois separador, por fim a dimensão do separador da base. O contorno externo é independente. Não aplicar uma camada de alias aos demais nomes literais. Omitir uma diferença mantém o valor da mesma base e modo. Ao remover a folha restaurar essa base. Remover deliberadamente a fronteira restaura a herança permitida.
6. **Falhas.** Valor vazio, tipo ou unidade indevida, chave desconhecida no espaço reservado, ciclo, parte indisponível e par de contraste insuficiente reprovam a combinação antes da promoção. A reserva de uma referência CSS não corrige valor presente de tipo errado. Proibir dependência de script para paleta ou registro global indiscriminado. Quando o consumidor ligar CSS arbitrário diretamente, a plataforma não garante validação nem reversão automática. Manter a base independente e um caminho de retirada. Sem compatibilidade de estrutura, recusar a folha plena inteira.

## 3. Simples · 47 cores de sistema

Valores em sRGB hexadecimal opaco. Somente véu e sombra aceitam canal alfa no último octeto. Os modos alteram valores das mesmas chaves. Nomear o par efetivo em cada contexto. A indicação de um papel não autoriza seletor de parte em tema simples.

| Nome CSS | Linha claro | Linha escuro | Acervo claro | Acervo escuro | Função |
|---|---|---|---|---|---|
| `--am1-page` | `#F0F4F9` | `#10182A` | `#F6F3EA` | `#13221E` | Página e região de fundo |
| `--am1-surface` | `#FFFFFF` | `#19253A` | `#FFFEF9` | `#20312C` | Campo, cartão e corpo |
| `--am1-raised` | `#FFFFFF` | `#22304A` | `#FFFFFF` | `#263832` | Painel elevado e lista flutuante |
| `--am1-subtle` | `#E7EEF8` | `#24334D` | `#EBEDE4` | `#283E35` | Reserva, faixa alternada e repouso secundário |
| `--am1-ink` | `#101F39` | `#F7FAFF` | `#1D322A` | `#FCF6E9` | Texto, ícone monocromático, cursor de edição |
| `--am1-muted` | `#42546C` | `#B8C7DF` | `#43584D` | `#C3D6CB` | Ajuda, exemplo, unidade e texto secundário |
| `--am1-inverse` | `#101F39` | `#F7FAFF` | `#1D322A` | `#FCF6E9` | Superfície invertida |
| `--am1-on-inverse` | `#FFFFFF` | `#10182A` | `#FFFEF9` | `#13221E` | Texto e seta em superfície invertida |
| `--am1-link` | `#204ABA` | `#A7C3FF` | `#135A46` | `#A4E7C2` | Destino e sublinhado |
| `--am1-visited` | `#603697` | `#D7BFFF` | `#70406C` | `#EFC3EE` | Destino visitado quando permitido |
| `--am1-action` | `#204ABA` | `#A7C3FF` | `#135A46` | `#A4E7C2` | Comando principal, marca positiva de seleção e trecho ativo |
| `--am1-on-action` | `#FFFFFF` | `#142239` | `#FFFFFF` | `#102C24` | Conteúdo sobre ação, inclusive interação |
| `--am1-hover` | `#183D9C` | `#B9D1FF` | `#104935` | `#B6F5D2` | Comando sólido sob ponteiro |
| `--am1-press` | `#142F78` | `#8EB1FA` | `#0A3D2C` | `#88D5AF` | Comando sólido em pressão transitória |
| `--am1-selected` | `#DDE7FF` | `#2F4165` | `#DBEDE3` | `#304C41` | Seleção persistente, busca atual e seleção de texto |
| `--am1-on-selected` | `#101F39` | `#F7FAFF` | `#1D322A` | `#FCF6E9` | Texto sobre seleção |
| `--am1-disabled` | `#E4E9F1` | `#253148` | `#E6E9E0` | `#2B3C34` | Fundo indisponível |
| `--am1-on-disabled` | `#42546C` | `#C5D1E4` | `#43584D` | `#C3D6CB` | Conteúdo indisponível |
| `--am1-focus` | `#163985` | `#FFD16B` | `#672150` | `#FFE49A` | Anel externo sobre o plano adjacente |
| `--am1-border` | `#42546C` | `#B8C7DF` | `#526459` | `#C3D6CB` | Contorno de controle e alça |
| `--am1-line` | `#566880` | `#ADBDD5` | `#53675A` | `#A8C7B6` | Divisória estrutural, eixo e limite indispensável |
| `--am1-hairline` | `#BAC7D9` | `#455778` | `#C0CBC1` | `#466455` | Linha decorativa dispensável |
| `--am1-neutral` | `#334660` | `#D2DDEF` | `#354D40` | `#D1E6D8` | Mensagem neutra |
| `--am1-info` | `#194694` | `#A7C3FF` | `#195276` | `#AADCF7` | Informação, operação em curso |
| `--am1-success` | `#125137` | `#94E4B6` | `#15553B` | `#A4E7C2` | Êxito e confirmação |
| `--am1-warning` | `#703B00` | `#FFCE82` | `#6A3A00` | `#FBD58C` | Atenção |
| `--am1-danger` | `#8B1930` | `#FFB5C0` | `#861F35` | `#FFBDC4` | Ação destrutiva e risco |
| `--am1-invalid` | `#A12130` | `#FFACB4` | `#992437` | `#FFB3B8` | Texto, ícone e borda de erro de entrada |
| `--am1-on-status` | `#FFFFFF` | `#10182A` | `#FFFFFF` | `#13221E` | Texto sobre intenção sólida |
| `--am1-track` | `#D3DDED` | `#344867` | `#CADDD1` | `#395548` | Trilha inativa com limite separado |
| `--am1-handle` | `#163985` | `#E6EEFF` | `#0B4734` | `#D7FCE8` | Pega e marcador sobre trilha |
| `--am1-scrim` | `#10182A99` | `#020713B3` | `#102C2499` | `#03120CB3` | Véu sobre fundo, sem texto direto |
| `--am1-media` | `#10182A` | `#10182A` | `#13221E` | `#13221E` | Placa opaca sobre imagem ou vídeo |
| `--am1-on-media` | `#FFFFFF` | `#FFFFFF` | `#FFFEF9` | `#FFFEF9` | Conteúdo na placa de mídia |
| `--am1-shadow` | `#10182A29` | `#00000066` | `#102C2429` | `#00000066` | Sombra externa decorativa |
| `--am1-series-1` | `#204ABA` | `#A7C3FF` | `#135A46` | `#A4E7C2` | Categoria 1 |
| `--am1-series-2` | `#963D08` | `#FFBA83` | `#883B15` | `#FFC39A` | Categoria 2 |
| `--am1-series-3` | `#12634F` | `#8EDEC6` | `#274A9E` | `#A6C8FF` | Categoria 3 |
| `--am1-series-4` | `#743091` | `#EBB0FF` | `#78385A` | `#F9B7DB` | Categoria 4 |
| `--am1-series-5` | `#853344` | `#FFA2BF` | `#654B08` | `#E6D394` | Categoria 5 |
| `--am1-series-6` | `#305B73` | `#81D6EE` | `#4A528F` | `#C7BCFA` | Categoria 6 |
| `--am1-low` | `#627FA2` | `#80A0CA` | `#537F70` | `#77AD92` | Menor intensidade sequencial |
| `--am1-high` | `#153678` | `#CFE2FF` | `#093A2A` | `#E1FFED` | Maior intensidade sequencial |
| `--am1-negative` | `#924207` | `#FFBA83` | `#883B15` | `#FFC39A` | Polo numérico negativo, sem juízo de valor |
| `--am1-zero` | `#50637A` | `#ADBDD5` | `#526459` | `#C3D6CB` | Referência central |
| `--am1-positive` | `#204ABA` | `#A7C3FF` | `#135A46` | `#A4E7C2` | Polo numérico positivo |
| `--am1-missing` | `#495267` | `#C4C9D6` | `#47564C` | `#D1DBD7` | Ausência com padrão próprio |

### Aplicação das cores

- Em página, superfície, painel elevado ou faixa sutil usar texto principal ou secundário, links e ícones apropriados. Texto invertido apenas sobre inverso. Ação primária usa conteúdo sobre ação em repouso, ponteiro e pressão. Ação secundária usa tinta principal em superfície ou faixa sutil, com contorno e sinais de interação próprios. Distinguir foco, pressão momentânea e escolha persistente com forma ou traço. Somente leitura mantém tinta legível. Indisponibilidade usa o par próprio. Seleção usa o par de seleção. Não misturar o texto de um par com o fundo de outro sem nova prova.
- Cada intenção admite três usos vinculados. Em aviso leve o fundo é superfície e a intenção colore texto, símbolo e acento. Em aviso sólido a intenção é o fundo com conteúdo sobre estado. Em campo inválido a intenção de erro colore borda e mensagem sem apagar o foco. Símbolo, rótulo e estado acessível preservam o significado. Em estados simultâneos manter a informação persistente. Restringir o realce transitório ao que sobrar. Uma ação destrutiva conserva sua intenção ao pressionar.
- Sobre imagens variáveis usar placa opaca e conteúdo próprio. Véu e sombra nunca garantem contraste de leitura. Manter separação de foco sobre plano verificado ou anteparo opaco adequado. A pista precisa de limite quando seu contraste não bastar. Onde alça e trecho ativo se encontram prever contorno contrastante e ensaiar a junção. Não usar linha sutil como único indicador.
- Para séries manter correspondência estável entre chave de dado, cor, padrão, legenda e tabela. Após seis categorias distinguir por forma, traço ou faceta, sem reciclagem ambígua. Baixo e alto são polos sequenciais. Negativo, zero e positivo indicam domínio divergente. Ausência exige padrão separado. Provar cada faixa intermediária, pares vizinhos, sobreposição e daltonismo. Escala não pinta fotos, conteúdo autoral, assinatura, códigos ópticos ou cores escolhidas pelo usuário.

### Adjacências proibidas nas bases

O [ensaio de contato](AVALIACAO-VARIAVEIS.md) reprova em todos os contextos a distinção apenas por cor entre foco e ação, pega e trecho ativo, trilha e superfície, ou as duas primeiras séries. No desenho padrão, reservar uma faixa opaca de `surface` entre ação e foco e entre pega e trecho ativo, usar `border` entre trilha e superfície e separar séries adjacentes com superfície e sinais distintos. Quando o fundo real mudar, provar de novo ambos os lados. A diferença de espessura não substitui contraste. Um afastamento nulo que elimine essa separação reprova. Não criar mais quatro variáveis globais para resolver essas junções.

## 4. Avançado · 66 métricas

Os dois modos usam a mesma dimensão em cada base. Aceitar apenas valores finitos da categoria autorizada e respeitar a configuração funcional explícita, áreas seguras, limites intrínsecos, contrato do controle e G5. Limites abaixo são de admissibilidade. A prova visual pode restringi-los.

| Domínio | Valores admissíveis |
|---|---|
| fonte | Lista de famílias locais com genérica final, sem iniciar pedido de fonte. |
| texto, peso, fator, letras | Tamanho em rem positivo, peso disponível de 100 a 900, entrelinha sem unidade de 1 a 2,5, espaçamento de letras em em de 0 a 0,2. Ampliar texto e preservar ajustes do usuário mesmo fora da faixa de autoria. |
| início, fim | Alinhamento lógico start, center ou end, sem inverter direção. O nome do domínio indica a reserva. |
| medida, caixa | Comprimento positivo em rem, em ou ch para medida, rem ou em para caixa. Medidas preferidas cedem ao espaço disponível e ao tamanho intrínseco. Não limitar a altura do texto ao mínimo de caixa. |
| espaço, raio | Comprimento não negativo em rem ou em. Limitar o raio pela forma e a sobreposição pela área reconhecível. |
| traço, anel | Espessura em rem ou em. Positiva para bordas essenciais e foco. Zero apenas em decoração dispensável. O afastamento deve manter visível todo o perímetro. |
| sombra | Três comprimentos em rem, desfoque não negativo, com cor externa da chave de sombra. Sem lista arbitrária de efeitos. |
| tempo, curva | Duração em ms não negativa. Zero indica alternativa estática. Curva linear, ease-in, ease-out ou ease-in-out. Preferência por movimento reduzido prevalece. |
| razão | Número positivo sem unidade, aplicado sobre a sobra depois dos mínimos, sem ordenar áreas. |

| Nome CSS | Alcance | Domínio | Linha | Acervo | Decisão |
|---|---|---|---|---|---|
| `--am1-font` | S | fonte | `system-ui, sans-serif` | `system-ui, sans-serif` | Texto comum |
| `--am1-heading-font` | S | fonte | `system-ui, sans-serif` | `Georgia, serif` | Título e destaque editorial |
| `--am1-mono` | F | fonte | `ui-monospace, monospace` | `ui-monospace, monospace` | Código e texto estruturado |
| `--am1-size` | S | texto | `1rem` | `1rem` | Corpo e valores editáveis |
| `--am1-small` | S | texto | `0.875rem` | `0.9375rem` | Ajuda, unidades e metadados |
| `--am1-title` | S | texto | `1.375rem` | `1.5rem` | Título local |
| `--am1-number` | F | texto | `1.625rem` | `1.75rem` | Número em destaque |
| `--am1-weight` | S | peso | `400` | `400` | Peso do corpo |
| `--am1-strong` | S | peso | `600` | `700` | Ênfase |
| `--am1-leading` | S | fator | `1.5` | `1.6` | Entrelinha comum |
| `--am1-tracking` | S | letras | `0em` | `0.01em` | Espaço entre caracteres |
| `--am1-align` | F | início | `start` | `start` | Alinhamento de leitura |
| `--am1-numeric-align` | F | fim | `end` | `end` | Alinhamento numérico |
| `--am1-measure` | S | medida | `64ch` | `60ch` | Limite de leitura |
| `--am1-gap` | S | espaço | `0.5rem` | `0.625rem` | Intervalo entre partes |
| `--am1-pad` | S | espaço | `0.75rem` | `1rem` | Respiro interno |
| `--am1-stack` | S | espaço | `1rem` | `1.25rem` | Ritmo entre blocos ou grupos |
| `--am1-indent` | F | espaço | `1rem` | `1.25rem` | Recuo por nível |
| `--am1-offset` | F | espaço | `0.5rem` | `0.75rem` | Distância à âncora ou à margem já segura |
| `--am1-edge` | S | traço | `0.125rem` | `0.125rem` | Contorno comum |
| `--am1-control-edge` | F | traço | `→ edge` | `→ edge` | Contorno de campo e ação |
| `--am1-panel-edge` | F | traço | `→ edge` | `→ edge` | Borda de superfície e moldura |
| `--am1-divider` | F | traço | `0.0625rem` | `0.0625rem` | Separador interno |
| `--am1-accent` | F | traço | `0.1875rem` | `0.25rem` | Marca ativa ou barra lateral |
| `--am1-stroke` | F | traço | `0.125rem` | `0.125rem` | Traço escalável de símbolo ou guia |
| `--am1-underline` | F | traço | `0.075em` | `0.1em` | Sublinhado |
| `--am1-underline-offset` | F | espaço | `0.15em` | `0.2em` | Afastamento do sublinhado |
| `--am1-focus-width` | S | anel | `0.1875rem` | `0.1875rem` | Espessura de foco |
| `--am1-focus-offset` | S | espaço | `0.1875rem` | `0.25rem` | Afastamento de foco |
| `--am1-radius` | F | raio | `0.3125rem` | `1rem` | Canto de controle |
| `--am1-panel-radius` | F | raio | `0.5rem` | `1.25rem` | Canto de superfície |
| `--am1-control` | F | caixa | `2.75rem` | `3rem` | Altura útil mínima de controle |
| `--am1-row` | F | caixa | `2.5rem` | `2.75rem` | Altura preferida de linha de coleção |
| `--am1-icon` | F | caixa | `1.25rem` | `1.375rem` | Caixa de ícone |
| `--am1-mark` | F | caixa | `1rem` | `1.125rem` | Marca, ponto ou indicador |
| `--am1-thumb` | F | caixa | `1.25rem` | `1.5rem` | Diâmetro visual da alça |
| `--am1-rail` | F | caixa | `0.375rem` | `0.5rem` | Espessura de pista |
| `--am1-ring` | F | caixa | `2rem` | `2.25rem` | Caixa circular ou de espera |
| `--am1-cell` | F | caixa | `2.5rem` | `2.75rem` | Célula ou tecla |
| `--am1-field` | F | medida | `20rem` | `22rem` | Largura preferida de entrada |
| `--am1-label` | F | medida | `12ch` | `14ch` | Reserva de rótulo ou termo |
| `--am1-addon` | F | medida | `2.75rem` | `3rem` | Reserva de anexo ou comando |
| `--am1-digit` | F | medida | `1.25ch` | `1.35ch` | Reserva por dígito, fora de literal |
| `--am1-message` | F | caixa | `1.5rem` | `1.75rem` | Reserva mínima de mensagem |
| `--am1-panel` | F | medida | `24rem` | `26rem` | Limite preferido de painel |
| `--am1-tile` | F | medida | `14rem` | `16rem` | Largura preferida de cartão |
| `--am1-media-size` | F | medida | `36rem` | `40rem` | Limite visual de mídia |
| `--am1-preview` | F | caixa | `4rem` | `4.5rem` | Miniatura |
| `--am1-avatar` | F | caixa | `2.5rem` | `2.75rem` | Retrato |
| `--am1-plane` | F | caixa | `12rem` | `14rem` | Caixa de área de edição ou mostrador |
| `--am1-lift` | F | sombra | `0 0.25rem 1rem` | `0 0.5rem 1.5rem` | Deslocamento horizontal, vertical e desfoque |
| `--am1-duration` | F | tempo | `160ms` | `200ms` | Efeito transitório decorativo |
| `--am1-cycle` | F | tempo | `1200ms` | `1500ms` | Ciclo de espera decorativo |
| `--am1-easing` | F | curva | `ease-out` | `ease-in-out` | Interpolação visual autorizada |
| `--am1-stamp-size` | L | caixa | `4rem` | `4.5rem` | A052 dimensão visual da marca |
| `--am1-switch-length` | L | caixa | `2.75rem` | `3rem` | E028 comprimento da pista |
| `--am1-switch-height` | L | caixa | `1.75rem` | `2rem` | E028 altura da pista |
| `--am1-skeleton-line` | L | caixa | `1rem` | `1rem` | E040 linha da reserva |
| `--am1-fade` | L | caixa | `2rem` | `2.5rem` | B053 extensão de transição |
| `--am1-overlap` | L | espaço | `0.5rem` | `0.625rem` | B067 magnitude da sobreposição |
| `--am1-day-unit` | L | caixa | `3rem` | `3.5rem` | A031 altura por hora exibida |
| `--am1-grid-width` | L | traço | `→ divider` | `→ divider` | A033 espessura interna da grade |
| `--am1-axis-width` | F | traço | `0.125rem` | `0.125rem` | Eixo de gráfico ou linha do tempo |
| `--am1-plot-width` | L | traço | `0.15625rem` | `0.1875rem` | A054 série contínua |
| `--am1-plot-grid` | L | traço | `0.0625rem` | `0.0625rem` | A053 grade auxiliar |
| `--am1-chart-size` | L | medida | `10rem` | `11rem` | A054 largura preferida do minigráfico |

## 5. Pleno · duas proporções de composição

| Nome CSS | Alcance | Domínio | Linha | Acervo | Decisão |
|---|---|---|---|---|---|
| `--am1-region-min` | P | medida | `16rem` | `18rem` | Base intrínseca preferida por região flexível |
| `--am1-region-weight` | P | razão | `1` | `1` | Participação no espaço livre entre regiões |

Somar as permissões anteriores. O valor mínimo é uma preferência de encaixe para decidir quando acomodar as regiões em mais faixas, jamais piso rígido que force rolagem. Peso distribui apenas espaço livre. A reserva comum é fluxo estável na ordem de origem, peso igual em partes equivalentes e distribuição intrínseca de rótulos, ícones e comandos. Só aplicar divisão onde a ficha permitir. Se não couber, usar a disposição estreita prevista. Proporção funcional da mídia, posição de alça e dimensão definida pelo usuário prevalecem.

Não serializar uma árvore de layout, seletor, limiar de consulta, HTML ou texto gerado em propriedade pública. Mudança de malha ou áreas exige regras de composição do nível pleno e partes públicas compatíveis com a versão. As duas variáveis ajudam a dimensionar essas regiões. Não substituem o contrato de estrutura. Uma folha plena não habilita novos encaixes nos 27 itens limitados a métricas nem decoração nos três itens de acesso.

## 6. Contrato de distribuição

| Perfil | Seleção e prova exigidas |
|---|---|
| HTML e CSS puros | Fechar leituras por função comprovada em G3. Preservar controles nativos, dois padrões, troca sem script e estados alcançáveis. Excluir item incompatível, declarar perda da parcela parcial, não classificar sem prova. |
| CSS com JS nativo | Mesmos nomes, reservas e modos. Acrescentar ao cálculo estados tardios, portais e variantes efetivamente fornecidas pelo adaptador, sem duplicar o conjunto básico. |
| Fonte SCSS e TSX | Manter tipos e valores de autoria únicos. Resolver constantes privadas na geração. Não congelar no Sass uma escolha pública substituível pelo consumidor. |
| lib e adapters | Item isolado e fechamento dos seus filhos efetivos. Não incluir todo o catálogo por uma referência de família. Adaptador não cria cópia de paleta ou registro no carregamento. |
| www, bundle, offline | Unir apenas entradas escolhidas. Preservar perfis autônomos, acesso aos dois padrões, operação sem contatos externos exigidos e compatibilidade anterior. Nunca concatenar tema de terceiro, mesmo no modo offline. |

Partir das leituras públicas de todas as partes, variantes e estados alcançáveis. Acrescentar reservas transitivas, sinais nativos, foco e partes compostas realmente incluídas. Deduplicar por versão, função, condição, escopo, origem e ordem de cascata equivalentes. Emitir diferenças por base e modo apenas onde há mudança efetiva, incluindo valores para isolar filhos. Não multiplicar métricas pelos modos. Não materializar aliases vazios. Não reduzir nomes públicos, inferir ausência pela falta da folha externa ou copiar todas as chaves a cada instância.

O produtor deve publicar por release o recorte comprovado, modos, regiões, partes, casos de ausência, estados, diferenças e versão de estrutura. Registrar se a propriedade foi prevista, declarada, lida e teve efeito. Conferir os três formatos, os cinco perfis aplicáveis e instalação real. A medição deve incluir custo de leitura e sobrescrita e o retorno após falha. Aplicar [G6](OTIMIZACAO.md) por cenário. Nenhuma redução de bytes compensa perda de compatibilidade.

## 7. Conformidade da origem à retirada

Complemento normativo após o [estudo de casos](ESTUDO-09.md). Usar o mesmo registro nas etapas de autoria, geração, instalação e validação. O contrato de entrega pode estar na documentação da versão. Não exige manifesto, ferramenta, registro global ou chamada adicional em tempo de uso.

| Fronteira | Invariante | Recusa e retorno |
|---|---|---|
| Origem | Para cada nome, conservar função, tipo, unidade, unidade de escopo, versão, nível mínimo e diferenças legítimas das duas bases. Repetir a função em outro modo não cria nova chave. | Dois significados para o mesmo nome ou dois nomes que convergem por normalização interrompem a promoção antes de sobrescrever. Preservar a última tabela válida. |
| Geração | Mudar a ordem de arquivos, inserir chave anterior, remover opcional ou dividir entradas não altera significado das demais. Registrar dependências inclusive referências de reserva. | Rejeitar colisão, falta de leitura atingível, referência filtrada, mudança de nome público ou folha externa incorporada. Conferir insumo e resultado antes e depois de minificar. |
| Seleção | Caracterizar separadamente variante alcançável, parte opcional ausente e recurso sem suporte. Cada chave anunciada deve produzir efeito no caso autorizado, em cada modo. | Uma declaração presente sem leitor não prova suporte. Uma ausência literal é válida se a reserva especificada cumprir a mesma decisão e a substituição ainda funcionar. Não emitir a tabela inteira para disfarçar a lacuna. |
| Instalação | Testar base isolada, outra versão ao lado, identidade independente interna, filho de modo oposto e painel com mesmo contexto. Validar nos dois sentidos de carga, inclusive extensão anterior à base. | Uma nova folha não pode roubar uma região vizinha. Se faltar contexto na realocação, manter painel na origem ou recusar essa combinação. |
| Mudança | Mesmo valor semântico e operação em curso antes, durante e depois de alterar o tema. Inspecionar nome, valor final, origem vencedora, geometria, leitura assistiva e irmãos. | Se o ajuste interrompe edição, altera envio, some em outro idioma ou perde a distinção de estado, reprovar o par. Remover a extensão restaura a base no modo atual. |
| Migração | Identificar versão produtora, versão de contrato e revisão de estrutura independentemente. Verificar folha antiga com base suportada, base nova sem extensão e retorno à combinação antiga. | Sem prova de coexistência não misturar mecanismos no mesmo escopo. Recuar à combinação anterior inteira. Não corrigir a folha de terceiro no distribuidor. |

### Como resolver colisões

- Duas bases ou extensões que reivindiquem simultaneamente a mesma identidade independente na mesma fronteira são configuração ambígua. Rejeitar a seleção concorrente e conservar a decisão anterior. Em primeira carga sem decisão válida usar a base interna de reserva do perfil. Uma preferência do ambiente não ativa extensão por conta própria.
- Distinguir propriedade omitida de valor inválido. Se a origem não é inspecionável, não declarar validação automática. No uso direto sem script o autor e o consumidor comprovam conformidade antes da ativação e preservam a alternativa de retirada. Falha de rede sem aplicação mantém a base. Uma folha parcialmente interpretada pode degradar a experiência e não equivale à ausência de arquivo.
- Uma mesma chave pública pode ter valores distintos por escopo sem mudar de finalidade. Ao migrar entre versões maiores, separar leitores e fronteiras. Um adaptador só traduz nomes com correspondência semântica comprovada e dirigida do legado para o atual. Não materializar dois sentidos de referência, nem oferecer aliases deduzidos de ordem numérica.
- Condições de modo, estado, preferência e tamanho não são novas identidades. Materializar a mesma intenção sem exigir que o autor replique o mapa em todos os seletores. Mudança de estrutura que invalide as partes de um tema pleno exige compatibilidade específica dessa estrutura. Não bloquear paleta independente íntegra em outro escopo.

### Provas de legibilidade

Além dos [contatos já reprovados](AVALIACAO-VARIAVEIS.md), verificar trilha curta e longa, extremos coincidentes, foco e erro juntos, controles sobre fundos elevados, retângulo de foco recortado, séries mistas sobrepostas, conteúdo com imagem e paleta sugerida. Verificar contraste em cada lado relevante, incluindo o plano externo da separação e o estado sem cor. Se a separação sumir ou o significado se perder, não aprovar a combinação. Permitir a adaptação às cores forçadas do usuário. Não restaurar a paleta autoral sobre a preferência de acesso. Conservar texto, forma, leitura, ação e indicação de foco mesmo quando sombra, gradiente ou ilustração desaparecerem.
