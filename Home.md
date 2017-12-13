It is an OrderBook(Matching Engine). 
* It support LIMIT and MARKET order.
* The thread model and data structure definition is clear
* It can be easily extended to any instrument
* It can be easily extended with all interface, e.g. FIX. It already provides a Spring Boot Web/Restful GUI.

Today's performance(Dec 13, 2017)
```
macro seconds ( 1/1000,000)
>>> df.describe()
        recvEpochMS    put2ReqQ   pickANDmatch  addANDpickOutput
count  2.640000e+02  264.000000     264.000000        264.000000
mean   1.513153e+12    1.708663    2857.073818        440.690269
std    4.577423e+05    1.438593   28920.917469       2525.597672
min    1.513152e+12    0.000000       8.752000          7.658000
25%    1.513152e+12    0.730000      51.053000         21.150750
50%    1.513153e+12    1.459000      94.265500         37.195500
75%    1.513153e+12    2.188000    1248.337750         90.071500
max    1.513153e+12   12.034000  467725.726000      30824.003000

put2ReqQ         - T.put.the.order.to.engine.input.Q - T.received.the.order 
pickANDmatch     - T.match.done -  T.put.the.order.to.engine.input.Q 
addANDpickOutput - T.picked.match.result.from.output.Q - T.match.done
```

Next:
1. performance benchmark. The Spring wrapper has include some logic about it.
2. a better GUI
3. a better wiki
4. refactor the code for easy reading.
5. integrate with my QFJTutorial