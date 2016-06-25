_The goal of this section is for you to write some code for multiplying two numbers together_

Since we can only add and subtract in MARIE, there is no multiple command in MARIE. Instead we can use a combination of Add and Subtract.

# Theory and Things you must understand
Say for the equation `3*4` we can say that 3 is added to itself 4 times: e.g. `3+3+3+3` or 4 is added to itself 3 times: `4+4+4`.

## If...Else...Then Statements
There are **no** `If...Else...Then...` statements in MARIE. Instead we use Skipcond ___. Skipcond (num) skips the next line if the statement is **True**.

# Writing the Code
So what we need for the equation `X*Y` is two variables, `X` and `Y`.

What we can do is that for user to input numbers into the two variables so:
```
INPUT
Store X
INPUT
Store Y
```
The idea is we are going to add X, Y Times

Now we are going to execute main loop - this is because we need to check when Y is equal to 0. So the main loop will look something like:
```
loop,    Load num
         Add X
         Store num
         Load Y
         Subt one
         Store Y
         Skipcond 400
         Jump loop
         Load num
         Output
         Halt
```
This code bascially, loads num (var) into the _AC_, then Adds X to it and stores it back into the variable num. Then it loads Y into AC and subtracts 1 and stores it back into Y. Then it uses the Skipcond 400 statement to check if Y is equal to 0. If it is it will 'Jump' over the `Jump loop` command and Loads the number and Outputs it. Now, we need to declare the variables. So:
```
X, DEC 0
Y, DEC 0
one, DEC 1
num, DEC 0
```

# Full Code
```
INPUT
Store X
INPUT
Store Y

loop,    Load num
         Add X
         Store num
         Load Y
         Subt one
         Store Y
         Skipcond 400
         Jump loop
         Load num
         Output
         Halt

X, DEC 0
Y, DEC 0
one, DEC 1
num, DEC 0
```