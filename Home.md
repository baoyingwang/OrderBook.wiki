It is an OrderBook(Matching Engine). 
* It support LIMIT and MARKET order.
* The thread model and data structure definition is clear
* It can be easily extended to any instrument
* It can be easily extended with all interface, e.g. FIX. It already provides a Spring Boot Web/Restful GUI.

![architecture.png](https://raw.githubusercontent.com/wiki/baoyingwang/OrderBook/images/architecture.png)


Next:
1. performance benchmark. The Spring wrapper has include some logic about it.
2. a better GUI
3. a better wiki
4. refactor the code for easy reading.
5. integrate with my QFJTutorial