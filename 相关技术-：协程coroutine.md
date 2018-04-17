# 介绍

协程 ： 不是新概念 , 1958年 Donald Knuth, Melvin Conway 就引入了这个概念, 见： https://en.wikipedia.org/wiki/Coroutine
本撮合引擎暂时还没有使用协程，不过可以考虑是否需要引入/哪些好处。

我们可以简要的把它理解为：有状态的方法。
* 一般方法subroutine只有输入/输入(返回值). 
* coroutine可以执行到中间停下，由调用者决定是否resume。这就厉害了，因为我们可以方便的进行状态/变量共享，而不用考虑数据脏了（因为都在同一个线程)。

这页有很多比较好的讨论https://www.zhihu.com/question/20511233（协程的好处有哪些？）
* 如 ： Jakit 的关于吃蛋糕，接电话的例子
* 如： 朱安 基于Ruby给出的游戏代码例子

# 如何引入撮合引擎

目前本project中的撮合引擎只是内存操作，使用协程也是很方便的。可以是代码更加好理解。

下面是现在引入协程的理解
例子1 - 使用协程接收订单/order请求
* 协程 1 - match： match orderbook中所有可trade的交易，产生ER，然后yeild.
* 调用者(caller) ： 通过网络接收order，放到orderbook里，然后让match resume， 获取ER

例子2 - 使用两个不同的协程接受订单/order请求，与行情数据请求
* 协程 1 - match ： 如上面例子
* 协程 2 - order book snapshot : yeild, 计算orderbook snapshot, 并作为可使用的值， 继续yeild
* caller 1： 通过网络接收order，放到orderbook里，然后让match resume
* caller 2： 通过网络接收snapshot request, 让协程2 resume, 并返回snapshot

这代码简直非常简单/容易理解。当前撮合引擎使用了vertx的单线程避免了锁等操作，但是和协程的代码比起来，协程的代码更加符合对请求处理这个动态过程的解释。

注意: caller 1 和 caller 2在同一个线程中.例如，使用vertx的话，是同一个verticle(则同样的evenloop/context)

注意：对于一些语言（如lua? , javascript），没有这个问题，因为它只有一个线程。

注意： html5 introduces web worker to javascript, to enable multi thread in javascript.



* 问题： 这coroutine的状态保存在哪里了？

# Java Coroutine

Java 目前自身并没有内置支持协程。有些第三方的lib支持协程，通过运行时或者编译时修改字节码来实现。

Scala支持coroutine http://storm-enroute.com/coroutines/docs/0.6/101/
其文档写的很不错。
