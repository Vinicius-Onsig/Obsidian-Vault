## ❗Definição

O **Projeto de Software** (também chamado de _Software Design_) é a etapa do desenvolvimento que se dedica a **planejar a arquitetura e os detalhes internos do sistema**, com base nos requisitos levantados. É a criação de um "mapa" ou "planta" que guiará a codificação. Ele transforma as necessidades do cliente (o "o quê") em uma solução técnica estruturada (o "como"). O objetivo é garantir que o software final seja robusto, eficiente, fácil de manter e que realmente entregue as funcionalidades esperadas. É um passo crucial para embutir a **qualidade** no produto desde cedo, evitando retrabalho e problemas futuros.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
    - **Para que serve:**
        - **Estruturar a solução:** Definir a arquitetura, os módulos, as interfaces e a interação entre eles.
        - **Garantir a Qualidade:** Assegurar que o software será confiável, escalável, seguro e manutenível.
        - **Comunicar a Solução:** Serve como documentação técnica para a equipe de desenvolvimento e outros _stakeholders_.
        - **Reduzir Riscos:** Identificar e endereçar complexidades e possíveis problemas de implementação antes da codificação.
        - **Guiar a Implementação:** Fornecer as diretrizes claras para os programadores.

- Como funciona:
    - É o processo de traduzir os requisitos em uma **representação do software**.
    - Envolve a tomada de decisões sobre a estrutura, tecnologia e padrões a serem usados.
    - Geralmente é representado por **modelos visuais** (como Diagramas UML) e documentação descritiva.
    - **Etapas comuns:**
        1. **Projeto da Arquitetura (High-Level Design):** Definir a estrutura global, padrões de comunicação e distribuição do sistema.
        2. **Projeto de Dados/Classes:** Detalhar a estrutura dos dados e as classes/objetos (atributos e métodos).
        3. **Projeto de Componentes (Low-Level Design):** Detalhar o funcionamento interno de cada módulo/componente, incluindo algoritmos e estruturas de controle.
        4. **Projeto de Interface:** Definir a interação do sistema com usuários e outros sistemas (UI/UX e APIs).

- **História do Conceito:**
    - **Crise do Software (Década de 60/70):** O termo _Engenharia de Software_ surgiu na Conferência da OTAN (1968) em resposta a projetos que frequentemente falhavam, estouravam prazos e orçamentos, e entregavam produtos de baixa qualidade.
    - **Surgimento de Metodologias:** A necessidade de processos estruturados levou ao desenvolvimento de modelos como o **Modelo Cascata (Waterfall)**, que formalizou a etapa de Projeto (_Design_) após a Análise de Requisitos.
    - **Orientação a Objetos (Década de 80/90):** Com o avanço das linguagens OO, o foco se voltou para o **Design Orientado a Objetos**, utilizando conceitos como classes, herança e polimorfismo.
    - **UML (Unified Modeling Language - Final dos anos 90):** A criação de uma linguagem de modelagem padrão ajudou a formalizar e unificar as representações visuais do Projeto de Software.
    - **Design Patterns (Padrões de Projeto):** Catalogados por autores como o "Gang of Four" (GoF), popularizaram soluções reutilizáveis para problemas de design comuns.
    - **Metodologias Ágeis (Anos 2000 em diante):** Embora valorizem a codificação rápida, não eliminam o projeto; ele se torna um processo **contínuo e incremental** (_design emergente_), sendo feito em pequenas doses a cada iteração (sprint).

- **Tipos e Classificações:**
    - **Projeto Arquitetural (High-Level Design):**
        - **Notas:** Foco na estrutura macro do sistema (por exemplo, Cliente-Servidor, Microserviços, Camadas). Define as caixas grandes e suas interconexões.
    - **Projeto Detalhado (Low-Level Design):**
        - **Notas:** Foco no funcionamento interno dos módulos individuais. Detalha classes, métodos, algoritmos e estruturas de dados específicas.
    - **Projeto de Interface:**
        - **Notas:** Define como o usuário interage (User Interface - UI) e como o software se comunica com outros sistemas (Application Programming Interface - API).
    - **Projeto de Dados:**
        - **Notas:** Foca na estrutura e organização dos dados persistentes (Modelagem de Banco de Dados, Diagramas de Entidade-Relacionamento, etc.).

- Exemplos:
    - O uso de **Diagramas UML** (Diagrama de Classes, Diagrama de Sequência, Diagrama de Componentes) é o exemplo mais comum de artefatos de projeto.
    - **Padrões de Projeto (Design Patterns):** Usar o padrão **MVC (Model-View-Controller)** para separar as responsabilidades de um aplicativo web.
        > **Explicação:** O MVC é um padrão arquitetural que define como o código deve ser estruturado em três partes interconectadas, garantindo que as mudanças na interface de usuário (View) não afetem a lógica de negócio (Model), e vice-versa.
        
- Vantagens e Desvantagens:
    - **Vantagens:**
        - Melhoria drástica na **manutenibilidade** e **extensibilidade** do código.
        - Facilita a estimativa de esforço e o planejamento do projeto.
        - Melhor comunicação e entendimento entre os membros da equipe.
        - Ajuda a garantir o atendimento aos requisitos não-funcionais (performance, segurança).
	- **Desvantagens:**
        - **Over-design (Excesso de Projeto):** Gasto de tempo em projetar detalhes que podem mudar ou que nunca serão implementados.
        - Risco de **inflexibilidade** em ambientes muito dinâmicos (mitigado por abordagens ágeis).

- **Conteúdos relacionados:**
    - [[Arquitetura de Software]]
    - [[Requisitos de Software]]
    - [[Modelagem UML]]
    - [[Padrões de Projeto (Design Patterns)]]
    - [[Princípios SOLID]]

- **Aprofundamento:**
    - Livros sobre **Padrões de Projeto** (Gang of Four).
    - Material sobre **Arquitetura de Software** (ex: Padrões de Arquitetura como Microservices, Monolithic, Event-Driven).
    - Estudar as diferentes **Vistas Arquiteturais** (4+1 View Model).

---

## 🖊️ Citações

 - "O projeto é a única maneira pela qual podemos transformar precisamente os requisitos dos envolvidos em um produto ou sistema de software finalizado." - Roger S. Pressman - Engenharia de Software e Sistemas: Uma Abordagem Profissional (Paráfrase)

 - "O design de software é uma representação de um sistema, ou de um produto. Essa representação deve ser construída de uma maneira que facilite a avaliação de qualidade antes que o desenvolvimento do software comece." - Ian Sommerville - Engenharia de Software (Paráfrase)

---

## ❓Coluna de Perguntas

- Qual a principal diferença entre Projeto de Software (Design) e Codificação?
- Como o "Projeto de Arquitetura" se relaciona com o "Projeto Detalhado"?
- Quais artefatos (diagramas, documentos) são comumente produzidos durante a etapa de Projeto?
- De que maneira um Design Pattern ajuda a resolver um problema de Projeto? Dê um exemplo.
- Qual o risco de pular ou negligenciar a fase de Projeto em um ciclo de desenvolvimento ágil?
- O que são e como o projeto deve considerar os Requisitos Não-Funcionais (Ex: performance, segurança)?

---

## 🧠 Resumo

O Projeto em Engenharia de Software é a **ponte essencial** entre o _que_ o sistema deve fazer (Requisitos) e _como_ ele será construído (Codificação). Ele consiste em definir a arquitetura macro, a estrutura de dados, as interfaces e os componentes detalhados, geralmente usando técnicas de modelagem como a UML e aplicando Padrões de Projeto. Essa etapa é crucial para garantir a **qualidade** (manutenibilidade, robustez, performance) do produto final. Enquanto em modelos tradicionais é uma fase distinta e bem documentada, em abordagens ágeis ele se torna um processo **contínuo e evolutivo**.

---

## 🔄 Sugestão de Atividades

- **Mão na Massa com UML:** Escolha um pequeno sistema (ex: um app de lista de tarefas) e desenhe seu Diagrama de Classes, Diagrama de Sequência para uma operação chave (ex: adicionar tarefa) e um Diagrama de Componentes simples.
- **Análise de Padrões:** Escolha 3 Design Patterns (ex: Factory Method, Singleton, Observer) e tente identificar onde eles poderiam ser aplicados em um projeto que você conhece. Escreva uma breve nota sobre as vantagens de usar cada um nesse contexto.
- **Revisão de Código:** Pegue um pedaço de código sem um projeto claro e tente esboçar as decisões de design que foram tomadas (ou deveriam ter sido tomadas) para estruturá-lo melhor.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Análise de Requisitos]]
- [[Modelagem de Dados]]
- [[Padrões de Arquitetura]]
- [[Qualidade de Software]]
- [[Gestão de Projetos de Software]]

---

## 🧩 Bibliografia

1. Livro: **Engenharia de Software** - Ian Sommerville
2. Livro: **Engenharia de Software e Sistemas: Uma Abordagem Profissional** - Roger S. Pressman
3. Livro: **Padrões de Projeto: Soluções Reutilizáveis de Software Orientado a Objetos** - Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides (Gang of Four - GoF)
4. Site: [Qualquer documentação/tutorial sobre UML (Unified Modeling Language)]
5. Repositório com exemplos: [Buscar por "Software Design Patterns Examples" no GitHub]

