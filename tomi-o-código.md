// 1. Verifica se idade é menor que 18 e exibe mensagem correspondente
let idade = 20;
if (idade < 18) {
    console.log("Menor de idade");
} else {
    console.log("Maior de idade");
}

// 2. Verifica se saldoConta é negativo e exibe mensagem correspondente
let saldoConta = -100;
if (saldoConta < 0) {
    console.log("Saldo negativo");
} else {
    console.log("Saldo positivo");
}

// 3. Usa loop for para exibir números de 1 a 10 no console
for (let i = 1; i <= 10; i++) {
    console.log(i);
}

// 4. Usa loop for para exibir números ímpares de 1 a 10 no console
for (let i = 1; i <= 10; i++) {
    if (i % 2 !== 0) {
        console.log(i);
    }
}

// 5. Usa loop for para exibir a tabuada do 7 no console (de 1 a 10)
for (let i = 1; i <= 10; i++) {
    console.log(7 * i);
}

// 6. Função que verifica se um número é negativo
function ehNegativo(numero) {
    return numero < 0;
}

// 7. Função que retorna a soma de dois números
function soma(a, b) {
    return a + b;
}

// 8. Função que retorna o menor de três números
function menorNumero(num1, num2, num3) {
    return Math.min(num1, num2, num3);
}

// 9. Função que verifica se um número é par
function ehPar(numero) {
    return numero % 2 === 0;
}

// 10. Função que calcula o fatorial de um número
function fatorial(numero) {
    if (numero === 0 || numero === 1) {
        return 1;
    } else {
        return numero * fatorial(numero - 1);
    }
}

// 11. Calcula a soma dos números pares de 1 a 100
let somaPares = 0;
for (let i = 2; i <= 100; i += 2) {
    somaPares += i;
}
console.log(somaPares);

// 12. Função que verifica se um número é múltiplo de outro
function ehMultiplo(num1, num2) {
    return num1 % num2 === 0;
}

// 13. Verifica se um número é negativo, positivo ou zero
function verificaNumero(numero) {
    if (numero > 0) {
        console.log("Positivo");
    } else if (numero < 0) {
        console.log("Negativo");
    } else {
        console.log("Zero");
    }
}

// 14. Função que verifica se a soma de dois números é divisível por 5
function somaDivisivelPor5(num1, num2) {
    return (num1 + num2) % 5 === 0;
}

// 15. Converte temperatura de Celsius para Fahrenheit
function celsiusParaFahrenheit(celsius) {
    return (celsius * 9/5) + 32;
}
