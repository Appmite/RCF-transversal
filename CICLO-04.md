# Revisão de arquitetura, experiência e migração

A [matriz de impacto](IMPACTO.md) fixa as sete bases. Esta revisão complementa o [ciclo anterior](CICLO-03.md). As onze issues permanecem abertas. A entrega acrescenta contratos e protótipos, transfere arquivos existentes e organiza o escopo para desenvolvimento futuro.

## Decisão por issue

| Issue | Evidência e decisão | Limite de aceite |
|---|---|---|
| [Appmite 1](https://github.com/Appmite/Appmite/issues/1) | [Percurso de composição](https://github.com/Appmite/Appmite/blob/dev/docs/contrato-visual.md) especifica item isolado, agrupamento, perfil estrito, duas regiões independentes e direção. | A montagem ainda aceita combinações inválidas e altera entradas. Exigir os casos negativos no consumidor. |
| [Appmite 2](https://github.com/Appmite/Appmite/issues/2) | [Estúdio](https://github.com/Appmite/Appmite/blob/dev/docs/prototipos/estudio/README.md) com 636 nomes revistos e 3.396 links. | A navegação observada não substitui revisão assistiva e aprovação do conjunto. O limite do plano do Figma permanece registrado. |
| [Appmite 3](https://github.com/Appmite/Appmite/issues/3) | C5.1 separa recuperação de campo e de operação. O ensaio do gerador de tema falhou mesmo isolando o hook. | Demonstrar fluxo completo com e sem opcional, nos quatro contextos. |
| [Appmite 4](https://github.com/Appmite/Appmite/issues/4) | C1.1 recebeu o §11. Origem dos controles e do material de estudo identificada. Publicação seletiva separada de portal e site. | Autonomia, compatibilidade, governança gerenciada, endereços de Pages e release continuam sem prova conjunta. |
| [Appmite 6](https://github.com/Appmite/Appmite/issues/6) | [Sass recuperado](https://github.com/Appmite/componentes/blob/dev/acervo/6c4449e/README.md) e [formulários](https://github.com/Appmite/componentes/blob/dev/docs/prototipos/ampliacao/README.md) pertencem a componentes. | Resolver ciclo MenuX e NavIcon, falha de compilação e contaminação do formulário antes do corte físico. |
| [Appmite 7](https://github.com/Appmite/Appmite/issues/7) | Direção por região e perfis de composição mantêm a [galeria](https://github.com/Appmite/Appmite/blob/dev/docs/variantes.svg) aberta a soluções distintas. | Reproduzir as variantes e uma inédita sem dependência de código privado nem perda de foco. |
| [RCF 1](https://github.com/Appmite/RCF-transversal/issues/1) | [180 componentes](https://github.com/Appmite/componentes/blob/dev/CATALOGO.md) e [17 recortes de referência](https://github.com/Appmite/componentes/blob/dev/ORIGENS.md), com os 18 nomes Pro reconciliados. | Catálogo não prova paridade, avaliação de cada comportamento, custo ou demonstração interativa por formato. |
| [RCF 2](https://github.com/Appmite/RCF-transversal/issues/2) | C7.1 fixa tema, modo, escopo e identidade. Os 288 quadros receberam nova triagem de leitura. | Obter aprovação explícita dos esboços antes dos protótipos individuais. Não contar quadros de conjunto como cobertura dos 180 itens. |
| [RCF 3](https://github.com/Appmite/RCF-transversal/issues/3) | Um formulário ampliado preservou geometria em 320 px nos quatro desenhos transferidos. | A ampliação geral colide nos desenhos fixos. Repetir reflow, zoom real e adaptação de cada região e item. |
| [RCF 6](https://github.com/Appmite/RCF-transversal/issues/6) | Os critérios de CDN distinguem categoria de uso, formato, compatibilidade e versão. | Matriz de consumo por ID e artefatos independentes pendentes. Não declarar suporte pelo arquivo fonte. |
| [Boothtml 1](https://github.com/Appmite/boothtml/issues/1) | [674 caminhos identificados](https://github.com/Appmite/boothtml/blob/dev/DIAGNOSTICO.md) e limites de responsabilidade por diagnóstico. | Ainda há URLs divergentes, entrega prematura e aceitação de resposta de erro. Provar prontidão pelo consumidor e revisar proveniência. |

## Estudos de caso e decisões

### Escolher uma ação ou encontrar um destino

[Web Awesome](https://webawesome.com/docs/components/dropdown/) admite acionador em slot. [React Aria](https://react-aria.adobe.com/Menu) compõe acionador e menu. [Radix](https://www.radix-ui.com/primitives/docs/components/dropdown-menu) separa valor inicial, estado controlado e pedido de mudança. [Shoelace](https://shoelace.style/components/dropdown) distingue painel e acionador. O [exemplo de navegação WAI](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation/) mantém semântica de links.

Para o Appmite, expor primeiro a intenção. Links usam divulgação navegável por Tab. Comandos têm acionador, coleção e modelo próprio de teclado. O controle detém o estado autônomo ou aguarda confirmação externa. NavIcon só contrata geometria do painel. Essa divisão evita exigir o layout para usar um menu, evita duas fontes de estado e preserva a escolha de integração. A contraprova é o [radio de escopo compartilhado](https://github.com/Appmite/componentes/blob/dev/ENSAIO-FORMULARIO.md) que interfere no envio. Testar dois menus no mesmo formulário, recusa de abertura e reativação sem alteração dos dados.

### Corrigir o erro sem perder a tarefa

[GOV.UK](https://design-system.service.gov.uk/components/error-summary/) combina resumo focalizado e indicação local. A [WAI](https://www.w3.org/WAI/tutorials/forms/notifications/) também descreve foco na primeira entrada inválida. [Carbon](https://carbondesignsystem.com/components/form/usage/) trata o impacto da mensagem na geometria da linha. Para uma única data, a correção local economiza uma parada. Em seções distantes, um índice de erros reduz procura e permite retorno. Essa escolha é uma hipótese a medir por tempo até correção, perda de dados e número de retornos. Não deslocar foco durante digitação. Separar o evento técnico dos dados do consumidor conforme [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) e C1.1.

### Tema portátil e apresentação

O [Resolver do Design Tokens Community Group](https://www.designtokens.org/tr/2025.10/resolver/) permite combinar contextos. Adotar a separação sem exigir sua ferramenta ou formato no cliente. O [Sass](https://sass-lang.com/documentation/at-rules/use/) inclui estilos dos módulos carregados. A cadeia histórica gerou 986 bytes inteiramente de tema e mudou a cor externa. Em outra rota, o hook atual produziu uma chave delimitadora para treze nomes distintos. Uma restauração global agravaria o isolamento sem resolver o gerador. Exigir nomes por função, prova do mapeamento de build, limites por escopo e comparação nas duas ordens de carga.

### Acesso, densidade e direção

[Propriedades lógicas do CSS](https://www.w3.org/TR/css-logical-1/) fundamentam início e fim por região. A compatibilidade dos nomes físicos permanece no perfil legado. Ensaiar filho RTL dentro de pai LTR sem inverter a ordem do teclado. Verificar [nome e rótulo](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html), [área de acionamento e exceções](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html), [foco não encoberto](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html) e [reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) separadamente. Os testes geométricos não substituem ensaio de voz, teclado móvel, leitor de tela e usuários reais.

## Saldo da transferência

Comparar objetos de arquivo de HEAD entre os sete projetos, excluindo .agents, .github e arquivos de raiz LICENSE, README.md, .gitignore, agents.local.md, AGENTS.md e RCF.md. Restam sete identidades entre repositórios. Quatro módulos dos controles e common têm origem congelada e caminho legado. Cores e themes pertencem à reconstrução histórica, sem uso ativo no destino. Os quatro SVGs de formulário ficaram apenas no titular. Restaurar o conjunto do estudo a partir de Appmite 31f1ea8 se houver divergência. Consultar o anexo C1.1 para o texto integral migrado. Igualdade de objetos não detecta equivalência semântica entre arquivos diferentes.

A prioridade técnica para eventual implementação é demonstrar compilação e isolamento primeiro, desfazer as dependências circulares e verificar dados, foco, adaptação e autonomia antes de retirar fachadas. O catálogo amplia a meta futura. Não oferece motivo para instalar o conjunto inteiro, ativar scripts, mudar infraestrutura, publicar ou encerrar automaticamente as issues.
