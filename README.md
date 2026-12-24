# Lista 1 · Primeiros Programas

Primeiros programas em Java: entrada e saída pelo console, variáveis e operações aritméticas.

![Java](https://img.shields.io/badge/Java-17%2B-orange)

## Contexto

Lista 1 da disciplina **Programação Orientada a Objetos I** (Ciência da Computação, IFC Campus Rio do Sul). Cada pasta é um exercício independente com um `src/Main.java`.

## Exercícios

| Nº | Pasta | O que faz |
|---|---|---|
| 1 | `1-OlaMundo/` | Imprime "Alo Mundo" |
| 2 | `2-Informa_Escreve/` | Lê um número e mostra o valor informado |
| 3 | `3-Soma_DoisN/` | Lê dois inteiros e mostra a soma (o `main` está na classe interna `Main.Soma_DoisN`, ver abaixo) |
| 4 | `4-Media_Notas/` | Lê quatro notas e mostra a média |
| 5 | `5-Metros_Cm/` | Converte metros para centímetros |
| 6 | `6-Area_Circulo/` | Área do círculo a partir do raio (π = 3,14) |
| 7 | `7-Area_Quadrado/` | Área do quadrado a partir do lado |
| 8 | `8-Salario/` | Salário do mês a partir do valor da hora e das horas trabalhadas |
| 9 | `9-Farenheit_to_Celsius/` | Converte Fahrenheit para Celsius |
| 10 | `10-Calcular/` | Com dois inteiros e um real: dobro do 1º × metade do 2º, triplo do 1º + 3º e 3º ao cubo |
| 11 | `11-PesoIdeal/` | Peso ideal pela altura (fórmula 72,7 × h − 58) |
| 12 | `12-PesoHM/` | Peso ideal para homens (72,7 × h − 58) e mulheres (62,1 × h − 44,7) |
| 13 | `13-JoaoPescador/` | Excesso acima de 50 kg de peixe e multa de R$ 4,00 por kg excedente |
| 14 | `14-Salario_Hora/` | Demonstrativo de pagamento: bruto, IR (11%), INSS (8%), sindicato (5%) e líquido |
| 15 | `15-Latas_de_Tinta/` | Litros de tinta (1 L para 3 m²), latas de 18 L e custo (R$ 80 a lata) |
| 16 | `16-loja_de_tintas/` | Igual ao 15, com rendimento de 6 m²/L e comparação com galões de 3,6 L (R$ 25) |

A pasta `JAVA-1/` contém uma **cópia idêntica** dos 16 exercícios (mesmo código-fonte das pastas da raiz).

## Pré-requisitos

- JDK 17 ou superior (testado com JDK 21)

## Como rodar

A partir da pasta do exercício:

```bash
cd 4-Media_Notas
javac -encoding UTF-8 -d out src/*.java
java -cp out Main
```

Exceção: no exercício 3 o método `main` fica dentro da classe interna `Soma_DoisN`, então rode com:

```bash
java -cp out 'Main$Soma_DoisN'
```

No IntelliJ IDEA: **File > Open** na pasta do exercício, marque `src` como *Sources Root* se preciso e rode o `main`.

## Estrutura

```
.
├── 1-OlaMundo/src/Main.java
├── ...
├── 16-loja_de_tintas/src/Main.java
└── JAVA-1/        # cópia dos mesmos exercícios
```

## Problemas conhecidos

- `7-Area_Quadrado`: a mensagem final diz "Área do círculo" em vez de "Área do quadrado".
- `15` e `16`: a quantidade de latas não é arredondada para cima (pode sair "2,35 latas").

## Status e próximos passos

Concluído (exercícios de aula). Ideias:

- Remover a pasta duplicada `JAVA-1/` (ou as pastas da raiz) para ter uma única cópia
- Usar `Math.ceil` para latas/galões e `Math.PI` no círculo
- Tratar entrada inválida com `try/catch` de `InputMismatchException`

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
