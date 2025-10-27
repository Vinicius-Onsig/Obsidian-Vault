Em [[GoLang|Go]], ponteiros assim como em outras linguagens que os suportam, são varáveis que armazenam endereços de memória.

Motivos pelos quais são usados:
- **Eficiência:** Quando se é passado uma variável para uma função, a função copia o valor da variável passada para um escopo local dentro da função. Em casos de variáveis `struct` complexas ou arrays extensos, esse processo de cópia pode ser lento e gastar muita memória. Portanto, passar o endereço (que é pequeno) para que a função acesse o valor sem gerar a cópia de todos os dados, se torna uma opção interessante.
- **Modificação de variáveis:** Como a cópia da variável na função é de escopo local dentro da função, então alterações realizadas dentro da função não se aplicam fora do escopo dela. Já no caso de um ponteiro a função pode ser guiada até o endereço da variável e realizar as alterações diretamente na memória, aplicando-se a todos os escopos da variável.

- **Operadores:**
	- Existem dois operadores principais para a utilização de ponteiros:

| **Operador** | **Nome**                       | **Uso**                                                                                | **Exemplo**                                   |
| ------------ | ------------------------------ | -------------------------------------------------------------------------------------- | --------------------------------------------- |
| **`&`**      | **Endereço de** (_Address of_) | Usado para obter o **endereço de memória** de uma variável. O resultado é um ponteiro. | `p := &x` (Lê-se: "p é um ponteiro para x")   |
| **`*`**      | **Valor de** (_Dereference_)   | Usado para obter o **valor** armazenado no endereço de memória apontado pelo ponteiro. | `y := *p` (Lê-se: "y é o valor que p aponta") |
```go
// EXEMPLO DE USO GERAL
//--------------------------------------------------------------------
package main

import "fmt"

func main() {
    numero := 42 // Variável 'numero' armazena o valor 42

    // 1. O operador '&' (Endereço de)
    // 'ptr' armazena o endereço de memória de 'numero'.
    // O tipo de 'ptr' é *int (ponteiro para um inteiro).
    ptr := &numero

    fmt.Println("Valor de 'numero':", numero) // 42
    // Imprime o endereço (algo como 0xc0000a2058)
    fmt.Println("Endereço de 'numero' (&numero):", ptr) 
    
    // 2. O operador '*' (Valor de / Dereference)
    // Obter o valor no endereço apontado por 'ptr'.
    valor := *ptr 
    fmt.Println("Valor apontado por 'ptr' (*ptr):", valor) // 42

    // 3. Modificação através do ponteiro
    // Altera o valor na memória usando o ponteiro.
    *ptr = 100 
    
    fmt.Println("Novo valor de 'numero':", numero) // 100 (O valor original foi alterado!)
}
//--------------------------------------------------------------------
// EXEMPLO DE USO EM FUNÇÕES
//--------------------------------------------------------------------
// Recebe um ponteiro para um inteiro (*int)
func incrementar(x *int) {
    // Usa '*' para acessar o valor e modificá-lo
    *x = *x + 1
}

func main() {
    contador := 5
    fmt.Println("Antes:", contador) // 5
    
    // Passa o endereço de 'contador' (&contador)
    incrementar(&contador)
    
    fmt.Println("Depois:", contador) // 6 (O valor original foi alterado!)
}
```

- **Valor Zero do Ponteiro:**
	- O valor zero de qualquer tipo de ponteiro é `nil`.
	- Na tentativa de acesso de um ponteiro `nil`, é gerado um erro fatal em tempo de execução.
