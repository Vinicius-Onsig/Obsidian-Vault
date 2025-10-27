
## ❗Definição

A coesão é um princípio que mede o quão focadas estão as responsabilidades de um módulo ou componente. Ou seja, um código coeso realizar uma única tarefa bem definida, e não deve ter partes que não sejam absolutamente necessárias em seu código.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
	- Melhorar a organização dos módulos, deixando eles mais compreensíveis e de fácil manutenção.
	- Deixar o design de código mais limpo e focado nos objetivos.

- **História do Conceito:**
	 - Apesar de ser confundido com o [[Single Responsibility Principle (SRP)|principio da responsabilidade única]], existem registros do conceito de coesão ser utilizado desde os anos 60/70 em outras áreas fora da computação.

-  Tipos de algoritmo para cálculo de Coesão:
	- Métricas quantitativas:
		- [[LCOM (Lack of Cohesion in Methods)]]
		- [[TCC (Tight Class Cohesion) e LCC (Loose Class Cohesion)]]
		- [[CAMC (Cohesion Among Methods of Class)]]
	- Métricas Qualitativas ou Heurísticas:
		- **[[Single Responsibility Principle (SRP)]]:** Se uma classe
		- **Análise de coesão semântica:** Se os métodos compartilham um mesmo propósito ou domínio conceitual.
		- **[[Code Smells]]:** Como [[God Class]], [[Feature Envy]], etc., que indicam baixa coesão.

- **Tipos (do pior para o melhor):**
	- **Por coincidência** - Acontece sem planejamento, pode estar certo ou não. Em geral se considera como a pior coesão.
	- **Lógica** - Membros da mesma categoria lógica, mesma atividade, estão juntos.
	- **Temporal** - Se relacionam pelo momento que são executados.
	- **Procedural** - Formam uma sequência para realizar uma tarefa maior.
	- **Comunicacional** - Quando essa sequência de execuções ocorrem no mesmo dado.
	- **Sequencial** - Quando a saída de um membro serve de entrada para outro membro.
	- **Funcional** - Agrupamento ocorre só porque elas realmente precisam estar juntas para contribuir com algo muito bem definido.

- Exemplos:
	- ![[Exemplo Código não Coeso.png]]
	- No exemplo acima é possível perceber que o código não é coeso, uma vez que a classe programa tem diversos métodos diferentes para resolver diferentes problemas, para o qual deveriam ser criadas outras classes para essa solução.

- Vantagens:
	- Um código com alta coesão apresenta uma manutenção mais fácil, visto que o código se limita a operar de acordo com a necessidade de sua função.
- Desvantagens:
	- Um código com baixa coesão apresenta

- **Conteúdos relacionados:**
	- Adicionar notas relacionadas


---

## 🖊️ Citações

 - "" - $Ref_1$ - p.XXX

---
## ❓Coluna de Perguntas / Palavras-chave (Cue Column)

- O que é coesão em engenharia de software?
- Qual a diferença entre coesão e acoplamento?
- Por que a alta coesão é desejável?
- Quais são os tipos de coesão existentes?
- O que caracteriza uma classe com baixa coesão?
- Como a coesão afeta a manutenibilidade de um sistema?
- Qual o impacto da coesão na legibilidade e teste de código?
- Como identificar se um módulo está com responsabilidades demais?
- Qual relação entre coesão e o princípio da responsabilidade única (SRP)?
- Cite um exemplo prático de alta coesão.
- Como refatorar um código com baixa coesão?
- Coesão se aplica apenas a classes? Por quê?
- É possível ter alta coesão e alto acoplamento? Explique.
- Como a coesão se manifesta em microserviços?
- Qual é o nível ideal de coesão para métodos/funções?

---

## 🧠 Resumo

Padrões de Projeto são abordagens consagradas para solucionar problemas recorrentes no design de software, melhorando organização, reutilização e manutenção do código. Dividem-se em três grandes grupos (Criacionais, Estruturais e Comportamentais) e se conectam fortemente com princípios da engenharia de software como SOLID. Dominar esses padrões permite escrever software mais limpo, escalável e fácil de entender.

---

## 🔄 Sugestão de Atividades

- Criar uma tabela comparando padrões por categoria.
- Implementar 1 padrão por dia em código (com explicação).
- Criar flashcards com descrições + exemplos visuais.
- Refatorar um código real usando um padrão de projeto.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Software]]

---

## 🧩 Bibliografia

