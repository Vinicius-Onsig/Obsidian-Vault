## ❗Definição

O Modelo de Processo Espiral é uma abordagem do Ciclo de Vida do Software (SDLC) que combina a natureza iterativa (repetitiva) de modelos como a prototipagem com os aspectos sistemáticos e controlados do modelo Cascata. Sua característica mais distintiva é o foco intenso e explícito na **análise e gerenciamento de riscos** em cada iteração ou "volta" da espiral. A cada volta, o software evolui e se torna mais completo, com os riscos sendo reavaliados e mitigados antes de avançar para a próxima fase de desenvolvimento. É considerado um modelo de processo **orientado a riscos**.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
    - Gerenciar o desenvolvimento de projetos de software complexos, grandes ou de alto risco, onde os requisitos podem não estar totalmente definidos no início e são esperadas mudanças significativas ao longo do tempo.
    - Reduzir o risco do projeto (custo, cronograma, técnico, etc.) através de análise e mitigação contínuas e sistemáticas em cada etapa.
    - Fornecer um produto funcional mais cedo no ciclo de vida, permitindo _feedback_ e refinamento contínuos.

- Como funciona:
    - O processo é dividido em ciclos (espirais), e cada ciclo é, por sua vez, dividido em quatro quadrantes principais:
        1. **Determinação de Objetivos, Alternativas e Restrições:** Define-se o que será feito na iteração (objetivos), as formas alternativas de realizá-lo e as restrições (custo, cronograma, tecnologia).
        2. **Avaliação e Redução de Riscos:** Identifica-se os riscos de cada alternativa. Desenvolvem-se atividades para mitigar os riscos mais críticos (ex: desenvolvimento de protótipos, simulações).
        3. **Desenvolvimento e Validação:** Após a mitigação dos riscos principais, escolhe-se o modelo de desenvolvimento mais apropriado para a fase (ex: Cascata, Incremental) e o produto é desenvolvido (código) e validado (testes).
        4. **Planejamento da Próxima Iteração:** Avaliam-se os resultados da iteração atual (com _feedback_ do cliente, se aplicável) e planeja-se a próxima volta da espiral. Decide-se se o projeto continua, e qual será o foco da próxima iteração.
    - O raio da espiral geralmente representa o custo acumulado e o ângulo representa o progresso através das fases.

- **História do Conceito:**
    - O Modelo Espiral foi proposto por **Barry Boehm**.
    - Foi introduzido em seu _paper_ seminal de **1986**, intitulado "A Spiral Model of Software Development and Enhancement".
    - Surgiu como uma resposta às limitações do Modelo Cascata (_Waterfall_) em lidar com projetos complexos, de grande escala e com requisitos que evoluem.
    - O modelo foi concebido para ser um **gerador de modelos de processo orientado a riscos**.

- **Tipos e Classificações:**
    - **Modelo Evolucionário:** O Espiral é classificado como um modelo evolucionário, pois o software é construído em versões ou incrementos crescentes.
    - **Modelo Iterativo e Incremental:** Combina a natureza iterativa (repetição das fases) e incremental (adição de funcionalidades a cada ciclo).
    - **Diferentes Modelos de Desenvolvimento em cada Quadrante:** Permite a utilização de abordagens distintas (ex: prototipagem para riscos de interface, Cascata para riscos de integração) no quadrante de "Desenvolvimento e Validação" de cada ciclo.

- Exemplos:
    - **Exemplo de aplicação (Sem Código):**
        - Um projeto de sistema de gerenciamento de tráfego aéreo, onde a segurança e o desempenho são riscos críticos.
        - **1ª Espiral (Risco: Tecnologia):** Foco na análise de risco da tecnologia de comunicação. Resultado: um protótipo de simulação das comunicações e um plano de mitigação.
        - **2ª Espiral (Risco: Usabilidade):** Foco na definição detalhada dos requisitos da interface crítica com o usuário. Resultado: um protótipo funcional da interface para _feedback_.
        - **3ª Espiral (Risco: Integração):** Foco na implementação do módulo central de rastreamento. Resultado: um módulo codificado, testado e integrado à simulação.
        - O projeto evolui a cada ciclo, focando em mitigar o risco mais alto do momento.

- Vantagens e Desvantagens:
    - **Vantagens:**
        - **Gestão de Riscos Proativa:** Identificação e mitigação sistemática de riscos em todas as fases.
        - **Flexibilidade:** Permite acomodar mudanças nos requisitos e no _design_ em estágios posteriores.
        - **Visibilidade Antecipada:** O cliente e as partes interessadas podem ver versões funcionais (protótipos) do software logo no início.
        - Adequado para **projetos grandes, complexos e de alto risco**.
	- **Desvantagens:**
        - **Alto Custo de Gerenciamento:** Requer gerenciamento rigoroso, pois o processo é complexo e pode se estender.
        - **Dependência da Análise de Riscos:** O sucesso depende da experiência dos analistas para identificar e gerenciar os riscos de forma eficaz.
        - **Não é adequado para projetos pequenos:** O custo de gerenciamento e documentação pode ser excessivo para projetos menores e de baixo risco.
        - **Pode levar a um ciclo sem fim:** Risco de o projeto se estender indefinidamente se o controle de mudanças for fraco.

- **Conteúdos relacionados:**
    - [[Modelo Cascata (Waterfall)]]
    - [[Modelo de Prototipagem]]
    - [[Modelo Incremental]]
    - [[Gerenciamento de Riscos em Projetos de Software]]

- **Aprofundamento:**
    - O _paper_ original de Barry Boehm: "A Spiral Model of Software Development and Enhancement".
    - Estudo de caso de projetos de grande escala (governamentais, aeroespaciais) que utilizam o modelo Espiral.
    - Conceito de **[[MBASE]]** (Model-Based Architecture and Software Engineering).

---

## 🖊️ Citações

 - "O modelo espiral é um gerador de modelo de processo orientado a riscos para projetos de software." - Barry W. Boehm - _A Spiral Model of Software Development and Enhancement_ (1988)

---

## ❓Coluna de Perguntas
- Qual é a principal diferença entre o Modelo Espiral e o Modelo Cascata?
- O que acontece se um risco crítico não for identificado na fase de Análise de Riscos de uma iteração?
- Por que o Modelo Espiral não é recomendado para projetos pequenos e de baixo risco?
- Em qual quadrante do Espiral é tomada a decisão de continuar ou finalizar o projeto?
- Como o Modelo Espiral incorpora o uso de prototipagem?

---

## 🧠 Resumo

O Modelo de Processo Espiral é uma meta-estrutura de ciclo de vida do software desenvolvida por Barry Boehm, caracterizada pela sua natureza **iterativa e orientada a riscos**. Ele organiza o desenvolvimento em ciclos repetidos (espirais), onde cada volta avança o projeto e aumenta o custo. Cada ciclo é dividido em quatro quadrantes (Objetivos, Análise de Riscos, Desenvolvimento e Planejamento), com a **gestão de riscos** sendo a atividade central que determina as ações subsequentes. É ideal para **projetos complexos, grandes** e com alta incerteza de requisitos, pois permite a construção de protótipos para mitigar riscos e adaptação contínua. Suas desvantagens incluem a complexidade de gerenciamento e o alto custo para projetos menores.

---

## 🔄 Sugestão de Atividades

- **Simulação de Risco:** Selecione um projeto de software fictício (ex: uma nova rede social) e simule a primeira volta do Modelo Espiral, identificando 3 riscos principais e propondo uma atividade de mitigação (ex: prototipagem, prova de conceito) para cada um.
- **Comparação de Modelos:** Desenhe um diagrama comparando a estrutura sequencial do Cascata com a estrutura iterativa e orientada a risco do Espiral.
- **Pesquisa de Campo:** Procure por empresas ou tipos de projetos na sua área que utilizam ativamente o Modelo Espiral ou modelos evolutivos com forte foco em risco.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Software]]
- [[Ciclo de vida do software (SDLC)]]
- [[Gerenciamento de Projetos]]
- [[Análise e Gestão de Riscos]]
- [[Metodologias de Desenvolvimento Ágil]]

---

## 🧩 Bibliografia

1. **Livro:** PRESSMAN, Roger S.; MAXIM, Bruce R. _Engenharia de Software: Uma Abordagem Profissional_. (Procure a edição mais recente, geralmente o capítulo sobre Modelos de Processo).
2. **Site:** Artigos de acadêmicos sobre SDLC e o modelo de Barry Boehm.
3. **Repositório com exemplos:** N/A (modelo de processo, não de código).

