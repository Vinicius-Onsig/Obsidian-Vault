# ☁️ Computação em Nuvem (Cloud Computing)

## 📌 Tipo da Área
**Tipo:** [[Software]] / [[Infraestrutura]] / [[Plataforma]]
Computação em nuvem é o fornecimento de serviços de computação (servidores, armazenamento, redes, bancos de dados, software, analytics etc.) por meio da internet. É essencial para aplicações modernas e escaláveis, permitindo flexibilidade, elasticidade e disponibilidade sob demanda.

---

## 👨‍💻 Profissões Relacionadas
- [[Engenheiro de Nuvem (Cloud Engineer)]]
- [[Arquiteto de Soluções Cloud]]
- [[DevOps Engineer]]
- [[Engenheiro de Infraestrutura]]
- [[Engenheiro de Dados]]
- [[Engenheiro de Confiabilidade (SRE)]]
- [[Administrador de Sistemas]]

---

## 📊 Nível de Especialização
- **Nível 1 - Generalista**: Conceitos básicos úteis para qualquer desenvolvedor moderno.
- **Nível 2 - Reforçado**: Necessário para equipes que lidam com infraestrutura, deploy, escalabilidade e performance.
- **Nível 3 - Especializado**: Essencial para arquitetos de soluções, DevOps sênior e administradores de ambientes críticos.

---

## 🔒 Dificuldade de Aprendizado
| Nível| Descrição |
|--------------|-----------|
| **Básico** | Média — Envolve vários conceitos novos (IaaS, PaaS, SaaS, billing, regiões, etc.) |
| **Intermediário** | Alta — Exige domínio de serviços específicos, redes, permissões e automação |
| **Avançado** | Muito Alta — Exige conhecimento profundo de arquitetura, segurança, alta disponibilidade e custos |

---

## 💻 Linguagens de Programação Utilizadas
- **[[Bash]], [[Python]], [[PowerShell]]** (scripts e automações)
- **[[YAML]]/[[JSON]]** (infraestrutura como código)
- **[[GoLang]], [[Java]], [[Node.js]]** (funções serverless, aplicações em nuvem)
- **[[HCL]]** (HashiCorp Configuration Language — usado no [[Terraform]])

---

## 🛠️ Ferramentas Comuns
- **Provedores:** [[AWS]], [[Azure]], [[Google Cloud Platform]], [[Oracle Cloud]], [[DigitalOcean]]
- **Infraestrutura como Código:** [[Terraform]], [[Pulumi]], [[AWS CloudFormation]]
- **Gerenciamento de Configuração:** [[Ansible]], [[Chef]], [[Puppet]]
- **Armazenamento:** [[S3]], [[Blob Storage]], [[Cloud Storage]]
- **Serviços de rede:** [[VPC]], [[Load Balancers]], [[Cloud DNS]], [[NAT]], [[VPN]]
- **Servidores e Compute:** [[EC2]], [[App Engine]], [[AKS/EKS]], [[Lambda]], [[Fargate]]

---

## ⏱️ Tempo de Dedicação
| Nível| Tempo Médio |
|--------------|-------------|
| **Básico** | 1 a 2 meses com prática em uma nuvem (ex: AWS Free Tier) |
| **Intermediário** | 4 a 6 meses com deploys reais, redes, permissões, segurança e scripts |
| **Avançado** | 1 a 2 anos com foco em arquitetura, desempenho, automação e operações seguras |

---

## 🔹 Domínio Básico — Fundamentos e Serviços Essenciais

1. **[[Conceitos Fundamentais de Computação em Nuvem]]**  
   - [[O que é computação em nuvem]]  
   - [[Modelos de serviço]]: [[IaaS]], [[PaaS]], [[SaaS]]  
   - [[Modelos de implantação]]: [[Pública]], [[Privada]], [[Híbrida]], [[Multicloud]]  
   - [[Benefícios da nuvem]]: [[escalabilidade]], [[elasticidade]], [[pagamento sob demanda]]

2. **[[Provedores de Nuvem Mais Utilizados]]**  
   - [[AWS]], [[Microsoft Azure]], [[Google Cloud Platform (GCP)]]  
   - [[Visão geral dos serviços de cada provedor]]  
   - [[Free tiers e criação de conta para testes]]

3. **[[Serviços de Computação em Nuvem]]**  
   - [[Máquinas virtuais]]: [[EC2 (AWS)]], [[Compute Engine (GCP)]], [[Azure VM]]  
   - [[Auto Scaling]] e [[Load Balancers]]  
   - [[Containers na nuvem]]: [[ECS]], [[GKE]], [[Azure Container Instances]]

4. **[[Armazenamento e Bancos de Dados na Nuvem]]**  
   - [[Armazenamento de objetos]]: [[S3]], [[Azure Blob]], [[GCS]]  
   - [[Sistemas de arquivos gerenciados]]: [[EFS]], [[Azure Files]]  
   - [[Bancos de dados gerenciados]]: [[RDS]], [[Azure SQL]], [[Cloud SQL]]

5. **[[Redes e Segurança (Básico)]]**  
   - [[VPC (Virtual Private Cloud)]]  
   - [[Sub-redes]], [[gateways]], [[grupos de segurança]]  
   - [[IAM (Identity and Access Management)]] básico

---

## 🔸 Domínio Intermediário — Arquitetura e Automação

1. **[[Arquitetura de Aplicações em Nuvem]]**  
   - [[Design de aplicações escaláveis e resilientes]]  
   - [[Alta disponibilidade e multirregionalização]]  
   - [[Computação serverless]]: [[AWS Lambda]], [[Azure Functions]], [[Cloud Functions]]

2. **[[Gerenciamento de Infraestrutura]]**  
   - [[CloudFormation (AWS)]], [[ARM Templates (Azure)]], [[Deployment Manager (GCP)]]  
   - [[Terraform]]: [[Infrastructure as Code (IaC)]]  
   - [[Versionamento e modularização de infraestrutura]]

3. **[[Contêineres e Orquestração]]**  
   - [[Docker: criação e deploy de containers]]  
   - [[Kubernetes]]: [[pods]], [[deployments]], [[services]]  
   - [[Serviços gerenciados]]: [[EKS]], [[AKS]], [[GKE]]

4. **[[Monitoramento e Logging]]**  
   - [[CloudWatch (AWS)]], [[Azure Monitor]], [[Google Operations (ex-Stackdriver)]]  
   - [[Métricas customizadas]], [[logs centralizados]], [[alertas]], [[dashboards]]

5. **[[Redes e Segurança (Intermediário)]]**  
   - [[Balanceadores de carga]]: [[ALB]], [[NLB]]  
   - [[API Gateways]], [[VPNs]]  
   - [[IAM avançado]]: [[roles]], [[políticas]], [[permissões granulares]]  
   - [[Criptografia em repouso e em trânsito]]

---

## 🔺 Domínio Avançado — Escalabilidade, DevOps e Governança

1. **[[Arquiteturas Avançadas em Nuvem]]**  
   - [[Event-driven architecture]] e [[microserviços]]  
   - [[Arquiteturas desacopladas]]: [[SNS/SQS]], [[Pub/Sub]], [[Event Grid]]  
   - [[Aplicações distribuídas com tolerância a falhas]]

2. **[[DevOps na Nuvem]]**  
   - [[CI/CD pipelines]]: [[CodePipeline]], [[Azure DevOps]], [[Cloud Build]]  
   - [[Deploy contínuo com containers]]  
   - [[Gerenciamento de secrets]]: [[Secrets Manager]], [[Key Vault]]

3. **[[Big Data e Processamento de Dados em Nuvem]]**  
   - [[Data Lakes]] e [[Data Warehouses]]: [[Redshift]], [[BigQuery]], [[Synapse Analytics]]  
   - [[Processamento em lote e streaming]]: [[EMR]], [[Dataflow]], [[Databricks]]  
   - Integração com [[Apache Airflow]], [[Apache Beam]]

4. **[[Alta Disponibilidade e Recuperação de Desastres]]**  
   - [[Multi-AZ e Multi-Region]]  
   - [[Backups automatizados]], [[snapshots]], [[RTO]], [[RPO]]  
   - [[Estratégias de recuperação e testes]]

5. **[[Segurança e Conformidade (Avançado)]]**  
   - [[Firewall e políticas de segurança personalizadas]]  
   - [[Auditoria]], [[log de acesso]], [[compliance]]  
   - [[Certificações e regulamentações]]: [[ISO]], [[SOC 2]], [[PCI-DSS]], [[LGPD]], [[GDPR]]

---

## 🌐 Tendências e Tecnologias Emergentes

- **[[Edge Computing]]**: [[Cloudflare Workers]], [[AWS Greengrass]]  
- **[[Cloud-Native Development]]**: [[12-Factor Apps]], [[microserviços]]  
- **[[Serverless Frameworks]]** e [[Functions as a Service (FaaS)]]  
- **[[Multicloud e Ambientes Híbridos]]**: [[Anthos (GCP)]], [[Azure Arc]]  
- **[[FinOps]]**: [[gestão financeira na nuvem]]  
- **[[Confidential Computing]]** e [[zero-trust security]]  
- **[[Sustentabilidade na Nuvem]]**: [[Green Cloud Computing]]


---

## 🎯 Áreas de Especialização
### Possíveis Tópicos:
- [[Arquitetura de Soluções em Nuvem]]
- [[Serverless Computing]]
- [[Multicloud e Hybrid Cloud]]
- [[Infraestrutura como Código (IaC)]]
- [[Segurança em Nuvem (CloudSec)]]
- [[Armazenamento e Big Data em Nuvem]]
- [[Cloud-native DevOps]]

### Profissões Associadas:
- [[Cloud Architect]]
- [[Cloud Engineer]]
- [[Cloud Security Engineer]]
- [[Especialista em AWS / Azure / GCP]]
- [[DevOps / SRE com foco em Cloud]]

---
