# G5 · Prototipação, adaptação e revisão por superfície

Diretrizes compartilhadas extraídas da [avaliação de origem](https://github.com/Appmite/Appmite/blob/d5dca53/docs/prototipos/avaliacao.md) para [Appmite #2](https://github.com/Appmite/Appmite/issues/2), [RCF #2](https://github.com/Appmite/RCF-transversal/issues/2) e [RCF #3](https://github.com/Appmite/RCF-transversal/issues/3). A localização dos arquivos, o vocabulário, a marca e a tecnologia de uma aplicação pertencem ao titular. As escolhas de um exemplo não viram padrões obrigatórios para outros consumidores.

## Quando consultar

Partir de G1 e G5. Consultar a seção correspondente quando o trabalho criar ou revisar uma superfície, um estado visível, uma mudança de dimensão, um fluxo ou uma ferramenta de desenho. Uma operação sem efeito perceptível deve indicar o consumidor afetado ou justificar ausência de impacto visual. Não exigir um segundo protótipo para o serviço que só transporta um arquivo imutável.

| Demanda | Ler em conjunto | Resultado exigido |
|---|---|---|
| Novo fluxo, novo controle ou troca de ferramenta | Organização, sequência de aprovação e C1–C2 | Inventário, estados, origem editável e percurso. |
| Conteúdo, ícone, tema, tradução ou tamanho | Adaptação e C3, C6–C7 | Comparação de cada contexto e da composição. |
| Comportamento de formulário ou interrupção de operação | Interação, C2 e C5 | Resultado de teclado, envio, recuperação e anúncio. |
| Demonstração, ativo ou publicação | G3, G6 e C8 | Versão, formato, correspondência e limitações. |

## Organização e sequência

Aplicar as etapas 4 a 7 de [Engenharia](ENGENHARIA.md). Identificar cada vínculo de conjunto por titular, ID, tarefa, variante, revisão de autoria, quadro ou anotação de fluxo, base, modo e resultado. Um quadro pode representar vários vínculos. Conferir individualmente os destinos nos quatro contextos. Verificar também o caminho inverso, de cada parte desenhada à obrigação que a justifica. Elementos assistivos sem decoração exigem anotações de leitura, anúncio e destino de foco na composição.

No conjunto, validar coesão e presença de todas as tarefas e IDs. No detalhe, declarar os domínios de cada opção e enumerar combinações admitidas e transições pertinentes. Para domínio contínuo, descrever intervalos de comportamento e verificar extremos, limite exato, valores vizinhos, interior, ausência e inválidos. Combinações discretas válidas conservam cobertura integral. Registrar exclusão somente com restrição rastreável. Uma mudança de papel, layout, ordem, orientação, localidade ou fonte de verdade exige rever as equivalências alegadas.

Em cada passagem, distinguir avaliação de figura, simulação, observação com participantes e prova em execução. Em desenho, registrar o comportamento assistivo esperado. Não marcar como observada a interação que a ferramenta não reproduz. Validar a alternativa de autoria antes de aceitá-la. Uma limitação do plano comercial não torna o formato exportado automaticamente equivalente.

Separar o arquivo de trabalho do consumidor. Reservar páginas para índice e revisão, fundamentos, conjunto, componentes por titular e percursos de validação. Nomear o quadro por produto, revisão, tema, modo, tamanho, região e estado. Ligar origem, destino, ação de retorno e referência da regra. Registrar as interações de teclado, toque e leitor de tela em anotações próprias. Preservar a versão revisada ao abrir uma candidata.

1. Antes de desenhar, listar por titular os estados iniciais e finais, permissões, operações, sobreposições, falhas, retorno, vazios e trabalho de fundo. Associar cada caso ao contrato e à pessoa que precisa executar a tarefa.
2. Primeiro apresentar o conjunto em dois temas distintos, claro e escuro em ambos. Identificar onde cada componente aparece e explicar a variante representativa. Comparar tipografia, contraste, alinhamento, preenchimento, profundidade, iluminação, nomes e efeitos. Uma simples inversão de cores não diferencia os dois temas.
3. Somente depois da aprovação dos esboços, decompor individualmente cada controle em variantes, subpartes e transições. Cobrir simultaneidade, interrupção, recuperação e redução de movimento. Justificar combinações impossíveis por restrição de contrato. Não reduzir a cobertura prometida a uma amostra de pares.
4. Obter aprovação explícita da revisão integral antes de produção. Registrar responsável, data, versão, identificadores, escopo, evidências, exceções e decisão. Uma aprovação de desenho não autoriza implementação, distribuição ou substituição de dados.

Avaliar um substituto do Figma por prova de edição de texto e geometria, reutilização de componentes e variantes, organização, navegação, estados, transições, colaboração, inspeção, histórico e transferência ao titular. Abrir a cópia em outro ambiente, editar uma propriedade compartilhada e demonstrar propagação deliberada sem perder substituições locais. Exportar e reabrir. Uma prévia com links pode provar destinos e permanecer insuficiente como arquivo de autoria equivalente.

## Adaptação e leitura

Para cada item e subparte medir seu recipiente, além da janela. Manter texto, nome acessível, papel e ação ao reduzir espaço. Admitir crescimento e quebra antes de condensar. Agrupar por finalidade quando faltar largura, declarar onde reaparecem as opções e preservar ordem de leitura. Se o item ativo migrar, reposicionar o foco no equivalente visível e manter o estado. Ao expandir, restaurar preferências sem abrir painéis que o usuário fechou.

Testar janelas de G5 com duas instâncias simultâneas, uma em coluna estreita e outra com largura livre. Trocar a largura das colunas sem alterar a janela. Repetir com direção invertida, texto longo, fontes carregadas tardiamente, teclado virtual, orientação horizontal e vertical e ampliação. Em cada limiar comparar imediatamente antes, no limite e depois. Medir recortes, sobreposição, acesso a ações, diferença entre largura rolável e disponível, ordem e alvo de foco. Para exceção bidimensional delimitar a superfície, oferecer saída e registrar alternativa de acesso aos mesmos dados.

Para ícone sem legenda, nomear a ação. Para ícone decorativo, impedir leitura duplicada. Usar o mesmo significado para a mesma forma. Conferir alinhamento da área clicável com o conteúdo. Iluminação, sombra, matiz ou animação não podem ser o único meio de comunicar foco, seleção ou erro. Verificar pares de contraste nos fundos reais, inclusive os adjacentes ao indicador de foco. Trocar tema localmente e demonstrar que os irmãos mantêm as próprias definições.

## Interação, espera e recuperação

Para ações críticas em toque projetar área confortável de 44 × 44 pixels CSS ou mais. Auditar o [mínimo AA de 24 × 24 e suas exceções](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) sem deduzir dimensão física a partir do PDF. Em ajuda, seguir o [critério para conteúdo adicional](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html). Não esconder uma instrução indispensável em tooltip. A aprovação do conjunto deve nomear o que foi visto e quais lacunas impedem a fase seguinte.

Distinguir espera inicial, complementação e processamento em segundo plano. Toda espera visível tem condição de término ou recuperação. Sem total confiável, usar indicação indeterminada. Não anunciar mais trabalho concluído do que o confirmado. Um skeleton deve reservar a geometria final e preservar o acesso a ações já disponíveis. Variar a duração da rede independentemente da animação. Ao cancelar ou falhar, manter conteúdo válido e não transferir o foco para um elemento removido.

O titular define o comportamento das subpartes por composição. Adotar herança de implementação somente se o subtipo preservar operações, valores, falhas, ciclo de vida e substituição nos mesmos testes. Reuso de aparência por si só não justifica adquirir dependência de estado, controle ou layout. Registrar qualquer divergência no nível responsável.

## Registro de evidência

Para cada resultado conservar revisão de origem, ambiente, dimensão da janela e do recipiente, tema, modo, idioma, estímulo, expectativa, observação, risco e responsável. Separar observação de figura, simulação de transição e execução do produto. Registrar material ausente e recusar aprovação quando uma função, formato ou ação obrigatória não tiver evidência suficiente.

## Escolha e combinação dos meios de prototipação

Usar o meio mais simples capaz de responder à pergunta de projeto. É permitido empregar **Figma, imagens geradas, SVG e protótipo funcional em HTML com SCSS compilado em CSS**, separadamente quando bastarem à prova em questão ou em conjunto. Não se exige reproduzir a mesma peça em quatro ferramentas. O conjunto das evidências deve satisfazer a autoria, a cobertura e a interação exigidas acima. Uma imagem isolada nunca encerra a prototipação interativa.

| Pergunta | Meio adequado | Evidência e limite |
|---|---|---|
| Qual direção visual vale explorar? | Imagens geradas ou esboço manual | Comparar hierarquia, clima, densidade e distinção das identidades com o mesmo conteúdo. Registrar origem, autorização de uso e restrições. Reconstruir partes e texto na fonte editável. Não extrair medidas, nomes de chaves, contraste aprovado ou comportamento de pixels gerados. |
| Onde se localizam os 180 controles e como se distribuem no conjunto? | SVG editável, páginas e instâncias do Figma ou combinação | Vincular por ID a grupo ou quadro estável, região, variante, tema e modo. Exigir texto editável, leitura, retorno e identificação de alvos. Redimensionar um desenho não demonstra redistribuição do conteúdo. |
| A pessoa encontra a ação e sabe voltar? | Fluxos no Figma ou autoria equivalente demonstrada, com percurso em navegador quando necessário | Percorrer origem, gatilho, ações na ordem, destino, interrupção e saída. Conferir o caminho em cada instância, estados temporários e retorno com dados preservados. Não deduzir teclado ou foco real de uma animação. |
| A solução respeita o comportamento da plataforma? | Protótipo funcional isolado em HTML semântico e CSS produzido do SCSS | Medir fluxo, foco, teclado, toque, campos e envio, validação, adaptação contínua, cascata, temas e movimento no navegador. Declarar limites, mecanismos simulados e comportamento ausente. O resultado vale para a experiência ensaiada. |

### Autoria, custo e correspondência

1. Identificar a dúvida, o custo de errar, o meio, a prova observável e o motivo de combinar ou dispensar ferramentas. Se a dúvida envolver comportamento que o meio escolhido não reproduz, complementar antes do aceite. Quando houver dúvida essencial sobre o navegador, exigir a prova correspondente ou manter a decisão pendente.
2. Usar Figma quando pertinente e disponível. Verificar por operação as permissões do arquivo, o plano, a cota da integração e, quando houver consumo, os créditos e o orçamento autorizados. Não presumir saldo pela conta, por acesso de leitura ou por uma limitação histórica. Não contratar plano, insistir em chamadas bloqueadas ou consumir créditos indisponíveis. Preservar as fontes existentes e prosseguir com os meios independentes. A falta de saldo para gerar imagens não impede por si só editar um arquivo.
3. Escolher uma fonte editável de referência por decisão. A ficha e o RCF governam o comportamento exigido. O quadro aprovado rege o desenho. O ensaio mede o que ocorreu. Ligar as representações por revisão imutável e identificar o original de cada derivação. Aceitar autoria composta se a equipe demonstrar em conjunto as capacidades de edição, propagação, navegação, transferência e revisão exigidas acima e a vantagem técnica da alternativa. Exigir do segundo autor a reprodução do trajeto entre as fontes. Exportar uma imagem achatada e colá-la em um quadro não atende à exigência.
4. Em divergência, registrar o resultado observado e o esperado, manter o último desenho aprovado, resolver com o titular e atualizar as referências afetadas. Não escolher silenciosamente a representação mais recente. A equivalência técnica não encerra sozinha um critério que nomeie explicitamente o Figma na [issue do layout](https://github.com/Appmite/Appmite/issues/2). Conservar esse item pendente até satisfazê-lo ou registrar decisão do responsável sobre a alternativa.

### Fronteira do ensaio funcional

- **Etapas 1–4.** Comparar opções, inventariar operações e observar o legado. Planejar hipóteses e resultados de recusa. Uma contraprova de pesquisa autorizada deve isolar uma dúvida técnica, sem antecipar a construção visual de cada controle.
- **Etapa 5.** Trabalhar a composição geral. Uma maquete autorizada no navegador pode comparar reflow e distribuição do conjunto com conteúdo fictício. Preservar o primeiro aceite explícito como condição para detalhar cada componente, em qualquer ferramenta.
- **Etapa 6.** Com o conjunto aprovado e autorização para escrever código experimental, reproduzir a tarefa real do componente em ambiente isolado. Começar com HTML e CSS sem script. Registrar fonte SCSS, versão de compilação e saída inspecionada. Onde a plataforma não cobrir a operação, separar simulação de implementação observada. Eventual coordenação por script exige justificativa G3 e escopo autorizado. Nenhum protótipo exige JS para a base nativa.
- **Etapa 7.** Rever evidências e defeitos, repetir a prova corrigida, sincronizar desenho e especificação e obter o segundo aceite. Sem autorização para programar, restringir o trabalho a documentação e meios permitidos. Uma restrição de execução deixa a respectiva evidência pendente.
- **Etapas 8–10.** Só aqui, após autorização de implementação, avaliar incorporação seletiva, homologar nos formatos reais e liberar pelo canal do titular. A revisão aprovada do protótipo permanece identificável independentemente da versão produzida.

Manter o experimento em área própria do titular fora das entradas, importações, geração, distribuição, demonstrações públicas e dependências do produto. Verificar inclusive publicações automáticas da árvore inteira antes de gravar arquivos executáveis. Não usar dados pessoais, segredos, integrações de produção, envios reais ou temas adicionais versionados. Manter o experimento identificável como tal e impedir acesso público indevido. Se o isolamento não estiver demonstrado, não executar nesse destino.

### Do defeito à reutilização

Preservar para cada falha a revisão, a menor sequência reprodutível, entrada e ambiente, resultado esperado e observado, causa confirmada ou hipótese, alteração ensaiada, prova antes/depois e caso de regressão. Distinguir defeito da maquete, do desenho, do contrato e da plataforma. Se houver mudança de requisito, voltar à etapa 3 ou 4 e aplicar G1. Se a solução mudar o conjunto, reabrir o primeiro aceite. Repetir os casos afetados nos dois temas e modos, no controle isolado e na composição. Não fechar a falha de produto apenas por tê-la resolvido no protótipo.

| Decisão na etapa 8 | Condição e registro |
|---|---|
| Aproveitar o aprendizado | Sempre transferir a regra válida, o caso adverso e o critério de regressão à ficha ou contrato do titular. Conservar também o motivo de descarte das tentativas rejeitadas. Essa atualização documental deve ocorrer assim que o problema for entendido. |
| Reaproveitar um trecho de HTML ou SCSS | Identificar revisão, trecho, autoria, direitos, destino e responsável. Comparar com a solução mínima segundo os mesmos critérios. Exigir revisão de código, aderência à API e aos nomes públicos, semântica, isolamento, segurança, acesso, compatibilidade, custo e manutenção. Retirar dados simulados e dependências de ensaio. Integrar apenas o trecho aprovado na fonte mantida pelo titular, com testes. Não importar o laboratório nem copiar CSS compilado como segunda fonte. |
| Refazer ou descartar | Havendo origem incerta, atalho de demonstração, acoplamento, custo excessivo, desvio arquitetural ou prova insuficiente, reter o caso e projetar outra solução. Não flexibilizar um requisito para aproveitar trabalho já gasto. |

Registrar o vínculo entre defeito, correção ensaiada, teste e revisão futura de destino ou razão de descarte. Reproduzir a falha na referência pertinente, quando existir, e verificar sua ausência na candidata. Repetir G3, G4, G5 e G6 na implementação. A ausência de referência homologada exige o protocolo inaugural de G6. Retirar um trecho incorporado deve permitir voltar à composição anterior sem depender do experimento.

**Fundamentação.** O [manual do GOV.UK](https://www.gov.uk/service-manual/design/making-prototypes) recomenda ajustar a fidelidade à pergunta e destaca o valor do código para interação realista e o risco de cópia direta. A [WAI](https://www.w3.org/WAI/test-evaluate/) orienta avaliação precoce e humana. A [documentação do Figma](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/) distingue cotas de ferramentas e consumo de créditos. A seleção por risco e a revisão por trecho são decisões deste projeto.
