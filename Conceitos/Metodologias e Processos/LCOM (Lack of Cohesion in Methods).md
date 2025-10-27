
## ❗Definição

LCOM (Falta de Coesão de Métodos) é uma métrica usada para medir o quão bem os métodos de uma classe estão relacionados entre si. Ou seja, avalia se os métodos trabalham com os mesmos atributos da classe. Se a maioria dos métodos utiliza os mesmos atributos, a coesão é alta (bom sinal); se os métodos operam sobre diferentes subconjuntos de atributos, a coesão é baixa (mau sinal), sugerindo que a classe pode estar fazendo coisas demais.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
	- LCOM define o nível de coesão de [[Programação Orientada a Objetos (POO)|códigos orientados a objetos]], indicando a qualidade do código.
	- Esse parâmetro é útil para se saber o quanto um código é fiel ao [[Single Responsibility Principle (SRP)]], significando o quanto o código é limpo e sustentável.
	- Ajuda a identificar classes que deveriam ser dividas para melhorar a manutenibilidade, reutilização e legibilidade do código.

- Como funciona:
	- O LCOM quantifica o nível de coesão de um código analisando os relacionamentos entre os métodos e atributos dentro de uma classe. Normalmente feito seguindo as seguintes etapas:
		1. **Identificar os Métodos e Atributos:** Inicia-se listando todos os métodos e atributos da classe analisada.
		2. **Determinar as Relações entre os Métodos e Atributos:** Identifica quais métodos acessam quais atributos. Um método é considerado relacionado a um atributo se ele usa esse atributo.
		3. Avaliar Métodos Pares: Comparar cada par de métodos para  ver se eles compartilham ao menos um atributo.
		4. Calcular LCOM:
			- Calcular o numero de métodos pares que não compartilham nenhum atributo.
			- Calcular o número de métodos pares que compartilhar ao menos um atributo.
			- O valor LCOM é a diferença entre o número de métodos pares que não compartilham atributos e o número que compartilham. Se o valor for negativo, então LCOM é atribuído como 0.
	- **LCOM Alto:** Indica que o código possui baixa coesão, o que significa que os métodos das classes não são bem relacionados e muito provavelmente desempenham diversas tarefas distintas. Isso também sugere que o código viola o SRP e que deve ser refatorado.
	- **LCOM Baixo:** Indica que o código possui alta coesão, o que sugere que os métodos das classes são fortemente relacionados e muito provavelmente desempenham uma única, tarefa focada, e portanto aderindo ao SRP.

- **História do Conceito:**
	 - Criado por Chidamber e Kemerer nos anos 90.
	 - Faz parte do conjunto de métricas CK para medir qualidade de software Orientado a Objetos.
	 - Evoluiu ao longo dos anos com diferentes variantes: LCOM1, LCOM2, LCOM3, etc.

- **Tipos e Classificações:**
	- **LCOM1**: Compara pares de métodos quanto ao compartilhamento de atributos.
	- **LCOM2**: Mede número de atributos não compartilhados por pares de métodos.
	- **LCOM3**: Usa um grafo para representar conexões entre métodos.
	- **LCOM4**: Conta o número de componentes conectados no grafo dos métodos.

- Exemplos:
	```java
	public class ExampleClass {  
		private int A1;  
		private int A2;  
		private int A3;  
		  
		public void M1() {  
			A1 = 5;  
			A2 = 10;  
		}  
		  
		public void M2() {  
			A2 = 15;  
			A3 = 20;  
		}  
		
		public void M3() {  
			A3 = 25;  
		}
	}
	```
	- Nessa classe:
		- Atributos: `A1, A2, A3`
		- Métodos: `M1, M2, M3`
	- Relacionamentos:
		- `M1` usa `A1, A2`
		- `M2` usa `A2, A3`
		- `M3` usa `A3`
	- Métodos Pares:
		- `M1, M2`: Compartilham `A2` (coesivos)
		- `M1, M3`: Não compartilham atributos (não coesivos)
		- `M2, M3`: Compartilham `A3` (coesivo)
	- Cálculo:
		- Pares não coesivos: 1 (`M1, M3`)
		- Pares coesivos: 2 (`M1, M2` e `M2, M3`)
		LCOM = 1–2 = -1, que é atribuído como 0.

- Vantagens e Desvantagens:
	- ✅ Ajuda a detectar classes que violam o SRP.
    - ✅ Facilita refatorações orientadas à uma melhor coesão.
    - ❌ Pode gerar falsos positivos em classes de coordenação ou controladoras.
    - ❌ Métricas diferentes (LCOM1 a LCOM4) podem gerar valores distintos.

- **Conteúdos relacionados:**
	- [[Coesão]]
	- [[Single Responsibility Principle (SRP)]]
    - [[Métricas CK]]
    - [[Programação Orientada a Objetos (POO)]]
    - [[Refatoração]]


---

## 🖊️ Citações

 - "LCOM é uma medida de quanto os métodos de uma classe estão relacionados entre si." - _Chidamber & Kemerer_

---
## ❓Coluna de Perguntas

- O que a métrica LCOM mede exatamente?
	- Mede o nível de relação entre os métodos e os atributos de uma classe, indicando o quão coesa ela é. Um baixo grau de coesão pode indicar que a classe possui múltiplas responsabilidades e deve ser refatorada.
- Qual a diferença entre LCOM1 e LCOM4?
	- LCOM1 compara pares de métodos para verificar se compartilham atributos. Já o LCOM4 utiliza grafos, onde métodos são nós conectados por arestas quando compartilham atributos; o número de componentes conectados indica o grau de coesão — quanto maior o número, menor a coesão.
- Como interpretar um valor alto de LCOM?
	- Um valor alto de LCOM indica alto número de diferentes responsabilidades para uma classe, ferindo o SRP e indicando baixa coesão.
- Quando uma classe com alto LCOM deve ser refatorada?
	- Quando a classe apresenta múltiplas responsabilidades distintas, identificadas por um alto valor de LCOM, é indicado dividi-la em classes menores, cada uma focada em uma responsabilidade específica.
- Qual relação entre LCOM e o princípio SRP?
	- O LCOM mede o foco da classe em suas responsabilidades. Um alto LCOM indica que a classe possui muitas responsabilidades distintas, o que viola o SRP, que afirma que uma classe deve ter apenas uma única responsabilidade clara.
- Em quais situações um LCOM alto pode ser aceitável?
	- Em classes de coordenação ou controle (como controllers em MVC), pode haver muitos métodos que manipulam diferentes atributos, o que resulta em um LCOM alto. Mesmo assim, a classe pode ser semanticamente coesa, pois cumpre uma única responsabilidade de orquestração.

---

## 🧠 Resumo

LCOM (Falta de Coesão de Métodos) é uma métrica fundamental para avaliar a coesão de classes em projetos orientados a objetos. Através da análise de quais atributos são usados por quais métodos, é possível verificar se a classe está coesa ou desempenhando múltiplas responsabilidades. Diversas variações da métrica permitem análises mais complexas, e sua interpretação auxilia diretamente no processo de refatoração e melhoria do design de software.

---

## 🔄 Sugestão de Atividades

- Implementar uma classe com coesão alta e outra com coesão baixa e comparar os valores de LCOM.
- Aplicar ferramentas de análise estática (ex: SonarQube) para calcular LCOM em projetos reais.
- Refatorar classes com LCOM alto e avaliar melhoria na clareza do código.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Software]]
- [[Métricas de Qualidade de Software]]
- [[Manutenção de Software]]
- [[Refatoração de Código]]

---

## 🧩 Bibliografia

1. Livro: _Object-Oriented Metrics in Practice_, Michele Lanza
2. Site: https://medium.com/@suraif16/lack-of-cohesion-in-methods-265a9a26fd66
3. Repositório com exemplos: https://github.com/mauricioaniche/ck

---
