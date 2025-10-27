---
Categoria: Área de Estudo
Tipo:
- "[[Software]]"
- "[[Infraestrutura]]"
Profissões:
- "[[Administrador de Banco de Dados (DBA)]]"
- "[[Engenheiro de Dados]]"
- "[[Cientista de Dados]]"
- "[[Desenvolvedor Backend]]"
- "[[Arquiteto de Dados]]"
- "[[Engenheiro de Software]]"
- "[[Analista de BI (Business Intelligence)]]"
- "[[Engenheiro de Machine Learning]]"
Dificuldade: Baixa
Tempo Exigido: 1 a 2 meses
Linguagens:
- "[[Python]]"
- "[[Java]]"
- "[[GoLang]]"
- "[[Shell script]]"
- "[[R]]"
- "[[SQL]]"
- "[[PL/pgSQL]]"
- "[[T-SQL]]"
---

# 🗃️ Bancos de Dados

## 📌 Tipo da Área
**Tipo:** [[Software]] / [[Infraestrutura]]
A área de [[Bancos de Dados]] trata do armazenamento, organização, recuperação e manipulação eficiente de dados. É uma base crítica para praticamente todas as aplicações modernas, desde sistemas web até big data e inteligência artificial.

---

## 👨‍💻 Profissões Relacionadas
- [[Administrador de Banco de Dados (DBA)]]
- [[Engenheiro de Dados]]
- [[Cientista de Dados]]
- [[Desenvolvedor Backend]]
- [[Arquiteto de Dados]]
- [[Engenheiro de Software]]
- [[Analista de BI (Business Intelligence)]]
- [[Engenheiro de Machine Learning]] (usa intensamente bancos de dados)

---

## 📊 Nível de Especialização
- **Nível 1 - Generalista**: Todo desenvolvedor ou cientista de dados precisa de noções básicas de SQL e modelagem.
- **Nível 2 - Reforçado**: Necessário para quem trabalha com persistência de dados, aplicações transacionais ou analytics.
- **Nível 3 - Especializado**: Profissionais que atuam exclusivamente com bancos, tuning, administração ou engenharia de dados em escala.

---

## 🔒 Dificuldade de Aprendizado
| Nível| Descrição |
|--------------|-----------|
| **Básico** | Baixa/Média — SQL é simples de aprender, mas modelagem correta exige atenção |
| **Intermediário** | Média — Introduz transações, normalização, índices e tuning |
| **Avançado** | Alta — Envolve arquitetura distribuída, bancos NoSQL, replicação e desempenho em larga escala |

---

## 💻 Linguagens de Programação Utilizadas
- **[[SQL]]** (principal linguagem de consulta)
- **[[PL/pgSQL]]**, **[[T-SQL]]** (linguagens de procedimentos de bancos)
- **[[Python]]**, **[[Java]]**, **[[GoLang]]**, **[[C#]]** (interação com bancos e [[pipelines]])
- **[[Shell script]]** (para automações e backups)
- **[[R]]** (em contextos analíticos)

---

## 🛠️ Ferramentas Comuns
- **Bancos Relacionais**: [[PostgreSQL]], [[MySQL/MariaDB]], [[SQL Server]], [[Oracle]]
- **Bancos NoSQL**: [[MongoDB]], [[Redis]], [[Cassandra]], [[DynamoDB]]
- **Ferramentas de Gerenciamento**: [[pgAdmin]], [[DBeaver]], [[DataGrip]], [[SQL Developer]]
- **Ferramentas de ETL/DataOps**: [[Apache Airflow]], [[Talend]], [[Pentaho]]
- **Ferramentas de Análise/BI**: [[Metabase]], [[Power BI]], [[Tableau]]

---

## ⏱️ Tempo de Dedicação
| Nível| Tempo Médio |
|--------------|-------------|
| **Básico** | 1 a 2 meses com SQL e modelagem básica |
| **Intermediário** | 3 a 4 meses com prática em bancos relacionais e NoSQL |
| **Avançado** | 6 meses a 1 ano com foco em desempenho, replicação, segurança e arquitetura de dados |

---

# 🗃️ Mapa de Estudo em Banco de Dados

Este guia cobre os fundamentos e práticas avançadas em **Banco de Dados**, com foco em bancos relacionais, NoSQL, otimização, segurança, escalabilidade e tecnologias emergentes. Organizado por níveis de domínio com links para notas no Obsidian.

---

## 🔹 Domínio Básico — Fundamentos e Modelagem

1. **[[Conceitos Fundamentais de Banco de Dados]]**  
   - [[O que é um SGBD (Sistema de Gerenciamento de Banco de Dados)]]  
   - [[Modelos de dados]]: [[Relacional]], [[Hierárquico]], [[Rede]]  
   - [[Transações e propriedades ACID]]

2. **[[Modelagem Relacional]]**  
   - [[Entidades, atributos e relacionamentos]]  
   - [[Cardinalidades (1:1, 1:N, N:M)]]  
   - [[Diagrama ER (Entidade-Relacionamento)]]

3. **[[SQL Básico]]**  
   - [[DDL]]: [[CREATE]], [[ALTER]], [[DROP]]  
   - [[DML]]: [[SELECT]], [[INSERT]], [[UPDATE]], [[DELETE]]  
   - [[Cláusulas principais]]: [[WHERE]], [[ORDER BY]], [[GROUP BY]], [[HAVING]]  
   - [[Joins básicos]]: [[INNER]], [[LEFT]], [[RIGHT]], [[FULL]]

4. **[[Normalização de Dados]]**  
   - [[Formas normais]]: 1FN, 2FN, 3FN, BCNF  
   - [[Vantagens da normalização]]  
   - [[Desnormalização]]: quando e por quê

5. **[[Ferramentas e Ambientes de Banco de Dados]]**  
   - [[MySQL]], [[PostgreSQL]], [[SQLite]]  
   - [[Clientes GUI]]: [[DBeaver]], [[pgAdmin]], [[MySQL Workbench]]

---

## 🔸 Domínio Intermediário — Desempenho e Arquitetura

1. **[[SQL Avançado]]**  
   - [[Subqueries correlacionadas]]  
   - [[Views]], [[Índices]], [[Materialized Views]]  
   - [[Funções de janela]]: [[OVER]], [[PARTITION BY ]] 
   - [[CTEs (Common Table Expressions)]]

2. **[[Índices e Otimização de Consultas]]**  
   - Tipos: [[B-Tree]], [[Hash]], [[GiST]], [[GIN]]  
   - [[Estratégias de indexação]]  
   - [[EXPLAIN / EXPLAIN ANALYZE]]  
   - [[Estatísticas e plano de execução]]

3. **[[Modelagem Avançada de Dados]]**  
   - [[Modelagem temporal]]  
   - [[Modelagem dimensional]]: [[Star Schema]], [[Snowflake Schema]]  
   - [[Particionamento de tabelas]]

4. **[[Administração de Banco de Dados]]**  
   - [[Backup e restore]]: [[pg_dump]], [[mysqldump]]  
   - [[Replicação]]: [[master-slave]], [[master-master]]  
   - [[Monitoramento de desempenho]]: locks, CPU, I/O

5. **[[Bancos de Dados Não Relacionais (NoSQL)]]**  
   - [[Document Stores]]: [[MongoDB]], [[CouchDB]]  
   - [[Key-Value Stores]]: [[Redis]], [[DynamoDB]]  
   - [[Column-Family Stores]]: [[Cassandra]], [[HBase]]  
   - [[Grafos]]: [[Neo4j]]  
   - [[Casos de uso e trade-offs]]

---

## 🔺 Domínio Avançado — Escalabilidade, Alta Disponibilidade e Inovação

1. **[[Arquiteturas Distribuídas de Banco de Dados]]**  
   - [[Sharding e particionamento horizontal]]  
   - [[Teorema CAP]]: [[Consistência]], [[Disponibilidade]], [[Particionamento]]  
   - [[Sistemas de consenso]]: [[Raft]], [[Paxos]]

2. **[[Data Warehousing e Big Data]]**  
   - [[Pipelines ETL / ELT]]  
   - Plataformas: [[Hadoop]], [[Spark SQL]]  
   - [[Data Lakes]] vs [[Data Warehouses]]  
   - [[Streaming e processamento em tempo real]]: [[Kafka]], [[Kinesis]]

3. **[[Alta Disponibilidade e Tolerância a Falhas]]**  
   - [[Clustering e failover automático]]: [[Patroni]], [[Galera Cluster]]  
   - [[Cross‑region replication]]  
   - [[Disaster Recovery]], [[RTO]], [[RPO]]

4. **[[Segurança e Governança de Dados]]**  
   - [[Criptografia em repouso e em trânsito]]  
   - [[Controle de acesso]] e [[RBAC]]  
   - Conformidade: [[GDPR]], [[LGPD]], [[auditoria]]

5. **[[Bancos de Dados em Nuvem / Serverless]]**  
   - [[AWS RDS]], [[Aurora]], [[Google Cloud SQL]], [[Azure SQL Database]]  
   - [[DynamoDB]], [[Bigtable]], [[Cosmos DB]]  
   - [[Serverless Databases]]: [[Aurora Serverless]], [[PlanetScale]]

---

## 🌐 Tendências e Tecnologias Emergentes

- **[[NewSQL]]**: [[CockroachDB]], [[TiDB]]  
- **[[Time-Series Databases]]**: [[InfluxDB]], [[TimescaleDB]]  
- **[[Grafos e análise de redes em larga escala]]**  
- **[[Multimodel Databases]]**: [[ArangoDB]], [[OrientDB]]  
- **[[Data Mesh]]** e [[arquiteturas descentralizadas de dados]]  
- **[[IA e ML aplicados a SGBDs]]**: [[indexação automática]], [[otimização via aprendizado de máquina]]


---
## 🎯 Áreas de Especialização
### Possíveis Tópicos:
- [[Administração de Banco de Dados (DBA)]]
- [[Engenharia de Dados (Data Engineering)]]
- [[Bancos NoSQL e NewSQL]]
- [[Performance Tuning e Indexação]]
- [Armazenamento em Nuvem e Multi-tenant DBs]
- [Data Lakes e Data Warehousing]

### Profissões Associadas:
- [[Administrador de Banco de Dados (DBA)]]
- [[Engenheiro de Dados]]
- [[Arquiteto de Dados]]
- [[Especialista em Big Data]]
- [[Analista de BI (Business Intelligence)]]
- [[Engenheiro de Soluções em Dados]]

---
