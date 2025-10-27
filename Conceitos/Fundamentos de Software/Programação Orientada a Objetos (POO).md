## ❗Definição

Programação Orientada a Objetos (POO) é um paradigma de desenvolvimento de software baseado no conceito de "objetos", que são instâncias de "classes". Esses objetos encapsulam dados (atributos) e comportamentos (métodos) relacionados, promovendo a modularidade, reutilização e organização do código de forma mais próxima ao mundo real.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
	- Facilitar o desenvolvimento de software modular, reutilizável e de fácil manutenção.
	- Aproximar o código da modelagem do mundo real, utilizando objetos e suas interações.

- **Como funciona:**
	- Desenvolvedores criam **[[Classes|classes]]**, que definem as estruturas e comportamentos dos objetos.
	- **[[Objetos]]** são instâncias dessas classes, com seus próprios estados e ações.
	- O sistema é composto pela interação entre objetos.
	- Quatro pilares principais sustentam a POO:
		- **Encapsulamento**: esconde detalhes internos do objeto.
		- **Herança**: permite que uma classe herde propriedades de outra.
		- **Polimorfismo**: permite que métodos com o mesmo nome tenham comportamentos diferentes.
		- **Abstração**: foca apenas nos detalhes essenciais de um objeto.

- **História do Conceito:**
	- Anos 1960: conceito surgiu com a linguagem [[Simula]].
	- Anos 1980: [[Smalltalk]] consolidou o paradigma.
	- Anos 1990: linguagens como [[cpp|C++]] e [[Java]] popularizaram a POO.
	- Atualmente: POO é amplamente usada em linguagens modernas como [[Python]], [[cs|C#]], [[Kotlin]] e [[Swift]].

- **Tipos e Classificações:**
	- **[[Classes concretas]]**: implementam diretamente os métodos.
	- **[[Classes abstratas]]**: fornecem estrutura para subclasses, sem implementação completa.
	- **[[Interfaces]]**: definem contratos sem implementação (em linguagens como [[Java]] ou [[TypeScript]]).
	- **[[Composição]] vs [[Herança]]**: estratégias diferentes de reutilização de código.

- **Exemplos:**
	```python
	class Animal:
	    def __init__(self, nome):
	        self.nome = nome
	    def falar(self):
	        pass

	class Cachorro(Animal):
	    def falar(self):
	        return "Au au"

	cao = Cachorro("Rex")
	print(cao.falar())  # Output: Au au
	```

- **Vantagens e Desvantagens:**
	- **Vantagens:**
		- Melhor organização do código
		- Reutilização de componentes
		- Maior facilidade de manutenção e testes
	- **Desvantagens:**
		- Curva de aprendizado inicial
		- Pode gerar complexidade desnecessária em sistemas simples

- **Conteúdos relacionados:**
	- [[Encapsulamento]], [[Herança]], [[Polimorfismo]], [[Abstração]]
	- [[Princípios SOLID]]
	- [[Padrões de Projeto (Design Patterns)]]
	- [[Modelagem UML]]
	- [[Coesão]] e [[Acoplamento]]

---

## 🖊️ Citações

- "Objects are the natural way to model the world." – $Ref_1$ – p.27

---

## ❓Coluna de Perguntas

- O que diferencia uma classe de um objeto?
- Quais são os quatro pilares da POO e como se aplicam na prática?
- Quando usar composição em vez de herança?
- Como o polimorfismo contribui para a extensibilidade do código?
- Em que situações a POO pode ser inadequada?

---

## 🧠 Resumo

A Programação Orientada a Objetos é um paradigma que organiza o software em torno de objetos que interagem entre si. Utilizando os princípios de encapsulamento, herança, polimorfismo e abstração, a POO busca criar sistemas robustos, fáceis de manter e escaláveis. Embora amplamente adotada, seu uso deve ser feito com atenção à complexidade e ao domínio do problema.

---

## 🔄 Sugestão de Atividades

- Implementar um sistema de cadastro de alunos com herança e polimorfismo.
- Refatorar um código procedural para orientado a objetos.
- Estudar um padrão de projeto clássico (como Strategy ou Observer) e implementá-lo.
- Criar um diagrama UML para uma aplicação simples.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Software]]
- [[Design de Software]]
- [[Linguagens de Programação]]
- [[Desenvolvimento Orientado a Testes]]
- [[Arquitetura de Sistemas]]

---

## 🧩 Bibliografia

1. Livro: "Programação Orientada a Objetos com Python", Luiz Eduardo Borges.
2. Site: https://refactoring.guru/pt-br/oop
3. Repositório com exemplos: https://github.com/TheAlgorithms/Python/tree/master/object_oriented_programming

---
