# Passo 1: Configuração do Ambiente de Desenvolvimento
Certifique-se de que você tenha o ambiente de desenvolvimento Kotlin configurado em sua máquina. Você pode usar o IntelliJ IDEA, Android Studio ou qualquer outra IDE compatível com Kotlin. Certifique-se também de que o Kotlin esteja instalado em seu sistema.

Passo 2: Escrevendo o Código
Aqui está o código que iremos desenvolver:

kotlin
Copy code
fun main() {
    // Solicitar ao usuário um número de 1 a 7 e armazená-lo na variável "dia"
    print("Digite um número de 1 a 7 para representar um dia da semana: ")
    val dia = readLine()?.toIntOrNull() ?: 0
    
    // Usar uma estrutura "when" para determinar o dia da semana
    val result = when (dia) {
        1 -> "Domingo"
        2 -> "Segunda-feira"
        3 -> "Terça-feira"
        4 -> "Quarta-feira"
        5 -> "Quinta-feira"
        6 -> "Sexta-feira"
        7 -> "Sábado"
        else -> "Esse dia não existe"
    }
    
    // Exibir o resultado
    println("O dia da semana é: $result")
}
Passo 3: Entendendo o Código
Aqui está uma explicação do código:

fun main(): Isso define a função principal do programa.

print("Digite um número de 1 a 7 para representar um dia da semana: "): Isso exibe uma mensagem no console, solicitando que o usuário insira um número de 1 a 7.

val dia = readLine()?.toIntOrNull() ?: 0: Isso lê a entrada do usuário como uma string, converte-a para um número inteiro (se possível) ou define o valor padrão como 0 se a conversão falhar. O valor é armazenado na variável dia.

val result = when (dia) { ... }: Aqui usamos a expressão when para determinar o dia da semana com base no valor de dia. Dependendo do valor de dia, uma string correspondente é atribuída à variável result.

println("O dia da semana é: $result"): Finalmente, exibimos o resultado, incluindo o dia da semana determinado.

Passo 4: Executando o Programa
Após escrever o código, compile e execute o programa em sua IDE Kotlin. Você verá a mensagem de solicitação para inserir um número, e o programa retornará o dia da semana correspondente.