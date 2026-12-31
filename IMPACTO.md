# Registro de impacto · ciclo FT-041

**Revisão vigente** — [11 issues, oito critérios assinalados, evidências por titular e condições de retorno](CICLO-03.md).

Base de 26/12/2026. Escopo desta etapa limitado à organização, pesquisa, contratos e migração conservadora. As 15 issues estavam abertas no levantamento inicial. Consultar o [balanço posterior e os quatro encerramentos](CICLO-02.md). A tabela transfere a responsabilidade pelo trabalho, preserva a discussão e os critérios no endereço original. Os identificadores FT remetem à [memória canônica](https://github.com/Appmite/Appmite/blob/dev/.agents/continue.ia). Não renumerar o histórico.

| Origem | Objeto | Titular ou vínculo | Evidência ainda necessária |
|---|---|---|---|
| [RCF-transversal #7](https://github.com/Appmite/RCF-transversal/issues/7) | Hierarquia e sincronização | G1, G8 · seis especializações | Conferir revisões e conflitos a cada mudança |
| [RCF-transversal #6](https://github.com/Appmite/RCF-transversal/issues/6) | Formatos | G3 · produtores, docs_site, cdn | Ensaiar HTML puro e documentar limitações por item |
| [RCF-transversal #5](https://github.com/Appmite/RCF-transversal/issues/5) | Otimização | G6 · FT-003/026/028/030/033/036 | Comparar fonte e saídas contra as duas bases |
| [Appmite #7](https://github.com/Appmite/Appmite/issues/7) | Variantes | Appmite · FT-004/032/038 | Ampliar casos, validar composições além das figuras |
| [Appmite #6](https://github.com/Appmite/Appmite/issues/6) | ButtonX e MenuX | componentes · FT-016/020/027, Appmite FT-014 | Paridade antes da retirada dos caminhos antigos |
| [Appmite #5](https://github.com/Appmite/Appmite/issues/5) | Modelos | Appmite · FT-013/014 e TODO.ia.md | Testar aninhamento no navegador e painéis avançados |
| [RCF-transversal #4](https://github.com/Appmite/RCF-transversal/issues/4) | Contratos | G4 · componentes e consumidores | Cobrir matriz, formulários, idiomas e versões |
| [RCF-transversal #3](https://github.com/Appmite/RCF-transversal/issues/3) | Adaptação | G5 · FT-015/032 | Testar contêiner, zoom e dispositivos |
| [RCF-transversal #2](https://github.com/Appmite/RCF-transversal/issues/2) | Temas | G5 · FT-004/015/032 | Duas identidades × dois modos e protótipos individuais |
| [RCF-transversal #1](https://github.com/Appmite/RCF-transversal/issues/1) | Pesquisa | G7 · todas as frentes | Completar inventário livre/Pro e reavaliar em cada ciclo |
| [Appmite #4](https://github.com/Appmite/Appmite/issues/4) | Cisão | G1–G8 · sete repositórios, FT-041 | Provar autonomia, concluir corte e distribuição |
| [Appmite #3](https://github.com/Appmite/Appmite/issues/3) | UX multiplataforma | G5 · FT-004/032/035 | Aprovação formal e homologação por alvo |
| [boothtml #1](https://github.com/Appmite/boothtml/issues/1) | App Shell | boothtml · B1–B5 | Testar conectores, ordem, falhas e transferência |
| [Appmite #2](https://github.com/Appmite/Appmite/issues/2) | Diretrizes UX | G5 · FT-004/032/038 | Organizar protótipo acessível e ajuda contextual |
| [Appmite #1](https://github.com/Appmite/Appmite/issues/1) | Composição | Appmite · FT-002/013/014 | Comparar configurações, omissões e contratos de extensão |

## Revisão de alcance G1

| Repositório e base Git | Efeito e limite |
|---|---|
| RCF-transversal · f5f0ca6 | Recebe a parte comum de Appmite. Não adquire produto executável. |
| [Appmite](https://github.com/Appmite/Appmite/blob/dev/RCF.md) · 833d3ed + 9707089 | Layout e hierarquia. Preserva consumo local legado enquanto há ciclo de imports. |
| [componentes](https://github.com/Appmite/componentes/blob/dev/RCF.md) · 916856c | Recebe contratos e fontes dos dois controles. Sem aquisição do layout. |
| [boothtml](https://github.com/Appmite/boothtml/blob/dev/RCF.md) · fd33eca | Coordena prontidão. Não adquire roteador, UI ou controle do pai. |
| [site](https://github.com/Appmite/site/blob/dev/RCF.md) · 80ff8b2 | Apresentação institucional. Não publica pacote ou especificação. |
| [docs_site](https://github.com/Appmite/docs_site/blob/dev/RCF.md) · f02cad4 | Consolida instruções e provas por versão. Não redefine APIs. |
| [cdn](https://github.com/Appmite/cdn/blob/dev/RCF.md) · eb08906 | Distribuição estática. Não incorpora documentação navegável, fonte ou build. |

Todos recebem G1. G2–G7 incidem sobre a superfície produzida ou distribuída. A identidade de um controle chega ao layout por contrato visual, aos canais por versão e ao orquestrador apenas se mudar a prontidão declarada. Uma troca editorial do site não altera o núcleo. Alteração de formato atinge produtor, portal e canal, e exige rever URLs no site e carregamento no consumidor. Registrar nesses casos até a conclusão de ausência de impacto.

### Dependências preservadas

- FT-001/005/007/008 concluídas são antecedentes. FT-009 permanece em andamento. O encerramento da [proposta externa](https://github.com/Axiotrel/governance/issues/2) não comprova atualização do consumidor. O verificador local ainda acusa o cabeçalho de archive.js.
- FT-010/011/012/024/026 mantêm a ordem de preparação, submódulo, configuração, pacote e validação. FT-002/013/014/015/016 e FT-017 a 023 distinguem estrutura, controles, tema e integrações. A extração não antecipa entrega de adaptadores.
- FT-003/006/025/027/028/030/032/033/036/037 continuam responsáveis por build, matriz, testes, distribuição e licenças. FT-004/035/038/039/040 mantêm demo, publicação, documentação, release e aceite. O trabalho dos canais é vinculado por referência aos critérios dessas FTs.
- [TODO hierárquico](https://github.com/Appmite/Appmite/blob/dev/TODO.ia.md) permanece integral na origem. A árvore de autoridade pertence ao layout. A preparação inicial pertence a boothtml. Nenhum dos dois se torna obrigatório para o outro.
- Os termos AppmiteUI e ORQEN identificam marca e proposta de evolução, respectivamente. Os repositórios ativos pertencem a Appmite. Nenhuma troca automática de domínio, nome de pacote, rota pública ou identidade de release decorre da cisão.

Para repetir a revisão, registrar origem e destino por commit, deltas de G1–G8 e de cada RCF, consumidores atingidos ou excluídos com razão, provas, riscos, alternativa de retorno e estado. Não promover um conjunto incompleto.

## Revisões examinadas e evidências

| Titular | Revisão do ciclo | Verificação |
|---|---|---|
| RCF-transversal | [0e732be](https://github.com/Appmite/RCF-transversal/commit/0e732be) | O anexo conserva o texto desde o antigo §15 até o fim da nota 1, comparado após normalização de fim de linha. |
| Appmite | [7474be8](https://github.com/Appmite/Appmite/commit/7474be8), [0cd348e](https://github.com/Appmite/Appmite/commit/0cd348e), [fc1f259](https://github.com/Appmite/Appmite/commit/fc1f259) | União dos históricos, especialização e [estudo com seis composições](https://github.com/Appmite/Appmite/blob/fc1f259/docs/estudo-composicao.md). TODO preservado e 37 FTs de origem mantidas, inclusive as quatro já concluídas. |
| componentes | [50450b8](https://github.com/Appmite/componentes/commit/50450b8), [df43861](https://github.com/Appmite/componentes/commit/df43861) | [Identidade dos blobs e custo CSS](https://github.com/Appmite/componentes/blob/df43861/ESTUDO.md). MenuX minificado idêntico. A resolução Sass de ButtonX falha nas duas árvores. |
| boothtml | [e1c9c3b](https://github.com/Appmite/boothtml/commit/e1c9c3b) | [Ensaio com transferências simuladas](https://github.com/Appmite/boothtml/blob/e1c9c3b/ESTUDO.md). Paralelismo e falhas impedem afirmar prontidão. O commit exclui o trabalho local anterior. |
| site | [6c0a6d6](https://github.com/Appmite/site/commit/6c0a6d6) | Escopo institucional e rotas de entrada. Publicação pendente. |
| docs_site | [2ad16b9](https://github.com/Appmite/docs_site/commit/2ad16b9) | Regras de rastreabilidade por versão e compatibilidade nos exemplos. Portal pendente. |
| cdn | [caa9313](https://github.com/Appmite/cdn/commit/caa9313) | Fronteira da distribuição estática. Artefatos e hospedagem pendentes. |

O RCF e a extensão operacional de cada titular remetem ao global. A especialização não altera as versões publicadas. As branches dev representam a integração deste ciclo. O retorno funcional continua disponível pelos caminhos originais. O corte exige eliminar o ciclo de dependências sem remover capacidades e verificar a migração em consumidores limpos.

### Limitações na primeira coleta

As conclusões abaixo registram o ponto de partida. A [segunda coleta](PESQUISA.md) inclui a inspeção dos pacotes, inclusive Material Web e Fluent, e o [inventário](INVENTARIO.md) delimita as capacidades Pro observáveis.

O estudo distingue estrutura, controle, comportamento e distribuição. [Shoelace](https://shoelace.style/components/dropdown) e [Web Awesome](https://webawesome.com/docs/components/dropdown/) entram no inventário de painéis. Ainda falta comparar suas versões e o comportamento real no mesmo cenário. A consulta a [Tailwind Plus](https://tailwindcss.com/plus/ui-blocks/application-ui/application-shells/sidebar) encontrou autenticação, [Material 3](https://m3.material.io/components/navigation-drawer/overview) exigiu execução de JavaScript e a página consultada de Fluent ficou indisponível. Esses acessos não comprovam ausência de recursos. O inventário de recursos Pro, as cópias locais autorizadas e a cobertura visual completa permanecem abertos.

A instalação ou atualização da governança de [Axiotrel](https://github.com/Axiotrel/governance) permanece separada desta migração documental. O fluxo gerenciado altera automações e manifestos e precisa preservar as extensões e o estado anterior. Nenhum arquivo local de extensão substitui essa instalação.

## Revisão conjunta 04

| Titular e base dev | Impacto após confronto com G1–G8 e contratos locais |
|---|---|
| RCF-transversal be2ab0f | C1 recebe o §11 do layout. C5 separa erro de dado e falha de operação. C7 separa chave pública e identificador gerado. Manter os oito grupos. |
| Appmite 31f1ea8 | Referenciar C1, distinguir direção, agrupamento e autoria de tema. Desenhos de composição continuam no layout. Quatro recortes de formulário transferidos com prova de identidade. |
| componentes 244eb2b | Controle e painel têm autoridades distintas. Receber common, cadeia de reprodução e desenhos em 0aed677. A cadeia antiga não atende C7. |
| boothtml 131e97d | B6 distingue falha da etapa e mensagem do hospedeiro. 674 caminhos classificados em a9f0855, sem transpor assets legados ao canal. |
| docs_site 40b2ac0 | Explicar caminho mínimo, acionamento, retomada e limites do exemplo. Não manter segunda cópia do protótipo. |
| site 0e53560 | Separar consulta de projeto, ensaio e obtenção de versão apta. Não centralizar o manual nem simular instalação. |
| cdn 847b547 | Verificar folhas simultâneas e origem dos assets. Não incorporar tema de documento, material de autoria nem coleta de erros do produto. |

Em Appmite, 0a5d123 concluiu a transferência dos recortes e 9769ab2 revisou os nomes dos links de conjunto. O corte da fachada antiga, a alteração do gerador de temas, a mudança de URLs e a publicação continuam impedidos pelas provas de autonomia e aceitação ainda ausentes.

A [análise conjunta e os estudos de caso](CICLO-04.md) documentam as onze decisões. Após o contrato global e656a1e, Appmite 9283cfe especializa composição e diagnóstico. Componentes 685714c e 9e88805 separam responsabilidade de campo e formulário e estabelecem o catálogo. Site 6030b77 e 68d5e1e, docs_site 6a90ce7 e d59ffb8, cdn 16079d3 e 683bd6f diferenciam prioridade de uso, versão, exemplo e entrega seletiva. O Boothtml permanece alheio à taxonomia de produto. B6 continua a autorizar apenas recursos explicitamente contratados, independentemente da categoria de um controle.

## Revisão 05 · requisitos dos 180 controles

A demanda amplia a profundidade dos 180 IDs existentes. Origem em [pesquisa contínua](https://github.com/Appmite/RCF-transversal/issues/1), [quatro contextos](https://github.com/Appmite/RCF-transversal/issues/2), [responsividade](https://github.com/Appmite/RCF-transversal/issues/3), [formatos](https://github.com/Appmite/RCF-transversal/issues/6) e [titularidade](https://github.com/Appmite/Appmite/issues/6). A classificação comercial de uma referência não cria restrição de acesso no projeto.

| Base de leitura dev | Aplicação de G1 |
|---|---|
| RCF-transversal d6dc743 | G3–G7 e C1–C8 já cobrem os contratos comuns. Registrar a coleta adicional e vincular os resultados ao inventário. |
| componentes 9e88805 | C1.1 recebe requisitos, diferenças entre fornecedores, riscos e casos de aceite por ID. Preservar as categorias, os aliases e as provas do legado. |
| Appmite e654e67 | §§2, 16 e 17 regem as regiões e o agrupamento. Não transferir estados dos controles ao layout. Usar as mesmas referências E001 e E003. |
| boothtml a9f0855 | B6 coordena recursos e prontidão. Não assumir filtragem, envio, reprodução ou recuperação de dados dos componentes. |
| docs_site d59ffb8 | D4.3 já requer referência por ID, disponibilidade e formato. Vincular a ficha e sua evidência, sem duplicá-la. |
| site 68d5e1e | S4.3 distingue quantidade planejada de publicada. Nenhuma ficha habilita anúncio de entrega. |
| cdn 683bd6f | A4.3 não permite converter um requisito ou variante em artefato oferecido. Nenhum novo recurso de entrega. |

Não há alteração de API instalada, build, fonte de execução, publicação, protótipo ou pacote de distribuição. O escopo adicional é do titular dos controles. A comparação serve de requisito de comportamento independente. Não importar implementação, marca, licença ou limitação comercial da referência.

**Resultado verificado em 27/12/2026 UTC** — a coleta 58441c0 e componentes 5405c3a sustentam as fichas essenciais 8e0ecdd, básicas 2962535 e avançadas 2582e10. Componentes a4b45f0 vincula o catálogo aos comparativos e aos doze relatos. A revisão 0ff0586 acrescenta casos extraídos de três notas de versão. Docs_site 0ee2b0e vincula documentação e versão às evidências. Não há alteração de contrato de execução nos outros consumidores.

Na [reconciliação](https://github.com/Appmite/componentes/blob/dev/especificacoes/evidencias/README.md), as 180 fichas cobrem 1.005 vínculos de entrada em 807 combinações de fonte e ID. Conferir as 25.019 linhas pelos intervalos de origem e a preservação dos nomes, usos e testes do catálogo anterior. A quantidade inclui repetições, detalhes de partes e referência histórica. Não equivale a funcionalidades independentes. Verificação documental não fecha G3–G7. Permanecem pendentes testes de interação, custo, diferenças de versão e APIs não públicas, além da aprovação dos desenhos de conjunto antes da fase individual.

## Revisão 06 · contratos comuns e portabilidade visual

Revisão de [pesquisa](https://github.com/Appmite/RCF-transversal/issues/1), [temas](https://github.com/Appmite/RCF-transversal/issues/2), [adaptação](https://github.com/Appmite/RCF-transversal/issues/3), [formatos](https://github.com/Appmite/RCF-transversal/issues/6) e do requisito contínuo de [otimização](https://github.com/Appmite/RCF-transversal/issues/5). A consulta aos sete contratos distingue responsabilidade pela semântica, pela apresentação e pela seleção de arquivos.

| Base dev | Titularidade e decisão de impacto |
|---|---|
| RCF-transversal a4bebab | G2–G6, C1, C2, C6, C7.1 e C8. Especificar e avaliar a fronteira comum de tema, escopo, modos e otimização. |
| componentes 0ff0586 | C1.1 e C5. Identificar famílias aplicáveis e limites de reutilização nos 180 IDs. Preservar exceções por tipo, interação e parte. |
| Appmite e654e67 | §§2, 5, 6 e 17. Delimitar a liberdade estrutural do tema nas regiões existentes e a precedência da FT-015, dependente da FT-013. |
| docs_site 0ee2b0e | D4.3 e D4.4. Organizar percurso de autoria, inspeção e validação por terceiros sem duplicar os dicionários. |
| cdn 683bd6f | A2 e A4. Provar seleção por modo, tema e composição com integridade das dependências e cache. |
| site 68d5e1e | S4 distingue o que está previsto do que foi liberado. Exibir nível de personalização independente da categoria de uso e da disponibilidade. |
| boothtml a9f0855 | B2 e B6. Aplicar as regras de prontidão à folha mínima e ao complemento de tema. Consumidor conserva escolha e preferência. |

Não substituir o §15 histórico, nem instalar gerador, tema, pacote, registro global ou folha no produto. Uma coincidência lexical não unifica valores ou permite remover variantes. A decisão sobre emissão de cada artefato permanece sujeita a G6.

### Resultado documental da revisão 06

| Titular e revisão | Evidência e encaminhamento |
|---|---|
| RCF-transversal 4d48729 e 25a61a2 | [Norma e pesquisa](TEMAS.md) e [ensaio de custos](MEDICOES-TEMAS.md). Dois padrões com dois modos. Cada tema adicional permanece em arquivo externo próprio. |
| componentes a26c643 | [Contratos](https://github.com/Appmite/componentes/blob/dev/REUTILIZACAO.md) e [matriz](https://github.com/Appmite/componentes/blob/dev/MATRIZ-REUSO.md). Conferidos 180 IDs, nomes, destinos, 18 comportamentos, 13 famílias e contagens. Dezenove itens sem núcleo comportamental adicional previsto. Preservados os 1.005 vínculos e 25.019 observações. |
| Appmite a0e08b6 | [§5.3 e §17](https://github.com/Appmite/Appmite/blob/dev/RCF.md). Regiões de composição e limites de FT-013/015. Corrigida a duplicidade de numeração em §17.1. Verificação de RCF passou. Verificação geral ainda bloqueada pelo cabeçalho de archive.js em FT-009. |
| docs_site 7a2c422 | [Guia do autor](https://github.com/Appmite/docs_site/blob/dev/AUTORIA-TEMAS.md). Dezesseis comparações de cor nos desenhos e dois contraexemplos. |
| site 90a1c58 | [S4.4](https://github.com/Appmite/site/blob/dev/RCF.md) separa oferta, uso e nível de personalização. |
| cdn 149e5cb | [A4.4](https://github.com/Appmite/cdn/blob/dev/RCF.md) mantém as folhas de terceiros fora da publicação. |
| boothtml bfa1e22 | [B6.3](https://github.com/Appmite/boothtml/blob/dev/RCF.md) distingue disponibilidade da base e ativação externa opcional. |

Concluir a especificação comum não implica implementar ou aprovar os controles. O ensaio de seletores sintéticos orienta a escolha de granularidade. Não substitui as provas G3–G6 por artefato. Continuam pendentes a confirmação dos desenhos, a prova de equivalência, o custo no alvo real e a compatibilidade por versão. Nenhuma folha adicional, código de produto ou pacote foi incorporado.

## Revisão 07 · personalização por parte e componente

Especialização de [G5](RCF.md), [temas §2–5](TEMAS.md) e [pesquisa por controles](https://github.com/Appmite/componentes/blob/dev/especificacoes/README.md) para [temas #2](https://github.com/Appmite/RCF-transversal/issues/2), [adaptação #3](https://github.com/Appmite/RCF-transversal/issues/3) e [otimização #5](https://github.com/Appmite/RCF-transversal/issues/5). A família visual identifica reuso possível, mas não determina quais partes de cada ID admitem ajuste. Fechar essa lacuna no titular, sem ampliar os poderes de uma folha por ser interna ou pela categoria de uso do item.

| Base dev | Decisão e fronteira após revisão |
|---|---|
| RCF-transversal 0d8547e | Registrar impacto e retorno. Permanecem G3–G7, as camadas, os dois padrões, os dois modos e a distribuição externa. |
| componentes a26c643 | Especializar C1.1 com as permissões cumulativas, partes protegidas e casos de prova por ficha. Controlar exposição por perfil e versão sem criar variáveis por ID. |
| docs_site 7a2c422 | Em D4.5 conduzir o autor à decisão por ficha, inclusive em composição e sem ajuste adicional. |
| Appmite a0e08b6 | §5.3 e §17.2 continuam regendo a malha hospedeira. Nenhuma autorização sobre controles internos decorre de uma área de layout. Sem novo contrato local. |
| site 90a1c58 | S4.4 já separa planejamento e disponibilidade. Nenhuma nova oferta a divulgar. |
| cdn 149e5cb | A4.4 já protege a interface e exclui terceiros. Não há nova entrada a distribuir. |
| boothtml bfa1e22 | B6.3 já separa prontidão do padrão e escolha externa. Nenhum ponto novo de inicialização. |

Verificar a correspondência com o catálogo, as fichas, o reuso e os complementos comerciais. Preservar todos os vínculos de evidência. Em divergência suspender a combinação afetada e conservar a última base compatível. O detalhamento documental não autoriza publicação ou encerramento de provas funcionais.

### Resultado documental da revisão 07

| Revisão | Controle da mudança |
|---|---|
| RCF-transversal f345c2f | Delimitação da revisão nos sete repositórios, sem alteração do contrato superior. |
| componentes 3207038, ca8c9ce e 9e3df50 | [Permissões](https://github.com/Appmite/componentes/blob/9e3df5034616d45302d1f9327931a3aace059c1a/PERSONALIZACAO.md) e [fichas por ID](https://github.com/Appmite/componentes/blob/9e3df5034616d45302d1f9327931a3aace059c1a/especificacoes/README.md). Nas 12 seções, os 180 blocos associam família, cores, métricas, composição e restrição individual. |
| docs_site 2a113e8 | [Percurso do autor](https://github.com/Appmite/docs_site/blob/2a113e87b2e3cf81fd507accb5b44b506eb71791/AUTORIA-TEMAS.md) com B032 e A033, limite de E008 e proteção de A062. |

Conferência documental contra a26c643 e a matriz de reuso. Retirando apenas os novos blocos da comparação, os 12 capítulos reproduzem integralmente os textos anteriores. Conferidos nomes, IDs, famílias, 180 restrições individuais distintas, 1.005 vínculos, 807 intervalos, 25.019 observações, 18 referências comerciais e 12 relatos. Dos 177 controles com ajustes de cor e métrica, 150 admitem composição em ao menos uma variante e 27 mantêm a estrutura. B069, A062 e A065 protegem funções assistivas sem ajuste direto.

Somente Markdown. Ficam pendentes a aprovação visual nos quatro contextos, a identificação dos pontos realmente publicados, as provas de retirada e isolamento de folhas externas, de funcionamento e de custo nos alvos. Nenhuma issue de entrega funcional é encerrada por esta especificação.

## Revisão 08 · variáveis CSS e prontidão competitiva

Bases dev conferidas nos sete repositórios. Das 11 issues abertas, [pesquisa #1](https://github.com/Appmite/RCF-transversal/issues/1), [temas #2](https://github.com/Appmite/RCF-transversal/issues/2), [adaptação #3](https://github.com/Appmite/RCF-transversal/issues/3) e [formatos #6](https://github.com/Appmite/RCF-transversal/issues/6) afetam diretamente a decisão. Manter a exigência de G6 e os limites de [titularidade](https://github.com/Appmite/Appmite/issues/6). Problemas a dirimir antes do aceite incluem a raiz do documento em integração parcial, a geração de nomes dependente da ordem, as permissões da paleta sem nomes normativos e a lacuna entre requisito e prova de operação sem script.

| Titular e origem | Decisão e dependência |
|---|---|
| RCF-transversal 00c3a66 | Especializar TEMAS §3 e C7.1 com registro único, tipos, resolução, valores, estudo de riscos e custo por perfil. Critérios anteriores de G3–G7 continuam obrigatórios. |
| componentes 9e3df50 | Vincular propriedades e permissões das fichas aos nomes canônicos por ID. Não promover conteúdo ou estado funcional a variável. |
| docs_site 2a113e8 | Explicar consulta, escolhas e recusa de combinação ausente na versão, sem manter outro dicionário. |
| Appmite a0e08b6 | FT-015, §5.3 e §10.1 já remetem ao contrato e à estabilidade pública. Analisar gerador e escopo como evidência de risco. Correção de código e homologação de migração ficam pendentes no titular. |
| boothtml bfa1e22 | B6.3 mantém a base utilizável sem complemento. A nomenclatura não cria carregador, registro nem preferência persistida. |
| cdn 149e5cb | A4.4 já proíbe renomear interface pública ou agregar folha externa. Sem novo artefato a publicar. |
| site 90a1c58 | S4.4 não anuncia disponibilidade pelo planejamento. Manter remissão ao guia. |

Conferir todas as chaves, cobertura das partes autorizadas, pares de leitura e custos delimitados. Nenhuma edição de fontes executáveis, aprovação visual ou retirada de caminho anterior. Para reverter uma combinação recusar a folha e manter a última base compatível.

### Resultado documental da revisão 08

| Revisões | Evidências e efeito |
|---|---|
| RCF-transversal 87fb76d, 1ae3084 e fechamento desta revisão | [Registro CSS](VARIAVEIS.md) e [auditoria de prontidão](AVALIACAO-VARIAVEIS.md). Definidos 47 nomes de cor, 66 de métricas e 2 de composição. Dentre as métricas, 16 de sistema, 39 de família e 11 exceções locais. Fechamento ajusta a conta de A033 e registra a origem das referências visuais. |
| componentes 33c6d25 e abcd01a | [Matriz de vínculos](https://github.com/Appmite/componentes/blob/abcd01a7e4a1b0c6fc9e8c982faa8af27003f655/VARIAVEIS.md). Cobertos os 180 IDs, inclusive as três exclusões. Mantidas 150 permissões de composição e 27 limites de métrica. Separada a guia de redimensionamento de A033 da pista de B032. |
| docs_site a0aada0 | [Consulta por parte](https://github.com/Appmite/docs_site/blob/a0aada0024de567c302d7a18be1620f47848766f/AUTORIA-TEMAS.md) e diagnóstico de valores inertes sem duplicar o catálogo. |

Verificadas grafias únicas, referências de reserva, alcance das exceções, correspondência com as fichas e reprodução dos nove perfis aritméticos. Nos quatro desenhos conferidos cinco papéis cromáticos e o raio por contexto. Na paleta proposta, 416 comparações positivas, 16 contatos indevidos rejeitados e separações verificadas numericamente. Não há prova de contraste renderizado ou de otimização do artefato.

Antes da promoção, o titular do layout deve resolver o defeito de captura de chaves e demonstrar compatibilidade dos caminhos antigos. A aprovação dos padrões, o aceite da interpretação de raiz na integração parcial, a prova G3 por função, o ensaio em alvos reais e a comparação de tarefas com usuários seguem pendentes. Mudanças restritas a documentação. Nenhuma issue encerrada por esta análise.

## Revisão 09 · decisões e sequência de engenharia

Consulta integral das bases de [issues](CICLO-04.md) preservadas, reconferidas nas 11 abertas da organização. A revisão fecha decisões da [auditoria 08](AVALIACAO-VARIAVEIS.md) e acrescenta critérios para o percurso até a aprovação. Mantém a ordem de RCF #2 e Appmite #3, os dois padrões, os três formatos, a titularidade e as provas de todos os itens. O estudo compara referências públicas, oito distribuições locais e o fluxo de geração histórico. Nenhum arquivo de produto a gerar, deslocar ou substituir.

| Titular e base dev | Lacuna identificada e alcance da revisão |
|---|---|
| RCF-transversal c2b1861 | Consolidar engenharia por risco, evidência antes e depois de produção, passagem G3/G5/G6, primeira referência, escopo, falha opcional e rastreabilidade. |
| Appmite a0e08b6 | §5.3, §13–14 e FT-015. Especificar conciliação da fonte, evitar dependência circular entre especificar e implementar, explicitar corte FT-041 antes de FT-040. Não alterar gerador nem legado. |
| componentes abcd01a | C1.1 e C5. Vincular o planejamento por ID à cobertura do conjunto e às provas críticas por tarefa, distinguir ausência de vínculo de ausência de capacidade. |
| boothtml bfa1e22 | B6.3. Resolver espera estrita, troca em trânsito e falha opcional sem declarar a extensão pronta. Não tocar nas 14 alterações locais anteriores. |
| docs_site a0aada0 | D4.5. Diferenciar ficha de projeto, evidência do autor e prova reproduzível da versão, incluindo alternativa parcial. |
| cdn 149e5cb | A4.4. Provar identidade do contrato e reversão de uma combinação de entrega, sem hospedar extensões. |
| site 90a1c58 | S4.4. Publicar cobertura com denominador, limites e retirada coordenada de alegação sem sustentação. |

Aplicar G1 em todos os titulares e validar referências, integridade dos catálogos, dependências, exemplos e revisões. Preservar o último conjunto aceito se uma dependência falhar. A decisão normativa não substitui a autorização de mudar software nem o aceite de uma issue.

### Resultado documental da revisão 09

| Titular e revisão | Decisão e evidência |
|---|---|
| RCF-transversal db3373f, e35964c e fechamento desta revisão | [Dez etapas](ENGENHARIA.md), [estudo de alternativas](ESTUDO-09.md), [encaminhamento das 11 issues](CICLO-09.md), teste de suporte G3, duas aprovações G5, custo inaugural G6 e resolução de escopo e falha. |
| Appmite 22987a9 e 79da0eb | [Mapa](https://github.com/Appmite/Appmite/blob/79da0eb98e61e0bb9b48d0a8118634376c353177/docs/contrato-migracao-temas.md) dos 13 nomes da fonte e 17 cores legadas. Alinhada precedência FT-041 → FT-040. Os 38 registros de FT formam grafo sem ciclos. Estado e projeção gerada sincronizados. |
| componentes b2d150e | [Pauta](https://github.com/Appmite/componentes/blob/b2d150eea682fe5aa13db7f2670e5b1bf869a6fa/COBERTURA-CONJUNTO.md) com 180 IDs únicos em 14 percursos. Vinte e cinco candidatos e 155 sem associação na triagem. Presença estrutural de 24 cenas nos quatro contextos e três tamanhos. |
| boothtml dcd1640 | [B6.4](https://github.com/Appmite/boothtml/blob/dcd16403279c8f27ca3a908576f3cf03bffa07e6/RCF.md) define recusa e recuperação nas estratégias progressiva e integral. |
| cdn 3dcd1b9 | [A4.5](https://github.com/Appmite/cdn/blob/3dcd1b9b9e7aed36486cb90b3683bdb41319eb45/RCF.md) relaciona entrada, estrutura e versão ao retorno íntegro. |
| docs_site f1e7ab6 | [D4.6](https://github.com/Appmite/docs_site/blob/f1e7ab6ef1b438c664b0ca2de7280e8ef590eb38/RCF.md) vincula tarefa, alternativa, efeito observado e versão. |
| site 6742019 | [S4.5](https://github.com/Appmite/site/blob/6742019bd76e52c5ae4038555ea1cf551c9d7c8a/RCF.md) preserva o denominador e condiciona a oferta à prova no destino. |

Revalidados os vínculos das 180 fichas, 115 nomes CSS, nove recortes de custo, quatro bases de desenho por tema e modo, 416 comparações positivas, 16 contatos negativos e as delimitações de trilha. Inspeção de oito pacotes do acervo sem execução. Verificação de RCF local passou. O verificador geral de Appmite permanece bloqueado pelo cabeçalho de archive.js em FT-009. As alterações locais preexistentes de boothtml ficam fora desta entrega.

As decisões documentais não corrigem a execução do gerador, não aprovam protótipos nem encerram issues. Manter a etapa individual condicionada ao aceite do conjunto. Faltam evidências de uso, aprovação visual, homologação funcional e comparação dos artefatos reais. Sem alteração de produto.

## Revisão 10 · entrada nas provas de projeto

Base imutável antes da revisão. [Ordem de engenharia](ENGENHARIA.md) registrada em e35964c e [primeira ação da revisão 09](CICLO-09.md#ordem-concreta-dos-próximos-trabalhos). A consulta das 11 issues abertas não encontrou alteração dos corpos em relação à revisão 09. Escopo das etapas 3 e 4, sem aprovação de desenho, alteração executável ou entrega de versão.

| Titular e base dev | Impacto direto ou indireto a conferir |
|---|---|
| [site 6742019](https://github.com/Appmite/site/tree/6742019bd76e52c5ae4038555ea1cf551c9d7c8a) | S4.5. Conservar o denominador. Sem nova alegação comercial. |
| [cdn 3dcd1b9](https://github.com/Appmite/cdn/tree/3dcd1b9b9e7aed36486cb90b3683bdb41319eb45) | A4.5. Distinguir endereço, artefato e suporte verificado. Sem promoção nem nova entrada. |
| [RCF-transversal 4122e4c](https://github.com/Appmite/RCF-transversal/tree/4122e4ca33a67252b2a732ba9bade363f7a9043e) | G1–G8, issues 1, 2, 3 e 6. Manter sequência e confrontar autoria, reversão e inventário por formato antes da revisão visual. |
| [boothtml dcd1640](https://github.com/Appmite/boothtml/tree/dcd16403279c8f27ca3a908576f3cf03bffa07e6) | B6.3–4, issue 1. Examinar a procedência das publicações, sem incluir a árvore local divergente ou alterar o carregador. |
| [Appmite 79da0eb](https://github.com/Appmite/Appmite/tree/79da0eb98e61e0bb9b48d0a8118634376c353177) | Issues 1–4, 6 e 7. Confrontar FT-013, FT-015 e FT-041 com a origem, estrutura e saídas históricas. Manter fachada e gerador intocados. |
| [docs_site f1e7ab6](https://github.com/Appmite/docs_site/tree/f1e7ab6ef1b438c664b0ca2de7280e8ef590eb38) | D4.5–6. Distinguir expectativa e prova por formato. Sem exemplo executável ou instrução de instalação. |
| [componentes b2d150e](https://github.com/Appmite/componentes/tree/b2d150eea682fe5aa13db7f2670e5b1bf869a6fa) | C5.5. Decompor as tarefas do catálogo por operação, alternativa e resultado a verificar. Sem classificação de compatibilidade. |

Os quatro consumidores conservam seus contratos. Reabrir a especialização afetada se a inspeção revelar incompatibilidade. A evidência de distribuição de um titular não comprova a de outro. Preservar o histórico e os casos anteriores.

### Ampliação da revisão 10 · meios de prototipação

Mesmas bases, acrescidas do registro fb3909f. Em resposta à consulta sobre Figma, imagens, SVG e HTML/SCSS, conferir [RCF #2](https://github.com/Appmite/RCF-transversal/issues/2) e [Appmite #2](https://github.com/Appmite/Appmite/issues/2). O titular de G5 decide a combinação de meios e a fronteira entre ensaio e produção. Appmite identifica os limites de autoria do estúdio e componentes vincula as provas às operações. Sem mudança no carregamento de boothtml, nas entradas da CDN, nas demonstrações de docs_site ou na oferta de site. Esses canais continuam sem receber código experimental. Uma alternativa de autoria requer prova de capacidade e registro das condições literais ainda pendentes nas issues. Preservar as duas aprovações.

### Resultado documental da revisão 10

| Decisão e registro | O que foi conferido | O que impede avançar |
|---|---|---|
| RCF-transversal fb3909f e [46350c0](https://github.com/Appmite/RCF-transversal/blob/46350c05fcf81c18bc875171a004ee742e9eede9/PROTOTIPACAO.md#escolha-e-combinação-dos-meios-de-prototipação) | Dez etapas preservadas. A autoria combinada é admissível com evidência de capacidade e adequação. Distinguir correção aprendida, trecho candidato e código integrado. | Não há aprovação do conjunto nem autorização de programar. Não presumir disponibilidade de Figma, saldo ou equivalência da alternativa. |
| Appmite e110be2 e [a920882](https://github.com/Appmite/Appmite/blob/a920882920f8d1b960d73c5006d86682703e4465/docs/revisao-estrutura-temas.md) | As 30 origens foram confrontadas com os canais identificados e sete pacotes de Boothtml. Quatro problemas de estrutura e o retorno por escopo têm contraprovas. [Estúdio](https://github.com/Appmite/Appmite/blob/a920882920f8d1b960d73c5006d86682703e4465/docs/prototipos/estudio/README.md#o-que-usar-na-próxima-revisão) com oito tipos de destino confirmados nos 12 recortes de erro. | Sem mapa distribuído identificável. Inventário npm privado indisponível. Preservar o legado. RCF local validado, verificação geral bloqueada pelo cabeçalho de archive.js em FT-009. |
| Componentes [0bbf0ba](https://github.com/Appmite/componentes/blob/0bbf0bad7993ec712838cc23bee71a628c2beb26/OPERACOES.md) | 180 fichas vinculadas uma vez, 699 verificações de operação e 180 contraprovas. 2.097 combinações iniciais nos três formatos antes de expandir variantes e contratos. | Faltam provas no consumidor e validação de uso. Não há classificação G3. |
| Boothtml, cdn, docs_site e site nas bases desta revisão | Os contratos B6, A4, D4 e S4 já separam entrega, disponibilidade, demonstração e oferta. A publicação de Pages pela raiz de Boothtml reforça o risco de colocar experimentos em área distribuída. | Nenhum canal recebe material de protótipo. Sem mudança local nesses quatro repositórios. Manter pendentes os testes de integração e reversão. |

**Próxima decisão.** Na etapa 4, fechar por percurso as combinações aplicáveis e as perdas previstas por formato com base nas fichas. Vincular a cada tarefa a evidência de autoria e o meio de prova apropriado. Para o conjunto, começar pela correção de formulário, confirmar os 25 candidatos e localizar os outros 155 em quatro contextos. Comprovar a transferência e a edição compartilhada. Submeter a revisão completa ao responsável. Sem esse aceite, não detalhar controles isoladamente. As 11 issues permanecem abertas.

Revisão de estrutura e rastreabilidade com 38 FTs sem ciclo, 180 IDs, 115 chaves, 1.005 associações de origem e 25.019 observações preservadas. As 416 comparações de contraste positivas, as 16 negativas e as quatro verificações adicionais da trilha mantêm os resultados anteriores. Esses números não representam testes de produto.

## Identidade Nexo · 28/12/2026

Pedido do titular após aprovação da opção 01. Base global 00622be, G1/G5 e site 6742019, S1–S4. A equipe do site responde pelo desenho institucional, geração, descoberta e publicação HTTPS em appmite.jcem.pro. A raiz retornou 404 antes da intervenção. O domínio alternativo continua fora do corte. Servir apenas a árvore pública e conferir conteúdo, metadados e imagens após a implantação.

A marca pertence à apresentação do site. Appmite b1dd5b0, componentes 0bbf0ba e boothtml dcd1640 mantêm suas demonstrações e a liberdade visual dos consumidores. docs_site f1e7ab6 recebe o manual Nexo 1.0.0 e cdn 3dcd1b9 recebe imagens imutáveis da mesma versão. O site consome revisões fixas de ambos sem promover o domínio da CDN. Os cinco links editoriais responderam HTTP 200 sem sessão. Nenhuma versão instalável, contrato de produto ou configuração DNS muda. A implantação editorial não encerra a FT-035.

Evidência de entrega — [site 25bf2aa](https://github.com/Appmite/site/commit/25bf2aa), [imagens 596bc9b](https://github.com/Appmite/cdn/commit/596bc9b) e [manual 2fa08ce](https://github.com/Appmite/docs_site/commit/2fa08ce). A [implantação](https://github.com/Appmite/site/actions/runs/52314891800) foi conferida por HTTPS, incluindo o ZIP com 212 arquivos gráficos verificados, PDF, favicons e destinos dos metadados. A página local foi testada de 320 a 1360 px com teclado e JavaScript desativado. A atualização do fluxo em 86c6030 preserva o conteúdo.

## Élitro · identidade 2.0.0

Por decisão do titular, a opção 03 substitui Nexo na apresentação pública. Base global e26321e, G1 e G5. O site 86c6030 mantém as rotas de 1.0.0 e passa a apontar os metadados, ícones e a apresentação para Élitro. A distribuição cdn 596bc9b recebe um lote independente. O portal docs_site 2fa08ce mantém ambos os manuais. A página e o kit de 1.0.0 servem de referência para conferir a preservação da entrega.

O escopo editorial de S1–S4 mantém a separação de responsabilidades A1–A3 e D1. Appmite b1dd5b0, componentes 0bbf0ba e boothtml dcd1640 não consomem a marca institucional como requisito da biblioteca. Permanecem intactos, assim como os endereços de publicação e os contratos de produto.

A [publicação 52317140719](https://github.com/Appmite/site/actions/runs/52317140719) reuniu site 7b726dd, cdn 1fbdaa4 e docs_site 57902fa. A verificação pública conferiu os dois manuais, os 424 arquivos gráficos pelos manifestos, os ícones e as imagens citadas nos metadados. O ZIP histórico permaneceu byte a byte igual à cópia anterior. A seção de histórico abriu por teclado nas cinco larguras testadas de 320 a 1360 px.

## Revisão 11 · especificações e esboços de conjunto

31/12/2026. G1, G3–G6 e G8. Onze issues abertas consultadas. Origem direta em [RCF #2](https://github.com/Appmite/RCF-transversal/issues/2), [#3](https://github.com/Appmite/RCF-transversal/issues/3), [#6](https://github.com/Appmite/RCF-transversal/issues/6) e [Appmite #2](https://github.com/Appmite/Appmite/issues/2). Aplicar [Engenharia](ENGENHARIA.md) em duas entregas ordenadas. Primeiro fixar as decisões por ID e os limites das operações. Depois produzir os esboços gerais e conferir os quatro contextos, sem detalhar controles isoladamente ou alterar software.

| Base dev | Responsabilidade e limite |
|---|---|
| [RCF-transversal 2e508b7](https://github.com/Appmite/RCF-transversal/tree/2e508b7b54fc7f5312ea31a81203631971b9b595) | Sequência, protocolo de autoria, contratos e registro de cores permanecem vigentes. Registrar evidência e limites nesta matriz. |
| [componentes 0bbf0ba](https://github.com/Appmite/componentes/tree/0bbf0bad7993ec712838cc23bee71a628c2beb26) | C1 e C5.5. Titular das 180 decisões, percursos e desenhos editáveis. Preservar fichas, fontes, fronteiras e denominadores anteriores. |
| [boothtml dcd1640](https://github.com/Appmite/boothtml/tree/dcd16403279c8f27ca3a908576f3cf03bffa07e6) | B6. Distinguir espera, falha e retorno. Não incluir experimentos na raiz publicada. |
| [site 7b726dd](https://github.com/Appmite/site/tree/7b726dd7679856dbfd55cd2addd65c9590d076ad) | S4. Nenhuma oferta. Manter Élitro na apresentação institucional, sem imposição à biblioteca. |
| [cdn 1fbdaa4](https://github.com/Appmite/cdn/tree/1fbdaa46e364067c4ea3a98fb35897d39dbf1b2e) | A4.5. Sem pacote ou publicação de esboços no canal. |
| [docs_site 57902fa](https://github.com/Appmite/docs_site/tree/57902fa6e98b6d8a0d3986208c22115b381938f6) | D4.6. Resultados esperados de projeto não são demonstrações homologadas. |
| [Appmite 2f23422](https://github.com/Appmite/Appmite/tree/2f23422323cfcbb85e53ddc95810e68142cd9844) | §§16–17. Conferir composição e vínculos candidatos no estúdio. Preservar a origem do layout, os controles recebidos e a árvore local. |

Os consumidores mantêm seus RCFs e entregas. Reabrir a fronteira afetada se uma contraprova exigir mudança de contrato. Nenhum resultado documental concede aceite ou classe G3.

### Referências de uso adicionadas na revisão 11

Após a base de decisões 0084ed2, o titular de componentes examina livra.me e lucrodebordo por solicitação do produto. Revisar os limites de composição, ajuda e escolha com ícones antes do desenho. Não transferir marcas, código, arquivos, conteúdo financeiro ou dependências desses projetos à organização. Permanecem as sete bases acima e as mesmas fronteiras de distribuição.

### Resultado da revisão 11

| Ordem | Resultado sob responsabilidade de componentes | Limite |
|---|---|---|
| 1 · Especificação | [0084ed2](https://github.com/Appmite/componentes/blob/0084ed2cb021d907acf6ec04c08ba3f37c57836f/DECISOES.md) liga 180 fichas a decisões de limite e às 699 operações em H, J e F. Conferidos identidade, ordem dos verbos e conjunto de IDs. | 361 rotas N, 100 P, 134 D e 104 X são hipóteses de ensaio. Não classificam compatibilidade. |
| 2 · Composição | [b6addae](https://github.com/Appmite/componentes/blob/b6addae5cd1ab199728f8f7947d0326a53ff3f38/CAMPOS-COMPOSTOS.md) distingue explicar, calcular, selecionar e confirmar. Estudo das duas referências locais, sem copiar ativos ou transportar regras financeiras. | Medir recuperação, largura e uso com pessoas e controles reais nas etapas autorizadas. |
| 3 · Esboços | [f170730](https://github.com/Appmite/componentes/tree/f1707302b759e7e300fe393b03546d7b440c0b63/docs/prototipos/conjunto) fornece os desenhos editáveis em SVG. Os 25 IDs candidatos do levantamento inicial e os outros 155 têm grupos próprios nos quatro contextos. | A autoria de texto, símbolo compartilhado e geometria dentro da prancha não comprova transferência integral entre ferramentas ou autores. |
| 4 · Conferência | [1eae22a](https://github.com/Appmite/componentes/blob/1eae22aae1673013bdb59c14595a1b88ac2d8459/docs/prototipos/conjunto/README.md) reúne [caderno de revisão](https://github.com/Appmite/componentes/blob/1eae22aae1673013bdb59c14595a1b88ac2d8459/docs/prototipos/conjunto/Conjunto.pdf) e [localizador](https://github.com/Appmite/componentes/blob/1eae22aae1673013bdb59c14595a1b88ac2d8459/docs/prototipos/conjunto/INDICE.md). Verificados 720 vínculos, 60 SVGs, 308 destinos entre pranchas, 61 páginas e 428 links internos do PDF. | Decisão de produto pendente. G5 exige revisão do conjunto integral antes do detalhe por ID. |

Revisão submetida à leitura do titular em 31/12/2026, sem aprovação presumida. Identificador SHA-256 do caderno `2D2D7C80E8CE4AB92410AF4D319262D803F38CF22F3DF231EB6B82F369C9DE36`. Comparar em especial os recortes 15 com as tarefas 03–05, a distinção entre pressão e seleção, a leitura de dados e a recuperação de falhas. Registrar aceitação ou recusa com responsável, revisão, escopo, data e observações. A conferência estrutural não substitui revisão humana ou ensaio de acesso. Não iniciar a etapa 6 enquanto faltar a aprovação da 5.

RCF-transversal ac8090c e presente registro. Appmite, boothtml, docs_site, site e cdn preservam as bases e os limites indicados na abertura. Nenhuma entrada de distribuição, serviço ou software foi alterado. As 11 issues permanecem abertas.
