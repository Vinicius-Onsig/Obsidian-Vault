### 📝 Docker: Plataforma de [[Conteinerização]]

#### 📅 Data de Criação / Lançamento

- Ano de lançamento: 2013 (Lançamento inicial em março de 2013, projeto _open-source_)

---

#### 🏢 Desenvolvedora

- Nome da empresa ou comunidade que mantém a ferramenta: **Docker, Inc.** (Originalmente um projeto interno da dotCloud)
- Link oficial: [https://www.docker.com/](https://www.docker.com/)


---

#### 🎯 Finalidade

- Para que serve?: É uma plataforma que usa **virtualização de nível de sistema operacional** (conteinerização) para empacotar, distribuir e executar aplicações e suas dependências em ambientes isolados e portáveis, chamados **contêineres**.
- Problemas que resolve:
    - **"Funciona na minha máquina"**: Garante a consistência do ambiente de execução, eliminando problemas de dependência e configuração de ambiente entre o desenvolvimento, teste e produção.
    - **Implantação Lenta e Complexa (Deploy)**: Automatiza a implantação de aplicações.
    - **Inconsistência de Ambientes**: Permite empacotar o código, _runtime_, bibliotecas e configurações em um único pacote, garantindo que o ambiente seja o mesmo em qualquer lugar.

- Tipos de usuários:
    - **Desenvolvedores** (configuração de ambiente local, teste unitário e de integração)
    - **Engenheiros de Software/DevOps** (CI/CD, automação de _deploy_, arquiteturas de microsserviços)
    - **Cientistas de Dados** (replicabilidade de experimentos e ambientes)
    - **Estudantes** (para configurar ambientes de estudo complexos rapidamente)
    - **Administradores de Sistemas/Infraestrutura** (gerenciamento e escalabilidade de aplicações)

---

#### 📌 Principais Funcionalidades

- Lista com bullet points:
    - **Criação de Imagens** (via **Dockerfile**): Definição de ambientes a partir de um arquivo de texto.
    - **Gerenciamento de Contêineres**: Comandos para iniciar, parar, inspecionar e remover contêineres.
    - **Docker Hub/Registries**: Repositórios para armazenar e compartilhar **Imagens** de contêineres (públicas e privadas).
    - **Docker Compose**: Ferramenta para definir e executar aplicações multi-contêineres (ex.: _backend_, _frontend_ e banco de dados) usando um único arquivo de configuração (YAML).
    - **Docker Engine**: O motor que constrói e executa contêineres Docker.

- Diferenciais (se houver):
    - **Portabilidade Incomparável**: O contêiner roda da mesma forma em qualquer sistema com Docker.
    - **Leveza e Velocidade**: Contêineres compartilham o kernel do sistema operacional _host_, sendo muito mais leves e iniciando mais rapidamente do que Máquinas Virtuais (VMs).
    - **Sistema de Camadas (_Layers_)**: As Imagens são construídas em camadas, otimizando o _build_ (apenas as mudanças são reconstruídas) e a distribuição (apenas as diferenças (_deltas_) são transferidas).

- Como usar:
    1. **Escreva um `Dockerfile`**: Define o ambiente (SO base, código, dependências, comandos de inicialização).
    2. **Crie a Imagem**: Use `docker build -t nome-da-imagem .`
    3. **Execute o Contêiner**: Use `docker run -d -p 8080:80 nome-da-imagem`
    4. **(Para multi-contêineres)**: Use `docker compose up` com um arquivo `docker-compose.yml`.

---

#### 🧠 Contexto de Uso

- Quando e por que alguém escolheria essa ferramenta?:
    - **Consistência de Ambiente**: Para garantir que o código que funciona no computador do desenvolvedor funcione exatamente igual na produção e nos testes (evita retrabalho e _bugs_ de ambiente).
    - **[[Microsserviços]]**: Para isolar cada serviço em seu próprio contêiner, facilitando o gerenciamento, a atualização e a escalabilidade de cada parte da aplicação.
    - **CI/CD ([[Integração Contínua (CI)|Integração Contínua]]/[[Entrega Contínua (CD)|Entrega Contínua]])**: Para criar ambientes de teste e _deploy_ rápidos e descartáveis.
    - **Hospedagem de Aplicações**: Para otimizar o uso de recursos e simplificar a migração entre diferentes infraestruturas (local, nuvem, _on-premise_).

- Exemplos de cenários de uso:
    1. **Desenvolvimento Local**: Um desenvolvedor precisa rodar sua aplicação Python, um banco de dados PostgreSQL e um servidor Redis. Ele usa o Docker Compose para subir os três serviços com um único comando, isolando as dependências.
    2. **Teste e Qualidade**: A equipe de QA (Garantia de Qualidade) executa testes automatizados em um novo _build_ da aplicação dentro de um contêiner, garantindo que o ambiente seja idêntico ao de produção antes do _deploy_.
    3. **Implantação em Produção**: A aplicação é entregue ao servidor de produção como uma Imagem Docker, que é executada em segundos, garantindo uma implantação rápida e confiável.

---

#### 💬 Popularidade e Adoção

- É amplamente usada? Por quem?: **Sim, extremamente amplamente usada.** É uma das ferramentas mais adotadas no universo de desenvolvimento de software e DevOps. É a base para a maioria das arquiteturas de microsserviços.
    - **Usada por**: Desenvolvedores individuais, pequenas _startups_ e grandes corporações de tecnologia (Microsoft, Google, Amazon, Red Hat, etc.).
- Presença no mercado ou na academia: **Dominante no mercado** de conteinerização. É uma habilidade básica e frequentemente requerida para a maioria das vagas de desenvolvedor e _cloud/DevOps_. É ensinada em cursos de graduação e pós-graduação em engenharia de software e ciência da computação.

---

#### 💰 Licenciamento

- Gratuita? Open-source?:
    - O **Docker Engine** (o motor de execução) e a maioria das ferramentas de linha de comando são **Open-source** (Apache License 2.0).
    - O **Docker Desktop** (aplicativo com interface gráfica para Windows/Mac) é **gratuito para uso pessoal, educação, projetos _open-source_ e pequenas empresas** (menos de 250 funcionários E menos de US$ 10 milhões em receita anual).

- Possui versão paga? Quais as limitações da versão gratuita?:
    - **Sim**, possui planos pagos (Pro, Team e Business).
    - **Limitações da versão gratuita (Docker Desktop):** Empresas maiores (que excedem os limites de funcionários/receita) precisam adquirir uma licença paga para uso comercial do Docker Desktop. As ferramentas básicas do Docker Engine no Linux geralmente não são afetadas por essas restrições.

---

#### 🛠️ Instalação e Plataformas

- Sistemas operacionais suportados: **Linux, Windows e macOS.**
- Como instalar (resumo ou link para instruções):
    - **Windows/macOS:** Instale o **Docker Desktop**, que inclui o Docker Engine, Docker CLI, Docker Compose e Kubernetes opcional.
    - **Linux:** Instale o **Docker Engine** diretamente via gerenciador de pacotes da distribuição (ex: `apt` no Ubuntu, `yum`/`dnf` no Fedora/CentOS), que é a forma mais comum.
    - _Link para instruções de instalação:_ [https://docs.docker.com/get-started/](https://docs.docker.com/get-started/) (procure por "Download and install")

---

#### 📚 Recursos de Aprendizado

- Documentação oficial: **[https://docs.docker.com/](https://docs.docker.com/)** (Excelente e o recurso mais importante).

- Tutoriais recomendados:
    - **Docker Get Started Guides** na documentação oficial (Guia passo a passo para iniciantes).
    - Tutoriais práticos no **Docker Hub** ao explorar imagens.

- Cursos, vídeos, blogs úteis:
    - Canais no YouTube focados em DevOps e Cloud Computing.
    - Cursos em plataformas como Alura, DIO, Udemy, Coursera, etc.
    - Blog posts e tutoriais em sites como freeCodeCamp e Medium.

---

#### ⚖️ Alternativas

- Outras ferramentas similares:
    - **Podman**: Motor de contêineres sem _daemon_ (processo em segundo plano), compatível com a CLI do Docker, focado em segurança (não requer privilégios de _root_).
    - **LXC/LXD**: Soluções de conteinerização de nível de sistema operacional mais antigas e de baixo nível.

- Comparativo rápido (se necessário):
    - **Docker vs. Máquinas Virtuais (VMs):** Docker é mais leve e rápido (compartilha o kernel), VMs oferecem isolamento total (cada uma tem seu próprio SO/kernel).
    - **Docker vs. Kubernetes (K8s):** Docker cria e gerencia **contêineres** individuais; **Kubernetes** é uma plataforma de **orquestração** que gerencia e escala _clusters_ de contêineres (muitas vezes, contêineres Docker). Elas são complementares.

---

#### ✅ Vantagens

- O que ela faz bem?:
    - **Portabilidade e Consistência**: O principal benefício, garantindo que o software funcione de forma idêntica em qualquer ambiente.
    - **Inicialização Rápida**: Contêineres iniciam em segundos.
    - **Uso Eficiente de Recursos**: Mais leve que máquinas virtuais, permitindo rodar mais serviços em menos hardware.
    - **Isolamento de Aplicações**: Isola a aplicação e suas dependências sem o peso de um SO completo.
    - **Integração com CI/CD**: Facilita a automação e entrega contínua.
    - **Ecossistema Robusto**: Grande comunidade, ampla documentação e integração com quase todas as ferramentas de nuvem e DevOps.

#### ⚠️ Desvantagens ou Limitações

- Pontos fracos, dificuldades ou críticas comuns:
    - **Curva de Aprendizado (para conceitos avançados)**: Conceitos como redes, volumes e orquestração (Compose, Swarm) exigem estudo.
    - **Segurança (Isolamento de Kernel)**: Por compartilhar o kernel do _host_, o isolamento de segurança não é tão completo quanto o de uma VM (embora seja seguro para a maioria dos casos de uso).
    - **Persistência de Dados**: Por padrão, dados dentro do contêiner não são persistidos, sendo necessário o uso de **Volumes** para armazenamento permanente.
    - **Orquestração Necessária para Escala**: O Docker sozinho não é suficiente para gerenciar, escalar e garantir alta disponibilidade de dezenas/centenas de contêineres em produção, exigindo ferramentas como Kubernetes ou Docker Swarm.

