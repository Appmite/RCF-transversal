# Pesquisa de interoperabilidade · ciclo de 26/12/2026

As referências são comparadas por função. [Acervo e versões](ACERVO.md) · [critérios C1 a C8](CONTRATOS.md) · [medição por entrada](OTIMIZACAO.md). O estudo combina inspeção de fontes distribuídas, especificações, relatos de campo e ensaios do legado. Revisão de fonte permite identificar decisões e riscos. Não equivale a homologação da biblioteca em navegador.

## Sistemas, controles e experiências de uso

| Referência e evidência | Vantagem e limite | Decisão e caso de regressão |
|---|---|---|
| [Web Awesome](https://webawesome.com/docs/components/dropdown/) 3.16.0, dist/chunks/chunk.DXTFJTZJ.js | Filtra itens desabilitados, distingue submenus, trata Escape no painel superior e devolve o foco. A composição de árvores muda o caminho do evento. | C2/C4. Abrir painel dentro de outro controle, navegar sem mouse e selecionar uma vez. Ver [#1270](https://github.com/shoelace-style/webawesome/issues/1270) e [toque demorado em PWA](https://github.com/shoelace-style/webawesome/issues/2409). |
| [Adobe Spectrum](https://react-spectrum.adobe.com/react-aria/Button.html), ActionMenu.cjs e React Aria Button.cjs | Separação entre estado de abertura, intenção e primitivas de interação. O comportamento de React é custo de adaptador. | C1/C5/C7. Manter seleção confirmada durante edição. Testar teclado móvel e opções fora da janela em [#4080](https://github.com/adobe/react-spectrum/issues/4080) e [discussão 7515](https://github.com/adobe/react-spectrum/discussions/7515). |
| [Material Web](https://github.com/material-components/material-web) 2.5.0, menu/internal/menu.js | Busca incremental e foco por tecla são úteis para listas longas. A implementação web informa manutenção restrita. A especificação visual Material 3 e a biblioteca têm ciclos diferentes. | C2/C7. Avaliar busca com acentos, composição de caracteres e menu dentro de outro, sem tornar um intervalo do fornecedor uma constante global. |
| [Tailwind CSS](https://tailwindcss.com/docs/responsive-design) 4.3.5, theme.css, e [Plus](https://tailwindcss.com/plus) | Tokens e faixas de largura são úteis na autoria. Catálogo comercial requer acesso próprio. | C6/C8. Conferir classe escolhida em execução e CSS final sem exigir compilador no navegador. Não confundir kit visual com contrato de eventos. |
| [DaisyUI](https://daisyui.com/components/dropdown/) 5.8.3, components/dropdown.css | Posicionamento, foco e popover com CSS. A aparência aberta não garante semântica ou navegação por setas. | C2/C5. Diferenciar divulgação de links e menu de comandos. Testar clique externo e Tab sem JS. |
| [Zag.js](https://zagjs.com/components/react/menu) 1.49.5, dist/menu.machine.js | Explicita foco do menu, pai e acionador e item ativo. A máquina requer coordenação de eventos. | C1/C2. Usar por adaptador quando necessário. Um acionador não pode reagir duas vezes ao mesmo fechamento. |
| [Shoelace](https://shoelace.style/components/dropdown) 2.20.1, dist/chunks/chunk.C56A5M6T.js | Home, End e setas dirigem a seleção inicial. O foco depende da composição e do momento de abertura. | C2/C3. Repetir abertura após mudar disabled em execução. Ver [#1472](https://github.com/shoelace-style/shoelace/issues/1472) e [#766](https://github.com/shoelace-style/shoelace/issues/766). |
| [Fluent 2](https://fluent2.microsoft.design/components/web/react/core/nav/usage), última referência, useNav.cjs | Distingue categorias abertas e item selecionado. A transição de navegação lateral para sobreposição economiza espaço. | C4/C6. Reaproveitar a estratégia, medir a largura do contêiner e não copiar um limiar da tela. |

### Caso comparável · o mesmo menu em duas gerações

Amostra estática reproduzível no acervo. Conferir o arquivo dropdown de cada pacote em dist/components, seguir seu import para os chunks acima e percorrer o ramo de ArrowDown, Escape, Tab e recuperação do acionador. Shoelace escolhe primeiro ou último item conforme a tecla e trata fechamento com ou sem CloseWatcher. Web Awesome explicita painel superior, encaminhamento ao submenu e tratamento de itens desabilitados. O contrato próprio deve explicitar o dono do foco a cada nível, mesmo sem um fornecedor escolhido. Rodar o roteiro posterior com primeiro item desabilitado, remoção do item ativo, submenu à esquerda em RTL, acionador removido e painel em contêiner estreito. A equivalência dinâmica entre versões continua por demonstrar. Os relatos citados motivam ensaios, sem presumir defeitos nas versões atuais.

## Dez ambientes, um ponto de entrega por consumidor

| Ambiente e referência oficial | Fronteira de integração | Falha a induzir |
|---|---|---|
| [React](https://react.dev/reference/react/useEffect) | Sincronizar recursos na montagem e limpar ao trocar dependência. | Montagem dupla de desenvolvimento não duplica assinaturas. |
| [Preact](https://preactjs.com/guide/v10/web-components/) | Conferir se o dado atravessa como propriedade ou atributo e preservar o nome real do evento. | Objeto complexo não vira cadeia opaca. Revalidar na versão efetiva do consumidor. |
| [Angular](https://angular.dev/guide/components/lifecycle) | Registrar conexão após criação do contexto e liberar no encerramento da instância. | Resposta após destruição não atualiza a vista. |
| [Vue](https://vuejs.org/guide/extras/web-components.html) | Distinguir elemento nativo do adaptador e controlar props, eventos e slots. | Testar custom element pré-registrado e reconexão. |
| [Svelte](https://svelte.dev/docs/svelte/lifecycle-hooks) | Separar inicialização dependente do DOM de renderização no servidor. | Desmontar enquanto aguarda um recurso. |
| [Next.js](https://nextjs.org/docs/app/getting-started/server-and-client-components) | Transportar dados serializáveis entre servidor e cliente. Ação interativa fica na fronteira cliente. | Comprovar hidratação sem segunda renderização destrutiva. |
| [Nuxt](https://nuxt.com/docs/4.x/guide/concepts/nuxt-lifecycle) | Separar preparação do servidor e hooks do cliente. | Primeira visita e navegação interna não repetem recurso já próprio do ambiente. |
| [SvelteKit](https://svelte.dev/docs/kit/page-options) | Distinguir página pré-renderizada, SSR e CSR por rota. | Recarregar rota profunda sem adotar uma hipótese global de SSR. |
| [Astro](https://docs.astro.build/en/reference/directives-reference/) | Uma ilha pronta não implica prontidão das demais. | Uma ilha adiada permanece fora do conjunto essencial até ser escolhida. |
| [Vite](https://vite.dev/guide/build.html) | Build e entradas de biblioteca são uma opção de autoria. | Testar também HTML direto sem servidor de desenvolvimento, aliases ou resolução transitiva. |

## Da evidência à regra

- **C1/C2.** [Custom elements](https://html.spec.whatwg.org/multipage/custom-elements.html) fornecem ciclo nativo. Uma fachada de biblioteca só se justifica por diferenças verificáveis do consumidor. Para [botão de menu](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/) e [divulgação](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation/), usar o modelo de teclado correspondente à ação.
- **C3/C4.** Comparar DOM leve, [encapsulamento](https://www.w3.org/TR/css-scoping-1/) e [cascata](https://www.w3.org/TR/css-cascade-5/) com os mesmos estilos externos. Duas regras em camadas distintas ainda podem selecionar o mesmo elemento. Uma fronteira de sombra não resolve o ciclo de vida de um listener global. Testar os dois sentidos.
- **C5.** Comparar a lista de entradas segundo [HTML](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html) com o anúncio do [checkbox misto](https://www.w3.org/WAI/ARIA/apg/patterns/checkbox/) e o foco da [combobox](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/). A informação visual não substitui a serialização.
- **C6.** [Dimensionamento intrínseco](https://www.w3.org/TR/css-sizing-3/), [grid](https://www.w3.org/TR/css-grid-2/) e [contenção](https://www.w3.org/TR/css-contain-3/) tratam regiões locais. [Media queries](https://www.w3.org/TR/mediaqueries-5/) continuam apropriadas a condições do dispositivo. Um filho de 320 em janela de 1280 é o controle negativo do breakpoint global.
- **C7.** [Propriedades lógicas](https://www.w3.org/TR/css-logical-1/), [cores forçadas](https://www.w3.org/TR/css-color-adjust-1/), [ECMA-402](https://tc39.es/ecma402/), [WCAG 2.2](https://www.w3.org/TR/WCAG22/) e [WAI-ARIA](https://www.w3.org/TR/wai-aria-1.2/) respondem a problemas distintos. Verificar navegação e anúncio do valor, não só atributos.
- **C8.** A [medição E1](OTIMIZACAO.md) mostra o custo de uma dependência compartilhada no uso individual. A classificação de suporte deve ser feita por entrada e perfil. Não inferir o desempenho de um framework a partir do outro.

A [repetição no navegador](COMPARACAO.md) cobre abertura, foco, fechamento e custo dos módulos nas duas distribuições. Acrescenta os 18 casos avançados por referência pública.
