# performance test design - TODO add a diagram 

* latency orders are sent and measured, while background order are sending. E.g. 2 latency orders per second, and 200 background orders per second.
* on latency orders, the matching app will record the start/end time(sys nano) of each phase.
* FIX test tool(my own code) is used to send orders(both latency order and background orders)
* web monitor supports to see the current test status（aka test summary), e.g. start time, end time(current time), total orders( both background and latenty）, latency order count, tail 200 latency order latency data and chart. Angular is used to show data; c3chart is used for chart. 
* latency data statistics are calculated by python, with pandas module. Just the basic data frame.describe( multi percentiles) is used. 
* GC took time is also parsed on every web monitor refresh( test summary). Java code. TODO: use python rather than java.

note: jmeter is NOT used anymore, because web interface is too slow to send trades(TODO: why so slow?). FIX test tool is prepared(including related scripts - run_multi_scenarios.sh)


# TODO
* better throughput tuning - the bottleneck it the pickFromOutputQ (event bus) - 1) thread model 2) is disk IO bottleneck? 3) is network bottleneck?

* better latency tuning 
reduce young Gen GC - see Dec 26 test result(below)
others?


Others

## write a script to analyze/compare 2 different scenario(e.g. Disruptor Busy CPU and Blocking Queue). Currently, a script is prepared to analyze single scenario(post_parsing_all_zipped_output.sh and parseLatencyData.py)

##(DONE - Dec 26, 2017)  vmstat is recorded but not yet put to diagram. Update related script to include vmstat result (vmstat 5 -t >> vmstat_begin.from$(date '+%Y%m%d_%H%M%S').log &)

# Findings

## from test result of Dec 26, 2017
1. the match_us is very stable on any load
2. the pickFromOutputQ_us dramatically increases on load 500 order per second. It is related with the 1) thread model. Single thread on ER bus to update local cache(OMS) and to send external FIX tool. It can be mitigated by setup a new dedicated thread for sending orders to external FIX tool. 2) during high load, it prints much more logs 3) and memory usage are increasing, because the messages cannot be consumed in time
3. no much difference between the Disruptor_BusySpinWaitStrategy and Disruptor_BusySpinWaitStrategy. The Disrtuptor document says BusySpinWaitStrategy is for low latency , and BusySpinWaitStrategy is for ultra low latency. We could only use BusySpinWaitStrategy for performance tuning, since they use similar resource(mainly on CPU) 



# Note for performance tuning
* don't  rush to change the code. Profiling and analyze current report firstly. If you have some ideas, note them.
- I stopped myself to continuously change the code for performance(because I have many ideas on how to tune it). Analyze the output, and evaluate your ideas. 
* the visualvm cpu sampling and profiling does not work for such ultra latency test because
. the calculation of how long a method use cpu in a period is meaningless. We hope to track the latency of each message processing.
. the sampling rate(every 50 ms?) is too big.
. the profiling instrument will cause performance impact. 
* warm up is helpful in some case. Evaluate and try it.

# Dec 27, 2017 - better throughput - investigation on 500 msg/second
The different strategies are similar on the test result. So, we just check one of them.
Dumped the heap while re-running, and found that 
- the OMS used too many memory(200M+). TODO: OMS should ignore latency orders. Right now, it only ignore background orders.
One instance of "baoying.orderbook.app.SimpleOMSEngine" loaded by "sun.misc.Launcher$AppClassLoader @ 0xcaf702a8" occupies 233,014,992 (30.12%) bytes. The memory is accumulated in one instance of "java.util.concurrent.ConcurrentHashMap$Node[]" loaded by "<system class loader>".


- the FIX IO used too many memory(150M + 130M). I suspect it is because of slow consumer issue. The FIX testtool clients cannot handle such high volume messages. TODO: re-test, after improving the performance of FIX testtool clients, e.g. switch multi threads, or improve the logging, or both. Right now, the testtool client has disable FIX storage.
One instance of "org.apache.mina.transport.socket.nio.NioSocketSession" loaded by "sun.misc.Launcher$AppClassLoader @ 0xcaf702a8" occupies 158,170,400 (20.45%) bytes. 
One instance of "org.apache.mina.transport.socket.nio.NioSocketSession" loaded by "sun.misc.Launcher$AppClassLoader @ 0xcaf702a8" occupies 132,223,776 (17.09%) bytes. 

- executor(since thread) of event bus queued too many tasks
Since the FIX IO was blocked. The tasks(which invoke FIX IO) cannot proceed, then all queued here. We still need focus on FIX IO.
One instance of "java.util.concurrent.ThreadPoolExecutor" loaded by "<system class loader>" occupies 154,390,240 (19.96%) bytes. The instance is referenced by com.google.common.eventbus.Subscriber$SynchronizedSubscriber @ 0xcc6ff340 , loaded by "sun.misc.Launcher$AppClassLoader @ 0xcaf702a8". 


- the engine cannot handle messages after 2 minutes. You can see many metric changes at that time(around 07:44 - Blocking Q 500msg), e.g. vmstat memory cache(Linux vmstat命令实战详解
 https://www.cnblogs.com/ggjucheng/archive/2012/01/05/2312625.html)

![BlockingQueue_X_bg500perSec_20171226_074117_duration600Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/BlockingQueue_X_bg500perSec_20171226_074117_duration600Sec_latency_overall.png)


# Dec 26, 2017 - merry xrismas - in the past week, most time is on setup test harness
btw - performance of single cpu is very very bad ( my vm was assigned with single cpu initially)

Test System Basic Info - It is a linux VM on win 7 64bit
```
gc Name 1:ParNew
gc Name 1 Pool 1:Par Eden Space
gc Name 1 Pool 2:Par Survivor Space
gc Name 2:ConcurrentMarkSweep
gc Name 2 Pool 1:Par Eden Space
gc Name 2 Pool 2:Par Survivor Space
gc Name 2 Pool 3:CMS Old Gen
os Arch:amd64
os AvailableProcessors:2
os Name:Linux
os Version:4.4.0-104-generic
runtime Name:7716@BaoyingUbuntu
runtime SpecName:Java Virtual Machine Specification
runtime SpecVendor:Oracle Corporation
runtime SpecVersion:1.8
runtime VmName:Java HotSpot(TM) 64-Bit Server VM
runtime VmVendor:Oracle Corporation
runtime VmVersion:25.101-b13
```
Summary
1. the match_us is very stable on any load
2. the pickFromOutputQ_us dramatically increases on load 500 order per second. It is related with the 1) thread model. Single thread on ER bus to update local cache(OMS) and to send external FIX tool. It can be mitigated by setup a new dedicated thread for sending orders to external FIX tool. 2) during high load, it prints much more logs 3) and memory usage are increasing, because the messages cannot be consumed in time
3. no much difference between the Disruptor_BusySpinWaitStrategy and Disruptor_BusySpinWaitStrategy. The Disrtuptor document says BusySpinWaitStrategy is for low latency , and BusySpinWaitStrategy is for ultra low latency. We could only use BusySpinWaitStrategy for performance tuning, since they use similar resource(mainly on CPU) 

Test Result Data is here:
[20171226_test_result_data.zip](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/20171226_test_result_data.zip)
note: looks like not easy to understand, if you haven't read the code or this wiki.

## 50 per second on diff strategies
![BlockingQueue_X_bg50perSec_20171226_063657_duration600Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/BlockingQueue_X_bg50perSec_20171226_063657_duration600Sec_latency_overall.png)
![Disruptor_BusySpinWaitStrategy_bg50perSec_20171226_061723_duration300Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/Disruptor_BusySpinWaitStrategy_bg50perSec_20171226_061723_duration300Sec_latency_overall.png)
![Disruptor_SleepingWaitStrategy_bg50perSec_20171226_063025_duration300Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/Disruptor_SleepingWaitStrategy_bg50perSec_20171226_063025_duration300Sec_latency_overall.png)
![Disruptor_YieldingWaitStrategy_bg50perSec_20171226_062354_duration300Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/Disruptor_YieldingWaitStrategy_bg50perSec_20171226_062354_duration300Sec_latency_overall.png)

## 200 per second on diff strategies
![BlockingQueue_X_bg200perSec_20171226_070806_duration600Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/BlockingQueue_X_bg200perSec_20171226_070806_duration600Sec_latency_overall.png)
![Disruptor_BusySpinWaitStrategy_bg200perSec_20171226_064828_duration300Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/Disruptor_BusySpinWaitStrategy_bg200perSec_20171226_064828_duration300Sec_latency_overall.png)
![Disruptor_SleepingWaitStrategy_bg200perSec_20171226_070134_duration300Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/Disruptor_SleepingWaitStrategy_bg200perSec_20171226_070134_duration300Sec_latency_overall.png)
![Disruptor_YieldingWaitStrategy_bg200perSec_20171226_065500_duration300Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/Disruptor_YieldingWaitStrategy_bg200perSec_20171226_065500_duration300Sec_latency_overall.png)

## 500 per second on diff strategies(the system cannot handle this load. You can see it from the pickFromOutputQ_us sub-plot)
![BlockingQueue_X_bg500perSec_20171226_074117_duration600Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/BlockingQueue_X_bg500perSec_20171226_074117_duration600Sec_latency_overall.png)
![Disruptor_BusySpinWaitStrategy_bg500perSec_20171226_071941_duration300Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/Disruptor_BusySpinWaitStrategy_bg500perSec_20171226_071941_duration300Sec_latency_overall.png)
![Disruptor_SleepingWaitStrategy_bg500perSec_20171226_073403_duration300Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/Disruptor_SleepingWaitStrategy_bg500perSec_20171226_073403_duration300Sec_latency_overall.png)
![Disruptor_YieldingWaitStrategy_bg500perSec_20171226_072654_duration300Sec_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/20171226_test_result/Disruptor_YieldingWaitStrategy_bg500perSec_20171226_072654_duration300Sec_latency_overall.png)





# Dec 18, 2017 - inputQ - LMAX DISRUPTOR(busy cpu) , outputQ -guava async event bus

|type|put2InputQ_us|pickFromInputQ_us|match_us|pickFromOutputQ_us|
|--|--|--|--|--|
|count|449.0|449.0|449.0|449.0|
|mean|0.626|268.639|1.603|194.84|
|std|0.5526|3131.712|2.628|550.56|
|min|0.0|0.365|0.364|2.187|
|25%|0.365|4.376|1.094|13.856|
|50%|0.365|5.469|1.458|17.138|
|75%|0.729|6.928|1.823|125.074|
|90%|0.73|116.0304|2.188|564.0354|
|95%|1.094|548.4284|2.917|737.3152|
|99%|2.917|825.12152|5.13416|1923.83112|
|max|6.563|50235.161|53.967|8923.994|



# Dec 17, 2017 - use LMAX DISRUPTOR since pick Q takes more time
LMAX DISRUPTOR - https://github.com/LMAX-Exchange/disruptor/wiki/Getting-Started

Replace only pickFromInputQ with DISRUPTOR(+BusySpinWaitStrategy). We can see the performance is improved signifigantly(see the  pickFromInputQ_us column). 
* note: But CPU usage is high(50% for my 4 cores cpu - intel i7-6600u 2.60GHz)
* note: similar performance with ArrayBlockingQueue, if default strategy(SleepingWaitStrategy) is used.

|type|put2InputQ_us|pickFromInputQ_us|match_us|pickFromOutputQ_us|
|--|--|--|--|--|
|count|121.0|121.0|121.0|121.0|
|mean|0.66|18.777|2.1426|225.59499173553718|
|std|0.29|81.192|0.438|1693.880477760186|
|min|0.364|4.74|1.094|8.022|
|25%|0.365|5.835|1.823|10.939|
|50%|0.729|6.563|2.188|12.398|
|75%|0.729|7.293|2.188|14.585|
|90%|1.094|8.386|2.553|138.924|
|95%|1.094|8.751|2.917|634.457|
|99%|1.459|514.2748|3.282|996.827399999999|
|max|1.824|654.877|3.646|18588.879|

note: this data has removed heading 50 latency data, avoid the warm up impact(which did impact-to be investigated).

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

YieldingWaitStrategy - low latency systems
It took more CPU - around 60~70 on my win 7 (it is higher than the BusySpinWaitStrategy - 50%). But performance is not as good as BusySpinWaitStrategy)

|type|put2InputQ_us|pickFromInputQ_us|match_us|pickFromOutputQ_us|
|--|--|--|--|--|
|count|207.0|207.0|207.0|207.0|
|mean|0.6817|72.244|1.8214|241.23057487922708|
|std|0.951|277.021|0.5125|452.59852395855114|
|min|0.0|1.094|0.364|2.187|
|25%|0.365|5.104|1.459|11.668|
|50%|0.729|5.47|1.823|13.491|
|75%|0.729|6.563|2.188|490.9755|
|90%|0.73|91.085|2.188|661.0024000000001|
|95%|0.9841|538.4867|2.552|757.9946|
|99%|2.14426|1258.52312|2.917|1778.4871799999992|
|max|11.303|2984.139|4.376|3777.211|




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