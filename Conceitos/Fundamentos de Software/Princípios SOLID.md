## ❗Definição

Os Princípios SOLID são um conjunto de diretrizes de design de software voltadas para a programação orientada a objetos. Eles têm como objetivo tornar os sistemas mais fáceis de entender, manter, escalar e estender. A sigla SOLID representa cinco princípios fundamentais que, quando aplicados, ajudam a evitar código rígido, frágil ou com baixa reutilização.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
	- Melhorar a qualidade do código.
	- Aumentar a coesão e reduzir o acoplamento.
	- Facilitar manutenção, testes e extensibilidade de software.

- **Como funciona:**
	- Cada letra da sigla representa um princípio:
		- **S** – *[[Single Responsibility Principle (SRP)]]*
		  Uma classe deve ter apenas uma razão para mudar, ou seja, deve ter uma única responsabilidade.
		- **O** – *[[OpenClosed Principle (OCP)|Open/Closed Principle (OCP)]]*
		  Entidades de software devem estar abertas para extensão, mas fechadas para modificação.
		- **L** – *[[Liskov Substitution Principle (LSP)]]*
		  Subclasses devem ser substituíveis por suas classes base sem alterar o funcionamento do programa.
		- **I** – *[[Interface Segregation Principle (ISP)]]*
		  Uma classe não deve ser forçada a implementar interfaces que não utiliza.
		- **D** – *[[Dependency Inversion Principle (DIP)]]*
		  Dependa de abstrações, não de implementações concretas.

- **História do Conceito:**
	- Criado por Robert C. Martin (Uncle Bob) nos anos 1990.
	- Popularizado em seu livro *Agile Software Development: Principles, Patterns, and Practices*.
	- Tornou-se um pilar em boas práticas de engenharia de software.

- **Tipos e Classificações:**
	- Não são tipos isolados, mas princípios complementares.
	- São aplicáveis principalmente em sistemas orientados a objetos, mas podem ser adaptados a outros paradigmas.

- **Exemplos:**
	```python
	# SRP - Separando responsabilidades
	class Report:
	    def __init__(self, data):
	        self.data = data
	    def generate(self):
	        return f"Report content: {self.data}"

	class ReportPrinter:
	    def print(self, report):
	        print(report.generate())
	```

- **Vantagens e Desvantagens:**
	- **Vantagens:**
		- Código mais limpo, coeso e testável.
		- Redução de bugs e retrabalho.
		- Facilidade na evolução de software.
	- **Desvantagens:**
		- Pode introduzir complexidade desnecessária em projetos pequenos.
		- Exige um maior conhecimento técnico e planejamento.

- **Conteúdos relacionados:**
	- [[Programação Orientada a Objetos (POO)]]
	- [[Padrões de Projeto (Design Patterns)]]
	- [[Coesão]] e [[Acoplamento]]
	- [[Arquitetura de Software]]
	- [[Refatoração de Código]]

---

## 🖊️ Citações

- "As classes devem ter apenas uma razão para mudar." – Robert C. Martin – *Agile Software Development*

---

## ❓Coluna de Perguntas

- O que significa "uma única responsabilidade" na prática?
- Como o princípio OCP se aplica ao uso de herança e composição?
- Qual a relação entre o LSP e o comportamento esperado de uma API?
- Por que quebrar interfaces grandes é uma boa prática segundo o ISP?
- Como abstrações e injeção de dependência ajudam no DIP?

---

## 🧠 Resumo

Os princípios SOLID são um guia essencial para a construção de software orientado a objetos sustentável e de alta qualidade. Eles ajudam a tornar o sistema mais robusto, desacoplado e adaptável a mudanças, promovendo boas práticas como separação de responsabilidades, uso de abstrações e design orientado a extensibilidade.

---

## 🔄 Sugestão de Atividades

- Refatorar uma classe violando SRP em duas ou mais classes coesas.
- Criar exemplos práticos aplicando cada um dos princípios em um pequeno projeto.
- Estudar padrões de design que seguem diretamente os princípios SOLID (como Strategy para OCP).
- Analisar um sistema real e identificar violações de SOLID.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Software]]
- [[Arquitetura de Sistemas]]
- [[Design de Software]]
- [[Testes e Manutenção de Software]]
- [[Qualidade de Código]]

---

## 🧩 Bibliografia

1. Livro: *Agile Software Development: Principles, Patterns, and Practices* — Robert C. Martin
2. Site: https://solidprinciples.com
3. Repositório com exemplos: https://github.com/eduardomoroni/SOLID-principles-examples

---
