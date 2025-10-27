## ❗Definição

O **Modelo de Processo Iterativo** no Ciclo de Vida do Software (SDLC) é uma abordagem de desenvolvimento onde o software é construído não de uma só vez, mas através de **ciclos repetidos** (iterações) das fases de desenvolvimento (como planejamento, análise, design, implementação e teste).

A cada ciclo, uma **versão funcional do produto** é desenvolvida ou aprimorada. O objetivo de cada iteração é refinar o software com base no aprendizado e no _feedback_ coletados nas iterações anteriores, aproximando progressivamente a equipe do produto final desejado.

É comumente associado ao desenvolvimento **Incremental**, onde o produto final é construído em pequenas partes (**incrementos**), com cada iteração adicionando funcionalidades ao produto já existente.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
    - Reduzir o risco do projeto, lidando com requisitos incertos ou complexos de forma gradual.
    - Obter _feedback_ precoce e contínuo dos usuários/stakeholders, garantindo que o produto final atenda às necessidades reais.
    - Permitir a adaptação a mudanças de requisitos ao longo do tempo, inerentes a projetos longos ou com escopo dinâmico.
    - Entregar valor ao cliente mais rapidamente, com versões funcionais parciais disponíveis antes da conclusão total.

- Como funciona:
    - O projeto é dividido em **pequenas iterações** (ou ciclos), geralmente com duração fixa (por exemplo, 2 a 6 semanas).
    - Cada iteração é essencialmente um "mini-projeto" que passa por todas ou a maioria das fases do SDLC (Análise, Design, Implementação/Codificação, Testes, e, por vezes, Implantação).
    - Ao final de cada iteração, um **incremento** (uma versão executável e testada do software, mesmo que parcial) é produzido e está pronto para ser demonstrado e avaliado.
    - O _feedback_ e o aprendizado obtidos a partir da versão atual são usados para refinar o planejamento, os requisitos e o design da **próxima iteração**.
    - O processo se repete até que todos os requisitos definidos para o produto final tenham sido implementados e o software esteja pronto para a entrega final.

- **História do Conceito:**
    - As raízes remontam aos anos 1930, com o trabalho de **Walter Shewhart** (Bell Labs) e seu ciclo PDSA (_Plan-Do-Study-Act_) para melhoria da qualidade.
    - Promotores de qualidade como **W. Edwards Deming** propagaram a abordagem cíclica nos anos 40.
    - O conceito de desenvolvimento iterativo e incremental (IID) aplicado a software existe desde pelo menos meados da década de 1950.
    - **Brian Randell** e **F.W. Zurcher** (IBM) descreveram e recomendaram o desenvolvimento iterativo em um relatório de 1968.
    - O modelo de desenvolvimento **Espiral** de **Barry Boehm** (1988) popularizou uma abordagem iterativa e de gerenciamento de risco.
    - O IID é um pilar central das metodologias **Ágeis** (como Scrum, XP), que ganharam força a partir dos anos 2000.

- **Tipos e Classificações:**
    - **Desenvolvimento Iterativo Puro**: Foco na repetição dos ciclos para refinar e corrigir o mesmo conjunto de funcionalidades, melhorando a qualidade e robustez.
    - **Desenvolvimento Incremental Puro**: Foco em adicionar novas funcionalidades a cada ciclo. O software é funcional em partes desde o início.
    - **Iterativo e Incremental (I&I)**: A combinação mais comum. O desenvolvimento avança em _incrementos_ (adição de funcionalidades) e é _iterativo_ (cada incremento ou aprimoramento passa por ciclos de refinamento). Modelos como **Scrum**, **RUP (Rational Unified Process)** e **Modelo Espiral** são I&I.

- Exemplos:
    - **Exemplo de Iteração (Sprint no Scrum):**
        - **Iteração #1 (2 Semanas):**
            - Requisito Principal: Login de Usuário (Análise, Design, Codificação, Teste unitário e de integração).
            - Produto Final da Iteração: Um sistema onde o usuário pode se autenticar (função mínima e funcional).
        - **Iteração #2 (2 Semanas):**
            - Requisito Principal: Gerenciamento de Perfil (Análise, Design, Codificação, Teste).
            - Produto Final da Iteração: O sistema de Login da Iteração #1 + a funcionalidade de gerenciamento de perfil.
    - _Explicação:_ Em vez de esperar 6 meses para lançar todas as funcionalidades, o sistema evolui a cada 2 semanas, permitindo ajustes rápidos se o Login ou Perfil não atenderem às expectativas.

- Vantagens e Desvantagens:
    - **Vantagens:**
        - **Redução de Risco:** Problemas e falhas são descobertos e corrigidos mais cedo.
        - **Flexibilidade:** Maior capacidade de absorver mudanças de requisitos a qualquer momento.
        - **Engajamento do Cliente:** O cliente vê e testa o software em funcionamento mais cedo, proporcionando _feedback_ valioso.
        - **Entrega Rápida de Valor:** Versões funcionais parciais chegam ao mercado ou ao usuário final mais rapidamente.

	- **Desvantagens:**
        - **Requisitos Não Finais:** O escopo total do projeto pode não ser conhecido desde o início, dificultando a estimativa de prazo e custo finais.
        - **Sobrecarga de Gestão:** Requer mais coordenação e disciplina para gerenciar múltiplos ciclos.
        - **Risco de Refatoração Excessiva:** Sem uma arquitetura inicial bem definida, as constantes mudanças e refinamentos podem levar a um código confuso (Dívida Técnica).

- **Conteúdos relacionados:**
    - [[Ciclo de vida do software (SDLC)]]
    - [[Metodologias Ágeis (Agile)]]
    - [[Scrum Framework]]
    - [[Modelo Espiral (Boehm)]]
    - [[Gerenciamento de Requisitos]]
    - [[Dívida Técnica]]

- **Aprofundamento:**
    - [[Rational Unified Process (RUP)]]
	- [[Iteração vs Incremento]]
    - [[Gestão de Riscos em Projetos de Software]]
    - [[Prototipação Evolutiva]]

---

## 🖊️ Citações

 - "O desenvolvimento evolutivo e incremental (IID) é uma abordagem para o desenvolvimento de software que constrói o sistema através de incrementos sucessivos e com a oportunidade de refinar o sistema através de iterações repetidas." - Craig Larman & Victor Basili - IEEE Computer (Artigo: _Iterative and Incremental Development: A Brief History_)

---

## ❓Coluna de Perguntas

- Qual é a principal diferença entre a abordagem Iterativa e a abordagem Sequencial (como o Cascata)?
- Como o _feedback_ do usuário é usado para guiar o desenvolvimento em um modelo iterativo?
- O que é um "incremento" no contexto do desenvolvimento de software e por que ele deve ser funcional?
- Quais são os principais desafios de gestão de um projeto que utiliza um modelo iterativo?
- Como o Modelo Espiral difere do RUP na aplicação do conceito Iterativo e Incremental?

---

## 🧠 Resumo

O Modelo de Processo Iterativo é um paradigma do SDLC que foca na criação e melhoria progressiva do software através de **ciclos de desenvolvimento curtos e repetidos** (iterações). Cada iteração resulta em um **incremento funcional** do produto. Essa abordagem cíclica permite que a equipe incorpore o aprendizado e o _feedback_ do cliente continuamente, reduzindo significativamente os riscos de requisitos e as chances de entregar um produto desalinhado com as necessidades reais. É a base de metodologias modernas, especialmente as ágeis, priorizando a adaptação e a entrega rápida de valor sobre o planejamento rígido e de longo prazo.

---

## 🔄 Sugestão de Atividades

- **Simulação de Projeto:** Escolha uma funcionalidade simples (ex: um formulário de cadastro) e mapeie o trabalho em 3 iterações (Iteração 1: Esqueleto e Validação Básica, Iteração 2: Integração com BD e Notificação, Iteração 3: Interface do Usuário Aprimorada).
- **Análise de Metodologia:** Estude os eventos do Scrum (_Sprint Planning_, _Daily Scrum_, _Sprint Review_, _Sprint Retrospective_) e identifique como eles reforçam o caráter Iterativo e Incremental do desenvolvimento.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Software]]
- [[Gerenciamento de Projetos]]
- [[Gestão de Riscos em TI]]
- [[Testes de Software]]

---

## 🧩 Bibliografia

1. Livro: Pressman, Roger S. - _Engenharia de Software: Uma Abordagem Profissional_ (Capítulo sobre Modelos de Processo Evolucionários).
2. Site: AWS ou Atlassian - Artigos sobre SDLC e Modelos Iterativos.
3. Repositório com exemplos: (Adicione um link para um projeto de código aberto que utilize um fluxo de trabalho Ágil/Iterativo, como um projeto no GitHub com _Sprints_ definidos ou marcos de lançamento frequentes).

