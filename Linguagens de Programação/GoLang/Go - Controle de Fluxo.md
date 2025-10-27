Em [[GoLang|Go]], as estruturas de controle de fluxo se dão da seguinte forma:
- **Condicionais** (`if`, `else if`, `else`):
	- A sintaxe de `if` se assemelha a utilizada em C, em que é necessário a utilização de chaves para delimitar a ação das condições, mas em Go não é necessário o parênteses na comparação.
	- Também é possível realizar uma declaração curta na comparação da condicional `if`, para gerar uma variável local que se aplica no momento da condição, e que possui escopo limitado ao escopo do próprio `if`.
```go
// EXEMPLO DE IF ELSE
//--------------------------------------------------------------------
idade := 18

if idade >= 18 {
    fmt.Println("Você é maior de idade.")
} else {
    fmt.Println("Você é menor de idade.")
}
//--------------------------------------------------------------------
// EXEMPLO DE IF ELSE
//--------------------------------------------------------------------
// Sintaxe: if declaração_curta; condição { ... }
if resultado := calcularMedia(10, 8); resultado >= 7 {
    fmt.Println("Aprovado com média:", resultado)
} else {
    // A variável 'resultado' é acessível aqui no else
    fmt.Println("Reprovado com média:", resultado)
}

// fmt.Println(resultado) // ERRO: 'resultado' não existe fora do if/else
```

- **Laços de Repetição** (`for`):
	- Diferente de outras linguagens, a única estrutura para laços de repetição em Go é o `for`, para tanto ele possui sintaxes próprias para substituir outras estruturas comuns.
	- Na maneira tradicional do `for` ele se comporta exatamente como em C e Java, estrutura de: inicialização, condição e pós operação.
	- Para ser utilizado como `while`, é só utilizar o `for` apenas com a condição.
	- Para utilizar um laço infinito é só adicionar o `for` sem nenhum dos parâmetros, sendo necessário um `break` para sair do laço.
	- Para uma utilização de `for-each` pode ser utilizado o `for range`, no qual é passado um slice, um map, ou uma string para ser iterado no laço.
```go
// EXEMPLO DE FOR COMUM
//--------------------------------------------------------------------
// Imprime números de 0 a 4
for i := 0; i < 5; i++ {
    fmt.Println(i)
}
//--------------------------------------------------------------------
// EXEMPLO DE FOR COMO WHILE
//--------------------------------------------------------------------
contador := 0
for contador < 5 { // Funciona como 'while (contador < 5)'
    fmt.Println("Contador:", contador)
    contador++
}
//--------------------------------------------------------------------
// EXEMPLO DE FOR INFINITO
//--------------------------------------------------------------------
for {
    fmt.Println("Rodando para sempre, pressione Ctrl+C para parar.")
    // break // Adicione esta linha para parar o loop
}
//--------------------------------------------------------------------
// EXEMPLO DE FOR COMO FOR EACH
//--------------------------------------------------------------------
// Iterando em um Slice (Recebendo índice e valor)
nomes := []string{"Ana", "Beto", "Carlos"}
for indice, nome := range nomes {
    fmt.Printf("Posição %d: %s\n", indice, nome)
}

// Iterando em um Map (Recebendo chave e valor)
notas := map[string]float64{"historia": 9.5, "matematica": 7.0}
for materia, nota := range notas {
    fmt.Printf("%s - Nota: %.1f\n", materia, nota)
}

// Se você não precisa do índice/chave, use o _ (underline) para ignorar
for _, nome := range nomes {
    fmt.Println("Apenas o nome:", nome)
}
//--------------------------------------------------------------------
```

- **Seleção** (`switch`):
	- O `switch` em Go não necessita de `break` no final de cada `case`, o interpretador assume que após execução do bloco `case` o `switch` deve ser encerrado.
	- O `switch` aceita parâmetros de qualquer tipo para comparação.
```go
// EXEMPLO DE SWITCH CASE COMUM
//--------------------------------------------------------------------
dia := "terça"

switch dia {
case "sábado", "domingo": // Múltiplas condições por case
    fmt.Println("Fim de semana!")
case "segunda", "terça", "quarta", "quinta", "sexta":
    fmt.Println("Dia útil.")
default: // O bloco 'else' do switch
    fmt.Println("Dia inválido.")
}
//--------------------------------------------------------------------
// EXEMPLO DE SWITCH SEM EXPRESSÃO
//--------------------------------------------------------------------
idade := 25

switch { // Sem expressão, avalia os cases booleanos
case idade < 18:
    fmt.Println("Jovem.")
case idade >= 18 && idade < 60:
    fmt.Println("Adulto.")
default:
    fmt.Println("Sênior.")
}
//--------------------------------------------------------------------
```
