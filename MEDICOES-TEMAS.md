# Estudo G6 · qual o custo da liberdade de tema?

**Decisão de projeto.** Manter o dicionário completo na autoria. Compartilhar por função semântica no escopo do consumidor e reservar exceções locais para necessidades demonstradas. Não materializar na raiz as variações de 180 itens nem obrigar uma folha separada por item. Para um tema fixo, declarar valores diretamente ainda pode ser menor. As interfaces públicas de troca, isolamento e adaptação continuam obrigatórias. Este estudo verifica alternativas em laboratório. Não homologa nenhum target.

## Arquivos existentes

Ler o membro indicado de cada tarball do [acervo](ACERVO.md), conferir SHA-512 e inspecionar sem executar o pacote. Node 22.21.0, PostCSS 8.5.6, compressão local padrão do Node por membro. Contar cada declaração de propriedade personalizada e cada nome distinto, inclusive sob outras condições. Imports não foram expandidos. O custo da árvore transitiva não pode ser inferido da folha de entrada.

| Distribuição e membro | Bytes | gzip | Brotli | Imports | Declarações de variáveis | Nomes |
|---|---:|---:|---:|---:|---:|---:|
| Web Awesome 3.16.0 · dist/styles/themes/awesome.css | 25117 | 4311 | 3511 | 3 | 252 | 184 |
| Web Awesome · dist/styles/color/palettes/base.css | 2754 | 670 | 571 | 2 | 20 | 20 |
| Shoelace 2.20.1 · dist/themes/light.css | 19536 | 4272 | 3179 | 0 | 390 | 390 |
| Shoelace · dist/themes/dark.css | 19432 | 4213 | 3119 | 0 | 390 | 390 |
| DaisyUI 5.8.3 · theme/light.css | 1156 | 471 | 390 | 0 | 28 | 28 |
| DaisyUI · theme/dark.css | 1186 | 487 | 421 | 0 | 28 | 28 |
| Timeless UI 0.2.0 · dist/css/themes/atmosphere.css | 2613 | 786 | 615 | 45 | 0 | 0 |
| Timeless UI · dist/css/themes/atmosphere/button.css | 6844 | 1272 | 1080 | 0 | 74 | 13 |
| Open Props 1.7.23 · colors.min.css | 4464 | 1732 | 1269 | 0 | 247 | 247 |
| Open Props · borders.min.css | 1285 | 380 | 337 | 0 | 29 | 29 |

Comparando valores escritos de chaves iguais, 177 de 390 permanecem idênticos entre os modos do Shoelace e 22 de 28 no DaisyUI. O segundo caso inclui largura de borda, raios e tamanhos. Resolver a diferença na autoria é promissor. Igualdade textual de um alias não comprova igualdade do valor calculado. Reavaliar referências transitivas e redefinir todos os papéis necessários ao entrar em outro escopo. Uma base com 45 imports também mostra por que um arquivo pequeno pode ser apenas um índice.

## Experimento sintético sem alteração do produto

N representa 1, 2, 12, 42 ou 180 seletores artificiais. M representa 1, 2 ou 4 combinações visuais carregadas. O último caso corresponde a dois temas claros e escuros. Uma só combinação é controle de custo e não certifica G5. Gerar somente em memória. Medir UTF-8 antes e depois de Lightning CSS 1.30.2 com minificação e sem alvos adicionais. gzip e Brotli usam os padrões do Node, sempre após escolher a representação medida. Nenhuma amostra constitui transferência observada.

| Caso | Modelo comparado | Definições de variáveis |
|---|---|---|
| D | Repetir os valores por seletor descendente de cada contexto. | 0 |
| R | Emitir valores próprios por item para todos os 180 itens, ainda que apenas um tenha regras de consumo. | 180 × (4 + 4M) |
| S | Emitir valores próprios somente para os itens selecionados. | N × (4 + 4M) |
| G | Compartilhar oito papéis. Geometria comum, quatro cores por contexto. | 4 + 4M |
| L | G com consulta de uma exceção nominada por item antes da espessura comum. | 4 + 4M, mais uma consulta com reserva por seletor |

**Decisões mensuráveis**

- Para um item em quatro contextos, R ocupa 72.976 bytes contra 548 de G. G custa 236 bytes Brotli antes da minificação e D custa 163. Uma variável por si só não é economia. D também falhou no caso aninhado abaixo.
- Para 180 seletores homogêneos e quatro contextos, G cai de 37.243 para 1.622 bytes quando o otimizador consegue agrupar corpos idênticos. Em L uma exceção latente por item impede esse agrupamento. A saída fica em 40.483 bytes e 822 Brotli contra 396 Brotli de G. Não oferecer uma cadeia de reservas exclusiva em cada uso sem demanda.
- Ao diferenciar cada corpo por uma dimensão, a mesma comparação minificada passa a 41.095 contra 44.335 bytes e 753 contra 948 Brotli. A magnitude da economia depende do padrão real de repetição. Em D a minificação deixa o total bruto desse caso inalterado, mas aumenta Brotli de 1.959 para 2.130. Medir as duas representações.
- Em G com quatro contextos homogêneos e 180 itens, a soma Brotli por partes antes da minificação foi 734 contra 569 no arquivo único. A última parte de cor isolada exigiu 72. Separar pode compensar em revisitas com base em cache ou quando só um tema é escolhido. O dado não inclui cabeçalhos, latência, dependências nem falha. Não impor divisão universal.

### Procedimento para repetição

Usar uma classe de escopo q, classes t0 a t3 e classes c001 a c180 em ordem numérica. Sem espaços salvo o combinador descendente em D. Sem ponto e vírgula final. Em ordem, medir color, background-color, border-color, outline-color, border-width, border-radius, padding e gap. Os nomes levam prefixo --q-, o índice de três dígitos e hífen somente para valores próprios, e o sufixo fg, bg, edge, ring, line, radius, inset ou gap. Em L apenas a consulta inicial da largura usa o nome próprio, com reserva direta para o nome compartilhado. Sem espaço após a vírgula.

| Contexto | fg | bg | edge | ring |
|---|---|---|---|---|
| t0 | #142030 | #f0f2f4 | #466482 | #705290 |
| t1 | #f0f2f4 | #142030 | #a6b8c2 | #ddaeff |
| t2 | #312213 | #fff1dc | #795635 | #276058 |
| t3 | #fff1dc | #312213 | #ccb48d | #88decb |

Dimensões literais de ensaio em rem, escritas .0625, .375, .75 e .5 respectivamente. Não são padrões de produto. Em D produzir um trecho por contexto contendo os N seletores. Nos demais, primeiro um trecho com os quatro papéis geométricos por índice aplicável no escopo q e os N consumidores, depois um trecho com quatro cores por índice para cada t. Concatenar sem delimitador adicional. Na segunda série acrescentar ao final de cada consumidor uma largura mínima lógica em ch de valor igual ao índice. Não alterar os papéis. Na série com exceções, duplicar a espessura para índices múltiplos de dez. S modifica o valor próprio, G acrescenta uma declaração direta e L define somente a exceção usada.

### Série homogênea

Decl. inclui as definições de variáveis. br separado soma os trechos comprimidos separadamente antes da minificação. br último considera somente o último trecho na mesma condição. ¹ Primeiros 12 dígitos hexadecimais do SHA-256 da concatenação inicial, para conferir a reprodução.

| N | M | Caso | Decl. | Var. | CSS | gzip | br | mín. | mín. gzip | mín. br | br separado | br último | SHA-256¹ |
|---:|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 1 | D | 8 | 0 | 161 | 133 | 102 | 161 | 133 | 102 | 102 | 102 | 13bb791e1e06 |
| 1 | 1 | R | 1448 | 1440 | 29764 | 3653 | 1585 | 29764 | 3653 | 1585 | 1630 | 725 | 9f5378e7758b |
| 1 | 1 | S | 16 | 8 | 408 | 204 | 189 | 408 | 204 | 189 | 198 | 62 | 993f9dd1b04f |
| 1 | 1 | G | 16 | 8 | 344 | 199 | 180 | 344 | 199 | 180 | 210 | 66 | fa6fb6e2fa6d |
| 1 | 1 | L | 16 | 8 | 362 | 206 | 187 | 362 | 206 | 187 | 216 | 66 | 5b570a8d91e4 |
| 1 | 2 | D | 16 | 0 | 322 | 160 | 128 | 322 | 162 | 121 | 205 | 103 | 6f41063886f2 |
| 1 | 2 | R | 2168 | 2160 | 44168 | 5339 | 2214 | 44168 | 5339 | 2214 | 2352 | 722 | 6de0485fe72e |
| 1 | 2 | S | 20 | 12 | 492 | 227 | 207 | 492 | 227 | 207 | 266 | 68 | f41bf445cc7d |
| 1 | 2 | G | 20 | 12 | 412 | 222 | 198 | 412 | 222 | 198 | 282 | 72 | aac20abc6282 |
| 1 | 2 | L | 20 | 12 | 430 | 230 | 207 | 430 | 230 | 207 | 288 | 72 | 76dea1b6ddc3 |
| 1 | 4 | D | 32 | 0 | 644 | 211 | 163 | 644 | 212 | 160 | 409 | 102 | 37cfd57484f6 |
| 1 | 4 | R | 3608 | 3600 | 72976 | 8703 | 3583 | 72976 | 8703 | 3583 | 3802 | 725 | 30d3acb85ea3 |
| 1 | 4 | S | 28 | 20 | 660 | 273 | 240 | 660 | 273 | 240 | 393 | 64 | c0d904b329a3 |
| 1 | 4 | G | 28 | 20 | 548 | 266 | 236 | 548 | 266 | 236 | 421 | 72 | 16934aa8d5f5 |
| 1 | 4 | L | 28 | 20 | 566 | 275 | 246 | 566 | 275 | 246 | 427 | 72 | 79f1fbaa7609 |
| 2 | 1 | D | 16 | 0 | 322 | 142 | 107 | 171 | 138 | 109 | 107 | 107 | 2e709762a497 |
| 2 | 1 | R | 1456 | 1440 | 30001 | 3687 | 1608 | 30001 | 3687 | 1608 | 1644 | 725 | 1f3ae5eea7dd |
| 2 | 1 | S | 32 | 16 | 809 | 255 | 219 | 809 | 255 | 219 | 249 | 79 | 1d621f82eca5 |
| 2 | 1 | G | 24 | 8 | 549 | 205 | 186 | 350 | 204 | 184 | 214 | 66 | e31b7148d99e |
| 2 | 1 | L | 24 | 8 | 585 | 215 | 193 | 585 | 215 | 193 | 223 | 66 | 40ee9b96f2a6 |
| 2 | 2 | D | 32 | 0 | 644 | 170 | 134 | 342 | 170 | 133 | 214 | 107 | 76c68d1399b8 |
| 2 | 2 | R | 2176 | 2160 | 44405 | 5373 | 2237 | 44405 | 5373 | 2237 | 2366 | 722 | 7f525bc8e15c |
| 2 | 2 | S | 40 | 24 | 973 | 287 | 251 | 973 | 287 | 251 | 334 | 85 | 2d4917fab0af |
| 2 | 2 | G | 28 | 12 | 617 | 228 | 206 | 418 | 228 | 206 | 286 | 72 | cfefdd28f977 |
| 2 | 2 | L | 28 | 12 | 653 | 239 | 217 | 653 | 239 | 217 | 295 | 72 | ac4fd2f97419 |
| 2 | 4 | D | 64 | 0 | 1288 | 227 | 180 | 684 | 226 | 172 | 426 | 105 | 7f8d1f566611 |
| 2 | 4 | R | 3616 | 3600 | 73213 | 8740 | 3567 | 73213 | 8740 | 3567 | 3816 | 725 | ae6e83fd1ffb |
| 2 | 4 | S | 56 | 40 | 1301 | 356 | 300 | 1301 | 356 | 300 | 490 | 80 | 364b03dae601 |
| 2 | 4 | G | 36 | 20 | 753 | 273 | 244 | 554 | 271 | 242 | 425 | 72 | b58b0611bd8c |
| 2 | 4 | L | 36 | 20 | 789 | 283 | 257 | 789 | 283 | 257 | 434 | 72 | 17f47d051d29 |
| 12 | 1 | D | 96 | 0 | 1932 | 173 | 129 | 271 | 159 | 115 | 129 | 129 | 07a12d4401bd |
| 12 | 1 | R | 1536 | 1440 | 32371 | 3995 | 1719 | 32371 | 3995 | 1719 | 1758 | 725 | b7f21b706bd5 |
| 12 | 1 | S | 192 | 96 | 4819 | 699 | 440 | 4819 | 699 | 440 | 466 | 121 | 8caaf89158d9 |
| 12 | 1 | G | 104 | 8 | 2599 | 239 | 209 | 410 | 227 | 199 | 232 | 66 | b7ce4ba810cd |
| 12 | 1 | L | 104 | 8 | 2815 | 279 | 240 | 2815 | 279 | 240 | 271 | 66 | 79a5b4ed7cfe |
| 12 | 2 | D | 192 | 0 | 3864 | 228 | 175 | 542 | 211 | 150 | 259 | 130 | 1a41db1a167c |
| 12 | 2 | R | 2256 | 2160 | 46775 | 5703 | 2377 | 46775 | 5703 | 2377 | 2480 | 722 | 582fe5b7ab7f |
| 12 | 2 | S | 240 | 144 | 5783 | 825 | 511 | 5783 | 825 | 511 | 592 | 126 | 80ff517bd2e2 |
| 12 | 2 | G | 108 | 12 | 2667 | 261 | 241 | 478 | 248 | 220 | 304 | 72 | 4a68eb3948cc |
| 12 | 2 | L | 108 | 12 | 2883 | 300 | 266 | 2883 | 300 | 266 | 343 | 72 | beddc81b4db7 |
| 12 | 4 | D | 384 | 0 | 7728 | 338 | 253 | 1084 | 307 | 198 | 518 | 130 | a26978b5f41c |
| 12 | 4 | R | 3696 | 3600 | 75583 | 9077 | 3674 | 75583 | 9077 | 3674 | 3930 | 725 | 411f37fd5587 |
| 12 | 4 | S | 336 | 240 | 7711 | 1076 | 641 | 7711 | 1076 | 641 | 847 | 125 | 83922ed89626 |
| 12 | 4 | G | 116 | 20 | 2803 | 306 | 277 | 614 | 293 | 260 | 443 | 72 | 0a6f72a2fe96 |
| 12 | 4 | L | 116 | 20 | 3019 | 347 | 307 | 3019 | 347 | 307 | 482 | 72 | fc1f8217ed98 |
| 42 | 1 | D | 336 | 0 | 6762 | 259 | 181 | 571 | 212 | 149 | 181 | 181 | 7624ce4e5adb |
| 42 | 1 | R | 1776 | 1440 | 39481 | 4832 | 2013 | 39481 | 4832 | 2013 | 2051 | 725 | 7bf62c2fd554 |
| 42 | 1 | S | 672 | 336 | 16849 | 1976 | 973 | 16849 | 1976 | 973 | 996 | 233 | 0947a2233e2c |
| 42 | 1 | G | 344 | 8 | 8749 | 334 | 275 | 590 | 280 | 225 | 293 | 66 | 69589720ec48 |
| 42 | 1 | L | 344 | 8 | 9505 | 455 | 341 | 9505 | 455 | 341 | 363 | 66 | 372e2e42dff6 |
| 42 | 2 | D | 672 | 0 | 13524 | 397 | 267 | 1142 | 322 | 185 | 359 | 178 | e3b0f16e6059 |
| 42 | 2 | R | 2496 | 2160 | 53885 | 6567 | 2664 | 53885 | 6567 | 2664 | 2773 | 722 | dd13d4986d3d |
| 42 | 2 | S | 840 | 504 | 20213 | 2371 | 1170 | 20213 | 2371 | 1170 | 1229 | 233 | de1b672a7fea |
| 42 | 2 | G | 348 | 12 | 8817 | 357 | 293 | 658 | 302 | 247 | 365 | 72 | 7f34e2cce724 |
| 42 | 2 | L | 348 | 12 | 9573 | 480 | 367 | 9573 | 480 | 367 | 435 | 72 | c63283da2eed |
| 42 | 4 | D | 1344 | 0 | 27048 | 666 | 442 | 2284 | 526 | 262 | 715 | 179 | 6ba86ec72eea |
| 42 | 4 | R | 3936 | 3600 | 82693 | 9991 | 3969 | 82693 | 9991 | 3969 | 4223 | 725 | b3ab819c81d6 |
| 42 | 4 | S | 1176 | 840 | 26941 | 3154 | 1483 | 26941 | 3154 | 1483 | 1694 | 233 | ea3502e0326f |
| 42 | 4 | G | 356 | 20 | 8953 | 404 | 334 | 794 | 349 | 284 | 504 | 72 | 76a8084323d3 |
| 42 | 4 | L | 356 | 20 | 9709 | 530 | 404 | 9709 | 530 | 404 | 574 | 72 | a39717120281 |
| 180 | 1 | D | 1440 | 0 | 28980 | 663 | 391 | 1951 | 458 | 243 | 391 | 391 | 51fff10fde66 |
| 180 | 1 | R | 2880 | 1440 | 72187 | 8517 | 3399 | 72187 | 8517 | 3399 | 3416 | 725 | ed39dbce9937 |
| 180 | 1 | S | 2880 | 1440 | 72187 | 8517 | 3399 | 72187 | 8517 | 3399 | 3416 | 725 | ed39dbce9937 |
| 180 | 1 | G | 1448 | 8 | 37039 | 764 | 499 | 1418 | 528 | 331 | 523 | 66 | f83e97c86783 |
| 180 | 1 | L | 1448 | 8 | 40279 | 1293 | 747 | 40279 | 1293 | 747 | 768 | 66 | 32d2e23d232e |
| 180 | 2 | D | 2880 | 0 | 57960 | 1190 | 692 | 3902 | 813 | 325 | 782 | 391 | d8aff2682a9b |
| 180 | 2 | R | 3600 | 2160 | 86591 | 10367 | 4051 | 86591 | 10367 | 4051 | 4138 | 722 | 471ab0448c00 |
| 180 | 2 | S | 3600 | 2160 | 86591 | 10367 | 4051 | 86591 | 10367 | 4051 | 4138 | 722 | 471ab0448c00 |
| 180 | 2 | G | 1452 | 12 | 37107 | 789 | 526 | 1486 | 551 | 354 | 595 | 72 | f1317492ae7f |
| 180 | 2 | L | 1452 | 12 | 40347 | 1321 | 781 | 40347 | 1321 | 781 | 840 | 72 | b56b43405083 |
| 180 | 4 | D | 5760 | 0 | 115920 | 2235 | 1275 | 7804 | 1546 | 490 | 1573 | 397 | 0d676725491b |
| 180 | 4 | R | 5040 | 3600 | 115399 | 13924 | 5354 | 115399 | 13924 | 5354 | 5588 | 725 | 8d6b29cffe05 |
| 180 | 4 | S | 5040 | 3600 | 115399 | 13924 | 5354 | 115399 | 13924 | 5354 | 5588 | 725 | 8d6b29cffe05 |
| 180 | 4 | G | 1460 | 20 | 37243 | 839 | 569 | 1622 | 602 | 396 | 734 | 72 | 0f959e6cd75a |
| 180 | 4 | L | 1460 | 20 | 40483 | 1372 | 822 | 40483 | 1372 | 822 | 979 | 72 | f6c6f40ae4dd |

### Série com largura própria

| N | M | Caso | Decl. | Var. | CSS | gzip | br | mín. | mín. gzip | mín. br | br separado | br último | SHA-256¹ |
|---:|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 4 | D | 36 | 0 | 724 | 223 | 176 | 724 | 226 | 177 | 425 | 105 | d48c7350f02e |
| 1 | 4 | R | 3609 | 3600 | 72996 | 8726 | 3558 | 72996 | 8726 | 3558 | 3813 | 725 | a6f6708868db |
| 1 | 4 | S | 29 | 20 | 680 | 286 | 253 | 680 | 286 | 253 | 406 | 64 | 6795fad428eb |
| 1 | 4 | G | 29 | 20 | 568 | 279 | 246 | 568 | 279 | 246 | 427 | 72 | 2ae174462757 |
| 1 | 4 | L | 29 | 20 | 586 | 287 | 258 | 586 | 287 | 258 | 439 | 72 | b3971cb39873 |
| 2 | 4 | D | 72 | 0 | 1448 | 256 | 200 | 1448 | 259 | 203 | 474 | 119 | 66da86b4fa4a |
| 2 | 4 | R | 3618 | 3600 | 73253 | 8769 | 3577 | 73253 | 8769 | 3577 | 3851 | 725 | 3b6a5aeff35e |
| 2 | 4 | S | 58 | 40 | 1341 | 372 | 321 | 1341 | 372 | 321 | 506 | 80 | 6e3fc4ba3f15 |
| 2 | 4 | G | 38 | 20 | 793 | 288 | 256 | 793 | 288 | 256 | 437 | 72 | 38a76f41ed7d |
| 2 | 4 | L | 38 | 20 | 829 | 298 | 266 | 829 | 298 | 266 | 449 | 72 | 45556e031016 |
| 12 | 4 | D | 432 | 0 | 8700 | 479 | 323 | 8700 | 528 | 334 | 629 | 160 | 49285bf8a46c |
| 12 | 4 | R | 3708 | 3600 | 75826 | 9147 | 3703 | 75826 | 9147 | 3703 | 3968 | 725 | 900dfa080b17 |
| 12 | 4 | S | 348 | 240 | 7954 | 1133 | 673 | 7954 | 1133 | 673 | 886 | 125 | cf39064701fb |
| 12 | 4 | G | 128 | 20 | 3046 | 348 | 303 | 3046 | 348 | 303 | 481 | 72 | d2b227a206c8 |
| 12 | 4 | L | 128 | 20 | 3262 | 388 | 323 | 3262 | 388 | 323 | 507 | 72 | aeb713d33613 |
| 42 | 4 | D | 1512 | 0 | 30540 | 1085 | 632 | 30540 | 1252 | 671 | 962 | 245 | b3b74d586b69 |
| 42 | 4 | R | 3978 | 3600 | 83566 | 10161 | 4032 | 83566 | 10161 | 4032 | 4288 | 725 | bee9febf9347 |
| 42 | 4 | S | 1218 | 840 | 27814 | 3306 | 1557 | 27814 | 3306 | 1557 | 1772 | 233 | 252c3ad7dae5 |
| 42 | 4 | G | 398 | 20 | 9826 | 521 | 396 | 9826 | 521 | 396 | 567 | 72 | 0f99bb77f43c |
| 42 | 4 | L | 398 | 20 | 10582 | 648 | 456 | 10582 | 648 | 456 | 627 | 72 | dfd4ffb5111b |
| 180 | 4 | D | 6480 | 0 | 131328 | 4074 | 1959 | 131328 | 4552 | 2130 | 2363 | 595 | 506bf43756a2 |
| 180 | 4 | R | 5220 | 3600 | 119251 | 14550 | 5567 | 119251 | 14550 | 5567 | 5785 | 725 | 8e3c06cda2ce |
| 180 | 4 | S | 5220 | 3600 | 119251 | 14550 | 5567 | 119251 | 14550 | 5567 | 5785 | 725 | 8e3c06cda2ce |
| 180 | 4 | G | 1640 | 20 | 41095 | 1307 | 753 | 41095 | 1307 | 753 | 918 | 72 | 43838fd3975f |
| 180 | 4 | L | 1640 | 20 | 44335 | 1846 | 948 | 44335 | 1846 | 948 | 1115 | 72 | 8aab16efcc8b |

### Exceções esparsas, quatro contextos, sem minificação

| N | Caso | CSS | gzip | Brotli |
|---:|---|---:|---:|---:|
| 12 | S | 7710 | 1078 | 647 |
| 12 | G | 2830 | 314 | 286 |
| 12 | L | 3046 | 356 | 313 |
| 42 | S | 26937 | 3156 | 1432 |
| 42 | G | 9061 | 426 | 352 |
| 42 | L | 9817 | 562 | 429 |
| 180 | S | 115381 | 13927 | 4901 |
| 180 | G | 37729 | 907 | 611 |
| 180 | L | 40969 | 1486 | 906 |

## Verificação de comportamento e custo no navegador

Chrome 159.0.8154.113 offline. Uma região externa, uma interna e N elementos em bloco com linha e contorno sólidos. Comparar as oito propriedades computadas em cada um dos quatro contextos. Na série homogênea, sem tema externo, os cinco casos coincidiram com D antes e depois da minificação e na comparação separada das exceções com D igualmente alterado, sem minificação. Com ancestral t3 e filho t0, **D errou em todos os cinco tamanhos**. O seletor descendente do ancestral também alcança o filho e vence pela ordem da folha. R, S, G e L conservaram o contexto mais próximo neste ensaio. Essas comparações não validam a segunda série nem cobrem outros navegadores.

Em outro ensaio, o pai definiu a cor A como rgb(1, 2, 3) e B como referência a A. O filho trocou A por rgb(11, 22, 33). No neto, A mudou mas B permaneceu com a cor antiga até a referência ser declarada novamente no filho. Em paralelo, uma largura herdada de 2 px recebeu um valor de cor inválido para a largura. O navegador usou 3 px, não a reserva pretendida de 1 px. Remover as alterações restaurou o resultado inicial. Validar tipos antes da cascata e resolver o papel derivado no escopo correto.

**Tempos de laboratório em ms.** Inserir cada folha homogênea minificada após limpar a anterior e ler altura para sincronizar o layout. Medir depois 20 mudanças cíclicas de contexto com a mesma leitura e dividir por 20. Rodar 14 blocos alternando a ordem dos cinco casos, descartar quatro de aquecimento. Cada lista mostra as dez observações, com mediana das duas centrais. Zeros estão abaixo da resolução útil. Inserção inclui invalidação e layout. Troca não representa tempo de pintura, CPU isolada ou memória. Não usar diferenças pequenas como vantagem garantida.

| N | Caso | Inserção mediana | Troca mediana | Inserções | Médias por troca |
|---:|---|---:|---:|---|---|
| 1 | D | 0.1000 | 0.0100 | 0 0.2 0.1 0 0 0.1 0.1 0.1 0.1 0.1 | 0.015 0.005 0.01 0.01 0.015 0.005 0.01 0.015 0.01 0.01 |
| 1 | R | 0.1000 | 0.0100 | 0.1 0.2 0.2 0.2 0.1 0.1 0.1 0 0.1 0 | 0.01 0.015 0.01 0.01 0.01 0.015 0.01 0.015 0.01 0.015 |
| 1 | S | 0.1000 | 0.0100 | 0 0.2 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 | 0.01 0.01 0.01 0.01 0.01 0.01 0.015 0.01 0.01 0.015 |
| 1 | G | 0.1000 | 0.0100 | 0.1 0 0 0.1 0.1 0 0.1 0.1 0 0.1 | 0.01 0.01 0.015 0.015 0.005 0.01 0.01 0.01 0.015 0.01 |
| 1 | L | 0.1000 | 0.0100 | 0 0.1 0.1 0 0 0.1 0.1 0.1 0 0.1 | 0.01 0.015 0.01 0.01 0.01 0.01 0.015 0.015 0.01 0.01 |
| 2 | D | 0.1000 | 0.0125 | 0 0 0.1 0 0.1 0.1 0 0.1 0.1 0.1 | 0.02 0.015 0.015 0.015 0.015 0.01 0.01 0.01 0.01 0.01 |
| 2 | R | 0.1000 | 0.0100 | 0.1 0.1 0.2 0.1 0.1 0.1 0.1 0 0.1 0.1 | 0.01 0.01 0.015 0.015 0.015 0.01 0.01 0.015 0.01 0.01 |
| 2 | S | 0.1000 | 0.0150 | 0.1 0.1 0.1 0.1 0.1 0 0.1 0.1 0 0.2 | 0.015 0.015 0.015 0.01 0.015 0.015 0.01 0.015 0.015 0.005 |
| 2 | G | 0.1000 | 0.0100 | 0 0 0.1 0.1 0.1 0 0.1 0.2 0.2 0 | 0.01 0.02 0.01 0.01 0.01 0.015 0.01 0.01 0.015 0.01 |
| 2 | L | 0.0500 | 0.0150 | 0.1 0 0 0.1 0.2 0 0.1 0.1 0 0 | 0.01 0.015 0.015 0.015 0.01 0.015 0.01 0.015 0.015 0.01 |
| 12 | D | 0.1000 | 0.0350 | 0.1 0.2 0.2 0.1 0.1 0.1 0.1 0.2 0.1 0.1 | 0.03 0.035 0.04 0.04 0.03 0.035 0.04 0.035 0.035 0.04 |
| 12 | R | 0.2000 | 0.0350 | 0.1 0.2 0.3 0.2 0.1 0.1 0.1 0.2 0.2 0.2 | 0.035 0.03 0.035 0.035 0.04 0.04 0.035 0.035 0.03 0.035 |
| 12 | S | 0.1000 | 0.0375 | 0 0.1 0.1 0.2 0 0.2 0.1 0.1 0.1 0.2 | 0.035 0.035 0.045 0.04 0.04 0.035 0.04 0.035 0.04 0.035 |
| 12 | G | 0.1500 | 0.0350 | 0.1 0.1 0.1 0.2 0.2 0.1 0.2 0.1 0.2 0.2 | 0.035 0.035 0.035 0.04 0.03 0.035 0.03 0.035 0.035 0.03 |
| 12 | L | 0.1000 | 0.0350 | 0 0.1 0.1 0.2 0.1 0.1 0.2 0.1 0.1 0.1 | 0.04 0.03 0.035 0.035 0.035 0.04 0.035 0.035 0.035 0.04 |
| 42 | D | 0.3000 | 0.1175 | 0.4 0.3 0.3 0.3 0.2 0.3 0.4 0.3 0.3 0.4 | 0.12 0.115 0.12 0.105 0.12 0.13 0.205 0.11 0.1 0.095 |
| 42 | R | 0.3500 | 0.1275 | 0.3 0.4 0.5 0.3 0.2 0.3 0.6 0.3 0.4 0.4 | 0.145 0.125 0.125 0.135 0.13 0.13 0.21 0.105 0.11 0.105 |
| 42 | S | 0.4000 | 0.1250 | 0.4 0.4 0.5 0.4 0.3 0.5 0.7 0.2 0.4 0.5 | 0.135 0.135 0.125 0.12 0.125 0.125 0.24 0.125 0.13 0.11 |
| 42 | G | 0.3000 | 0.1050 | 0.4 0.5 0.4 0.2 0.2 0.3 0.6 0.3 0.3 0.3 | 0.11 0.11 0.115 0.095 0.1 0.115 0.115 0.09 0.09 0.09 |
| 42 | L | 0.3000 | 0.1100 | 0.3 0.3 0.4 0.3 0.3 0.3 0.3 0.3 0.3 0.2 | 0.11 0.13 0.13 0.11 0.105 0.13 0.115 0.105 0.105 0.105 |
| 180 | D | 0.9000 | 0.3900 | 0.8 0.9 0.8 1 0.8 0.9 0.9 0.9 0.9 1 | 0.395 0.4 0.395 0.4 0.385 0.375 0.385 0.41 0.385 0.385 |
| 180 | R | 0.9000 | 0.4400 | 1 0.8 0.9 0.9 1 0.9 0.9 0.9 1.1 1 | 0.42 0.415 0.44 0.435 0.45 0.44 0.44 0.48 0.445 0.43 |
| 180 | S | 0.9000 | 0.4275 | 0.9 0.8 0.8 1 0.9 0.9 1 0.9 1 1 | 0.425 0.445 0.43 0.4 0.42 0.445 0.42 0.425 0.455 0.43 |
| 180 | G | 0.8000 | 0.3700 | 0.9 0.8 0.7 0.9 0.8 0.8 0.8 0.8 0.8 0.8 | 0.375 0.375 0.38 0.37 0.37 0.37 0.37 0.37 0.385 0.37 |
| 180 | L | 1.0000 | 0.4275 | 0.9 1 1 1 1 0.9 1 1.1 1 1 | 0.43 0.43 0.445 0.42 0.42 0.425 0.435 0.42 0.44 0.425 |

**Limite de inferência.** O cenário não executa os componentes finais, nem simula todas as combinações de estados. Não há prova de consumo de memória, impressão, outros motores, tráfego frio e quente, compilação integral dos três formatos ou custo da cadeia Sass do produto. O [protocolo G6](OTIMIZACAO.md) permanece obrigatório por artefato. Nenhuma vantagem de bytes compensa uma regressão de isolamento ou interação.

## Fronteira obrigatória dos dois padrões e de cada tema externo

A comparação de divisão anterior vale para os módulos internos e os dois temas padrão. **Todo tema adicional sempre fica em arquivo próprio, fora do projeto.** A separação externa é premissa. Uma composição com os terceiros concatenados ao produto é inadmissível, ainda que reduza o total comprimido.

Nova simulação em memória, sem criar nem versionar tema adicional. O produto tem duas paletas em dois modos, quatro contextos. O arquivo externo hipotético contém apenas os oito valores de cor de uma paleta nos dois modos no caso G. Em R e S, os quatro papéis por modo se repetem por chave de item. Reutilizar o formato experimental anterior, trocar os nomes t2 e t3 por t4 e t5 na parte externa e substituir na ordem as cores 312213, fff1dc, 795635, 276058, ccb48d, 88decb por 3a2649, fdf2ef, 6e4161, 284a61, ccb5a8, 99dfce. O fragmento não tem geometria. Minificar e comprimir os dois corpos independentemente.

| N | Caso | Produto CSS | gzip | br | Externo CSS | gzip | br | br somado a frio | SHA-256¹ externo |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | G | 548 | 266 | 236 | 136 | 106 | 93 | 329 | 4ecaa70f8054 |
| 2 | G | 554 | 271 | 242 | 136 | 106 | 93 | 335 | 4ecaa70f8054 |
| 12 | G | 614 | 293 | 260 | 136 | 106 | 93 | 353 | 4ecaa70f8054 |
| 42 | G | 794 | 349 | 284 | 136 | 106 | 93 | 377 | 4ecaa70f8054 |
| 180 | G | 1622 | 602 | 396 | 136 | 106 | 93 | 489 | 4ecaa70f8054 |
| 1 | S | 660 | 273 | 240 | 168 | 109 | 96 | 336 | 2203e9b9e2c8 |
| 2 | S | 1301 | 356 | 300 | 328 | 131 | 113 | 413 | 77daae22730a |
| 12 | S | 7711 | 1076 | 641 | 1928 | 306 | 196 | 837 | 41c2dcded55b |
| 42 | S | 26941 | 3154 | 1483 | 6728 | 813 | 420 | 1903 | a4bec15dc76b |
| 180 | S | 115399 | 13924 | 5354 | 28808 | 3402 | 1395 | 6749 | 57fc1ab505ac |
| 1 | R | 72976 | 8703 | 3583 | 28808 | 3402 | 1395 | 4978 | 57fc1ab505ac |
| 2 | R | 73213 | 8740 | 3567 | 28808 | 3402 | 1395 | 4962 | 57fc1ab505ac |
| 12 | R | 75583 | 9077 | 3674 | 28808 | 3402 | 1395 | 5069 | 57fc1ab505ac |
| 42 | R | 82693 | 9991 | 3969 | 28808 | 3402 | 1395 | 5364 | 57fc1ab505ac |
| 180 | R | 115399 | 13924 | 5354 | 28808 | 3402 | 1395 | 6749 | 57fc1ab505ac |
| 1 | L | 566 | 275 | 246 | 136 | 106 | 93 | 339 | 4ecaa70f8054 |
| 2 | L | 789 | 283 | 257 | 136 | 106 | 93 | 350 | 4ecaa70f8054 |
| 12 | L | 3019 | 347 | 307 | 136 | 106 | 93 | 400 | 4ecaa70f8054 |
| 42 | L | 9709 | 530 | 404 | 136 | 106 | 93 | 497 | 4ecaa70f8054 |
| 180 | L | 40483 | 1372 | 822 | 136 | 106 | 93 | 915 | 4ecaa70f8054 |

¹ Prefixo do resumo do fragmento externo antes de minificar. No perfil G, o complemento permanece com 136 bytes e 93 Brotli de um a 180 seletores porque o contrato de cor é igual. Com 180, o total Brotli a frio é 396 do produto e 93 externos. Com o produto em cache e apenas uma nova paleta, são 93 de corpo adicional no modelo. Sem seleção externa, a parcela de terceiros é zero. Com a folha já em cache válido, a mudança local de modo não requer outro corpo. R e S chegam a 1.395 bytes Brotli só do complemento em 180 itens. O mecanismo L mantém a paleta pequena mas desloca custo ao produto. Esses valores não incluem versão, identificadores definitivos, integridade, declaração de camadas, cabeçalhos, latência ou regras de tema pleno.

### Ativação, ausência e ordem

No mesmo Chrome offline, inserir as duas folhas minificadas de G com 12 seletores em elementos de estilo separados em memória. Observar texto do hospedeiro, do pai no contexto t3 e do filho com reserva própria. O filho exibiu 20/32/48 inicialmente, 58/38/73 no externo claro, 253/242/239 no externo escuro e 240/242/244 na remoção com reserva escura. Hospedeiro e pai mantiveram respectivamente 0/0/0 e 255/241/220.

Inserir o complemento antes da base sem controlar a cascata fez a reserva escura vencer indevidamente. Repetir com uma ordem de camadas idêntica declarada em ambas as folhas, camada de base antes da externa, manteve 253/242/239. Remover a externa recuperou 240/242/244. O ensaio comprova o risco da ordem entre regras normais de mesma especificidade. Não mede download de arquivo físico, compatibilidade de navegador antigo, políticas de rede nem segurança de CSS arbitrário.
