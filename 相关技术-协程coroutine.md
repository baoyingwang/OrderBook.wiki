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

1个简单例子 ： accept order and match
*     协程 1 - match： match orderbook中所有可trade的交易，产生ER，然后yeild.
*     caller ： 通过网络接收order，放到orderbook里，然后让match resume， 获取ER
* 简单例子2 ：
*     协程 1 - match ： 如上面例子
*     协程 2 - order book snapshot : yeild, 计算orderbook snapshot, 并作为可使用的值， 继续yeild
*     caller 1： 通过网络接收order，放到orderbook里，然后让match resume
*     caller 2： 通过网络接收snapshot request, 让协程2 resume, 并返回snapshot

问题： caller1 和 caller2能不能在不同的两个线程中？ 为什么？ 注意：对于一些语言（如lua? , javascript），没有这个问题，因为它只有一个线程。

注意： html5 introduces web worker to javascript, to enable multi thread in javascript.

这代码简直简单至极。即使使用vertx的单线程也没有上面代码简单清晰, 因为vertx还好考虑把多线程的限制虽然它claim单线程。

* 问题： 这coroutine的状态保存在哪里了？


