## ❗Definição

O modelo Cascata (Waterfall) é uma metodologia de desenvolvimento de software linear e sequencial, onde cada fase do processo deve ser completamente finalizada e aprovada antes de se passar para a próxima. É como uma cachoeira fluindo para baixo: o progresso é unidirecional, com foco em planejamento detalhado inicial e pouca flexibilidade para mudanças ao longo do caminho.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
	- Serve para trazer estrutura e previsibilidade a projetos de software onde os requisitos são bem conhecidos desde o início, facilitando o controle de custos, prazos e qualidade em ambientes com pouca incerteza.

- **Como funciona:**
	- Divide o desenvolvimento em 6-7 fases fixas que fluem sequencialmente:
	 1. **Requisitos**: Coleta e documentação detalhada do que o software deve fazer.
	 2. **Design**: Criação de blueprints técnicos (arquitetura, interfaces, banco de dados).
	 3. **Implementação**: Codificação baseada no design.
	 4. **Verificação/Testes**: Testes rigorosos para encontrar defeitos.
	 5. **Deploy**: Implantação em produção.
	 6. **Manutenção**: Correções e atualizações pós-lançamento.
	- Cada fase produz entregáveis aprovados (ex: documento de requisitos) que servem de entrada para a próxima. Retorno às fases anteriores é raro e custoso.

- **História do Conceito:**
	- **1960s**: Origem informal em projetos da NASA e DoD (EUA) para gerenciar complexidade.
	- **1970**: Formalizado por Winston Royce em paper seminal, embora ele sugerisse iterações (ironicamente ignoradas).
	- **1979**: Adotado como padrão militar (DoD-2167A), popularizando globalmente.
	- **1980s-1990s**: Padrão da indústria para software corporativo e embedded.
	- **2000s**: Criticado pelo Manifesto Ágil; uso declina, mas persiste em setores regulados.

- **Tipos e Classificações:**
	- **Cascata Tradicional**: 7 fases clássicas (como descrito acima); mais documentação.
	- **Cascata Modificada**: Permite algumas revisões entre fases adjacentes; mais flexível.
	- **Cascata com Protótipos**: Inclui protótipos na fase de design para validação precoce.
	- **Sashimi**: Versão japonesa mais enxuta, com sobreposições mínimas de fases.

- **Exemplos:**
	- **Projeto: Sistema de folha de pagamento hospitalar**
	  - **Fase 1 - Requisitos**: Documento com 50 páginas especificando cálculo de horas extras.
	  - **Fase 2 - Design**: Diagrama ER para banco de dados:
	    ```
	    Funcionário ---(1:N)---> Holerite
	    Holerite -----(N:1)---> Turno
	    ```
	  - **Fase 3 - Implementação** (Python):
	    ```python
	    class Holerite:
	        def __init__(self, funcionario, horas_trabalhadas):
	            self.funcionario = funcionario
	            self.horas = horas_trabalhadas
	        
	        def calcular_salario(self):
	            salario_base = self.funcionario.salario_hora * 160  # mês padrão
	            horas_extras = max(0, self.horas - 160) * self.funcionario.salario_hora * 1.5
	            return salario_base + horas_extras
	    ```
	    *Explicação*: Código calcula salário + 50% para horas extras, baseado em requisitos aprovados.
	  - **Fase 4**: Testes com 100 cenários (normal, edge cases).
	  - **Fase 5**: Deploy em servidor hospitalar.
	
	- **Exemplo visual do fluxo**:
	  ```
	  Requisitos → Design → Código → Testes → Deploy → Manutenção
	     ↓          ↓        ↓       ↓        ↓         ↓
	  Documento  Blueprints Código  Relatório Binário  Tickets
	  ```

- **Vantagens e Desvantagens:**
	- **Vantagens**:
	  - Alta previsibilidade de cronograma e orçamento.
	  - Documentação completa facilita manutenção futura.
	  - Fácil gerenciamento (milestones claros).
	  - Ideal para equipes inexperientes.
	- **Desvantagens**:
	  - Inflexível: mudanças custam caro após design.
	  - Problemas descobertos tarde (após codificação).
	  - Risco alto se requisitos iniciais estiverem errados.
	  - Demorado para entregas (nada até o final).

- **Conteúdos relacionados:**
	- [[Ciclo de vida do software (SDLC)]] (modelo Cascata é um tipo específico).
	- [[V-Model]] (extensão do Cascata com foco em testes).
	- [[Documentação de Software]] (essencial no Cascata).
	- [[Análise de Requisitos]] (fase crítica inicial).

---

## 🖊️ Citações

- "Waterfall provides discipline but lacks adaptability." - Royce, 1970 - p.1
- "No project is a waterfall; they're all modified waterfalls." - Pressman, 2010 - p.67

---

## ❓Coluna de Perguntas

- Por que o modelo Cascata falha em 70% dos projetos com requisitos voláteis?
- Qual é o maior custo de uma mudança de requisito na fase de testes?
- Como o Cascata se compara ao Agile em termos de documentação produzida?
- Em que setores o Cascata ainda é o padrão dominante hoje?
- Qual artefato da fase de requisitos evita 40% dos defeitos downstream?
- Por que Royce sugeriu iterações, mas o modelo se tornou linear?
- Como adaptar Cascata para equipes híbridas (remoto + presencial)?

---

## 🧠 Resumo

O modelo Cascata é um processo linear de 6 fases (Requisitos → Design → Código → Testes → Deploy → Manutenção) para projetos com requisitos fixos. Criado em 1970 por Royce, brilha em previsibilidade e documentação, mas falha na flexibilidade e descoberta tardia de erros. Exemplo: sistema de folha de pagamento com cálculo de horas extras. Vantagens incluem controle total; desvantagens, rigidez cara. Ideal para saúde/finanças regulados, relaciona-se a SDLC e V-Model. Perguntas desafiam adaptações modernas.

---

## 🔄 Sugestão de Atividades

- **Criar template Cascata**: No Obsidian, faça um diagrama Mermaid de todas as fases para um app To-Do.
  ```mermaid
  graph TD
  A[Requisitos] --> B[Design]
  B --> C[Código]
  C --> D[Testes]
  D --> E[Deploy]
  E --> F[Manutenção]
  ```
- **Simular projeto completo**: Desenvolva um conversor de temperatura seguindo TODAS as fases, documentando cada uma.
- **Análise de falha**: Estude um case real (ex: Healthcare.gov) e identifique onde Cascata falhou.
- **Comparação prática**: Implemente a MESMA feature (login) em Cascata vs Agile, cronometrando tempo total.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Ciclo de vida do software (SDLC)]]: Cascata é o modelo linear clássico.
- [[Engenharia de Requisitos]]: Fase mais crítica no Cascata.
- [[Gerenciamento de Projetos Tradicional]]: PMBOK alinhado ao Cascata.
- [[Testes de Caixa Branca/Preta]]: Essenciais nas fases de verificação.
- [[Documentação Técnica]]: 60% do esforço no Cascata.

---

## 🧩 Bibliografia

1. **Livro**: "Software Engineering: A Practitioner's Approach" - Roger S. Pressman (Capítulo 2)
2. **Site**: [https://www.guru99.com/software-development-life-cycle-tutorial.html](https://www.guru99.com/software-development-life-cycle-tutorial.html)
3. **Repositório com exemplos**: [https://github.com/topics/waterfall-model](https://github.com/topics/waterfall-model) (templates e casos reais)
