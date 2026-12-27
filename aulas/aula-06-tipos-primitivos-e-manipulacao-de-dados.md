# 📚 Aula 06 – Tipos Primitivos e Manipulação de Dados

Nesta aula do curso **Java Básico**, do professor Gustavo Guanabara, foram apresentados conceitos importantes sobre os tipos de dados em Java, comentários no código, entrada e saída de dados e manipulação de valores.

## 💬 1. Comentários no código

Os comentários são utilizados para explicar partes do código e facilitar sua compreensão. Eles não são executados pelo programa.

O Java possui três formas principais de comentários:

**Comentário de uma linha (`//`)**

Utilizado para escrever comentários em uma única linha.

```java
// Este é um comentário de uma linha
```

**Comentário de várias linhas (`/* */`)**

Utilizado para escrever comentários que ocupam mais de uma linha.

```java
/*
Este é um comentário
de várias linhas.
*/
```

**Comentário de documentação (`/** */`)**

Utilizado para documentar classes, métodos e outros elementos do código.

```java
/**
 * Esta é uma documentação.
 */
```

## 🔢 2. Tipos primitivos

Os tipos primitivos são os tipos básicos de dados da linguagem Java. Eles permitem armazenar diferentes tipos de valores.

Os oito tipos primitivos são:

| Tipo | Descrição | Exemplo |
|---|---|---|
| `byte` | Número inteiro pequeno | `byte idade = 19;` |
| `short` | Número inteiro curto | `short ano = 2026;` |
| `int` | Número inteiro | `int quantidade = 100;` |
| `long` | Número inteiro longo | `long populacao = 100000L;` |
| `float` | Número decimal de precisão simples | `float nota = 8.5f;` |
| `double` | Número decimal de precisão dupla | `double altura = 1.54;` |
| `char` | Armazena um único caractere | `char letra = 'A';` |
| `boolean` | Armazena verdadeiro ou falso | `boolean aprovado = true;` |

## 🔄 3. Typecast

Typecast é a conversão de um tipo de dado para outro.

Pode acontecer de forma automática, quando a conversão é compatível, ou manual, quando é necessário indicar o tipo desejado.

Exemplo:

```java
int numero = 10;
float valor = (float) numero;
```

## 📦 4. Wrapper Classes

As Wrapper Classes são classes que representam os tipos primitivos como objetos.

Exemplos:

| Tipo primitivo | Wrapper Class |
|---|---|
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |

## 📤 5. Saída de dados

A saída de dados permite exibir informações na tela.

**`println()`**

Exibe uma informação e pula para a próxima linha.

```java
System.out.println("Olá, mundo!");
```

**`printf()`**

Permite exibir informações utilizando especificadores de formato.

```java
String nome = "Gustavo";
float nota = 8.5f;

System.out.printf("A nota de %s é %.1f", nome, nota);
```

**`format()`**

Também permite formatar a saída de dados.

```java
System.out.format("A nota de %s é %.1f", nome, nota);
```

Alguns especificadores utilizados:

| Especificador | Significado |
|---|---|
| `%s` | Texto |
| `%d` | Número inteiro |
| `%f` | Número decimal |
| `%.1f` | Número decimal com uma casa após a vírgula |
| `%.2f` | Número decimal com duas casas após a vírgula |
| `%n` | Quebra de linha |

## 📥 6. Entrada de dados

A entrada de dados permite que o usuário informe valores durante a execução do programa.

Para isso, podemos utilizar a classe `Scanner`.

Exemplo:

```java
import java.util.Scanner;

Scanner teclado = new Scanner(System.in);

System.out.print("Digite seu nome: ");
String nome = teclado.nextLine();

System.out.print("Digite sua idade: ");
int idade = teclado.nextInt();
```

Alguns métodos do Scanner:

| Método | Função |
|---|---|
| `nextLine()` | Lê uma linha de texto |
| `next()` | Lê uma palavra |
| `nextInt()` | Lê um número inteiro |
| `nextFloat()` | Lê um número decimal do tipo float |
| `nextDouble()` | Lê um número decimal do tipo double |

## ⚠️ 7. Incompatibilidades

As incompatibilidades acontecem quando tentamos utilizar ou converter tipos de dados de maneira inadequada.

É importante observar o tipo de dado esperado por cada variável, método ou operação para evitar erros durante a execução do programa.

## 🔁 8. Conversão de números para String e de String para números

Em Java, podemos converter números em textos e textos em números.

**Número para String:**

```java
int numero = 10;
String texto = Integer.toString(numero);
```

Também podemos utilizar:

```java
String texto = String.valueOf(numero);
```

**String para número:**

```java
String texto = "10";
int numero = Integer.parseInt(texto);
```

Para outros tipos:

```java
float valor = Float.parseFloat("8.5");
double preco = Double.parseDouble("19.90");
```

## 🔐 9. Métodos acessores (Getters e Setters)

Getters e Setters são métodos utilizados para acessar e modificar os atributos de uma classe.

- **Getter:** permite obter o valor de um atributo.
- **Setter:** permite modificar o valor de um atributo.

Exemplo:

```java
public class Aluno {
    private String nome;

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }
}
```

Nesse exemplo, o atributo `nome` é privado (`private`), e os métodos permitem consultar e alterar seu valor de maneira controlada.

---

## 💻 10. Código desenvolvido durante a aula

O código abaixo utiliza a classe `Scanner` para receber o nome e a nota de um aluno e, em seguida, apresenta essas informações formatadas na tela.

```java
package com.mycompany.tiposprimitivos;

import java.util.Scanner;

/**
 *
 * @author Acer
 */
public class TiposPrimitivos {

    public static void main(String[] args) {

        Scanner teclado = new Scanner(System.in);

        System.out.print("Digite o nome do aluno: ");
        String nome = teclado.nextLine();

        System.out.print("Digite a nota do aluno: ");
        float nota = teclado.nextFloat();

        //float nota = 8.5f;
        //System.out.println("A nota é " + nota);
        //String nome = "Gustavo";

        //System.out.printf("A nota de %s é %.4f \n", nome, nota);
        System.out.format("A nota de %s é %.1f \n", nome, nota);
    }
}
```

### 🖥️ Resultado esperado

O programa solicita o nome e a nota do aluno. Depois, apresenta o resultado utilizando `format()`.

Exemplo de execução:

```text
Digite o nome do aluno: Paloma
Digite a nota do aluno: 8.5
A nota de Paloma é 8,5
```

---

## 📝 Resumo da aula

Nesta aula, foram estudados:

- Comentários no código Java.
- Tipos primitivos.
- Typecast.
- Wrapper Classes.
- Saída de dados com `println()`, `printf()` e `format()`.
- Entrada de dados com `Scanner`.
- Incompatibilidades entre tipos.
- Conversão de números e Strings.
- Métodos acessores: Getters e Setters.

---

**Curso:** Java Básico – Curso em Vídeo  
**Professor:** Gustavo Guanabara  
**Aula:** 06 – Tipos Primitivos e Manipulação de Dados
