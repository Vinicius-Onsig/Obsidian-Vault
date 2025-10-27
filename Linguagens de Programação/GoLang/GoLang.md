## 🧠 História

Go, também conhecida como Golang, foi criada no Google por uma equipe liderada por Robert Griesemer, Rob Pike e Ken Thompson (um dos criadores do Unix e da linguagem C). O desenvolvimento começou em 2007 como um projeto interno para resolver problemas de escalabilidade em sistemas grandes, como compiladores lentos e dependências complexas em linguagens como C++. O lançamento público ocorreu em novembro de 2009 como um projeto open-source, com a versão 1.0 em março de 2012.
Principais marcos:
- **2009**: Anúncio inicial e código-fonte liberado sob licença BSD-like.
- **2012**: Go 1.0, introduzindo estabilidade na API e compatibilidade binária.
- **2015**: Go 1.5, com compilador escrito em Go (auto-hospedado).
- **2017-2018**: Suporte a módulos (Go modules) em Go 1.11-1.13, substituindo ferramentas como dep.
- **2020**: Go 1.15-1.16, melhorias em performance e generics introduzidos experimentalmente.
- **2022**: Go 1.18, lançamento oficial de generics (tipos parametrizados).
- **2023-2024**: Go 1.21-1.23, foco em performance (otimizações no runtime), melhorias em tracing e suporte a iteradores. A linguagem evoluiu para enfatizar simplicidade, concorrência e deploy eficiente, com adoção crescente em cloud-native apps.

## 📚 Influências / Base

Go foi criada para ser uma linguagem simples e eficiente, combinando as melhores características de outras linguagens, mas simplificando-as ou eliminando partes que eram consideradas complexas ou ineficientes.
- **Linguagem C:** Go se inspira na sintaxe procedural de C e na compilação rápida, visando a eficiência de linguagens de sistema. O fato de Ken Thompson (um dos criadores do C e do Unix) ser um dos designers é uma influência direta na filosofia _minimalista_ e de _baixo nível_ (no sentido de controle de máquina) de Go.
- **Linguagens de Programação de Sistemas Concurrentes (como Alef e Limbo):** Rob Pike e Ken Thompson também estiveram envolvidos em linguagens focadas em concorrência, o que levou Go a incorporar a concorrência como uma característica fundamental e nativa, utilizando **Goroutines** e **Canais** (Channels), inspirados no _Communicating Sequential Processes_ (CSP) de Hoare.
- **Pascal / Modula / Oberon:** Influências na sintaxe limpa, tipagem forte e modularidade.


## 🧾 Notação / Sintaxe

A sintaxe de Go é minimalista e projetada para ser clara e legível.

| **Construção**             | **Exemplo de Sintaxe**                                                  | **Observações**                                                                                                  |
| -------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Pacote (Module)**        | `package main`                                                          | Todo arquivo Go deve pertencer a um pacote. `main` é o ponto de entrada de um executável.                        |
| **Importação**             | `import "fmt"`                                                          | Importa pacotes. Parênteses (`()`) podem agrupar várias importações.                                             |
| **Função**                 | `func nomeDaFuncao(parametro Tipo) RetornoTipo { ... }`                 | A palavra-chave `func` define funções. O tipo vem após o nome do parâmetro.                                      |
| **Decl. Variável (Longa)** | `var nome string = "Go"`                                                | Declaração padrão com palavra-chave `var`, nome e tipo explícito.                                                |
| **Decl. Variável (Curta)** | `idade := 30`                                                           | O operador `:=` (disponível apenas dentro de funções) declara e inicializa a variável, inferindo o tipo (`int`). |
| **Constante**              | `const PI = 3.14`                                                       | Palavra-chave `const`.                                                                                           |
| **Estrutura Condicional**  | `if idade >= 18 { fmt.Println("Maior") } else { fmt.Println("Menor") }` | Não requer parênteses ao redor da condição.                                                                      |
| **Laço de Repetição**      | `for i := 0; i < 5; i++ { ... }`                                        | Apenas a palavra-chave `for` é usada, substituindo `while` e `do-while`.                                         |

## 🧰 Uso comum

Go foi projetada para lidar com problemas de infraestrutura e aplicações de rede de grande escala.

- **Desenvolvimento Web/Backend:** É a área de uso mais comum. É amplamente utilizada para construir APIs RESTful de alto desempenho, microsserviços e servidores web eficientes devido à sua concorrência nativa.
- **Ferramentas de Linha de Comando (CLI):** A compilação estática em um único binário e o desempenho tornam Go ideal para construir ferramentas CLI robustas para DevOps e infraestrutura.
- **Infraestrutura e DevOps:** Projetos como Docker e Kubernetes são escritos em Go, demonstrando sua força em orquestração de contêineres e sistemas distribuídos.
- **Sistemas de Rede:** Para sistemas que exigem alta performance em rede, como proxies, balanceadores de carga e sistemas de mensagens.


## 🧩 Paradigmas suportados

Go é primariamente uma linguagem:
- **Imperativa:** O código é focado em _como_ o programa deve mudar seu estado (passos a seguir).
- **Procedural:** O código é organizado em procedimentos ou funções, sem herança de classes.
- **Concorrente (Nativa):** Através de **Goroutines** e **Channels**, a concorrência é um paradigma fundamental e nativo da linguagem (diferente do paralelismo). _Nota: Go suporta concorrência, que é a capacidade de um programa estruturar tarefas para que pareçam ser simultâneas, o que pode levar ao paralelismo em sistemas multi-core._
- **Orientada a Objetos (Implícita/Interfaces):** Go não possui classes e herança no sentido tradicional (como C++ ou Java). O "Orientado a Objetos" em Go é alcançado através de **`structs`** (que atuam como dados) e **`interfaces`** (que definem comportamento de forma implícita), promovendo a **composição** em vez da herança.
    

## 🔧 Ferramentas e Ecossistema

- **Principais IDEs ou editores usados com essa linguagem:**
    - **VS Code ([[Visual Studio Code]]):** O editor mais popular, com forte suporte via extensão oficial do Go.
    - **[[GoLand]]:** IDE comercial dedicada da [[JetBrains]], com excelente suporte para refatoração e _debugging_.
    - **[[Vim]]/[[Neovim]]:** Para usuários avançados, com plugins de linguagem (LSP).

- **Compiladores / interpretadores:**
       - Go é uma linguagem **compilada**. O _toolchain_ oficial do Go (o comando `go`) inclui o compilador.
       - O compilador Go gera **binários estáticos**, ou seja, o executável contém tudo o que é necessário para rodar na máquina de destino (incluindo o runtime e o _garbage collector_), facilitando o deploy.

- **Ferramentas de build ou gerenciamento de pacotes:**
    - **`go` tool:** A principal ferramenta de linha de comando que gerencia **tudo**: compilação (`go build`), execução (`go run`), testes (`go test`), formatação (`go fmt`), e gerenciamento de dependências.
    - **Go Modules (introduzido no Go 1.11, padrão desde o Go 1.13):** O sistema oficial de gerenciamento de dependências e módulos.
        - `go mod init <nome-do-modulo>`: Cria um novo módulo (`go.mod`).
        - `go get <pacote>`: Adiciona uma dependência.
        - `go mod tidy`: Limpa ou sincroniza dependências.


## 📖 Funções / Comandos básicos

### Como declarar variáveis

```go
// Forma longa (com tipo explícito)
var nome string = "GoLang"
var numero int
numero = 10

// Forma curta (inferência de tipo, apenas dentro de funções)
mensagem := "Olá mundo"
idade := 35

// Múltipla declaração
var a, b int = 1, 2

// Declaração de constante
const Versao = 1.21
```

### Como fazer laços de repetição

Go usa apenas a palavra-chave `for`.

```go
// Laço básico (como o 'for' de C)
for i := 0; i < 3; i++ {
    fmt.Println(i) // Output: 0, 1, 2
}

// Laço como um 'while' (sem inicialização e incremento)
j := 0
for j < 3 {
    fmt.Println(j)
    j++
}

// Laço infinito
/*
for {
    // Código
}
*/

// Laço 'range' (para iterar sobre slices, arrays, mapas, strings)
numeros := []int{10, 20, 30}
for indice, valor := range numeros {
    fmt.Printf("Índice: %d, Valor: %d\n", indice, valor)
}
```

### Como fazer condicionais

```go
if idade >= 18 {
    fmt.Println("Pode dirigir.")
} else if idade > 0 {
    fmt.Println("É menor de idade.")
} else {
    fmt.Println("Idade inválida.")
}

// Condicional com declaração curta de variável (escopo limitado ao if/else)
if valor, erro := funcaoQueRetornaErro(); erro != nil {
    // Trata o erro
} else {
    // Usa o valor
}

// Switch
dia := "domingo"
switch dia {
case "sábado", "domingo":
    fmt.Println("Fim de semana")
case "segunda":
    fmt.Println("Começo da semana")
default:
    fmt.Println("Dia útil")
}
```

### Como definir funções

```go
// Função básica
func saudacao(nome string) string {
    return "Olá, " + nome
}

// Função com múltiplos retornos (muito comum para retornar valor e erro)
func dividir(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("divisão por zero")
    }
    return a / b, nil
}

// Chamada das funções
resultado := saudacao("Alice")
fmt.Println(resultado)

quociente, err := dividir(10, 2)
if err != nil {
    fmt.Println("Erro:", err)
} else {
    fmt.Println("Quociente:", quociente)
}
```

### Exemplo de entrada e saída

O pacote padrão `fmt` é o mais usado para I/O básico.

```go
// Importar o pacote: import "fmt"

// Saída de texto
fmt.Println("Isto é uma linha.")
fmt.Print("Isto não quebra a linha.")
fmt.Printf("Formatado: %s tem %d anos.", "João", 25)

// Entrada de dados (do terminal)
var nome string
fmt.Print("Digite seu nome: ")
// Lê a entrada do usuário e armazena em 'nome'
fmt.Scan(&nome)
fmt.Printf("Seu nome é: %s\n", nome)
```

## 📦 Bibliotecas / Módulos populares

- **`[[net/http]]` (Biblioteca Padrão):** O módulo mais fundamental para desenvolvimento web. Permite criar servidores HTTP e clientes de forma robusta e performática. Muitas vezes é usado diretamente sem a necessidade de frameworks externos.
- **[[Gin]]:** Um dos _frameworks_ web mais populares, conhecido por ser minimalista, de alto desempenho (rápido) e com um API fácil de usar para construir microsserviços e APIs REST.
- **[[Echo]]:** Outro _framework_ web de alto desempenho, focado em alta velocidade e extensibilidade. É conhecido por seu roteador otimizado.
- **[[GORM]]:** Um popular ORM ([[Object-Relational Mapper (ORM)|Object-Relational Mapper]]) para Go. Facilita a interação com bancos de dados relacionais ([[MySQL]], [[PostgreSQL]], etc.) com operações [[CRUD]], embora Go tenha uma forte preferência por escrever SQL puro via `database/sql` ou _query builders_.
- **[[Testify]]:** Uma biblioteca de _testing_ (testes) que fornece um conjunto de funções de asserção (para verificar resultados em testes) e _mocks_ (simulações) que tornam a escrita de testes unitários mais expressiva e fácil de ler.


## 🧪 Exemplos práticos

### "Hello World"

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Gophers!")
}
```

### Algoritmo simples: Calcular Fatorial

```go
package main

import "fmt"

// Função para calcular o fatorial de um número inteiro (usando loop)
func calcularFatorial(n int) int {
    if n < 0 {
        return 0 // Fatorial indefinido para negativos
    }
    resultado := 1
    for i := 2; i <= n; i++ {
        resultado *= i
    }
    return resultado
}

func main() {
    numero := 5
    fatorial := calcularFatorial(numero)
    fmt.Printf("O fatorial de %d é %d\n", numero, fatorial) // Output: O fatorial de 5 é 120
}
```

## ⚠️ Pontos fortes e fracos

| **Pontos Fortes (Vantagens)**                                                                                                                                                                 | **Pontos Fracos (Desvantagens)**                                                                                                                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Concorrência Nativa:** Goroutines e Canais tornam a escrita de código concorrente simples, segura e altamente escalável.                                                                    | **Tratamento de Erro Explícito:** A falta de exceções/try-catch (como em Java ou Python) obriga o desenvolvedor a verificar o `error` retornado em quase todas as chamadas de função, o que pode levar a um código repetitivo.                                           |
| **Velocidade de Compilação:** Compilador extremamente rápido, otimizando o ciclo de desenvolvimento.                                                                                          | **Ausência de Herança de Classes:** A falta de herança tradicional (em favor da composição via interfaces e structs) pode ser uma curva de aprendizado para desenvolvedores OO tradicionais.                                                                             |
| **Binários Estáticos:** Gera um único arquivo executável para o deploy, reduzindo problemas de dependência em produção.                                                                       | **Curva de Aprendizado para Idiomas:** A sintaxe é simples, mas o _modo Go_ (idiomático) de programar, especialmente o tratamento de erros e a concorrência, é diferente e requer adaptação.                                                                             |
| **Tipagem Estática e Segura:** Erros são detectados durante a compilação, o que aumenta a robustez e reduz bugs em tempo de execução.                                                         | **Gerenciamento de Genéricos (Antigo):** Por muito tempo não teve genéricos (apenas implementado no Go 1.18), o que levava à duplicação de código para tipos diferentes. (Problema maior no passado, mas ainda presente em bibliotecas legadas).                         |
| **Biblioteca Padrão Forte:** Oferece ferramentas robustas e de alta qualidade (como `net/http`, `encoding/json`, `os`) para a maioria das tarefas sem a necessidade de dependências externas. | **Garbage Collector (GC):** Embora muito otimizado, o GC (Coletor de Lixo) pode causar pequenas pausas (latência) que são inaceitáveis para aplicações de _ultra_ baixa latência (como _trading_ de alta frequência), onde linguagens sem GC (Rust, C++) são preferidas. |

## 🔄 Comparação com outras linguagens

|**Característica**|**Go**|**Python**|**Java**|
|---|---|---|---|
|**Tipo de Linguagem**|Compilada, Estaticamente Tipada|Interpretada, Dinamicamente Tipada|Compilada (para Bytecode), Estaticamente Tipada|
|**Concorrência**|**Nativa e Leve (Goroutines/Channels)**|Threads tradicionais (Geralmente limitadas pelo GIL)|Threads tradicionais (Mais pesadas que Goroutines)|
|**Velocidade de Execução**|**Muito Rápida** (Próxima de C/C++)|Lenta|Rápida (Executada na JVM)|
|**Tempo de Compilação**|**Muito Rápida**|N/A (Interpretada)|Lenta|
|**Uso Comum**|Backend/APIs, CLI, Infraestrutura|Data Science, Web (Django/Flask), Scripting|Aplicações Empresariais de Grande Escala, Android|
|**Sintaxe**|Simples, Procedural, C-like|Expressiva, Focada em Legibilidade, OOP|Verbosa, Focada em Classes/Herança, OOP|

**Cenários Ideais para Go:**

- Construção de microsserviços com alta concorrência e baixo consumo de memória.
- Desenvolvimento de ferramentas de infraestrutura (DevOps) e CLI.
- Servidores backend de alta performance onde a velocidade de compilação é crucial.
 

## 🧑‍💻 Projetos famosos escritos nessa linguagem

- **[[Docker]]:** Plataforma líder para contentorização de aplicações, utilizando fortemente a concorrência de Go.
- **[[Kubernetes]]:** Sistema de orquestração de contêineres que se tornou o padrão da indústria, escrito inteiramente em Go.
- **[[Prometheus]]:** Um sistema de monitoramento e alerta de código aberto.
- **[[Terraform]]:** Ferramenta da HashiCorp para Infraestrutura como Código (IaC).
- **[[etcd]]:** Armazenamento de chave-valor distribuído e consistente, usado em Kubernetes.
- **[[Cloudflare]]:** Usa Go extensivamente em sua infraestrutura de rede para lidar com alto tráfego.

## 🧭 Recursos para estudo

- **Sites:**
    - **Go Tour (go.dev/tour/):** O recurso oficial e interativo para aprender a sintaxe e os conceitos básicos de Go.
    - **Go Dev (go.dev/):** O site oficial da linguagem, contém documentação e o Go Blog.
    - **Go By Example ([gobyexample.com/](https://gobyexample.com/)):** Coleção de exemplos de código idiomático de Go.

- **Livros:**
    - **_The Go Programming Language_ (Alan A. A. Donovan, Brian W. Kernighan):** Um dos livros mais respeitados e abrangentes sobre a linguagem.
    - **_Learning Go: An Idiomatic Approach to Real-World Go Programming_ (Jon Bodner):** Focado em ensinar o "modo Go" de pensar e os padrões da linguagem.

- **Cursos:**
    - Muitos cursos excelentes podem ser encontrados em plataformas como **Udemy**, **Coursera**, **Platzi** ou **Alura** (pesquise por "Curso Golang"). Muitos canais no YouTube também oferecem cursos completos e gratuitos.

- **Repositórios no GitHub:**
    - **golang/go:** O repositório oficial do Go, útil para entender o desenvolvimento da linguagem.
    - **awesome-go:** Uma lista curada de projetos, bibliotecas e recursos Go.
    - **avelino/awesome-go:** Outra lista popular de recursos Go.
