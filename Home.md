Welcome to the scala-projects wiki!

# Scala

***

## REPL
REPL stands for Read Evaluate Print and Loop. In scala you can evaluate your code within interactive language shell. Once scala is setup in your computer, you can invoke this environment by using the command `scala` within the terminal or console. This will start the interactive shell as shown below.

![](https://github.com/kesavasreeram/scala-projects/blob/develop/images/scala%20REPL.png)

User can come out of the interactive shell by pressing `Ctrl + c` buttons or using `:q` command within the shell.

***

## Variables in Scala

Immutable variables can be created using the syntax:

`val variableName : String = "Hello World";`

Mutable variables can be created using the syntax:

`var variableName : String = "Hello World";`

**Breaking down the above syntax:**

val/var      : keyword which allows you to create a immutable/mutable variable respectively.

variableName : name of the variable you are trying to initialize.

: String     : type of the variable you are trying to create.

=            : assignment operator.

"Hello World": value assigned to the variable.

**Key things to note:**

1. Declaring the type of the variable when you are creating it is not mandatory. If you are assigning a value to the variable at the time of declaration, the type of the variable will be auto inferred.
2. Semicolon at the end of the statement is not mandatory unless you are planning to write two statements within same line.

***

## Writing functions in Scala

Functions in scala are written in following syntax

```def functionName(variable1: <type>, variable1: <type> .....) : <return type> = {

...
...
...
...

}```