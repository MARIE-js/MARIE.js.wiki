# Concepts 
> Indirect Code such as `LoadI`, `StoreI`, `JnS X` can be used for Subroutines.

> Subroutines are typically written after the declaration of variables 

***

# Introduction
## Subroutines
Subroutines are very similar to _functions_ in other languages they provide ways to call other methods within the stack. We can use `LoadI`, `JnS` and `Skipcond (num)`.

## Stack
The stack is a data-format (other data-formats include array), in the stack we can perform operations these are `Push` and `Pop`. Now imagine a stack of boxes, we can put ('push') things on top of the stack and we can also remove ('pop') things from the stack. These is a great format of data-storage and is commonly used with _Reverse Polish Notation_ or RPN.

***

# Simple Push-Pop Example
_For this example we are going to basically going to push and pop only **positive** numbers onto a stack_
