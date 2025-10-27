Em [[GoLang|Go]], uma Struct é uma forma de criar tipos de dados customizados, assim como em C. As Structs são como uma forma simples de implementar Classes, e são semelhantes a objetos de dados presentes em outras linguagens.

- Como Criar um Struct:
	- Deve ser utilizado a palavra-chave `type` para definir um novo tipo, o nome do novo tipo criado e a palavra-chave `struct`.
```go
// 1. Declaração do Struct (Geralmente no nível do pacote)
type Coordenada struct {
    // Campos e seus tipos.
    // Nomes com letra MAIÚSCULA são Públicos (exportados)
    // Nomes com letra minúscula são Privados (acessíveis apenas no pacote)
    Latitude  float64
    Longitude float64
}
```

- Como Instanciar e Inicializar um Struct:
	- **Instanciação Padrão** (Valor Zero):
		- Ao ser criado sem definição dos valores, todos os campos são inicializados com seus valores zero.
	- **Inicialização com Literais** (o mais comum):
		- São preenchidos os dados no momento de criação do Struct.
		- Pode ser feito de duas formas:
			- **Explícita:** Usando os nomes dos campos. A ordem não importa.
			- **Posicional:** Passa-se apenas os valores, mas a ordem deve ser igual ao da criação do Struct.
	- **Acessando e Modificando Campos**:
		- Ao utilizar a notação de ponto (`.`) é possível acessar e modificar os campos de uma Struct, assim como em outras linguagens.
	- **Structs Anônimos** (Uso Rápido):
		- Para situações é necessário de uma estrutura temporária e não criar um tipo reutilizável
```go
// INSTANCIAÇÃO PADRÃO
//--------------------------------------------------------------------
var ponto Coordenada 
// ponto.Latitude será 0.0, ponto.Longitude será 0.0
//--------------------------------------------------------------------
// INSTANCIAÇÃO COM LITERAIS
//--------------------------------------------------------------------
// Inicialização explícita
paris := Coordenada{
    Latitude:  48.8566,
    Longitude: 2.3522,
}
// Inicialização posicional (Ordem: Latitude, Longitude)
novaYork := Coordenada{40.7128, -74.0060}
//--------------------------------------------------------------------
// ACESSO E MODIFICAÇÃO DE CAMPOS
//--------------------------------------------------------------------
paris.Latitude = 48.8584 // Modificando um campo
fmt.Println("Latitude de Paris:", paris.Latitude)

// Acessando um campo
fmt.Println("Coordenada:", novaYork.Latitude, novaYork.Longitude)
//--------------------------------------------------------------------
// STRUCTS ANÔNIMOS
//--------------------------------------------------------------------
// Estrutura que existe apenas aqui
usuario := struct {
    nome string
    idade int
}{
    nome: "João",
    idade: 30,
}
fmt.Println("Nome:", usuario.nome)
```

- **Structs e Ponteiros:**
	- Ao passar um Struct grande para uma função, é recomendado passar um ponteiro, para evitar perda de tempo e memória.
	- Ao passar um ponteiro para uma função não é necessário decodificar manualmente para o Struct.
```go
pontoPtr := &paris // ponteiro para o Struct 'paris'

// Go faz o desreferenciamento automaticamente: (*pontoPtr).Latitude
// Você pode escrever de forma mais simples:
fmt.Println("Latitude via ponteiro:", pontoPtr.Latitude)
```
