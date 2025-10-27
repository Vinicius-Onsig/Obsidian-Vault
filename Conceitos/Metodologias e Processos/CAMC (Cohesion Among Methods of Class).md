## ❗Definição

CAMC (Cohesion Among Methods of Class) é uma métrica que avalia o quanto os métodos de uma classe compartilham os mesmos parâmetros formais. Em outras palavras, ela mede a similaridade de assinatura entre os métodos, considerando que, quanto mais parâmetros comuns os métodos têm, maior é a coesão da classe. É uma forma de verificar se os métodos estão trabalhando em torno de um mesmo conjunto de dados.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
	- Avaliar a coesão de uma classe com base na similaridade entre os parâmetros formais dos métodos.
	- Ajudar a identificar se os métodos da classe estão tratando aspectos relacionados ou completamente distintos.

- Como funciona:
	- Analisa os parâmetros formais de cada método da classe.
	- Calcula a média da interseção de parâmetros entre os métodos e normaliza pelo número total de parâmetros distintos.
	- A fórmula considera a soma da interseção dos parâmetros dos métodos com o total de parâmetros únicos declarados.
		```text
		CAMC = (1 / m) * Σ (|P_i ∩ P| / |P|), para i = 1 até m
		```
		- Onde:
			- `m`: número de métodos
			- `P_i`: conjunto de parâmetros do método i
			- `P`: união de todos os parâmetros da classe

- **História do Conceito:**
	- Proposto por Chidamber e Kemerer na década de 1990.
	- Parte do conjunto de métricas CK, um dos primeiros e mais influentes modelos de métricas para POO.
	- Focado em fornecer indicadores quantitativos de qualidade de classes.

- Exemplos:
	```java
	class Calculadora {
	    int somar(int a, int b) { return a + b; }
	    int subtrair(int a, int b) { return a - b; }
	    int multiplicar(int a, int b) { return a * b; }
	    int dividir(int a, int b) { return a / b; }
	}
	```
	- Todos os métodos compartilham os mesmos parâmetros (`a`, `b`), logo:
		- Conjunto total de parâmetros P = {a, b}
		- Todos os métodos têm P_i = {a, b}
		- CAMC = 1.0 (coesão total)

- Vantagens e Desvantagens:
	- ✅ Fácil de entender e implementar.
	- ✅ Útil para detectar classes com métodos sem relação entre si.
	- ❌ Pode ser enganosa se os métodos usam atributos internos em vez de parâmetros.
	- ❌ Não considera atributos de instância — apenas parâmetros formais.

- **Conteúdos relacionados:**
	- [[Coesão]]
	- [[Single Responsibility Principle (SRP)]]
    - [[Métricas CK]]
    - [[Programação Orientada a Objetos (POO)]]
    - [[Refatoração]]

---

## 🖊️ Citações

- "CAMC measures how uniformly the parameters are used among methods, helping to assess whether the methods work on similar data." – $Chidamber\ \&\ Kemerer$ – p.111

---

## ❓Coluna de Perguntas

- O que CAMC mede de diferente em relação a TCC e LCC?
	- CAMC mede o grau de coesão com base na quantidade de atributos da classe acessados pelos métodos, enquanto TCC e LCC focam em quantos pares de métodos compartilham atributos. Ou seja, CAMC avalia a coesão entre métodos de forma agregada, não relacional como TCC/LCC.
- CAMC é afetada por atributos da classe?
	- Sim. O CAMC é diretamente afetado pelos atributos da classe acessados pelos métodos. Ele mede o quanto os métodos compartilham o uso desses atributos, refletindo o nível de coesão da classe.
- Quais os limites ideais para o valor do CAMC?
	- Valores mais próximos de 1 são ideias para se assumir uma boa coesão, mas não são definitivos, visto que a definição da coesão pode variar dependendo do contexto.
- Quando o CAMC pode gerar resultados enganosos?
	- CAMC pode gerar resultados enganosos quando os métodos utilizam atributos de forma indireta (como por chamadas a outros métodos) ou se os métodos acessam atributos que não são representativos da lógica principal da classe, inflando artificialmente o valor da métrica.
- CAMC pode ser aplicado em linguagens funcionais?
	- Não. CAMC é uma métrica específica para orientação a objetos, pois depende da análise do uso de atributos por métodos dentro de uma classe. Linguagens funcionais, por sua natureza, não possuem essa estrutura, o que inviabiliza a aplicação direta da métrica.

---

## 🧠 Resumo

CAMC é uma métrica de coesão que mede o quanto os métodos de uma classe compartilham os mesmos parâmetros formais. É útil para identificar métodos que operam sobre os mesmos dados e, portanto, fazem parte de uma mesma responsabilidade. Apesar de simples, não considera atributos da classe, o que limita sua aplicabilidade em alguns contextos. É uma das métricas propostas por Chidamber e Kemerer para avaliação de qualidade em orientação a objetos.

---

## 🔄 Sugestão de Atividades

- Calcular manualmente o CAMC de classes em um projeto.
- Criar exemplos com diferentes assinaturas de métodos e comparar o CAMC.
- Refatorar uma classe para aumentar o valor do CAMC, agrupando métodos semelhantes.
- Implementar um script simples que calcula o CAMC a partir de código-fonte Java.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Software]]
- [[Métricas de Qualidade de Software]]
- [[Manutenção de Software]]
- [[Refatoração de Código]]

---

## 🧩 Bibliografia

1. Livro: *A Metrics Suite for Object-Oriented Design* – Chidamber & Kemerer (1994)  
2. Site: [CK Metrics](https://www.aivosto.com/project/help/pm-oo-ck.html)  
3. Repositório com exemplos: [https://github.com/mauricioprado00/ck-metrics-analyzer](https://github.com/mauricioprado00/ck-metrics-analyzer)

---
