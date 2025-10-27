# 🍎 Domínio de Utilização de SO: macOS

## 📌 Tipo da Área
**Tipo:** [[Software]] / [[Sistema Operacional]] / [[Usuário Final e Profissional]]  
macOS é o sistema operacional da Apple para computadores desktop e notebooks. Esta área envolve desde o uso básico da interface até o domínio de automações, desenvolvimento, configurações avançadas e administração do sistema.

---

## 👨‍💻 Profissões Relacionadas
- [[Desenvolvedor Apple (macOS / iOS)]]
- [[Designer gráfico ou digital]]
- [[Editor de vídeo e som]]
- [[Administrador de Sistemas Apple]]
- [[Profissional de Suporte Apple]]
- [[Profissional de TI em ambientes Apple corporativos]]

---

## 📊 Nível de Especialização
- **Nível 1 - Generalista**: Relevante para usuários e profissionais criativos.
- **Nível 2 - Reforçado**: Fundamental para desenvolvedores Apple e suporte técnico.
- **Nível 3 - Especializado**: Necessário para gerenciamento de ambientes Apple e integração com dispositivos corporativos.

---

## 🔒 Dificuldade de Aprendizado
| Nível        | Descrição |
|--------------|-----------|
| **Básico**   | Baixa — Interface intuitiva e centrada no usuário |
| **Intermediário** | Média — Requer familiaridade com Terminal, permissões e estrutura do sistema |
| **Avançado** | Alta — Envolve automação, administração, segurança e integração com dispositivos Apple

---

## 💻 Linguagens de Suporte e Automação
- **[[AppleScript]]** — automação de aplicativos
- **[[Shell Script]] (zsh/bash)** — tarefas administrativas
- **[[Swift]] / [[Objective-C]]** — desenvolvimento de aplicativos
- **[[Python]]** — automações e scripts auxiliares
- **[[JavaScript for Automation (JXA)]]**

---

## 🛠️ Ferramentas Comuns
- **[[Finder, Dock, Mission Control]]** — interface do usuário
- **[[System Settings]]** — preferências do sistema
- **[[Terminal.app]]** — acesso à linha de comando
- **[[Homebrew]]** — gerenciador de pacotes
- **[[Disk Utility]]** — gerenciamento de discos
- **[[Activity Monitor]]** — gerenciamento de processos
- **[[Console]]** — visualização de logs
- **[[Xcode]]** — desenvolvimento nativo
- **[[Automator]]** — fluxos de automação personalizados
- **[[Time Machine]]** — backup e recuperação

---

## ⏱️ Tempo de Dedicação
| Nível        | Tempo Médio |
|--------------|-------------|
| **Básico**   | 2 a 4 semanas com uso diário e familiarização da interface |
| **Intermediário** | 2 a 4 meses com foco em Terminal, automações e Homebrew |
| **Avançado** | 6 a 12 meses para administração, segurança e desenvolvimento nativo

---


## 🔹 Domínio Básico — Fundamentos e Navegação

### 1. Introdução ao macOS
- [[O que é macOS]]  
- [[História do macOS]] e famílias (Cheetah → Ventura)  
- [[Kernel XNU]] vs [[darwin‑bsd]]  

### 2. Interface e Navegação
- [[Finder]]: janelas, atalhos, sidebar  
- [[Dock]] e [[Launchpad]]  
- [[Mission Control]] e [[Spaces]]  
- [[Spotlight]] e [[Siri]]  

### 3. Terminal e Shell
- [[Terminal.app]] e [[iTerm2]]  
- [[Bash]] vs [[Zsh]] (shell padrão desde Catalina)  
- Arquivo de configuração: `~/.zshrc`, `~/.bash_profile`  

### 4. Gerenciamento de Arquivos
- [[Time Machine]] (backup)  
- Acesso a pastas invisíveis (`~/Library`)  
- [[Finder Tags]] e [[Smart Folders]]  

### 5. Instalação de Softwares
- [[App Store]]  
- [[Homebrew]]: `brew install`, `brew cask`  
- [[MacPorts]] (alternativa)

---

## 🔸 Domínio Intermediário — Administração e Produtividade

### 1. Gerenciamento de Usuários e Permissões
- [[Users & Groups]] nas Preferências do Sistema  
- Permissões de arquivos (chmod, chown no Terminal)  
- [[Security & Privacy]]: Gatekeeper, FileVault  

### 2. Automação e Scripts
- [[AppleScript]] e [[Automator]]  
- [[Shortcuts]] (Atalhos)  
- Scripting com [[osascript]]  

### 3. Rede e Conectividade
- [[Wi‑Fi]], [[Ethernet]] e [[VPN]]  
- Comandos de rede: `ping`, `ifconfig`, `netstat`  
- Compartilhamento de arquivos: SMB, AFP, NFS  

### 4. Gerenciamento de Pacotes e Apps
- [[Homebrew Services]] (`brew services`)  
- Atualização de macOS e apps (softwareupdate, mas também App Store)  
- [[Mas]] (CLI para App Store)

### 5. Ferramentas de Produtividade
- [[Alfred]] / [[Raycast]]  
- [[BetterTouchTool]]  
- [[Rectangle]] / [[Magnet]] (janela)  
- [[VS Code]] e [[Xcode]]  

---

## 🔺 Domínio Avançado — Segurança, Performance e Integração

### 1. Segurança Avançada
- [[FileVault]] (criptografia de disco)  
- [[Gatekeeper]] e [[Notarization]]  
- [[Firewall]] integrado e regras de rede (`pfctl`)  
- [[TCC]] (TransparencyConsentControl) e [[Privacy Permissions]]

### 2. Performance e Diagnóstico
- [[Activity Monitor]]  
- Ferramentas CLI: `top`, `htop`, `vm_stat`, `iostat`  
- ‎[[Instruments]] (Xcode) para profiling de apps  

### 3. Virtualização e Containers
- [[Parallels Desktop]], [[VMware Fusion]], [[VirtualBox]]  
- [[Docker Desktop for Mac]] e limitações de filesystem  
- [[Multipass]] (Ubuntu VMs leves)

### 4. Integração com Ecossistema Apple
- [[Handoff]] e [[Continuity]]  
- [[iCloud Drive]] e sincronização de arquivos  
- [[Universal Clipboard]], [[AirDrop]], [[Sidecar]]  

### 5. Scripting Avançado e DevOps
- ‌[[zsh scripting]] avançado  
- Ferramentas DevOps: [[Ansible]] (control node no macOS)  
- CLI de cloud: [[AWS CLI]], [[Azure CLI]], [[gcloud CLI]]

---

## 🌐 Tendências e Tecnologias Emergentes

- **[[Apple Silicon]]** (M1, M2): arquitetura ARM e otimizações  
- **[[Virtualização de ARM]]** e containers nativos  
- **[[Ray Tracing]]** em Metal para gráficos  
- **[[SwiftUI]] e [[Catalyst]]** para apps macOS  
- **[[Security Enhancements]]**: T2 / Secure Enclave e Lockdown Mode  
- **[[Machine Learning no macOS]]** (Core ML, Create ML)  

---

## 🎯 Áreas de Especialização
### Possíveis Tópicos:
- [[Automação de Fluxo de Trabalho com Automator e AppleScript]]
- [[Administração de Sistemas macOS em Ambiente Corporativo]]
- [[Gerenciamento de Dispositivos com MDM]]
- [[Desenvolvimento de Apps nativos (Swift/Xcode)]]
- [[Diagnóstico e Manutenção Avançada do macOS]]
- [[Integração de Redes e Serviços Apple]]

### Profissões Associadas:
- [[Suporte Técnico Apple]]
- [[Desenvolvedor Apple]]
- [[SysAdmin Apple/macOS]]
- [[Especialista em Automação Apple]]
- [[Especialista em Gerenciamento de Dispositivos Apple]]

---
