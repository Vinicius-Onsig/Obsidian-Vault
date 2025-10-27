## ❗Definição

Manutenção de Software é o conjunto de atividades realizadas em um sistema de software _após_ ele ter sido entregue e estar em uso (ou em produção). Contradizendo o senso comum, não se resume apenas a corrigir erros (bugs). Envolve a modificação do produto de software para corrigir falhas, adaptar-se a novos ambientes ou requisitos (legais, de negócios, etc.), evoluir com a adição de novas funcionalidades e melhorar seu desempenho ou estrutura interna (qualidade do código). É um processo contínuo que garante a longevidade, relevância e eficácia do software ao longo de seu ciclo de vida.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
    - Garantir que o software continue funcionando corretamente (corrigindo bugs).
    - Manter o software relevante e útil, adaptando-o a mudanças no ambiente (sistema operacional, hardware, regulamentações) e nas necessidades dos usuários/negócio.
    - Aumentar a vida útil do sistema.
    - Melhorar a qualidade e o desempenho do software.

- Como funciona:
    - A manutenção é tipicamente iniciada após a implantação do sistema (embora a _preparação_ para a manutenção comece no desenvolvimento).
    - Após a entrega do sistema, cria-se um **ciclo de manutenção**, que inclui:
		1. **Identificação** do problema ou necessidade de mudança.
		2. **Análise de impacto** da alteração no código e na arquitetura.
		3. **Implementação** da modificação.
		4. **Testes de regressão** para garantir que nada foi quebrado.
		5. **Liberação de uma nova versão** do software.
    - O processo envolve entender o código e a documentação existentes, planejar a mudança, implementar a modificação, testar exaustivamente (incluindo testes de regressão) e, finalmente, implantar a nova versão.
    - A dificuldade é frequentemente amplificada por falta de documentação, código mal estruturado (_"spaghetti code"_) ou equipes de manutenção diferentes das equipes de desenvolvimento. Ferramentas de controle de versão (como Git) são cruciais para rastrear e gerenciar as alterações.

- **História do Conceito:**
    - **Décadas de 50/60:** Foco primário no hardware. O software era frequentemente visto como algo secundário e descartável.
    - **Crise do Software (finais de 60/70):** O custo e a dificuldade de manter sistemas existentes tornaram-se evidentes. Percebeu-se que a maior parte do custo total de um sistema estava na sua manutenção.
    - **Década de 80:** Consolidação da Engenharia de Software como disciplina. Os tipos de manutenção (Corretiva, Adaptativa, Evolutiva/Perfectiva) são formalmente definidos.
    - **Anos 2000 em diante:** O foco em manutenibilidade (capacidade de manutenção) é intensificado. Surgimento e popularização de práticas como **DevOps**, **Refatoração** e a importância do código limpo (_Clean Code_) e arquiteturas modulares para facilitar a manutenção.

- **Tipos e Classificações:**
    - **Manutenção Corretiva:**
        - Focada em corrigir defeitos, bugs ou falhas descobertas após a implantação do sistema. É reativa, agindo em resposta a um problema relatado.
    
	- **Manutenção Adaptativa:**
        - Necessária para adaptar o software a alterações no ambiente externo, como:
            - Mudanças de sistema operacional (ex: uma nova versão do Windows/Linux/iOS).
            - Atualizações de hardware ou de software de terceiros (ex: um novo driver, uma nova versão de uma API, mudança na base de dados).
            - Mudanças em leis e regulamentações (ex: GDPR, LGPD, novas regras fiscais).

	- **Manutenção Evolutiva (ou Perfectiva):**
        - Adiciona novas funcionalidades, aprimora as funcionalidades existentes, ou atende a novos requisitos de negócio solicitados pelos usuários ou partes interessadas. É a forma mais visível de manutenção, pois entrega valor de negócio.

    - **Manutenção Preventiva (ou Perfectiva no sentido de melhoria interna):**
        - Modificações feitas para melhorar a manutenibilidade, confiabilidade ou eficiência futura do sistema, mesmo que não haja um defeito visível ou uma mudança externa urgente. Envolve:
            - **Refatoração:** Reestruturar o código sem mudar seu comportamento externo, melhorando sua legibilidade e arquitetura.
            - Atualização de bibliotecas internas para evitar futura obsolescência.
            - Melhoria na documentação ou nos testes.

- Exemplos:
    - **Corretiva:** Um usuário relata que, ao tentar salvar um formulário específico, o sistema trava. O desenvolvedor localiza o erro no código e aplica um _patch_ (correção).
    - **Adaptativa:** O governo emite uma nova regra fiscal que exige um campo adicional no cálculo de impostos. O sistema de faturamento é atualizado para se adequar à nova lei.
    - **Evolutiva:** O cliente solicita a inclusão de um recurso de exportação de relatórios para o formato PDF, que antes só existia para CSV.

- Vantagens e Desvantagens:
	- **Vantagens:**
		- **Longevidade:** Estende a vida útil do software, protegendo o investimento inicial.
		- **Segurança:** Garante que o software se mantenha seguro contra novas ameaças e vulnerabilidades.
		- **Satisfação do Usuário:** Sistemas que evoluem e corrigem problemas mantêm os usuários satisfeitos e alinhados às necessidades do negócio.
		- **Alinhamento:** Adapta o sistema às mudanças no ambiente e no negócio, mantendo sua relevância.
	- **Desvantagens:**
		- **Custo Elevado:** Frequentemente, mais de 50% do custo total do ciclo de vida do software é gasto em manutenção.
		- **Sistemas Legados:** A manutenção de sistemas antigos, mal documentados ou escritos em tecnologias obsoletas é extremamente difícil e arriscada.
		- **Risco de Regressão:** Qualquer alteração pode introduzir novos bugs em funcionalidades que antes estavam funcionando (efeito colateral indesejado).
		- **Má-Fama:** A manutenção é, por vezes, vista como um trabalho menos "glamouroso" ou de menor prestígio, dificultando a atração de talentos.

- **Conteúdos relacionados:**
    - [[Engenharia de Requisitos]] (Requisitos de Manutenibilidade)
    - [[Teste de Regressão]]
    - [[Refatoração de Código]]
    - [[Sistemas Legados]]
    - [[Ciclo de vida do software (SDLC)]]

- **Aprofundamento:**
    - Estudar as **[[Métricas de Manutenibilidade]]** (como _[[Cyclomatic Complexity]]_, _[[Cohesion]]_ e _[[Coupling]]_).
    - Pesquisar sobre a **Engenharia Reversa** e **Reengenharia de Software** (aplicadas em sistemas legados).

---

## 🖊️ Citações

 - "A manutenção é o pesadelo da Engenharia de Software." - _Não se atribui a um único autor, mas reflete uma percepção comum do alto custo e complexidade da fase._

---

## ❓Coluna de Perguntas

- Qual é a diferença crucial entre Manutenção Evolutiva e Manutenção Adaptativa?
- Como a falta de documentação afeta o custo e o tempo da manutenção corretiva?
- O que é o _Teste de Regressão_ e por que ele é indispensável na fase de manutenção?
- Cite um exemplo de Manutenção Preventiva (Refatoração) e justifique como ela reduz custos futuros.
- Por que a Manutenção Corretiva é considerada a mais crítica para a imagem da empresa?

---

## 🧠 Resumo

A Manutenção de Software é a fase contínua do ciclo de vida que ocorre após a implantação, crucial para garantir a funcionalidade, relevância e longevidade do sistema. Ela se divide em quatro tipos principais: **Corretiva** (reparar bugs), **Adaptativa** (ajustar ao ambiente externo), **Evolutiva** (adicionar novas funcionalidades) e **Preventiva** (melhorar a estrutura interna). Embora seja a fase de maior custo do software, é essencial para proteger o investimento inicial, aumentar a satisfação do usuário e manter o alinhamento com os requisitos de negócio e tecnológicos.

---

## 🔄 Sugestão de Atividades

- Analisar um trecho de código mal escrito (com alto acoplamento ou baixa coesão) e praticar a **Refatoração** (Manutenção Preventiva) para melhorar sua manutenibilidade.
- Criar um **Plano de Teste de Regressão** básico para um sistema hipotético, identificando quais funcionalidades precisam ser retestadas após uma pequena alteração.
- Pesquisar uma mudança recente em uma lei (ex: fiscal, privacidade de dados) e simular como essa mudança exigiria uma **Manutenção Adaptativa** em um sistema de software (ex: um e-commerce).

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Gerenciamento de Configuração de Software]]
- [[Qualidade de Software]]
- Gerenciamento de [[Metodologias Ágeis (Agile)|Projetos Ágeis]] ([[Scrum]]/[[Kanban]])]]
- [[DevOps]] e [[Integração Contínua (CI)|CI]]/[[Entrega Contínua (CD)|CD]]]]

---

## 🧩 Bibliografia

1. Livro: **Software Engineering: A Practitioner's Approach** - Roger S. Pressman e Bruce Maxim (Capítulo sobre Manutenção de Software)
2. Site: Artigos da IEEE Software ou ACM sobre Manutenção de Software e Sistemas Legados.
3. Repositório com exemplos: (Busque por projetos _open source_ estáveis e observe seu histórico de _commits_ e _issues_ para ver exemplos reais de Manutenção Corretiva e Evolutiva).

