#### 📅 Data de Criação / Lançamento

- Ano de lançamento: A versão inicial (v1.0) foi lançada em **Julho de 2015**. O projeto começou internamente no Google em 2014.

---

#### 🏢 Desenvolvedora

- Nome da empresa ou comunidade que mantém a ferramenta: Foi originalmente desenvolvido pelo **Google** e, em 2015, foi doado para a **Cloud Native Computing Foundation (CNCF)**, que o mantém como um projeto _open-source_.
- Link oficial: [https://kubernetes.io/pt-br/](https://kubernetes.io/pt-br/)

---

#### 🎯 Finalidade

- Para que serve? É uma plataforma de **orquestração de contêineres** (como Docker) _[[open source|open-source]]_ que automatiza a implantação, o dimensionamento e o gerenciamento de aplicações em contêineres em ambientes de cluster.

- Problemas que resolve:
    - **Gestão de grande escala:** Gerenciar manualmente centenas ou milhares de contêineres espalhados por diversos hosts.
    - **Alta Disponibilidade/Tolerância a falhas:** Garantir que uma aplicação permaneça disponível mesmo que um contêiner ou host falhe (_self-healing_).
    - **[[Escalabilidade]]:** Aumentar ou diminuir automaticamente o número de instâncias de uma aplicação com base na demanda (_auto-scaling_).
    - **Descoberta de Serviço e [[Balanceamento de Carga]]:** Permitir que os contêineres se encontrem e se comuniquem, distribuindo o tráfego de forma eficiente.
    - **[[Rollout|Rollouts]] e [[Rollback|Rollbacks]]:** Implementar atualizações de aplicações de forma controlada e reverter rapidamente em caso de problemas.

- Tipos de usuários: Desenvolvedores (**[[DevOps]]**, Engenheiros de Software), Administradores de Sistemas, Arquitetos de Nuvem, Estudantes de Cloud Computing e Engenharia de Software. É uma ferramenta essencial para equipes que gerenciam microsserviços e aplicações _cloud-native_.

---

#### 📌 Principais Funcionalidades

- **Gerenciamento de Implantação (Deployments):** Permite descrever o estado desejado da aplicação (quantas réplicas, qual imagem de contêiner) e o K8s garante que esse estado seja mantido.
- **Auto-correção (_Self-Healing_):** Reinicia contêineres que falham, substitui contêineres, elimina aqueles que não respondem a verificações de saúde (_health checks_).
- **Descoberta de Serviço e Balanceamento de Carga (Services):** Fornece um nome DNS e um endereço IP estável para um conjunto de Pods (grupos de contêineres), distribuindo o tráfego entre eles.
- **Escalonamento Horizontal (Horizontal Pod Autoscaler - HPA):** Escala automaticamente o número de Pods com base na utilização da CPU ou outras métricas.
- **Gerenciamento de Configuração e Segredos (ConfigMaps e Secrets):** Armazena dados de configuração não sigilosos (ConfigMaps) e dados sensíveis, como senhas e chaves (Secrets), de forma segura e separada do código da aplicação.
- **Gerenciamento de Armazenamento (Volumes e Persistent Volumes):** Gerencia o armazenamento persistente para que os dados não sejam perdidos quando os contêineres morrem ou são reiniciados.

- **Diferenciais:**
    - **Natureza Declarativa:** Você descreve o "o quê" (o estado desejado) em arquivos YAML, e o K8s se encarrega do "como" (alcançar e manter esse estado).
    - **Portabilidade Multi-cloud:** Roda em infraestrutura _on-premises_, em nuvens públicas (AWS, Azure, Google Cloud) e híbridas, evitando _vendor lock-in_.

- **Como usar:** A interação principal é via a ferramenta de linha de comando **`kubectl`**, que se comunica com o _Control Plane_ do cluster Kubernetes (o servidor da API). Arquivos de manifesto [[YAML]] são usados para definir os recursos ([[Pods]], [[Deployments]], [[Services]], etc.).

---

#### 🧠 Contexto de Uso

- Quando e por que alguém escolheria essa ferramenta?
    - **Quando:** Para aplicações que utilizam a arquitetura de **microsserviços** e estão conteinerizadas (Docker, por exemplo), especialmente em ambientes de produção de médio a grande porte, que exigem **alta disponibilidade**, **escalabilidade dinâmica** e **infraestrutura como código (IaC)**.
    - **Por que:** É a solução padrão de mercado para orquestração de contêineres, oferecendo um conjunto robusto de funcionalidades para automatizar operações complexas e garantir a estabilidade e eficiência de aplicações _cloud-native_.

- Exemplos de cenários de uso:
    - **Grandes E-commerces:** Para escalar a aplicação automaticamente em picos de vendas (ex: Black Friday) e garantir que o site nunca caia.
    - **Bancos e Fintechs:** Para hospedar e gerenciar microsserviços críticos com alta disponibilidade e segurança.
    - **Aplicações Multi-cloud:** Para ter a flexibilidade de rodar a mesma aplicação em diferentes provedores de nuvem.

---

#### 💬 Popularidade e Adoção

- É amplamente usada? Por quem? **Sim, é a plataforma de orquestração de contêineres mais popular e dominante do mercado.** É usada por milhares de empresas, desde startups até grandes corporações de tecnologia (ex: Spotify, Google, Amazon, Microsoft, etc.) e serviços governamentais.
- Presença no mercado ou na academia: **Dominante no mercado.** É um requisito comum para vagas de DevOps e Cloud. Na academia e em cursos, é a tecnologia principal ensinada para conteinerização de nível de produção. Todos os grandes provedores de nuvem oferecem um serviço gerenciado de Kubernetes ([[EKS]] na [[AWS]], [[AKS]] no [[Microsoft Azure| Azure]], [[GKE]] no [[Google Cloud]]).

---

#### 💰 Licenciamento

- Gratuita? Open-source? **Sim, é totalmente _open-source_**, licenciado sob a [Licença Apache 2.0](https://www.google.com/search?q=https://github.com/kubernetes/kubernetes/blob/master/LICENSE).

- Possui versão paga? Quais as limitações da versão gratuita?
    - A ferramenta base é **gratuita**.
    - **Versões Paga/Gerenciada:** Os grandes provedores de nuvem (Google Cloud, AWS, Azure, Red Hat OpenShift, etc.) oferecem serviços **gerenciados** (ex: GKE, EKS, AKS) onde a manutenção do _Control Plane_ é delegada ao provedor, cobrando pelo serviço e pelos recursos de infraestrutura subjacentes (VMs, rede, armazenamento). Não há limitações na versão _open-source_, mas a complexidade de gerenciar um cluster de produção por conta própria é o principal fator que leva à adoção de serviços gerenciados pagos.

---

#### 🛠️ Instalação e Plataformas

- Sistemas operacionais suportados: Roda em hosts **Linux** e **Windows Server** (com suporte a contêineres Windows). O _Control Plane_ é geralmente executado em máquinas Linux.

- Como instalar (resumo ou link para instruções):
    - Para uso local/aprendizado: Usar ferramentas como **Minikube**, **k3s**, ou **Docker Desktop** (que inclui um cluster K8s local).
    - Para ambientes de produção: Utilizar ferramentas como **kubeadm** ou optar por um serviço gerenciado em nuvem (GKE, EKS, AKS).
    - **Instruções Oficiais:** [https://kubernetes.io/pt-br/docs/setup/](https://kubernetes.io/pt-br/docs/setup/) (Para instalação de componentes, CLI, etc.)

---

#### 📚 Recursos de Aprendizado

- Documentação oficial: **Extremamente completa e bem mantida.** [https://kubernetes.io/pt-br/docs/home/](https://kubernetes.io/pt-br/docs/home/)

- Tutoriais recomendados: Os **Tutoriais Interativos** (_Kubernetes Basics_) na documentação oficial são um excelente ponto de partida.
    - [https://kubernetes.io/pt-br/docs/tutorials/kubernetes-basics/](https://kubernetes.io/pt-br/docs/tutorials/kubernetes-basics/)

- Cursos, vídeos, blogs úteis:
    - Certificações **CKA (Certified Kubernetes Administrator)** e **CKAD (Certified Kubernetes Application Developer)** mantidas pela CNCF são o padrão de mercado e guiam excelentes caminhos de estudo.
    - Canais no YouTube e blogs especializados em DevOps/Cloud Computing (ex: LinuxTips, canais de provedores de nuvem).

---

#### ⚖️ Alternativas

- Outras ferramentas similares:
    - **[[Docker Swarm]]:** Mais simples, mas menos rico em recursos e menos adotado para produção em larga escala.
    - **[[HashiCorp Nomad]]:** Alternativa leve e flexível que também orquestra contêineres e outros tipos de _workloads_.
    - **[[Red Hat OpenShift]]:** Distribuição de Kubernetes de nível empresarial com ferramentas adicionais e foco em segurança.
    - **[[Amazon ECS]]/[[AWS Fargate]]:** Serviço de orquestração nativo da AWS, ideal para quem está _all-in_ na AWS e busca menor complexidade que K8s "puro".

- Comparativo rápido: O Kubernetes é, de longe, o mais rico em funcionalidades e o padrão da indústria, mas as alternativas podem ser mais simples para casos de uso específicos ou ambientes menores (ex: Docker Swarm, Nomad, k3s/MicroK8s).

---

#### ✅ Vantagens

- **Portabilidade:** Roda em qualquer ambiente (local, nuvem pública, nuvem privada).
- **Escalabilidade Automática (Auto-scaling):** Lida com picos de tráfego de forma eficiente.
- **Alta Disponibilidade (_Self-Healing_):** Garante a resiliência das aplicações.
- **Ecossistema:** Possui o maior ecossistema de ferramentas, operadores e integrações do mercado.
- **Comunidade:** Grande e ativa comunidade _open-source_ e amplo suporte da indústria.

#### ⚠️ Desvantagens ou Limitações

- **Curva de Aprendizado íngreme:** É notoriamente complexo, com muitos componentes e conceitos ([[Pods]], [[Services]], [[Deployments]], [[ReplicaSets]], etc.) que exigem dedicação para o domínio.
- **Complexidade Operacional (em ambientes _self-managed_):** Gerenciar um cluster Kubernetes em produção, mantê-lo atualizado e seguro é uma tarefa complexa e exige equipes experientes.
- **Overhead de Recursos:** Para aplicações muito pequenas ou simples, o K8s pode ser um _overkill_ e consumir mais recursos do que o necessário.
- **Configuração Extensa:** Exige a escrita e manutenção de arquivos de manifesto YAML para cada recurso.

