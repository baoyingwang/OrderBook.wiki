# Introduction
It is an OrderBook(Matching Engine). 
* It support LIMIT and MARKET order.
* The thread model and data structure definition is clear
* It can be easily extended to any instrument
* It can be easily extended with all interface, e.g. FIX. It already provides a Spring Boot Web/Restful GUI.

# Architecture - v1.1 (ongoing - note:v1.0 is released) 
![ME_1.1_architecture_20180107.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.1/ME_1.1_architecture_20180107.png)

# Architecture - v1.0 (released) 
![ME_1.0_architecture_20180107.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/ME_1.0_architecture_20180107.png)

Why not also use Disruptor on the output Q?
- is it required so fast for the output Q, since order has already executed?
- guava async event bus is rather easy to use. The code is clean.


# Current Performance - v1.0 - Jan 7, 2018
* note: rate per second during test 5000 orders per second
* note: java ArrayBlockingQueue is used as input Q. Another option is LMAX Disruptor, which is also supported.
* note: it is tested on my ubuntu(a VM of win7 64bit). 2 cpu are assigned to this vm.
![Disruptor_BusySpinWaitStrategy_bg5000perSec_lt60perMin_duration600sec_20180107_102049_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_linux/Disruptor_BusySpinWaitStrategy_bg5000perSec_lt60perMin_duration600sec_20180107_102049_latency_overall.png)

### images - linux vm (rate 50/500/1000/3000/5000 with BlockingQ or Disruptor as inputQ): 
* [linux BlockingQueue_X_bg5000perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_linux/BlockingQueue_X_bg5000perSec_lt60perMin_duration600sec_20180107_103335_latency_overall.png)
* [linux BlockingQueue_X_bg3000perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_linux/BlockingQueue_X_bg3000perSec_lt60perMin_duration600sec_20180107_092559_latency_overall.png)
* [linux BlockingQueue_X_bg1000perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_linux/BlockingQueue_X_bg1000perSec_lt60perMin_duration600sec_20180107_090050_latency_overall.png)
* [linux BlockingQueue_X_bg500perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_linux/BlockingQueue_X_bg500perSec_lt60perMin_duration600sec_20180107_083551_latency_overall.png)
* [linux BlockingQueue_X_bg50perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_linux/BlockingQueue_X_bg50perSec_lt60perMin_duration600sec_20180107_081058_latency_overall.png)
* [linux Disruptor_BusySpinWaitStrategy_bg5000perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_linux/Disruptor_BusySpinWaitStrategy_bg5000perSec_lt60perMin_duration600sec_20180107_102049_latency_overall.png)
* [linux Disruptor_BusySpinWaitStrategy_bg3000perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_linux/Disruptor_BusySpinWaitStrategy_bg3000perSec_lt60perMin_duration600sec_20180107_091320_latency_overall.png)
* [linux Disruptor_BusySpinWaitStrategy_bg1000perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_linux/Disruptor_BusySpinWaitStrategy_bg1000perSec_lt60perMin_duration600sec_20180107_084818_latency_overall.png)
* [linux Disruptor_BusySpinWaitStrategy_bg500perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_linux/Disruptor_BusySpinWaitStrategy_bg500perSec_lt60perMin_duration600sec_20180107_082324_latency_overall.png)
* [linux Disruptor_BusySpinWaitStrategy_bg50perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_linux/Disruptor_BusySpinWaitStrategy_bg50perSec_lt60perMin_duration600sec_20180107_075833_latency_overall.png)


### test result data - linux vm: https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/ME_1.0_test.result_20180107.zips_linux.zip

### images - win7 
* [win BlockingQueue_X_bg5000perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_win/BlockingQueue_X_bg5000perSec_lt60perMin_duration600sec_20180107_150950_latency_overall.png)
* [win BlockingQueue_X_bg3000perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_win/BlockingQueue_X_bg3000perSec_lt60perMin_duration600sec_20180107_144317_latency_overall.png)
* [win BlockingQueue_X_bg1000perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_win/BlockingQueue_X_bg1000perSec_lt60perMin_duration600sec_20180107_141710_latency_overall.png)
* [win BlockingQueue_X_bg500perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_win/BlockingQueue_X_bg500perSec_lt60perMin_duration600sec_20180107_135117_latency_overall.png)
* [win BlockingQueue_X_bg50perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_win/BlockingQueue_X_bg50perSec_lt60perMin_duration600sec_20180107_132534_latency_overall.png)
* [win Disruptor_BusySpinWaitStrategy_bg5000perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_win/Disruptor_BusySpinWaitStrategy_bg5000perSec_lt60perMin_duration600sec_20180107_145622_latency_overall.png)
* [win Disruptor_BusySpinWaitStrategy_bg3000perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_win/Disruptor_BusySpinWaitStrategy_bg3000perSec_lt60perMin_duration600sec_20180107_143011_latency_overall.png)
* [win Disruptor_BusySpinWaitStrategy_bg1000perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_win/Disruptor_BusySpinWaitStrategy_bg1000perSec_lt60perMin_duration600sec_20180107_140410_latency_overall.png)
* [win Disruptor_BusySpinWaitStrategy_bg500perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_win/Disruptor_BusySpinWaitStrategy_bg500perSec_lt60perMin_duration600sec_20180107_133822_latency_overall.png)
* [win Disruptor_BusySpinWaitStrategy_bg50perSec](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/images_ME_1.0_test.result_20180107.zips_win/Disruptor_BusySpinWaitStrategy_bg50perSec_lt60perMin_duration600sec_20180107_131245_latency_overall.png)



### test result data - win7: 
https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.0/ME_1.0_test.result_20180107.zips_win.zip

 

# Next
1. performance tuning (GC, more stable performance, etc)
2. complete the FIX interface (it should be simple to do that, based on my QFJTutorial code lines)
almost done - Dec 21, 2017. It support place order and receive streaming execution report. I am on the FIX test client. 
3. complete place order part of Web Interface
4. complete Marked Data Engine
5. move some util to standalone project, e.g. FIX test tool, sys statistics collection etc. These can be shared to many other projects. (BTW - refer jitpack to share by github as repo / https://stackoverflow.com/questions/32654448/using-personal-library-hosted-on-github-as-gradle-dependency)

# How to use
after clone, build a fat jar with gradle
```
gradle shadowJar
```

Then start it
```
java -jar the_generated_jar_file

OR specific the queue type(-q BlockingQueue-default), buffer size(-b 65536 by default) and disruptor strategy(-s SleepingWaitStrategy default), and gc
jarfile=BaoyingOrderBookFat-2017-12-24_101139.396-all.jar
java -XX:+UseParNewGC -XX:+UseConcMarkSweepGC -jar ${jarfile}  -q BlockingQueue
java -XX:+UseParNewGC -XX:+UseConcMarkSweepGC -jar ${jarfile}  -q Disruptor -s SleepingWaitStrategy
java -XX:+UseParNewGC -XX:+UseConcMarkSweepGC -jar ${jarfile}  -q Disruptor -s YieldingWaitStrategy
java -XX:+UseParNewGC -XX:+UseConcMarkSweepGC -jar ${jarfile}  -q Disruptor -s BusySpinWaitStrategy

another example to tell more gc parameters
java -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -XX:+PrintGCDateStamps -XX:+PrintGC -XX:+PrintGCApplicationStoppedTime -XX:+PrintGCDateStamps -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -Xloggc:log/GC.txt -jar the_generated_jar_file

```

Populate OrderBook
```
jarfile=BaoyingOrderBookFat-2017-12-24_101139.396-all.jar

java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Bid -qty 50000000 -ordType Limit -px 112 -d 5
java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Bid -qty 50000000 -ordType Limit -px 113 -d 5
java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Bid -qty 50000000 -ordType Limit -px 114 -d 5
java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Bid -qty 50000000 -ordType Limit -px 115 -d 5
java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Bid -qty 50000000 -ordType Limit -px 116 -d 5
 

java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Offer -qty 50000000 -ordType Limit -px 122 -d 5
java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Offer -qty 50000000 -ordType Limit -px 123 -d 5
java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Offer -qty 50000000 -ordType Limit -px 124 -d 5
java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Offer -qty 50000000 -ordType Limit -px 125 -d 5
java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Offer -qty 50000000 -ordType Limit -px 126 -d 5
```

Send massive orders as background
```
e.g. -d 600 seconds , 10 clients, 1000 orders per minute to Buy
java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 10 -ratePerMinute 1000 -client_prefix BACKGROUD_FIX_bid  -symbol USDJPY -side Bid   -qty 5 -ordType Market -d 600

e.g. -d 600 seconds , 10 clients, 1000 orders per minute to Sell
java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 10 -ratePerMinute 1000 -client_prefix BACKGROUD_FIX_offer -symbol USDJPY -side Offer -qty 5 -ordType Market -d 600
```

Send those deals for latency test
```
java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 1 -client_prefix 'LTC$$_FIX'  -symbol USDJPY -side Bid   -qty 5 -ordType Market -d 600
java -cp ${jarfile} baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 1 -client_prefix 'LTC$$_FIX'  -symbol USDJPY -side Offer -qty 5 -ordType Market -d 600
```

Check the order book(empty if you don't place order), and place order(not yet supported)
http://localhost:8080/main.html


Check latency test summary (empty if you don't place order)
http://localhost:8080/test_summary.html


Load JMeter to send test deal, and check above links
see the JMeter file - OrderBook\src\test\resources\jmeter\OrderBook.jmx
