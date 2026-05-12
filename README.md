# avaliacao_01_algoritimos
nathalya grefffim machado
tecnico em informatica para internet 
sitema de gerenciamento de funcionarios usando matrizes

algoritmo "Gestao_Funcionarios"


var

// Matriz 10x4: 10 linhas para funcionários, 4 colunas para os dados

// Colunas: 1:Nome, 2:Cargo, 3:Salario, 4:Data

matrizFuncionarios: vetor [1..10, 1..4] de caractere

totalCadastrados: inteiro

opcao: inteiro

i: inteiro

nomeBusca: caractere

encontrado: logico


inicio

totalCadastrados <- 0

opcao <- 0

Enquanto opcao <> 4 faca

Escreval("--- MENU DE FUNCIONÁRIOS ---")

Escreval("1 - Cadastrar funcionário")

Escreval("2 - Pesquisar funcionário pelo nome")

Escreval("3 - Exibir todos os funcionários")

Escreval("4 - Sair do programa")

Escreva("Escolha uma opção: ")

Leia(opcao)

limpatela

escolha opcao

caso 1

se totalCadastrados < 10 entao

totalCadastrados <- totalCadastrados + 1

Escreval("Cadastro do ", totalCadastrados, "º funcionário:")

Escreva("Nome: ")

leia(matrizFuncionarios[totalCadastrados, 1])

Escreva("Cargo: ")

Leia(matrizFuncionarios[totalCadastrados, 2])

Escreva("Salário: ")

Leia(matrizFuncionarios[totalCadastrados, 3])

Escreva("Data de Admissão: ")

Leia(matrizFuncionarios[totalCadastrados, 4])

Escreval("Funcionário cadastrado com sucesso!")

senao

Escreval("Erro: Limite de 10 funcionários atingido.")
fimse


caso 2

encontrado <- falso

Escreva("Digite o nome para pesquisar: ")
Leia(nomeBusca)

para i de 1 ate totalCadastrados faca

se matrizFuncionarios[i, 1] = nomeBusca entao

Escreval("Resultado encontrado:")

Escreval("Nome: ", matrizFuncionarios[i, 1])

Escreval("Cargo: ", matrizFuncionarios[i, 2])

encontrado <- verdadeiro

interrompa
fimse
fimpara
se nao encontrado entao

Escreval("Nenhum resultado para a pesquisa.")

fimse
caso 3
se totalCadastrados = 0 entao

Escreval("Não existem funcionários cadastrados.")

senao

Escreval("NOME| CARGO| SALÁRIO| DATA")

Escreval("-------------------------------------------------------")

para i de 1 ate totalCadastrados faca

Escreval(matrizFuncionarios[i, 1]:16, " | ", matrizFuncionarios[i, 2]:16, " | ", matrizFuncionarios[i, 3]:9, " | ", matrizFuncionarios[i, 4])
fimpara

fimse


caso 4

Escreval("Encerrando o programa...")

outroCaso

Escreval("Opção inválida!")

fimescolha

Escreval("") // Linha em branco para organizar o visual
fimenquanto
fimalgoritmo