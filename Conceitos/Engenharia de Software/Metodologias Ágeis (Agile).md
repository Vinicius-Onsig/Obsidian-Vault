## ❗Definição

O **Modelo de Processo Ágil** no Ciclo de Vida do Software (SDLC - _Software Development Life Cycle_) é uma abordagem de desenvolvimento que se opõe aos modelos mais rígidos e sequenciais (como o Cascata). Ele se baseia em uma filosofia iterativa e incremental, com o principal foco na entrega rápida e contínua de software funcional, na colaboração intensa entre equipes multifuncionais e o cliente, e na capacidade de resposta a mudanças nos requisitos. O desenvolvimento é dividido em ciclos curtos e repetitivos (iterações ou _sprints_), onde a cada ciclo um incremento de produto funcional é entregue, permitindo feedback constante e adaptação. É mais uma "mentalidade" de como gerenciar e conduzir o desenvolvimento do que um conjunto fixo de etapas.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
    - O principal objetivo é entregar valor ao cliente de forma rápida e contínua, garantindo que o software desenvolvido seja o que o cliente realmente precisa, mesmo que os requisitos mudem ao longo do tempo.

- Como funciona:
    - **Iterativo e Incremental:** O projeto é dividido em pequenas partes (incrementos) que são desenvolvidas em ciclos curtos e repetidos (iterações/sprints, geralmente de 1 a 4 semanas).
    - **Fases Iterativas:** Dentro de cada iteração, as fases tradicionais do SDLC (coleta de requisitos, planejamento, design, desenvolvimento, teste e implantação) são repetidas em menor escala.
    - **Feedback Contínuo:** No final de cada iteração, uma versão funcional do software (ou parte dele) é demonstrada e inspecionada, e o _feedback_ do cliente ou das partes interessadas é incorporado no planejamento da próxima iteração.
    - **Adaptabilidade:** A resposta a mudanças é valorizada. O plano é flexível e se ajusta a cada ciclo com base no que foi aprendido.
    - **Colaboração:** Enfatiza a comunicação face a face e a colaboração entre a equipe de desenvolvimento e as partes interessadas do negócio.

- **História do Conceito:**
    - **Década de 1990:** Surgimento de métodos de desenvolvimento "leves" como _Extreme Programming_ (XP) e _Scrum_, em resposta às deficiências dos métodos pesados e burocráticos (_Waterfall_).
    - **Fevereiro de 2001:** Dezessete líderes dessas metodologias se reúnem em Snowbird, Utah, e redigem o **Manifesto para o Desenvolvimento Ágil de Software**.
    - **Manifesto Ágil:** Estabelece 4 valores e 12 princípios que definem a abordagem Ágil.
    - **Disseminação:** As abordagens Ágeis se popularizam, tornando-se o padrão em muitas indústrias de desenvolvimento de software e, posteriormente, em outras áreas de negócio.

- **Tipos e Classificações (Frameworks Ágeis):**
    - **Scrum**: Framework leve para gerenciar trabalho complexo. Focado em ciclos (sprints), papéis definidos (Product Owner, Scrum Master, Time de Desenvolvimento) e eventos específicos (Planejamento do Sprint, Daily Scrum, Revisão do Sprint, Retrospectiva do Sprint).
    - **Kanban**: Método para visualizar o trabalho, limitar o trabalho em andamento (_Work in Progress_ - WIP) e maximizar a eficiência do fluxo. É contínuo, sem a rigidez do tempo de sprint.
    - **Extreme Programming (XP)**: Focado em práticas técnicas de engenharia de software para construir software de alta qualidade rapidamente (como Programação em Par, Testes Unitários Frequentes, Integração Contínua).
    - **Lean Software Development**: Baseado nos princípios do Lean Manufacturing, focado em eliminar desperdícios, amplificar o aprendizado, entregar o mais rápido possível e capacitar a equipe.

- Exemplos:
    - Um time que usa **Scrum** divide um projeto de aplicativo móvel em sprints de 2 semanas.
    - **Sprint 1:** Planejar, desenvolver e testar a tela de login básica e o cadastro de usuário.
    - **Revisão do Sprint:** Cliente usa as telas de login/cadastro e sugere que o botão "Entrar" seja mais proeminente e que a opção "Lembrar-me" seja adicionada.
    - **Sprint 2:** O time incorpora o _feedback_ do Sprint 1, refatora as telas de login/cadastro e, adicionalmente, implementa a tela principal com a listagem de dados.
    - Ao final de 4 sprints, um produto minimamente viável (_MVP_) é entregue, e o desenvolvimento continua em ciclos.

- Vantagens e Desvantagens:
    - **Vantagens:**
        - **Maior Flexibilidade:** Resposta rápida e adaptável a requisitos em mudança.
        - **Entrega Rápida de Valor:** Cliente recebe partes funcionais do produto mais cedo.
        - **Maior Qualidade:** _Feedback_ e testes contínuos ajudam a identificar e corrigir problemas precocemente.
        - **Melhor Alinhamento:** Cliente está envolvido ativamente no processo.
        - **Maior Satisfação do Cliente:** O produto é construído com base nas necessidades reais e evolutivas.

	- **Desvantagens:**
        - **Menos Documentação Inicial:** Pode levar a uma documentação incompleta ou difícil de manter se não for tratada com cuidado.
        - **Escopo Elástico (_Scope Creep_):** O gerenciamento de mudanças frequentes pode ser desafiador se não houver um bom _Product Owner_.
        - **Exige Envolvimento do Cliente:** O sucesso depende muito da disponibilidade e do engajamento do cliente.
        - **Difícil em Grandes Equipes:** Pode exigir adaptações (como _Scaled Agile Frameworks_) para projetos muito grandes e distribuídos.

- **Conteúdos relacionados:**
    - [[Manifesto Ágil]] (Valores e Princípios)
    - [[Scrum]] (O framework mais comum)
    - [[Kanban]]
    - [[Extreme Programming (XP)]]
    - SDLC Tradicional ([[Modelo Cascata (Waterfall)]])
    - Papéis em Métodos Ágeis ([[Product Owner]], [[Scrum Master]])
    - [[Histórias de Usuário (User Stories)]]

- **Aprofundamento:**
    - Estudar a fundo os 4 Valores e os 12 Princípios do Manifesto Ágil.
    - Detalhar a implementação de um dos frameworks (ex: o Guia do Scrum).
    - Pesquisar sobre práticas de Engenharia de Software Ágil (TDD, BDD, Integração Contínua/Entrega Contínua - CI/CD).
    - Explorar frameworks de escala como SAFe (_Scaled Agile Framework_) ou LeSS (_Large-Scale Scrum_).

---

## 🖊️ Citações

 - "Indivíduos e interações mais que processos e ferramentas, Software em funcionamento mais que documentação abrangente, Colaboração com o cliente mais que negociação de contratos, Responder a mudanças mais que seguir um plan1o." - Os Signatários - Manifesto para o Desenvolvimento Ágil de Software

---

## ❓Coluna de Perguntas

- Qual a principal diferença entre o Modelo Ágil e o Modelo Cascata (Waterfall) em termos de fases e flexibilidade?
- Como o feedback do cliente é incorporado no ciclo de desenvolvimento Ágil?
- Quais são os 4 valores fundamentais do Manifesto Ágil?
- Por que a abordagem Ágil é considerada "incremental" e "iterativa"?
- Quais são os papéis principais no framework Scrum e qual a responsabilidade do _Product Owner_?
- Em quais tipos de projeto a metodologia Ágil é mais adequada?

---

## 🧠 Resumo

O Modelo de Processo Ágil é uma filosofia de desenvolvimento de software no SDLC que prioriza a agilidade, a adaptação a mudanças e a entrega contínua de software funcional em detrimento do planejamento rígido e da documentação excessiva. Ele funciona por meio de ciclos curtos (iterações/sprints) onde o planejamento, desenvolvimento, teste e feedback são repetidos. É guiado pelos 4 valores e 12 princípios do Manifesto Ágil (2001), que valorizam a colaboração com o cliente e as interações humanas. Frameworks como Scrum e Kanban são implementações populares dessa mentalidade, resultando em maior satisfação do cliente, menor risco e entregas mais rápidas.

---

## 🔄 Sugestão de Atividades

- **Simulação de Sprint:** Crie um projeto pessoal simples (ex: um app de lista de tarefas) e divida-o em 3 sprints de 1 semana. Defina o que será entregue em cada sprint e no final da primeira semana, realize uma "revisão" e ajuste o plano da segunda semana.
- **Estudo de Caso:** Escolha um framework ágil (como Scrum) e mapeie todos os seus eventos, artefatos e papéis, explicando como eles se encaixam no ciclo de desenvolvimento.
- **Análise de Requisitos Ágeis:** Pratique a escrita de requisitos como Histórias de Usuário (_User Stories_) no formato "Como um [tipo de usuário], eu quero [algum objetivo], para que eu possa [algum benefício]".

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Software]]
- [[Gestão de Projetos]] (Tradicional e Ágil)
- [[Análise de Requisitos]]
- _[[DevOps]]_ ([[Integração Contínua (CI)|Integração]] e [[Entrega Contínua (CD)|Entrega Contínua]] - CI/CD)
- [[Governança de TI]]

---

## 🧩 Bibliografia

1. Livro: O Guia do Scrum (disponível gratuitamente online)
2. Site: Site oficial do Manifesto Ágil (agilemanifesto.org)
3. Livro: _Extreme Programming Explained: Embrace Change_ - Kent Beck
4. Site: Artigos sobre Kanban, XP e Lean Software Development em blogs de engenharia de software confiáveis.

