Em [[GoLang|Go]], os erros não são exceções como no Python ou Java. Eles são valores que são passados e devem ser verificados de forma explicita no código.

O Tipo `error`:
- O `error` é, na verdade, uma interface, definida da seguinte forma:
```go
type error interface {
    Error() string
}
```

**Implementação**:
- Qualquer tipo que implemente o método `Error() string`, satisfaz a interface `error`.
- Os pacotes padrões `errors` e `fmt` fornecem funções para a criação de valores `error`
- Para se tratar erros em Go, deve ser utilizada a sintaxe de múltiplos retornos nas funções, tendo por padrão o `error` como último valor.
- Esse padrão força o desenvolvedor a pensar no tratamento de erros no momento de criação de códigos, uma vez que a linguagem não possui um `try-catch`.
```go
func AbrirArquivo(nome string) (string, error) {
    // Simulação: A função tentou abrir o arquivo e falhou
    if nome != "dados.txt" {
        // Criando um valor de erro usando fmt.Errorf
        return "", fmt.Errorf("arquivo '%s' não encontrado", nome) 
    }
    // Sucesso: retorna o conteúdo e nil (indicando que não houve erro)
    return "Conteúdo do arquivo", nil 
}

func main() {
    conteudo, err := AbrirArquivo("nao_existe.txt")
    
    // A Checagem Padrão: Se o valor de 'err' não for nil (nulo), houve um erro.
    if err != nil { 
        fmt.Println("Ocorreu um erro:", err)
        // O código geralmente para a execução ou lida com a falha aqui.
        return 
    }
    
    // Se 'err' for nil, podemos continuar com o resultado
    fmt.Println("Arquivo lido com sucesso:", conteudo)
}
```

**Criando Erros Customizados**:
- Existem duas formas principais de criar erros personalizados:
	- **Simples** (`errors.New`):
		- Para erros estáticos e simples, que sempre vão gerar a mesma mensagem.
	- **Dinâmico** (`fmt.Errorf`):
		- O método mais comum para criar erros formatados com informações de contexto, utilizando variáveis.
```go
import "errors"

// TRATATIVA DE ERROS SIMPLES
//--------------------------------------------------------------------
var ErrSalarioInvalido = errors.New("o salário não pode ser negativo")
//--------------------------------------------------------------------
// TRATATIVA DE ERROS DINÂMICA
//--------------------------------------------------------------------
// Exemplo em uma função:
func Dividir(a, b float64) (float64, error) {
    if b == 0 {
        // Inclui variáveis na mensagem de erro
        return 0, fmt.Errorf("divisão inválida: divisor %f é zero", b)
    }
    return a / b, nil
}
```

Comparando e Tratando Erros Específicos:
- Quando são criados erros de forma simples, pode ser checado se o erro retornado é um erro específico por meio de `errors.Is`.
```go
func Processar(salario float64) error {
    if salario < 0 {
        return ErrSalarioInvalido // Retorna o erro customizado
    }
    return nil
}

func main() {
    err := Processar(-100)
    
    if err != nil {
        // Verifica se o erro retornado 'err' é o mesmo que a variável 'ErrSalarioInvalido'
        if errors.Is(err, ErrSalarioInvalido) {
            fmt.Println("ATENÇÃO: A validação falhou por salário negativo.")
        } else {
            fmt.Println("Erro desconhecido:", err)
        }
    }
}
```
