# 介绍
今天(20180408)对Web接口做了一次性能测试，并试图进行调优。这里记录一些有用的总结，以及这个过程的细节数据。

# 测试方法
客户端：通过jmeter测试脚本模拟
服务器端：直接通过Intellij启动MatchingEngine v1.1（为什么不build一个release package，再启动？因为懒...)

# 基本流程：
启动服务器端之后，测试脚本将
1. 发送一些大额交易充实order book 
2. 按照期望的系统压力发送订单(全部与orderbook中的订单成交) . 买方，卖方个占一半流量
3. 使用jmeter的summary report实时查看throughput, 并且http://localhost:8080/statistics.html也支持查看撮合服务器内部处理的order/execution/marketdata速率

# 测试环境的关键数据

1. 客户连接数量（设置与jmeter脚本中)
设定为40个。
关键问题：有没有必要测试更多的客户数量，如200个，400个？
* 从需求的角度，没有
* 从研究的角度，可以做，而且做了，结果不好(400个客户，3000ord/s，错误率10%）。

为什么说从需求的角度没有？
因为从架构上看，撮合服务器的前端为1. web服务器（web客户) 2. API Gateway(API客户). 每个前端与撮合服务器保持1个链接。所以web 服务器与 API Gateway的数量一般来说不会太多，我希望前期web服务器在20台以内（好吧，都是意淫的，没有任何公司部署这个系统呢）， API Gateway在初期2台。

2. tomcat线程数(设置与springboot中）
默认200(https://stackoverflow.com/questions/25399400/maximum-client-request-thread-pool-size-in-spring)
但是可以通过server.tomcat.max-threads设置(create a new file application.properties, set server.tomcat.max-threads=5 or other value you expect)

如果我们的业务线程直接基于tomcat的线程中运行，而且很慢，那么这个线程数大一些比较好。
但是对于当前(v1.1)的撮合程序来说，速度极快(纳秒级), 其实多个线程并没有帮助。反而可能因为线程上下文切换而引起性能损失(暂时没有证据哦)

