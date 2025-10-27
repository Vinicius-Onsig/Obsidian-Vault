## ❗Definição

Um **Container** (ou Contêiner) em computação é um ambiente de execução isolado, leve e portátil que agrupa o código de um aplicativo, suas bibliotecas, arquivos de configuração e todas as dependências necessárias para que ele funcione de forma consistente, independentemente do ambiente hospedeiro (como o sistema operacional ou a infraestrutura). É uma forma de empacotar o software de modo que ele "rode em qualquer lugar" exatamente da mesma maneira, resolvendo o famoso problema de "na minha máquina funciona". Diferentemente das Máquinas Virtuais (VMs), os _containers_ compartilham o _kernel_ (núcleo) do sistema operacional _host_, o que os torna muito mais rápidos para iniciar e mais eficientes em termos de uso de recursos.

## 🗒️ Notas Principais

- **Objetivo do conceito:**
    - Garantir a portabilidade e a execução consistente de aplicações em diferentes ambientes (desenvolvimento, teste, produção, nuvem, on-premises).
    - Isolar processos de aplicações para que um não interfira no outro, aumentando a estabilidade do sistema.
    - Facilitar o desenvolvimento, teste e implantação rápida (CI/CD - Integração Contínua e Entrega Contínua).

- Como funciona:
    - **Compartilhamento de Kernel:** Os _containers_ são construídos sobre o _kernel_ do sistema operacional _host_ (por exemplo, Linux). Eles não precisam de um sistema operacional convidado completo, como as VMs.
    - **Uso de Namespaces e cgroups:** No Linux, o isolamento é fornecido por tecnologias como _Namespaces_ (que isolam a visão de um processo sobre o sistema, como rede, IDs de processo e montagens de disco) e _cgroups_ (_control groups_, que limitam e monitoram o uso de recursos de hardware, como CPU e memória).
    - **Imagens de Container:** O _container_ é criado a partir de uma **Imagem de Container** (um modelo somente leitura que contém o código da aplicação, bibliotecas, dependências e configurações). A imagem é a "receita" e o _container_ é a "instância em execução" dessa receita.
    - **Camadas (Layering):** As imagens geralmente são construídas em camadas. Quando um _container_ é executado, uma camada gravável é adicionada ao topo das camadas somente leitura da imagem, permitindo que a aplicação faça alterações, mas mantendo a imagem base imutável.

- **História do Conceito:**
    - **1979:** Introdução do `chroot` no UNIX Version 7, uma forma primitiva de isolamento que altera o diretório raiz de um processo.
    - **2000:** Lançamento do **FreeBSD Jails**, uma forma mais completa de isolamento de processos e recursos.
    - **2008:** Introdução dos **cgroups** (Control Groups) e **Namespaces** no _kernel_ Linux, as tecnologias fundamentais para a conteinerização moderna.
    - **2008:** Lançamento do **LXC** (Linux Containers), a primeira implementação completa da tecnologia de _containers_ no Linux usando _cgroups_ e _Namespaces_.
    - **2013:** Lançamento do **Docker**, que revolucionou o mercado ao simplificar o processo de construção, distribuição e execução de _containers_ com uma interface de linha de comando amigável e um formato de imagem padronizado.
    - **2014-2015:** Crescimento do ecossistema e surgimento do **Kubernetes** (plataforma de orquestração de _containers_) e do **OCI** (Open Container Initiative) para padronizar formatos de imagens e tempos de execução.

- **Tipos e Classificações:**
    - **Containers Baseados em SO (Containers Leves):** São o tipo mais comum (como Docker, containerd, Podman). Compartilham o kernel do host. São rápidos, leves e o padrão na indústria.
    - **Containers em Sandbox/Kernel Próprio:** Uma variação que usa uma camada de virtualização leve ou um _kernel_ isolado para fornecer um isolamento de segurança mais forte do que os _containers_ leves, sendo mais parecidos com VMs em termos de segurança, mas mais leves (ex: Kata Containers, gVisor).

- Exemplos:
    - **Docker:** É o motor de _container_ mais popular. Um arquivo chamado `Dockerfile` é usado para definir como a imagem deve ser construída.

    ```Dockerfile
     # Dockerfile simples para uma aplicação web Python
     FROM python:3.9-slim  # Imagem base
     WORKDIR /app          # Define o diretório de trabalho
     COPY requirements.txt . # Copia a lista de dependências
     RUN pip install -r requirements.txt # Instala as dependências
     COPY . .              # Copia o código da aplicação
     EXPOSE 8000           # Porta que o container irá expor
     CMD ["python", "app.py"] # Comando para iniciar a aplicação
    ```
    
    - **Explicação:** Este _Dockerfile_ define uma imagem que inicia a partir de um Python leve, copia o código de uma aplicação, instala as dependências e define o comando para rodar a aplicação. Essa imagem pode então ser usada para criar um _container_ que sempre executará a aplicação Python da mesma forma, em qualquer lugar que tenha Docker.

- Vantagens e Desvantagens:
    - **Vantagens:**
        - **Portabilidade:** "Construa uma vez, execute em qualquer lugar."
        - **Leveza:** Inicialização em segundos e menor consumo de recursos em comparação com VMs.
        - **Consistência:** O ambiente de execução é empacotado, eliminando inconsistências entre ambientes.
        - **Isolamento:** Processos isolados uns dos outros e do sistema _host_.
        - **Escalabilidade:** Fáceis de replicar e dimensionar, especialmente com orquestradores (Kubernetes).

	- **Desvantagens:**
        - **Segurança do Kernel Compartilhado:** Como todos os _containers_ compartilham o mesmo _kernel_ do _host_, uma vulnerabilidade crítica no _kernel_ pode afetar todos os _containers_. O isolamento não é tão rígido quanto o de VMs.
        - **Persistência de Dados:** Dados escritos dentro do _container_ são efêmeros (perdidos quando o _container_ é removido), exigindo o uso de volumes externos (armazenamento persistente).
        - **Complexidade de Orquestração:** Gerenciar um grande número de _containers_ manualmente é complexo, exigindo ferramentas como Kubernetes.

- **Conteúdos relacionados:**
	- [[Virtualização]](Entender VMs ajuda a comparar com containers.)
    - [[Máquinas Virtuais (VMs)]] (Para comparação com _containers_).
    - [[Docker]] (A ferramenta mais popular para gerenciamento de _containers_).
    - [[Kubernetes]] (K8s) (Orquestração de _containers_).
    - [[Microsserviços]] (Arquitetura que se beneficia enormemente de _containers_).
    - CI/CD ([[Integração Contínua (CI)|Integração Contínua]] e [[Entrega Contínua (CD)|Entrega Contínua]]).

---

## 🖊️ Citações

 - "O contêiner é uma unidade padrão de software que agrupa o código de um aplicativo e todas as suas dependências para que o aplicativo possa ser executado de forma rápida e confiável de um ambiente de computação para outro." - _Baseado nas definições de mercado, como Docker e CNCF (Cloud Native Computing Foundation)_

---

## ❓Coluna de Perguntas

- Qual a principal diferença entre um _Container_ e uma Máquina Virtual (VM) em termos de arquitetura e uso de recursos?
- O que são _Namespaces_ e _cgroups_ no contexto de _containers_ Linux?
- Qual a finalidade de uma **Imagem de Container** e como ela se relaciona com um **Container** em execução?
- O que é Orquestração de _Containers_ e por que ela é necessária em um ambiente de produção com muitos _containers_?
- Quais são as principais vulnerabilidades de segurança em containers?
- Quais são os desafios de segurança específicos da conteinerização devido ao compartilhamento do _kernel_?
- Como otimizar o tamanho de uma imagem de container?
- O que é persistência de dados em _containers_ e como ela é resolvida?

---

## 🧠 Resumo

Containers são uma tecnologia de virtualização leve que empacota aplicações e suas dependências em unidades portáteis e isoladas (Imagens), que garantem a execução consistente em qualquer ambiente. Diferente das Máquinas Virtuais, os _containers_ compartilham o _kernel_ do sistema operacional _host_, o que resulta em um _boot_ quase instantâneo e um uso de recursos significativamente menor. Essa leveza e portabilidade tornaram os _containers_, sendo o Docker o principal _runtime_ e o Kubernetes a principal plataforma de orquestração, pilares fundamentais para o desenvolvimento moderno de software, especialmente em arquiteturas de microsserviços e práticas de DevOps.

---

## 🔄 Sugestão de Atividades

- Instalar o **Docker Desktop** (ou **Podman**) na sua máquina e rodar seu primeiro _container_ (`docker run hello-world`).
- Escrever um **Dockerfile** simples para uma aplicação de sua preferência (ex: uma página HTML estática, um servidor Node.js ou Flask) e construir a imagem (`docker build`).
- Rodar o _container_ criado e mapear uma porta para acessá-lo no navegador (`docker run -p <porta_host>:<porta_container>`).
- Estudar e aplicar o conceito de **Volumes** para garantir que os dados de um _container_ sejam persistentes.

---

## 🧩 Áreas do Conhecimento Relacionadas

- [[DevOps]]
- [[Cloud Computing]]
- Arquitetura de [[Microsserviços]]
- [[Domínio de Utilização de SO (Linux)]]

---

## 🧩 Bibliografia

1. Site: [Documentação Oficial do Docker](https://docs.docker.com/) (Para guias e referências práticas).
2. Site: [Documentação Oficial do Kubernetes](https://kubernetes.io/docs/home/) (Para aprofundamento em orquestração).
3. Livro: _Docker e Kubernetes: Desenvolvimento, entrega e operações de aplicações com containers_ (Procure por edições atualizadas em português).

