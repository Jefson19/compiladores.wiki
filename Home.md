#  Projeto de Compiladores
### Dupla: Jefson Matos e Thales Augusto

## **Proposta do projeto**
O projeto será dividido em três partes distintas, são elas:
1. Analisador léxico
2. Analisador semântico
3. Analisador sintático

## **Organização**
Para cada parte do projeto será criada uma nova branch forkada apartir do master, ao final do projeto será feito o merge de todos os branchs no master.

## Parte 1 - Analisador léxico
A linguagem a ser utilizada como entrada para verificação de tokens será a linguagem C. C é uma das linguagens de programação mais populares e existem poucas arquiteturas para as quais não existem compiladores para C. É uma linguagem de programação compilada de propósito geral, estruturada, imperativa e procedural.
Com este analisador proposto iremos representar os tokens da seguinte forma:
1. Macro
2. Nome de biblioteca
3. Tipo de dado
4. Nome de função
5. Variavel
6. Operadores
   1. Atribuição
   2. Aritméticos
   3. Lógicos
7. Palavras reservadas
8. Estruturas
   1. Condicional
   2. Repetição
### Exemplos:
1. Token Macro: #include
2. Token Biblioteca: stdio.h
3. Token Tipo de dado: int
4. Token Nome de função: main
5. Token Variavel: x
6. Operadores
   1. Token Atribuição: =
   2. Token Aritmético: +
   3. Token Lógico: <=
7. Token Palavra reservada: typedef
8. Estruturas
   1. Token Condicinal: if
   2. Token Repetição: for