## ❗Definição

TCC (Tight Class Cohesion) e LCC (Loose Class Cohesion) são métricas utilizadas para avaliar o grau de coesão de uma classe em programação orientada a objetos. Em termos simples, elas ajudam a medir o quanto os métodos de uma classe estão relacionados entre si por meio do uso de atributos da classe. Essas métricas são utilizadas para identificar se uma classe está bem definida ou se está fazendo coisas demais (baixa coesão), o que pode indicar a necessidade de refatoração. O LCC define o quão conectada totalmente está uma classe, e o TCC define a densidade de conexões da classe.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
	- Avaliar o grau de coesão interna de uma classe, identificando se seus métodos estão fortemente relacionados e se a classe está coesa.
	- Ajudar a detectar *[[Code Smells|code smells]]* como classes com baixa coesão e possível violação do princípio da responsabilidade única (SRP).

- Como funciona:
	- **TCC (Tight Class Cohesion):** Proporção entre o número de pares de métodos que compartilham pelo menos um atributo e o total de pares possíveis.
		- Fórmula:  
		```TCC = (número de pares de métodos que compartilham atributos) / (total de pares possíveis)```
	- **LCC (Loose Class Cohesion):** Similar ao TCC, mas considera também os métodos que compartilham atributos de forma indireta (por exemplo, por outro método).
		- Fórmula:  
		```LCC = (pares de métodos conectados direta ou indiretamente) / (total de pares possíveis)```
	- Quanto maiores tanto o TCC quanto o LCC, maior é o nível de coesão da classe.
	- Valores Referência:
		- TCC<0.5 e LCC<0.5 indicam baixa coesão.
		- LCC=0.8 representa um classe consideravelmente coesiva.
		- TCC=LCC=1 é o valor máximo de coesão.


- **História do Conceito:**
	- Década de 1990: Surgimento das métricas de qualidade para orientação a objetos.
	- Propostas inicialmente por pesquisadores como Briand, Daly e Wüst para melhorar a manutenibilidade de software.
	- Tornaram-se parte do conjunto padrão de métricas em engenharia de software orientada a objetos.

- **Tipos e Classificações:**
	- **TCC (Alta Coesão Estrita):** Foca em conexões diretas entre métodos.
	- **LCC (Coesão Solta):** Permite conexões indiretas, sendo mais permissiva.

- Exemplos:
	```java
	class Exemplo {
	    int x, y;

	    void metodoA() {
	        x = 10;
	    }

	    void metodoB() {
	        y = 20;
	    }

	    void metodoC() {
	        int z = x + y;
	    }
	}
	```
	- Pares de métodos:
	  - A e B: não compartilham atributos ⇒ não coesos.
	  - A e C: compartilham `x` ⇒ coesos.
	  - B e C: compartilham `y` ⇒ coesos.
	- Total de pares possíveis: 3.
	- Pares coesos (A-C, B-C): 2.
	- **TCC = 2 / 3 ≈ 0.66**

- Vantagens e Desvantagens:
	- ✅ Ajuda na identificação de classes com baixa responsabilidade única.
	- ✅ Facilita refatorações e melhora o design do software.
	- ❌ Pode ser difícil de calcular manualmente em sistemas grandes.
	- ❌ Nem sempre uma coesão baixa significa que há um problema — contexto importa.

- **Conteúdos relacionados:**
	- [[Coesão]]
	- [[Single Responsibility Principle (SRP)]]
    - [[Métricas CK]]
    - [[Programação Orientada a Objetos (POO)]]
    - [[Refatoração]]

---

## 🖊️ Citações

- "TCC and LCC metrics aim to quantify how cohesive the methods of a class are based on their use of class-level attributes." – $Briand et al.$ – p.123  
- "High cohesion is desirable because it indicates that the class has a well-defined responsibility." – $Martin, R.C.$ – p.87

---

## ❓Coluna de Perguntas

- O que é considerado um bom valor de TCC e LCC?
	- Valores de TCC e LCC próximos de 1 indicam que a classe possui alta coesão, ou seja, seus métodos compartilham muitos atributos entre si. Em geral, valores acima de 0.8 são considerados bons, mas o ideal depende do contexto do projeto. Valores muito altos podem indicar uma classe muito densa, dificultando a separação de responsabilidades.
- Qual a diferença prática entre TCC e LCC?
	- A diferença prática é que o TCC considera apenas os pares de métodos que compartilham diretamente atributos da classe, enquanto o LCC também contabiliza conexões indiretas, ou seja, quando métodos estão conectados por meio de outros métodos que compartilham atributos. Por isso, o LCC é sempre igual ou maior que o TCC.
- É possível ter TCC = 0 e LCC > 0?
	- Sim, é possível. Isso acontece quando não há pares de métodos que compartilham atributos diretamente (TCC = 0), mas existem cadeias de conexão indireta entre métodos que compartilham atributos com intermediários (o que o LCC considera).
- Como essas métricas se relacionam com SRP?
	- O SRP afirma que uma classe deve ter uma única responsabilidade. TCC e LCC ajudam a identificar violações desse princípio: classes com baixa coesão (valores baixos de TCC/LCC) tendem a ter múltiplas responsabilidades, indicando que talvez precisem ser divididas ou refatoradas.
- Como ferramentas automáticas calculam essas métricas?
	- Ferramentas automáticas analisam o código-fonte da classe para mapear quais atributos são acessados por quais métodos. A partir dessa análise, constroem uma matriz de acessos e identificam pares de métodos que compartilham atributos direta ou indiretamente. Usam esses dados para calcular TCC e LCC conforme suas fórmulas.

---

## 🧠 Resumo

TCC e LCC são métricas utilizadas para mensurar o grau de coesão de uma classe com base no compartilhamento de atributos entre seus métodos. TCC mede conexões diretas, enquanto LCC considera também conexões indiretas. Altos valores indicam boa coesão, sugerindo que a classe tem uma responsabilidade bem definida. Elas ajudam a guiar refatorações e melhorar o design orientado a objetos.

---

## 🔄 Sugestão de Atividades

- Analisar uma classe de um projeto pessoal e calcular TCC e LCC manualmente.
- Utilizar uma ferramenta de análise estática (como SonarQube ou Understand) para extrair essas métricas automaticamente.
- Refatorar uma classe com baixa coesão e reavaliar TCC/LCC.
- Implementar uma função simples que calcula TCC a partir da representação dos métodos e atributos.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Software]]
- [[Métricas de Qualidade de Software]]
- [[Manutenção de Software]]
- [[Refatoração de Código]]

---

## 🧩 Bibliografia

1. Livro: *Object-Oriented Software Metrics* – Briand, Daly & Wüst  
2. Site: [SonarQube](https://www.sonarsource.com/products/sonarqube/)  
3. 3. Repositório com exemplos: https://github.com/mauricioaniche/ck

---
