Em [[GoLang|Go]], interfaces são uma coleção de assinatura de métodos, elas definem quais métodos são necessários haver para uma Struct. A interface não analisa o tipo da Struct, e sim o seu comportamento, quais métodos ela possui.

Como declarar uma interface:
- É utilizada a palavra-chave `type` para definir a interface.
```go
// Exemplo: Qualquer coisa que tenha o método 'Mover' com esta assinatura
type Movel interface {
    Mover(distancia float64) float64 // Assinatura: Mover(float64) float64
    Parar()
}
```

**Implementação Implícita**:
- Esse é um diferencial de Go. Um tipo (`struct`) automaticamente implementa uma interface uma vez que ele possua todos os métodos da interface.
- Não há palavra-chave `implements`. O compilador realiza a checagem.
```go
// Struct 1
type Carro struct {
    Velocidade float64
}

// O Carro implementa Mover
func (c Carro) Mover(distancia float64) float64 {
    // Lógica...
    fmt.Printf("Carro movendo-se por %.1f km.\n", distancia)
    return distancia * 0.5 // Ex: Retorna o tempo gasto
}
// O Carro implementa Parar
func (c Carro) Parar() {
    fmt.Println("Carro parou.")
}

// Struct 2
type Barco struct {
    Deslocamento float64
}

// O Barco também implementa Mover
func (b Barco) Mover(distancia float64) float64 {
    // Lógica...
    fmt.Printf("Barco navegando por %.1f km.\n", distancia)
    return distancia * 2.0
}
// O Barco implementa Parar
func (b Barco) Parar() {
    fmt.Println("Barco parou.")
}

// Ambos, Carro e Barco, agora satisfazem a interface Movel.
var meuVeiculo Movel // Variável de tipo Interface

meuVeiculo = Carro{Velocidade: 80}
meuVeiculo.Mover(100) // Chama o Mover do Carro

meuVeiculo = Barco{Deslocamento: 50}
meuVeiculo.Mover(100) // Chama o Mover do Barco
```

Interfaces Comuns:

| **Interface**      | **Pacote** | **Método**                   | **Uso**                                                                                                               |
| ------------------ | ---------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **`io.Reader`**    | `io`       | `Read([]byte) (int, error)`  | Representa qualquer fonte de dados que pode ser lida (arquivos, sockets, requisições HTTP).                           |
| **`io.Writer`**    | `io`       | `Write([]byte) (int, error)` | Representa qualquer destino para o qual se pode escrever dados (arquivos, tela, rede).                                |
| **`fmt.Stringer`** | `fmt`      | `String() string`            | Se um tipo implementa este método, a função `fmt.Print` o usará automaticamente para obter a representação em string. |

**Interface Vazia** (`interface{}` ou `any`):
- A interface vazia é uma interface que não tem métodos.
- Todos os tipos de dados fundamentais não possuem métodos, logo satisfazem interfaces vazias.
- A palavra-chave `any` é um alias para a interface vazia, e é preferível pela legibilidade.
```go
type interfaceVazia interface {} // Interface sem métodos
```
