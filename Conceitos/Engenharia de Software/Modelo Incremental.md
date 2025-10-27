# 💻 Modelo de Processo Incremental (SDLC)

## ❗Definição

O **Modelo de Processo Incremental** é uma estratégia de desenvolvimento de software onde o produto final é construído e entregue em partes menores, chamadas *incrementos*. Em vez de desenvolver todo o sistema de uma só vez, cada incremento passa pelas fases tradicionais do SDLC (como requisitos, design, implementação e testes), resultando em uma versão funcional, ainda que parcial, do software. Cada incremento subsequente adiciona funcionalidade à versão anterior até que o sistema completo seja finalizado.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
	- Reduzir o risco inerente a grandes projetos ao entregar funcionalidades operacionais mais cedo.
	- Obter feedback inicial dos usuários sobre as funcionalidades entregues, permitindo correções e ajustes de curso.
	- Gerenciar melhor mudanças nos requisitos, que são mais fáceis de incorporar no início de um novo incremento.

- Como funciona:
	- **Iteração e Incremento:** O processo é uma série de ciclos (*iterações*). Cada iteração resulta em um *incremento* (uma versão liberável e funcional do produto).
	- **Ciclo por Incremento:** Cada incremento geralmente segue um mini-SDLC completo:
		1. **Planejamento/Requisitos:** Define as funcionalidades a serem incluídas no próximo incremento.
		2. **Projeto/Design:** Cria a arquitetura e o design para as novas funcionalidades.
		3. **Implementação/Codificação:** Desenvolve o código.
		4. **Teste:** Garante que o novo incremento funcione e que as funcionalidades anteriores (regressão) não foram quebradas.
		5. **Entrega (opcional/interna):** O incremento é entregue aos *stakeholders* para avaliação.
	- O primeiro incremento pode ser um "esqueleto" com funcionalidades básicas; incrementos subsequentes adicionam funcionalidades mais complexas.

- **História do Conceito:**
	- **Anos 70/80:** Reconhecimento das dificuldades e falhas de projetos grandes e de longo prazo usando o Modelo Cascata (Waterfall).
	- **1974:** O conceito foi formalmente proposto por Harlan Mills, da IBM, para o desenvolvimento de sistemas de software em larga escala.
	- **Evolução:** Serviu de base para modelos mais estruturados como o Modelo Espiral de Boehm e, eventualmente, influenciou as metodologias Ágeis, que aplicam o conceito de incrementos e iterações de forma mais rápida e flexível.

- **Tipos e Classificações:**
	- **Desenvolvimento Evolucionário (Prototipagem Evolucionária):** Focado na evolução contínua de um protótipo, onde o protótipo inicial se torna o sistema final.
	- **Desenvolvimento Iterativo:** Embora semelhante, enfatiza a repetição de um ciclo de desenvolvimento para refinar e melhorar o produto (aumentando a qualidade), não necessariamente adicionando apenas novas funcionalidades (foco na melhoria *vs* foco na adição de valor). O Modelo Incremental é inerentemente iterativo.
	- **Modelo Espiral:** Combina o desenvolvimento incremental com uma ênfase maior na análise de risco em cada ciclo.

- Exemplos:
	- **Desenvolvimento de um Sistema de E-commerce:**
		- **Incremento 1:** Sistema básico de login e visualização de produtos (o "esqueleto").
		- **Incremento 2:** Funcionalidade de carrinho de compras e checkout simples.
		- **Incremento 3:** Integração de múltiplos métodos de pagamento e sistema de avaliação de produtos.
		- **Incremento 4:** Implementação de recomendações personalizadas e gestão de inventário avançada.

- Vantagens e Desvantagens:
	- **Vantagens:**
		- **Redução de Risco:** Problemas críticos são identificados mais cedo.
		- **Satisfação do Cliente:** O cliente vê um progresso funcional mais rápido e pode usar partes do sistema mais cedo.
		- **Flexibilidade:** Mudanças de requisitos são mais fáceis de gerenciar entre os incrementos.
	- **Desvantagens:**
		- **Requisitos Completos:** O sistema deve ser planejável o suficiente para que a arquitetura inicial suporte todos os incrementos futuros. Se o escopo mudar radicalmente, o retrabalho pode ser alto.
		- **Integração Complexa:** A integração de novos incrementos pode ser complexa e requer testes de regressão rigorosos.
		- **Gerenciamento de Escopo:** O gerenciamento do escopo do projeto e das entregas pode se tornar complexo.

- **Conteúdos relacionados:**
	- [[Modelo Cascata (Waterfall)]] (Contrasta com o Incremental)
	- [[Modelo Espiral]]
	- [[Metodologias Ágeis (Agile)]] (Principalmente Scrum e XP, que utilizam o conceito em suas iterações)
	- [[Teste de Regressão]]
	- [[Ciclo de vida do software (SDLC)]]

- **Aprofundamento:**
	- Estudar como o Modelo Espiral de Boehm incorpora o incrementalismo com gestão de risco.
	- Pesquisar como o [[Scrum]] usa o conceito incremental através do desenvolvimento de *Sprints* (iterações).

---

## 🖊️ Citações

 - "O modelo incremental combina elementos do modelo em cascata com a natureza iterativa da prototipagem." - Ian Sommerville - Software Engineering

---
## ❓Coluna de Perguntas

- Qual é a principal diferença entre um desenvolvimento puramente *iterativo* e um *incremental*?
- Como o Modelo Incremental lida com a mudança de requisitos no meio de um incremento?
- Quais são os riscos arquitetônicos em um Modelo Incremental se os requisitos finais não estiverem bem definidos no início?
- Em quais tipos de projetos (tamanho, complexidade, estabilidade de requisitos) o Modelo Incremental é mais adequado?
- Como o Modelo Incremental se compara em termos de custo inicial e custo de correção de falhas em relação ao Modelo Cascata?

---

## 🧠 Resumo

O Modelo de Processo Incremental é uma abordagem do SDLC que fraciona o desenvolvimento do software em pequenos *incrementos* funcionais e testados. Cada incremento é um miniprojeto que adiciona funcionalidades à versão anterior, construindo o sistema gradualmente. Seu principal valor reside na redução de riscos, na obtenção de *feedback* precoce do usuário e na flexibilidade para incorporar mudanças. É uma ponte importante entre os modelos tradicionais (Cascata) e as metodologias modernas (Ágeis), sendo um dos fundamentos do desenvolvimento evolutivo.

---

## 🔄 Sugestão de Atividades

- **Simulação de Projeto:** Desenhe um projeto de software (ex: um app de lista de tarefas) e defina 4 incrementos. Para cada incremento, liste as atividades de Requisitos, Design, Implementação e Teste.
- **Comparação de SDLCs:** Crie um diagrama comparando visualmente o fluxo de trabalho do Modelo Incremental e do Modelo Cascata.
- **Estudo de Caso:** Pesquise um estudo de caso de uma empresa que migrou de um modelo monolítico para um desenvolvimento incremental.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Software]]
- [[Gerenciamento de Projetos (PM)]]
- [[Arquitetura de Software]]
- [[Qualidade de Código]]
- [[Metodologias de Desenvolvimento de Software]]
- [[Análise e Projeto de Sistemas]]

---

## 🧩 Bibliografia

1. **Livro:** Sommerville, Ian. *Software Engineering*. (Qualquer edição recente)
2. **Site:** Artigos acadêmicos sobre SDLC e evolução dos modelos de desenvolvimento.
3. **Repositório com exemplos:** Projetos open source que utilizam *releases* (versões) frequentes podem ser usados como analogia do conceito incremental.