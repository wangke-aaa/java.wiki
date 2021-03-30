

# 计算机基础

## OSI模型/TCP/IP四层结构/及关系
![在这里插入图片描述](https://img-blog.csdnimg.cn/20210330184524365.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L20wXzQ1NzAzNTMy,size_16,color_FFFFFF,t_70)


## 三次握手四次挥手

**【问题1】为什么连接的时候是三次握手，关闭的时候却是四次握手？**

```
答：因为当Server端收到Client端的SYN连接请求报文后，可以直接发送SYN+ACK报文。其中ACK报文是用来应答的，SYN报文是用来同步的。但是关闭连接时，当Server端收到FIN报文时，很可能并不会立即关闭SOCKET，所以只能先回复一个ACK报文，告诉Client端，"你发的FIN报文我收到了"。只有等到我Server端所有的报文都发送完了，我才能发送FIN报文，因此不能一起发送。故需要四步握手。
```

**【问题2】为什么TIME_WAIT状态需要经过2MSL(最大报文段生存时间)才能返回到CLOSE状态？**

```
答：虽然按道理，四个报文都发送完毕，我们可以直接进入CLOSE状态了，但是我们必须假象网络是不可靠的，有可以最后一个ACK丢失。所以TIME_WAIT状态就是用来重发可能丢失的ACK报文。在Client发送出最后的ACK回复，但该ACK可能丢失。Server如果没有收到ACK，将不断重复发送FIN片段。所以Client不能立即关闭，它必须确认Server接收到了该ACK。Client会在发送出ACK之后进入到TIME_WAIT状态。Client会设置一个计时器，等待2MSL的时间。如果在该时间内再次收到FIN，那么Client会重发ACK并再次等待2MSL。所谓的2MSL是两倍的MSL(Maximum Segment Lifetime)。MSL指一个片段在网络中最大的存活时间，2MSL就是一个发送和一个回复所需的最大时间。如果直到2MSL，Client都没有再次收到FIN，那么Client推断ACK已经被成功接收，则结束TCP连接。
```

**【问题3】为什么不能用两次握手进行连接？**

```
答：3次握手完成两个重要的功能，既要双方做好发送数据的准备工作(双方都知道彼此已准备好)，也要允许双方就初始序列号进行协商，这个序列号在握手过程中被发送和确认。

   现在把三次握手改成仅需要两次握手，死锁是可能发生的。作为例子，考虑计算机S和C之间的通信，假定C给S发送一个连接请求分组，S收到了这个分组，并发 送了确认应答分组。按照两次握手的协定，S认为连接已经成功地建立了，可以开始发送数据分组。可是，C在S的应答分组在传输中被丢失的情况下，将不知道S 是否已准备好，不知道S建立什么样的序列号，C甚至怀疑S是否收到自己的连接请求分组。在这种情况下，C认为连接还未建立成功，将忽略S发来的任何数据分 组，只等待连接确认应答分组。而S在发出的分组超时后，重复发送同样的分组。这样就形成了死锁。
```

**【问题4】如果已经建立了连接，但是客户端突然出现故障了怎么办？**

```
TCP还设有一个保活计时器，显然，客户端如果出现故障，服务器不能一直等下去，白白浪费资源。服务器每收到一次客户端的请求后都会重新复位这个计时器，时间通常是设置为2小时，若两小时还没有收到客户端的任何数据，服务器就会发送一个探测报文段，以后每隔75秒钟发送一次。若一连发送10个探测报文仍然没反应，服务器就认为客户端出了故障，接着就关闭连接。
```

## Tcp和Udp的区别

**1、连接方面区别**

```
TCP面向du连接（如打电话要先拨zhi号建立连接）。

UDP是无连接的，即zhuan发送数据之前不需要建立连接。
```

**2、安全方面的区别**

```
TCP提供可靠的服务，通过TCP连接传送的数据，无差错，不丢失，不重复，且按序到达。

UDP尽最大努力交付，即不保证可靠交付。
```

**3、传输效率的区别**

```
TCP传输效率相对较低。

UDP传输效率高，适用于对高速传输和实时性有较高的通信或广播通信。
```

**4、连接对象数量的区别**

```
TCP连接只能是点到点、一对一的。

UDP支持一对一，一对多，多对一和多对多的交互通信。
```

## TCP如何保证可靠传输

```
在连接的时候，三次握手；

在断开连接的时候，进行四次挥手；

在数据传输过程中会进行**数据校验**，大数据，（大于1500）（ MTU ，Maximum Transmission Unit 的缩写,即最大传输单元,它的单位是字节。 一般是 1500 ）的会进行**分片**处理， tcp会按MTU合理分片，接收方会缓存未按序到达的数据，重新排序后再交给应用层。 
```

【滑动窗口机制】

**流量控制：** 
`当接收方来不及处理发送方的数据（缩小窗口），能提示发送方降低发送的速率，防止包丢失。**拥塞控制：**当网络拥塞时，减少数据的发送。`



## Tcp的滑动窗口

**操作：**

```
滑动窗口是控制接收以及同步数据范围的，通知发送端目前接收的数据范围，用于流量控制，接收端使用。

拥塞窗口是控制发送速率的，避免发的过多，发送端使用。

因为tcp是全双工，所以两边都有滑动窗口。 
```




**为什么要使用滑动窗口？**

```
  因为发送端希望在收到确认前，继续发送其它报文段。比如说在收到0号报文的确认前还发出了1-3号的报文，这样提高了信道的利用率。但可以想想，0-4发出去后可能要重传，所以需要一个缓冲区维护这些报文，所以就有了窗口。 
```


```
　“接收窗口”大小取决于应用（比如说tomcat：8080端口的监听进程）、系统、硬件的限制。

　　当收到窗口左边的数据，则丢弃，因为这部分已经交付给主机；

　　当收到窗口右边的数据，则丢弃，因为还没轮到它；

　　当收到已收到的窗口中的数据，丢弃；

　　当收到未收到的窗口中的数据，缓存在窗口中。

```

**什么时候发确认**：这是一个复杂的策略。我们这里先简单地认为每收到一个报文就发一个确认。

**怎么确认（累计确认）**：　累计确认的好处：情况1中ack=31比描述收到32和33简单；坏处：可能要重传已经接收的数据。

**发送方收到确认时怎么处理**：【四种情形，看上面】

 **什么时候重传**：因为每个报文都有超时计数器，超时才重传。超时重传时间的选择也是一个策略。 

## 是否会耗尽服务端端口号

```
在做性能测试的时候，百万并发的长连接是否会耗尽反向代理的端口号呢？答案：不会。

解决方法如下：
多个后端配成upstream，反向代理的端口会被复用，没有问题。
如果后端是一对一的，源目的端口相同，那就没必要用反向代理了。
如果是需要一个类似的中转过滤的部件，那么你需要自己设计一个部件。
```

```
1.与一个服务端进行长连接是否会消耗服务端的端口号？
2.与多个服务端进行长连接是否会消耗客户端的端口号？

答案：
1.完全不消耗；
2.可以不消耗：

TCP的连接的“主键”是(源IP,目的IP,源端口,目的端口)
也就是说,只要源IP、目的IP、源端口、目的端口四个因素只要有一个不同就可以标识不同的TCP连接。

对于问题1，大家都很常见，没有什么异议。因为客户端主动与服务端进行连接，服务端的端口是复用的，我们从来没有为服务端的端口数担心过。
对于问题2，大家不一定常见。比如说nginx作为反向代理进行长连接，这时，是否会消耗代理服务器的端口号？那肯定是消耗的。
```



## http和get/post

**get和post的区别：**

- ```
  - get用于查询，post用于添加信息
  - get的url暴露在地址栏中，封装在请求头中；post的url放在请求体中；
  - get的url长度有限制，post没有
  ```

  



**http请求：**

```
请求头（客户端信息）
请求行（请求方法|URL|协议版本）
请求空行（回车，告诉他没有请求头了）
请求体（请求正文）
```

**http响应:** 

```
状态码，响应头（服务端信息），响应体
```



- **URL和URI的区别是什么？**

  ```
   URL是URI的子集，所有的URL都是URI，但不是每个URI都是URL，还有可能是URN。 
  ```

  

**http状态码：**

```
面试可能会问一些不常见的，比如301，403，504。但是看第一个数就行，差不多就是那个意思。
```


## http和https

**1.区别：**

- ```
  - http是超文本传输协议，信息是明文传输。 HTTPS协议是由SSL+HTTP协议构建的可进行加密传输、身份认证的网络协议，要比http协议安全。 
  
  - http和https使用的是完全不同的连接方式，用的端口也不一样，前者是80，后者是443。
  ```

**2.https工作原理：**

```
1.首先服务端给客户端传输证书,这个证书就是公钥,包含了很多的信息,比如办理机构,过期时间

2.客户端进行证书的解析,比如说验证办法机构,过期时间,如果发现没有任何问题,就生成一个随机值(私钥),然后用证书对这个私钥进行加密,并发送给服务端

3.服务端使用私钥将这个信息进行解密,得到客户端的私钥,然后客户端和服务端就可以通过这个私钥进行通信了

```





```
HTTP 协议设计的初衷本身就是请求/响应模式，这是规范决定的。
不过在技术上是可以利用下层的 TCP 来进行全双工通信的。

```




# java基础

- Comparator和Comparable
- Hashmap和Hashtable，concurrentHashMap
- String，StringBuilder，StringBuffer
- final，finally，finalize
- 接口和抽象类区别
-  泛型的底层原理
-  如何定义一个注解，注解原理
 - 反射及应用场景

# jvm

## 类加载机制



![](https://img-blog.csdnimg.cn/20210330185517830.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L20wXzQ1NzAzNTMy,size_16,color_FFFFFF,t_70)




**双亲委派机制：先找父亲加载，父亲没有再找儿子加载。**



**打破机制：tomcat**




![在这里插入图片描述](https://img-blog.csdnimg.cn/20210330185608243.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L20wXzQ1NzAzNTMy,size_16,color_FFFFFF,t_70)
![在这里插入图片描述](https://img-blog.csdnimg.cn/20210330185640758.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L20wXzQ1NzAzNTMy,size_16,color_FFFFFF,t_70)


## 内存分配与回收

**1.什么情况进入老年代？**

- 大对象直接进入（为了避免大对象非陪内存时复制操作降低效率）
- 长期存活的对象（对象头中有年龄的）默认15以后放
- 对象动态年龄判断

```
Minor gc后如果存活的对象放不下，会部分移入老年代，部分补移

老年代空间分配担保机制。（每次Minor gc之前，都会吸纳计算老年剩余空间，如果不够，看平均）



```

```
【Eden与Survivor默认8:1:1】

```

**2.如何判断可以回收？**

【java中的System和Runtime类都提供了“通知”程序进行垃圾回收。system.gc()/Runtime.getInstance().gc()】,但是何时进行回收马还是jvm自己决定的。

- 引用计数法（目前主流的jvm没有采用，使用在RMI（远程调用，回收一些跨虚拟机的对象））

- 可达性分析（四种引用）

  垃圾回收器会使用一张有向图去记录和管理堆内存中的所有对象，那些是可达的，那些是不可达的。

  ```
  强引用：不会回收
  软引用：内存不够回收
  弱引用：直接回收
  虚引用：直接回收
  
  ```

  最后使用finialize方法，有复活机会

  **3.如何判断一个类是无用的类？**

  - 堆中不存在该类的任何实例
  - 加载该类的classLoader已经被回收
  - 他的.class对象没有被任何地方引用，而且无法通过反射去创建

  

  **4.垃圾回收算法？**

  - 标记清除(效率高，但是产生大量不连续碎片)
  - 复制
  - 标记整理-清除
  - 分代收集算法（当前虚拟机采用）

  **5.垃圾回收器设计算法？**（CMS重要）

  1.**Serial**：单线程（STW）没有线程交互的开销，简单高效。新生代采用复制算法，老年代采用标记-整理算法。用途：作为CMS的后备方案。

  2.**ParNew:**Serial的多线程版本。新生代采用复制算法，老年代采用标记-整理算法。用途：是运行在多Server模式下的虚拟机的首要选择，配合CMS使用。

  3.**Parallel** ：和ParNew差不多，只是他更加关注吞吐量。（为了高效利用cpu）。吞吐量：cpu用于运行代码的时间和cpu运行总时间的比值

  **4.CMS：**

  - **以获取停顿时间最短为目标。**

  - **标记清除算法。**

  - **整体过程：**

    ```
    1.初始标记（暂停其他所有线程，记录GCRoot对象，速度很快）
    2.并发标记（用户和GC线程是同时开启的，使用有向图去记录可达对象）
    3.重新标记（修改并发期间标记变动的一部分对象）
    4.并发清理（对未标记部分进行清理）
    
    ```

    

  - **优点：并发收集，低停顿**

  - **存在问题：**1.**浮动垃圾**(在并发清理阶段又产生垃圾)要在下一次GC才能收集；如果在并发过程中**再次产生了一次fullGc**,那么就是用Serial去STW处理。

  - 相关参数：并发的GC线程数，多少次FullGc后压缩一次，设定回收阈值，在启动CMS之前进行一次MinorGc

    

  5.**G1：**主要针对大容量内存的机器。G1将java堆划分成多个大小相等的独立区域（最多2048个），所以使用G1哪个代的对象都可以及进行回收。他的运作过程和CMS相似（初始标记——并发标记——最终标记——**筛选回收（首先堆各个区域的回收价值和成本进行排序，根据用户所期望的GC停顿时间（jvm惨参数中指定）来指定回收计划）回收使用的是复制算法**）

  

  



## 内存泄漏

- **什么是内存泄漏？**

```
当一个对象不再需要使用，应该被回收的时候，另一个对象持有他的引用，导致不能被回收，而停留在内存中，就产生了内存泄漏。
```

- **那些场景容易产生内存泄漏？**：

```
1.单例对象的静态特性，他的生命周期和应用一样长
2.非静态内部类总创建静态实例，他会持有外部类的引用（解决：把静态的独立出来）；
3.集合容器（结合中存放的对象，引用不能及时清理，所以最后要使用clear释放掉）；
4.资源未关闭；
5.Handler（独立出来）；
```

- **如何避免内存泄漏？**

```
保持对象生命周期的敏感性，特别注意单例，静态对象，全局性集合等的生命周期。不再使用的对象应该赋值未null。
```

- **内存泄漏会产生什么后果？**  

```
jvm内存溢出,OOM（Out of Memory Error)，从而导致程序crash。
```

- **如何定位内存泄漏的位置？**：Jprofile工具

## 永久代和元空间的区别
[永久代和元空间的区别](https://zhuanlan.zhihu.com/p/152504073)
# JMM
-  什么是JMM模型？
- voliate
- syn和Lock区别
- 锁升级

# SSM

## springmvc执行流程

## IOC

 ![preview](https://img-blog.csdnimg.cn/img_convert/5e9556006f1f81a2b328e20bf8851c50.png) 





## 循环依赖
**解决:三级缓存**

1. A `doCreateBean()`初始化，由于还未创建，从一级缓存查不到，此时只是一个半成品（**提前暴露的对象**），放入三级缓存`singletonFactories`;
2. A发现自己需要B对象，但是三级缓存中未发现B，创建B的半成品，放入`singletonFactories`;
3. B发现自己需要A对象，从一级缓存`singletonObjects`和二级缓存`earlySingletonObjects`中未发现A，但是在三级缓存`singletonFactories`中发现A，将A放入二级缓存`earlySingletonObjects`，同时从三级缓存删除；
4. 将A注入到对象B中；
5. B完成属性填充，执行初始化方法，将自己放入第一级缓存中（此时B是一个完整的对象）；
6. A得到对象B，将B注入到A中；
7. A完成属性填充，初始化，并放入到一级缓存中。

在创建过程中，都是从三级缓存(对象工程创建不完整对象)，将提前暴露的对象放入到二级缓存，从二级缓存拿到后，完成初始化，放入一级缓存。

```
protected Object getSingleton(String beanName, boolean allowEarlyReference) {
        Object singletonObject = this.singletonObjects.get(beanName);
        if (singletonObject == null && this.isSingletonCurrentlyInCreation(beanName)) {
            synchronized(this.singletonObjects) {
                singletonObject = this.earlySingletonObjects.get(beanName);
                if (singletonObject == null && allowEarlyReference) {
                    ObjectFactory<?> singletonFactory = (ObjectFactory)this.singletonFactories.get(beanName);
                    if (singletonFactory != null) {
                        singletonObject = singletonFactory.getObject();
                        this.earlySingletonObjects.put(beanName, singletonObject);
                        this.singletonFactories.remove(beanName);
                    }
                }
            }
        }

        return singletonObject != NULL_OBJECT ? singletonObject : null;
    }
    

```

**对于Spring循环依赖的情况总结如下：**

1. 不能解决的情况： 1. 构造器注入循环依赖 2. `prototype` field属性注入循环依赖
2. 能解决的情况： 1. field属性注入（setter方法注入）循环依赖



## bean基础



**1.bean的构建：**

​      ***bean的构建方式：***

```
1.基于class；

2.构造方法；

3.静态工厂创建；

4.FactoryBean创建；

```



**2.BeanFactory和FactoryBean的区别：**

```
BeanFactory是个Factory，也就是 IOC 容器或对象工厂，负责生产和管理bean。它为其他具体的IOC容器实现提供了最基本的规范，例如XmlBeanFactory, ApplicationContext 等具体的容器都是实现了BeanFactory，再在其基础之上附加了其他的功能。

FactoryBean是一个能生产或者修饰生成对象的工厂Bean(本质上也是一个bean)，可以在BeanFactory（IOC容器）中被管理，所以它并不是一个简单的Bean。当使用容器中factory bean的时候，该容器不会返回factory bean本身，而是返回其生成的对象。要想获取FactoryBean的实现类本身，得在getBean(String BeanName)中的BeanName之前加上&,写成getBean(String &BeanName)。


```

**3.bean的作用范围：**

```
通过scpoe配置，scope配置项有5个属性，用于描述不同的作用域。

① singleton

使用该属性定义Bean时，IOC容器仅创建一个Bean实例，IOC容器每次返回的是同一个Bean实例。

② prototype

使用该属性定义Bean时，IOC容器可以创建多个Bean实例，每次返回的都是一个新的实例。

③ request

该属性仅对HTTP请求产生作用，使用该属性定义Bean时，每次HTTP请求都会创建一个新的Bean，适用于WebApplicationContext环境。

④ session

该属性仅用于HTTP Session，同一个Session共享一个Bean实例。不同Session使用不同的实例。

⑤ global-session

该属性仅用于HTTP Session，同session作用域不同的是，所有的Session共享一个Bean实例。

```



**4.bean的生命周期：**


![在这里插入图片描述](https://img-blog.csdnimg.cn/20210330190857363.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L20wXzQ1NzAzNTMy,size_16,color_FFFFFF,t_70)

**5.bean的加载机制：**
![在这里插入图片描述](https://img-blog.csdnimg.cn/2021033019092059.png)


**6.依赖注入的方式：**

```
1.set；
2.构造方法；
3.自动注入；（byName，byType）
4.方法注入（look-up method）：当以单例的Bean，依赖于一个多例的Bean，用常规方法指挥被注入一次，如果每次都想要获取一个全新的Bean，就可以采用这个方法实现。原理：基于动态代理。



```

## AOP
## spirng,springBoot,SpringClould区别
## MyBatis，Hibreate区别


# 线程池
- 线程生命周期
- sleep和wait区别
- 创建线程的方式，区别
- 线程池创建线程过程
- 线程池如何保证线程安全
- 死锁（产生原因，如何定位，避免）
# Mysql
## 数据结构
- 为什么不用哈希，不用红黑树，二叉树，B树？
- B树和B+树的区别
- 平衡二叉树和红黑树的区别
- 叶子结点存储的是什么
- B+树的高度一般是多少，为什么？

## 事务
- acid：分别是什么？
- 事务的隔离级别？解决什么问题？
- 幻读的出现场景及解决？（间隙锁）
- 如何在可重复读隔离级别写解决幻读的问题？
- 读已提交和读可重复读的底层原理？（MVCC）

## 锁
- mysql中有那些锁
- 乐观锁和悲观锁的使用场景
- 什么情况下会触发全表扫描（更新的语句没有索引时）

## 索引
- mysql中有那些索引？
- 索引优化

# redis
- 为什么快？什么时IO多路复用
- 数据结构及使用场景
- zset底层是怎么实现的
- 主从，哨兵
- 缓存击穿，缓存穿透，雪崩（区别集解决）
- 持久化及使用如何选择
- 数据一致性（延迟双删）
- 分布式锁，分布式事务
- 淘汰策略


# Rocketmq
- 为什么选择他？
- rocketmq会丢消息吗？怎么解决？
- 消息中间件的作用是什么？











