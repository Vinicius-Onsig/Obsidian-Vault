Em [[GoLang|Go]], métodos são como funções, mas com um argumento especial chamado Receiver. O Receiver conecta a função a um tipo específico, geralmente um Struct, dessa forma, tornando a função um método de uma "classe".

Como declarar um método:
- Muito similar a declaração de uma função, mas com a inclusão do Receiver entre `func` e o nome do método.
```go
type Pessoa struct {
    Nome  string
    Idade int
}

// Método 'apresentar' associado ao tipo 'Pessoa'
// (p Pessoa) é o Receiver por VALOR
func (p Pessoa) Apresentar() {
    fmt.Printf("Olá, meu nome é %s e tenho %d anos.\n", p.Nome, p.Idade)
}

// Como chamar:
usuario := Pessoa{"Bob", 30}
usuario.Apresentar() // Saída: Olá, meu nome é Bob e tenho 30 anos.
```

Receiver por Valor vs. Receiver por Ponteiro:
- A diferença impacta diretamente na eficiência e capacidade de modificação dos dados.
- **Receiver por Valor** (`(p Pessoa)`):
	- O que acontece: Quando o método é chamado, o Receiver `p` recebe uma cópia completa do Struct original.
	- Capacidade de Modificação: O método não pode alterar o Struct original. Qualquer alteração é contida dentro do escopo do método.
	- Quando usar: Quando o método apenas lê os dados do Struct. É mais seguro pois evita alterações no valor original, evita alterações acidentais.
- **Receiver por Ponteiro** (`(p *Pessoa)`):
	- O que acontece: Quando o método é chamado, o Receiver recebe o endereço de memória presente no ponteiro que aponta para o Struct original.
	- Capacidade de Modificação: O método é capaz de realizar alterações no Struct original.
	- Quando usar: Quando é necessário realizar alterações no Struct original, ou se o Struct for muito grande para realizar a cópia para o método.
```go
// Método 'FazerAniversario' associado ao tipo 'Pessoa'
// (p *Pessoa) é o Receiver por PONTEIRO
func (p *Pessoa) FazerAniversario() {
    // Go desreferencia automaticamente o ponteiro para acessar o campo
    p.Idade++
    fmt.Printf("Parabéns, %s! Agora você tem %d anos.\n", p.Nome, p.Idade)
}

// Na chamada do método por ponteiro NÂO é necessário utilizar o &, o Go realiza a conversão automaticamente
usuario.FazerAniversario() // Go converte 'usuario' para '&usuario' automaticamente
// Saída: Parabéns, Bob! Agora você tem 31 anos.
```

### Regra Geral (Convenção de Go)

Na dúvida, a convenção em Go é:

> **Se pelo menos um dos métodos de um `struct` precisa de um _Receiver_ por ponteiro, use _Receiver_ por ponteiro para todos os métodos desse _Struct_.**

Isso garante consistência e evita confusão sobre se o valor está sendo copiado ou não.