# Contratos de UI e provas de interoperabilidade

Anexo obrigatório de [G2–G6](RCF.md) para [#4](https://github.com/Appmite/RCF-transversal/issues/4) e [#3](https://github.com/Appmite/RCF-transversal/issues/3). Aplica-se a cada componente, inclusive subelementos e composições. Só se admite marcar um caso como inaplicável com justificativa verificável por componente. Cada titular DEVE vincular os oito grupos à sua API, exemplos, testes, protótipos e releases. O [estudo comparativo](PESQUISA.md) registra as alternativas.

## C1 · Interface e vida útil

Cada entrada DEVE declarar escopo, versão, atributos serializáveis e reflexão, propriedades tipadas, parâmetros, padrão e nulabilidade, métodos, retorno, erros, callbacks, eventos e slots. Distinguir ausência, vazio, falso e zero. Documentar qual conteúdo é obrigatório, ordem, cardinalidade, agrupamento, combinabilidade e herança. Proibir efeitos no argumento recebido. Informar o que é público e o que é detalhe substituível. Manter aliases, caminho de migração e janela de depreciação publicada para quebra de API.

A instância DEVE aceitar construção, associação ao hospedeiro, configuração, ativação, atualização e descarte. A montagem repetida não duplica ouvintes, observadores, rede ou timers. A desmontagem encerra recursos próprios, invalida respostas atrasadas e preserva recursos alheios. Reconexão revalida contexto. Com SSR, a hidratação não pode repetir ação do usuário, perder edição ou trocar identidade de controle. Exigir cenário de montagem, remoção e reinserção sob outra raiz.

### C1.1 Diagnóstico, configuração e falha de provedor

Transferência integral do [§11 de Appmite](https://github.com/Appmite/Appmite/blob/31f1ea8778ac6121f55a9d8feea7858f0c9d79a6/RCF.md) para as bibliotecas e integrações da organização.

Logger configurável centraliza warn/error de desenvolvimento. Biblioteca NÃO DEVE emitir `console` arbitrário em produção, registrar segredo/conteúdo do consumidor, executar `eval` de entrada externa ou injetar HTML não confiável. Diagnóstico DEVE identificar componente, escopo, violação e correção; modo estrito PODE transformar violação estrutural em erro.

Hooks e configuração externa DEVEM ser validados antes do uso. Provider que falhar DEVE degradar para equivalente configurado, conteúdo textual/acessível ou erro controlado; nunca travar indefinidamente a página.

O registro técnico fica com o produtor da falha. A superfície que atende a pessoa informa a operação afetada e como retomá-la, na língua do contexto. Só uma superfície anuncia o mesmo evento. Recusar configuração inválida antes de alterar o hospedeiro. Para provar o limite, provocar a ausência de um opcional e depois a indisponibilidade de um requisito essencial. Verificar separadamente recuperação, mensagem, foco, descarte e ausência de dados do consumidor nos registros. Aplicar também aos exemplos. Um canal estático sem biblioteca própria verifica apenas os artefatos e mensagens sob sua responsabilidade. Nenhum coletor ou serviço de telemetria passa a ser obrigatório.

## C2 · Estado, evento e precedência

| Eixo | Regra verificável |
|---|---|
| Controle | Valor controlado vem do consumidor. O componente solicita alteração e espera confirmação. No modo interno, aplicar o padrão uma vez e tornar a própria instância responsável. Rejeitar troca ambígua entre modos e documentar reset. |
| Atividade | Distinguir ativo/inativo, selecionado, hover, focus, focus-visible e pressed. Hover não é condição de acesso. Pressão transitória não equivale a seleção persistente. |
| Disponibilidade | disabled bloqueia a ação, inclusive disparos repetidos. readonly preserva leitura e seleção aplicável. Não assumir que as duas condições excluem o campo do envio da mesma maneira. |
| Valor | Estados marcado, desmarcado e misto devem ter correspondência visual e acessível. O misto não inventa terceiro valor enviado. Expandido e recolhido são exclusivos no mesmo painel. |
| Operação | Antes da primeira disponibilidade, loading. Uma solicitação em curso tem identidade e estado pending. Success, warning e error descrevem resultado. Invalid descreve o valor de entrada e pode coexistir com erro de rede independente. |
| Concorrência | Iniciar B, concluir A, cancelar B e desmontar. A não pode sobrescrever B. O cancelamento não produz sucesso. Nova solicitação usa outra identidade. Falha não elimina o último valor válido. |

Para cada transição o titular DEVE definir estado anterior, origem, guarda, ação cancelável, alteração efetiva, notificação e destino. Cancelamento anterior ao efeito preserva o estado. Notificar mudança efetiva uma vez, com escopo, valor anterior e novo quando pertinente. Documentar propagação e travessia de fronteira. Uma intenção recebida por ponteiro, toque e teclado não triplica a ação. Estado acessível, HTML, CSS e modelo devem concordar no mesmo compromisso observável.

## C3 · Matriz de provas

Cruzar por componente e versão os formatos G3, instância única, duas vizinhas e aninhamento, quatro contextos de tema, locais e densidades, JS ausente, falho e ativo, mouse, toque, teclado e tecnologias assistivas. Registrar navegadores e versões, cobrindo motores Chromium, Firefox e WebKit e dispositivos móveis reais para peculiaridades de toque, teclado e viewport. Somar os alvos aplicáveis da [matriz de ambientes](PESQUISA.md). Separar resultado previsto de observado. Cada variante visual, estado, configuração e transição relevante DEVE possuir caso e comparação. Cobrir integralmente combinações que alterem comportamento. Uma amostragem exploratória não substitui o aceite.

Comparar DOM semântico, sequência de foco, alerta de leitor de tela, valores submetidos, estilos computados e capturas com dados, fontes e relógio estáveis. Comparar instantes inicial, intermediário, final e movimento reduzido. Máscara só para região dinâmica justificada, nunca para ocultar regressão. Diferença de rasterização exige revisão contextual. Falha funcional, corte, salto de layout, erro de acessibilidade, vazamento entre instâncias e desvio visual não explicado bloqueiam o aceite. Medir CPU, memória retida depois do descarte, rede e carga conforme G6. Executar automaticamente os casos determinísticos a cada mudança e registrar validações manuais complementares. Zero caso executado não é aprovação.

## C4 · Isolamento bilateral

| Técnica avaliada | Quando usar | Limite a provar |
|---|---|---|
| Light DOM e nomes por escopo | HTML direto, formulários e personalização com CSS do consumidor | Classes globais, seletores genéricos, IDs e listeners externos podem interferir. Testar a folha do hospedeiro antes e depois. |
| Cascade layers e custom properties | Ordem de estilo negociada e tokens explícitos por instância | Camadas organizam precedência. Não isolam DOM ou eventos. Limitar herança, documentar valores aceitos e testar regra externa sem camada. |
| Web Component e Shadow DOM | Encapsulamento interno quando a composição e a acessibilidade passam no ensaio | Registro de nomes, foco, slots, estilo herdado, retargeting de eventos e associação a formulário exigem prova específica. Não confundir encapsulamento com segurança. |
| Documento independente | Exemplos de documentação que exigem dependências e versões incompatíveis | Isolar navegação, permissões, foco e comunicação. Impedir ambiente de teste de mascarar dependência do portal. |

Não impor estratégia única. O titular DEVE registrar motivo e alternativa. Testar reset agressivo de CSS, estilos concorrentes de duas versões, tokens com o mesmo nome, mudança de tema interna, atalho global, portal renderizado fora da raiz, desmontagem e recarga. Confirmar que nenhuma propriedade observada do hospedeiro ou irmão mudou indevidamente e que o filho continua utilizável. Expor superfície de personalização documentada, sem exigir patch no produto ou na integração.

## C5 · Formulários

Usar form, label, input, select, textarea, fieldset e legend quando suficientes. Identificar proprietário inclusive fora da árvore do formulário. Exigir nome acessível, descrição, associação de erro, name, value, required, autocomplete, tipo, validação e reset. Verificar preenchimento automático real além de atribuição por script. Controles compostos DEVEM conservar envio e validação nativos sempre que disponíveis, com alternativa explícita para ambientes sem APIs avançadas. Não criar duas entradas pelo mesmo valor lógico.

| Caso de comparação com HTML de referência | Resultado exigido |
|---|---|
| Envio por Enter e por botão específico | Mesmos pares de dados e submissor aplicável. Ação auxiliar não envia o formulário. |
| Ausência de name, campo desabilitado, readonly e fieldset desabilitado | Conferir a lista de entradas segundo a semântica do controle e a exceção da primeira legenda. Ocultar por CSS não equivale a desabilitar. |
| Checkbox misto, radio e select múltiplo | Separar indeterminação visual de checked. Um valor selecionado por grupo de rádio. Seleções múltiplas preservam entradas repetidas e ordem aplicável. |
| Combobox pesquisável | Distinguir texto digitado de opção confirmada. Escape e cancelamento preservam a seleção anterior. Testar edição por IME e retorno do foco. |
| Hierarquia ou inclusão dinâmica | Declarar se serializa folhas ou grupo, como propaga seleção parcial, quando remover um campo do envio e como restaurar o padrão. |
| Inválido, recuperação e reset | Bloquear submissão inválida conforme validação contratada. Explicar o erro junto ao campo e limpar a mensagem personalizada após correção. Reset recupera valor e estado inicial. |

### C5.1 Recuperação de erro

Um campo inválido conserva rótulo, instrução, valor recuperável e motivo associado. Explicar como corrigir. Não depender exclusivamente de cor, ícone, placeholder ou aviso temporário. Não deslocar foco a cada tecla. Após envio inválido em tarefa curta e com um erro orientável, apresentar a primeira correção no campo. Com erros distribuídos ou fora de vista, dar ao resumo um título, mensagens equivalentes às locais e destinos operáveis que revelem cada campo. No fluxo aprimorado, encaminhar o foco uma única vez ao resumo ou ao primeiro campo, conforme o caso. No fluxo nativo, respeitar a validação do navegador e demonstrar o caminho de correção sem script. Não simular sucesso.

Falha de transporte não invalida um valor por si só. Manter o contexto, indicar o que foi preservado, oferecer retomada sem duplicar envio e descartar resposta obsoleta. Ensaiar campo dentro de painel recolhido, cabeçalho fixo, teclado virtual, duas instâncias e erro corrigido em apenas uma. Não gravar o conteúdo do formulário para viabilizar o ensaio.

## C6 · Adaptação local

Dimensionamento arbitrário fixo em px, pt ou unidade análoga NÃO DEVE ser usado. Uma exceção exige registrar a alternativa relativa testada e a razão mensurada de inferioridade. Larguras de ensaio em CSS px não prescrevem dimensões de estilo. Priorizar em/rem para proporção tipográfica, percentuais e faixas intrínsecas para regiões, unidades de viewport adequadas ao teclado e barras móveis. Avaliar min-content e max-content em textos sem quebra, minmax para faixas e clamp para limites fluidos. Provar que a ampliação ainda funciona.

A janela informa ambiente e orientação. O contêiner informa a largura realmente disponível. Começar com fluxo intrínseco e wrapping. Usar consulta de contêiner quando o mesmo item exigir composições distintas na mesma janela. Se não suportada, manter fluxo utilizável. Reorganizar, recolher ou agrupar preservando leitura e acesso antes de truncar. Corte irreversível e ocultação de função reprovam. Rolar localmente só na superfície bidimensional justificada. Verificar subpartes, proporções de ícones, espaços, indicadores, painéis, tipografia e ações em todos os tamanhos G5 e em cada limiar imediatamente abaixo, no limite e acima.

## C7 · Idioma, percepção e controle

O titular DEVE resolver idioma e direção por escopo, aceitar sobrescrita local e aplicar propriedades lógicas. Testar pt-BR, idioma com expansão textual, árabe RTL, trecho misto com identificadores e idioma sem espaços. Validar plurais pelo locale, moeda e unidade explícitas, data com fuso definido e valor serializado independente da apresentação. Não concatenar fragmentos de sentença que impeçam tradução.

Aplicar WCAG 2.2 AA. Verificar contraste mínimo de 4,5:1 em texto normal e 3:1 em texto grande e informação gráfica essencial, observando escopo e exceções da norma. Alvos de ponteiro devem atender ao critério 2.5.8, incluindo as condições de espaçamento ou exceção aplicável. Testar forced-colors, redução de movimento, zoom, foco não encoberto, navegação sem ponteiro e mensagens de estado sem roubar foco. Nome, papel e valor devem ser perceptíveis por tecnologia assistiva. Ajuda contextual disponível por teclado e toque, dispensável sem perda de contexto.

### C7.1 Cor, direção e identidade

Aplicar [Temas, modos e limites de personalização](TEMAS.md). Somente os dois padrões pertencem ao projeto. Cada tema adicional permanece em arquivo CSS externo próprio, com os dois modos, sob responsabilidade do autor e do consumidor. Contabilizar [os custos em separado](MEDICOES-TEMAS.md).

Separar tema, modo e estado. Nomear a finalidade de cada valor público, tipo, origem, valor padrão, precedência e escopo. O valor local explícito vence a herança permitida e a ausência de ambos usa o padrão documentado. Uma chave inválida exige diagnóstico. Diferenciar fonte de configuração, representação de autoria, propriedade CSS pública e identificador interno gerado. A ordem dos arquivos não pode alterar o significado de uma propriedade publicada ou de uma folha carregada separadamente.

Para cada combinação G5, comparar chaves declaradas, lidas, geradas e efetivamente aplicadas. Reprovar ausência de chave obrigatória, colisão, referência circular, substituição inerte ou alteração de irmão independente. Verificar tema do pai e modo do filho, inversão da ordem de carga, retorno ao padrão, remoção do escopo e preferência do sistema sem script. Testar também foco e erro. Fonte externa indisponível não pode ocultar conteúdo nem impedir uso. O padrão de intercâmbio de design não cria dependência de execução.

O nome acessível contém as palavras que identificam a ação visível. Distinguir comandos repetidos pelo contexto. Testar comando por voz, ordem do teclado e leitura inclusive depois de mudar a direção local. Um desenho com texto e links não prova o nome computado do controle final.

## C8 · Entradas seletivas

Inventariar por entrada pública os módulos e dependências efetivos, tipos, estilos, ícones, fontes, imagens e efeitos do registro. Demonstrar uso direto no navegador com a distribuição própria e uso integrado por importação seletiva. O consumidor que escolhe um item não pode receber coleção inteira por índice, registro global, CSS agregado ou preload. Documentar mínimos compartilhados realmente necessários e testar combinação de dois produtos com e sem cache. O mapa observado de rede e o grafo do artefato devem concordar com a lista de dependências autorizadas. Aplicar [OTIMIZACAO](OTIMIZACAO.md).
