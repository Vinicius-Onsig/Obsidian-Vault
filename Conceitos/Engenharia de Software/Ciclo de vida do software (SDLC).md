## ❗Definição

O **Ciclo de Vida do Software** pode ser entendido como um mapa abstrato ou uma representação esquemática que ilustra a sequência de ações e atividades inter-relacionadas que são realizadas desde a concepção inicial de um sistema até o momento de sua desativação. Ele estabelece uma estrutura de trabalho que orienta como o software deve ser especificado, projetado, implementado, testado e modificado ao longo de seu uso, garantindo que o processo seja gerenciado e compreendido.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
    
    - **Para que serve:**
        - **Gerenciamento e Previsibilidade:** O ciclo de vida define uma **abordagem gerenciada e compreendida** para o desenvolvimento de sistemas. Em processos dirigidos por plano, ele é crucial para **planejar e cronogramar** todas as atividades antes do início da codificação.
        - **Garantia de Qualidade:** Serve como um **modelo de referência** para verificar a conformidade na garantia de qualidade, orientando o que deve ser produzido e documentado.
        - **Estrutura para Mudança:** É essencial para **lidar com a inevitável mudança** nos requisitos e tecnologias, estruturando o processo para que as alterações possam ser acomodadas de maneira ordenada.
        - **Redução de Riscos:** O planejamento e a avaliação de riscos são parte do processo do ciclo de vida, ajudando a garantir que o sistema seja entregue dentro do orçamento e do cronograma.

- Como funciona:
    - **Descrição de como funciona o conceito e/ou como é implementado:**
        - O ciclo de vida é implementado através de um **processo de software**, que é um conjunto coerente de atividades relacionadas que levam à produção do sistema.
        - **Atividades Fundamentais:** Independentemente do modelo específico de ciclo de vida (Cascata, Incremental, Ágil), todos eles devem incluir as quatro atividades fundamentais da engenharia de software:
            1. **Especificação do software:** Onde clientes e engenheiros definem o software e suas restrições operacionais. A **Engenharia de Requisitos** é uma etapa crítica que define o que o sistema deve fazer.
            2. **Desenvolvimento de software:** Onde o software é projetado e programado. O projeto de software descreve a estrutura, modelos de dados e interfaces.
            3. **Validação de software:** Onde o programa é verificado e validado (V&V) para garantir que esteja em conformidade com sua especificação e satisfaça o que o cliente realmente precisa.
            4. **Evolução do software:** Onde o sistema é modificado continuamente para refletir as mudanças nos requisitos e nas necessidades do mercado ao longo de sua vida útil.
        - **Natureza Iterativa:** Embora existam modelos que sugerem uma sequência linear (dirigida por plano), o processo de software na prática **nunca é um modelo linear simples**, pois envolve _feedback_ entre as fases. Os processos iterativos e incrementais intercalam as atividades de especificação, desenvolvimento e validação.
        - **Artefatos:** Cada atividade do processo resulta em artefatos ou entregas, como modelos de arquitetura, código-fonte, documentos de requisitos e planos de teste.

- **História do Conceito:**
    - **Crise do Software (1968):** O conceito de **engenharia de software** surgiu em uma conferência para tratar da "crise do software", onde abordagens individuais falhavam em escalar para sistemas grandes e complexos.
    - **Modelo em Cascata (Anos 70):** O primeiro modelo de processo de desenvolvimento de software publicado (Royce, 1970) foi o **Modelo em Cascata** (_waterfall_), derivado de modelos de engenharia de grandes sistemas militares, focado no planejamento e em fases sequenciais.
    - **Desenvolvimento de Técnicas (Anos 70 e 80):** Houve o desenvolvimento de técnicas como programação estruturada, ocultação de informação e o desenvolvimento orientado a objetos. O **Modelo Espiral** (Boehm, 1988) surgiu como uma alternativa incremental e dirigida por risco.
    - **Ascensão dos Métodos Ágeis (Final dos Anos 90):** Metodologias ágeis (como **Programação Extrema - XP**, **Scrum** e **DSDM**) ganharam popularidade, baseadas na flexibilidade, ciclos curtos de desenvolvimento e no reconhecimento de que o desenvolvimento de software é inerentemente diverso de outras engenharias.
    - **Evolução Contínua (Século XXI):** A visão moderna encara a engenharia de software como um **processo evolutivo**, onde o desenvolvimento e a manutenção são vistos como uma atividade contínua de modificação em resposta a mudanças.

- **Tipos e Classificações:**
    - Os modelos de processo genéricos (paradigmas de processo) descrevem as diferentes abordagens ao desenvolvimento de software:
    - **Tipo 1: [[Modelo Cascata (Waterfall)]]:**
        - **Características:** Dirigido por plano, com fases distintas e sequenciais (requisitos, projeto, implementação, teste, operação/manutenção).
        - **Adequação:** Ideal para sistemas onde os requisitos são estáveis e precisam de ampla análise e documentação prévias, como sistemas embarcados de hardware inflexível ou sistemas críticos em segurança.
    - **Tipo 2: [[Modelo Incremental|Desenvolvimento Incremental]]:**
        - **Características:** Intercala atividades de especificação, desenvolvimento e validação. O sistema é construído em uma série de versões (_incrementos_), cada uma adicionando mais funcionalidade.
        - **Adequação:** Melhor que a Cascata para sistemas cujos requisitos são propensos a mudar (como a maioria dos sistemas de negócio e produtos de software).
    - **Tipo 3: Integração e Configuração (Baseado em Reúso):**
        - **Características:** Foca na configuração de componentes ou sistemas reusáveis (sistemas COTS) e na integração deles para criar um novo sistema.
        - **Benefício:** Reduz a quantidade de software novo a ser desenvolvido, diminuindo custos e riscos e acelerando a entrega.
    - **Tipo 4: [[Modelo Espiral (Boehm)]]:**
        - **Características:** Processo incremental dirigido pela identificação e mitigação de **riscos**. Combina prevenção e tolerância à mudança.
    - **Tipos baseados em Metodologia:**
        - **[[Metodologias Ágeis (Agile)]] ([[Scrum]], [[Extreme Programming (XP)|XP]]):** Baseadas no desenvolvimento incremental e iterativo com ciclos curtos (sprints) de 2 a 4 semanas, com foco no código e na comunicação informal.
        - **[[Rational Unified Process (RUP)]]:** Um modelo genérico flexível que suporta prototipação e entrega incremental. Fases principais: Concepção, Elaboração, Construção e Transição.

- Exemplos:
    - **Modelo em Cascata (Exemplo de Projeto Dirigido por Plano):** Um projeto típico seguindo a cascata gastava os primeiros três ou quatro meses do ciclo anual apenas elaborando estratégias e planejamentos. O desenvolvimento demorava de seis a nove meses, culminando em um grande lançamento, e o primeiro _feedback_ significativo do cliente só chegava no final do processo (teste beta).
    - **Desenvolvimento em Ciclos Curtos (Exemplo de Scrum):** O desenvolvimento é dividido em iterações curtas, chamadas _sprints_, tipicamente de duas semanas. Em cada _sprint_, funcionalidades selecionadas do _Product Backlog_ são desenvolvidas durante uma reunião de _sprint planning_. Um incremento de produto potencialmente entregável é gerado ao final de cada _sprint_.
    - **Fase Mais Longa do Ciclo:** A fase de **Operação e Manutenção** é normalmente a mais longa do ciclo de vida, pois envolve corrigir erros, melhorar a implementação e aperfeiçoar serviços à medida que novos requisitos são descobertos.

- Vantagens e Desvantagens:
    - **Vantagens (Geral, especialmente Modelos Iterativos/Ágeis):**
        - **Redução de Custos de Mudança:** O desenvolvimento incremental reduz significativamente a quantidade de análise e documentação que precisa ser refeita, o que diminui o custo de implementar mudanças nos requisitos.
        - **Feedback Otimizado:** É mais fácil obter _feedback_ do cliente através de demonstrações de software frequentes do que pela análise de documentos de projeto.
        - **Entrega Rápida de Valor:** Permite a entrega antecipada de um software útil ao cliente, mesmo que incompleto, gerando valor mais cedo.
    - **Desvantagens (Geral):**
        - **Custo de Manutenção:** A **maioria dos custos** de um projeto de software está na manutenção de longo prazo e evolução.
        - **Degradação Estrutural:** No desenvolvimento incremental/iterativo, a estrutura do sistema tende a se degradar à medida que novos incrementos são adicionados rapidamente, tornando mais difícil e caro adicionar características futuras. A **refatoração** é sugerida para mitigar isso.
        - **Invisibilidade do Processo:** Em modelos ágeis/incrementais, pode ser difícil para os gerentes medir o progresso sem a produção de documentos detalhados.
        - **Inflexibilidade da Cascata:** O modelo em cascata não se adapta bem a requisitos que mudam rapidamente.

- **Conteúdos relacionados:**
    - **[[Evolução de Software]]:** O software deve evoluir para continuar sendo útil; essa atividade de modificação de sistemas existentes é contínua.
    - **[[Engenharia de Requisitos]]:** Define os requisitos do usuário e de sistema; seus processos (elicitação, análise, validação) ocorrem ao longo de vários estágios do ciclo de vida.
    - **[[Gerenciamento de Configuração]]:** Essencial para gerenciar as constantes mudanças (versões, construções, lançamentos) que ocorrem ao longo do ciclo de vida.
    - **[[Testes de Software]]:** Inclui Teste de Unidade, Teste de Sistema e Teste de Usuário (alfa, beta e aceitação), fundamentais para a **Validação** do software.

- **Aprofundamento:**
    - **Modelos de Maturidade de Processo (CMMI):** Abordagem para melhoria do processo que foca na adoção de boas práticas de engenharia de software e gerenciamento.
    - **Implantação Contínua (_Continuous Deploy_):** A automação do processo de implantação, de forma que ocorra com frequência, talvez várias vezes ao dia, exigindo um alto grau de automação e versionamento do ambiente.
    - **Desenvolvimento _Brownfield_:** Termo usado para descrever o desenvolvimento e gerenciamento de software em um ambiente onde ele deve se integrar a **sistemas legados** e outros sistemas existentes.
    - **Programação de N-Versões:** Uma arquitetura de sistema tolerante a defeitos que envolve a implementação do mesmo sistema por múltiplos times independentes, uma prática que aumenta significativamente o custo, usada apenas em sistemas críticos em segurança.

---

## 🖊️ Citações

- "Um modelo de processo de software — às vezes chamado de **ciclo de vida do desenvolvimento de software** (ou modelo SDLC, do inglês _Software Development Life Cycle_) — é uma **representação simplificada de um processo de software**." - Ian Sommerville
- "Em vez de um desenvolvimento tradicional dividido em 'planejamento, implementação, teste, implantação' (conhecido como 'desenvolvimento em cascata' ou 'waterfall'), as **metodologias ágeis trabalham com ciclos curtos de desenvolvimento**, geralmente de poucas semanas..." - Trecho da fonte.
- "Normalmente, essa é a fase mais longa do ciclo de vida. O sistema é instalado e colocado em uso. A manutenção envolve corrigir os erros que não foram descobertos nas primeiras fases do ciclo de vida..." - Descrevendo a fase de **Operação e Manutenção**.
- "A ideia principal da **implantação contínua** (continuous deploy) é que, em vez de transformar a implantação em um evento especial e único dentro da vida do projeto, ela deve acontecer automaticamente e com frequência, talvez várias vezes por dia, sendo automatizada e exercitada de forma a se tornar trivial." - Trecho da fonte.

---

## ❓Coluna de Perguntas

- Quais são as **implicações de longo prazo** para o custo e a manutenibilidade se uma organização optar por um ciclo de vida que minimiza a documentação, como é comum nos métodos ágeis?
- Por que o **Modelo em Cascata** é considerado mal adaptado para o ambiente empresarial em rápida mudança, mas ainda é recomendado para o desenvolvimento de **sistemas críticos em segurança**?
- Como o foco no **reúso de software** (Integração e Configuração) afeta a estrutura das atividades do ciclo de vida, especialmente a fase de **Projeto e Implementação**?
- A fase de **Evolução do software** envolve sempre a repetição dos estágios de processo prévios? Explique como os reparos de emergência podem desviar o processo e levar à inconsistência da documentação.
- Qual é o **trade-off** de se ter uma arquitetura de sistema simples desde o início (como no desenvolvimento ágil), em vez de realizar um **BDUF** (_Big Design Up Front_) completo, comum em modelos dirigidos por plano?

---

## 🧠 Resumo

O Ciclo de Vida do Software (SDLC) é a representação do **Processo de Software**, que engloba todas as atividades desde a concepção até a desativação de um sistema. Todos os ciclos de vida profissional incluem as quatro atividades fundamentais: **Especificação, Desenvolvimento, Validação e Evolução**. Historicamente, o primeiro modelo notável foi o **Modelo em Cascata** (dirigido por plano), que se mostrou inadequado para ambientes voláteis devido à sua natureza sequencial e dificuldade em acomodar mudanças. Em resposta, surgiram modelos mais flexíveis, como o **Desenvolvimento Incremental** e os **Métodos Ágeis** (ex: Scrum), que utilizam ciclos curtos (_sprints_) e intercalam as atividades, reduzindo o custo de mudança e permitindo _feedback_ rápido. A fase mais longa e custosa do ciclo é tipicamente a de **Operação e Manutenção**. Conceitos avançados, como a **Implantação Contínua**, buscam automatizar e acelerar ainda mais os ciclos de evolução. A escolha do modelo de ciclo de vida depende criticamente do tipo de software e dos requisitos do cliente, sendo essencial para o gerenciamento eficaz do projeto, qualidade e mitigação de riscos.

---

## 🔄 Sugestão de Atividades

- **Simulação de Ciclo de Vida:** Divida um pequeno projeto em tarefas e mapeie-as em dois modelos distintos: um **Modelo em Cascata** (com longas fases de documentação inicial) e um **Ciclo Ágil/Scrum** (com _sprints_ de 2 semanas). Compare a diferença no tempo de entrega do primeiro incremento funcional em cada modelo.
- **Análise de Custos de Manutenção:** Pesquise um sistema legado fictício e, usando a Lei de Lehman (um programa deve mudar continuamente para continuar sendo útil), projete um orçamento que aloque 75% dos custos totais do projeto à fase de **Evolução/Manutenção**, refletindo a realidade da Engenharia de Software.
- **Prática de Refatoração vs. Degradação:** Escolha um pequeno trecho de código e aplique pequenas mudanças de requisitos a ele em 10 ciclos iterativos, simulando a **Degradação Estrutural**. Em seguida, dedique um ciclo inteiro à **Refatoração** para restaurar a clareza e a manutenibilidade do código.

---

## 🧩 Áreas do Conhecimento Relacionadas

- **Engenharia de Requisitos:** O processo de definir as necessidades do usuário e do sistema, que inicia o ciclo de vida.
- **Análise e Projeto Orientado a Objetos:** Disciplina utilizada na fase de Desenvolvimento para criar modelos de arquitetura e componentes.
- **Gerenciamento de Projetos:** Inclui atividades de Planejamento (como o uso do COCOMO II para estimativa de custos) e Gerenciamento de Riscos.
- **Gerenciamento de Configuração de Software (GCS):** Crucial para o Controle de Versão, Construção de Sistemas e Gerenciamento de Lançamentos ao longo do ciclo de evolução.
- **Teste de Software:** A fase de Validação, abrangendo desde testes de unidade (durante a Implementação) até o Teste de Aceitação pelo Cliente.

---

## 🧩 Bibliografia

1. Livro: Sommerville, Ian. _Engenharia De Software_.
2. Livro: Ries, Eric. _A Startup Enxuta_.
3. Livro: Martin, Robert C. _Código limpo_.
4. Livro: Larman, Craig. _Utilizando UML e padrões_.
5. Livro: Souza, Dalton G. F.; Vasquez, Carlos E. _Engenharia de Requisitos_.
6. Livro: Hunt, Andrew; Thomas, David. _O programador pragmático de aprendiz a mestre_.