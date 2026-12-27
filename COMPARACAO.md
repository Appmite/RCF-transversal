# Dois menus em execução e 18 capacidades documentadas

Ciclo de [pesquisa contínua](https://github.com/Appmite/RCF-transversal/issues/1) e [distribuição seletiva](https://github.com/Appmite/RCF-transversal/issues/6). A comparação abaixo acrescenta evidência de execução à [inspeção de fontes](PESQUISA.md). A segunda parte identifica apenas funcionalidades divulgadas publicamente pelo fornecedor.

## Mesma entrada, observações diferentes

Usar Node 22.21.0, Playwright e Chrome 159.0.8154.113. Verificar SHA-512 dos pacotes do [acervo](ACERVO.md), separar dois contextos vazios de 390 × 844, impedir rede e atender cada solicitação do navegador com os membros correspondentes do arquivo local. Não executar instaladores. Nada além do documento de ensaio e dos módulos das distribuições entra no contexto.

- [Web Awesome](https://webawesome.com/docs/components/dropdown/) 3.16.0, raiz dist-cdn. Carregar dropdown, button e dropdown-item de components/N/N.js. Montar wa-dropdown com wa-button no slot trigger e três wa-dropdown-item diretos.
- [Shoelace](https://shoelace.style/components/dropdown) 2.20.1, raiz cdn. Carregar dropdown, button, menu e menu-item pelos mesmos critérios. Montar sl-dropdown com sl-button no slot trigger e sl-menu contendo três sl-menu-item.
- Em ambos usar rótulo Opções e itens Um, Dois e Três com valores 0, 1 e 2. Desabilitar somente Um. Sem tema adicional. Em uma visita, aguardar 180 ms após a carga e percorrer Tab, ↓, ↓, Escape, ↑, Escape. Em outra, aguardar 700 ms e percorrer Tab, Enter, ↓, ↓, Escape, Espaço, ↑, Escape. Após cada tecla esperar 270 ms, ler open e seguir activeElement através das raízes de sombra. Os tempos são janelas de observação, não medição de latência.

| Situação | Web Awesome | Shoelace |
|---|---|---|
| Tab | Botão interno | Botão interno |
| ↓ com a lista fechada | Continuou fechada | Abriu com foco em Um, desabilitado |
| ↑ com a lista fechada | Continuou fechada | Abriu com foco em Três |
| Enter ou Espaço no botão | Abriu com foco em Dois | Abriu com foco ainda no botão |
| Duas setas para baixo após Enter | Três, depois Dois | Um, depois Dois |
| Escape após abertura | Fechou e devolveu foco ao botão | Fechou e devolveu foco ao botão |

A abertura por setas é opcional no [padrão de botão de menu](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/). Focar item desabilitado não prova ativação. A regra local de [componentes](https://github.com/Appmite/componentes/blob/dev/RCF.md) exige abertura de comandos no primeiro item habilitado. Medir separadamente foco, possibilidade de ativação e anúncio. Nenhuma das duas bibliotecas elimina a necessidade de validar o adaptador.

| Grafo local solicitado | Arquivos JS distintos | Bytes lidos | Soma gzip nível 9 |
|---|---:|---:|---:|
| Web Awesome | 53 | 336.087 | 87.973 |
| Shoelace | 46 | 215.337 | 59.618 |

Contar uma vez por caminho efetivamente solicitado, comprimir cada resposta isolada e excluir o documento de teste. Os dois percursos retornaram as mesmas contagens por distribuição. Não comparar esses bytes de distribuição modular com um bundle transformado, tempo de CPU ou bytes HTTP medidos. A diferença não compensa automaticamente divergência no modelo de teclado.

## Rastreamento de todas as entradas com selo Pro

Os identificadores da [coleta](INVENTARIO.md) foram confrontados um a um com as páginas oficiais indicadas. A coluna de quadros aponta a [situações de uso no estudo 02](https://github.com/Appmite/Appmite/blob/dev/docs/prototipos/estudio/README.md). A coluna de ensaio é uma proposta própria. A qualificação das 18 entradas é documental. Não houve acesso a fontes comerciais, homologação de paridade, cópia da interface ou autorização de uso de recursos privados.

| Página de referência | Quadros | Escopo público considerado | Teste discriminante do equivalente próprio |
|---|---|---|---|
| [combobox](https://webawesome.com/docs/components/combobox/) | 18 | Busca, agrupamento, seleção múltipla, valores livres, carregamento remoto. | Digitar com composição de caracteres, invalidar resposta antiga e distinguir termo digitado de valor escolhido. |
| [data-grid](https://webawesome.com/docs/components/data-grid/) | 21 | Busca, colunas fixas ou móveis, hierarquia, detalhe, seleção, paginação e virtualização. | Manter chave, posição de leitura e total de linhas ao ordenar e filtrar. O desenho apresenta somente tabela de consulta. |
| [date-input](https://webawesome.com/docs/components/date-input/) | 04–06 | Entrada com limites, restrições, idioma e envio. | Conservar a data civil ao trocar fuso e conferir nome e valor submetidos após reset. |
| [date-picker](https://webawesome.com/docs/components/date-picker/) | 08 | Intervalo, dois meses, dias vedados e configuração da semana. | Cruzar virada de ano e dia indisponível no interior do intervalo. Anunciar o motivo e permitir recuperação por teclado. |
| [file-input](https://webawesome.com/docs/components/file-input/) | 19, 23 | Múltiplos arquivos, escolha, captura, validação e envio. | Distinguir dois nomes iguais, repetição e cancelamento. A seleção de exemplo não envia arquivo. |
| [rich-text-editor](https://webawesome.com/docs/components/rich-text-editor/) | 09 | Ferramentas, atalhos, Markdown, sugestões, imagens e tabelas. | Alternar leitura e edição sem perder seleção, desfazer colagem e preservar texto legível sem formatação. |
| [video](https://webawesome.com/docs/components/video/) | 10, 11 | Fontes, cartaz, legendas e controles. | Interromper durante a reprodução, recuperar posição e legenda. A prévia apenas troca de quadro. |
| [video-playlist](https://webawesome.com/docs/components/video-playlist/) | 10 | Navegação, item inicial e mudança de item. | Remover o item atual e verificar ordem, foco e ausência de reprodução inesperada. |
| [chart](https://webawesome.com/docs/components/chart/) | 12, 20–22 | Séries mistas, legenda, eixos, temas, dados e extensão. | Alternar modo e conferir correspondência com a tabela. Não tornar a biblioteca de desenho uma dependência compartilhada. |
| [bar-chart](https://webawesome.com/docs/components/bar-chart/) | 12, 22 | Barras, empilhamento, cores e limites. | Comparar série nula, negativa e ausente. Zero deve poder ser distinguido de dado desconhecido. |
| [line-chart](https://webawesome.com/docs/components/line-chart/) | 22 | Várias linhas, área e marcadores. | Identificar lacuna temporal sem sugerir valor observado. Preservar escala em séries de unidade comum. |
| [sparkline](https://webawesome.com/docs/components/sparkline/) | 22 | Tendência compacta em células. | Fornecer intervalo e resumo em texto quando a curva perder resolução. |
| [scatter-chart](https://webawesome.com/docs/components/scatter-chart/) | 22 | Pontos por coordenadas e legenda. | Permitir descobrir pontos coincidentes e as unidades de cada eixo. |
| [bubble-chart](https://webawesome.com/docs/components/bubble-chart/) | 22 | Séries, posição e magnitude. | Explicar a terceira variável e evitar confundir raio com área. Tratar magnitude ausente. |
| [pie-chart](https://webawesome.com/docs/components/pie-chart/) | 22 | Participação em um total. | Recusar participação com denominador nulo ou misto de sinais sem interpretação válida. |
| [doughnut-chart](https://webawesome.com/docs/components/doughnut-chart/) | 20 | Participações ao redor de um centro livre. | Conferir 8 + 6 + 4 = 18. As divisões representam entregas e não a razão 18/24. |
| [polar-area-chart](https://webawesome.com/docs/components/polar-area-chart/) | 22 | Categorias em setores com raios distintos. | Indicar escala e ordem das categorias. Comparar com barras se o usuário precisar de diferenças pequenas. |
| [radar-chart](https://webawesome.com/docs/components/radar-chart/) | 22 | Dimensões, pontos, cores e legenda. | Normalizar escalas de unidades distintas de maneira explícita. Preservar ordem dos eixos entre cenários. |

A [tabela de leitura](https://www.w3.org/WAI/ARIA/apg/patterns/table/) e a [grade interativa](https://www.w3.org/WAI/ARIA/apg/patterns/grid/) requerem modelos de navegação diferentes. A decisão de ativar edição, virtualização ou gestão de foco deve considerar a tarefa real. O quadro 21 não demonstra edição nem virtualização.

Na próxima avaliação conservar os mesmos estímulos e medir o efeito de mudança de versão, tema adicional, carregamento conjunto ou disponibilidade de um controle próprio. Não repetir a mesma série para declarar progresso sem nova evidência.
