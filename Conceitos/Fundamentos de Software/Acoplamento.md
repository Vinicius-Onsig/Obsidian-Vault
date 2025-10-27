## ❗Definição

Acoplamento é o grau de dependência entre módulos ou classes em um sistema de software. Em termos simples, ele descreve o quanto uma unidade de código precisa conhecer sobre outra para funcionar corretamente. Quanto mais forte o acoplamento, maior o impacto de mudanças entre as partes do sistema — o ideal é manter um acoplamento baixo.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
	- Facilitar a manutenção, testabilidade e evolução de sistemas.
	- Reduzir o impacto de alterações em componentes relacionados.
	- Promover sistemas mais modulares e reutilizáveis.

- **Como funciona:**
	- O acoplamento é analisado observando-se quantas e quais informações um módulo precisa sobre outro.
	- Exemplos incluem chamadas diretas de métodos, compartilhamento de dados, dependência de estrutura interna.
	- É possível reduzir o acoplamento usando interfaces, injeção de dependência e encapsulamento adequado.

- **História do Conceito:**
	- Década de 1970: o conceito de acoplamento surgiu junto com modularização na engenharia de software.
	- Glenford Myers e Larry Constantine foram alguns dos primeiros a formalizar o termo.
	- Evoluiu com a orientação a objetos e o desenvolvimento ágil.

- **Tipos e Classificações:**
	- **Acoplamento de Conteúdo:** um módulo acessa diretamente os dados internos de outro (o pior tipo).
	- **Acoplamento Comum:** módulos compartilham variáveis globais.
	- **Acoplamento de Controle:** um módulo controla o fluxo de outro.
	- **Acoplamento de Estampagem (ou Estrutural):** passa estruturas complexas onde apenas partes são utilizadas.
	- **Acoplamento de Dados:** módulos compartilham apenas os dados necessários.
	- **Acoplamento Nulo:** módulos são completamente independentes (o ideal).

- **Exemplos:**
	```python
	# Exemplo de acoplamento forte
	class A:
	    def __init__(self):
	        self.b = B()
	    def executar(self):
	        self.b.executar_b()

	# Exemplo de acoplamento fraco (via injeção de dependência)
	class A:
	    def __init__(self, b):
	        self.b = b
	    def executar(self):
	        self.b.executar_b()
	```

- **Vantagens e Desvantagens:**
	- **Vantagens de baixo acoplamento:**
		- Código mais testável e reutilizável
		- Menor impacto em mudanças
	- **Desvantagens do alto acoplamento:**
		- Difícil manutenção e extensão
		- Maior risco de bugs ao modificar uma parte do sistema

- **Conteúdos relacionados:**
	- [[Coesão]]
	- [[Princípios SOLID]] (especialmente [[Dependency Inversion Principle (DIP)|DIP]] e [[Single Responsibility Principle (SRP)|SRP]])
	- [[Arquitetura orientada a serviços (SOA)]]
	- [[Design orientado a interfaces]]
	- [[Testabilidade e mocks]]

---

## 🖊️ Citações

- "Software systems should aim for low coupling and high cohesion." – $Ref_1$ – p.105

---

## ❓Coluna de Perguntas

- O que diferencia acoplamento de controle e acoplamento de conteúdo?
- Como o uso de interfaces reduz o acoplamento?
- Qual é o impacto do acoplamento na testabilidade do código?
- Como medir o nível de acoplamento em um projeto real?
- Ferramentas que ajudam a detectar acoplamento excessivo?

---

## 🧠 Resumo

Acoplamento é uma métrica de dependência entre componentes de software. Baixo acoplamento é desejável pois permite alterações locais, maior testabilidade e facilita a manutenção. Altos níveis de acoplamento indicam dependências rígidas que dificultam a evolução do sistema. Há diversos tipos, sendo o acoplamento de conteúdo o mais problemático e o nulo o ideal.

---

## 🔄 Sugestão de Atividades

- Refatorar uma classe altamente acoplada usando injeção de dependência.
- Identificar acoplamento em projetos existentes e classificar por tipo.
- Criar duas versões de um sistema simples: uma com alto e outra com baixo acoplamento.
- Usar uma ferramenta como SonarQube para detectar acoplamento excessivo.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Software]]
- [[Arquitetura de Software]]
- [[Programação Orientada a Objetos (POO)]]
- [[Qualidade de Código]]
- [[Refatoração]]

---

## 🧩 Bibliografia

1. Myers, G. J. (1978). *The Art of Software Testing*.
2. Martin, R. C. (2002). *Agile Software Development, Principles, Patterns, and Practices*.
3. Sommerville, I. (2015). *Software Engineering*.
4. https://refactoring.guru/pt-br/design-patterns/dependency-injection
5. https://martinfowler.com/articles/injection.html

---
