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

```Scala
def functionName(variable1: var1Type, variable1: var2Type> .....) : returnType = {

...
...
...
...

}
```

1. Each line of code written in Scala is an expression so every statement returns something. There is no needed to use a `return` keyword in Scala.
2. Return type specified at the declaration of the function makes sure that the evaluated function will return the  expected type of variable.
3. If return type is omitted, the compiler will evaluate the function definition and assign a common parent object type (if there are multiple object types eligible for return types) as the return type of the function.


