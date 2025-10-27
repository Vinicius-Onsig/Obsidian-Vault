## 🗒️ Notas Principais

- Em [[GoLang|Go]], existem três principais formas de estruturas de dados: Arrays, Slices e Maps.
- **Arrays:**
	- Arrays são conjuntos de elementos de um mesmo tipo e tamanho fixo, similar à um vetor em C.
	- O tamanho fixo limita o número de elementos que podem ser contidos no array.
```go
	// Array de 3 inteiros (tamanho fixo: 3)
	var numeros [3]int
	numeros[0] = 10
	numeros[1] = 20
	numeros[2] = 30
	
	// Inicialização imediata
	cores := [4]string{"vermelho", "azul", "verde", "amarelo"}
```

- **Slices:**
	- São arrays sem tamanho fixo.
	- Possuem em sua estrutura interna três componentes: Ponteiro, Tamanho e Capacidade.
	- Ao utilizar o comando `make` é possível pre-alocar a memória do slice para se ter maior eficiência de memória caso os dados sejam conhecidos.
	- A **adição de itens** nos slices é feito pela função `append`, que já é padrão da linguagem. Essa função retorna um novo slice com o item adicionado, sendo necessário reatribuir para substituição do valor, similar às funções do `pandas` em Python.
	- Também é possível fazer **fatiamento**, selecionando intervalos do slice, em notação semelhante às listas e strings do Python.

| **Propriedade**             | **Significado**                                                                        | **Como Obter**  |
| --------------------------- | -------------------------------------------------------------------------------------- | --------------- |
| **Ponteiro (Pointer)**      | Aponta para o endereço de memória do **primeiro elemento** do array subjacente.        | (Interno)       |
| **Tamanho (`Length`)**      | O número de elementos que o slice **atualmente** contém.                               | `len(meuSlice)` |
| **Capacidade (`Capacity`)** | O número máximo de elementos que o array subjacente pode conter, a partir do ponteiro. | `cap(meuSlice)` |
```go
// CRIANDO SLICE
//--------------------------------------------------------------------
// Cria um slice de int com Tamanho 0 e Capacidade 5.
// Está pronto para receber 5 elementos sem alocar novo array.
numeros := make([]int, 0, 5)

// Cria um slice de int com Tamanho 5 e Capacidade 5.
// Todos os 5 elementos são inicializados com o valor zero (0).
dados := make([]float64, 5)
//--------------------------------------------------------------------
// ADICIONANDO ITENS
cidades := []string{"São Paulo", "Rio de Janeiro"}

// Adiciona um item (o Go pode reutilizar o array subjacente se houver capacidade)
cidades = append(cidades, "Belo Horizonte")

// Adiciona múltiplos itens
cidades = append(cidades, "Brasília", "Curitiba")

// Adiciona os elementos de um slice em outro (usando '...')
outrasCidades := []string{"Salvador", "Fortaleza"}
cidades = append(cidades, outrasCidades...)
//--------------------------------------------------------------------
// FATIANDO O SLICE
// Exemplo: dias := [7]string{"Dom", "Seg", "Ter", "Qua", "Qui", "Sex", "Sáb"}

sliceDias := dias[1:5] // Do índice 1 (inclusivo) até o índice 5 (exclusivo)
// Resultado: {"Seg", "Ter", "Qua", "Qui"}

primeiros := dias[:3]  // Do início até o índice 3 (exclusivo)
// Resultado: {"Dom", "Seg", "Ter"}

ultimos := dias[4:]    // Do índice 4 (inclusivo) até o fim
// Resultado: {"Qui", "Sex", "Sáb"}
//--------------------------------------------------------------------
```

- **Maps:**
- É a implementação de um dicionário.
- Também é criado pelo make, e pode ser iniciado com os valores instanciados.
- Caso o valor acessado na chave não exista, é retornado o valor zero correspondente ao tipo dos valores do dicionário.
```go
// CRIANDO MAP
//--------------------------------------------------------------------
// Mapa: Chave é string, Valor é int
estoque := make(map[string]int)
//--------------------------------------------------------------------
// ALTERANDO O MAP
// Inicialização com valores
usuarios := map[int]string{
    101: "Alice",
    102: "Bob",
    103: "Charlie",
}

// Adicionar/Atualizar um elemento
usuarios[104] = "David"

// Acessar um elemento
nome := usuarios[101] // "Alice"

// Excluir um elemento
delete(usuarios, 102) // Remove a chave 102 (Bob)
//--------------------------------------------------------------------
// CHECAGEM DE EXISTÊNCIA DE ELEMENTO
idProcurado := 105
valor, existe := usuarios[idProcurado]

if existe {
    fmt.Println("Usuário encontrado:", valor)
} else {
    // Se a chave 105 não existe, 'valor' seria a string vazia ("")
    fmt.Println("Usuário ID", idProcurado, "não encontrado.")
}
//--------------------------------------------------------------------
```
