Em [[GoLang|Go]], os mecanismos de sincronização das [[Go - Goroutines|Goroutines]] se dão de três formas:
- **`select`: Esperando Múltiplos Canais**
	- O `select` é o mecanismo de Go para esperar prontidão de múltiplas operações de [[Go - Channels|Channel]]. Ele permite que uma Goroutine espere por dados de vários Channels e execute código do primeiro Channel que estiver pronto.
	- **Como funciona**:
		1. O `select` bloqueia até que um dos case de comunicação esteja pronto para ser executado.
		2. Se múltiplos `case` estiverem prontos, o `select` escolhe um deles aleatoriamente.
		3. Opcionalmente, o bloco `default` é executado imediatamente se nenhum dos `case` estiver pronto (tornando o `select` não bloqueante).
```go
func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)

    go func() { time.Sleep(1 * time.Second); ch1 <- "do ch1" }()
    go func() { time.Sleep(2 * time.Second); ch2 <- "do ch2" }()

    // Espera por qualquer um dos canais
    select {
    case msg1 := <-ch1:
        fmt.Println("Recebido:", msg1)
    case msg2 := <-ch2:
        fmt.Println("Recebido:", msg2)
    case <-time.After(3 * time.Second): // Exemplo de timeout
        fmt.Println("Nenhum dado recebido a tempo!")
    }
}
```

- **Pacote `sync`: `sync.WaitGroup`**
	- Quando são iniciadas várias Goroutines e a Goroutine principal precisa saber quando todas elas terminam, é utilizado o `sync.WaitGroup`.
	- O `WaitGroup` é um contador interno que funciona por meio de três métodos:
		- `Add(n int)`: Adiciona `n` Goroutines ao contador. Geralmente chamado na `main` antes de iniciar as Goroutines.
		- `Done()`: Subtrai 1 do contador. Chamado por cada Goroutine quando ela termina.
		- `Wait()`: Bloqueia a Goroutine que o chama (geralmente a `main`) até que o contador chegue a zero.
```go
import "sync"

func worker(id int, wg *sync.WaitGroup) {
    defer wg.Done() // Importante: Chama Done() quando a função sair
    
    fmt.Printf("Worker %d iniciando...\n", id)
    time.Sleep(100 * time.Millisecond)
    fmt.Printf("Worker %d finalizado.\n", id)
}

func main() {
    var wg sync.WaitGroup // Declara o WaitGroup

    for i := 1; i <= 3; i++ {
        wg.Add(1) // Adiciona 1 ao contador antes de cada Goroutine
        go worker(i, &wg) // Passa o endereço do WaitGroup
    }
    
    fmt.Println("Esperando Workers terminarem...")
    wg.Wait() // Bloqueia aqui até que o contador chegue a zero (todos chamem Done)
    fmt.Println("Todos os Workers terminaram.")
}
```

- **Pacote `sync`: `sync.Mutex`**
	- Às vezes, Goroutines diferentes precisam acessar e modificar a **mesma variável na memória**. Se isso não for controlado, pode levar a uma **Race Condition** (Condição de Corrida), onde o resultado é imprevisível.
	- Um **Mutex** (do inglês _Mutual Exclusion_) resolve isso, garantindo que apenas **uma** Goroutine por vez possa acessar uma seção crítica de código (onde a variável compartilhada está sendo modificada).
	- A implementação é semelhante à um semáforo:
		- `Lock()`: Bloqueia o acesso. Se outra Goroutine já chamou `Lock()`, esta Goroutine **bloqueia** até que o `Unlock()` seja chamado.
		- `Unlock()`: Libera o bloqueio, permitindo que outra Goroutine (que estava esperando) acesse a seção crítica.
```go
type Contador struct {
    valor int
    mu    sync.Mutex // O Mutex deve ser parte do struct
}

// Método que incrementa o contador de forma segura
func (c *Contador) Incrementar() {
    c.mu.Lock()   // 1. Bloqueia o acesso (somente esta Goroutine entra)
    c.valor++     // 2. Modifica o dado compartilhado
    c.mu.Unlock() // 3. Libera o acesso para outras Goroutines
}

// O método defer wg.Done() é a forma idiomática de garantir que o Unlock() seja chamado,
// mesmo se ocorrer um erro ou panic.
func (c *Contador) Valor() int {
    c.mu.Lock()
    defer c.mu.Unlock() // Garante que o Unlock será chamado ao sair
    return c.valor
}
```

