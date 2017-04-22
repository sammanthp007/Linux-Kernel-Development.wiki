## Binding
Bindings can take place at language design time, language implementation time, compile time, load time, link time, or run time.

Binding 2 Types:
1. Static: 2 Types
    * a. Implicit: 
        - Different namespace: @apple or %apple or $apple
        - Type inference: in c#, var a = 2 means a is an integer
    * Explicit
2. Dynamic


There are two disadvantages to dynamic type binding. 
- First, it causes programs to be less reliable, because the error-detection capability of the compiler is diminished relative to a compiler for a language with static type bindings. Dynamic type binding allows any variable to be assigned a value of any type. Incorrect types of right sides of assignments are not detected as errors; rather, the type of the left side is simply changed to the incorrect type.

- Perhaps the greatest disadvantage of dynamic type binding is cost. The cost of implementing dynamic attribute binding is considerable, particularly in execution time. Type checking must be done at run time. Furthermore, every variable must have a run-time descriptor associated with it to maintain the cur- rent type. The storage used for the value of a variable must be of varying size, because different type values require different amounts of storage.

Finally, languages that have dynamic type binding for variables are usually implemented using pure interpreters rather than compilers. Computers do not have instructions whose operand types are not known at compile time. There- fore, a compiler cannot build machine instructions for the expression A + B if the types of A and B are not known at compile time. Pure interpretation typically takes at least 10 times as long as it does to execute equivalent machine code.

In reality, the names of variables are never bound to types. Names can be bound to variables and variables can be bound to types.