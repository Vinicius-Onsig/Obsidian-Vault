# 🪟 Domínio de Utilização de SO: Windows

## 📌 Tipo da Área
**Tipo:** [[Software]] / [[Sistema Operacional]] / [[Usuário Final e Profissional]]  
Este domínio foca no uso avançado do sistema operacional **Microsoft Windows**, abrangendo desde tarefas básicas até configurações avançadas, automação, segurança e administração de sistemas. Essencial para profissionais que atuam com suporte técnico, infraestrutura, desenvolvimento e gestão de ambientes corporativos.

---

## 👨‍💻 Profissões Relacionadas
- [[Suporte Técnico / Help Desk]]
- [[Administrador de Sistemas Windows]]
- [[Analista de Infraestrutura]]
- [[Engenheiro de Suporte]]
- [[Desenvolvedor Windows/Desktop]]
- [[Especialista em Segurança de Sistemas]]
- [[Instrutor de Informática / TI]]

---

## 📊 Nível de Especialização
- **Nível 1 - Generalista**: Necessário para qualquer usuário que utilize Windows regularmente.
- **Nível 2 - Reforçado**: Fundamental para profissionais de suporte e infraestrutura.
- **Nível 3 - Especializado**: Essencial para administradores de sistemas, analistas de segurança e profissionais corporativos que gerenciam ambientes com Active Directory e redes.

---

## 🔒 Dificuldade de Aprendizado
| Nível        | Descrição |
|--------------|-----------|
| **Básico**   | Baixa — Interface gráfica amigável, recursos acessíveis |
| **Intermediário** | Média — Exige familiaridade com configurações avançadas, ferramentas administrativas |
| **Avançado** | Alta — Envolve gerenciamento via linha de comando, políticas de segurança e automação

---

## 💻 Linguagens de Suporte e Automação
- **[[PowerShell]]** — automação e administração avançada
- **[[Batch (CMD)]]** — scripts de tarefas básicas
- **[[WMI]] / [[CIM]]** — gerenciamento remoto e consulta de sistema
- **[[cs|C#]] / [[.NET]]** — integração com API do Windows

---

## 🛠️ Ferramentas Comuns
- **[[Painel de Controle / Configurações]]**
- **[[Gerenciador de Tarefas]]**
- **[[Prompt de Comando (CMD)]]**
- **[[Windows PowerShell]] / [[Windows Terminal]]**
- **[[Editor de Diretiva de Grupo (gpedit.msc)]]**
- **[[Registro do Windows (regedit)]]**
- **[[Gerenciamento de Disco]] / [[Gerenciador de Dispositivos]]**
- **[[Active Directory]], [[DNS]], [[DHCP]] (ambientes corporativos)**
- **Ferramentas de Diagnóstico ([[eventvwr]], [[perfmon]], [[msinfo32]])**

---

## ⏱️ Tempo de Dedicação
| Nível        | Tempo Médio |
|--------------|-------------|
| **Básico**   | 1 mês com uso diário e resolução de problemas comuns |
| **Intermediário** | 2 a 4 meses com prática em configurações administrativas, PowerShell e rede |
| **Avançado** | 6 a 12 meses com domínio de políticas, scripts complexos e infraestrutura de rede Windows

---

## 🔹 Domínio Básico — Fundamentos e Navegação

### 1. Introdução ao Windows
- [[O que é Windows]]  
- [[História do Windows]] (DOS → NT → 10/11)  
- [[Edições e Licenciamento]]: [[Home]], [[Pro]], [[Enterprise]]

### 2. Interface de Usuário
- [[Área de Trabalho]], [[Barra de Tarefas]], [[Menu Iniciar]]  
- [[Central de Ações]] e [[Notificações]]  
- [[File Explorer]]: navegação, painéis e atalhos

### 3. Configurações e Painel de Controle
- [[Configurações (Settings)]] vs [[Painel de Controle]]  
- [[Contas de Usuário]] e [[Family Safety]]  
- [[Personalização]]: temas, papéis de parede, cores

### 4. Gerenciamento de Arquivos
- [[File Explorer]]: copiar, mover, renomear, buscar  
- [[OneDrive]] e sincronização  
- [[Compactação e extração]] (ZIP, CAB)

### 5. Comandos Básicos no PowerShell
- [[PowerShell]] vs [[Prompt de Comando]]  
- Comandos essenciais: `Get-Help`, `Get-ChildItem`, `Set-Location`, `Copy-Item`  
- Execução de scripts: políticas de execução (`ExecutionPolicy`)

---

## 🔸 Domínio Intermediário — Administração e Rede

### 1. Gerenciamento de Usuários e Permissões
- [[Gerenciamento de Usuários e Grupos]] (lusrmgr.msc)  
- [[Permissões de Arquivos e Pastas]] (NTFS ACLs)  
- [[UAC]] (User Account Control)

### 2. Serviços e Processos
- [[Services.msc]] e [[Serviços do Windows]]  
- [[Task Manager]]: processos, desempenho e inicialização  
- [[Event Viewer]]: logs de sistema, segurança e aplicativos

### 3. Rede e Conectividade
- [[Configurações de Rede]]: IP, DNS, DHCP  
- Comandos de diagnóstico: `ipconfig`, `ping`, `tracert`, `netstat`  
- [[Compartilhamento de Rede]] e [[Mapeamento de Drive]]

### 4. Atualizações e Patches
- [[Windows Update]]: políticas, WSUS  
- [[Servicing Stack Updates]] e [[Quality vs Feature Updates]]  
- [[Windows Update for Business]]

### 5. Política de Grupo (GPO)
- [[Group Policy Management]]  
- Políticas locais vs de domínio  
- Modelos administrativos (.admx/.adml)

---

## 🔺 Domínio Avançado — Automação, Segurança e Desempenho

### 1. Automação e Scripting Avançado
- [[PowerShell Avançado]]: módulos, funções, pipelines  
- [[Desired State Configuration (DSC)]]  
- Ferramentas: [[Chocolatey]], [[Scoop]]

### 2. Segurança Avançada
- [[BitLocker]] (criptografia de disco)  
- [[Windows Defender]]: configurações e políticas  
- [[AppLocker]] e [[Windows Firewall with Advanced Security]]

### 3. Monitoramento e Diagnóstico
- [[Performance Monitor]] (perfmon)  
- [[Resource Monitor]]  
- Ferramentas Sysinternals: [[Process Explorer]], [[ProcMon]], [[Autoruns]]

### 4. Virtualização e Contêineres
- [[Hyper-V]]: VMs, switches virtuais  
- [[Windows Containers]] e [[Docker Desktop for Windows]]  
- [[WSL]] (Windows Subsystem for Linux)

### 5. Alta Disponibilidade e Recuperação
- [[System Restore]] e [[Recovery Environment]]  
- [[Backup and Restore]] (Windows Server Backup)  
- [[Failover Clustering]] (Windows Server)

---

## 🌐 Tendências e Tecnologias Emergentes

- **[[Windows on ARM]]** e compatibilidade x86‑64  
- **[[Cloud PC (Windows 365)]]** e Virtual Desktop  
- **[[Windows Autopilot]]** e Provisionamento Zero‑Touch  
- **[[Security Baselines]]** e Zero‑Trust para Windows  
- **[[Edge Computing]]** com Windows IoT  
- **[[AI‑Powered Features]]**: Copilot, WSLg para GUI Linux  


---

## 🎯 Áreas de Especialização
### Possíveis Tópicos:
- [[Administração de Sistemas Windows Server]]
- [[Segurança de Sistemas Windows]]
- [[PowerShell para Automação Corporativa]]
- [[Monitoramento e Gerenciamento Remoto]]
- [[Virtualização (Hyper-V)]]
- [[Integração com Serviços Microsoft (Azure, OneDrive, Intune)]]

### Profissões Associadas:
- [[Administrador de Sistemas Windows]]
- [[Engenheiro de Infraestrutura]]
- [[Especialista em Segurança Windows]]
- [[Suporte Técnico Nível 2/3]]
- [[Especialista em Serviços Microsoft]]

---
