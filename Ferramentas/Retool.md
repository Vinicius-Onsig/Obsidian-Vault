#### 🎯 Finalidade
- Plataforma de desenvolvimento **[[Low‑Code|low-code]]** para criar ferramentas internas e dashboards de forma rápida  
- Resolve o problema de construir **interfaces administrativas**, [[CRUD|CRUDs]] e integrações complexas do zero  
- Usuários-alvo:
  - Desenvolvedores que precisam entregar protótipos e aplicações internas rapidamente  
  - Cientistas de dados que querem dashboards customizados sem front‑end completo  
  - Equipes de operações, vendas, suporte e produto que usam as ferramentas internamente  
  - Estudantes e equipes de startup validando fluxos de dados

---
#### 📅 Data de Criação / Lançamento
- Lançado em **2017**

---

#### 🏢 Desenvolvedora
- **Retool, Inc.**  
- [https://retool.com](https://retool.com)

---

#### 📌 Principais Funcionalidades
- **Construtor visual** de interfaces (drag‑and‑drop de componentes: tabelas, gráficos, formulários…)  
- **Conectores nativos** a bases [[SQL]], [[REST]], [[GraphQL]], [[Firebase]], [[MongoDB]], [[Google Sheets]], [[Salesforce]], etc.  
- **Editor de queries** em [[JavaScript]]/[[Python]] integrado ao front‑end  
- **Controle de acesso** e permissões granular por usuário ou role  
- **Componentes customizados** e plugins para estender funcionalidades  
- Deploy automático em nuvem ou self‑host via [[Docker]]  
- **Diferenciais**:
  - Velocidade de prototipação (demo em minutos)  
  - Código exportável/comentável para debug  
  - Suporte a **workflows** e automações dentro da própria ferramenta

---

#### 🧠 Contexto de Uso
- Escolhida quando a prioridade é **agilidade** e time pequeno  
- Ideal para criar:
  - Painéis de monitoramento de métricas de negócio  
  - Ferramentas de back‑office (edição de registros, geração de relatórios)  
  - Portais de integração entre sistemas internos  
- Exemplos:
  - Time de vendas constrói dashboard de leads que puxa de CRM + planilha  
  - Operações constroem painel de status de filas em tempo real  
  - Suporte monta ferramenta para editar dados de clientes sem deploy de novo código

---

#### 💬 Popularidade e Adoção
- Adotada por empresas como **DoorDash**, **Plaid**, **Bush’s Beans**, **McKesson**, startups e corporações Fortune 500  
- Comunidade ativa no Slack e [[GitHub]]  
- Crescente presença em **case studies** e eventos de low‑code/internal tools

---

#### 💰 Licenciamento
- **Plano gratuito**: até 10 usuários, limite de fontes de dados e logs  
- **Planos pagos** (Starter, Business, Enterprise): adicionam mais usuários, integrações, auditoria, suporte e opções de self‑host  
- **Open‑source**: núcleo fechado, mas oferece imagem Docker para self‑host em planos pagos

---

#### 🛠️ Instalação e Plataformas
- **Plataforma SaaS**: acesso direto via navegador (Chrome, Firefox, Edge)  
- **Self‑host**: imagem Docker oficial  
- **SO suportados**: qualquer sistema que rode Docker ([[Linux]], [[macOS]], [[Windows]])  
- **Como instalar**:  
  1. Clone o repositório Docker no GitHub  
  2. Configure variáveis de ambiente (DB_CONN, JWT_SECRET…)  
  3. `docker-compose up -d`  
- [Guia de instalação self‑hosted](https://docs.retool.com/docs/self-hosted-getting-started)

---

#### 📚 Recursos de Aprendizado
- **Documentação oficial**: https://docs.retool.com  
- **Tutoriais “Create an internal tool in 5 minutes”** no site  
- **Cursos e vídeos**:
  - Canal YouTube “Retool Tutorials”  
  - Série de workshops no Udemy (obtém DOI interno)  
- **Blogs e artigos**: blog.retool.com com estudos de caso e best practices

---

#### ⚖️ Alternativas
- **[[Appsmith]]** (open‑source)  
- **[[Budibase]]** (open‑source)  
- **[[Internal.io]]**, **[[Tooljet]]**, **[[Forest Admin]]**  
- **Comparativo rápido**:

| Ferramenta | Modelo        | Código aberto | Auto‑host | Ecossistema de conectores |
| ---------- | ------------- | ------------- | --------- | ------------------------- |
| **Retool** | SaaS + Docker | Não           | Sim       | Muito amplo               |
| Appsmith   | SaaS + OSS    | Sim           | Sim       | Bom                       |
| Budibase   | SaaS + OSS    | Sim           | Sim       | Moderado                  |

---

#### ✅ Vantagens
- Velocidade extrema para protótipos  
- Ampla variedade de conectores prontos  
- Permite incluir lógica de programação  
- Interface de arrastar & soltar poderosa  
- Suporte empresarial e auto‑host seguro  

#### ⚠️ Desvantagens ou Limitações
- Custo pode ser elevado para equipes grandes  
- Código-fonte da plataforma não é totalmente aberto  
- Personalização visual limitada aos componentes disponíveis  
- Dependência de navegador e performance pode sofrer com apps muito complexos  
