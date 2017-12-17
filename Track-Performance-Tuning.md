# Note for performance tunie
* don't  rush to change the code. Profiling and analyze current report firstly. If you have some ideas, note them.
- I stopped myself to continuously change the code for performance(because I have many ideas on how to tune it). Analyze the output, and evaluate your ideas. 
* the visualvm cpu sampling and profiling does not work for such ultra latency test because
. the calculation of how long a method use cpu in a period is meaningless. We hope to track the latency of each message processing.
. the sampling rate(every 50 ms?) is too big.
. the profiling instrument will cause performance impact. 
* warm up is helpful in some case. Evaluate and try it.

# Dec 17, 2017 - use LMAX DISRUPTOR since pick Q takes more time

Replace only pickFromInputQ with DISRUPTOR(+BusySpinWaitStrategy). We can see the performance is improved signifigantly(see the  pickFromInputQ_us column). 
* note: But CPU usage is high(50% for my 4 cores cpu - intel i7-6600u 2.60GHz)
* note: similar performance with ArrayBlockingQueue, if default strategy(SleepingWaitStrategy) is used.

|type|put2InputQ_us|pickFromInputQ_us|match_us|pickFromOutputQ_us|
|--|--|--|--|--|
|count|172.0|172.0|172.0|172.0|
|mean|0.9072848837209302|232.97152906976743|3.0463488372093024|471.8725697674418|
|std|0.6568787129393462|1572.4888987074648|2.277090689071463|2342.746827749816|
|min|0.364|4.74|1.094|8.022|
|25%|0.365|6.19875|1.823|11.668|
|50%|0.729|6.928|2.188|13.856|
|75%|1.094|8.387|2.917|19.325499999999998|
|90%|1.786600000000002|18.523100000000007|5.469|725.3234|
|95%|2.188|445.3599499999972|6.56345|1161.8046|
|99%|2.764119999999994|6033.615089999981|12.889299999999958|11197.889049999918|
|max|5.104|18345.67|17.866|22478.031|

Test Data
```
{
	"start_time":"2017-12-17T02:40:27.120Z",
	"rate_per_second":"4.52",
	"order_count":2203,
	"end_time":"2017-12-17T02:48:35.018Z",
	"duration_in_second":487,
	"latency_data_count":173
}

```

BTW: other enhancements
* web monitor(http://localhost:8080/test_summary.html) support view latency(tail 400) as graph).
* GC pause times are analyzed online, but not yet integrated the result to web monitor

# Dec 14,15,16, 2017 - 
Glad to have two day vacations, and weekend to tune this engine
1. only record latency(nanoTime) for latency orders
2. refactor to return Tuple, rather than as part of parameters in match method
3. add time on picking order from input Q
4. only calculate the latency on taker side(by record related timestamps in filled execution report), since maker side maybe sit in book long time.
5. python scripts to calculate the statistics of latency
6. GC output parsing java code

Got below result
1. pick from Q(both input and output) took more time, and the matching  process is fast(avg 5.3 us, 95% 12 us)
2. cpu usage is very low, since LinkedBlockingQueue is used.(similar test result with ArrayBlockingQueue, which is expected, but not used because I don't want introduce logic to control the out-of-capacity for this phase).
3. cannot identify obvious relationship between GC(and app thread stop) with the spike Q picking latency

|type|put2InputQ_us|pickFromInputQ_us|match_us|pickFromOutputQ_us|
|--|--|--|--|--|
|count|478.0|478.0|478.0|478.0|
|mean|1.261725941422594|748.6533933054393|5.363443514644351|221.17526569037656|
|std|1.3463244342974796|1932.4899826558315|6.229908042497636|1024.58946151024|
|min|0.0|7.293|0.365|7.657|
|25%|0.729|54.42100000000001|2.917|26.345|
|50%|1.093|70.738|4.741|32.817|
|75%|1.094|737.46525|5.47|63.9015|
|90%|2.188|1559.7446|6.928000000000001|424.6493000000001|
|95%|4.74|2685.687749999995|12.086749999999991|827.6025499999997|
|99%|6.564|11369.258260000042|20.054229999999997|2907.322100000022|
|max|7.658|17678.031|117.411|17108.478|

Test Data
```
{
	"start_time":"2017-12-16T13:21:32.485Z",
	"rate_per_second":"4.37",
	"un-purged_latency_data_count":10,
	"order_count":6166,
	"end_time":"2017-12-16T13:45:02.681Z",
	"duration_in_second":1410,
	"latency_data_count":479 (this is wrong, it includes header un-expectedly)
}
```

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