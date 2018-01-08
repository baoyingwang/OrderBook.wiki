
https://github.com/baoyingwang/OrderBook/wiki/Ultra-low-latency-tuning-summary

# before tuning, setup below

## Print GC
Why
How
Monitor the GC behavior and understand it

## Easy measure related performance data
Why: know your app and easy verify diff options


* Big picture - less layers( thread model)
How: less layers
Less transforming , eg all bytes

## Understand the physical and your app

* how many cpu and hz?
* how many memory?
* HDD?
* your application thread model, and the layers of critical path
* how many calculation/memory will be used in your app. Convert to max possible performance considering cpu and memory limit.

# tuning from below aspects

## Disk IO

- Avoid any disk IO on critical path
- Use HDD
- Log level info
- Log buffer size increasing . It will reduce kernel / user switch.
- avoid string concat while debugging 
- avoid toString on debug 

## Network IO


## CPU

- busy spin , or block wait


## Less GC and/or fast GC
- Know your app feature. How many long live objects, and how long.
- know basic : minor GC / major GC
- (par new + CMS ) or G1

* Applications stop because of biased locking 
- disable it if many such stops

* Application stop because of safepoint

# tools at hand

## performance

* Disruptor
* ChronicleQ
* Netty

##  setup application
* Spring boot
* Angular for browser side

##  graph
* C3 for web graph
* python matlibplot/seasorn/etc

##  statistics 
* python pandas

## sys monitor 

* linux vmstat
vmstat -5 -t
-5 : interval 5 seconds
-t : print time 
* windows - performance monitor (define your own collector, and write to csv file)

## jvm monitor
* collect the status by Java JMX MBean - refer baoying.orderbook.app.SysPerfDataCollectionEngine

## jvm analyze
* MAT for heap analyze
* jvisualvm for cpu usage, memory allocation of each thread, etc





