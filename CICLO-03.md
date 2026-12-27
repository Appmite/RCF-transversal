# O que já pode ser validado nas 11 issues restantes

Revisão consolidada de 26 e 27/12/2026, com datas em UTC. A organização tinha 15 issues no [levantamento inicial](IMPACTO.md). Quatro foram encerradas no [ciclo anterior](CICLO-02.md). As 11 restantes conservam pelo menos um critério que exige produto funcional, aprovação ou evidência indisponível. Em três delas foram assinalados oito critérios de aceite diretamente no GitHub, preservando a redação e o estado aberto.

## Mapa de decisão

| Issue | Resultado desta revisão | Por que permanece aberta |
|---|---|---|
| [Appmite #1](https://github.com/Appmite/Appmite/issues/1) | Critérios 1, 2 e 12 verificados. [Nove referências e três pares de layouts](https://github.com/Appmite/Appmite/blob/dev/docs/referencias-visuais.md), agrupamento e [montagem no DOM](https://github.com/Appmite/Appmite/blob/dev/docs/ensaio-dom.md). | O centro aceita páginas misturadas e irmãs diretas. Falta a composição configurável com contratos preservados. |
| [Appmite #2](https://github.com/Appmite/Appmite/issues/2) | Critérios 1, 3 e 11 verificados. [Regras reutilizáveis sob G5](PROTOTIPACAO.md), decisões de tecnologia e [conjunto editável](https://github.com/Appmite/Appmite/blob/dev/docs/prototipos/estudio/README.md). | O Figma retornou limite do plano Starter. A versão SVG não certifica colaboração, variantes reutilizáveis ou equivalência de autoria. |
| [Appmite #3](https://github.com/Appmite/Appmite/issues/3) | Percursos de registro, validação, seleção, mídia, filtros, dados, ajuda, inicialização e recuperação. Comparação de leituras e custo em banda restrita. | Revisão integral, aprovação formal, produto e homologação por ambiente. |
| [Appmite #4](https://github.com/Appmite/Appmite/issues/4) | Critérios de autoria migrados, inventários segregados e [levantamento dos canais](https://github.com/Appmite/site/blob/dev/PUBLICACAO.md). | Governança instalada em todos os consumidores, autonomia, formatos, URLs e publicação real ainda sem aceite. |
| [Appmite #6](https://github.com/Appmite/Appmite/issues/6) | [43 montagens dos controles](https://github.com/Appmite/componentes/blob/dev/inventario.md) e [interferência no envio](https://github.com/Appmite/componentes/blob/dev/ENSAIO-FORMULARIO.md). | MenuX e NavIcon continuam acoplados. Omitir checked, serializar o HTML e reutilizar escopos produzem efeitos diferentes. O corte dos caminhos antigos requer provas adicionais. |
| [Appmite #7](https://github.com/Appmite/Appmite/issues/7) | [Mapa, artigo assimétrico e páginas independentes](https://github.com/Appmite/Appmite/blob/dev/docs/adaptacao.svg) com adaptação explícita, além dos seis desenhos originais. | A liberdade de composição precisa ser demonstrada pelo núcleo real. |
| [RCF-transversal #1](https://github.com/Appmite/RCF-transversal/issues/1) | [Execução comparada de dois menus e exame das 18 referências Pro](COMPARACAO.md). [Guia dos dez módulos](https://github.com/Appmite/docs_site/blob/dev/ROTEIROS.md) por titular. | Acesso público à documentação não comprova equivalência funcional. Faltam os exemplos executáveis do produto no portal e os ciclos de evolução. |
| [RCF-transversal #2](https://github.com/Appmite/RCF-transversal/issues/2) | 24 estados × dois temas × dois modos × três tamanhos. 3.396 destinos verificados. | Fase de conjunto em revisão. Nenhuma aprovação inferida. Desenho especializado de cada controle só após aprovação da fase 1. |
| [RCF-transversal #3](https://github.com/Appmite/RCF-transversal/issues/3) | [Contraprova de ampliação](https://github.com/Appmite/Appmite/blob/dev/docs/prototipos/ampliacao/README.md). O formulário reorganizado em 320 px passa nos quatro contextos. | Dobrar o texto sem reorganizar provocou interseções em todos os quadros fixos. A resposta do produto a redimensionamento, zoom, rotação e conteúdo real ainda precisa de teste. |
| [RCF-transversal #6](https://github.com/Appmite/RCF-transversal/issues/6) | Preenchimento de formulário sem JS e [custo por seleção](https://github.com/Appmite/cdn/blob/dev/CUSTO.md). | Permanecem ausentes as entregas independentes comprovadas e as classificações por capacidade e versão. |
| [boothtml #1](https://github.com/Appmite/boothtml/issues/1) | Critérios 2 e 4 verificados. [Nove provas adicionais de fila e configuração](https://github.com/Appmite/boothtml/blob/dev/DIAGNOSTICO.md). | Estado de inicialização, erro HTTP aceito, resolução parcial, caminhos de worker, compatibilidade de mensagens, recuperação, licenças e integração exigem correção ou comprovação pelo titular. |

## Impacto coordenado de G1

| Titular | Base → evidência em dev | Atribuição e decisão |
|---|---|---|
| RCF-transversal | cdc7855 → 07b4b5a e 9bc2284 | Recebe a orientação geral de autoria e interação. O conteúdo específico dos quadros permanece local. |
| Appmite | 820dcc5 → 31f1ea8 | Recebe o caso de uso de G5 e o mapa dos oito elementos estruturais com os vínculos para os módulos de origem. Preserva o TODO e a fachada. |
| componentes | 9d40592 → 244eb2b | Recebe as fichas dos dois controles, regras sobre omissão, dados auxiliares e foco. Não assume autoridade sobre o layout. |
| boothtml | e5f8403 → 131e97d | Define como provar progresso e desfecho. O consumidor mantém a apresentação e a continuidade do trabalho. |
| site | 5428cf6 → 0e53560 | Detém os destinos institucionais. Os endereços previstos não substituem as URLs configuradas sem prova. |
| docs_site | 1f148f8 → 40b2ac0 | Centraliza a consulta sem duplicar a especificação ou o código de produção. |
| cdn | 8e8efad → 847b547 | Responde por integridade e custos de distribuição. Não publica o protótipo como ativo de produção. |

O [inventário de layout](https://github.com/Appmite/Appmite/blob/dev/docs/inventario.md) e o dos controles somam 443 montagens sem exceção no recorte. A prova de ordem do ciclo anterior, com 484 entradas, é outro experimento. Não somar os resultados como cobertura funcional. Uma assinatura de classes pode divergir sem mudar a aparência e pode coincidir apesar de estados diferentes.

## Governança e retorno

A [proposta de cabeçalhos](https://github.com/Axiotrel/governance/issues/2) foi encerrada pelo mantenedor. A [referência à versão 0.0.23](https://github.com/Axiotrel/governance/issues/2#issuecomment-5081693351) não foi encontrada no endpoint de release por tag. Na [versão 0.1.27](https://github.com/Axiotrel/governance/releases/tag/v0.1.27), o ZIP oficial de 677.817 bytes passou pela comparação com o digest anunciado. O manifesto inclui repository.json e o arquivo contém metadata. A [memória da FT-009](https://github.com/Appmite/Appmite/blob/dev/.agents/continue.ia) registra o digest e distingue essa evidência do consumo local.

O lock do Appmite aponta à versão 0.0.20. O RCF passou no verificador próprio e a verificação geral continua bloqueada pelo cabeçalho de archive.js. Os outros seis repositórios não têm AGENTS.md raiz versionado. Não foi instalado nem atualizado runtime gerenciado. Preservar a origem do consumo e as versões anteriores até que o mecanismo oficial de instalação, os testes e a FT-040 possam ser executados e aprovados. Nenhum domínio, workflow, artefato servido ou configuração de release foi alterado.

Em caso de divergência dos documentos, usar as revisões da tabela para conferir a origem e corrigir o titular. As decisões publicadas em dev não alteram os artefatos do consumidor. A FT-041 continua em corte condicionado e a FT-027 em caracterização parcial.
