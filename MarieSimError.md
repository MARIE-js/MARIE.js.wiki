# OverFlow Error
This occurs when executing the code and the value of one of the registers goes beyond the range `0000` to `FFFF`. An example of the code which may cause the error is:
```
loop,   Load X
        Add X
        Store X
        Output
        Jump loop

X, DEC 1
```
This bug can be fixed by entering an exit point using the `HALT` instruction.