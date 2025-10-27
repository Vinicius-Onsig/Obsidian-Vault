Em [[GoLang|Go]], funções as funções se dão da seguinte forma:
- **Declaração e Parâmetros:**
	- As funções são declaradas de forma explícita por meio de `func`, e nela é necessário declarar o tipo dos parâmetros, e o tipo de retorno da função.
```go
// Sintaxe: func nome(parametro1 nome_do_tipo, parametro2 nome_do_tipo) tipo_de_retorno { ... }

func saudacao(nome string) string {
    return "Olá, " + nome + "!"
}

// Quando os parâmetros são do mesmo tipo, o tipo pode ser omitido
// Exemplo: func somar(a int, b int) int  é igual a func somar(a, b int) int
func somar(a, b int) int {
    return a + b
}
```

- **Múltiplos Valores de Retorno:**
	- Um diferencial da linguagem Go é que funções podem ter mais de um valor de retorno.
	- Essa opção é muito comum em funções para repassar tratativas de erro por meio do retorno da função, uma vez que a linguagem não possui um tratador de exceções `try catch` como no Python ou no Java.
```go
// Exemplo: Função que retorna o resultado da divisão E um erro, se o divisor for zero
func dividir(dividendo, divisor float64) (float64, error) {
    if divisor == 0 {
        // Retorna 0 (valor zero para float64) e um novo erro
        return 0, errors.New("não é possível dividir por zero") 
    }
    // Retorna o resultado e 'nil' (que significa 'nenhum erro')
    return dividendo / divisor, nil 
}

// Como usar:
resultado, err := dividir(10, 2)
if err != nil {
    // Se 'err' não é nil, algo deu errado
    fmt.Println("Erro:", err)
    return
}
// Se não houve erro, a execução continua
fmt.Println("Resultado:", resultado) // Resultado: 5
```

- **Valores de Retorno Nomeados:**
	- É possível passar os nomes dos valores de retorno na declaração da função, dessa forma não é necessário informar esses valores no `return`. Esse tipo de retorno é chamado de "naked return".
```go
func calcular(a, b int) (soma int, subtracao int) {
    soma = a + b
    subtracao = a - b
    // Naked return: retorna automaticamente os valores de 'soma' e 'subtracao'
    return
}
```

- **Funções Variádicas** (com `...`):
	- É utilizado o operador três pontos antes do tipo do último parâmetro para indicar que ele recebe zero ou mais argumentos.
	- Ao serem passados para a função, os argumentos são transformados em um slice do tipo declarado do argumento.
	- Dessa forma os argumentos podem ser passados separados por vírgula ou passados como um slice.
```go
// A função 'imprimirLista' aceita zero ou mais argumentos 'item' do tipo string
func imprimirLista(titulo string, itens ...string) {
    fmt.Println("---", titulo, "---")
    for indice, item := range itens {
        fmt.Printf("%d: %s\n", indice+1, item)
    }
}

// Chamada 1: Passando argumentos separados
imprimirLista("Compras", "Pão", "Leite", "Café")

// Chamada 2: Passando um slice (o '...' é obrigatório!)
frutas := []string{"Maçã", "Pêra", "Uva"}
imprimirLista("Frutas Favoritas", frutas...)
```