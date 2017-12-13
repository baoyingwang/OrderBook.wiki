
Dec 13 , 2017 

architecture
1. matching engine will receive order request from restful api(by spring boot)
2. jmeter is used to simulate banks, populate order book, and trigger latency data dump
3. several columns . A order will flow like belo
recvEpochMS    - the time that arrives the web server.
put2ReqQ   - time : arrive web server -> put it to the input request Q of matching engine
pickANDmatch  - time : pit to input Q -> match done
addANDpickOutput - time : match done -> put to output Q -> pick up by consuming thread

test case 
1. background order- 120 order/minutes - 40 banks( 20 sending bid, and 20 sending offer)
2. latency order 2 order/minutes - 5 banks to send bid order - only calculate the latency on these orders
3. order book is populated in advance as setup step. It will let both background order and latency order fill in single execution.

TODO 
1. split the pickANDmatch  into 2 parts 1) put to input Q -> pick from input Q 2) match
2. whether any relationship with minor GC(full GC)
3. try it on linux
4. try diff sending rate
5. evaluate whether reactor or DISCUPTOR should be used

```
unit : macro seconds ( 1/1000,000). I will use better name in later test report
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

```