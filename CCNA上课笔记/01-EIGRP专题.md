# 一、EIGRP 专题

> 来源：WOLF-LAB CCNP 课堂笔记（Day 1 ~ 57）· 整理版 v2 · 原文档《CCNP 上课笔记 v2》第 1 专题 / 共 6 个专题
> 增强型内部网关路由协议

## 📑 本册目录

- [Day 1：EIGRP专题-CCNP第一课 NA路由知识回顾](#day-1)
- [Day 2：EIGRP的邻居表 · 数据库表 · EIGRP数据包类型 · EIGRP建立邻居的过程](#day-2)
- [Day 3：影响EIGRP建立邻居的条件,EIGRP的Metric计算方式,FD,AD](#day-3)
- [Day 4：EIGRP的DUAL算法参数 修改Metric的方式](#day-4)
- [Day 5：EIGRP的汇总,EIGRP注入默认路由的方式](#day-5)
- [Day 6：EIGRP的等价负载分担和非等价负载分担,负载分担的转发方式,EIGRP的路由条目过滤](#day-6)
- [Day 7：EIGRP的查询机制,Query,SIA-Query](#day-7)
- [Day 8：限制EIGRP的查询范围](#day-8)
- [Day 9-11：EIGRP综合实验补充知识](#day-9)

---

<a id="day-1"></a>

## Day 1：EIGRP专题-CCNP第一课 NA路由知识回顾

上课方式，课程介绍：CCNP课程 每周一，三，五 晚上 19:00 - 21:30 风雨无阻法定节假日，老师“没了”上海市徐汇区斜土路 英雄大厦周期 2个半月- 3个月。CCIE课程 5月8号开班 每周二 周四 19:00 - 21:30 周六 下午13:30- 16:00老师是全职，手机一天24小时开机，微信永不断连 碰到问题可以直接微信单播留言，或者在群里如果老师没有回复消息 要么在睡觉 要么在上课 要么真的在忙

**考证：**

**学习归学习，考证归考证**

学习可以细究一些，仔细一些，但是不用钻牛角尖

考试是可以功利过去的

CCNA：可以在公司的网络项目组当中完成中小型网络的部署和运维。

一门笔试（选择题） 有题库 考试抽100题

CCNP：可以独自完成中小型公司网络的部署和运维。

两门笔试 有题库

一门核心笔试（350- 401）引入了操作题 虽然有趣库 但是还是建议学习完NP之后再去考笔试。678多道单选多选拖图题，操作题有55道 （考试时抽6道操作题 和50道单选多选拖图） 满分1080分 825通过。NP学习完了之后再考笔试 如果比较急可以在学习完园区网交换机技术之后再备考一门选考笔试（380- 418/380- 420） 两个选一个

CCIE：可以独自完成大型公司及分支站点的部署和运维。

**一门笔试+一门LAB考试**

一门核心笔试（350- 401）

LAB（实验）考试 有解法。 一旦开始备考，可以每天预约3个小时的机架

所有的笔试都可以随时随地预约。

所有的实验考试预约两个月后的位置

考完CCNP和CCIE之后将会有证书的有效期（3年）

**需要重认证：**

积分制：满120分则重认证成功。一门笔试60分 例如考两门笔试则重认证成功了。CCDE笔试 120分一门LAB 120分

**如何学习：**

理论配置操作练习

每节课有录播 有课堂的随堂笔记

**尽可能上直播课**

每个专题都会有综合实验需要完成，交作业。

使用模拟器来进行上课的实验和练习。

PNET 或 EVE。

安装过程中如果碰到虚拟化的安全性问题，联系老师解决。

**EIGRP引入**

**路由器依据路由表转发**

**路由的回顾：**

**直连路由**

> 流程图文字

路由

```
├── 直连路由
│ └── 主机路由
└── 非直连路由
├── 静态路由
└── 动态路由
├── 距离矢量动态路由协议 -> EIGRP
└── 链路状态动态路由协议
├── OSPF
└── IS-IS
```

**直连路由：**

当路由器的接口UP，链路的协议UP，接口配置了IPv4地址及掩码，将会产生接口地址对应网段的直连路由插入到路由表。

解决了路由器直连链路的互相访问代表了接口所连接的对应网段

**主机路由：**

当路由器的接口UP，链路的协议UP，接口配置了IPv4地址及掩码，将会产生接口地址对应/32位掩码的主机路由插入到路由表。

解决路由器自身IPv4地址的访问。

防止网络中地址冲突造成访问自身地址去往其它路由器的问题出现

不会被宣告进入任何的动态路由协议数据库

**静态路由：**

手工在路由器的路由表中插入路由条目。

```
R1(config)#ip route 192.168.23.0 255.255.255.0 G0/0
```

需要下一跳网关路由器接口开启代理ARP功能：

当路由器收到ARP请求时，查看ARP请求的目的IP地址并非自己接口的IP地址，如果开启了代理ARP功能，路由器将会查询路由表，如果自己有去往目的地址的路由条目，则发觉自身是本网段与目的地址所在网段的网关设备，主动回复自己接口的MAC地址作为ARPReply给予发送方。

Cisco路由器所有接口默认开启代理ARP。

华为华三路由器接口默认关闭代理ARP。

```
R1(config)#ip route 192.168.23.0 255.255.255.0 172.16.12.2 //静态路由跟下一跳地址的写法（最常用的。）
```

当路由器根据路由表转发数据包时，将会直接封装目的MAC地址为该路由条目下一跳地址对应的MAC地址，将数据包送到网关设备上。

**简单，高效，稳定**

中大型网路使用静态路由配置量非常大。

人工配置，容易产生次优路径和环路。

动态路由协议→EIGRP引入。

Cisco私有。

EIGRP是典型的距离矢量动态路由协议。

可以自动运算，计算出最优的路由条目提交到路由表。

**工作方式概述：**

将路由器接口的自身直连路由（静态路由也可以）存放进入动态路由协议的数据库，并将该数据库条目通告给其它的路由器。

谁给自己的数据库条目，下一跳指向谁

<a id="day-2"></a>

## Day 2：EIGRP的邻居表 · 数据库表 · EIGRP数据包类型 · EIGRP建立邻居的过程

**创建EIGRP进程**

EIGRP基于IPv4协议，协议号码88。

**EIGRP的运行方式**

**创建EIGRP进程**

```
R1(config)#router eigrp <process ID> //创建EIGRP进程仅有EIGRP的框架和数据库- 激活路由器的接口运行EIGRP. network命令适用于激活接口，存放进入数据库的是接口的路由条目，network在RIP，OSPF，EIGRP中与路由条目无关。network：使用network命令匹配IPv4的地址范围，被范围地址匹配的本路由器接口地址，则接口被激活运行动态路由协议。
```

被network命令后续网段匹配的接口地址，该地址对应的接口被激活运行EIGRP

被network命令后续网段匹配的接口地址，该地址对应接口的直连路由被存放进入动态路由协议的数据库。

例如需要激活172.16.12.1/24接口运行EIGRP。

正确方式激活：network 172.16.12.0 255.255.255.0 //哪怕使用正确方式激活也会自动转成反掩码。

反掩码方式激活：network 172.16.12.0 0.0.0.255

精确方式激活：network 172.16.12.1 0.0.0.0

老师个人最喜欢的方案。

以上都是方便理解的方法。

```
R1(config-router)# network <network number> <eigrp wildcard bits>
```

通配符：帮助匹配前缀地址，使得单台命令行可以同时匹配上多个条目参数。通配符用0来表示前缀地址的对应位置固定，用1表示前缀地址的对应位置可以发生变化。

**EIGRP引入的表示**

邻居表：记录了EIGRP的邻居状态信息。

在EIGRP当中需要先建立邻居关系再去互相之间传递数据库条目。

当路由器收到了对方的EIGRPHello包时则直接记录下对方的信息，与对方建立超邻居关系。

```
R1#show ip eigrp neighbors //查看EIGRP的邻居关系
```

数据库表：专用于存放EIGRP存入到数据库的路由条目信息。

```
R1#show ip eigrp topology
```

> 💡 用于查看EIGRP的数据库表项。

EIGRP引入的数据包类型

Hello：发现，建立，和维持EIGRP的邻居关系；用作ACK消息针对于EIGRP的Update数据包，Query数据包做出回复。

只要路由器的接口一旦被激活运行了EIGRP，则接口将会立刻加入到EIGRP的组播地址224.0.0.10，并且开始周期性（每隔5s）的向224.0.0.10发送

EIGRP的Hello包。

为什么使用组播？

因为路由器也不知道自己的邻居是谁，在跟邻居互相交换信息之前，谁都不认识谁。在不认识对方的情况下可以通过组播给对方发送消息。

```
R1#show ip int g0/0
```

> 💡 查看接口的网络信息可以查看到接口加入了哪些组播地址。

```
R1#show ip int g0/0 哪怕建立了EIGRP邻居关系，也会仍然每隔5s周期性互相之间发送Hello包。维持邻居关系。默认情况下，超过hold时间（15s）收不到对方的Hello则认为对方出现故障，重置&断开邻居关系。
```

Update数据包：用于可靠性确认。更新数据包，EIGRP将数据库条目更新通过update数据包发送给邻居；

EIGRP建立邻居的过程。

EIGRP作为网络层协议仍需确保通告的信息已被对方接收，双方可以稳定可靠的传输。

通过update数据包以及ACK确认消息来保证EIGRP的可靠性传输。

ACK：Hello包的特殊消息，用作确认。一旦收到了对方的update路由条目更新，或者query查询消息，都会用ACK做出回复。

> 拓扑图：R1(G0/0) <--- 172.16.12.0/24 ---> (G0/0)R2(G0/1) <--- 192.168.23.0/24 ---> (G0/1)R3

一旦建立好EIGRP的邻居关系，则会立刻向邻居单播发送一次EIGRP的Hello包。

例如，如图所示，R1收到了R2发送过来的EIGRPHello包，认为R2是自己的EIGRP邻居，存放进邻居表，但是，为了确保自己与R2之间可以稳定的传输，则向R2单播发送一次EIGRP的Update数据包，该数据包当中不通告路由条目更新，仅携带了Sequence号和Acknowledge号码（以下简称为序列号和ACK。）

update: Seq = 7 ACK = 0

R1- - - - - - - - - - - - - - - - - - - - - R2

update: Seq = 9 ACK = 7

R1<- - - - - - - - - - - - - - - - - - - - - R2

R1能够确定自己跟R2之间可以互相交互。

ACK: Seq = 0 ACK = 9

2能够确定自己跟R1之间可以互相交互。

> 拓扑图：R1(G0/0) <--- 172.16.12.0/24 ---> (G0/0)R2(G0/1) <--- 192.168.23.0/24 ---> (G0/1)R3

当可靠性确认完成，R1开始发送路由条目更新。

update: 10.10.1.0/24 seq = 8 ACK = 0 R1- - - - - - - - - - - - - - - - - - - - - 224.0.0.10

> 示意图

R1<---Hello(ACK) seq = 0 ACK = 8-------------------R2

update 192.168.23.0/24 10.10.2.0/24 seq = 10 ACK = 0

> 示意图

224.0.0.10<-------------------R2

Hello(ACK) seq = 0 ACK = 10

R1- - - - - - - - - - - - - - - - - - - - - R2

以上是双方互相之间交换各自的EIGRP数据库条目信息。

update: seq = 8 ACK = 10

R1- - - - - - - - - - - - - - - - - - - - - R2

表示由R1开始的本次双方建立邻居关系的数据库条目交换仪式到此结束。

> 示意图

Update 192.168.23.0/24 10.10.2.0/24 seq = 9 ACK = 0

R1------------------------------------->224.0.0.10

R1问R2你通告给我的是不是这些路由？

> 示意图

R1<---Hello(ACK) seq = 0 ACK = 9-------------------R2

R2告诉R1，是的没错。

update: 10.10.1.0/24 seq = 11 ACK = 0

224.0.0.10- - - - - - - - - - - - - - - - - - - - - R2

R2问R1，你给给我的是这些路由吗？

Hello(ACK) seq = 0 ACK = 11 R1- - - - - - - - - - - - - - - - - - - - - R2

R1跟R2说：是的没错。

SRTT (smooth round-trip time): 平均往返时间

当EIGRP邻居刚刚建立，需要使用update消息来进行可靠性确认（三个数据包），并且在可靠性确认过程中记录下发送update数据包到对方回复ACK消息的平均往返时间。

如果没有可靠性确认的update消息的交互，默认的SRTT时间1ms。

RTO(retransmission Time-out): 重传超时计时器。路由器通过SRTT自动计算RTO（算法Cisco保留了）

路由器针对于等待ACK消息的时间底线。如果超过了RTO时间还收不到对方发送给自己的ACK消息回复，则会立刻再次发送一个update消息。

如果没有可靠性确认的update消息的交互，默认的RTO时间500ms。5s收不到对方的ACK则重传update消息。

**十六次重传机制：**

一旦路由器超过RTO时间仍收不到对端发送的ACK消息回复则会立刻重新发送update消息。再一次超过RTO时间收不到ACK则再次发送update消息，如此往复，一共将会重传十六次update，如果十六次update都没有ACK的回复，则断开并重置与对方的EIGRP邻居关系。

```
R2#debug eigrp packets update
```

Queue count: 队列数量

对方是否有数据包还未处理，表示是否有数据包等待对方回复。 者单边邻居。

1: 表示对方还有消息并未给出答复。

<a id="day-3"></a>

## Day 3：影响EIGRP建立邻居的条件,EIGRP的Metric计算方式,FD,AD

CCNP day 3

EIGRP 建立邻居的条件

EIGRP的AS(进程)表明了自已的归属地,自己属于哪个AS。

AS如果不一样则不能够建立起EIGRP邻居关系。

单播对单播，组播对组播。

默认情况下，EIGRP选择使用组播的方式发送Hello包，用于发现邻居关系，建立邻居关系。

neighbor <x> <interface> //指定接口通过单播的方式与某一个IPv4地址建立EIGRP邻居关系。

代价——如果接口使用neighbor命令指定了单播邻居，则该接口不再接收任何EIGRP的组播数据包，仅接收EIGRP的单播数据包。

认证通过。

双方的接口之间可以互相Ping通才可以起邻居

当接口收到了EIGRP Hello包时,检查EIGRP Hello包的源IPv4地址在本接口上是否可以访问,可以则与对方建立EIGRP邻居关系。

当接口收到了EIGRP Hello包时,检查EIGRP Hello包的源IPv4地址在本接口上是否有直连路由可达,可以与对方建立EIGRP邻居关系★

**(扩展知识:辅助地址)**

主地址：一个设备的接口有且仅有一个IPv4主地址。 当设备主动从接口发送消息时,默认只会使用接口的主地址发送。

```
R2(config-if)#ip add 172.16.12.2 255.255.255.0 secondary //secondary将地址作为辅助地址配置在接口
```

辅助地址默认情况下不会主动发送消息,但是可以接收发送过来的消息。(主要用于重分布 在学习完EIGRP的RIP之后会有重分布专题)

EIGRP认证通过(暂略)

EIGRP的Metric一致

EIGRP计算Metric值时需要利用K值对应路由条目的传递链路当中的对应链路参数情况。

K值有6个

**K1 = 带宽**

K2 = 最大时延的可靠性

K3 = 延时之和

**K4 = 最小负载**

K5 = MTU

K6 = 电力损耗(运营商未使用)

K值相当于EIGRP对于路径的价值、判断最优路由条目的依据所在。

**默认情况下K值**

K1 = 1

K2 = 0

K3 = 1

K4 = 0

K5 = 0

K6 = 0 (还没被拿来做使用)

K值不相同,双方计算Metric值的方式不同,就起不了EIGRP邻居。

```
R1#show ip protocols //可以查看本设备上所有IPv4协议。
```

**EIGRP的邻居关系建立**

这是一个完美的相互过程。

双方在同一区域 (异域容易乱)

单对单 (直连对直连) 多对多 (组播活动)

**需要能直接沟通**

有类似接口信息来增加仪式感

最终还是需要的值相同的,...

Hello time和Hold time是否影响到EIGRP建立邻居关系?

Hello time和Hold time不影响EIGRP邻居关系的建立。

```
R1(config)#interface g0/0
R1(config-if)#ip hello-interval eigrp 100 XX //修改EIGRP接口的Hello time。
```

使用上一条命令改变了EIGRP接口自身发送Hello包的时间间隔。

```
R1(config-if)#ip hold-time eigrp 100 //修改EIGRP的Hold time
```

告诉邻居超过多长时间收不到我的Hello包则主动重置与自己的EIGRP邻居关系。

千万注意: Hold time一定不要小于Hello time。

路由的传递方向？数据流量的转发方向？

距离矢量动态路由协议当中，路由的传递方向与数据流量的方向正好相反。

Min.Bandwidth 

≡

≡ 路由条目传递方向上入方向接口的最小带宽（从源头开始） 单位kbps

Total Delay 

≡

≡ 路由条目传递方向上入方向接口的延时之和（从源头开始） 单位usec/10

路由器怎么知道路径上的最小带宽和延时之和

路由在通告EIGRP数据库条目出去时会携带上目前计算该数据库条目Metric值得当前链路各项参数。

**EIGRP的DUAL算法参数：**

EIGRP的DUAL算法参数：FD（Forward Distance）转发距离：本路由器去往目的网段的Metric值。

RD（Report Distance）/AD（Advertise Distance）通告距离：本路径的下一跳路由器去往目的网段的Metric值。

Successor路由：最优路由

Feasible Successor路由：次优路由

<a id="day-4"></a>

## Day 4：EIGRP的DUAL算法参数 修改Metric的方式

调整路由器条目传递方向入方向最小带宽（不推荐）下之下策

调整路由器条目传递方向入方向延时之和。

Offset-list（偏移列表） //距离矢量动态路由协议专用于调整Metric值的工具。可以将路由器条目的Metric进行添加。（不能减）

利用标准访问控制列表匹配路由器条目。

利用Offset-list针对于匹配的路由调整Metric。

access-list <0-99>/<1300-1999> //编号标识的标准访问控制列表

ip access-list standard //可以命名的标准访问控制列表

使用标准访问控制列表匹配路由，仅能够匹配路由条目的问题标识（前缀），不能匹配路由条目的问题。

```
R1(config)#access-list 1 permit 10.10.3.0 //匹配上10.10.3.0的路由
R1(config)#router eigrp 90 //当从G0/3接口收到EIGRP路由条目时，针对于匹配的路由+257由+257
```

Offset-list在一个方向上或者作用于接口的方向上只能够调用一个访问控制列表。

offset-list in //从所有接口收到了的EIGRP对应条目添加Metric。

offset-list in //从某一个接口收到了的EIGRP对应条目添加Metric。

offset-list out //从所有接口通告的EIGRP对应条目添加Metric

offset-list out //从某一个接口通告的EIGRP对应条目添加Metric。

<a id="day-5"></a>

## Day 5：EIGRP的汇总,EIGRP注入默认路由的方式

CCNP Day 5

**EIGRP的汇总**

减少路由当中连贯的、相同转发路径的路由条目数量，减少路由器转发数据包时查询路由条目的负载。

**自动汇总**

IOS版本 > 15.0 默认情况下EIGRP关闭了自动汇总。

```
R1(config)#router eigrp 90
R1(config-router)#auto-summary //开启自动汇总(慎用)
```

当路由器从接口通告出去明细路由时，要检查该明细路由的主类与出接口的主类是否相同，如果不相同，则将该明细路由汇总成主类路由通告出去，相反，则正常通告明细路由。

只有通告明细路由的发起路由器可以进行主类自动汇总、针对于学习到的EIGRP路由条目无法自动汇总。

自动汇总全部汇总成主类路由，无法自行调配。

主类汇总的范国过大，容易引起转发错误。

**手工汇总**

最常用的是手工汇总。

将明细路由汇总成路由条目时，最终汇总路由条目的掩码可以自行决定。

针对于自己学习到的路由条目也可以进行汇总。

符合条件的明细路由(被汇总路由包含的明细路由)可以被汇总，抑制明细路由，不通告明细，仅通告汇总路由。

明细路由可以被汇总多次。

```
R1(config)#interface g0/0
R1(config-if)#ip summary-address eigrp <AS_num> <network number> <mask> //在接口出配置EIGRP汇总。
```

必须被汇总路由存在至少一条才能够进行汇总。

汇总以后，将会自动产生汇总网段对应的指向Null0的防环路由。(discard port) ★★★

汇总掩码尽可能地精确。

EIGRP注入默认路由的方式

通过network命令默认宣告路由进入EIGRP的数据库，通过EIGRP的通告使得网络中的其它设备计算产生默认路由。

**Network命令用于宣告：**

被network匹配的接口能被地址，该地址对应的接口被激活运行EIGRP

被network匹配的接口地址，该地址对应的接口的直连路由被存放进入动态路由协议的数据库。

在EIGRP当中使用network命令可以用于宣告路由。但是需要满足以下条件：

仅有EIGRP和RIP可以使用network命令宣告路由。(以下条件仅适用于EIGRP，不包含RIP)

该路由条目必须是静态路由，非静态路由不可宣告进入EIGRP。

该静态路由必须指出接口，非下一跳地址的静态路由不可宣告进入EIGRP。

被network命令匹配的接口(指的是该路由条目)才可能被宣告进入EIGRP数据库。

出接口路由： ip route 0.0.0.0 0.0.0.0 <interface>

宣告该默认路由进入数据库： router eigrp <as> / network 0.0.0.0 0.0.0.0

通过重分布的方式将出接口的默认路由重分布引入到EIGRP的数据库，并将该数据库条目通告给其它路由器。

可以将路由进程中其它协议(例如Local主机路由)的路由条目以外部的形式引入到EIGRP当中。

route is Internal: 内部路由，在本EIGRP进程当中通过network命令加入的数据库条目都为内部路由。

route is External: 外部路由，在本EIGRP进程不是通过network引入的数据库条目，而是从别的协议导入到EIGRP数据库的条目。

出接口路由： ip route 0.0.0.0 0.0.0.0 <interface>

```
R3(config)#router eigrp 90
R3(config-router)#redistribute static
```

在EIGRP当中，内部路由条目的管理距离为 90 ， 外部路由的管理距离为 170

汇总产生默认路由，在出路由器连接内部网络的接口上进行汇总，通告EIGRP的默认路由。

```
R3(config-if)#ip summary-address eigrp <as> 0.0.0.0 0.0.0.0
```

<a id="day-6"></a>

## Day 6：EIGRP的等价负载分担和非等价负载分担,负载分担的转发方式,EIGRP的路由条目过滤

使用 EIGRP 协议。

EIGRP等价负载分担和非等价负载分担。EIGRP过滤路由条目EIGRP查询机制。

路由器的路由表中仅能够存放一条最优路由。（默认）

路由器的路由表中仅能够存放一条最优路由。（默认）当出现相同网段标识，相同掩码的路由条目时，比较路由条目的管理距离和Metric来选择最优路由。优先比较管理距离，小的优先，管理距离相同则比较Metric，同样小的优先。仅有当管理距离与Metric都相同的路由条目时，才能够都提交到路由表。实现等价负载分担。

**EIGRP的非等价负载分担：**

EIGRP非等价负载分担：EIGRP非等价负载分担：EIGRP非等价负载分担：EIGRP协议路由协议，使用EIGRP协议路由协议，使用EIGRP协议路由协议，使用EIGRP协议的协议路由协议，使用EIGRP协议的协议路由协议，使用EIGRP协议的协议。

在EIGRP当中，允许Metric不相同的路由条目都可以提交到路由表实现负载分担。

仅有Feasible Successor路由可以与successor路由一同提交到路由表实现非等价负载分担。

Feasible Successor路由：次优路由，虽然不是FD第二小的路由条目，但是一定不会产生环路的次优路径。

Feasible Successor'AD<Successor路由'FD

会随同Successor路由一同存在EIGRP的数据库并中且，一旦检测到Successor路由故障，则立刻直接将其提交到路由表。

Successor'FD 

×

× VarianceValue（默认=1）>Feasible Successor'FD

最优路由的FD×variance大于Feasible Successor路由的FD，则该Feasible Successor路由可以一同提交到路由表。

```
R1(config)#router eigrp 90
```

```
R1(config-router)#variance XX //调整Variance的数字
```

如果实现了非等价负载分担，则Feasible Successor路由也可以提交到路由表中，如果Successor路由故障省去了从数据库提交到路由表的步骤，加快收敛。并且Feasible Successor路由也能够承担一部分转发的目的，但是排除以下情况：

```
R1(config)#router eigrp 90
```

```
R1(config-router)#traffic-share min across-interfaces //
```

> 💡 那怕非等价负载分担了，也仍然让数据流量走Metric小的

Successor路由。

虽然实现了非等价负载，但是除了Successor路由，Feasible Successor路由不负责转发数据流量，最终目的，省去了Successor路由故障将Feasible Successor路由从数据库提交到路由表的步骤，加快收敛。

针对于目的地址的负载分担（默认）

现如今Cisco路由器默认的执行方案。

访问相同目的地址的数据流量按照相同路径转发。

针对于数据包的负载分担

如果是等价负载分担，则每一个链路发送一个数据包之后切换到另一个链路转发。

```
R1(config)#no ip cef //关闭Cisco的快速转发
```

平均的分配每一个链路上的数据包。

如果是非等价负载分担，则按照链路的Metric比例来分配每一个链路上发送数据包的数量。

**EIGRP的路由过滤：**

工具：Distribute-list 分发列表 专用于距离矢量（链路状态其实也可以但是比较特殊）路由条目过滤使用的工具。

Distribute-list <ACL> in <cr>

//当从所有接口收到路由条目时调用ACL针对于路由做过滤

Distribute-list <ACL> in <interface>

//当从某个接口收到路由条目时调用ACL针对于路由做过滤

Distribute-list <ACL> out <cr>

//当从所有接口通告路由条目时调用ACL针对于路

**由做过滤**

Distribute-list <ACL> out <interface>

//当从某个接口通告路由条目时调用ACL针对于路由做过滤

利用ACL来设定是否通告路由条目或是禁止路由条目。

access-list 1 permit //放行路由

access-list 1 deny //禁止路由条目。

access-list <0-99>/<1300-1999> <deny/permit>

//编号标识的标准访问控制列表

ip access-list standard <deny/permit>

//可以命名的标准访问控制列表

使用标准访问控制列表匹配路由，仅能够匹配路由条目的网段标识（前缀），不能匹配路由条目的掩码。

当IGRP丢失了当前的Successor路由时，如果数据库当中不存在满足条件的Feasible Successor路由，则会通过IGRP查询机制尽可能找到去往目的网段的另一条路径，进行收敛。

如果IGRP数据库当中存在Feasible Successor路由，当Successor路由丢失时，则不需要查询，直接将Feasible Successor路由提交到路由表。

<a id="day-7"></a>

## Day 7：EIGRP的查询机制,Query,SIA-Query

当EIGRP丢失了当前的Successor路由时，如果数据库当中不存在满足条件的Feasible Successor路由，则会通过EIGRP查询机制尽可能找到去往目的网段的另一条路径，进行收敛。

如果EIGRP数据库当中存在Feasible Successor路由，当Successor路由丢失时，则不需要查询，直接将Feasible Successor路由提交到路由表。

**EIGRP查询机制的数据包：**

Query：查询数据包，当EIGRP路由器丢失了自身的successor路由之后，将会向自己的所有EIGRP邻居发送Query消息，询问一下对方是否知道该路由条目的相关信息（看看邻居有没有去往目的网段的路由）

ACK：回复消息，Hello包的特殊情况。

Reply：用于做出针对于Query消息所查询的路由条目进行回复。

**EIGRP查询机制：**

当EIGRP路由器丢失了最优路由之后，尝试找到另外一个去往目的网段的转发方向的机制。

情况一：当EIGRP的路由器丢失了最优路由，且其它路径的路由器也没有去往目的网段的路由的情况。

当EIGRP路由器丢失了Successor路由，且没有feasible Successor路由的情况下，将会立刻向所有的EIGRP邻居发送Query消息，表明自己该路由条目延迟无穷，带宽最大，无法计算路由，查询该路由条目的情况；当邻居收到了Query消息时，将会优先回复ACK（表示你发送的查询请求我收到了。），然后邻居路由器去查询自身关于该路由的情况，此时发现自身也没有该路由条目的信息，则直接回复Reply消息，并表示该路由条目延时是无穷，且没有任何该路由条目的信息，告诉发送查询的路由器，该路由6了；当路由器收到了Reply之后会优先回复ACK（表示针对于Reply消息的回复，Reply消息收到了。），最终将该路由条目从数据库当中删除。

情况二：当EIGRP路由器丢失了最优路由，且其它路由器有该路由条目并且下一跳不是自己。

当EIGRP路由器丢失了Successor路由，且没有feasible Successor路由的情况下，将会立刻向所有的EIGRP邻居发送Query消息，表明自己该路由条目延迟无穷，带宽最大，无法计算路由，查询该路由条目的情况；当邻居收到了Query消息时，将会优先回复ACK（表示你发送的查询请求我收到了。），然后邻居路由器去查询自身关于该路由的情况，邻居路由器发现自己有该路由条目的信息，并且下一跳不是发送该Query消息的路由器，将会把该路由条目通过Reply消息做出回应，告诉对方自己的该路由条目的信息；当路由器收到了Reply消息之后优先回复ACK消息，并且发现对方是一条可用路由，则通过其中的条目信息，计算该路由条目的Metric，最终将该条目提交到路由表，成功完成路径切换。

情况三：当EIGRP路由器丢失了最优路由，且其它路由器有该路由条目信息并且下一跳就是发送Query消息的路由器。

当EIGRP路由器丢失了Successor路由，且没有feasible Successor路由的情况下，将会立刻向所有的EIGRP邻居发送Query消息，表明自己该路由条目延迟无穷，带宽最大，无法计算路由，查询该路由条目的情况；

当邻居收到了Query消息时，将会优先回复ACK（表示你发送的查询请求我收到了。

），然后邻居路由器去查询自身关于该路由的情况，邻居路由器发现自己有该路由条目的信息，并且下一跳就是发送Query消息的路由器，此时此刻，被查询的路由器也意识到自己的Success路由条目也出现了故障，被查询的路由器将会向除了发送给自己Query消息的邻居以外的其它EIGRP邻居发送Query消息，并且在自己收到Reply消息之前不会向给自己发送Query的路由器回复Reply，如果再下一个路由器收到Query消息发现路由的下一跳还是指向发送Query消息的路由器，则继续向它的其它邻居发送Query查询，每一次查询都会经历以上的情况，情况二，情况三；

该查询将会一致持续到EIGRP网络的边界路由器上（除了发送给自己Query的EIGRP邻居以外没有其它的EIGRP邻居可以发送Query），如果Query查询到了网络的边界仍然没有其它去往目的网段的路径，则回复Reply，告知该路由条目不可使用，没有其它路径，最终路由器收到了Reply之后将数据库条目删除并继续向前发送Reply告知整个路径上的设备，该路由条目没有其它方向可转发，整个路径的设备都删除掉该数据库条目。

EIGRP当中通告路由条目不可用将会把延时设置为infinity

EIGRP的SIA-Query查询。

路由器发送了几个Query消息出去就需要收到了几个Query消息的回复。否则就不清楚针对于该数据库条目有没有其他路径？是否需要删除？。

当EIGRP发送了Query消息时，会在本地开启一个Query消息计时器，时间为3min（180s）。如果超过了180s还收不到该路径上的Reply消息，则直接重置与对方的EIGRP邻居关系。

由于上述方案可能会造成整个路径上的EIGRP邻居关系全部重置，所以引入了SIA-Query消息。做出确保。

当EIGRP发送了Query消息时，会在本地开启一个Query消息计时器，时间为3min（180s）。如果超过了1min30s（一分半/90s）收不到链路上的Reply消息，则主动发送一次SIA-Query消息，如果对方收到了SIA-Query则需要主动地回复SIA-Reply做出确认，从而让路由器得知并回响这一段链路的故障造成收不到Reply消息的问题，当Query的3min倒计时的结果则不会重置EIGRP邻居关系。

当发送了SIA-Query时收不到对方的SIA-Reply则会将对方该数据库条目置为SIA-Stuck（卡在了SIA-Query的状态），并等待对方的SIA-Reply，如果3mins时间一到，则重置与对方的EIGRP邻居关系。

<a id="day-8"></a>

## Day 8：限制EIGRP的查询范围

1 EIGRP限制查询范围的方式.

汇总

EIGRP路由器丢失了successor路由且没有feasible successor路由时，将会向所有的EIGRP邻居发送Query查询消息，查询该明细路由对应的路由条目信息。被查询的路由器必须在数据库当中判断是否存在与Query消息中一模一样的明细路由条目。但凡掩码不一样，或者网段标识不一样都认为自己没有这条路由。

**EIGRP的边界路由器.**

正常情况下，常说一台链接着终端设备的EIGRP路由器是EIGRP的边界路由器，其只有直连路由是自己的，其它路由器都是从上游的EIGRP路由器学习到的。该路由器对接终端，一般情况下很少会有该路由器有其它去往目的网段的途径。

在EIGRP当中，可以直接让一台 那怕是中游或中下游的，不是真正边界路由器，使其成为逻辑上的EIGRP边界路由器。

EIGRP的边界路由器（stub）特点：

如果路由器被配置为EIGRP的边界路由器，则该路由器不会成为查询的对象。（被配置的边界路由器将在Hello包当中告诉自己的邻居自己是边界路由器。）Stub路由器不会成为查询的对象，但是可以发送查询消息。默认情况下EIGRPStub路由器只通告自己数据库条目的直连路由和自己的汇总路由。学习到的EIGRP数据库条目都不会通告。

**[代码框内容]**

text

```
R2(config)#router eigrp 90
R2(config-router)#eigrp stub                            //使得路由器成为EIGRP的边界路由器。
R2(config-router)#eigrp stub connected summary          //默认情况下EIGRP的Stub路由器只通告自己的直连路由和自己的汇总路由
R2(config-router)#
R2(config-router)#eigrp stub ?
```

  connected      Do advertise connected routes

  leak-map       Allow dynamic prefixes based on the leak-map (包括学习到的)

  receive-only   Set receive only neighbor

  redistributed  Do advertise redistributed routes

  static         Do advertise static routes

  summary        Do advertise summary routes

  <cr>

**[代码框内容]**

text

```
R1#show ip eigrp neighbors detail              //在邻居路由器上查看该路由器的详细信息
```

<a id="day-9"></a>

## Day 9-11：EIGRP综合实验补充知识

清理路由表指令 RX#clear ip route * 表.

RIP的重分布路由条目Metric值计算.

默认情况下，针对于RIP的通过network命令正常宣告激活接口存放进入数据库的路由，默认的Metric 

0

=0 ，此后路由器通告该路由条目时自动将Metric 

1

+1 针对于重分布标识的RIP数据库条目，路由器将其通告出去时Metric不变。当路由器将带有重分布标识的数据库条目通告出去时不会携带其重分布的标识。

Route-map：路由策略工具.

可以利用route-map工具针对于匹配出的路由条目做出策略性的操作。

利用route-map工具针对于匹配的路由条目设定其Metric值。

route-map <word(name)> permit/deny <seq_num>

同一个命名的route-map当中可以存在多个不同序列号的语句，最终同样于访问控制列表相同，按照序列号的从小到大依次执行。如果不设置序列号，则默认序列号从10开始，间隔同样与ACL相同，也为10。

**[代码框内容]**

text

1 ip access-list standard deny_100.1.8.0

2 deny 100.1.8.0

3 permit any

4 ip access-list standard JISHU

5 permit 100.1.1.0 0.0.6.0

6 ip access-list standard OUSHU

7 permit 100.1.0.0 0.0.6.0

8 route-map Change_Metric permit 10

9 match ip address JISHU

10 set metric 5

11 route-map Change_Metric permit 20

12 match ip address OUSHU

13 set metric 7

14 route-map Change_Metric permit 30

15 router rip

16 redistribute connected route-map Change_Metric //当重分布直连路由引入RIP时，只有route-map当中对应的路由条目允许被引入

17 distribute-list deny_100.1.8.0 out GigabitEthernet0/0 //当通告路由的时候过滤掉100.1.8.0

**[代码框内容]**

text

1. R1(config)#ip access-list standard deny_100.1.8.0
2. R1(config-std-nacl)#deny 100.1.8.0
3. R1(config-std-nacl)#permit any
4. R1(config)#route-map Change_Metric permit 10

**5 许**

6. R1(config-route-map)#match ip address OUSHU
7. R1(config-route-map)#set metric 7
8. R1(config-route-map)#exit
9. R1(config)#route-map Change_Metric permit 20

10 许，表示其它的路由条目默认也允许通过

11. R1(config-route-map)#exit
12. R1(config)#router rip
13. R1(config-router)#redistribute connected metric 5 route-map Change_Metric //当重分布直连路由引入RIP时，其中偶数路由被指定了对方的Metric等于7，其它路由条目默认也允许被重分布且默认它们的Metric设定为5...
14. R1(config-router)#distribute-list deny_100.1.8.0 out GigabitEthernet0/0 //当通告路由的时候过滤掉100.1.8.0

**[代码框内容]**

text

1. R1(config)#ip access-list standard permit_100.1.8.0
2. R1(config-std-nacl)#permit 100.1.8.0
3. R1(config-std-nacl)#exit
4. R1(config)#route-map Change_Metric permit 10

**5 许**

6. R1(config-route-map)#match ip address OUSHU
7. R1(config-route-map)#set metric 7
8. R1(config-route-map)#exit
9. R1(config)#route-map Change_Metric permit 20

10 许，表示其它的路由条目默认也允许通过

11. R1(config-route-map)#match ip address permit_100.1.8.0
12. R1(config-route-map)#set metric 16
13. R1(config-route-map)#exit
14. R1(config)#route-map Change_Metric permit 30
15. R1(config-route-map)#exit
16. R1(config)#router rip
17. R1(config-router)#redistribute connected metric 5 route-map Change_Metric //当所有允许的路由条目都被引入到RIP时，默认的Metric都为5，其中针对于偶数路由允许被引入RIP且设置Metric=7，针对于100.1.8.0路由也允许被引入RIP，且设置Metric=16，其它路由也允许被引入RIP，并按照之前的默认Metric设定为5...

route-map工具如同访问控制列表一样，针对于未匹配的路由（数据），其默认的行为动作是deny。如果需要放行其它，需要添加一个permit <seq_num + 10> 的空节点

RIP的neighbor命令

```
R1(config)#router rip
```

```
R1(config-router)#neighbor 1.1.123.3
```

> 💡 在RIP中指定了单播邻居

RIP的neighbor命令行类似于“特别关照”，组播的RIP更新照样发，只是再一次单独地给neighbor指定的邻居地址再发一次RIP数据库条目更新。

指定了RIP的单播邻居，单独给邻居发送RIP的更新，组播照样发。

EIGRP的neighbor命令

EIGRP中使用neighbor命令指定了EIGRP的接口对端的单播邻居，则自己该接口只能通过单播的方式与对方交互EIGRP数据包，该接口不再接口EIGRP的任何组播数据包消息。

只要指定了接口单播邻居，则该接口不发也不受组播的EIGRP数据包。

RIP的Passive-interface

可以将RIP接口配置为“passive-interface（被动接口）”，路由器将不会再从该接口向外发送组播的RIP更新消息

接口不再能够发送RIP的组播更新消息，但是可以发送出去单播的RIP更新消息。但是还是可以接收其它RIP路由器的组播更新消息。

EIGRP的passive-interface

如果将EIGRP的接口指定为了被动接口，该接口将不再能够发送和接收任何EIGRP的组播数据包（也不收EIGRP的单播数据包。）

不再发送和接收EIGRP的组播数据包，不再接收EIGRP的单播数据包，但是可以发送EIGRP的单播数据包。

只要在EIGRP里面接口被置为了被动接口，则该接口将不再能够建立EIGRP邻居关系， 

⟶

⟶ 接口的路由可以存放进入数据库（因为被激活运行EIGRP），但是接口不向外发送也不收EIGRP的组播更新，接口不能够建立起来EIGRP邻居。

**水平分割**

距离矢量路由协议的防环措施，路由器从一个接口收到的数据库条目不会再从同一个接口通告出去。

```
R3(config)#interface g0/0 
R3(config-if)#no ip split-horizon
```

> 💡 关闭RIP的水平分割。

**第三方下一路：**

当路由器通告的路由条目下一跳与通告的设备地址网段能够互相访问时，将会优化该路由条目的下一跳地址，告知接收该路由条目的路由器选择指定的下一跳地址，不要选择自己作为下一跳。进行第三方下一跳优化。

Prefix-list：前缀列表

专用于匹配路由条目所使用的列表。

既能够匹配路由条目的前缀（网段标识），也能够匹配路由条目掩码。

使用标准的ACL来匹配路由：只能够匹配的路由条目的前缀（网段标识），不能够匹配路由条目的掩码

**例如：**

**路由表中存在四条明细路由：**

10.10.0.0/16 10.10.0.0/18 10.10.0.0/20 10.10.0.0/22

如果只能够使用标准的访问控制列表要求匹配上10.10.0.0/18明细路由。

access-list 1 permit

access-list 1 permit 10.10.0.0 

⇒

⇒ 10.10.0.0

以上的四条明细路由都会被匹配。

扩展的访问控制列表匹配路由：既能够匹配路由条目的前缀（网段标识），也能够匹配路由条目掩码。

access-list <100-199> <permit/deny> //扩展访问控制列表匹配数据流量

**例如：**

**路由表中存在四条明细路由：**

10.10.0.0/16

10.10.0.0/18

10.10.0.0/20

10.10.0.0/22

如果只能够使用扩展的访问控制列表要求匹配上10.10.0.0/18明细路由。

access-list 100 permit ip 10.10.0.0 0.0.0.0 255.255.192.0 0.0.0.0 一只匹配 10.10.0.0/18

如果希望能够匹配上以上10.10.0.0/18和10.10.0.0/20 掩码的两条明细路由。

access-list 100 permit ip 10.10.0.0 0.0.0.0 255.255.192.0 0.0.0.48.0

10.10.0.0 255.255.192.0 10.10.0.0/16

10.10.0.0 255.255.224.0 10.10.0.0/17

10.10.0.0 255.255.248.0 10.10.0.0/18

255.255.192.0

255.255.240.0

11111111.11111111.11000000.00000000

11111111.11111111.11110000.00000000

11111111.11111111.11110000.00000000

11111111.11111111.11110000.00000000 前级： 255.255.192.0

00000000.00000000.00110000.00000000 通配符： 0.0.48.0

11111111.11111111.11 00 0000.00000000 前级： 255.255.192.0

00000000.00000000.00110000.00000000 通配符： 0.0.48.0

11111111.11111111.11 00 0000.00000000 255.255.192.0

11111111.11111111.11 00 0000.00000000 255.255.192.0

11111111.11111111.11 00 0000.00000000 255.255.192.0

11111111.11111111.11 10 0000.00000000 255.255.224.0

11111111.11111111.11 11 0000.00000000 255.255.240.0

如果希望能够匹配上 10.10.0.0/18 和 10.10.1.0/18 和 10.10.2.0/18 和 10.10.3.0/18 四条明细路由。

access-list 100 permit ip 10.10.0.0 0.0.0.3.0 255.255.192.0 0.0.0.0.0.0.0.0.0.0.0

10.10.0.0 0.0.0.3.0

10.10.0.0 0.0.0.3.0

00001010.00001010.00000000.00000000

00000000.00000000.00000000 11.00000000

00001010.00001010.00000000.00000000 10.10.0.0/18

00001010.00001010.00000000 01.00000000 10.10.1.0/18

00001010.00001010.00000000 01.00000000 10.10.1.0/18

00001010.00001010.00000000 10.00000000 10.10.2.0/18

00001010.00001010.00000000 11.00000000 10.10.3.0/18

利用前缀列表匹配路由： 能够匹配路由条目的网段标识部分，还能够匹配路由条目的掩码部分。书写起来很方便，扩展起来也很方便。

ip prefix-list <name> <permit/deny> A.B.C.D./length ge X le Y

A.B.C.D: 网段标识的部分

length: 类似于通配符，/n 则表示网段标识的前面几个bits固定不便。

ge: 路由条目的掩码最小长度

le: 路由条目的掩码的最大长度

如果不写ge,le,则ge=le=length

```
R4#show ip prefix-list 检查前缀列表. 例: 路由表中存在四条明细路由:  10.10.0.0/24 10.10.1.0/24 10.10.2.0/24 10.10.3.0/24 如果只能够使用前缀列表要求匹配以上四条明细路由. ip prefix-list A permit 10.10.0.0/22 ge
```

如果不写ge,则ge = length 如果不写le,则le = 32. ge 不可以小于length 路由表中存在四条明细路由: 10.10.0.0/16 10.10.0.0/18 10.10.0.0/20 10.10.0.0/22 如果只能够使用扩展的访问控制列表要求匹配上10.10.0.0/18明细路由. ip prefix-list A permit 10.10.0.0/18 ip prefix-list A permit 0.0.0.0/1 ge

8 le 8 匹配了什么路由? 所有的A类主类路由. 0000000.0000000.0000000.0000000 0.0.0.0/8 - 1.0.0.0/8 - 127.0.0.0/8 ip prefix-list A permit 0.0.0.0/1 le 32 匹配了什么路由? 所有的A类路由 0000000.0000000.0000000.0000000 0.0.0.0/1 - 1.0.0.0/8 - 127.255.0.0/16 - 127.255.255.0/24 127.255.255.255/32 127.255.255.255/31 127.255.255.255/30 127.255.255.255/29 ip prefix-list A permit 0.0.0.0/8 le 32 匹配了什么路由? 所有的路由 0000000.0000000.0000000.0000000 0.0.0.0/9 - 255.255.255.255/32 ip prefix-list A permit 0.0.0.0/8 ge

1 le 32 匹配了什么路由? 除了默认路由以外的其它所有路由条目. 前缀列表也自带一句deny any. 默认最后会有一句ip prefix-list .deny 0.0.0.0/0 le 32 如果前缀列表需要放行其它路由,则需要补充一句ip prefix-list .permit 0.0.0.0/0 le 32 前缀列表同样按照每一个语句的序列号从小到大依次匹配调用.需要注意的是前缀列表每一个语句的序列号默认从5开始,每一个语句的序列号间隔为5. 

24 le

24 A.B.C.D: 网段标识的部分 Length: 类似于通配符,/n 则表示网段标识的前面几个bits固定不变. ge: 路由条目的掩码最小长度 le: 路由条目掩码的最大长度 如果不写ge,le,则ge=le=length 如果不写ge,则ge = length 如果不写le,则le = 32. 10.10.0.0 10.10.1.0 10.10.2.0 10.10.3.0 00001010.00001010.00000000.00000000 00001010.00001010.00000001.00000000 00001010.00001010.00000010.00000000 00001010.00001010.00000011.00000000 前缀,相同是几就是几,不同为9. ++ 00001010.00001010.00000000.00.++ 00000000

00001010.00001010.000000 00.++ 10.10.0.8/24 00001010.00001010.000000 01.++ 10.10.1.0/24 00001010.00001010.000000 10.++ 10.10.2.0/24 00001010.00001010.000000 11.++ 10.10.3.0/24

**重分布：**

当动态路由协议重分布本路由器的直连路由或静态路由进入数据库时不需要设置初始的Metric参数。

但当需要把其它动态路由协议的数据库条目引入到本动态路由协议时，需要讲究一个入乡随俗。

把其它动态路由协议的数据库条目引入本动态路由协议时需要给它设定一个初始的Metric，后续其在本协议当中传递时才能够继续计算Metric。

仅有提交到路由表的数据库条目才能够被重分布（有例外。）

分发列表基于协议的过滤（只有重分布的时候可以生效。）只能out方向。

ip access-list standard deny_100.1.1.0- 100.1.7.0

deny 100.1.0.0 0.0.7.0

permit any

router eigrp 100

EIGRP.

EIGRP时，调用ACL做过滤

**EIGRP的认证**

可以在EIGRP的路由器接口上开启认证，此后从该接口发送出去的EIGRP数据包都将携带接口的认证信息，并且从该接口收到的数据包必须携带认证信息，且认证信息通过才能够接收该EIGRP数据包。

**RIP的认证方式：**

**明文认证：**

设备发送动态路由协议的数据包时只发送接口所有Key当中KeyID最小的密钥，并且在发送时 不携带KeyID

**例如：**

接口当中存在key1 

= ccie key2 

= ccnp.

**在发送时仅发送：**

//由于明文认证，发送时直接发送明文。

接收方将对方Key值与自己密钥库的密钥进行一一比对，只要有一个对得上号则认证成功，可以接收对方的消息。

**MD5认证：**

设备发送动态路由协议的数据包时只发送接口所有的Key当中KeyID最小的密钥，并且在发送时 携带KeyID

例如

接口当中存在key1 

= ccie key2 

= ccnp.

在发送时仅发送： key1=ccie

//由于MD5加密认证，发送时会进行MD5加密

接收方将对方KeyID所对应的密钥与自己密钥库当中相同KeyID的密钥进行比对，如果密钥信息相同，则通过认证。

接收方将对方KeyID所对应的密钥与自己密钥库当中相同KeyID的密钥进行比对，如果密钥信息不同，则不通过认证，不接收消息。

如果对方的KeyID在自己的密钥库当中不存在，例如对方发送了Key1，自己没有Key1，则向上查找是否存在Key2?Key3?key4？，直接将对方的KeyID对应的密钥信息与自己密钥库当中比Key1大的KeyID进行比较，密钥信息相同则通过认证，密钥信息不同则不通过认证。

EIGRP仅支持MD5认证

**MD5认证：**

设备发送动态路由协议的数据包时只发送接口所有的Key当中KeyID最小的密钥，并且在发送时 携带KeyID

例如

接口当中存在key1 

= ccie key2 

= ccnp. 在发送时仅发送： key1=ccie //由于MD5加密认证，发送时会进行MD5加密

接收方将对方KeyID所对应的密钥与自己密钥库当中相同KeyID的密钥进行比对，如果密钥信息相同，则通过认证。

接收方将对方KeyID所对应的密钥与自己密钥库当中相同KeyID的密钥进行比对，如果密钥信息不同，则不通过认证，不接收消息。

接收方收到了对方的Key时，如果对方的KeyID在自己的密钥库当中不存在，则直接不比对，不接受对方的消息。

**开启EIGRP认证的方式：**

在路由器当中配置密钥库。

```
R2(config)#key chain EIGRP_Key_Store
```

1. 
R2(config-keychain)#key 1 //创建Key1 
R2(config-keychain-key)#key-string cisco //设定密钥为cisco 
R2#show key chain //展示密钥库，哪怕空格也能看出来。 - 路由器的接口下设定EIGRP认证的模式 
R2(config)#interface g0/1 
R2(config-if)#ip authentication mode eigrp 100 md5 //针对于EIGRP100进程开启MD5认证。 - 路由器的接口下设定EIGRP认证使用的密钥库。 
R2(config-if)#ip authentication key-chain eigrp 100 EIGRP_Key_Store //调用EIGRP密钥库。

**修改EIGRP路由条目管理距离的方式：**

使用命令：Distance

使用格式：Distance<管理距离>

使用条件：EIGRP仅能够针对于内部路由修改管理距离，无法针对于外部路由调整管理距离。（但是更改全局可以修改。）

**[代码框内容]**

text

1. R2(config)#ip access-list standard EIGRP_DISTANCE            //创建标准ACL
2. R2(config-std-nacl)#permit 10.10.3.0                        //匹配10.10.3.0的路由
3. R2(config-std-nacl)#exit
4. R2(config)#router eigrp 100
5. R2(config-router)#distance 121 1.1.24.4 0.0.0.0 EIGRP_DISTANCE //针对于1.1.24.4通告的ACL匹配的路由调整管理距离121.
6. R2(config-router)#distance eigrp <internal distance> <external distance> //可以直接修改整个EIGRP进程的内外部路由条目管理距离(非常危险)

**[代码框内容]**

text

1 ip route 0.0.0.0 0.0.0.0 null 0                   //写一条默认路由指向null 0

2 ip prefix-list DEF permit 0.0.0.0/0               //利用前缀列表匹配上默认路由

3 route-map LMAP permit 10                         //创建名为LMAP的route-map指定行为是允许

4 match ip address prefix-list DEF                  //匹配上DEF的前缀列表

5 router eigrp 99

6 redistribute static                              //将静态路由重分布引入到数据库。

7 eigrp stub static leak-map LMAP                  //配置为边界路由器并且仅通告自己的EIGRP数据库中的静态路由，且仅通告Leak-map所匹配允许的静态路由

```
R2#terminal length 0
```

```
R2#show running-config
```

---
