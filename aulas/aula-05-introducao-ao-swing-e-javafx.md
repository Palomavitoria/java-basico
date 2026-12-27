# Aula 05 – Introdução ao Swing e JavaFX ☕

## 📚 Conteúdo da aula

- Organização do Java por pacotes (*Packages*).
- Principais pacotes do Java.
- Importação de bibliotecas.
- Introdução à biblioteca Swing.
- Evolução das interfaces gráficas: AWT e Swing.
- Componentes de interfaces gráficas.
- Conceitos de Herança e Encapsulamento.
- Modificadores de acesso `private` e `public`.
- Introdução à plataforma JavaFX.

---

## 1. Java funciona por pacotes (Packages)

O Java organiza suas classes em **pacotes (Packages)**, que funcionam como pastas, agrupando classes com funcionalidades relacionadas.

Essa organização facilita a localização, a reutilização e a manutenção do código.

### Principais pacotes apresentados

| Pacote | Função |
|---|---|
| `java.lang` | Contém classes fundamentais do Java, como `String`, `Math` e `System`. |
| `java.applet` | Relacionado à criação de applets, tecnologia antiga e descontinuada. |
| `java.util` | Oferece recursos como coleções, listas e ferramentas utilitárias. |
| `java.math` | Contém recursos para operações matemáticas e números de alta precisão. |
| `java.net` | Oferece recursos para comunicação em rede. |
| `javax.sound` | Reúne recursos relacionados a áudio. |
| `javax.media` | Relacionado a recursos de mídia; não faz parte das APIs padrão atuais do Java. |
| `javax.swing` | Contém componentes para criação de interfaces gráficas. |
| `javafx.fxml` | Permite trabalhar com interfaces JavaFX utilizando arquivos FXML. |

**Observação:** alguns pacotes apresentados pertencem a tecnologias antigas ou não estão disponíveis no JDK atual.

### Importação de pacotes

A palavra-chave `import` permite utilizar classes de outros pacotes no código Java.

Exemplo:

```java
import javax.swing.JFrame;
import javax.swing.JButton;
```

Também podemos importar todas as classes públicas de um pacote:

```java
import javax.swing.*;
```

**Importante:** o pacote `java.lang` é importado automaticamente pelo Java, portanto não precisamos importá-lo manualmente.

---

## 2. Biblioteca Swing

O **Swing** é uma biblioteca do Java utilizada para desenvolver interfaces gráficas (GUI – Graphical User Interface).

Com ela, podemos criar elementos visuais como:

- Janelas;
- Botões;
- Caixas de texto;
- Menus;
- Rótulos;
- Caixas de seleção.

### Evolução das interfaces gráficas

**AWT (Abstract Window Toolkit):**

Foi uma das primeiras bibliotecas do Java para criação de interfaces gráficas. Utiliza componentes associados aos recursos visuais do sistema operacional.

**Swing:**

Surgiu posteriormente, ampliando os recursos do AWT e oferecendo mais componentes e flexibilidade para desenvolver interfaces gráficas.

O Swing foi desenvolvido sobre a estrutura do AWT.

### Como importar as bibliotecas

Para utilizar componentes do Swing:

```java
import javax.swing.*;
```

Para utilizar componentes do AWT:

```java
import java.awt.*;
```

É possível utilizar recursos das duas bibliotecas no mesmo projeto.

---

## 3. Componentes de uma interface gráfica

Os componentes são os elementos visuais utilizados na construção de uma interface gráfica.

Exemplos:

| Componente | Função |
|---|---|
| `JFrame` | Cria uma janela. |
| `JButton` | Cria um botão. |
| `JLabel` | Exibe um texto ou rótulo. |
| `JTextField` | Cria um campo de texto. |
| `JCheckBox` | Cria uma caixa de seleção. |

Cada componente pode receber um nome por meio de uma variável, facilitando sua identificação e manipulação no código.

Exemplo:

```java
JButton botao = new JButton("Clique aqui");
```

Nesse exemplo:

- `JButton`: tipo do componente.
- `botao`: nome da variável.
- `"Clique aqui"`: texto exibido no botão.

**Dica:** utilizar nomes claros e significativos facilita a leitura e a organização do código.

---

## 4. Conceitos de Programação Orientada a Objetos (POO)

Para trabalhar com interfaces gráficas, é importante compreender alguns conceitos da Programação Orientada a Objetos.

### Herança

Permite que uma classe herde características e comportamentos de outra classe, favorecendo o reaproveitamento de código.

Exemplo:

```java
public class MinhaJanela extends JFrame {
}
```

Nesse exemplo, `MinhaJanela` herda características da classe `JFrame`.

A palavra-chave `extends` indica a herança.

### Encapsulamento

Consiste em proteger e controlar o acesso aos atributos e métodos de uma classe.

Esse conceito ajuda a evitar alterações indevidas nos dados e mantém o código mais organizado.

### Modificadores de acesso

Os modificadores de acesso determinam onde atributos, métodos e classes podem ser acessados.

| Modificador | Significado |
|---|---|
| `public` | Permite acesso de outras classes, respeitadas as regras de pacotes e módulos. |
| `private` | Permite acesso somente dentro da própria classe. |

Exemplo:

```java
public class Pessoa {

    private String nome;

    public void setNome(String nome) {
        this.nome = nome;
    }
}
```

Nesse exemplo:

- `public`: permite que o método seja acessado externamente.
- `private`: protege o atributo `nome`.
- `setNome()`: permite alterar o nome por meio de um método público.

---

## 5. Plataforma JavaFX

O **JavaFX** é uma plataforma utilizada para desenvolver aplicações com interfaces gráficas no Java.

Ele oferece recursos para criar aplicações visuais modernas e interativas.

### Principais recursos do JavaFX

- Criação de interfaces gráficas.
- Animações e efeitos visuais.
- Componentes interativos.
- Personalização de interfaces com CSS.
- Utilização de arquivos FXML para estruturar interfaces.
- Integração com código Java.

### Swing x JavaFX

| Swing | JavaFX |
|---|---|
| Biblioteca tradicional do Java. | Plataforma para desenvolvimento de interfaces gráficas. |
| Utiliza componentes como `JFrame` e `JButton`. | Utiliza componentes como `Stage`, `Scene` e `Button`. |
| Não utiliza CSS nativamente para estilização. | Permite estilização com CSS. |
| Interfaces construídas principalmente pelo código Java. | Permite construir interfaces com Java e FXML. |

**Importante:** Swing e JavaFX são tecnologias diferentes, mas ambas permitem desenvolver aplicações desktop com interfaces gráficas.

---

## 6. Resumo geral da aula

- Java organiza suas classes em pacotes (*Packages*).
- A palavra-chave `import` permite utilizar classes de outros pacotes.
- `java.lang` é importado automaticamente.
- AWT foi uma das primeiras bibliotecas gráficas do Java.
- Swing ampliou os recursos disponíveis para criação de interfaces gráficas.
- Os componentes podem ser identificados por nomes.
- Herança permite reutilizar características de outras classes.
- Encapsulamento protege e controla o acesso aos dados.
- `private` restringe o acesso à própria classe.
- `public` permite acesso externo.
- JavaFX oferece recursos para desenvolver interfaces gráficas modernas.

### 🎯 Objetivo da aula

Compreender como o Java organiza suas bibliotecas e conhecer as ferramentas utilizadas para desenvolver interfaces gráficas, especialmente Swing e JavaFX, relacionando esses recursos aos conceitos de Programação Orientada a Objetos.

---

**Curso:** Java Básico – Curso em Vídeo  
**Professor:** Gustavo Guanabara  
**Aula:** 05 – Introdução ao Swing e JavaFX
