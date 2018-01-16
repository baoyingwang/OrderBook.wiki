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

Next, I hope to improve the e2e(end to end) performance, since that is the speed the client can feel.

# Progress

## 20180116 - first drop of v1.1 - replace FIX with VertX TCP(replace inputQ with VertX even loop); New ER is skipped on match.

note: FIX interface is also supported.
note: the test tool will note send next order, until receive the match ER. This will help for performance data, since it will avoid stuffing all data to TCP buffers.






