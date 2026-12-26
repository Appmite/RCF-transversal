# Anexo de G2 e G3 — contratos preservados

Origem [Appmite, §15 e nota 1](https://github.com/Appmite/Appmite/blob/833d3ede165c257dd565c5d20f7b0f0db75409dd/RCF.md#L347). A numeração original foi mantida para rastreabilidade. Aplicar em conjunto com o [RCF global](RCF.md).

## 15. Integração com frameworks e componentes de terceiros

1. O repositório DEVE admitir integração plena, controlada e não destrutiva com frameworks, bibliotecas, componentes, subcomponentes, extensões, plugins, adaptadores e dependências de terceiros, incluindo, sem limitação:
   1. Web Awesome;
   2. Zag.js;
   3. Font Awesome;
   4. DaisyUI;
   5. Tailwind CSS.

2. A integração DEVE preservar simultaneamente:
   1. a arquitetura, os contratos, os padrões e as normas internas do repositório;
   2. a estrutura, o ciclo de vida, os contratos, os estados e as expectativas operacionais da tecnologia integrada;
   3. a compatibilidade entre componentes internos e externos;
   4. a possibilidade de atualização, substituição ou remoção da dependência sem corrupção estrutural desnecessária.

3. Nenhuma integração PODE:
   1. exigir adulteração direta e permanente do código-fonte da dependência;
   2. romper sua composição, herança, encapsulamento, contexto, eventos, propriedades, atributos, slots, providers, stores ou mecanismos equivalentes;
   3. reimplementar internamente, de forma incompatível, comportamento pertencente ao framework externo;
   4. converter componentes externos em estruturas proprietárias irreversíveis;
   5. subordinar a arquitetura global do repositório às particularidades dispensáveis de uma única dependência;
   6. produzir acoplamento que impeça atualização, isolamento, substituição ou teste independente.

4. A integração DEVE ocorrer por contratos públicos, estáveis e documentados da tecnologia externa, incluindo, conforme aplicável:
   1. APIs;
   2. propriedades e atributos;
   3. eventos;
   4. slots;
   5. hooks;
   6. providers e contextos;
   7. primitives;
   8. tokens;
   9. classes utilitárias;
   10. temas;
   11. adaptadores;
   12. pontos oficiais de extensão.

5. APIs internas, não documentadas, experimentais, privadas ou dependentes de detalhes de implementação NÃO DEVEM ser utilizadas, salvo inexistência de alternativa tecnicamente adequada e mediante:
   1. isolamento explícito;
   2. justificativa registrada;
   3. teste de compatibilidade;
   4. mecanismo de substituição;
   5. limitação do impacto ao menor escopo possível.

6. A tecnologia externa DEVE ser integrada por camada de compatibilidade proporcional à sua complexidade. Essa camada PODE assumir a forma de componente adaptador, wrapper, hook, função, serviço, provider, diretiva, utilitário ou mecanismo equivalente, desde que:
   1. seja pequena, coesa e especializada;
   2. não replique integralmente a API externa;
   3. exponha apenas o contrato necessário ao repositório;
   4. preserve acesso às capacidades legítimas da dependência;
   5. não oculte funcionalidades necessárias sem justificativa;
   6. não altere semanticamente dados, eventos ou estados sem contrato explícito.
   7. não altere (tanto quanto possível) a forma de uso, permitindo que a documentação de uso original do terceiro ainda seja verdadeira

7. Wrappers NÃO DEVEM aprisionar a dependência. Eles DEVEM:
   1. preservar propriedades, eventos, referências e atributos relevantes;
   2. permitir extensão controlada;
   3. encaminhar contratos compatíveis quando tecnicamente seguro;
   4. manter tipagem equivalente ou mais restritiva, nunca enganosa;
   5. documentar diferenças deliberadas em relação ao componente original;
   6. evitar abstrações genéricas que eliminem capacidades específicas úteis.

8. Componentes externos PODEM ser utilizados diretamente quando:
   1. já forem compatíveis com a arquitetura do repositório;
   2. não exigirem adaptação estrutural;
   3. o uso direto reduzir complexidade e acoplamento;
   4. não comprometerem consistência, acessibilidade, testabilidade ou manutenção.

9. Adaptadores DEVEM ser introduzidos apenas quando houver necessidade concreta de:
   1. normalização de propriedades ou eventos;
   2. integração com estado, contexto ou ciclo de vida interno;
   3. aplicação uniforme de contratos do projeto;
   4. compatibilidade entre tecnologias;
   5. isolamento de instabilidade ou variação de versão;
   6. preservação de acessibilidade, tema, localização ou comportamento transversal.

10. A integração entre múltiplos frameworks NÃO DEVE formar dependências circulares nem exigir conhecimento recíproco indevido. Cada integração DEVE depender preferencialmente:

11. de contratos neutros do projeto;

12. de tipos compartilhados;

13. de eventos ou interfaces estáveis;

14. de adaptadores unidirecionais;

15. de composição externa à implementação dos componentes envolvidos.

16. Componentes, subcomponentes e dependências transitivas DEVEM ser tratados como parte efetiva da superfície de integração quando influenciarem:

17. renderização;

18. estilização;

19. acessibilidade;

20. eventos;

21. estado;

22. foco;

23. portalização;

24. sobreposição;

25. hidratação;

26. empacotamento;

27. carregamento;

28. segurança;

29. compatibilidade de runtime.

30. A integração NÃO DEVE presumir que apenas o componente de nível superior define o comportamento. Dependências internas relevantes, primitives, portais, máquinas de estado, ícones, temas, utilitários e mecanismos auxiliares DEVEM ser considerados na análise de compatibilidade.

31. O repositório DEVE evitar colisões entre tecnologias externas, incluindo:

32. nomes de classes;

33. seletores globais;

34. resets;

35. variáveis CSS;

36. tokens;

37. camadas CSS;

38. z-index;

39. portais;

40. eventos globais;

41. atalhos;

42. atributos;

43. identificadores;

44. tipos;

45. plugins de build;

46. transformações de código.

47. Colisões inevitáveis DEVEM ser resolvidas por escopo, namespace, encapsulamento, ordenação explícita, camada de compatibilidade ou configuração oficial, nunca por sobrescritas globais frágeis ou dependentes de ordem incidental.

48. Estilos, temas, tokens e utilitários externos DEVEM ser integrados sem destruir:

49. a semântica visual do componente original;

50. os contratos de tema da dependência;

51. os tokens normativos do projeto;

52. a previsibilidade da cascata;

53. a capacidade de atualização independente.

54. Sobrescritas visuais de componentes externos DEVEM utilizar pontos oficialmente suportados, como:

55. tokens;

56. propriedades customizadas;

57. parts;

58. atributos;

59. variantes;

60. temas;

61. APIs de composição;

62. classes ou hooks expressamente destinados à customização.

63. Seletores profundos, dependência da estrutura DOM interna ou sobrescritas baseadas em marcação privada NÃO DEVEM ser usados, salvo necessidade excepcional submetida às salvaguardas previstas para APIs instáveis.

64. A adoção de Tailwind CSS, DaisyUI ou mecanismo utilitário equivalente NÃO DEVE contaminar contratos públicos de componentes reutilizáveis quando isso:

65. expuser detalhes internos desnecessários;

66. impedir uso fora do contexto da biblioteca;

67. exigir repetição excessiva;

68. comprometer legibilidade, composição ou manutenção;

69. dificultar substituição da tecnologia.

70. Classes utilitárias PODEM compor internamente componentes e layouts, desde que permaneçam compatíveis com a arquitetura, a política de estilização e os limites definidos pelo RCF.

71. A integração com bibliotecas de ícones, incluindo Font Awesome, DEVE preservar:

72. acessibilidade;

73. dimensionamento;

74. herança ou configuração de cor;

75. alinhamento;

76. consistência visual;

77. carregamento eficiente;

78. seleção apenas dos recursos efetivamente utilizados.

79. Ícones NÃO DEVEM introduzir dependência estrutural desnecessária. O componente consumidor DEVE depender de contrato de ícone ou representação equivalente quando a substituição futura for requisito razoável.

80. A integração com componentes baseados em Web Components, incluindo Web Awesome, DEVE considerar:

81. registro de custom elements;

82. carregamento assíncrono;

83. atributos e propriedades;

84. eventos customizados;

85. Shadow DOM;

86. slots;

87. parts;

88. referências;

89. hidratação;

90. tipagem TSX;

91. definição de elementos intrínsecos quando necessária.

92. A integração com primitives ou máquinas de estado, incluindo Zag.js, DEVE preservar:

93. o modelo de estado original;

94. transições válidas;

95. propriedades de máquina;

96. eventos;

97. contexto;

98. normalização de atributos;

99. requisitos de acessibilidade;

100. independência entre lógica comportamental e renderização.

101. A lógica proveniente de primitives externas NÃO DEVE ser parcialmente copiada ou reinterpretada de forma a romper suas garantias. O repositório DEVE consumir o contrato oficial ou implementar solução própria integralmente independente.

102. Tipos externos DEVEM ser preservados, reutilizados, estendidos ou adaptados de forma explícita. É VEDADO:

103. substituir tipos precisos por `any`;

104. ocultar incompatibilidades por coerção indiscriminada;

105. declarar compatibilidade inexistente;

106. duplicar tipos externos sem necessidade;

107. manter tipos locais divergentes do runtime real.

108. Declarações auxiliares de tipos DEVEM limitar-se às lacunas reais de integração e permanecer isoladas, documentadas e testadas.

109. A integração DEVE ser compatível com:

110. execução local;

111. build de produção;

112. testes;

113. renderização suportada pelo projeto;

114. carregamento assíncrono;

115. divisão de código;

116. tree shaking;

117. ambientes sem DOM, quando aplicável;

118. políticas de conteúdo e segurança adotadas.

119. Dependências externas NÃO DEVEM ser importadas integralmente quando houver mecanismo seguro e oficial para importar apenas módulos, componentes, estilos ou ícones necessários.

120. O custo líquido da integração DEVE ser avaliado quanto a:

121. tamanho de bundle;

122. tempo de inicialização;

123. memória;

124. renderizações;

125. efeitos globais;

126. CSS gerado;

127. duplicação de dependências;

128. compatibilidade entre versões;

129. manutenção futura.

130. Dependências equivalentes ou sobrepostas DEVEM ter responsabilidades delimitadas. O repositório NÃO DEVE utilizar simultaneamente múltiplas tecnologias para a mesma finalidade sem justificativa técnica e fronteiras explícitas.

131. A existência de integração com uma tecnologia NÃO implica sua adoção obrigatória, vinculo obrigatório, depêndência implicita ou explicita, em todos ou parte dos componentes. Cada uso DEVE ser proporcional, localizado e tecnicamente justificável.

132. Componentes externos DEVEM obedecer aos requisitos funcionais, semânticos, responsivos, visuais, de acessibilidade e de desempenho do projeto, sem que isso autorize corrupção de seus contratos internos.

133. Quando um componente externo não puder atender a requisito obrigatório sem adulteração estrutural insegura, DEVE-SE, nesta ordem:

134. utilizar extensão oficial;

135. compor externamente;

136. criar adaptador isolado;

137. substituir o componente;

138. implementar alternativa própria.

139. Patches diretos em dependências somente PODEM ser adotados como medida extremamente excepcional, temporária e rastreável, quando:

140. não houver alternativa viável;

141. a correção for indispensável;

142. o patch for mínimo;

143. houver teste específico;

144. sua remoção futura estiver prevista;

145. a atualização da dependência não puder descartá-lo silenciosamente.

146. Cada integração relevante DEVE possuir testes proporcionais que validem:

147. renderização;

148. propriedades e atributos;

149. eventos;

150. estado;

151. foco;

152. acessibilidade;

153. composição;

154. estilização;

155. teardown;

156. atualização da dependência;

157. coexistência com demais frameworks adotados.

158. Atualizações de dependências integradas DEVEM ser verificadas quanto a alterações de API, tipos, DOM, estilos, comportamento, acessibilidade, empacotamento e dependências transitivas.

159. A integração DEVE degradar de forma previsível quando recurso externo opcional estiver ausente, indisponível ou falhar. A falha de uma dependência NÃO DEVE corromper componentes não relacionados.

160. Recursos opcionais DEVEM possuir limites explícitos de erro, fallback, carregamento e inicialização, conforme a arquitetura aplicável.

161. A documentação técnica DEVE registrar, para cada integração não trivial:

162. finalidade;

163. fronteira de responsabilidade;

164. ponto de entrada;

165. contrato utilizado;

166. limitações;

167. estratégia de atualização;

168. riscos de compatibilidade;

169. testes correspondentes.

170. Em caso de aparente conflito entre este item e as normas anteriores, DEVE-SE aplicar interpretação cumulativa:

171. este item regula interoperabilidade externa;

172. os itens anteriores continuam regulando arquitetura, componentização, estilização, comportamento e responsabilidades internas;

173. nenhuma norma anula a outra quando seus objetos forem distintos;

174. a solução DEVE satisfazer simultaneamente todos os requisitos aplicáveis.

## <sup>[1]</sup> PURO CSS: CSS/Sass prioritário, não exclusivo

Diretriz não se aplica a componentes de terceiros.

1. A implementação visual, estilística, responsiva e de estados DEVE priorizar CSS/Sass nativo sempre que este realizar o comportamento requerido de forma suficiente, robusta, acessível, sustentável e compatível com o ambiente-alvo.

2. A expressão **CSS/Sass puro** refere-se à tecnologia prioritariamente responsável pela estilização, pelo leiaute, pela responsividade e pelos estados visuais declarativos. Ela NÃO implica:
   1. segregação da interface em arquivos exclusivamente CSS/Sass;
   2. rejeição de componentes;
   3. substituição da arquitetura TSX;
   4. concentração de estrutura, marcação ou comportamento em folhas de estilo;
   5. redução da modularidade, reutilização, composição ou encapsulamento definidos pelo RCF.

3. A prioridade por CSS/Sass e a componentização eficiente são requisitos cumulativos e complementares. CSS/Sass DEVE permanecer responsável pelo que pertence à estilização; TSX, quando adotado pelo repositório, DEVE preservar a estrutura, composição, segregação e integração declarativa dos componentes conforme o RCF.

4. Esta especificação NÃO DEVE ser interpretada como conflitante com normas de componentização, modularização, segregação arquitetural ou reutilização. Os respectivos contextos se somam e NÃO se anulam:
   1. CSS/Sass define prioritariamente **como o componente é apresentado e se adapta visualmente**;
   2. TSX define prioritariamente **como o componente é estruturado, composto, parametrizado e integrado**;
   3. TypeScript/JavaScript complementa exclusivamente **o comportamento runtime que exceda a competência prática do CSS/Sass**.

5. JavaScript, TypeScript ou TSX NÃO DEVEM substituir recursos adequadamente realizáveis por CSS/Sass, incluindo:
   1. seletores, combinadores e pseudoclasses;
   2. pseudoelementos;
   3. estados nativos de elementos;
   4. media queries e container queries;
   5. propriedades condicionais, funções e variáveis CSS;
   6. Grid, Flexbox, posicionamento, overflow e recursos responsivos nativos;
   7. estruturas declarativas como `input + label`, `details + summary` ou equivalentes semanticamente adequados.
   8. alterância de modo claro/escuro (quando tecnicamente possível).

6. A vedação anterior NÃO impede que a estrutura necessária ao funcionamento desses recursos seja declarada e encapsulada em componentes TSX. Um componente PODE gerar a marcação semântica necessária, desde que o efeito visual ou responsivo permaneça implementado por CSS/Sass quando este for suficiente.

7. A prioridade por CSS/Sass NÃO implica exclusividade. JavaScript, TypeScript ou TSX PODEM complementar a implementação quando o comportamento depender de estado, observação, medição, validação, cálculo ou alteração efetiva em runtime que:
   1. não possa ser detectada ou tratada adequadamente por CSS/Sass;
   2. exija reação determinística a mudanças reais do ambiente, conteúdo ou geometria;
   3. produza ganho líquido real (tecnicamente justificável e verificável) de robustez, desempenho, acessibilidade ou usabilidade (ADICIONAR notas no código e no RCF [via arquivo anexo separado] adicionando caso, situação e justificativa, de forma ultrasuscinta, pra garantir a restreabilidade)
   4. não duplique lógica declarativa já adequadamente expressável por CSS/Sass.

8. Quando TSX integrar o repositório, componentes, propriedades, referências, estados, efeitos e composição declarativa DEVEM aderir plenamente ao padrão arquitetural e ao runtime TSX adotados pelo projeto. É VEDADO introduzir manipulação imperativa paralela do DOM quando o mesmo resultado puder ser obtido adequadamente pelo fluxo declarativo do componente.

9. A exigência de CSS/Sass prioritário NÃO autoriza:
   1. eliminar componentes TSX existentes ou normativamente exigidos;
   2. substituir composição por marcação monolítica;
   3. duplicar estruturas para atender variações visuais;
   4. transferir responsabilidade estrutural ao CSS/Sass;
   5. romper encapsulamento, tipagem, contratos, propriedades ou ciclos de vida;
   6. contrariar a segregação eficiente determinada pelo RCF.

10. Em ambientes TSX:

11. a estrutura semântica DEVE ser declarada no componente;

12. componentes DEVEM permanecer segregados segundo responsabilidade, coesão, reutilização e limites definidos pelo RCF;

13. CSS/Sass DEVE permanecer responsável pela apresentação, pelo leiaute, pelos estados visuais e pela adaptação declarativa;

14. propriedades, atributos, classes, variantes e variáveis CSS DEVEM constituir a interface preferencial entre o componente e sua estilização;

15. estado do componente DEVE representar apenas informação runtime necessária à renderização ou ao comportamento;

16. referências ao DOM DEVEM limitar-se a observação, medição ou integração não realizável declarativamente;

17. efeitos DEVEM possuir dependências mínimas, determinísticas e corretamente encerradas;

18. listeners, observers, timers e demais recursos DEVEM ser removidos no ciclo de desmontagem;

19. re-renderizações, medições e mutações redundantes DEVEM ser evitadas.

20. A estilização de componentes TSX PODE ser segregada conforme o padrão arquitetural do repositório, incluindo folhas globais controladas, módulos, partials, escopos, camadas, tokens, mixins ou estratégias equivalentes em CSS/Sass. A forma de segregação DEVE obedecer ao RCF e NÃO altera a prioridade material do CSS/Sass sobre a lógica visual.

21. São usos admissíveis de JavaScript, TypeScript ou TSX, quando não resolvíveis adequadamente por CSS/Sass:

22. acompanhamento de redimensionamento de viewport, contêiner ou componente;

23. reação a alterações de orientação, escala ou geometria;

24. medição de overflow efetivo;

25. detecção de colisão, truncamento ou insuficiência espacial;

26. observação de conteúdo dinâmico cuja dimensão não seja previsível declarativamente;

27. preservação de barras de ferramentas, cabeçalhos e componentes que NÃO POSSAM quebrar o leiaute, ocultar conteúdo essencial ou introduzir rolagem indevida;

28. agrupamento automático de itens excedentes em menus, submenus, grupos expansíveis ou recurso visual equivalente previsto pelo projeto;

29. coordenação runtime entre componentes quando inexista mecanismo CSS/Sass suficiente.

30. O agrupamento responsivo de itens DEVE preservar, conforme aplicável:

31. ordem e prioridade funcional;

32. acessibilidade por teclado e tecnologia assistiva;

33. foco atual e continuidade de interação;

34. estado selecionado, expandido, pressionado ou ativo;

35. semântica, rótulos e atalhos;

36. aderência às normas visuais e funcionais do RCF;

37. retorno automático dos itens à posição original quando houver espaço suficiente;

38. limites e contratos dos componentes TSX envolvidos.

39. Toda complementação por JavaScript, TypeScript ou TSX DEVE:

40. limitar-se estritamente ao comportamento que exceda a competência prática do CSS/Sass;

41. preservar no CSS/Sass toda regra nele expressável com precisão equivalente;

42. preservar a componentização e a segregação arquitetural definidas pelo RCF;

43. ser cirúrgica, pequena, leve e especializada;

44. possuir baixo acoplamento, alta coesão e reutilização em contextos equivalentes;

45. evitar duplicação de breakpoints, estados e regras visuais;

46. reagir somente a alterações relevantes;

47. minimizar listeners, observers, medições, mutações, reflows, repaints e renderizações;

48. evitar polling quando houver evento ou mecanismo observável adequado;

49. utilizar APIs nativas eficientes, como `ResizeObserver`, `MutationObserver`, `IntersectionObserver` ou equivalentes, somente quando necessárias;

50. possuir inicialização, atualização e encerramento determinísticos;

51. degradar graciosamente quando indisponível, desabilitada ou inoperante;

52. obedecer integralmente às normas arquiteturais, visuais, funcionais, responsivas, semânticas e de acessibilidade do RCF aplicável.

53. Em TSX, a lógica complementar reutilizável DEVE, conforme o padrão do repositório, ser encapsulada em componente, hook, função, serviço ou utilitário especializado. Tal unidade:

54. NÃO DEVE incorporar estilização específica desnecessária;

55. DEVE aceitar configuração declarativa;

56. NÃO DEVE depender de seletores globais frágeis;

57. DEVE operar preferencialmente sobre referências ou elementos explicitamente fornecidos;

58. DEVE expor apenas estado ou eventos estritamente necessários;

59. NÃO DEVE assumir framework, componente ou leiaute específico além do indispensável;

60. DEVE permitir reutilização sem replicação da lógica;

61. NÃO DEVE absorver responsabilidades visuais adequadamente resolvidas por CSS/Sass.

62. Havendo solução CSS/Sass capaz de realizar inclusive a detecção, adaptação e reorganização requeridas com precisão, compatibilidade e custo equivalentes, esta DEVE prevalecer sobre qualquer lógica baseada em JavaScript, TypeScript ou TSX, sem prejuízo da preservação do componente TSX responsável por declarar e encapsular a estrutura correspondente.

63. Soluções híbridas DEVEM manter separação estrita de responsabilidades:

64. **TSX:** estrutura semântica, composição declarativa, componentização, propriedades e integração com o ciclo de vida;

65. **CSS/Sass:** apresentação, leiaute, responsividade, transições e estados visuais declarativos;

66. **JavaScript/TypeScript:** exclusivamente observação, medição, cálculo ou decisão runtime não expressável adequadamente por CSS/Sass;

67. **estado TSX:** somente o resultado mínimo necessário para refletir essa decisão na composição declarativa.

68. Quando uma responsabilidade abranger mais de uma camada, a implementação DEVE ser decomposta segundo sua natureza:

69. a estrutura permanece no componente;

70. a regra visual permanece no CSS/Sass;

71. a detecção excepcional permanece na lógica runtime;

72. a comunicação entre as camadas ocorre por contrato mínimo, explícito e tipado.

73. JavaScript, TypeScript ou TSX NÃO DEVEM ser empregados por conveniência, preferência do implementador, abstração prematura ou simplificação local quando:

74. CSS/Sass resolver adequadamente o requisito visual;

75. a solução aumentar complexidade, dependências, acoplamento ou custo de execução;

76. introduzir divergência entre estado lógico e visual;

77. exigir manutenção duplicada de regras responsivas;

78. comprometer acessibilidade, progressividade ou degradação funcional;

79. não produzir benefício técnico líquido demonstrável.

80. CSS/Sass prioritário também NÃO DEVE ser invocado para justificar:

81. ausência de componentização;

82. componentes excessivamente extensos ou monolíticos;

83. acoplamento entre estrutura e estilização;

84. duplicação de marcação;

85. perda de tipagem ou contratos;

86. descumprimento da arquitetura TSX;

87. violação de qualquer norma superior ou complementar do RCF.
