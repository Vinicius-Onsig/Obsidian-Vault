## ❗Definição

O **Teste de Software** é o processo sistemático de verificar se um sistema de software ou um de seus componentes funciona corretamente e atende aos requisitos especificados. Em essência, é uma investigação para fornecer informações sobre a qualidade do produto, procurando ativamente por _defeitos_ (bugs) — situações onde o comportamento real do software difere do comportamento esperado — e garantindo que o software está pronto para o uso pretendido.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
    - **Para que serve:**
        - Encontrar defeitos (bugs) e falhas (erros em produção) o mais cedo possível.
        - Avaliar se o software atende aos requisitos funcionais e não funcionais (como desempenho, segurança e usabilidade).
        - Aumentar a confiança na qualidade do software.
        - Fornecer informações sobre o nível de risco do produto (se está pronto ou não para ser lançado).
        - Prevenir defeitos futuros através da análise dos resultados dos testes e melhoria dos processos de desenvolvimento.

- Como funciona:
    - **Descrição de como funciona o conceito e/ou como é implementado:**
        - O processo de teste geralmente segue um ciclo:
            1. **Planejamento:** Definir o escopo, objetivos, estratégia, recursos e cronograma.
            2. **Análise e Design de Teste:** Identificar as condições de teste (o que testar) e projetar os casos de teste (como testar).
            3. **Implementação e Execução:** Preparar o ambiente de teste, desenvolver scripts e executar os testes.
            4. **Avaliação dos Critérios de Saída e Relatório:** Comparar resultados reais com esperados, registrar defeitos e relatar o status da atividade.
            5. **Atividades de Encerramento:** Arquivar artefatos de teste, analisar lições aprendidas e fechar o projeto.
        - Pode ser implementado manualmente ou, mais frequentemente e eficientemente, de forma **automatizada** (escrita de código para testar outro código).

- **História do Conceito:**
    - **Décadas de 1950-1970:** Foco primário na _depuração_ (debugging) do código. O teste era visto principalmente como prova de que o código funcionava.
    - **Década de 1970:** O foco muda de _provar a correção_ para _encontrar defeitos_. **Glenford J. Myers** populariza essa ideia. O teste começa a ser reconhecido como uma atividade destrutiva (no bom sentido).
    - **Década de 1980:** Surgimento do conceito de **Garantia da Qualidade (QA)**, expandindo o foco para prevenir defeitos durante todo o ciclo de desenvolvimento, não apenas encontrá-los.
    - **Década de 1990:** Crescimento de metodologias e padrões formais (IEEE 829). Introdução do teste automatizado e ferramentas dedicadas.
    - **Anos 2000 em diante:** Forte integração do teste em metodologias **Ágeis** (Scrum, XP) e práticas de **DevOps** (Integração Contínua/Entrega Contínua - CI/CD). O teste se torna uma atividade contínua (Shifting Left).

- **Tipos e Classificações:**
    - O teste pode ser classificado em diferentes níveis e tipos:
        - **Níveis de Teste (The Test Pyramid - Pirâmide de Teste):**
            - **Teste Unitário (Unit Test):**
                - **Notas:** Testa a menor parte isolável do código (uma função, método, classe). Realizado tipicamente pelo desenvolvedor. São rápidos de executar e fáceis de automatizar. Servem como documentação e regresso.
            - **Teste de Integração (Integration Test):**
                - **Notas:** Testa como diferentes unidades/componentes (ex: um módulo de backend e o banco de dados) interagem entre si. Garante que os "conectores" funcionam.
            - **Teste de Sistema (System Test):**
                - **Notas:** Testa o sistema completo e integrado para verificar se ele atende aos requisitos funcionais e não funcionais, operando como o usuário faria.
            - **Teste de Aceitação (Acceptance Test - UAT):**
                - **Notas:** Teste final para confirmar se o sistema atende às necessidades do usuário/cliente (o "Porquê").
        - **Tipos Funcionais e Não Funcionais:**
            - **Funcional:** Testa o que o sistema _faz_ (Teste de Regressão, Teste de Fumaça, Teste de Sanidade).
            - **Não Funcional:** Testa a _qualidade_ e _desempenho_ do sistema (Teste de Desempenho, Carga, Estresse, Usabilidade, Segurança, Compatibilidade).

- Exemplos:
    - **Teste Unitário em Python (usando `unittest`):**
```python
     # Arquivo: calc.py
     def somar(a, b):
     	return a + b
    
     # Arquivo: test_calc.py
     import unittest
     from calc import somar
    
     class TestSomar(unittest.TestCase):
     	def test_soma_positivos(self):
     		# Verifica se 5 + 3 é igual a 8
     		self.assertEqual(somar(5, 3), 8)
    
     	def test_soma_negativos(self):
     		# Verifica se -1 + -1 é igual a -2
     		self.assertEqual(somar(-1, -1), -2)
    
     # Explicação:
     # Este é um Teste Unitário que verifica o comportamento de uma única função (somar) 
     # em diferentes cenários (entradas positivas e negativas), garantindo que ela 
     # sempre retorne o resultado esperado.
    ```

- Vantagens e Desvantagens:
    - **Vantagens:**
        - Redução de custos (encontrar defeitos cedo é muito mais barato).
        - Melhoria da qualidade do produto e satisfação do cliente.
        - Maior confiança na implementação de mudanças (Refatoração, novas funcionalidades).
        - Suporte à documentação e ao entendimento do código.
    - **Desvantagens:**
        - Custo inicial e tempo gasto na escrita, manutenção e execução dos testes.
        - Risco de ter muitos testes "fracos" ou repetitivos (baixa cobertura/valor).
        - Necessidade de ambientes de teste controlados.
- **Conteúdos relacionados:**
    - [[Qualidade de Software]]
    - [[Garantia da Qualidade (QA)]]
    - [[Integração Contínua (CI)|Integração Contínua]] e [[Entrega Contínua (CD)|Entrega Contínua]] (CI/CD)
    - [[Desenvolvimento Orientado a Testes (TDD)]]
    - [[Metodologias Ágeis (Agile)]] ([[Scrum]], [[Kanban]])

- **Aprofundamento:**
    - [[Técnicas de Design de Teste]] (Ex: [[Particionamento de Equivalência]], [[Análise de Valor Limite]])
    - [[Métricas de Teste]] (Ex: [[Cobertura de Código]], [[Densidade de Defeitos]])
    - Ferramentas de Automação de Teste (Ex: [[Selenium]], [[Cypress]], [[JUnit]], [[Pytest]])

---

## 🖊️ Citações

 - "Teste é o processo de executar um programa com a intenção de encontrar erros." - **Glenford J. Myers** - The Art of Software Testing (A Arte do Teste de Software)

- "Se você não tem certeza se o seu sistema funciona, então ele não funciona." - Autor Desconhecido (Filosofia do Teste)

---

## ❓Coluna de Perguntas

- Qual é a diferença fundamental entre Teste de Software e Depuração (Debugging)?
- O que significa "Shift Left" no contexto de Teste e por que é importante?
- Como a _Pirâmide de Teste_ se relaciona com o custo e a velocidade da execução dos testes?
- O que é o _Teste de Regressão_ e quando ele deve ser executado?
- Qual é o papel de um Desenvolvedor (Dev) versus um Engenheiro de Qualidade (QA) no processo de teste em um time Ágil?
- Quais são os riscos de ter 100% de cobertura de código?
- Qual a importância dos _Testes Não Funcionais_ (como de Desempenho e Segurança)?

---

## 🧠 Resumo

O Teste de Software é uma disciplina essencial na Engenharia de Software, cujo principal objetivo é _encontrar defeitos_ e _avaliar a qualidade_ de um sistema, aumentando a confiança em sua prontidão para o uso. O teste ocorre em diversos níveis (Unitário, Integração, Sistema, Aceitação) e tipos (Funcional e Não Funcional). Historicamente evoluiu da simples depuração para uma atividade proativa e contínua (incorporada em CI/CD e Agile), onde a automação e o "Shift Left" são práticas chave. Sua importância reside na redução de custos por encontrar falhas precocemente e na entrega de um produto robusto e que atenda às expectativas do usuário.

---

## 🔄 Sugestão de Atividades

- **Prática de TDD:** Escolha uma função simples (ex: calculadora, validador de CPF) e implemente-a usando o ciclo **Vermelho-Verde-Refatorar** do TDD (escreva o teste que falha, escreva o código que passa, refatore).
- **Mapeamento de Teste:** Escolha um aplicativo que você usa e tente mapear, em tópicos, quais seriam os **Testes de Aceitação** e **Testes Não Funcionais** importantes para ele.
- **Ferramenta de Automação:** Instale uma ferramenta de teste de unidade para a linguagem que você usa (ex: Jest para JS, JUnit para Java, Pytest para Python) e crie 5 testes unitários para um projeto existente.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Engenharia de Requisitos]]
- Modelos de Processo de Software (Ex: [[V-Model]], [[Espiral]])
- [[Gerenciamento de Defeitos]]
- [[Desenvolvimento de Software]]

---

## 🧩 Bibliografia

1. Livro: The Art of Software Testing (A Arte do Teste de Software) - Glenford J. Myers
2. Site: International Software Testing Qualifications Board (ISTQB) - Corpo de conhecimento formal sobre teste.
3. Repositório com exemplos: Repositórios de código abertos que utilizam TDD ou Testes Unitários/Integração (Ex: Projetos populares no GitHub).

