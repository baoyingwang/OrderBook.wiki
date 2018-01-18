# Introduction

We have got a benchmark in v1.0 on FIX interface.

|v1.0 - Disruptor BusySpin/5000 per second|e2e_match_ms|
|--|--|
|count|570|
|mean|2.622309851|
|std|2.577818449|
|min|0.833247|
|25%|1.65272725|
|50%|2.2278865|
|75%|2.816447|
|90%|3.6382798|
|95%|4.56912775|
|99%|12.11048814|
|max|35.210053|

* See https://github.com/baoyingwang/OrderBook/wiki/Track-Performance-Tuning-for-v1.0 for the detail data.
* See https://github.com/baoyingwang/OrderBook/wiki/ for the architecture diagram.
* the above number is FIX PersistMessages=N. Max 4000 order per second for FIX with PersistMessages=Y. It can reach 5000 and higher(how high?) with PersistMessages=N. PersistMessages=Y means it will save the outgoing message to session file before sending out. That is helpful if there is network disconnection to avoid message loss. This single flag is NOT enough. More detail from application level should be considered to guarantee message delivery.

Next, I hope to improve the e2e(end to end) performance, since that is the speed the client can feel.

# Architecture

![ME_1.1_architecture_20180118.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.1/ME_1.1_architecture_20180118.png)

# Progress

## Why vert.x is used for the TCP?
1. it is simple. The document is also clean http://vertx.io/docs/vertx-core/java/
2. the performance is good. It is about 51 us with 1024 bytes + delimiter. See : https://github.com/baoyingwang/LibrariesEvaluation/wiki/TCP-Latency-of-Netty-and-Vert.x-TCP
Comparing the current 1000+ us latency, 51 us is good enough currently.
3. to make dev quick, I re-use FIX format. Because the performance of FIX message marshal/unmarshal is also ok. Marshal(obj->string): 1.6us, unmarshal(string->obj):2.3us. See : https://github.com/baoyingwang/QuickFixJTutorial/wiki/QFJ-performance
Comparing the current 1000+ us latency, 1~2 us is good enough currently.

## 20180118 - max throughput vertx TCP performance is about 45k(both matching engine and test tools on same laptop)
- 40k is ok
- 50k also looks good. But you should NOT run any other programs who occupy too many cpu.
- env : win7 64bit / java 8 / intel i7 6600 2.6GHz

The bottleneck is cpu. My CPU is almost 100% 
- engine : 50~60%
- background clients java bid side(25k/sec)  : 20%
- background clients java offer side(25k/sec): 20%

round latency (us:10^-6, client ---order--> matching engine ---ER--->client)

||TCP_bg1000pS|TCP_bg20000pS|TCP_bg40000pS|TCP_bg50000pS|TCP_bg5000pS|TCP_bg50pS|
|--|--|--|--|--|--|--|
|count|571.0|571.0|571.0|571.0|570.0|571.0|
|mean|1527.1525376532397|809.3928126094571|5422.456784588441|10457.11567250438|690.5259456140351|2047.5964203152362|
|std|2429.7838058394946|587.545069529295|10752.409480567005|13963.586487267368|379.4459778816309|3172.2943065237023|
|min|382.131|373.016|461.621|632.268|335.095|408.02|
|25%|701.365|516.498|1191.2445|3141.466|531.90325|907.7455|
|50%|946.943|629.715|2150.586|6282.933|616.2239999999999|1578.117|
|75%|1391.0615|839.742|4858.6895|12417.6435|721.1465|2155.69|
|90%|2411.296|1295.894|12885.281|22349.243|929.3317000000004|2909.744|
|95%|4167.7165|1781.0335|19960.5545|31412.659|1153.6152499999998|4439.3655|
|99%|11936.041399999993|3253.225599999989|45611.810499999774|72929.53279999981|1859.3086499999977|16179.126099999932|
|max|29002.64|6460.872|150517.646|170424.965|6102.076|51481.691|

## 20180116 - first drop of v1.1 - replace FIX with VertX TCP(replace inputQ with VertX even loop); New ER is skipped on match.

* note: FIX interface is still supported, and the testtool for FIX is upgraded with round pattern(not sending next order until recving previous ER), too.
* note: the test tool will NOT send next order, until receive the match ER. This will help for performance data, since it will avoid stuffing all data to TCP buffers.
* note: Please make sure the testtool is fast enough to consume the received message from matching engine. Otherwise, all data will be Queued in TCP buffer.









