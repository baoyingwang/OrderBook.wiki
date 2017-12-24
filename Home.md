# Introduction
It is an OrderBook(Matching Engine). 
* It support LIMIT and MARKET order.
* The thread model and data structure definition is clear
* It can be easily extended to any instrument
* It can be easily extended with all interface, e.g. FIX. It already provides a Spring Boot Web/Restful GUI.

# Architecture
![architecture_20171221.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/architecture_20171221.png)

Why not also use Disruptor on the output Q?
- is it required so fast for the output Q, since order has already executed?
- guava async event bus is rather easy to use. The code is clean.


# Current Performance - Dec 18, 2017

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
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Bid -qty 50000000 -ordType Limit -px 112 -d 5
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Bid -qty 50000000 -ordType Limit -px 113 -d 5
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Bid -qty 50000000 -ordType Limit -px 114 -d 5
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Bid -qty 50000000 -ordType Limit -px 115 -d 5
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Bid -qty 50000000 -ordType Limit -px 116 -d 5
 

java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Offer -qty 50000000 -ordType Limit -px 122 -d 5
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Offer -qty 50000000 -ordType Limit -px 123 -d 5
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Offer -qty 50000000 -ordType Limit -px 124 -d 5
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Offer -qty 50000000 -ordType Limit -px 125 -d 5
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 10 -client_prefix BACKGROUD_FIX_prepare -symbol USDJPY -side Offer -qty 50000000 -ordType Limit -px 126 -d 5

```

Send massive orders as background
```
e.g. -d 600 seconds , 10 clients, 1000 orders per minute to Buy
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 10 -ratePerMinute 1000 -client_prefix BACKGROUD_FIX_bid  -symbol USDJPY -side Bid   -qty 5 -ordType Market -d 600

e.g. -d 600 seconds , 10 clients, 1000 orders per minute to Sell
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 10 -ratePerMinute 1000 -client_prefix BACKGROUD_FIX_offer -symbol USDJPY -side Offer -qty 5 -ordType Market -d 600
```

Send those deals for latency test
```
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 1 -client_prefix 'LTC$$_FIX'  -symbol USDJPY -side Bid   -qty 5 -ordType Market -d 600
java -cp BaoyingOrderBookFat-2017-12-23_140746.949-all.jar baoying.orderbook.testtool.FirstQFJClientBatch -clientNum 1 -ratePerMinute 1 -client_prefix 'LTC$$_FIX'  -symbol USDJPY -side Offer -qty 5 -ordType Market -d 600
```

Check the order book(empty if you don't place order), and place order(not yet supported)
http://localhost:8080/main.html


Check latency test summary (empty if you don't place order)
http://localhost:8080/test_summary.html


Load JMeter to send test deal, and check above links
see the JMeter file - OrderBook\src\test\resources\jmeter\OrderBook.jmx
