## 🗒️ Notas Principais

- Em [[GoLang|Go]], variáveis podem ser declaradas de duas formas.
- **Declaração Longa:**
	- Utiliza o `var`
	- Não é necessário informar um valor inicial
	- Variáveis não iniciadas com valores recebem valor zero automaticamente
```go
	var nome string // Declara uma variável 'nome' do tipo 'string'
	var idade int   // Declara uma variável 'idade' do tipo 'int'
```
- **Declaração Curta:**
	- Utiliza o `:=`
	- É necessário informar um valor inicial
	- Nessa forma a variável é declarada e atribuída ao mesmo tempo
	- O Go faz inferência de tipo dependendo do valor atribuído
```go
	sobrenome := "Silva" // 'sobrenome' é declarado como 'string'
	ano := 2024          // 'ano' é declarado como 'int'
```
