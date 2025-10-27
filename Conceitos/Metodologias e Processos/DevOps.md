## ❗Definição

DevOps é uma filosofia cultural e um conjunto de práticas de engenharia que visa unificar o desenvolvimento de software (Dev) e as operações de TI (Ops). Significa que as equipes, que tradicionalmente trabalhavam isoladas, agora colaboram de forma contínua e integrada em todo o ciclo de vida do produto. O objetivo principal é acelerar a entrega de valor, aumentando a frequência de _releases_ de software, a confiabilidade e a qualidade, por meio de automação, monitoramento constante e comunicação aprimorada.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
    - **Para que serve:** Acelerar o ciclo de vida de desenvolvimento e entrega de software (do código à produção), aumentando a frequência de _releases_ de forma mais confiável e estável. Busca também melhorar a colaboração e a comunicação entre as equipes, além de garantir maior qualidade e menos falhas em produção.

- Como funciona:
    - **Descrição de como funciona o conceito e/ou como é implementado:**
        - **Cultura e Colaboração:** Promove uma mudança de mentalidade, onde Dev e Ops compartilham responsabilidades e trabalham juntos. O aprendizado contínuo e a aceitação de riscos controlados (falhar rápido e corrigir rápido) são cruciais.
        - **Automação:** Automatiza processos manuais e repetitivos em todas as etapas (construção, teste, implantação, provisionamento). O cerne do DevOps é o _Pipeline_ de CI/CD (Integração Contínua e Entrega/Implantação Contínua).
        - **Ciclo de Vida Contínuo:** É um ciclo infinito de fases interligadas:
            1. **Planejamento:** Definição de requisitos e backlog.
            2. **Desenvolvimento:** Codificação e revisão.
            3. **Integração Contínua (CI):** Fazer _merges_ frequentes do código com a _branch_ principal e rodar testes automatizados.
            4. **Entrega Contínua (CD):** Automatizar a construção, teste e preparação do código para implantação.
            5. **Implantação Contínua (CD):** Automatizar a implantação em produção.
            6. **Operação:** Gerenciamento da infraestrutura.
            7. **Monitoramento:** Coleta de métricas e logs em tempo real do ambiente de produção.
            8. **Feedback:** Retorno das operações e monitoramento para as fases de Planejamento/Desenvolvimento (ciclo contínuo de melhoria).
        - **Ferramentas:** Uso de ferramentas específicas para automação, versionamento, conteinerização, orquestração e monitoramento.
        - **(Práticas Chave - CALMS):**
		    - **C**ulture (Cultura): Foco em colaboração e comunicação.
		    - **A**utomation (Automação): Uso de ferramentas para automatizar tarefas.
		    - **L**ean (_Enxuto_): Remoção de desperdícios no processo.
		    - **M**easurement (Métricas): Medir tudo para melhoria contínua (ex: tempo de ciclo, taxa de falha).
		    - **S**haring (Compartilhamento): Compartilhamento de conhecimento, ferramentas e responsabilidades.
		    - **DevSecOps**: Integra a segurança em todas as fases do pipeline (Segurança como parte do ciclo de vida, não um _gate_ final).

- **História do Conceito:**
    - Surgiu como resposta aos silos entre dev e ops no final dos anos 1990, influenciado pelo Agile Manifesto de 2001, que enfatizava iterações rápidas e colaboração.
	- Em 2007, Patrick Debois identificou conflitos entre equipes durante um projeto de migração de data center.
	- 2008: Discussões iniciais em conferências sobre "Agile Infrastructure" entre Debois e Andrew Shafer.
	- 2009: Apresentação "10+ deploys per day" na Velocity Conference; primeiro DevOpsDays em Ghent, Bélgica, onde o termo "DevOps" foi cunhado.
	- 2010: Publicação de "Continuous Delivery" por Jez Humble e David Farley, focando em automação de releases.
	- 2013: Lançamento de "The Phoenix Project", aplicando princípios lean ao IT.
	- 2015: Fundação da DORA (DevOps Research and Assessment) para estudos sobre performance em DevOps.
	- 2016: "The DevOps Handbook" como guia prático baseado em cases reais.
	- 2019: Celebração de 10 anos com eventos globais, consolidando DevOps como movimento grassroots.

- **Tipos e Classificações**:
	1. **DevOps Tradicional**
	    - Foco em desenvolvimento e operações
	    - Automatização básica
	    - Colaboração inicial entre equipes
	2. **DevSecOps**
	    - Integração de segurança desde o início
	    - Segurança contínua
	    - Compliance integrado
	3. **DevOps Moderno**
	    - Plataforma única integrada
	    - AI/ML incorporado
	    - Cloud-native por padrão

- Exemplos:
```yaml
# Exemplo básico de pipeline CI/CD
pipeline:
  stages:
    - build
    - test
    - deploy
    
  build:
    stage: build
    script:
      - make build
    artifacts:
      paths:
        - binaries/

  test:
    stage: test
    script:
      - make test
    allow_failure: false

  deploy:
    stage: deploy
    script:
      - make deploy
    environment:
      name: production
      url: https://example.com
```


- Vantagens e Desvantagens:
    - **Vantagens:**
        - **Entrega Acelerada:** Lançamentos mais rápidos e frequentes.
        - **Maior Qualidade e Estabilidade:** Testes automatizados e monitoramento contínuo resultam em menos falhas.
        - **Melhor Colaboração:** Fim dos "silos" organizacionais.
        - **Recuperação Rápida de Falhas:** Facilidade em reverter ou aplicar _hotfixes_.
    - **Desvantagens:**
        - **Custo Inicial Alto:** Investimento em ferramentas e mudança de infraestrutura (Ex: adoção de Cloud, contêineres).
        - **Requer Mudança Cultural:** A resistência à mudança de mentalidade é o maior desafio.
        - **Curva de Aprendizado:** As equipes precisam adquirir novas habilidades (ex: IaC, _containers_, CI/CD).

- **Conteúdos relacionados:**
    - [[Integração Contínua (CI)]]
    - [[Entrega Contínua (CD)|Entrega]] e [[Implantação Contínua (CD)]]
    - [[Infraestrutura como Código (IaC)]]
    - [[Conteinerização]] ([[Docker]])
    - Orquestração de Containers ([[Kubernetes]])
    - [[Monitoramento e Observabilidade]]
    - [[Metodologias Ágeis]] ([[Scrum]]/[[Kanban]])
    - [[Site Reliability Engineering (SRE)]]
    - [[DevSecOps]]
    - [[Automação de Testes]]

---

## 🖊️ Citações

 - "Você não pode automatizar um processo ruim." - Patrick Debois

 - "O trabalho de DevOps é fazer o ambiente de produção rodar suavemente para o cliente, e o trabalho de cada um que toca o código é fazer o trabalho do DevOps mais fácil." - Jez Humble - Continuous Delivery

---

## ❓Coluna de Perguntas
- Qual é a principal diferença cultural entre uma organização tradicional em silos e uma com cultura DevOps?
- Como a Infraestrutura como Código (IaC) se encaixa na filosofia DevOps e quais são suas vantagens práticas?
- Quais são as duas métricas (ou indicadores) mais importantes para medir o sucesso da adoção de DevOps em uma equipe?
- Em que fase do ciclo de vida DevOps o monitoramento e o feedback contínuos são mais críticos?
- De que forma a contenirização (Docker) e a orquestração (Kubernetes) impulsionam as práticas de DevOps?

---

## 🧠 Resumo

DevOps é a união de pessoas, processos e ferramentas para que o Desenvolvimento e as Operações trabalhem em conjunto. Não se trata apenas de ferramentas, mas de uma profunda **mudança cultural** focada em colaboração, comunicação e responsabilidade compartilhada. A implementação técnica se apoia fortemente na **automação** de todo o ciclo de vida do software, principalmente através dos _pipelines_ de CI/CD e de práticas como a IaC. O objetivo final é entregar software de alta qualidade mais rapidamente, com maior estabilidade e capacidade de resposta às necessidades do negócio e do cliente, mantendo um ciclo contínuo de medição e melhoria.

---

## 🔄 Sugestão de Atividades

- **Mão na Massa: Criar um Pipeline CI/CD Básico:** Escolha um projeto simples (ex: uma aplicação "Olá Mundo" em Python/Node.js) e configure um pipeline em uma ferramenta gratuita (ex: GitHub Actions, GitLab CI/CD ou Jenkins local) para que ele compile o código, rode testes unitários e gere um artefato após cada _commit_.
- **Explorar IaC com Terraform:** Instale o Terraform e escreva um código simples para provisionar um recurso em um provedor de nuvem (ex: um _bucket_ S3 na AWS ou um _Resource Group_ no Azure).
- **Conteinerização Prática:** Aprenda a criar um `Dockerfile` para conteinerizar a aplicação simples criada na primeira atividade.
- **Estudo de Caso:** Leia um _case_ de sucesso (ex: Netflix, Amazon, Spotify) sobre a transição para DevOps e identifique as mudanças culturais e técnicas implementadas.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[Desenvolvimento de Software]]
- Gerenciamento de Projetos [[Metodologias Ágeis (Agile)|Ágeis]]
- [[Desenvolvimento Ágil]]
- [[Gestão de Infraestrutura]]
- [[Automação de TI]]
- [[Testes de Software]]
- [[Arquitetura de Software]]
- Computação em Nuvem ([[Cloud Computing]])
- [[Automação de TI]]
- [[Segurança da Informação]] (DevSecOps)

---

## 🧩 Bibliografia

1. Livro: _The Phoenix Project_ - Gene Kim, Kevin Behr e George Spafford.
2. Livro: _Accelerate: The Science of Lean Software and DevOps_ - Nicole Forsgren, Jez Humble e Gene Kim.
3. Site: Atlassian (Seção DevOps) - [https://www.atlassian.com/br/devops](https://www.atlassian.com/br/devops)
4. Site: IBM Cloud Learn Hub - Seção DevOps.
5. Repositório com exemplos: Repositórios de _pipelines_ CI/CD (GitHub Actions, GitLab CI) e exemplos de IaC com Terraform.
