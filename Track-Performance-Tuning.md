# Note for performance tunie
* don't  rush to change the code. Profiling and analyze current report firstly. If you have some ideas, note them.
- I stopped myself to continuously change the code for performance(because I have many ideas on how to tune it). Analyze the output, and evaluate your ideas. 
* the visualvm cpu sampling and profiling does not work for such ultra latency test because
. the calculation of how long a method use cpu in a period is meaningless. We hope to track the latency of each message processing.
. the sampling rate(every 50 ms?) is too big.
. the profiling instrument will cause performance impact. 
* warm up is helpful in some case. Evaluate and try it.


# Dec 14, 2017 - glad to have a one day vacation to tune this engine
1. only record latency(nanoTime) for latency orders
2. refactor to return Tuple, rather than as part of parameters in match method
3. add time on picking order from input Q
4. only calculate the latency on taker side(by record related timestamps in filled execution report), since maker side maybe sit in book long time.

# Dec 13 , 2017 

## architecture
1. matching engine will receive order request from restful api(by spring boot)
2. jmeter is used to simulate banks, populate order book, and trigger latency data dump
3. several columns . A order will flow like below
recvEpochMS    - the time that arrives the web server.
put2ReqQ   - time : arrive web server -> put it to the input request Q of matching engine
pickANDmatch  - time : pit to input Q -> match done
addANDpickOutput - time : match done -> put to output Q -> pick up by consuming thread

## test case 
1. background order- 120 order/minutes - 40 banks( 20 sending bid, and 20 sending offer)
2. latency order 2 order/minutes - 5 banks to send bid order - only calculate the latency on these orders
3. order book is populated in advance as setup step. It will let both background order and latency order fill in single execution.

## TODO 
* split the pickANDmatch  into 2 parts 1) put to input Q -> pick from input Q 2) match
* whether any relationship with minor GC(full GC)
* try it on linux (I have only linux VM , on windows 7 virtual box. What's the diff between linux on VM, and the linux on direct hardware)
* try diff sending rate
* evaluate whether reactor or DISCUPTOR should be used
* comparing with other libraries 
* record CPU usage - see JVM trouble shooting summary on how to do that with linux command. I suspect the large latencies were caused by GC.
* is it true that 32bit jvm faster than 64bit one?  try it.


## Test Result

1. build a fat jar: gradle shadowJar
2. start java -jar BaoyingOrderBookFat-2017-12-13_202535.636-all.jar
3. run jmeter - OrderBook\src\test\resources\jmeter\OrderBook.jmx
4. check test  result ~\log\LatencyData_OverallStart_20171213_075645.7Z.csv, ~\log\LatencySummary_OverallStart_20171213_075645.7Z.json.txt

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

## Note - for pure matching performance - 170~200 nano second in avg. And each System.nanoTime() will take about 12 nano second in avg. My code get nano time many times. Not high priority but should be noted.
It took about 170~200 nano second in avg for each matching.
baoying.orderbook.MatchingEnginePerfTest
```
int loopCount = 1000_000;
List<MatchingEnginOutputMessageFlag> execReportsAsResult = new ArrayList<>();
List<OrderBookDelta> orderbookDeltasAsResult = new ArrayList<>();
long start = System.nanoTime();
for(int i=0; i<loopCount; i++ ){
	_exchange.match(new ExecutingOrder(b_160_1mio,System.nanoTime()),offerBook,bidBook,execReportsAsResult, orderbookDeltasAsResult);
}
long end = System.nanoTime();
System.out.println("avg nano second per matching:" + (end - start)/loopCount);
```