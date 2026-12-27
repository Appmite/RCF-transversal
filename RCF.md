# RCF global da organização Appmite

Edição G1–G8 · ciclo de 26/12/2026 · AppmiteUI

## G1. Precedência e revisão coordenada

Aplicar a [ordem de engenharia e os critérios de passagem](ENGENHARIA.md) desde o levantamento até a reversão. A [revisão 09](CICLO-09.md) liga as decisões compartilhadas aos titulares e impedimentos. Não confundir avanço documental, aprovação do produto e autorização operacional.

Este é o RCF superior da organização. Toda regra aqui é vinculante no domínio aplicável. Cada subprojeto DEVE manter RCF especializado e declarar dependência explícita deste documento, leitura, consulta e cumprimento obrigatórios. Especialização acrescenta restrições locais compatíveis. É vedado duplicar, contornar ou enfraquecer o contrato global. Governança operacional pertence a AGENTS e suas extensões. Uma exigência de produto não concede autorização operacional.

1. Antes de qualquer mudança, inclusive local, fixar as revisões de origem e comparar a proposta com o global, os seis RCFs e seus consumidores diretos e indiretos. Registrar o conjunto na [matriz de impacto](IMPACTO.md), com autor da responsabilidade, requisito de origem, dependências e motivo das exclusões.
2. Identificar colisões, sobreposição, lacunas, exceções, ambiguidades, atribuição indevida e perda cumulativa. Preservar contratos, histórico, documentação, FTs e capacidades anteriores. Regra comum sobe uma vez, detalhe local permanece no titular. Em conflito o global prevalece. Ambiguidade não resolvida bloqueia a alteração afetada.
3. Adaptar todos os atingidos no mesmo ciclo, registrar commits por repositório e verificar links, versões, hierarquia, interfaces, cenários isolados e integrados. Proibir conclusão parcial ou propagação automática indiscriminada. Mudança de versão do global requer nova avaliação. Para release fixar revisões imutáveis, mesmo que a leitura diária use a branch ativa.
4. Não retirar a origem enquanto a equivalência no destino não estiver comprovada. Conservar caminho de retorno à última composição compatível. Ausência de evidência bloqueia promoção. Nenhuma mudança meramente documental homologa runtime.

## G2. Autonomia e composição

Todo subproduto DEVE operar individualmente, ser versionável e distribuível separadamente e oferecer integração opcional por interfaces públicas. No navegador, o núcleo próprio funciona no cliente sem serviço obrigatório, bundler ou dependência externa de execução. Instalação seletiva, uso direto, falha de rede, falta de opcionais, coexistência de versões e remoção do adaptador DEVEM ser verificáveis. O hospedeiro conserva propriedade do DOM externo, rotas, estado, renderização, hidratação e política de recursos. Todo recurso tem dono, escopo, finalidade e descarte. Nenhum produto pode instalar outro por efeito implícito.

O [anexo normativo de interoperabilidade e apresentação](INTEROPERABILIDADE.md) preserva integralmente os contratos históricos. Suas referências ao repositório designam o subprojeto aplicável. G3 explicita a obrigação sobre apresentação própria. Uma exceção de terceiro limita-se ao interior do terceiro.

## G3. Apresentação e formatos

CSS/SCSS é obrigatório para aparência, layout, responsividade, estados visuais, efeitos, animação e transições próprios. Priorizar fontes SCSS e publicar CSS. HTML semântico e mecanismos nativos devem manter o uso independente. Script fica limitado a gatilhos, integrações, coordenação ou limitação demonstrada. Justificar por recurso a impossibilidade, insuficiência ou vantagem técnica mensurada, incluindo complexidade e custo total de CPU e memória. Preservar alternativa segura sem script e com movimento reduzido. Não transferir apresentação ao script por conveniência.

Cada subprojeto DEVE assegurar, para suas superfícies de UI e as que distribuir, saídas independentes de **HTML + CSS puro**, **CSS + JS nativo** quando pertinente e **SCSS/TSX agnóstico** como fonte principal. Nenhum pré-processador, JS ou framework em tempo de uso é pré-requisito do primeiro formato. O suporte almejado é integral para todo componente. Validar em páginas limpas, com JS desativado, e repetir com JS falhando ou habilitado. Serviços sem UI identificam a superfície a que se aplicam os formatos, sem fabricar interfaces ou publicar fontes em canais inadequados.

| Classe comprovada por componente e versão | Regra de publicação em Vanilla CSS |
|---|---|
| Totalmente compatível | Demonstrar todas as funções em HTML/CSS. |
| Parcialmente compatível | Demonstrar utilidade real, incluir só partes úteis, identificar cada limitação por função, exemplo, figura e demo e registrar a correção pendente. |
| Incompatível | Excluir todo código específico da saída CSS, identificar a indisponibilidade e manter pendente a adequação. |

Sem ensaio, não atribuir classe nem publicar alegação de suporte. Status de validação pendente não é quarta classe. Uma exceção declarada não extingue a meta de compatibilidade integral.

Fixar o inventário completo de operações antes do ensaio. Manter por função, versão, perfil e ambiente o resultado esperado, ação realizada sem JS, efeito obtido, perda, alternativa, impacto e evidência. Para a classificação agregada exigir todos os resultados prometidos em todo o escopo declarado. Se houver perda comprovada e ao menos um percurso útil e acessível demonstrado, declarar parcial. Se nenhum percurso útil sobreviver após o ensaio completo, declarar incompatível. Caso não examinado ou resultado inconclusivo bloqueia a classificação agregada. Não reduzir o denominador após observar uma falha, equiparar alternativa manual a automação, nem contar a integração opcional como funcionalidade do HTML isolado. Aplicar a mesma distinção à documentação, exemplos e catálogo do canal.

## G4. Contrato mínimo por componente

Os [oito contratos e suas provas](CONTRATOS.md) são obrigatórios. Incluem a fronteira do diagnóstico técnico em C1.1, a recuperação de erro em C5.1 e a identidade visual por escopo em C7.1. A [pesquisa comparativa](PESQUISA.md) fundamenta as decisões e delimita o que foi observado.

| Dimensão | Evidência obrigatória para aceite |
|---|---|
| API e ciclo de vida | Nome, versão, responsabilidade, dependências, tipos, valores padrão, slots, eventos canceláveis, retorno, erros e compatibilidade. Validar criar, conectar, atualizar, desconectar, reconectar e descartar sem resíduos ou efeitos duplicados. |
| Estado e transições | Tabela de origem, gatilho, guarda, efeito e destino. Definir fonte de verdade controlada ou interna, prioridade de desabilitado, foco, seleção, espera, vazio, erro, cancelamento e retomada. Testar eventos repetidos, concorrência e resposta tardia. |
| Conformidade | Cobrir contrato, unidade, integração, visual, acessibilidade manual e automática, regressão, consumo real e orçamento de custo. Casos positivos, inválidos, limites e desligamento de opcionais são obrigatórios. |
| Isolamento bilateral | Escopar estilos, tokens, nomes, IDs, eventos, armazenamento, portais e observadores. Montar duas instâncias aninhadas e uma vizinha sob CSS e versões distintas. Verificar interferência nos dois sentidos antes, durante e após desmontagem. |
| Formulários | Priorizar controles HTML. Documentar associação, nome, valor, envio, validação, estado desabilitado, rótulo, erro, reset, preenchimento e foco. Comparar com controle nativo dentro e fora do formulário. Justificar inaplicabilidade por componente. |
| Adaptação | Aplicar G5 à menor região disponível, inclusive quando a janela permanece grande. Demonstrar acesso a todas as funções em cada densidade. |
| Idioma e acesso | Inventariar HTML, WCAG 2.2 AA, WAI-ARIA e padrão de interação aplicável. Verificar nome, papel, estado, leitor de tela, teclado, ponteiro, toque, ordem e retorno de foco, contraste, movimento, formatos locais, plural, RTL, textos longos e zoom. |
| Distribuição | Mapear entrada, tipos, CSS, efeitos laterais, assets, licenças e dependências efetivas por formato. Consumir item isolado e conjunto em instalação limpa sem arrastar opcionais. |

## G5. UX, protótipo e adaptação

O [contrato de temas e autoria externa](TEMAS.md) integra G5. Somente os dois temas padrão pertencem ao projeto. Cada tema adicional DEVE ser fornecido em arquivo independente e externo ao projeto, com seus dois modos. É vedada a inclusão de temas de terceiros em fontes, builds, pacotes, composições, demonstrações versionadas ou acervo distribuído do produto. A escolha e a hospedagem desses arquivos pertencem ao consumidor. A opção por tema não altera a API, o DOM ou a autoridade do componente.

O [protocolo de prototipação e adaptação](PROTOTIPACAO.md) integra G5. A [escolha dos meios](PROTOTIPACAO.md#escolha-e-combinação-dos-meios-de-prototipação) permite combinar Figma, imagens geradas, SVG e ensaio funcional HTML/SCSS. Exigir evidência adequada à decisão, autoria transferível e isolamento do código experimental. A adequação técnica de um meio não concede autorização de execução.

Inventariar funções, estados, fluxos, erros e limitações por público. Em Figma ou equivalente justificado, separar espaço de trabalho do consumidor, identificar versão, produto, tema, modo, fluxo e viewport. Registrar vínculo entre requisito, quadro, interação e teste. Priorizar hierarquia clara, consistência de ícones, legibilidade, ajuda sob demanda acessível por foco e toque, descoberta de ações condensadas e ausência de perda funcional.

Primeiro demonstrar o conjunto completo em dois temas neutros visualmente distintos, cada um claro e escuro. Depois cobrir individualmente todas as combinações, variantes, estados e transições de cada componente nos quatro contextos. Paletas, tokens e opções centralizados em CSS permitem troca sem JS obrigatório. Registrar herança, sobrescrita, foco, iluminação, efeitos e redução de movimento. Antes da produção, corrigir divergências e obter aprovação formal explícita com versão, escopo, responsável e data. Mudança material reabre a validação afetada.

São duas decisões explícitas e registradas. O aceite do conjunto completo autoriza o detalhamento visual individual no escopo permitido. O aceite da revisão integral dos protótipos e suas composições é requisito para a implementação correspondente. Uma matriz textual de propriedades pode anteceder o desenho. A aprovação da revisão visual não classifica suporte G3 nem atesta desempenho G6. O [protocolo](PROTOTIPACAO.md) especifica as provas de cada fase.

Verificar mobile, tablet e desktop em ambas as orientações, larguras intermediárias e extremos, 320/480/768/1024 CSS px, contêiner estreito em janela ampla, texto a 200%, zoom a 400%, conteúdos multilíngues, toque e teclado. Usar unidades relativas e limites intrínsecos. Justificar medidas absolutas. Reprovar corte, deformação, colisão, foco encoberto, rolagem acidental ou função inacessível. Isolar e justificar superfícies genuinamente bidimensionais.

Testar carga fria e quente, rede 2G, offline aplicável e falha parcial. Separar conteúdo essencial de skeleton com geometria estável. Progresso deve refletir trabalho real, assumir estado indeterminado sem denominador e indicar recuperação e erro. Avaliar alvos nativos e híbridos por necessidade, custo, equivalência e artefato. Homologar antes de publicar.

## G6. Otimização e não regressão cumulativa

O [protocolo de otimização por etapa e perfil](OTIMIZACAO.md) integra este requisito. Seu estudo sistemático é obrigatório em cada cadeia de geração e distribuição.

Comparar por perfil, mesmo cenário e ambiente fixado, **candidato, última versão aceita e referência histórica estável**. Registrar revisão, versões, configuração, máquina, amostras, dispersão e orçamentos antes do ensaio. Não substituir a referência por uma versão regressiva. Repetir medidas com cache frio e quente. Investigar ruído antes de aceitar. Sem base ou resultado conclusivo, manter o aceite pendente.

- Fonte e construção — medir duplicação, grafo de dependências, geração, expansões Sass, tempo e memória do build. Comparar variantes de mixins, seletores, reutilização e extração por custo efetivo.
- Artefato — inventariar módulos, efeitos colaterais, regras e seletores emitidos, código morto, duplicação entre chunks, assets, requests, bytes brutos/minificados/gzip/Brotli, parse, execução, memória e tempo até conteúdo útil e interação. Comparar item isolado, conjunto, integração e offline.
- Conferir saída reproduzível, hashes, licença, ordem, cascata, especificidade, DOM, API, acessibilidade, visual e comportamento. Otimização que apenas desloca custo ou degrada uma dessas dimensões reprova. Exigir correção e novo ensaio para qualquer piora confirmada, inclusive acumulada. Preservar a versão anterior para retorno.

## G7. Pesquisa e evolução contínuas

Manter o [inventário de procedência e critérios de reavaliação](ACERVO.md) por ciclo, sem versionar os arquivos externos.

A cada ciclo e mudança relevante, revisar código, documentação, releases, issues, relatos e recursos livres e Pro. Iniciar por Web Awesome e Adobe Spectrum, considerar Material 3, Tailwind UI, DaisyUI, Zag.js e Shoelace, deixando Fluent por último. Ampliar referências por categoria. Manter cópias permitidas em diretório local ignorado pelo Git, com origem, revisão, data, licença, limitações de acesso e permissão de uso. Não redistribuir material restrito. Catalogar cada capacidade, custo, limitações, decisão, teste e cobertura nativa por padrão, incluindo equivalentes próprios de todos os recursos Pro pertinentes. A ausência de acesso ou paridade permanece uma lacuna explícita.

Comparar alternativas da mesma categoria. Documentar hipótese, caso reproduzível, resultado observado, incerteza e critério de escolha. Atualizar norma e protótipo antes de qualquer evolução funcional. Repetir após validação com as falhas observadas e manter documentação e demonstração interativa por recurso e formato.

## G8. Rastreabilidade

A [matriz](IMPACTO.md) registra a origem e o estado deste ciclo. Cada edição preserva as obrigações ainda não comprovadas e identifica o produto responsável, cenários, evidências e impedimentos. A consulta deve incluir as issues vinculadas e seus critérios integrais. O encerramento exige verificação de todos os critérios da respectiva issue.
