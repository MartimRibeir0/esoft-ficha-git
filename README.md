# esoft-ficha-git

Ficha prática de Git da unidade curricular de Engenharia de Software (ESOFT). O objetivo é praticar o fluxo básico de Git e GitHub: commits, branches, merge e push, sobre um pequeno projeto Java.

## Conteúdo

- `src/main/java/org/example/Main.java`: programa de consola "Hello world!".
- `src/main/java/HelloWorld.java` e `HelloWorld.form`: janela Swing criada com o GUI Designer do IntelliJ IDEA.

## Requisitos

- JDK 23
- Maven
- IntelliJ IDEA (necessário para compilar o `HelloWorld.form`)

## Executar

Abrir o projeto no IntelliJ IDEA e executar `Main` ou `HelloWorld`.

Pela linha de comandos (apenas a versão de consola):

```bash
mvn compile
java -cp target/classes org.example.Main
```
