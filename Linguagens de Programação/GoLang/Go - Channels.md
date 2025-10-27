Em [[GoLang|Go]], um Channel é um canal de comunicação entre [[Go - Goroutines|Goroutines]].

Criação do Channel:
- Channels são criados por meio da função `make`, e devem ter um tipo de dado associado.
```go
// Canal sem buffer (padrão) que transporta valores do tipo int
ch := make(chan int) 

// Canal com buffer (veremos a seguir) que transporta valores do tipo string
chComBuffer := make(chan string, 5)
```

Enviar e Receber Dados:
- O operador `<-` é utilizado tanto para enviar quanto receber dados em um Channel.

| **Operação** | **Sintaxe**        | **Significado**                                       |
| ------------ | ------------------ | ----------------------------------------------------- |
| **Enviar**   | `ch <- valor`      | Envia o `valor` para o Channel `ch`.                  |
| **Receber**  | `variavel := <-ch` | Recebe o dado do Channel `ch` e atribui à `variavel`. |

**Canais Sem Buffer** (Padrão):
- Um canal sem buffer (criado com `make(chan T)`) é o tipo mais importante e usado na sincronização.
- Bloqueio no Envio: Em um Channel sem buffer, uma Goroutine que tenta enviar um dado bloqueia a si mesma até que outra Goroutine esteja pronta para receber esse dado.
- Bloqueio no Recebimento: Da mesma forma, uma Goroutine que tenta receber um dado bloqueia a si mesma até que outra Goroutine esteja pronta para enviar esse dado.
- E assim ocorre a sincronização, a comunicação só ocorre quando as duas partes estão prontas.
```go
func worker(done chan bool) {
    fmt.Println("Worker: Fazendo trabalho...")
    time.Sleep(time.Second) 
    fmt.Println("Worker: Trabalho finalizado.")
    
    // Envia um valor para o Channel 'done' (sinaliza conclusão)
    done <- true 
}

func main() {
    done := make(chan bool) // Cria o canal de sincronização
    
    go worker(done)
    
    // O 'main' BLOQUEIA nesta linha até que o worker envie 'true'
    <-done 
    fmt.Println("Main: Worker finalizado, continuando execução.")
}
```

**Canais Com Buffer**:
- Um canal com buffer  (criado com `make(chan T, N)`) armazena N valores sem bloqueio imediato.
- Bloqueio no Envio: Uma Goroutine só bloqueia se o buffer estiver cheio.
- Bloqueio no Recebimento: Uma Goroutine só bloqueia quando o buffer estiver vazio.
- Geralmente usado para limitar a taxa de Goroutines ou em situações onde a Goroutine de envio precisa continuar o trabalho imediatamente.
```go
ch := make(chan int, 2) // Buffer com capacidade 2

ch <- 1 // Não bloqueia (buffer tem espaço)
ch <- 2 // Não bloqueia (buffer cheio)

// ch <- 3 // Bloquearia aqui, pois o buffer está cheio!

fmt.Println(<-ch) // Recebe 1, liberando espaço no buffer
fmt.Println(<-ch) // Recebe 2
```

**Fechando Channels** (`close` e `range`):
- É possível (e muitas vezes necessário) fechar um Channel para indicar que não há mais valores para ser enviado.
- O envio para um Channel fechado gera um _panic_.
- O recebimento de um Channel fechado retorna o valor zero do tipo e um booleano que indica se o canal foi fechado.
- A forma mais comum de consumir todos os valores de um Channel até que ele seja fechado é usando o loop `for range`:
```go
func enviar(ch chan int) {
    for i := 1; i <= 3; i++ {
        ch <- i
    }
    close(ch) // Sinaliza que não haverá mais envios
}

func main() {
    numeros := make(chan int)
    go enviar(numeros)

    // O loop for range BLOQUEIA esperando por valores até que o channel seja FECHADO.
    for n := range numeros {
        fmt.Println("Recebido:", n)
    }
}
```
