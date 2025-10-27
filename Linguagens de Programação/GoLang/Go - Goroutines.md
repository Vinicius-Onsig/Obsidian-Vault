Um dos maiores diferenciais da linguagem [[GoLang|Go]] são as Goroutines. elas são uma abstração de concorrência fornecida pela linguagem. Em essência são [[Go - Funções|funções]] ou [[Go - Métodos|métodos]] que são executados de forma paralela entre si e a outras partes do programa.

As Goroutines são muitos mais leves do que as threads do sistema operacional (OS Threads) utilizadas em outras linguagens.

**Como Iniciar uma Goroutine:**
- Iniciar uma Goroutine é incrivelmente simples. É necessário apenas usar a palavra-chave **`go`** antes da chamada de uma função.
- Quando `go` é utilizado, o _runtime_ de Go coloca essa função para rodar em paralelo com o resto do programa.
```go
package main

import (
	"fmt"
	"time"
)

// Esta função simula uma tarefa demorada
func tarefaLenta(nome string) {
	for i := 1; i <= 3; i++ {
		time.Sleep(100 * time.Millisecond) // Simula trabalho
		fmt.Printf("%s: %d\n", nome, i)
	}
}

func main() {
	// 1. Inicia 'tarefaLenta' em uma nova Goroutine (rodará em paralelo)
	go tarefaLenta("Goroutine 1")

	// 2. Inicia 'tarefaLenta' em outra nova Goroutine (rodará em paralelo)
	go tarefaLenta("Goroutine 2")

	// 3. O código principal continua a ser executado na Goroutine principal
	fmt.Println("Função principal (main) em execução...")

	// O tempo de execução da função principal define a vida do programa.
	// Se a Goroutine principal ('main') terminar, o programa é encerrado,
	// mesmo que as outras Goroutines não tenham terminado.
	// Por isso, precisamos esperar um pouco.
	time.Sleep(500 * time.Millisecond) 
	fmt.Println("Função principal terminada.")
}
/*
Resultado Esperado:
Ao executar o código, você verá a saída das duas Goroutines (`Goroutine 1` e `Goroutine 2`) **intercalada** com a saída da Goroutine principal (`main`), provando que elas estão rodando lado a lado.

Função principal (main) em execução... 
Goroutine 1: 1 
Goroutine 2: 1 
Goroutine 1: 2 
Goroutine 2: 2 
Goroutine 1: 3 
Goroutine 2: 3 
Função principal terminada.
*/
```


Sincronização:
- No exemplo acima, caso a `main` tivesse terminado a sua execução, todas as Goroutines seriam finalizadas antes de terminar sua execução, para isso foi necessário no exemplo, realizar um delay para aguardar a finalização das Goroutines.


**Como as Goroutines Rodam (O Modelo M:N)**
- O segredo de como as Goroutines operam e alcançam alta escalabilidade reside no seu modelo de agendamento, conhecido como **Modelo M:N** (M Goroutines para N OS Threads):
1. **M: As Goroutines (Gerenciadas pelo Runtime Go):**
    - O Runtime de Go cria inúmeras Goroutines (M), uma para cada tarefa concorrente que você inicia.
    - O **Scheduler de Go** é responsável por agendar e gerenciar a execução dessas Goroutines.
2. **N: As Threads do Sistema Operacional (OS Threads):**
    - O Runtime de Go mantém um conjunto pequeno de Threads do Sistema Operacional (N) que realmente executam o código. Geralmente, $N$ é limitado por padrão ao número de núcleos de CPU disponíveis na máquina (controlado por `GOMAXPROCS`).
3. **O Multiplexamento (Agendamento):**
    - O Scheduler de Go **multiplexa** (mapeia) as **M** Goroutines para serem executadas pelas **N** Threads do OS.
    - Uma Thread do OS pode executar várias Goroutines ao longo do tempo. O Scheduler de Go decide qual Goroutine rodar em qual Thread e quando trocar de uma para a outra.

**Por Que as Goroutines são Mais Leves do que Threads**
- As Goroutines são drasticamente mais leves do que as OS Threads por três motivos principais:
	- **Alocação de Pilha Mínima**
		- **Goroutine:** Uma Goroutine começa com um _tamanho de pilha muito pequeno_, tipicamente apenas **2 KB**.
	    - **OS Thread:** Uma OS Thread (em muitos sistemas) é inicializada com uma pilha muito maior, frequentemente **1 MB ou mais**, mesmo que a Thread use apenas uma fração disso.
	    - **Vantagem da Goroutine:** A pilha de uma Goroutine pode **crescer e diminuir dinamicamente** conforme necessário. Como o tamanho inicial é pequeno e flexível, é possível criar centenas de milhares de Goroutines consumindo muito pouca memória, enquanto a mesma quantidade de OS Threads esgotaria rapidamente a memória do sistema.
	- **Troca de Contexto Gerenciada pelo Runtime** (Não pelo Kernel)
		- **Goroutine:** A troca de contexto (o ato de salvar o estado de uma Goroutine e carregar o estado da próxima) é feita pelo **Scheduler de Go no espaço do usuário**. Isso envolve apenas salvar e restaurar alguns registros do CPU e o ponteiro da pilha, sendo muito rápido (leva apenas algumas instruções de CPU).
	    - **OS Thread:** A troca de contexto entre OS Threads é gerenciada pelo **Kernel do Sistema Operacional**. Este processo é caro, pois exige uma **chamada de sistema** (syscall), o que implica em uma transição do modo usuário para o modo kernel, salvamento de um conjunto muito maior de dados de estado (incluindo registradores de kernel e mapeamento de memória), o que leva milhares de ciclos de CPU.
	    - **Vantagem da Goroutine:** A troca de contexto das Goroutines é ordens de magnitude mais rápida, o que permite que o Go realize _preemptivamente_ (por tempo ou por chamada de função) muitas trocas rapidamente para garantir que todas as Goroutines sejam executadas de forma justa.
	- **Não Há Dependência Direta do Sistema Operacional**
		- **Goroutine:** O Scheduler de Go sabe exatamente o que está sendo executado no nível da aplicação. Ele não precisa se preocupar com todos os outros processos rodando na máquina, como o Kernel precisa. Isso permite que o agendamento seja **otimizado para a concorrência no Go**.
	    - **OS Thread:** O Kernel deve agendar de forma justa _todos_ os processos e Threads na máquina. Essa abordagem global é inerentemente mais pesada e menos eficiente para o grande volume de concorrência leve que Go é projetado para lidar.

| **Característica**    | **Goroutine**                                         | **OS Thread**                                          |
| --------------------- | ----------------------------------------------------- | ------------------------------------------------------ |
| **Gerenciamento**     | Runtime de Go (Scheduler de Go)                       | Kernel do Sistema Operacional                          |
| **Pilha Inicial**     | $\approx 2 \text{ KB}$ (cresce/diminui dinamicamente) | $\approx 1 \text{ MB}$ (fixa ou com grande sobrecarga) |
| **Troca de Contexto** | Muito Rápida (espaço do usuário, poucas instruções)   | Lenta (chamada de sistema, transição para o kernel)    |
| **Escalabilidade**    | Altíssima (milhares ou milhões)                       | Limitada (centenas ou poucos milhares)                 |
Em resumo, as Goroutines fornecem uma maneira eficiente e de alto desempenho para escrever código concorrente, delegando o gerenciamento e o agendamento para o próprio Runtime de Go, o que as torna muito mais leves e escaláveis do que as Threads de sistema tradicionais.