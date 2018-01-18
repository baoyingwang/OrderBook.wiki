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

|us|TCP_bg1000pS|TCP_bg5000pS|TCP_bg10000pS|TCP_bg20000pS|TCP_bg30000pS|TCP_bg40000pS|TCP_bg50000pS|
|--|--|--|--|--|--|--|--|
|count|571|572|570|571|571|570|570|
|mean|1779|789|713|702|890|1818|4544|
|std|5978|1709|931|494|855|1271|7047|
|min|355|336|348|387|379|541|499|
|25%|604|516|479|502|567|1013|1137|
|50%|725|588|551|587|709|1393|1819|
|75%|1010|706|674|731|911|2186|4690|
|90%|1729|931|902|989|1288|3397|10482|
|95%|3826|1155|1237|1242|1810|4242|17975|
|99%|27382|3356|3368|2430|4127|6911|41278|
|max|105048|31054|14036|7772|14227|9575|46847|


## 20180116 - first drop of v1.1 - replace FIX with VertX TCP(replace inputQ with VertX even loop); New ER is skipped on match.

* note: FIX interface is still supported, and the testtool for FIX is upgraded with round pattern(not sending next order until recving previous ER), too.
* note: the test tool will NOT send next order, until receive the match ER. This will help for performance data, since it will avoid stuffing all data to TCP buffers.
* note: Please make sure the testtool is fast enough to consume the received message from matching engine. Otherwise, all data will be Queued in TCP buffer.









