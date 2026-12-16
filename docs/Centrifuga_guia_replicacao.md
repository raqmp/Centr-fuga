# Centrífuga — Guia de replicação integral do projeto
Versão documental: 11 de novembro de 2026

Âmbito: Portugal · Português europeu · Protótipo com cinco secções

Fonte principal do estado final: Criador.txt (protótipo interativo consolidado).

## 1. Finalidade e regras inegociáveis
A Centrífuga ajuda adultos dos 18 aos 65 anos a compreender o custo-benefício das lavagens de roupa em casa e
em lavandaria, tendo em conta consumos diretos, despesas de deslocação, orçamento e, opcionalmente,
rendimento líquido mensal. Deve apresentar custos mensais e recomendações personalizadas com base no
histórico de lavagens.

- Usar português de Portugal e restringir os dados factuais a Portugal.
- Utilizar o briefing e as fontes fornecidas como base de requisitos; recorrer a fontes externas apenas para confirmar máquinas, lavandarias, produtos, preçários e geografia em Portugal.
- Não inventar marcas, preços, consumos, tarifas, estabelecimentos ou fontes. Indicar «Por calcular», «Por confirmar» ou «Não disponível» quando necessário.
- Perguntar antes de assumir; separar facto verificado, informação introduzida pelo utilizador, estimativa e exemplo ilustrativo.
- Manter a última versão aprovada como referência única. Não modificar o protótipo sem pedido explícito do utilizador.
- Não pressupor sincronização automática entre chats: para reproduzir o estado, partilhar os ficheiros e a versão consolidada. A sincronização automática e a persistência não estão demonstradas nas fontes.

## 2. Materiais e ordem de consulta
1. Briefing de aplicação.docx — objetivos, experiência, interface, restrições e modo de trabalho.
2. Fontes de apps.docx — referências de experiência digital: https://urbansportsclub.com/pt ; https://my.coverflex.com/ ; https://helloclue.com/pt . São referências de aplicação, não fontes de preços de lavagens.
3. Fontes visuais.docx — material visual fornecido; consultar diretamente as imagens incorporadas. A extração textual não permite descrever com rigor todos os elementos.
4. Secções da Centrífuga.docx — cinco ligações de referência a conversas/etapas do projeto, transcritas no anexo.
5. Criador.txt — fonte de verdade operacional para reproduzir o protótipo integrado, com estrutura, estados, interações, textos e últimas correções.

## 3. Papéis e sequência de trabalho

### 3.1 Investigador — levantar e validar
Objetivo: converter o briefing em requisitos verificáveis e reunir dados portugueses fundamentados.

Passos recomendados para replicação (não constituem uma transcrição integral do histórico do chat Investigador):

1. Ler o briefing e inventariar requisitos obrigatórios, secundários e fulcrais.
2. Separar campos introduzidos pelo utilizador dos dados que exigem confirmação externa.
3. Definir para cada dado: descrição, unidade, fonte, data de consulta, âmbito geográfico e estado de verificação.
4. Investigar modelos e consumos por programa, preços de eletricidade e água aplicáveis, embalagens/doses de produtos, lavandarias e respetivos preçários, trajetos e combustíveis, apenas em Portugal.
5. Não extrapolar o consumo de um programa sem documentação do modelo. Distinguir preço pago de preço indicativo.
6. Entregar ao Criador uma tabela de dados validados, lacunas, fórmulas, fontes e limitações.

**Comando reutilizável — Investigador**

Assume o papel de Investigador da Centrífuga. Lê o briefing e os ficheiros de referência. Identifica os requisitos das cinco secções e os dados necessários para calcular custos de lavagens em Portugal. Para cada facto, indica fonte, data, unidade e grau de confirmação. Não inventes preços, marcas, consumos ou estabelecimentos. Se faltarem dados, assinala «Por confirmar» e propõe a forma de os obter. Não alteres o protótipo.

### 3.2 Criador — construir e integrar
Objetivo: transformar os requisitos e dados confirmados num protótipo navegável, coerente e interativo.

1. Consultar Criador.txt antes de qualquer alteração: é a base consolidada.
2. Reproduzir a identidade visual, cabeçalho, navegação de cinco separadores e estados de interação.
3. Implementar separadamente cada secção e testar os percursos antes de integrar.
4. Centralizar estados partilhados (máquina, registos, orçamento, morada e custos) quando a aplicação passar de demonstração a produto funcional.
5. Implementar apenas cálculos sustentados por entradas válidas; assinalar dependências externas.
6. Aplicar exclusivamente alterações pedidas pelo utilizador, preservando todos os elementos restantes.
7. Após cada alteração, entregar o protótipo completo, não apenas um excerto da secção alterada.
**Comando reutilizável — Criador**

Assume o papel de Criador da Centrífuga. Usa Criador.txt como versão-base e o briefing como especificação. Reproduz integralmente as cinco secções — Resumo, Máquina, Lavagens, Lavandarias e Perfil — mantendo textos, paleta, tipografia, estados e interações. Só altera o que eu pedir expressamente. Não inventes dados externos nem apresentes simulações como valores reais. Entrega sempre a versão completa e indica funcionalidades pendentes.

### 3.3 Revisor — auditar e devolver correções
Objetivo: identificar incoerências de requisitos, interface, cálculos, dados e regressões.

1. Comparar cada secção com o briefing e a versão consolidada.
2. Testar navegação, abertura/fecho de painéis, preenchimento, validação, guardar, editar e cancelar.
3. Confirmar coerência de nomes, alinhamentos, tamanhos, pesos de letra, cores e espaçamentos.
4. Verificar fórmulas, unidades, datas, arredondamentos e ausência de zeros fictícios.
5. Conferir que valores ilustrativos estão rotulados e que funcionalidades não implementadas não são apresentadas como operacionais.
6. Registar problemas com secção, passos de reprodução, comportamento esperado, comportamento observado e prioridade.
7. Pedir correções ao Criador sem editar autonomamente a versão aprovada; repetir testes após cada correção.
**Comando reutilizável — Revisor**

Assume o papel de Revisor da Centrífuga. Compara o protótipo integral com o briefing e Criador.txt. Audita as cinco secções, os fluxos, a consistência visual, os cálculos, a validação de dados, a origem das fontes e as limitações declaradas. Identifica erros concretos, com prioridade e proposta de correção. Não modifiques o protótipo; entrega uma lista de alterações para aprovação.

### 3.4 Ciclo de aprovação
Investigador → Criador → Revisor → aprovação do utilizador → Criador atualiza versão integral → Revisor valida
regressões. O Finalizador, quando usado, prepara a entrega e documentação sem alterar decisões aprovadas.

## 4. Identidade visual e princípios UX/UI
- Interface simples, elegante, prática e acessível; evitar excesso de informação.
- Tipografia prevista no briefing: Inter.

- Protótipo consolidado: verde-escuro #304B38, verde médio #547B52, verde-claro #EAF2DE, fundo claro #FAFAF5, contornos #DCE8D2 e destaque quente #FCE7D4/#C77A43. Confirmar a correspondência exata com o ficheiro visual original antes de fechar o design.
- Hierarquia tipográfica, contraste e espaçamento consistentes.
- Alvos táteis de 44×44 a 48×48 px conforme briefing; navegação acessível em telemóvel, com controlos alcançáveis.
- Formulários curtos, teclados adequados, ícones reconhecíveis e feedback de ações.
- Considerar iOS Human Interface Guidelines e Android Material Design.
- Carregamento: ícone de máquina de lavar cinzento que ganha cor progressivamente, previsto no briefing, não demonstrado como implementado.
- Microinterações discretas; distinguir componentes interativos de simples texto informativo.

## 5. Estrutura completa — cinco secções

### 5.1 Resumo
Objetivo: apresentar panorama mensal de gastos e oportunidades de poupança.

- Seletor de mês e ano.
- Cartão «Despesa mensal» com total, orçamento, percentagem utilizada e saldo disponível.
- Cartões «Lavagens em casa» e «Lavandaria e deslocações».
- Painel expansível «Onde podes poupar?» com três sugestões: poupar em casa, comparar casa/lavandaria e controlar orçamento.
- Estado atual: os montantes 42,80 €, 60,00 €, 27,80 € e 15,00 € são explicitamente dados ilustrativos, não resultados dos registos do utilizador.
- Para produção: substituir demonstração por agregação real de custos validados por mês e orçamento guardado.

### 5.2 Máquina
Objetivo: identificar a máquina, hábitos e tarifários para estimar custos por ciclo.

- Campo de marca/modelo e opção de fotografia (a identificação fotográfica está pendente).
- Programa habitual: Eco, Algodão, Sintéticos, Rápido, Outro / Não sei.
- Temperatura habitual: 20, 30, 40, 60 °C ou Não sei.
- Painel «Custos e dados avançados» com eletricidade, água e precisão.
- «Configurar custos»: fatura, configuração assistida e entrada manual de €/kWh e €/m³.
- Botão de guardar configuração, com confirmação apenas durante a demonstração.
- Pendências: dados técnicos reais por modelo/programa, leitura de faturas e imagens, cálculo efetivo de €/ciclo, gravação persistente.

### 5.3 Lavagens
Objetivo: registar ciclos e produtos e estimar frequência mensal.

- Indicadores de ciclos registados e frequência semanal.
- Formulário de lavagem: data, programa e temperatura; predefinições da Máquina com edição opcional.
- Produtos: Detergente e Amaciador; nome, formato/unidade, quantidade da embalagem, dose e preço pago.
- Leitura de código de barras apenas demonstrativa; edição manual de campos.
- Estimativa de preço por supermercado com lista: ALDI, Auchan, Continente, Intermarché, Lidl, Mercadona, Minipreço e Pingo Doce. A pesquisa de preços e o cálculo da média ainda não estão operacionais.
- Custo por dose quando existem preço, quantidade e dose válidos; custo total só quando ambos os produtos têm dados suficientes.
- Registo em memória da sessão, estimativa de lavagens por mês e custo doméstico ainda por calcular.

- Os produtos são opcionais; dados desconhecidos não equivalem a zero.

### 5.4 Lavandarias
Objetivo: registar serviços externos e deslocações.

- 1. Ponto de partida: morada habitual editável.
- 2. Escolher lavandaria: pesquisa por nome/localização, botão de mapa, favoritos e distância de ida e volta.
- 3. Custo da deslocação: por calcular até confirmar percurso, veículo, consumo e preço energético.
- 4. Orçamento mensal: preço por visita, número de visitas e opção de incluir deslocações.
- Cartão final «Resumo mensal da lavandaria» sem número: serviço mensal, deslocações mensais e total.
- Última correção aprovada: os quatro títulos numerados têm exatamente o mesmo tamanho e peso de letra; o resumo final não é numerado.
- Pesquisa/mapa, estabelecimentos, percurso e custos de deslocação requerem integração com fontes verificadas.

### 5.5 Perfil
Objetivo: definir orçamento, contexto financeiro, preferências e dados opcionais.

- «O teu orçamento mensal»: valor positivo em euros, validação e confirmação.
- «Rendimento pessoal»: rendimento líquido mensal opcional e peso percentual do orçamento.
- «Preferências de poupança»: equilibrar poupança e conveniência ou poupar ao máximo.
- «Precisão dos cálculos»: estados de confirmação de orçamento, água e consumos.
- «Dados e privacidade»: morada de referência, pesquisa no mapa, veículo, combustível, consumo médio e preço de referência.
- Combustíveis previstos: gasolina, gasóleo, GPL Auto, elétrico e híbrido.
- Preço de combustível/eletricidade pode ser introduzido manualmente; atualização automática está pendente.
- Persistência e sincronização completa entre secções não estão implementadas no protótipo fornecido.

## 6. Cálculos e validações
Regra transversal: apenas calcular com entradas numéricas válidas e unidades compatíveis; conservar valores em
falta como desconhecidos.

- Custo de detergente/amaciador por lavagem: preço_embalagem × dose_por_lavagem / quantidade_embalagem. Exige preço, quantidade e dose positivos e unidades compatíveis.
- Total dos dois produtos: custo_detergente + custo_amaciador apenas quando ambos são calculáveis; a ausência de amaciador deve ser tratada explicitamente numa implementação futura.
- Serviço de lavandaria por mês: preço_por_visita × visitas_por_mês.
- Peso do orçamento no rendimento: 100 × orçamento_mensal / rendimento_líquido_mensal.
- Frequência semanal do protótipo: para dois ou mais registos, número_de_registos / max(1, intervalo_entre_primeira_e_última_data_em_semanas).
- Previsão mensal do protótipo: frequência_semanal × 52 / 12.
- Custo de eletricidade (a implementar): kWh_por_ciclo × preço_efetivo_€/kWh, com origem e composição do preço verificadas.
- Custo de água (a implementar): (litros_por_ciclo / 1000) × preço_efetivo_€/m³, considerando componentes aplicáveis do tarifário, se relevantes.
- Viagem (a implementar): distância_ida_e_volta_km × consumo_por_100_km / 100 × preço_por_unidade; usar L e €/L ou kWh e €/kWh conforme veículo. Para híbridos, confirmar o método de cálculo.
- Custo doméstico mensal (a implementar): somatório dos custos de eletricidade, água e produtos por lavagem, multiplicado ou agregado pelo histórico adequado; custos de manutenção requerem definição de amortização.

- Despesa mensal total (a implementar): lavagens domésticas + serviços de lavandaria + deslocações incluídas, sem dupla contagem.
- Recomendação de lavagens (a implementar): usar orçamento, histórico, consumos e preferências; não afirmar otimização sem dados suficientes.
Atenção: a frequência implementada é uma aproximação com base no intervalo entre registos, não um modelo
estatístico robusto; deve ser revista para períodos curtos, duplicações e sazonalidade.

## 7. Funcionalidades exigidas pelo briefing mas ainda não concretizadas
- Recomendações efetivas de programa ótimo e número de lavagens semanal/mensal dentro do orçamento.
- Custos reais por programa e temperatura, com eficiência energética e capacidade da máquina.
- Custos médios de manutenção preventiva, avarias e reparações.
- Identificação automática da máquina por fotografia e leitura de faturas.
- Identificação de produtos por código de barras e preços verificados por supermercado.
- Pesquisa e seleção geográfica real de lavandarias portuguesas, distâncias e percursos.
- Tarifários locais atualizados de água e eletricidade e preços de combustível verificáveis.
- Persistência de dados, sincronização entre secções e integração completa dos cálculos no Resumo.
- Política de dados pessoais e mecanismos de proteção a especificar antes da disponibilização pública.

## 8. Procedimento de reconstrução passo a passo
1. Criar projeto e anexar os cinco ficheiros de referência originais.
2. Definir as regras de português europeu, Portugal, fontes verificadas, aprovação prévia e versão única.
3. Pedir ao Investigador matriz de requisitos e inventário de fontes, sem preenchimento fictício.
4. Abrir Criador.txt e reproduzir integralmente o código/estrutura do protótipo, incluindo todos os estados, funções auxiliares, componentes e cinco separadores; este guia não substitui esse código-fonte.
5. Validar visualmente o cabeçalho, navegação, paleta, tipografia, cartões e formulários.
6. Testar cada secção com valores válidos, vazios, inválidos e desconhecidos.
7. Confirmar a última alteração dos títulos numerados em Lavandarias.
8. Pedir ao Revisor auditoria e correções propostas; obter aprovação antes de modificar.
9. Aplicar alterações pontuais no Criador e voltar a entregar o protótipo completo.
10. Integrar progressivamente fontes reais, cálculos, persistência e privacidade, sem confundir funcionalidades previstas com as já existentes.
11. Arquivar versão, data, alteração aprovada e testes de regressão; usar o ficheiro consolidado mais recente como ponto de partida em qualquer chat.

## 9. Testes mínimos de aceitação
- Navegação entre as cinco secções sem perda inesperada de estado durante a sessão.
- Seletores, expansões e campos funcionam; botões apresentam feedback coerente.
- Valores vazios ou negativos não geram resultados monetários enganadores.
- Custos dos produtos só aparecem com dados suficientes e unidades compatíveis.
- Serviço mensal da lavandaria é preço por visita vezes visitas; com deslocações selecionadas mas não calculadas, o total permanece «Por calcular».
- Percentagem do rendimento só surge com orçamento e rendimento válidos.
- Resumo mantém o aviso de valores ilustrativos até ligação a dados reais.
- As quatro secções numeradas de Lavandarias têm títulos uniformes; o resumo mensal não é numerado.

- Nenhuma função pendente (mapa, fotografia, faturas, código de barras, atualização automática) é anunciada como já implementada.

## 10. Comandos de manutenção e passagem entre especialistas
Passagem Investigador → Criador

Eis os dados e requisitos confirmados para a Centrífuga. Usa apenas os elementos com fonte e unidade validadas. Mantém os restantes como «Por confirmar». Preserva a versão consolidada e identifica exatamente as alterações propostas.

Pedido de alteração ao Criador

Na versão consolidada da Centrífuga, altera apenas [secção / elemento / comportamento] para [resultado pretendido]. Mantém absolutamente tudo o resto igual. Reenvia o protótipo completo com as cinco secções e indica o que mudou.

Pedido de revisão

Revê a versão completa da Centrífuga após a alteração [descrição]. Verifica regressões nas cinco secções, regras do briefing, precisão dos cálculos e ausência de dados inventados. Não alteres o código; apresenta problemas e correções propostas.

Congelamento de versão

Considera esta a última versão aprovada do protótipo da Centrífuga. Não introduzas alterações por iniciativa própria. Qualquer alteração futura depende de instrução explícita e deve preservar os elementos não abrangidos pelo pedido.

## 11. Limites documentais e rastreabilidade
Este documento é uma síntese operacional de reconstrução, não uma transcrição cronológica integral de todas as
mensagens dos especialistas. O material disponível inclui o briefing, referências, cinco ligações e o texto da versão
consolidada do Criador. Não contém, em texto integral verificável neste conjunto de ficheiros, todos os comandos e
respostas históricos do Investigador e do Revisor. Os procedimentos e comandos apresentados para estes papéis
são, por isso, instruções de replicação propostas e não citações de ações passadas.

As cinco ligações de Secções da Centrífuga.docx são preservadas abaixo para consulta, caso estejam acessíveis. A
versão completa e executável do protótipo continua a exigir o conteúdo integral de Criador.txt.

## Anexo A — Ligações fornecidas para as cinco secções
1. https://chatgpt.com/s/t_6ad7f0b4041c8191b00eccab6aa2a070
2. https://chatgpt.com/s/t_6ad75ae25e1881919044ce8dce5b9ede
3. https://chatgpt.com/s/t_6ad794d3008c81918b3caa11b3f3a161
4. https://chatgpt.com/s/t_6ad7c95908048191b9c554a0f7da4875
5. https://chatgpt.com/s/t_6ad7f09ca7848191b66d6d05591e9734

## Anexo B — Lista de ficheiros indispensáveis
- Briefing de aplicação.docx
- Fontes de apps.docx
- Fontes visuais.docx
- Secções da Centrífuga.docx
- Criador.txt
Critério de conclusão: as cinco secções estão reproduzidas fielmente, os fluxos demonstrativos funcionam, as
limitações estão identificadas e quaisquer dados reais novos são sustentados por fontes portuguesas verificáveis.
