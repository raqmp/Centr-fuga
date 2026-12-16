# Briefing original — transcrição textual

> Transcrição textual extraída do ficheiro DOCX fornecido. As imagens e a formatação originais não são reproduzidas integralmente nesta versão.

<PARSED TEXT FOR PAGE: 1 / 11>Briefing de aplicação — Centrífuga
Custo-benefício de lavagens de roupa
Visão geral do projeto

Desenvolver uma aplicação que permita ao usuário de
compreender o custo-benefício das suas lavagens de roupa
aplicado ao seu salário pessoal e despesas diretas e indiretas de
consumo.

A aplicação deverá ser prática e acessível, simples e elegante.

Público – Adultos entre os 18 e 65 anos. Utilizadores de
máquina própria e de lavandarias.

Objetivos principais

   Reconhecer a máquina de lavar roupa do utilizador e as
     suas respetivas características técnicas (em particular, a
     capacidade de carga, a eficiência energética e quaisquer
     funcionalidades adicionais que permitam um menor
     custo de utilização)
   Recolher dados sobre a regularidade de lavagens do
     utilizador
   Recolher dados sobre o salário líquido mensal do
     utilizador
   Aconselhar sobre a eficácia de programas da máquina de
     lavar selecionada para obter o melhor custo-benefício de
     utilização
   Apresentar dados sobre os custos de eletricidade por cada
     lavagem, conforme o consumo de energia por
     temperatura dos programas
   Apresentar dados sobre os custos de água por cada
     lavagem, conforme o gasto de litros por ciclo, dependendo<PARSED TEXT FOR PAGE: 2 / 11>    da eficiência da máquina, do tarifário local e do programa
    selecionado
   Aconselhar o custo por dose do detergente e amaciador
    utilizados e recomendar marcas mais económicas)
   Aconselhar uma média de lavagens recomendada por
    semana (com base na máquina de lavar, o melhor
    programa, o custo de eletricidade, o custo de água, o
    detergente e amaciador utilizados e o salário líquido do
    utilizador) para atingir uma despesa mensal mais
    económica ou pré-definida pelo utilizador.
   Disponibilizar o custo médio de manutenção e avarias da
    máquina de lavar do utilizador: Limpeza periódica do
    filtro, da borracha e descalcificação, assim como
    eventuais arranjos (como substituição da resistência ou
    da bomba).

Objetivos secundários

   Adicionar custos de lavagens feitas em lavandaria à
    despesa mensal de lavagens de roupa
   Calcular o custo médio de combustível utilizado para a
    deslocação à lavandaria em questão:
    1. Recolher localização base do utilizador, identificar
       localização da lavandaria utilizada, calcular a distância
       entre os dois pontos e o custo médio de combustível
       necessário para perfazer tanto a ida, como a volta do
       percurso.
    2. Possibilidade de adicionar o modelo específico de carro
       e combustível utilizado para uma melhor exatidão de
       custo de deslocação.
   Adaptar a recomendação da média de lavagens feitas na
    máquina de lavar, com base nas lavagens adicionais feitas<PARSED TEXT FOR PAGE: 3 / 11>     em lavandaria, para continuar a atingir a despesa mensal
     mais económica ou pré-definida pelo utilizador.

Objetivos fulcrais

   Permitir ao utilizador de visualizar os seus custos mensais
     em lavagens de roupa, sejam estas feitas na sua máquina
     de lavar pessoal ou em lavandaria
   Obter uma recomendação personalizada de lavagens de
     roupa mensais para atingir o resultado mais económico
     ou pré-definido pelo utilizador, com base no seu histórico
     de lavagens.

UX (Experiência de Utilizador)

Estrutura de navegação prática, simples e objetiva.

UI (Interface do Utilizador)

Visualmente apelativa, mas, acima de tudo, funcional e
intuitiva. Deve permitir que o utilizador realize as suas tarefas
sem que a interface seja um obstáculo.

  1. Clareza e Simplicidade
         Clareza imediata: O utilizador deve perceber o que
           cada elemento faz (botões, links e ícones) sem
           precisar de adivinhar.
         Minimalismo: Evita o excesso de elementos visuais.
           Menos distrações ajudam o utilizador a focar-se no
           que realmente importa.
         Espaçamento: O uso correto de espaços em branco
           dá "respiração" ao design e separa os conteúdos de
           forma natural.


  2. Consistência e Padrões<PARSED TEXT FOR PAGE: 4 / 11>     Linguagem visual coesa: Utiliza a mesma paleta de
       cores, tipografia e estilo de botões em todas as
       páginas ou ecrãs.
     Respeito por padrões: Segue convenções já
       estabelecidas (por exemplo, o ícone de engrenagem
       para "Definições").


3. Hierarquia Visual
     Tipografia estruturada: Usa tamanhos e pesos de
       letra diferentes (Títulos, Subtítulos, Corpo de texto)
       para guiar o olhar do utilizador pela ordem de
       importância da informação.
     Contraste: Destaca os elementos mais importantes
       (como os botões de ação principal) através de cores
       mais contrastantes dentro da paleta indicada.


4. Ergonomia e "Zona do Polegar"
     Alcance fácil: Posiciona os botões e controlos
       principais na parte inferior ou central do ecrã. É
       onde os polegares dos utilizadores chegam
       naturalmente quando seguram o telemóvel com
       uma mão.
     Navegação acessível: Utiliza barras de navegação
       inferiores (Bottom Navigation) para as secções
       principais da app.



5. Elementos Interativos Apropriados (Touch Targets)
      Tamanho dos botões: Garante que os botões têm
       um tamanho mínimo de 44x44 a 48x48 píxeis.
       Elementos muito pequenos causam toques
       acidentais e frustração.<PARSED TEXT FOR PAGE: 5 / 11>        Espaçamento: Deixa espaço suficiente entre botões
             para que o utilizador não clique na opção errada.


  6. Minimização do Esforço Cognitivo e de Introdução de
    Dados
        Formulários curtos: Digitar no telemóvel é propício
         a erros. Reduz os campos de preenchimento ao
         mínimo.
        Teclados inteligentes.


  7. Guias de Estilo Nativas (iOS vs. Android)
          Respeito pelas plataformas: Segue as diretrizes
               visuais da Apple (Human Interface Guidelines) e
               da Google (Material Design) para a aplicação ter
               um comportamento e estética funcional para
               ambos os sistemas.


  8. Desempenho Visual e Estados de Carregamento
          Esqueletos de carregamento (Skeleton
               Screens): Em vez de mostrar um ecrã em branco
               ou uma roda a girar estática, utiliza o ícone de
               uma máquina de lavar cinzenta que se colora até
               à totalidade conforme o conteúdo carrega. Isto dá
               a sensação de que a app é mais rápida.
          Microinterações: Pequenas animações ao
               alternar um botão ou abrir um menu tornam a
               experiência mais orgânica e fluida.
  9. Visual e conceptual
        Cores: Paleta de cores disponibilizada nas fontes.
        Tipografia: Fonte de texto “Inter”.

Restrições<PARSED TEXT FOR PAGE: 6 / 11>O sistema não pode inventar fontes, marcas ou preçários.

Modo de trabalho

Pergunta antes de assumir, indica a fonte de cada dado, separa
facto de hipótese, dá alternativas e escreve em português de
Portugal.

Processo de desenvolvimento — ChatGPT

O projeto Centrífuga começou com o objetivo de desenvolver
uma aplicação que permita compreender os custos reais das
lavagens de roupa e identificar oportunidades de poupança.

Ao longo do processo, a investigação e a criação do protótipo
concentraram-se na personalização financeira, na
automatização de cálculos e na simplificação da experiência do
utilizador. Já a revisão teve como objetivo analisar as
propostas, verificando se as fontes eram fiáveis, se o conteúdo
era coerente e rigoroso e se havia informação em falta,
sugerindo as correções necessárias.

Link do projeto no ChatGPT — https://chatgpt.com/g/g-
p-6ad666305f64819180d2058d6e5edc39-centrifuga/project

Instruções do projeto no ChatGPT

Este projeto consiste numa aplicação que determina o custo-
benefício das lavagens de roupa do utilizador.

Escreve em português europeu.

Usa exclusivamente o briefing e as fontes providenciadas para
consultar os dados para o projeto.

Usa fontes externas para obter informação factual sobre
máquinas de lavar, lavandarias, produtos, preçários e
localizações geográficas.<PARSED TEXT FOR PAGE: 7 / 11>Restringe toda a informação a Portugal. Não procures
informação de outros países.

Não inventes marcas, preços ou fontes.

Quando uma informação faltar, indica que é preciso ser
confirmada.

Permite que todos os chats do projeto (Investigador, Criador,
Revisor e Finalizador) tenham acesso automático e atualizado à
informação dos outros chats do projeto (Investigador, Criador,
Revisor e Finalizador).

Impede que os chats alterem por eles próprios a informação do
protótipo da aplicação. A última versão do protótipo deve
manter-se sempre de acordo com as atualizações que eu peço
aos chats.

Prompt Investigador

Assume o papel de investigador. Ajuda a iniciar e a desenvolver
a ideia do projeto com base no briefing e as fontes. Reúne
recomendações e identifica hipóteses.

Prompt Criador

Assume o papel de criador. Ajuda a aprofundar a ideia do
projeto. Transforma os materiais selecionados num resultado.
Aguarda os materiais e o pedido de criação.

Prompt Revisor

Assume o papel de revisor. Ajuda a confirmar se o que o
Investigador e o que o Criador fizeram é aplicável ao projeto.
Compara uma versão concreta com o briefing e as fontes.
Aguarda os textos a rever.

Prompt Ferramenta de Resumo (chat personalizado)<PARSED TEXT FOR PAGE: 8 / 11>Assume o papel de uma ferramenta de resumo. Não adiciones
informação, nem alteres informação. A tua função é recolher
toda a informação relativa ao processo do projeto e criar um
resumo com os 10 pontos mais fulcrais, detalhes significativos e
qualquer informação extra que determines pertinente para
incluir numa apresentação sobre o desenvolvimento do
projeto. Aguarda a informação a ser analisada.

5 pontos fulcrais do desenvolvimento

1. Investigação e definição do conceito

O projeto surgiu da necessidade de ajudar os utilizadores a
compreender os custos reais das lavagens de roupa e a
identificar oportunidades de poupança. O Investigador
analisou o briefing, identificou necessidades e definiu os
principais requisitos da aplicação, considerando tanto as
lavagens domésticas como as realizadas em lavandarias.

2. Estruturação da aplicação e criação do protótipo

O Criador transformou os requisitos em propostas de interface
e num protótipo demonstrativo, organizado em cinco secções:
Resumo, Máquina, Lavagens, Lavandarias e Perfil e orçamento.
Foram estabelecidas uma identidade visual em verde e laranja
e uma experiência de utilização simples e acessível.

3. Desenvolvimento de um sistema de cálculo de custos

Foi concebido um sistema para estimar os custos das lavagens,
incluindo eletricidade, água, detergentes, amaciadores e
deslocações às lavandarias. A evolução do projeto privilegiou a
automatização da recolha de dados, para reduzir a introdução
manual de informação. A implementação efetiva das
integrações externas permanece por confirmar.<PARSED TEXT FOR PAGE: 9 / 11>4. Personalização da poupança e gestão do orçamento

A aplicação evoluiu para uma solução que não se limita a
apresentar despesas: pretende relacioná-las com o orçamento
mensal do utilizador e identificar oportunidades de poupança.
Foram propostas recomendações personalizadas, comparações
entre alternativas e um resumo mensal centrado nos gastos, no
orçamento disponível e nas possíveis poupanças.

5. Revisão, validação e aperfeiçoamento da solução

O Revisor introduziu uma etapa de avaliação das propostas do
Investigador e do Criador, verificando a conformidade com o
briefing, a fiabilidade dos dados e a aplicabilidade das
funcionalidades. A revisão do cálculo das deslocações
identificou a necessidade de incorporar distâncias rodoviárias
e preços de combustível atualizados, demonstrando a
importância de validar os cálculos antes da implementação.




Fontes e referências mencionadas

Área                             Fontes identificadas
Eletricidade                     ERSE
Água e saneamento                ERSAR e entidades gestoras
                                 locais
Máquinas de lavar                ADENE, EPREL e
                                 documentação dos
                                 fabricantes
Detergentes e amaciadores        Fabricantes, retalhistas
                                 portugueses e DECO PROteste
Combustíveis                     DGEG
Percursos rodoviários            Google Maps Routes API,<PARSED TEXT FOR PAGE: 10 / 11>                                 como proposta de integração
Inspiração visual e funcional    Urban Sports Club, Coverflex
                                 e Clue


Estado documentado do projeto

O material demonstra a existência de um conceito estruturado,
investigação exploratória, propostas de interface, protótipos
demonstrativos e uma revisão funcional específica.

Informação que permanece por confirmar

Os materiais não apresentam testes de usabilidade concluídos.
Também não confirmam uma aplicação final com integração
funcional de mapas, preços atualizados, base de dados de
máquinas e produtos ou armazenamento permanente.

Paleta de cores




Ícone principal<PARSED TEXT FOR PAGE: 11 / 11>Conclusão

O desenvolvimento da Centrífuga articula três funções
complementares: investigar o problema, criar uma solução e
verificar a sua aplicabilidade.

O Investigador contribuiu para a definição das necessidades e
dos requisitos; o Criador transformou essas orientações em
propostas de interface e protótipos; e o Revisor introduziu uma
avaliação crítica da coerência com o briefing, da fiabilidade dos
dados e das condições necessárias para implementar os
cálculos.

Assim, o projeto documenta uma evolução orientada para uma
aplicação simples para o utilizador, mas sustentada por
cálculos detalhados, informação verificável e recomendações
financeiras personalizadas.