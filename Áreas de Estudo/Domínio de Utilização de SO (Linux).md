# 🐧 Domínio de Utilização de SO: Linux

## 📌 Tipo da Área
**Tipo:** [[Software]] / [[Sistema Operacional]] / [[Infraestrutura ]] 
Este domínio cobre o uso do sistema operacional **Linux**, desde interfaces gráficas (desktop) até ambientes em linha de comando (servidores), focando em operações, administração, automação e segurança. Linux é amplamente usado em servidores, cloud computing, DevOps, embarcados e até desktops técnicos.

---

## 👨‍💻 Profissões Relacionadas
- [[Administrador de Sistemas Linux]]
- [[DevOps Engineer]]
- [[Engenheiro de Nuvem]]
- [[Analista de Infraestrutura]]
- [[SysAdmin]]
- [[Engenheiro de Plataforma]]
- [[Profissional de Segurança da Informação]]
- [[Desenvolvedor Backend]] (em ambiente Linux)

---

## 📊 Nível de Especialização
- **Nível 1 - Generalista**: Útil para desenvolvedores, usuários técnicos e estudantes.
- **Nível 2 - Reforçado**: Necessário para infraestrutura, servidores e ambientes de produção.
- **Nível 3 - Especializado**: Essencial para administradores, engenheiros de cloud, DevOps e profissionais de segurança.

---

## 🔒 Dificuldade de Aprendizado
| Nível        | Descrição |
|--------------|-----------|
| **Básico**   | Média — Interface amigável nas distros desktop, mas exige leitura e terminal |
| **Intermediário** | Alta — Requer domínio do terminal, permissões, pacotes e serviços |
| **Avançado** | Muito Alta — Envolve scripts, redes, segurança, monitoramento e troubleshooting profundo

---

## 💻 Linguagens de Suporte e Automação
- **[[Bash]]** — shell scripting e automação
- **[[Python]]** — scripts administrativos e utilitários
- **[[Perl]] / [[awk]] / [[sed]]** — manipulação de texto
- **[[YAML]]** — configuração de serviços
- **[[C]]** — núcleo do Linux e bibliotecas do sistema

---

## 🛠️ Ferramentas Comuns
- **Distribuições:** [[Ubuntu]], [[Debian]], [[CentOS]], [[Fedora]], [[Arch, Linux Mint]], [[RHEL]]
- **Gerenciadores de pacotes:** [[apt]], [[yum]]/[[dnf]], [[pacman]], [[snap]], [[flatpak]]
- **Gerenciadores de serviços:** [[systemd]], [[init]], [[service]]
- **Monitoramento:** [[top]], [[htop]], [[iotop]], [[journalctl]], [[netstat]], [[ss]]
- **Gerenciamento de discos:** [[fdisk]], [[lsblk]], [[mount]], [[parted]]
- **Ferramentas de rede:** [[ping]], [[curl]], [[netplan]], [[ifconfig_ip|ifconfig/ip]], [[ssh]]
- **Automação e configuração:** [[cron]], [[Ansible]], [[systemctl]], [[udev]]
- **Virtualização/Contêineres:** [[KVM]], [[LXC]], [[Docker]]

---

## ⏱️ Tempo de Dedicação
| Nível        | Tempo Médio |
|--------------|-------------|
| **Básico**   | 1 a 2 meses para uso desktop e comandos básicos |
| **Intermediário** | 3 a 6 meses com foco em terminal, serviços e administração |
| **Avançado** | 1 ano ou mais com domínio de servidores, redes, scripts e segurança

---


## 🔹 Domínio Básico — Conceitos e Comandos Essenciais

### 1. Fundamentos do Linux
- [[O que é Linux]]  
- [[Distribuições Linux]]: [[Ubuntu]], [[Debian]], [[Fedora]], [[CentOS]]  
- [[Kernel vs Userland]]  
- [[Sistema de Arquivos Linux]]: [[Ext4]], [[XFS]], [[Btrfs]]

### 2. Comandos Básicos de Terminal
- [[Navegação de Diretórios]]: `cd`, `ls`, `pwd`  
- [[Manipulação de Arquivos]]: `cp`, `mv`, `rm`, `touch`, `mkdir`, `rmdir`  
- [[Visualização de Conteúdo]]: `cat`, `less`, `head`, `tail`  
- [[Permissões e Propriedades]]: `chmod`, `chown`, `chgrp`

### 3. Gerenciamento de Pacotes
- [[APT]] (Debian/Ubuntu)  
- [[YUM]] / [[DNF]] (Fedora/CentOS)  
- [[Snap]] e [[Flatpak]]  

### 4. Processos e Recursos
- [[Listar Processos]]: `ps`, `top`, `htop`  
- [[Gerenciar Processos]]: `kill`, `pkill`, `nice`, `renice`  
- [[Uso de Recursos]]: `df`, `du`, `free`, `uptime`

### 5. Edição de Arquivos de Texto
- [[vim]]  
- [[nano]]  
- [[sed]] e [[awk]] (básico)

---

## 🔸 Domínio Intermediário — Administração e Redes

### 1. Gerenciamento de Usuários e Grupos
- [[adduser]] / [[useradd]], [[usermod]], [[userdel]]  
- [[passwd]]  
- [[sudo]] e [[visudo]]  
- [[/etc/passwd]], [[/etc/group]]

### 2. Serviços e Daemons
- [[systemd]]: `systemctl`, `journalctl`  
- [[SysVinit]] (conceitos)  
- [[Configuração de Serviços]] (`.service`, `.timer`)

### 3. Redes e SSH
- [[ifconfig]] / [[ip]]  
- [[netstat]] / [[ss]]  
- [[Configuração de Rede]] (`/etc/network/interfaces`, `netplan`)  
- [[SSH]]: `ssh`, `scp`, `rsync`, [[OpenSSH]]

### 4. Armazenamento e Montagem
- [[Particionamento]]: `fdisk`, `gdisk`  
- [[LVM]] (Logical Volume Manager)  
- [[Montagem e Auto‑mount]]: `mount`, `/etc/fstab`

### 5. Logs e Monitoramento
- [[Logs do Sistema]]: `/var/log/syslog`, `/var/log/auth.log`  
- [[Logrotate]]  
- [[Monitoramento de Serviços]]: Nagios, Zabbix (introdução)

---

## 🔺 Domínio Avançado — Automação, Segurança e Desempenho

### 1. Automação e Scripting
- [[Bash Scripting]]: loops, funções, condicionais  
- [[Cron]] e [[systemd timers]]  
- [[Ansible]] (introdução)

### 2. Segurança Avançada
- [[Firewall]]: `iptables`, `nftables`, [[ufw]]  
- [[SELinux]] e [[AppArmor]]  
- [[SSH Hardened]] (chroot, chaves, configurações)

### 3. Performance e Tuning
- [[Kernel Tuning]]: `/etc/sysctl.conf`  
- [[Cgroups]] e [[namespaces]]  
- [[Benchmarking]]: `iperf`, `stress`, `fio`

### 4. Alta Disponibilidade e Cluster
- [[Pacemaker]] / [[Corosync]]  
- [[DRBD]] (replicação de bloco)  
- [[HAProxy]] e [[Keepalived]]

### 5. Contêineres e Virtualização
- [[Docker]]: comandos básicos, Dockerfile  
- [[Kubernetes]] (conceitos)  
- [[KVM]] / [[QEMU]] / [[libvirt]]

---

## 🌐 Tendências e Tecnologias Emergentes

- **[[Linux em Edge e IoT]]**  
- **[[Kernel Modules e eBPF]]**  
- **[[Container Security]]** (gVisor, Kata Containers)  
- **[[GitOps]]** para configuração de infra  
- **[[Immutable Infrastructure]]** com Linux  
- **[[Linux em Cloud-Native]]** e distros especializadas (Alpine, Bottlerocket)


---

## 🎯 Áreas de Especialização
### Possíveis Tópicos:
- [[Administração de Servidores Linux]]
- [[Segurança de Sistemas Linux]]
- [[Automação com Bash e Python]]
- [[Linux para Cloud e DevOps (com Docker e Kubernetes)]]
- [[Gerenciamento de Redes Linux]]
- [[Linux Embarcado]]
- [[Compilação e Customização do Kernel]]

### Profissões Associadas:
- [[SysAdmin Linux]]
- [[Engenheiro de Cloud/Plataforma]]
- [[Especialista em Segurança Linux]]
- [[Analista de Infraestrutura]]
- [[DevOps Engineer]]
- [[Especialista em Sistemas Embarcados Linux]]

---
