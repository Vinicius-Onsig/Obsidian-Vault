## ❗Definição

A **Análise de Requisitos** é a atividade crucial da [[Engenharia de Requisitos]] que se concentra em **aumentar, completar e melhorar o entendimento** das informações desorganizadas e fragmentadas obtidas durante a [[Levantamento de Requisitos|Elicitação de Requisitos]].

Ela opera como a **montagem de um quebra-cabeça**, onde o objetivo não é apenas documentar o que foi dito, mas sim **examinar, decompor e sintetizar** a informação para resolver conflitos, eliminar redundâncias e, crucialmente, descobrir **lacunas ou requisitos implícitos**. O produto final são os requisitos da solução (funcionais e não funcionais) e os requisitos de transição, que são estruturados e verificados para garantir que definem o **produto certo** que atende aos objetivos de negócio do cliente.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
	- **Para que serve:**
		- **Estruturação e Refinamento:** Transformar as "memórias de levantamento" (informação bruta) em um conjunto coerente de especificações de requisitos (inteligência de negócio).
		- **Garantia da Qualidade:** Identificar e resolver problemas como omissão, ambiguidade, conflito, redundância ou erro nos requisitos antes que sejam propagados para as fases de desenvolvimento. Corrigir erros de requisitos é muito mais caro nas fases posteriores do projeto.
		- **Definir a Solução:** Desenvolver os requisitos da solução e de transição a partir das necessidades de negócio e dos requisitos das partes interessadas.
		- **Minimizar Riscos:** Descobrir **requisitos implícitos** e evitar que o projeto avance com incertezas sobre as funcionalidades ou o comportamento esperado do sistema, o que é um fator crítico para o fracasso de projetos.
		- **Prover Insumos:** Gerar especificações detalhadas (como casos de uso, histórias de usuário e modelos) que sirvam de base para as atividades de Projeto (Design), Implementação e Testes de software.

- Como funciona:
	- **Processo Iterativo e Intercalado:** A Análise de Requisitos raramente é uma fase única e isolada. Ela se alterna e se retroalimenta continuamente com a [[Levantamento de Requisitos|Elicitação de Requisitos]]. A análise revela dúvidas, conflitos ou lacunas, que se tornam as questões (pauta) para o próximo ciclo de elicitação.
	- **Modelo de Atividades:** A análise pode ser resumida em quatro tipos de atividades principais:
		1. **Organizar (Exame, Decomposição e Síntese):** Envolve olhar os requisitos fragmentados (fragmentos de subfunção/regras) e os requisitos agregadores (macroprocessos) e decompor ou sintetizar a informação para nivelá-la no nível de **objetivo do usuário** (tarefa única).
		2. **Modelar:** Usar representações visuais e descritivas (modelos) para abstrair a complexidade, visualizar o contexto e as inter-relações entre os requisitos. Exemplos incluem Diagramas de Caso de Uso, Modelos de Processo (para visão de colaboração) e Modelos de Domínio (para visão estrutural). A modelagem ajuda a identificar lacunas de informação.
		3. **Especificar:** Documentar os requisitos da solução (funcionais e não funcionais) em um formato padrão. A especificação serve como um **contrato** entre o cliente e a equipe de desenvolvimento.
		4. **Garantia de Qualidade (Verificação e Validação):**
			*   **Verificação:** Atividade **interna** à equipe que compara as especificações com os padrões de qualidade (correta, completa, clara, consistente) antes de serem apresentadas ao cliente. O objetivo é garantir que a especificação **atende ao padrão**.
			*   **Validação:** Atividade que envolve o cliente, buscando assegurar que os requisitos **satisfaçam as necessidades de negócio**. Envolve revisar os requisitos para garantir que o produto desenvolvido é o "certo" para o cliente.
	- **Postura do Analista:** O analista deve evitar incluir na especificação de requisitos da solução detalhes de implementação ou *design* (como padrões de projeto ou tecnologia específica), pois isso pode impor restrições desnecessárias e prejudicar a comunicação com o cliente.

- **História do Conceito:**
	- A Análise de Requisitos é reconhecida como uma das quatro atividades fundamentais em todos os processos de software (Especificação, Desenvolvimento, Validação e Evolução).
	- Em modelos sequenciais (como o Modelo em Cascata), a Análise e Definição de Requisitos era uma fase inicial distinta, onde se buscava uma especificação completa antes de prosseguir, embora isso frequentemente levasse a problemas de congelamento prematuro dos requisitos.
	- O Corpo de Conhecimento de Engenharia de Software (SWEBOK) do IEEE lista "Requisitos de Software" como uma das dez áreas de conhecimento essenciais.
	- No RUP (Processo Unificado da Rational), a Engenharia de Requisitos é uma disciplina que interage com a disciplina de Análise e Projeto. No desenvolvimento iterativo e incremental, essas atividades se intercalam em ciclos curtos.
	- A Análise de Requisitos está intimamente ligada à [[Análise de Negócio (BABOK)]], que possui objetivos mais amplos, focados na ligação do projeto à motivação e objetivos de negócio.

- **Tipos e Classificações (Tipos de Análise/Modelagem):**
	- **Análise de Perspectiva (Modelagem):**
		- **Visão Colaborativa/Funcional:** Foca no fluxo de atividades e na interação entre os requisitos e os atores. (Técnicas: [[Modelagem de Processos]], [[Casos de Uso]], Histórias do Usuário).
		- **Visão Estrutural/Modelagem de Domínio:** Foca na organização dos dados, dos conceitos de negócio e dos relacionamentos que o sistema deve suportar. (Técnicas: [[Glossário (Engenharia de Requisitos)|Glossário]], [[Modelo de Domínio]] ou Modelo Conceitual).
		- **Visão Comportamental:** Foca em como o sistema reage a eventos e mudanças de estado ao longo do tempo. (Técnicas: [[Diagramas de Estado]]).
	- **Análise de Nível de Abstração:**
		- **Análise de Abrangência:** Focada em alinhar o escopo e desenvolver requisitos funcionais (objetivo de usuário) a partir de requisitos agregadores, definindo o que será manual, automatizado ou alocado a hardware.
		- **Análise de Profundidade:** Focada no detalhamento do comportamento esperado (passo a passo) e na alocação de regras de negócio (subfunções) aos requisitos funcionais.

- **Exemplos:**
	- **Decomposição Funcional (Composição):** Ao receber um requisito agregador vago (como "Manter informações do cliente"), a análise utiliza a decomposição funcional não como uma estratégia de desenvolvimento, mas como um meio de **organizar** o conhecimento e identificar todas as tarefas no nível de objetivo do usuário que devem ser suportadas (e.g., "Incluir Cliente", "Consultar Cliente", "Atualizar Cliente"), garantindo que o escopo seja inequívoco e mensurável.
	- **Protótipos na Análise:** A [[Prototipação]] (seja de baixa ou alta fidelidade) é uma técnica de análise útil para a **validação**, pois permite que os usuários experimentem uma versão inicial do sistema. Isso expõe mal-entendidos e, crucialmente, traz à tona requisitos implícitos (o "óbvio") que seriam difíceis de descobrir apenas com documentos.

- **Vantagens e Desvantagens:**
	- **Vantagens:**
		- **Aumento da Satisfação do Cliente:** Garante que o software satisfaça as expectativas e necessidades reais, o que vai além da conformidade com a especificação.
		- **Retenção de Conhecimento:** A especificação de requisitos (se mantida) torna-se um ativo valioso, retendo conhecimento sobre como o software funciona, minimizando o impacto da rotatividade de pessoal e facilitando a manutenção futura.
		- **Melhora a Estimativa:** Requisitos mais detalhados e claros (resultado da análise) permitem estimativas de custo e prazo mais precisas.
	- **Desvantagens:**
		- **Paralisia da Análise:** A busca incessante pela perfeição ("não existe especificação perfeita") pode consumir tempo excessivo e retardar o início da implementação.
		- **Inclusão de Design:** O risco de o analista incluir informações de projeto (design) na especificação, o que pode ser considerado um erro por impor restrições prematuras e obscurecer o propósito do negócio.

- **Conteúdos relacionados:**
	- [[Engenharia de Requisitos]]
	- [[Elicitação de Requisitos]] (Insumo da análise)
	- [[Modelagem de Processos]]
	- [[Caso de Uso]]
	- [[Validação de Requisitos]]
	- [[Verificação de Requisitos]]
	- [[Gerência de Requisitos]] (Trata conflitos escalados e mudanças)

- **Aprofundamento:**
	- Estudar as **três diferentes perspectivas de modelagem** (Colaboração, Estrutural e Comportamental) e as notações UML associadas (Diagrama de Classes, Diagrama de Sequência, Diagrama de Estado).
	- Investigar o papel das **especificações formais** (matemáticas) na Análise e Verificação de Requisitos em sistemas críticos.
	- Analisar as **Listas de Verificação** (Check Lists) e a **Matriz de Rastreabilidade** como ferramentas práticas para realizar as atividades de Verificação e Síntese de Requisitos.

---

## 🖊️ Citações

 - "A Análise de Requisitos é um processo de descoberta contínuo, onde se busca aumentar o entendimento atual da informação, completá-la e melhorá-la." -
 - "A análise de requisitos é o processo de derivação dos requisitos do sistema por meio da observação dos sistemas existentes, de discussões com os potenciais usuários e clientes, da análise de tarefas etc." -
 - "O objetivo principal da especificação é documentar de forma fiel e completa todas as necessidades dos clientes e obter um aceite (aprovação) sobre o que se está propondo entregar em termos de produto." -
 - "A verificação de software é o processo de conferir se o software cumpre seus requisitos funcionais e não funcionais declarados. A validação de software é um processo mais geral, cujo objetivo é assegurar que o software atenda às expectativas do cliente..." -
 - "Muitos livros e tutoriais se referem à coleta de requisitos como uma fase inicial do projeto. [...] Raramente os requisitos estão na superfície. Normalmente, estão profundamente enterrados sob camadas de suposições, concepções erradas e política." -

---
## ❓Coluna de Perguntas

- Qual é o principal objetivo da Análise de Requisitos que justifica o investimento de tempo e recursos antes da codificação?
- De que forma a Análise de Requisitos se intercala com a Elicitação de Requisitos em um processo iterativo, e qual é o insumo gerado pela análise para o próximo ciclo de elicitação?
- Qual a diferença de propósito entre a **Verificação** de Requisitos e a **Validação** de Requisitos, e quem é o público principal de cada uma?
- Por que a modelagem (estrutural, de colaboração ou comportamental) é considerada uma atividade fundamental da análise e não apenas uma documentação visual?
- Quais são os riscos de incluir prematuramente detalhes de design ou implementação durante a fase de Análise de Requisitos?
- Por que a decomposição de um requisito agregador é necessária para atingir o nível de objetivo do usuário, e como isso ajuda na Verificação?.

---

## 🧠 Resumo

A **Análise de Requisitos** é a disciplina da Engenharia de Requisitos responsável por estruturar e aprimorar a informação bruta obtida na [[Elicitação de Requisitos]], transformando-a em requisitos da solução e de transição. Este processo é **iterativo**, funcionando através do **exame, decomposição e síntese** dos requisitos, e utilizando **modelos** (como Casos de Uso e Modelo de Domínio) para abstrair a complexidade e identificar lacunas. Suas subatividades cruciais são a **Verificação** (teste de aderência a padrões internos) e a **Validação** (teste de aderência à necessidade real do cliente). O objetivo primário da análise é **minimizar o custo de retrabalho** e garantir, por meio de especificações claras e consistentes, que o produto a ser desenvolvido satisfaça plenamente os objetivos de negócio, evitando a construção do produto errado.

---

## 🔄 Sugestão de Atividades

- **Análise de Consistência e Completação por Domínio:** Escolha um conjunto de [[Histórias do Usuário]] para um sistema e crie um [[Modelo de Domínio]] (Modelo Conceitual) inicial, listando os principais conceitos de negócio. Use o modelo para identificar **quais conceitos de negócio (entidades) ainda não possuem requisitos funcionais** para a criação (C), leitura (R), atualização (U) ou exclusão (D), gerando novas questões para elicitação (lacunas).
- **Verificação de Especificação:** Crie uma [[Lista de Verificação (Check List)]] baseada nos critérios de qualidade da especificação (Correta, Completa, Clara, Consistente, Verificável). Utilize essa lista para avaliar criticamente um Caso de Uso ou História do Usuário detalhada que você ou um colega escreveu, focando em garantir que o texto seja **claro (não ambíguo)** e que **não inclua detalhes de implementação**.
- **Modelagem de Processo para Validação:** A partir de uma necessidade de negócio (ex.: Processo de Pedido), elabore um **Modelo de Processo** (Diagrama de Atividades ou Fluxograma). Revise este modelo com um "cliente" (colega) para **validar** se o fluxo proposto reflete o trabalho real e se atende aos objetivos estratégicos, identificando possíveis tarefas manuais que deveriam ser automatizadas (oportunidades de racionalização).

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Requisitos]]
- [[Elicitação de Requisitos]]
- [[Gerência de Requisitos]] (Integração de conflitos e mudanças)
- [[Modelagem de Sistemas (UML)]]
- [[Análise de Negócio (BABOK)]]
- [[Teste de Software]] (A análise gera os casos de teste para o teste de aceitação)

---

## 🧩 Bibliografia

1. Livro: Engenharia de Requisitos (Discussão detalhada sobre modelagem, exame e síntese de requisitos, verificação e validação)
2. Livro: Engenharia De Software (Ian Sommerville - Contextualização da Análise nas atividades fundamentais do processo de software)
3. Livro: Utilizando UML e padrões (Craig Larman - Modelagem de Caso de Uso e Modelo Conceitual)
