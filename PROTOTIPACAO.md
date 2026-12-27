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
