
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

# tuning from below aspects

## understand the physical and your app

## Disk IO
- Avoid any disk IO on critical path
- Use HDD
- Log level info
- Log buffer size increasing . It will reduce kernel / user switch.
- avoid string concat while debugging 
- avoid toString on debug
- 

## Network IO


## CPU
- busy spin , or block wait
- 

## Less GC and/or fast GC
- Know your app feature. How many long live objects, and how long.
- know basic : minor GC / major GC
- (par new + CMS ) or G1

* Applications stop because of biased locking 
- disable it if many such stops

* Application stop because of safepoint

