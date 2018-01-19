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

## 20180118 - max throughput vertx TCP performance is about 60k(both matching engine and test tools on same laptop)
- env : win7 64bit / java 8 / intel i7 6600 2.6GHz
The bottleneck is cpu. My CPU is almost 100% 
- engine : 60+%
- background clients java bid side(25k/sec)  : 20%
- background clients java offer side(25k/sec): 20%

round latency (us:10^-6, client ---order--> matching engine ---ER--->client)

|us|TCP_bg50pS_lt60pS|TCP_bg500pS_lt60pS|TCP_bg1000pS_lt60pS|TCP_bg5000pS_lt60pS|TCP_bg10000pS_lt60pS|TCP_bg20000pS_lt60pS|TCP_bg40000pS_lt60pS|TCP_bg50000pS_lt60pS|TCP_bg60000pS_lt60pS|
|--|--|--|--|--|--|--|--|--|--|
|count|570|570|570|571|570|570|570|570|571|
|mean|3042|2361|1953|2008|1468|1693|1211|1832|1570|
|std|3599|1695|1177|1117|942|1213|518|783|951|
|min|339|430|516|470|358|539|515|580|523|
|25%|2254|1519|1347|1501|796|1108|941|1350|1193|
|50%|2654|2002|1762|1829|1390|1389|1122|1643|1401|
|75%|3116|2740|2259|2278|1799|1779|1349|2160|1715|
|90%|4011|3837|2788|2916|2345|2673|1632|2665|2193|
|95%|4938|4698|3365|3508|2956|3435|1808|3169|2487|
|99%|10329|7827|6242|5940|4642|6823|2883|4248|3728|
|max|65555|19344|15374|15873|10744|14240|8288|10337|15600|

Diagram of performance summary of 60,000 order per second.
![TCP_bg60000pS_lt60pM_600sec_20180118_234942_latency_overall.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/attachments/ME_1.1/images/TCP_bg60000pS_lt60pM_600sec_20180118_234942_latency_overall.png)

## 20180116 - first drop of v1.1 - replace FIX with VertX TCP(replace inputQ with VertX even loop); New ER is skipped on match.

* note: FIX interface is still supported, and the testtool for FIX is upgraded with round pattern(not sending next order until recving previous ER), too.
* note: the test tool will NOT send next order, until receive the match ER. This will help for performance data, since it will avoid stuffing all data to TCP buffers.
* note: Please make sure the testtool is fast enough to consume the received message from matching engine. Otherwise, all data will be Queued in TCP buffer.









