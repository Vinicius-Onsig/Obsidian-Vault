---
Categoria: Área de Estudo
Tipo:
  - "[[Software]]"
  - "[[Hardware]]"
Profissões:
  - "[[Engenheiro de Software]]"
  - "[[Engenheiro de Kernel]]"
  - "[[Administrador de Sistemas]]"
  - "[[Engenheiro de Sistemas]]"
  - "[[Desenvolvedor de Drivers]]"
  - "[[Pesquisador em Sistemas Distribuídos]]"
  - "[[DevOps Engineer]]"
Dificuldade: Alta
Tempo Exigido: 2 a 3 meses
Linguagens:
  - "[[C]]"
  - "[[C++]]"
  - "[[Assembly]]"
  - "[[Python]]"
  - "[[Bash]]"
---

# 🧰 Sistemas Operacionais

## 📌 Tipo da Área
**Tipo:** [[Software]] / Interface com [[Hardware]]  
[[Sistemas Operacionais (SO)]] são componentes essenciais que gerenciam o hardware do computador, fornecendo serviços para softwares e usuários. Envolvem tanto conhecimentos de software quanto noções de hardware e arquitetura de sistemas.

---

## 👨‍💻 Profissões Relacionadas
- [[Engenheiro de Software]]
- [[Administrador de Sistemas]]
- [[Engenheiro de Sistemas]]
- [[Engenheiro de Kernel]]
- [[Desenvolvedor de Drivers]]
- [[Pesquisador em Sistemas Distribuídos]]
- [[DevOps Engineer]] (quando lida com sistema e automação de infraestrutura)

---

## 📊 Nível de Especialização
- **Nível 1 - Generalista**: Conhecimento básico necessário para qualquer profissional de TI.
- **Nível 2 - Reforçado**: Necessário para profissionais que lidam diretamente com infraestrutura, sistemas embarcados ou desenvolvimento de baixo nível.
- **Nível 3 - Especializado**: Domínio necessário para desenvolvedores de kernels, pesquisadores e engenheiros de sistemas complexos.

---

## 🔒 Dificuldade de Aprendizado
| Nível        | Descrição |
|--------------|-----------|
| **Básico**   | Média — Exige familiaridade com o terminal e conceitos como processos e memória |
| **Intermediário** | Alta — Inclui gerenciamento de recursos, concorrência e sistemas de arquivos |
| **Avançado** | Muito Alta — Envolve desenvolvimento de kernels, drivers e compreensão profunda de hardware/software |

---

## 💻 Linguagens de Programação Utilizadas
- [[C]] (principal linguagem para desenvolvimento de SO)
- [[C++]] (para componentes de sistemas)
- [[Assembly]] (nível baixo e drivers)
- [[Python]]/[[Bash]] (scripts de automação e administração)
- [[Rust]] (uso crescente em desenvolvimento seguro de sistemas)

---

## 🛠️ Ferramentas Comuns
- **[[Ambientes Linux]]**: [[Ubuntu]], [[Arch]], [[Fedora]] (para aprendizado e uso profissional)
- **[[Shell]]**: [[Bash]], [[Zsh]]
- **[[Monitoramento]]**: `top`, `htop`, `iotop`, `journalctl`
- **[[Virtualização]]**: [[VirtualBox]], [[QEMU]], [[VMware]]
- **[[Kernel Debugging]]**: [[GDB]], [[strace]], [[dmesg]], [[SystemTap]]
- **[[Build Systems]]**: [[Make]], [[CMake]], [[GCC]]/[[Clang]]

---

## ⏱️ Tempo de Dedicação
| Nível        | Tempo Médio |
|--------------|-------------|
| **Básico**   | 2 a 3 meses para domínio de terminal, comandos, e arquitetura básica |
| **Intermediário** | 4 a 6 meses com foco em concorrência, memória e sistemas de arquivos |
| **Avançado** | 6 meses a 1 ano (ou mais) estudando desenvolvimento de kernel, drivers e SOs personalizados |

---

## 🔹 Domínio Básico — Conceitos e Componentes Principais

1. **[[O que é um Sistema Operacional]]**  
2. **[[Funções Básicas de um SO]]**  
   - [[Gerenciamento de Processos]]  
   - [[Gerenciamento de Memória]]  
   - [[Gerenciamento de Arquivos]]  
   - [[Gerenciamento de I/O]]  
3. **[[Modelos de Escalonamento de Processos]]**  
   - [[Escalonamento Preemptivo vs Não‑Preemptivo]]  
   - [[Algoritmos FCFS, SJF, Round Robin]]  
4. **[[Conceitos de Memória]]**  
   - [[Memória Contígua vs Não‑Contígua]]  
   - [[Particionamento Fixo vs Particionamento Dinâmico]]  
   - [[Swapping]]  
5. **[[Sistemas de Arquivos]]**  
   - [[Hierarquia e Metadados]]  
   - [[Alocação Contígua, Encadeada e Indexada]]  
   - [[Journaling]]  

---

## 🔸 Domínio Intermediário — Mecanismos e Políticas

1. **[[Gerenciamento de Processos Avançado]]**  
   - [[Estados de Processo e PCB]]  
   - [[IPC (Comunicação entre Processos)]]: Pipes, Sockets, Shared Memory  
   - [[Threads vs Processos]]  
2. **[[Gerenciamento de Memória Virtual]]**  
   - [[Paging]] e [[Segmentation]]  
   - [[TLB (Translation Lookaside Buffer)]]  
   - [[Page Replacement Algorithms]]: FIFO, LRU, Clock  
3. **[[Sistemas de Arquivos Modernos]]**  
   - [[EXT4, XFS, Btrfs]]  
   - [[Copy‑on‑Write (CoW)]]  
   - [[Montagem e Cache de Metadados]]  
4. **[[I/O e Drivers]]**  
   - [[Barramentos e Controladores]]  
   - [[Drivers de Dispositivo]]  
   - [[DMA (Direct Memory Access)]]  
5. **[[Segurança e Permissões]]**  
   - [[Modelo de Permissões UNIX]] (rwx, sticky bit)  
   - [[ACLs e SELinux/AppArmor]]  
   - [[Isolamento via Namespaces e Cgroups]]  

---

## 🔺 Domínio Avançado — Concepções e Tópicos Especiais

1. **[[Escalonamento em Sistemas Multiprocessados]]**  
   - [[Afinidade de CPU]]  
   - [[Escalonamento de Threads em SMP/NUMA]]  
   - [[Load Balancing]]  
2. **[[Sincronização e Concorrência]]**  
   - [[Locks, Semáforos, Monitores]]  
   - [[Wait-Free e Lock-Free Data Structures]]  
   - [[Barreiras e Read–Write Locks]]  
3. **[[Virtualização e Containers]]**  
   - [[Hypervisors Tipo 1 vs Tipo 2]]  
   - [[KVM, Xen, VMware]]  
   - [[Docker, LXC e Namespaces]]  
4. **[[Sistemas de Arquivos Distribuídos]]**  
   - [[NFS, SMB/CIFS]]  
   - [[Ceph, GlusterFS]]  
   - [[Erasure Coding e Replicação]]  
5. **[[Tolerância a Falhas e Alta Disponibilidade]]**  
   - [[Checkpoint/Restart]]  
   - [[Live Migration]]  
   - [[Cluster de Alta Disponibilidade]]  

---

## 🌐 Tendências e Tecnologias Emergentes

- **[[Unikernels]]** e kernels especializados  
- **[[eBPF]]** para observabilidade e segurança  
- **[[Microkernels vs Monolíticos]] revisitado  
- **[[Serverless OS]]** e Function-as-a-Service  
- **[[OS for Edge Computing]]** e IoT embarcado 

---

## 🎯 Áreas de Especialização
### Possíveis Tópicos:
- [[Kernel Development]]
- [[Segurança de Sistemas]]
- [[Sistemas Embarcados]]
- [[Sistemas Distribuídos]]
- [[Virtualização e Contêineres]]
- [[Performance e Tuning de Sistemas]]

### Profissões Associadas:
- [[Kernel Developer]]
- [[Engenheiro de Sistemas Operacionais]]
- [[Administrador de Sistemas de Alta Performance]]
- [[Desenvolvedor de Sistemas Embarcados]]
- [[Pesquisador em Arquitetura de Sistemas]]
- [[DevOps/SRE com foco em otimização e tuning de sistemas]]

---
