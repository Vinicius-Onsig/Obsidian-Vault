## 🗒️ Notas Principais

- **Objetivo do conceito:**
	- Configuração do ambiente para possibilitar o computador para executar códigos em [[GoLang|Go]].

- Como funciona:
	- É necessário ir até [go.dev](https://go.dev/) e baixar a versão do Go para o SO utilizado. Em seguida selecionar as extensões necessárias no [[Visual Studio Code| VS Code]]. Para executar códigos utilizar `go run namefile.go`.
	- Existem os parâmetros `GOPATH` e `GOROOT` que são responsáveis por salvar as bibliotecas utilizadas e salvar o caminho do executável do Go respectivamente. O `GOPATH` praticamente não é utilizado atualmente pois o Go Modules implementa uma alocação dinâmica das bibliotecas instaladas por projeto, sendo utilizado esse parâmetro apenas para instalação de bibliotecas de maneira global.
