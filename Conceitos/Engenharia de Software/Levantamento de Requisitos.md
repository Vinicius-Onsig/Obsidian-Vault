## ❗Definição

A **Elicitação de Requisitos** (ou Levantamento de Requisitos) é a atividade da [[Engenharia de Requisitos]] que se concentra na **descoberta e compreensão** aprofundada das necessidades de um sistema. Ela envolve o uso sistemático e repetitivo de técnicas para **adquirir conhecimento** sobre o domínio da aplicação, os objetivos de negócio, as partes interessadas e seus requisitos.

O objetivo principal é **cavar** (em vez de apenas coletar) os requisitos, incluindo aqueles que são implícitos ou não explicitamente fornecidos pelos *stakeholders*. O resultado dessa atividade são as "memórias de levantamento" (informação não estruturada), que servirão de insumo para a [[Análise de Requisitos]].

## 🗒️ Notas Principais

- **Objetivo do conceito:**
	- **Para que serve:**
		- **Compreender o domínio:** O objetivo é entender o trabalho que as partes interessadas realizam, o domínio da aplicação, e como um novo sistema pode apoiar esse trabalho.
		- **Identificar e Refinar:** Descobrir e refinar os diferentes tipos de requisitos: requisitos de negócio, requisitos das partes interessadas, requisitos da solução e requisitos de transição.
		- **Minimizar Retrabalho:** Evitar que requisitos importantes sejam omitidos ou mal compreendidos no início do projeto, o que levaria a retrabalho custoso e atrasos posteriores.
		- **Definir o Escopo:** Ajudar a delinear o escopo do software em desenvolvimento de maneira inequívoca, buscando o consenso sobre o conjunto correto de requisitos.
		- **Gerar Insumos:** Produzir as "memórias de levantamento" (notas, atas, gravações) que serão a matéria-prima para a [[Análise de Requisitos]] e para as atividades seguintes do projeto.

- Como funciona:
	- **Processo Iterativo:** A elicitação é um processo que raramente se esgota em um único passo, sendo comumente organizada em torno de uma espiral de atividades, intercalando-se com a [[Análise de Requisitos]]. A análise identifica lacunas de informação ou oportunidades de racionalização que retroalimentam a elicitação.
	- **Quatro Atividades Fundamentais:** Para qualquer técnica empregada, destacam-se:
		1. **Preparação:** Planejamento dos recursos necessários e seleção das técnicas mais adequadas, orientadas pelos objetivos de informação do momento.
		2. **Execução:** Aplicação proativa das técnicas para levantar informações junto às partes interessadas. É crucial evitar desvios de escopo, mantendo o foco nos objetivos do projeto.
		3. **Documentação:** O registro das informações coletadas, geralmente em documentos provisórios chamados **memórias de levantamento** (e.g., notas de entrevistas, atas de reunião).
		4. **Confirmação:** Validação do entendimento do analista com as partes interessadas para garantir que a documentação reflita o que foi discutido e evitar que falhas de comunicação contaminem a análise.
	- **Proatividade:** O analista deve ter uma postura ativa, não sendo apenas um "tomador de notas". É necessário **provocar e questionar** as partes interessadas até que se obtenha uma percepção clara das necessidades.

- **História do Conceito:**
	- O termo "Elicitação de Requisitos" é uma versão em português (anglicismo) do termo em inglês *elicit requirements*.
	- A Engenharia de Requisitos, na qual a elicitação está inserida, é uma disciplina fundamental da Engenharia de Software.
	- Em modelos como o **Processo Unificado da Rational/IBM (RUP)** e o **Corpo de Conhecimento da Engenharia de Software do IEEE (SWEBOK)**, a Engenharia de Requisitos é listada como uma disciplina ou área de conhecimento essencial.
	- A necessidade de elicitar (cavar) requisitos de forma disciplinada surgiu em resposta a movimentos que expuseram as falhas dos processos sequenciais que limitavam a atividade de requisitos a uma única fase inicial.

- **Tipos e Classificações (Técnicas de Elicitação):**
	- Não há uma única técnica ideal; o analista deve ter uma "caixa de ferramentas".
	- **Análise de Documentos:** Estudo de documentação existente (planos de negócio, manuais, relatórios, fluxos de processo) sobre soluções atuais ou o domínio para descobrir ou validar requisitos. Vantagem: aproveita material existente; Desvantagem: pode introduzir informações errôneas se a documentação estiver desatualizada.
	- **Entrevista:** Diálogo planejado com as partes interessadas para buscar respostas a questões. Permite observar o comportamento não verbal e confirmar a compreensão imediatamente. Desvantagem: pode ser oneroso para um grande número de *stakeholders*.
	- **Observação (Etnografia):** Imersão no ambiente de trabalho para observar o trabalho cotidiano. É eficaz para descobrir **requisitos implícitos** e entender como as pessoas *realmente* trabalham, em vez de como os processos formais descrevem.
	- **Pesquisa/Questionário:** Formular um conjunto de perguntas para muitas partes interessadas. Vantagem: útil quando o público está disperso geograficamente; Desvantagem: se mal elaborada, pode levar a interpretações distintas ou baixa taxa de resposta.
	- **Protótipos:** Desenvolvimento de modelos iniciais e executáveis para que os usuários possam experimentar. Permite a descoberta de falhas e **requisitos implícitos** em estágios iniciais, reduzindo riscos.

- Exemplos:
	- **Protocolo do Garçom:** Um protocolo simples, mas eficaz, para filtrar falhas de comunicação na elicitação. Consiste em: receber a informação, documentar, e confirmar o entendimento com o emissor antes de prosseguir com a análise.
	- **Cavar Requisitos Proativamente:** Em vez de aceitar uma necessidade vaga como "o sistema deve ser amigável", o analista deve questionar: "o que é amigável? Como medir?" para chegar a um requisito verificável, como "oito em cada dez usuários da área consegue usar o produto sem treinamento prévio".
	- **Evitar o Desvio de Escopo:** Ao interagir com um *stakeholder* que apresenta uma nova necessidade, o analista deve questionar o vínculo dessa necessidade com os objetivos de negócio do projeto, garantindo que o escopo não seja desviado (o chamado *scope creep*).

- Vantagens e Desvantagens:
	- **Vantagens:**
		- Permite **identificar e entender** os requisitos de negócio e as necessidades das partes interessadas em diferentes níveis de abstração.
		- A abordagem investigativa (cavar) aumenta a chance de encontrar **requisitos implícitos** que seriam difíceis de articular ou que os usuários consideram óbvios.
		- Garante que a equipe do projeto está construindo a **solução correta** (aderência à necessidade) antes de entrar nas fases de design e implementação.
	- **Desvantagens:**
		- O processo de elicitação pode ser **custoso em tempo e recursos**, especialmente em projetos grandes com muitos *stakeholders*.
		- Se o analista tiver **baixo conhecimento do domínio** da parte interessada, é mais provável que requisitos importantes (o "óbvio") permaneçam ocultos.
		- **Falhas na comunicação** (má interpretação ou registro incorreto) na elicitação podem introduzir defeitos de informação, levando a requisitos incorretos nas fases subsequentes.

- **Conteúdos relacionados:**
	- [[Engenharia de Requisitos]]: O processo macro ao qual a elicitação pertence.
	- [[Análise de Requisitos]]: O tratamento das informações não estruturadas (memórias de levantamento) produzidas pela elicitação.
	- [[Partes Interessadas (Stakeholders)]]: Grupos ou pessoas que são a fonte dos requisitos.
	- [[Requisitos de Usuário]] vs [[Requisitos de Sistema]]: As diferentes declarações de detalhe que refletem as necessidades dos *stakeholders* e dos desenvolvedores.
	- [[Glossário (Engenharia de Requisitos)]]: Ferramenta fundamental para unificar a terminologia do domínio e identificar termos-chave durante a elicitação.
	- [[Histórias de Usuário (User Stories)]]

- **Aprofundamento:**
	- Estudar as técnicas de modelagem (Diagrama de Caso de Uso, Diagrama de Contexto, Diagrama de Atividades) que ajudam a **organizar e refinar** a informação levantada durante a elicitação.
	- Explorar o conceito de [[Requisitos Implícitos]] e como eles se manifestam (o óbvio, desejos subconscientes).
	- Analisar o papel da **Elicitação** em diferentes estratégias de desenvolvimento (sequencial vs. ágil/iterativo-incremental).

---

## 🖊️ Citações

 - ""...um requisito é a declaração de algo que precisa ser feito."" -
 - ""Não colete requisitos – cave-os"" -
 - ""O processo de descoberta, análise, documentação e conferência desses serviços e restrições é chamado de engenharia de requisitos (ER)."" -
 - ""O óbvio, Lóri, é a verdade mais difícil de se enxergar."" - Clarice Lispector - (Uma Aprendizagem ou o Livro dos Prazeres)
 - ""O valor do bom analista se revela exatamente nessas situações. Conseguir identificar o que a parte interessada pensa que é óbvio e não precisa ser dito ou antecipar um desejo que ela ainda não percebeu são ações que evitam muito retrabalho à frente no projeto."" -
 - ""A elicitação de requisitos é um processo iterativo no qual as atividades são intercaladas..."" -

---
## ❓Coluna de Perguntas

- Qual a diferença prática entre "coleta de requisitos" e "elicitação de requisitos" no contexto de um projeto de software?
- Quais são os quatro passos essenciais (atividades) que compõem o processo de elicitação de requisitos?
- Como o "Protocolo do Garçom" pode ser aplicado na Elicitação para garantir a qualidade das "memórias de levantamento"?
- De que forma a Etnografia/Observação é particularmente eficaz na descoberta de requisitos sociais, organizacionais e implícitos?
- O que o analista de requisitos deve fazer se uma parte interessada apresentar uma necessidade que não se alinha aos objetivos de negócio previamente definidos?
- Por que a Análise de Documentos é frequentemente uma das primeiras técnicas de elicitação a ser aplicada?

---

## 🧠 Resumo

A Elicitação de Requisitos é uma **disciplina fundamental e proativa** dentro da [[Engenharia de Requisitos]], responsável por **cavar** e **compreender** as necessidades reais dos *stakeholders* e do negócio. O processo é **iterativo**, alternando-se com a [[Análise de Requisitos]], e envolve a **preparação**, **execução**, **documentação** (gerando as memórias de levantamento) e, crucialmente, a **confirmação** do entendimento. Técnicas como Entrevistas, Análise de Documentos e Etnografia são utilizadas para identificar requisitos de negócio e da solução, com o objetivo de **minimizar o risco** de omissões (requisitos implícitos) e evitar retrabalho dispendioso nas fases de design e implementação. Um resultado bem-sucedido da elicitação fornece insumos estruturados para que a análise refine os requisitos até o nível de detalhe exigido.

---

## 🔄 Sugestão de Atividades

- **Simulação de Entrevista e Glossário:** Escolha um pequeno projeto (ex: um app simples ou um sistema de gestão) e simule uma entrevista com um colega no papel de *stakeholder*. Concentre-se em identificar termos específicos do "domínio do problema" e crie um [[Glossário]] inicial para garantir a comunicação consistente e evitar ambiguidades.
- **Aplicação do Protocolo do Garçom:** Durante a simulação de entrevista, aplique o **Protocolo do Garçom**: registre as necessidades do colega, reformule-as (documentação) e peça a ele que confirme se você as compreendeu corretamente, ajustando o registro conforme necessário (confirmação).
- **Análise de Documentos de Processo (Elicitação):** Encontre um manual de procedimentos ou um documento de processo em sua organização (ou um exemplo online). Aplique a [[Análise de Documentos]] para **identificar questões em aberto** sobre o processo, delimitando quem são os *stakeholders* chave e quais são os objetivos de negócio subjacentes, preparando uma pauta para uma futura entrevista.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Software]]
- [[Análise de Negócio (BABOK)]]
- [[Gerência de Projetos (PMBOK)]]
- [[Modelagem de Sistemas (UML)]] (o uso de diagramas de caso de uso e sequência auxilia a elicitação)
- [[Gerência de Configuração e Mudança]] (a Elicitação de novos requisitos deve ser gerenciada)
- [[Metodologias Ágeis (Agile)]] ([[Scrum]], [[Kanban]])

---

## 🧩 Bibliografia

1. Livro: Engenharia de Requisitos (Referência às atividades, definições e técnicas)
2. Livro: Engenharia de Software (Ian Sommerville - Discussão sobre Elicitação e Etnografia)
3. Livro: O Programador Pragmático (Andrew Hunt, David Thomas - Conceito de "Cavar" Requisitos)

