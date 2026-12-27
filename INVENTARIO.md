# Inventário de capacidades e limites de comparação

A [reconciliação por fornecedor](https://github.com/Appmite/componentes/blob/dev/ORIGENS.md) amplia o índice histórico abaixo e vincula nomes de origem aos [180 componentes de destino](https://github.com/Appmite/componentes/blob/dev/CATALOGO.md). Verificar a categoria de uso no titular e a classificação de entrega em G3.

Ciclo de 26/12/2026 de [#1](https://github.com/Appmite/RCF-transversal/issues/1) e [Appmite #4](https://github.com/Appmite/Appmite/issues/4). Usar junto do [acervo com versões e hashes](ACERVO.md), da [análise de comportamento](PESQUISA.md) e de [C1 a C8](CONTRATOS.md). As listas abaixo são índices de artefatos publicados. Uma entrada pode ser um utilitário, gancho ou subparte. Não somar entradas como se fossem controles independentes.

## Reconciliação de catálogo e pacote

Comparar o [diretório público Web Awesome](https://webawesome.com/docs/components/) com o pacote 3.16.0. Remover apenas o prefixo wa- do identificador, separar os marcados Pro, ordenar e calcular as duas diferenças de conjuntos. Resultado da coleta de 99 identificadores distintos, com 81 sem selo e 18 marcados. Os 81 sem selo coincidem exatamente com as 81 entradas JS pelo critério abaixo. Nenhum dos 18 restantes ocorre nessas entradas. Isso delimita a inspeção de código da edição pública. A ausência de uma entrada não decide o que uma composição pode fazer.

Identificadores com selo na coleta — bar-chart, bubble-chart, chart, combobox, data-grid, date-input, date-picker, doughnut-chart, file-input, line-chart, pie-chart, polar-area-chart, radar-chart, rich-text-editor, scatter-chart, sparkline, video, video-playlist.

| Capacidade a estudar | Titular e resultado mínimo do equivalente próprio | Evidência que ainda falta |
|---|---|---|
| Gráficos, séries compactas e variações cartesianas, circulares e radiais | componentes deve expor descrição e dados equivalentes, unidades, valores ausentes e seleção por teclado. Appmite reserva a região. | Mesmo conjunto com negativos, empates, vazios e textos longos em baixo contraste simulado, ampliação e tela estreita. |
| Combinação de busca e escolha, datas e arquivos | componentes deve preservar edição, seleção, cancelamento, erro, reset e envio nativo possível. | Conferir fuso na virada do dia, nomes repetidos, IME e resultado obsoleto de consulta. |
| Grade de dados | componentes deve distinguir consulta tabular de edição e seleção. | Ordenar e filtrar com foco estável, cabeçalhos associados, total antes e depois da paginação e alternativa à virtualização. |
| Texto rico | componentes deve garantir edição básica, seleção, histórico e saída legível. | Colar conteúdo formatado, desfazer, refazer e conferir semântica da saída e alternativa textual. |
| Vídeo e lista de reprodução | componentes deve preservar controles, legenda, transcrição, posição e escolha do próximo item. | Interromper a rede, alternar orientação e recuperar sem reprodução inesperada. |

Todas essas famílias permanecem sem paridade comprovada. Registrar diferenças por recurso, inclusive disponibilidade por padrão e por formato. Uma demonstração do invólucro não valida o controle interno.

## Recursos além dos controles

- [Web Awesome Pro](https://webawesome.com/pro) oferece recursos de desenho e composição. Comparar temas e paletas por troca local e contraste, padrões e construtor por possibilidade de modificar a estrutura, kit de design por rastreabilidade dos estados e recursos de equipe por reprodução da mesma revisão. Em docs_site, verificar se o exemplo exportado permanece utilizável fora da ferramenta. Em cdn, comparar acesso direto e consumo local. Nenhuma dependência de conta para o uso básico.
- [Font Awesome](https://fontawesome.com/plans) separa acervos e formas de entrega. Conferir ícone por nome, família, conjunto autorizado e licença do arquivo. Testar glifo indisponível, substituição manual, função acessível sem glifo e custo de apenas um ícone.
- [Tailwind Plus](https://tailwindcss.com/plus) e [loja DaisyUI](https://daisyui.com/store/) servem à análise de padrões editoriais e templates. O acesso ao catálogo restrito não foi comprovado. O pacote Elements não representa a totalidade dos blocos. Uma aplicação equivalente deve permitir remover o tema e recuperar todo o conteúdo em ordem lógica.
- O menu de Zag.js é uma máquina, não uma coleção de telas. Avaliar transições e custo do adaptador. Para Fluent, última alternativa, analisar a navegação pelo pacote específico, pois a entrada agregadora não mede a quantidade de controles. Ver [comparação por cenário](PESQUISA.md).

Por ciclo, confrontar adições, exclusões, mudanças de edição, documentação, manutenção e relatos com a última coleta. Para cada divergência, indicar titular, caso, resultado, limitação e decisão de manter, rever ou descartar. Só declarar cobertura após comparação funcional, visual e de custo nas duas referências de G6. A tabela não concede acesso a código privado nem substitui a avaliação das edições comerciais.

## Índice reproduzível

Listar os membros de cada tgz sem extrair ou executar. Retirar o prefixo package/, aplicar o padrão indicado com correspondência integral, coletar N ou o nome de layout sem extensão, remover duplicados e ordenar preservando caixa. Pastas intermediárias, testes e variações de nomenclatura explicam diferenças de cobertura entre padrões.

### Web Awesome · 81 entradas

Critério — `dist/components/N/N.js`.

accordion, accordion-item, ambiance, animated-image, animation, avatar, badge, breadcrumb, breadcrumb-item, button, button-group, callout, card, carousel, carousel-item, checkbox, checkbox-group, code-highlighter, color-picker, comparison, copy-button, counter, details, dialog, divider, drawer, dropdown, dropdown-item, format-bytes, format-date, format-number, icon, include, input, intersection-observer, known-date, lightbox, lightbox-item, markdown, mutation-observer, number-input, number-ticker, option, otp-input, page, pagination, popover, popup, progress-bar, progress-ring, qr-code, radio, radio-group, random-content, rating, relative-time, resize-observer, scroller, select, skeleton, slider, spinner, split-panel, step, stepper, switch, tab, tab-group, tab-panel, tag, tag-input, textarea, time-input, timeline, timeline-item, toast, toast-item, tooltip, tree, tree-item, zoomable-frame.

### Adobe React Spectrum · 127 entradas

Critério — `dist/exports/N.cjs`.

Accordion, ActionBar, ActionButton, ActionGroup, ActionMenu, AlertDialog, Avatar, Badge, Breadcrumbs, Button, ButtonGroup, Calendar, Checkbox, CheckboxGroup, ColorArea, ColorField, ColorPicker, ColorSlider, ColorSwatch, ColorSwatchPicker, ColorWheel, ComboBox, Content, ContextualHelp, DateField, DatePicker, DateRangePicker, Dialog, DialogContainer, DialogTrigger, Divider, DropZone, FileTrigger, Flex, Footer, Form, Grid, Header, Heading, Icon, IllustratedMessage, Image, InlineAlert, Keyboard, LabeledValue, Link, ListBox, ListView, LogicButton, Menu, MenuTrigger, Meter, NumberField, Picker, ProgressBar, ProgressCircle, Provider, RadioGroup, RangeCalendar, RangeSlider, SearchField, Slider, StatusLight, Switch, TableView, Tabs, TagGroup, Text, TextArea, TextField, TimeField, Toast, ToggleButton, Tooltip, TreeView, View, VisuallyHidden, Well, darkTheme, defaultTheme, index, lightTheme, private/autocomplete/SearchAutocomplete, private/button/ClearButton, private/button/FieldButton, private/card/Card, private/card/CardView, private/card/GalleryLayout, private/card/GridLayout, private/card/WaterfallLayout, private/card/types, private/form/Form, private/icon/Icon, private/icon/Illustration, private/icon/UIIcon, private/label/Field, private/label/HelpText, private/label/Label, private/listbox/ListBoxBase, private/overlays/Modal, private/overlays/OpenTransition, private/overlays/Overlay, private/overlays/Popover, private/overlays/Tray, private/progress/ProgressBarBase, private/provider/Provider, private/slider/SliderBase, private/steplist/StepList, private/textfield/TextFieldBase, private/theme-express/expressTheme, private/utils/BreakpointProvider, private/utils/Slots, private/utils/classNames, private/utils/getWrappedElement, private/utils/styleProps, private/utils/useDOMRef, private/utils/useHasChild, private/utils/useIsMobileDevice, private/utils/useMediaQuery, useAsyncList, useCollator, useDateFormatter, useDragAndDrop, useListData, useLocalizedStringFormatter, useNumberFormatter, useTreeData.

### Material Web · 47 entradas

Critério — `uma pasta/N.js, sem recursão`.

assist-chip, branded-fab, checkbox, chip-set, circular-progress, dialog, divider, elevated-button, elevation, fab, filled-button, filled-field, filled-icon-button, filled-select, filled-text-field, filled-tonal-button, filled-tonal-icon-button, filter-chip, harness, icon, icon-button, input-chip, linear-progress, list, list-item, md-focus-ring, md-typescale-styles, md-typescale-styles.cssresult, menu, menu-item, outlined-button, outlined-field, outlined-icon-button, outlined-select, outlined-text-field, primary-tab, radio, ripple, secondary-tab, select-option, slider, sub-menu, suggestion-chip, switch, tabs, text-button, transform-pseudo-classes.

### DaisyUI · 61 entradas

Critério — `components/N.css`.

alert, aura, avatar, badge, breadcrumbs, button, calendar, card, carousel, chat, checkbox, collapse, countdown, diff, divider, dock, drawer, dropdown, fab, fieldset, fileinput, filter, footer, hero, hover3d, hovergallery, indicator, input, kbd, label, link, list, loading, mask, megamenu, menu, mockup, modal, navbar, otp, progress, radialprogress, radio, range, rating, select, skeleton, stack, stat, status, steps, swap, tab, table, textarea, textrotate, timeline, toast, toggle, tooltip, validator.

### Shoelace · 58 entradas

Critério — `dist/components/N/N.js`.

alert, animated-image, animation, avatar, badge, breadcrumb, breadcrumb-item, button, button-group, card, carousel, carousel-item, checkbox, color-picker, copy-button, details, dialog, divider, drawer, dropdown, format-bytes, format-date, format-number, icon, icon-button, image-comparer, include, input, menu, menu-item, menu-label, mutation-observer, option, popup, progress-bar, progress-ring, qr-code, radio, radio-button, radio-group, range, rating, relative-time, resize-observer, select, skeleton, spinner, split-panel, switch, tab, tab-group, tab-panel, tag, textarea, tooltip, tree, tree-item, visually-hidden.

### Snice · 12 entradas

Critério — `arquivo layout-*.js, deduplicado entre adaptadores`.

layout-auth-split, layout-blog, layout-card, layout-centered, layout-dashboard, layout-docs, layout-fullscreen, layout-landing, layout-master-detail, layout-minimal, layout-sidebar, layout-split.

### 42 UI Kit · 108 entradas

Critério — `diretório dist/components/N`.

accordion, action-icon, alert, ambient-background, anchor, app-shell, aspect-ratio, autocomplete, avatar, badge, breadcrumb, button, button-group, button-multi-select, button-select, calendar, calendar-heatmap, camera, card, carousel, chart, checkbox, choice-card-group, circular-progress, clipboard, code, code-block, collapse, combobox, combobox-list, compare, container, data-list, data-table, date-picker, divider, download-button, drawer, empty-state, field, fieldset, figure, file-item, file-preview, file-queue-summary, file-trigger, file-upload, flex, gallery, geodesic, grid, hover-card, image, image-cropper, indicator, input, kbd, lightbox, mark, menu, modal, multi-combobox-list, multi-select, nav-link, navigation-progress, notification, number-input, overlays, pagination, password-input, phone-input, photo-capture, pill, pills-input, pin-input, popover, progress, prose, radio-group, rating, schedule, scroll-area, segment-group, select, skeleton, slider, spinner, splitter, spotlight, steps, switch, table, table-of-contents, tabs, tags-input, text, text-input, textarea, theme-icon, theme-script, time-input, timeline, title, tooltip, tour, tree, tree-multi-select, tree-select.

## Especificação consolidada da revisão 05

Consultar o [catálogo por nome](https://github.com/Appmite/componentes/blob/dev/CATALOGO.md) e os [contratos por ID](https://github.com/Appmite/componentes/blob/dev/especificacoes/README.md). A coleta adicional está no [acervo de declarações](ACERVO-05.md). Os [índices técnicos](https://github.com/Appmite/componentes/blob/dev/especificacoes/evidencias/README.md) separam opções, nomes e padrões observados dos requisitos próprios. Os [18 itens de edição comercial](https://github.com/Appmite/componentes/blob/dev/especificacoes/AMPLIADO.md) compõem dez fichas de destino, sem edição comercial separada no projeto. Os [casos de regressão](https://github.com/Appmite/componentes/blob/dev/especificacoes/CASOS.md) complementam as provas, sem homologação automática.
