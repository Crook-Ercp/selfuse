# 三、BGP 专题

> 来源：WOLF-LAB CCNP 课堂笔记（Day 1 ~ 57）· 整理版 v2 · 原文档《CCNP 上课笔记 v2》第 3 专题 / 共 6 个专题
> 边界网关协议

## 📑 本册目录

- [Day 23-24：BGP引入,BGP建立邻居的配置方式,BGP建立邻居的过程,包类型,BGP Router-ID](#day-1)
- [Day 25：BGP发起TCP连接的顺序 · 路由宣告 · BGP防环机制 · 最优路由的行为 · 成为最优的条件](#day-2)
- [Day 26：联邦,路由反射器,BGP清理进程的方式](#day-3)
- [Day 27：BGP路由条目属性的分类,团体属性,Backdoor](#day-4)
- [Day 28-29：BGP的路由聚合,BGP的AS-Path属性,Local-Preference](#day-5)
- [Day 30：BGP的十三条选路原则(上)](#day-6)
- [Day 30-31：BGP 的十三条选路原则（完整版）](#day-7)
- [Day 31-32：BGP综合实验中补充知识](#day-8)
- [Day 33：peer-group,listen range,address-family,BGP路由惩罚](#day-9)
- [Day 34：BGP的重分布专题](#day-10)
- [Day 35：PBR（Policy-Based Routing，策略路由）](#day-11)

---

<a id="day-1"></a>

## Day 23-24：BGP引入,BGP建立邻居的配置方式,BGP建立邻居的过程,包类型,BGP Router-ID

用AS号来区分和标识每一个自治系统

<1-65535> 早期16bitsAS号的范围。<1-64511> 公有的AS号<64512-65535> 私有的AS号最后的1824个AS号是私有AS号。<1-4294967295> 现如今AS号已经可以使用32bits来表示。当然显示的时候，AS号可以写成 例如： AS号为65536可以写成1.1

BGP(Border Gateway protocol)边界网关路由协议：

路径矢量路由协议，或称之为高级的距离矢量动态路由协议。

BGP基于TCP传输协议用于建立邻居关系，只能够使用单播建立BGP邻居关系，对应的TCP传输协议端口号179号端口。

**BGP引I入了的表项：**

邻居表：BGP邻居（neighbor）关系也被称之为BGP的对等体（peers）关系。

**数据库表（BGP表）：**

BGP有两种邻居关系

**EBGP邻居：**

不同AS之间的路由器建立起来的BGP邻居关系就是EBGP邻居关系。

**IBGP邻居：**

相同AS的路由器建立起来的BGP邻居关系就是IBGP邻居关系。

BGP的运行方式（建立邻居方式）

**BGP的源检测**

BGP中neighbor命令行的作用

本路由器将会主动向neighbor命令指定的地址发送TCP链接请求。

本路由器只接收neighbor命令指定的地址向自己发送的TCP链接请求。

**EBGP邻居建立邻居的运行方式：**

**通过直连建立EBGP邻居的运行方式：**

```
R1(config)#router bgp 100 
R1(config-router)#neighbor 1.1.12.2 remote-as 200 
R2(config)#router bgp 200 
R2(config-router)#neighbor 1.1.12.1 remote-as 100
```

**通过非直连建立EBGP邻居的运行方式：**

```
R1(config)#router bgp 100
R1(config-router)#neighbor 10.10.2.2 remote-as 200
R1(config-router)#neighbor 10.10.2.2 update-source loopback0
R1(config-router)#neighbor 10.10.2.2 ebgp-multihop 2/disable-connected-check //关注直连检测。
R2(config)#router bgp 200
R2(config-router)#neighbor 10.10.1.1 remote-as 100
R2(config-router)#neighbor 10.10.1.1 update-source loopback0
R2(config-router)#neighbor 10.10.1.1 ebgp-multihop 2/disable-connected-check //关注直连检测。
```

**EBGP邻居的直连检测**

EBGP建立邻居关系默认TTL=1. //默认情况下EBGP建立邻居需要直连建立，默认的TTL设定为1。

当需要建立EBGP邻居，BGP检测到neighbor所指向的目的IP地址不是本路由器的直连路由对应的目的地址，路由器不知道TTL=1是否可以将该BGP的TCP链接请求发送给对方，因此“开援”，既然发送这个TCP的链接请求不一定能够发给对面，那就不发了。

**关闭直连检测方式：**

直接关闭直连检测。 （TTL=1但是路由器可以发送TCP）

更改EBGP建立邻居时的TTL跳数。（TTL 

≥

2

≥2 既能够关闭直连检测。）R1(config-router)#neighbor 10.10.1.2.2 ebgp-multihop 2如果不设置TTL直接回车，则TTL=255。

**IBGP邻居建立邻居的运行方式：**

IBGP建立邻居关系默认TTL=255。

**通过直连建立IBGP邻居的运行方式：**

```
R1(config)#router bgp 100 //创建BGP进程。
R1(config-router)#neighbor 1.1.12.2 remote-as 100 //指定单播的BGP邻居关系以及对方AS号
R2(config)#router bgp 100 //创建BGP进程。
R2(config-router)#neighbor 1.1.12.1 remote-as 100 //指定单播的BGP邻居关系以及对方AS号
```

**通过非直连建立IBGP邻居的运行方式：**

```
R1(config)#router bgp 100 //创建BGP进程。
R1(config-router)#neighbor 10.10.2.2 remote-as 100 //指定单播的BGP邻居关系以及对方AS号
R1(config-router)#neighbor 10.10.2.2 update-source loopback0 //指定向对方发送TCP链接的源地址（更新源）
R2(config)#router bgp 100 //创建BGP进程。
R2(config-router)#neighbor 10.10.1.1 remote-as 100 //指定单播的BGP邻居关系以及对方AS号
R2(config-router)#neighbor 10.10.1.1 update-source loopback0 //指定向对方发送TCP链接的源地址（更新源）
R1#show ip bgp neighbors //查看BGP邻居关系（不常用）（详细）
R1#show ip bgp summary //查看BGP邻居关系（★★★★★）
```

```
R1#show ip bgp neighbors
```

```
R1#show ip bgp summary
```

```
R1#show ip bgp summary
```

text[[125, - 420, 476, 430]]

BGP router identifier 10.10.1.1, local AS number 100

BGP table version is 1, main routing table version 1

Neighbor

10.10.2.2
7 7 7 7 7

I0LE:指定了BGPneighbor地址，但是没有去往neighbor的路由，发送不了TCP链接请求，或者发送了TCP链接但是为得到相应。

Connect：路由器尝试向对方发送TCP链接请求，希望建立BGP邻居关系。

Active：TCP链接建立失败，将会处于Active状态。之后又会回到IDLE，然后尝试再次进入connect，再一次发送TCP希望建立邻居，如果又失败又会回到Active。

OpenSent：互相之间交换Open消息，对比消息当中的内容判断双方是否可以建立BGP邻居关系。

OpenConfirm：双方交换完成Open消息并确保Open消息中的内容无误，即可进入OpenConfirm。开始互相之间交换各自的第一个Keepalive。

Established：当双方互相之间交换确认了keepalive消息之后，开始发送Update消息，交换BGP的数据库条目。交换完成之后则正式建立成功BGP邻居。

**BGP包类型**

Open：包含了BGP路由器的AS号，Router-ID，Hold时间以及自身BGP的能力，通过对比Open消息判断是否能够建立邻居关系。

KeepAlive：保活消息，BGP建立邻居之后会每隔60s发送一次keepalive，来维持BGP的邻居关系。

update：包含了BGP的路由条目更新。

notification：当BGP的邻居状态故障或异常会发送警告消息。

BGP没有ACK消息，但是也有确认方式，发送的任何BGP数据包都会有TCP传输协议的ACK做出确认。

BGP的Router-id与OSPF相同：

**自动选举：**

如果没有loopback接口则选择最大的物理接口地址作为BGProuter-ID

如果有loopback接口则选择最大的loopback接口地址作为BGPRouter-ID

**手工指定：**

手工指定BGP的Router-ID。 手工指定>自动选举

```
R1(config)#router bgp 100
```

```
R1(config-router)#bgp router-id 1.1.1.1
```

> 💡 手工指定BGP的Router-ID。

<a id="day-2"></a>

## Day 25：BGP发起TCP连接的顺序 · 路由宣告 · BGP防环机制 · 最优路由的行为 · 成为最优的条件

当BGP的邻居关系进入IDLE状态时，路由器将会主动开启一个“Open active delayed”，（≤35000S），并开始倒计时，倒计时结束即可进入Connect状态并发起TCP连接。

Active Delay小的一方优先结束倒计时，优先发送TCP连接请求。

默认路由不能够作为BGP发送连接请求使用的路由条目。如果需要非直连建立BGP邻居关系，则路由表中能够使用明细路由

默认路由不能够作为主动发送TCP连接的那一方，可以回复TCP连接请求。

**BGP的路由宣告：**

我们不生产路由，我们只是路由条目的搬运工——BGP（摘自农夫山泉）

BGP可以直接将路由表中存在的（直连路由/EIGRP路由/OSPF路由/其它BGP的路由/...）路由表里有的路由（主机路由除外），宣告进入到BGP的数据库当没有开启自动汇总时，宣告路由进入BGP数据库：

使用Network命令匹配路由表中路由条目的网络号及掩码完全一致，即可将路由条目宣告进入到BGP的数据库。

Router BGP XX

Network <Network number> mask <Mask>

```
R1#show ip bgp
```

> 💡 查看BGP表（BGP数据库）

可以使用重分布，能够将路由表中当前明细的路由条目都重分布进入BGP数据库

Router bgp XX

redistribute <protocol>

如果开启了自动汇总，宣告路由进入BGP数据库：

使用Network命令匹配路由表中路由条目的网络号及掩码完全一致，即可将路由条目宣告进入到BGP的数据库。

使用network命令匹配路由表中路由条目中的主类路由网络号及掩码完全一致，则可以宣告路由条目中的主类路由进入数据库。

可以使用重分布将明细路由的主类路由重分布引入BGP数据库

**BGP针对于最优路由的行为：**

只有最优的BGP路由条目可以提交到路由表

只会通告数据库当中的最优路由给自己的BGP邻居。

**BGP最优路由的条件：**

BGP的入向策略允许的BGP路由。

下一跳可达的路由。

BGP的十三条选路原则选择出的路由。

如果开启了BGP同步，则满足同步条件的路由可以成为最优路由（特殊的BGP最优路由选举方式）

**BGP的路由条目传递：**

EBGP之间传递路由条目下一跳改变

**BGP路由管理距离20**

IBGP之间传递路由条目下一跳不变（...）

IBGP路由管理距离280.

router bgp XX

neighbor a.b.c.d next-hop-self

//向邻居通告路由条目时将路由的下一跳改成自己

只需要在边界路由器上敲。

**解决路由黑洞的方式：**

拉物理线路，（可以，但仅限于对接的AS熟练少可以使用。）

重分布（可以使得路由黑洞有路由，但是会导致BGP路由丢失属性）

IBGP全互联。

以上三个可以用，不是最好的方式。

联邦

**绕开IBGP水平分割**

**路由反射器**

**关闭IBGP水平分割**

MPLS(MPLS VPN)

不走水平分割。

当路由器从IBGP邻居收到的路由条目不会再通告给自己的其它IBGP邻居

**AS-Path属性**

当BGP路由条目离开当前AS时，将会在BGP路由条目当中添加AS-Path属性增添当前离开的AS号码。

当路由器收到了BGP路由条目时，一旦当前路由条目的AS-Path属性中包含了自己的AS号，则不接受该路由条目。

<a id="day-3"></a>

## Day 26：联邦,路由反射器,BGP清理进程的方式

**搞定IBGP水平分割**

联邦

绕开了IBGP的水平分割

IBGP水平分割：从IBGP邻居收到的路由不会再传递给IBGP邻居。

在同一个AS内部建立EBGP邻居关系。

router bgp xxx

bgp confederation identifier XXX

//指定本路由器属于的联邦的AS。

当联邦当中的路由器需要建立EBGP邻居关系时，使用大范围的AS去建立EBGP邻居关系。

当联邦当中的路由器需要建立IBGP邻居关系时，使用小范围的AS去建立IBGP邻居关系。

router bgp xxx

bgp confederation peers 64523

//指定本联邦当中的EBGP邻居AS号。

当需要与联邦内部指定的小的AS建立EBGP邻居关系时将会使用小范围的AS去建立。

联邦当中小范围的AS的路由器数量≤2。

**路由反射器**

关闭了IBGP水平分割

可以使得一台运行了BGP的路由器成为BGP的路由反射器。

路由反射器将会关闭自己的IBGP水平分割

虽然关闭了水平分割，但是路由反射器的BGP路由器还是存在BGP路由条目传递的激励机制。

一台路由反射器至少有一台客户端（将路由器配置为路由反射器时必须为其指定至少一个客户端。）

非非不能传：从非客户端的IBGP邻居收到的BGP路由条目不能够传递给其它的非客户端的IBGP邻居。

```
R3(config)#router bgp 234
```

```
R3(config-router)#neighbor 10.10.2.2 router-reflector-client
```

经过BGP路由反射器反射过的BGP路由条目，路由反射器将会在路由条目的属性当中自动插入originator字段和cluster list字段

Originator：表示该BGP路由条目经过路由反射器反射之前，该IBGP路由条目通告路由器的BGP Router-ID。

当BGP路由器收到的BGP路由条目的属性当中Originator字段出现了自己的BGP Router-id，表示该路由是自己传递出去的路由，将会丢弃该路由

Cluster list：当路由器反射器反射了该BGP路由条目时，将会在该路由条目的属性当中插入自己的BGP Router-ID进入Cluster-list ID字段，表示该

BGP路由经过自己反射过了。

当BGP路由器收到的BGP路由条目属性当观众Cluster list字段包含了自己的BGP Router-ID，则丢弃该路由，不接受。

**BGP 清理进程的方式**

硬清

直接断开邻居关系，重新建立邻居，重新交换路由。

clear ip bgp x

clear ip bgp 10.10.3.3

//清理所有的BGP邻居关系（慎用）

//重置某一个邻居关系。

软清

BGP是触发更新，只要BGP的路由条目没有发生过变更或故障，就不会发送update消息进行路由条目更新。

路由器针对于路由条目实施策略之后没有路由条目更新会导致策略没有生效。

```
R2(config)#access-list 1 deny 1.1.1.0
```

```
R2(config)#access-list 1 permit any
```

```
R2(config)#router bgp 234
```

```
R2(config-router)#neighbor 10.10.3.3 distribute-list 1 out
```

通告的BGP路由做过滤。

```
R2(config-router)#
```

clear ip bgp * soft out

**//出方向软清**

路由器会发送一个路由刷新通告，之后会专门发送BGP的Update消息更新通告自己的BGP数据库条目。

clear ip bgp * soft in

**//入方向软清**

路由器会发送一个路由刷新请求消息，收到该消息的邻居将会回复路由条目刷新通告，并且回复Update通告BGP的数据库条目。

clear ip bgp * soft

//双方向软清=in+out。

<a id="day-4"></a>

## Day 27：BGP路由条目属性的分类,团体属性,Backdoor

公认强制属性：AS-Path Next-hop Origin Code （通告BGP路由条目时一定会携带在路由条目当中的属性。） 公认自宽属性：Local Preference（EBGP之间传递路由不携带该属性，IBGP之间传递路由携带该属性。） 可选可传递属性：团体属性（Community） 可选非传递属性：MED

**团体属性：**

使得BGP路由器可以控制BGP路由条目的传递范围。

公有团体属性：（使用设备已经预定好的团体属性进行设置，按照系统的设定规定了路由条目的传递范围）

Internet：BGP路由没有任何的传递范围限制。

no-export：该BGP路由条目不会传递出路由器所在的AS。（如果存在联邦的环境，该BGP路由不会传递出大的AS）

no-advertise：该BGP路由条目不会传递给任何的BGP邻居

local-as：该BGP路由条目不会传递出路由器所在的AS。（如果存在联邦的环境，该BGP路由不会传递出小的AS）

> 图片内容：配置命令

```
R1(config)#ip prefix-list 100 permit 100.1.1.0/24
R1(config)#ip prefix-list 101 permit 100.1.1.0/24
R1(config)#ip prefix-list 102 permit 100.1.2.0/24
R1(config)#ip prefix-list 103 permit 100.1.3.0/24 //使用前缀列表匹配上需要设置团体属性的路由。
R1(config)#route-map COM permit 10
R1(config-route-map)#match ip address prefix-list 100
R1(config-route-map)#set community internet
R1(config-route-map)#exit
R1(config)#route-map COM permit 20
R1(config-route-map)#match ip address prefix-list 101
R1(config-route-map)#set community no-export
R1(config-route-map)#exit
R1(config)#route-map COM permit 30
R1(config-route-map)#match ip address prefix-list 102
R1(config-route-map)#set community no-advertise
R1(config-route-map)#exit
R1(config)#route-map COM permit 40
R1(config-route-map)#match ip address prefix-list 103
R1(config-route-map)#set community local-as
R1(config-route-map)#exit
R1(config)#router bgp 100
R1(config-router)#neighbor 192.168.12.2 route-map COM out //针对于匹配的路由设定团体属性。
```

> 💡 向外通告路由条目时调用route-map

路由器在向外通告BGP路由条目时默认不会携带团体属性，哪怕设置了团体属性也无用。

```
R1(config-router)#neighbor 192.168.12.2 send-community
```

> 💡 使得路由器向外通告路由条目时允许携带团体属性通告。

私有的团体属性：（可以人为给予路由条目特定的团体属性并利用该团体属性进行过滤。）

类似于EIGRP，OSPF当中的Tag值。

BGP当中没有Tag值这个属性，取而代之的是私有团体属性。

如果需要针对于私有团体属性过滤路由，需要使用团体属性列表匹配私有团体属性并用于调用。

```
R4(config)#ip community-list 1 permit 100 条目。
```

```
R4(config)#route-map R3- R4 deny 10 deny
```

```
R4(config-route-map)#match community 1
```

```
R4(config)# route-map R3- R4 permit 20
```

```
R4(config-route-map)#exit
```

```
R4(config)#router bgp 64544
```

```
R4(config-router)#neighbor 18.10.3.3 route-map R3- R4 in 调用route-map.
```

```
R4(config)#ip community-list 1 permit 100 200 能匹配。
```

```
R4(config)#ip community-list 1 permit 100
```

上.

backdoor

当通过非直连建立EBGP邻居关系时，千万不要将建立邻居所使用的接口对应的路由条目宣告进入BGP，容易造成递归成环以及邻居联动问题。

Network a.b.c.d mask x.x.x.x backdoor //network宣告路由表中的EBGP路由条目可以将其管理距离设置为IBGP路由的管理距离200。（受害者上敲。）

> 图片内容：WOLF-LAB 网络技术实验室 网络工程师培训系列课程 

<a id="day-5"></a>

## Day 28-29：BGP的路由聚合,BGP的AS-Path属性,Local-Preference

1 R2: 2 ip prefix-list 10.6 seq 5 permit 10.10.6.0/24 //使用前缀列表匹配路由 3 route-map R2- R1 permit 10 //创建Route-map工具 4 match ip address prefix-list 10.6 //匹配上对应的路由 5 set as-path prepend 123 456 //设置添加的AS-Path属性的AS号 6 router bgp 23 //进入BGP进程 7 neighbor 1.1.12.1 route-map R2- R1 out //针对于邻居给自己的路由调用route-map工具 做路由策略

当在BGP的出行方向调整AS-Path属性，添加AS号时，将会在原有最后一个经过的AS号码的右侧添加AS号。

```
R1#show ip bgp
```

\*> 10.10.6.0/24 1.1.12.2

812345623（最后一个经过的AS）123456680i

> 图片内容：配置命令

**R2:**

access-list 1 permit 10.10.2.0

access-list 2 permit 6.6.6.0

route-map R2-R1 permit 10

match ip address 1

set as-path prepend 456

route-map R2-R1 permit 20

match ip address 2

set as-path prepend last-as 5 //将该路由条目AS-path属性中最右侧的AS号复制5次。

route-map R2-R1 permit 30

router bgp 23

neighbor 1.1.12.1 route-map R2-R1 out

默认情况下，当把BGP路由重分布引入到IGP协议时，会将BGP路由最左侧的AS-Path属性号码作为Tag写入到重分布以后的IGP路由数据库条目当中。

> 图片内容：配置命令

route-map AS-PATH permit 10

set as-path tag //将IGP路由条目的tag作为BGP的AS-Path属性

router bgp 145

redistribute eigrp 145 route-map AS-PATH //将IGP路由引入到BGP时，将IGP路由的tag作为BGP的AS-Path属性。

Local-Preference（本地优先级）

公认自觉属性。（EBGP之间传递路由不携带本地优先级属性。IBGP之间传递路由携带本地优先级属性）

当路由器宣告路由条目进入BGP表时，默认BGP路由条目的本地优先级为100。（选择路由器设定的本地优先级数值默认100）

当路由器收到BGP路由条目时，发现该路由没有本地优先级属性，则默认设置该BGP路由条目的本地优先级为100。（选择路由器设定的本地优先级数值默认100）

告知本AS内部的设备访问目的网段对应的出行路径。（告知本AS的所有设备从哪个方向离开去访问目的网段。）

当需要通过本地优先级选举最优的BGP路由条目时，优选本地优先级属性值更大的路由条目作为最优。

```
R1(config)#router bgp 145
```

```
R1(config-router)#bgp default local-preference xx
```

> 💡 通过该命令可以修改路由器默认的本地优先级数值（默认=100）

该参数针对于所有的EBGP路由条目以及本路由器宣告的路由条目全部生效，作用范围很大。

可以使用route-map工具针对于路由条目调整本地优先级。

不可以在EBGP的出行方向使用route-map调整路由条目的本地优先级，设置了本地优先级值是向EBGP邻居通告根本不携带本地优先级属性。

> 图片内容：配置命令

access-list 1 permit 10.10.2.0

route-map R2-R1 permit 10

match ip address 1

set local-preference 200

route-map R2-R1 permit 20

router bgp 145

neighbor 1.1.12.2 route-map R2-R1 in

可以在EBGP邻居关系的入方向以及IBGP的邻居的入方向和出方向都能够调用修改路由条目的本地优先级。

<a id="day-6"></a>

## Day 30：BGP的十三条选路原则(上)

默认情况下，针对某一个BGP路由，路由器会先认为其第一个转发路径的路由条目为最优路由，之后将会使得该路径的BGP路由与下一条路径的路由条目进行比较，胜出者继续与之后的路径路由条目进行比较，最终选择出最优路由。

默认情况下，BGP针对某一个路由条目，从不同路径收到该路由时，将会按照其接收的顺序来先后排列，按照从新到旧来排列。

1、优选Weight值最大的BGP路由条目

Weight值仅本地有效 不会向任何BGP邻居通告weight值属性。 不可以在BGP的出口内挂载route-map修改weight值属性。 当从BGP邻居收到的BGP路由没有weight属性时，默认其weight 

0

=0 。 当宣告路由条目进入自己的BGP表时，默认BGP的Weight=32768。 始终选择自己宣告的路由条目作为最优。 是最快修改本地路由器针对于最优路由选举的方式。 只能够在EBGP的入方向或IBGP的入方向设定BGP路由条目的Weight。

> 图片内容：配置命令

```
R4(config)#access-list 1 permit 101.1.1.0
R4(config)#route-map R5-R4 permit 10
R4(config-route-map)#match ip address 1
R4(config-route-map)#set weight 666
R4(config-route-map)#exit
R4(config)#route-map R5-R4 permit 20
R4(config-route-map)#exit
R4(config)#router bgp 234
R4(config-router)#neighbor 10.10.5.5 route-map R5-R4 in //可以在入方向挂载route-map调整weight值属性。
R4(config-router)#end
```

2、优选本地优先级最大的路由条目

公认自宽属性。（EBGP之间传递路由不携带本地优先级属性，IBGP之间传递路由携带本地优先级属性）

当路由器宣告路由条目进入BGP表时，默认BGP路由条目的本地优先级为100。（选择路由器设定的本地优先级数值默认100）

当路由器收到BGP路由条目时，发现该路由没有本地优先级属性，则默认设置该BGP路由条目的本地优先级为100。（选择路由器设定的本地优先级数值默认100）告知本AS内部的设备访问目的网段对应的出方向路径。（告知本AS的所有设备从哪个方向离开去访问目的网段。）

当需要通过本地优先级选举最优的BGP路由条目时，优选本地优先级属性值更大的路由条目作为最优。

```
R1(config)#router bgp 145 
R1(config-router)#bgp default local-preference xx //通过该命令可以修改路由器默认的本地优先级数值（默认=100）该参数针对于所有的EBGP路由条目以及本路由器宣告的路由条目全部生效，作用范围很大。可以使用route-map工具针对于路由条目调整本地优先级。
```

可以使用route-map工具针对于路由条目调整本地优先级。

不可以在EBGP的出口内使用route-map调整路由条目的本地优先级，设置了本地优先级但是向EBGP邻居通告根本不携带本地优先级属性。

> 图片内容：配置命令

access-list 1 permit 10.10.2.0

route-map R2-R1 permit 10

match ip address 1

set local-preference 200

route-map R2-R1 permit 20

router bgp 145

neighbor 1.1.12.2 route-map R2-R1 in

可以在EBGP邻居关系的入方向以及IBGP的邻居的入方向和出方向都能够调用修改路由条目的本地优先级。

BGP的十三条选路原则，只有以上两条选路原则是越大越优先，其余的路选原则都是小的或者短的优先。

3、优选本地起源的BGP路由条目 （自己宣告的路由优先于从其它人那学习到的路由。）

自己宣告的BGP路由优先于从邻居学习到的BGP路由

自己network引入的BGP路由

自己重分布引入的BGP路由

**自己聚合产生的BGP路由**

Network > redistribute > aggregate

4、优选AS-Path属性长度最短的路由

AS-Path属性是EBGP之间的防环机制

当路由条目离开本AS时，将会在AS-Path属性当中插入自己的AS号进入属性当中。

当收到BGP路由条目时，如果AS-Path属性中包含了自己的AS号，则拒绝该路由条目进入自己的BGP表。

当路由聚合不同AS的BGP路由条目时，如果只聚合正常的AS号，不考虑联邦，将会产生（的AS-Path属性，称之为as-set当路由聚合不同AS的BGP路由条目时，如果聚合联邦的AS号，则会产生（的AS-Path属性。

BGP会优选AS-Path当中属性长度最短的路由（最短=AS-Path属性中AS号码的数量最少的路由条目）由BGP路由聚合产生的（AS-SET的AS-Path属性，不论（中有多少个AS号，整个AS-SET统计数量为1由联邦以及联邦聚合产生的（AS-path属性，不论（中有多少个AS号，都不计数，统计为0AS-Path的属性，当添加AS号时，默认情况下将会在原有AS号的左侧添加，可以通过该顺序得出接口，路由条目AS-Path属性的最右侧AS号是BGP路由条目源头所在的AS，路由条目AS-Path属性最左侧的AS号是BGP路由条目所经过的最后一个AS。

可以利用Route-map工具调整BGP路由条目的AS-Path属性。只能够在EBGP邻居关系之间调整AS-Path属性号码。IBGP之间不能够调整AS-Path属性。一般情况下添加AS-Path属性号码时，添加自己的AS号。

只能够添加BGP路由条目的AS号，不能减去AS号码。

> 图片内容：配置命令

**R1:**

ip prefix-list 10.6 seq 5 permit 10.10.6.0/24 //使用前缀列表匹配路由

route-map R2-R1 permit 10 //创建Route-map工具

match ip address prefix-list 10.6 //匹配上对应的路由

set as-path prepend 123 456 //设置添加的AS-Path属性的AS号

router bgp 145 //进入BGP进程

neighbor 1.1.12.2 route-map R2-R1 in //针对于邻居给自己的路由调用route-map工具做路由策略

当在BGP的入方向调整AS-Path属性，添加AS号时，将会在原有最后一个经过的AS号码的左侧添加AS号。

> 图片内容：R1#show ip bgp

*> 10.10.6.0/24 1.1.12.2 0 123 456 23(最后一个经过的AS) 600 i

> 图片内容：配置命令

**R2:**

ip prefix-list 10.6 seq 5 permit 10.10.6.0/24 //使用前缀列表匹配路由

route-map R2-R1 permit 10 //创建Route-map工具

match ip address prefix-list 10.6 //匹配上对应的路由

set as-path prepend 123 456 //设置添加的AS-Path属性的AS号

router bgp 23 //进入BGP进程

neighbor 1.1.12.1 route-map R2-R1 out //针对于邻居给自己的路由调用route-map工具做路由策略

**> 图片内容：**

当在BGP的出方向调整AS-Path属性，添加AS号时，将会在原有最后一个经过的AS号码的右侧添加AS号...

```
R1#show ip bgp
```

*> 10.10.6.0/24 1.1.12.2 0 123 456 23(最后一个经过的AS) 123 456 600 i

> 图片内容：配置命令

**R2:**

access-list 1 permit 10.10.2.0

access-list 2 permit 6.6.6.0

route-map R2-R1 permit 10

match ip address 1

set as-path prepend 456

route-map R2-R1 permit 20

match ip address 2

set as-path prepend last-as 5次. //将该路由条目AS-path属性中最右侧的AS号复制5次。

route-map R2-R1 permit 30

router bgp 23

neighbor 1.1.12.1 route-map R2-R1 out

默认情况下，当把BGP路由重分布引入到IGP协议时，会将BGP路由最左侧的AS-Path属性号码作为Tag写入到重分布以后的IGP路由数据库条目当中。

> 图片内容：配置命令

route-map AS-PATH permit 10

set as-path tag //将IGP路由条目的tag作为BGP的AS-Path属性

router bgp 145

redistribute eigrp 145 route-map AS-PATH //将IGP路由引入到BGP时，将IGP路由的tag作为BGP的AS-Path属性。

neighbor xxxx allowas-in <num> //打破 AS-Path的防环机制，可以允许自己的AS号在BGP路由当中出现N次

bgp bestpath as-path ignore //可以使用该命令跳过AS-Path属性的比较。

5、优选起源类型最小的路由条目

IGP //表明该BGP路由条目是通过Network命令引入的BGP路由。

incomplete //表明该BGP路由条目是通过重分布引入的BGP路由

EGP //表明该BGP路由条目是BGP的前身EGP路由协议引入的路由。（已被淘汰，可以不用在意）

```
R3(config)#route-map RED permit 10 2
R3(config-route-map)#match interface Loopback0 3
R3(config-route-map)#set origin igp 4
R3(config-route-map)#exit 5
R3(config-route-map)#exit 6
R3(config-route)#redistribute connected route-map RED 7
R2(config)#route-map ORI permit 10 8
R2(config-route-map)#set origin incomplete 9
R2(config-route-map)#exit 10
R2(config)#router bgp 23 11
R2(config-route-map)#network 10.10.2.0 mask 255.255.255.0 route-map ORI 12
R1(config)#access-list 1 permit 10.10.2.0 13
R1(config)#route-map R2- R1 permit 10 14
R1(config-route-map)#match ip address 1 15
R1(config-route-map)#set origin incomplete 16
R1(config-route-map)#exit 17
R1(config)#router bgp 145 18
R1(config-route-map)#neighbor 1.1.12.2 route-map R2- R1 in 19 6 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125 126 127 128 129 130 131 132 133 134 135 136 137 138 139 140 141 142 143 144 145 146 147 148 149 150 151 152 153 154 155 156 157 158 159 160 161 162 163 164 165 166 167 168 169 170 171 172 173 174 175 176 177 178 179 180 181 182 183 184 185 186 187 188 189 190 191 192 193 194 195 196 197 198 199 200 201 202 203 204 205 206 207 208 209 210 211 212 213 214 215 216 217 218 219 220 221 222 223 224 225 226 227 228 229 230 231 232 233 234 235 236 237 238 239 240 241 242 243 244 245 246 247 248 249 250 251 252 253 254 255 256 257 258 259 260 261 262 263 264 265 266 267 268 269 270 271 272 273 274 275 276 277 278 279 280 281 282 283 284 285 286 287 288 289 290 291 292 293 294 295 296 297 298 299 300 301 302 303 304 305 306 307 308 309 310 311 312 313 314 315 316 317 318 319 320 321 322 323 324 325 326 327 328 329 330 331 332 333 334 335 336 337 338 339 340 341 342 343 344 345 346 347 348 349 350 351 352 353 354 355 356 357 358 359 360 361 362 363 364 365 366 367 368 369 370 371 372 373 374 375 376 377 378 379 380 381 382 383 384 385 386 387 388 389 390 391 392 393 394 395 396 397 398 399 400 401 402 403 404 405 406 407 408 409 410 411 412 413 414 415 416 417 418 419 420 421 422 423 424 425 426 427 428 429 430 431 432 433 434 435 436 437 438 439 440 441 442 443 444 445 446 447 448 449 450 451 452 453 454 455 456 457 458 459 460 461 462 463 464 465 466 467 468 469 470 471 472 473 474 475 476 477 478 479 480 481 482 483 484 485 486 487 488 489 490 491 492 493 494 495 496 497 498 499 500 501 502 503 504 505 506 507 508 509 510 511 512 513 514 515 516 517 518 519 520 521 522 523 524 525 526 527 528 529 530 531 532 533 534 535 536 537 538 539 540 541 542 543 544 545 546 547 548 549 550 551 552 553 554 555 556 557 558 559 560 561 562 563 564 565 566 567 568 569 570 571 572 573 574 575 576 577 578 579 580 581 582 583 584 585 586 587 588 589 590 591 592 593 594 595 596 597 598 599 600 601 602 603 604 605 606 607 608 609 610 611 612 613 614 615 616 617 618 619 620 621 622 623 624 625 626 627 628 629 630 631 632 633 634 635 636 637 638 639 640 641 642 643 644 645 646 647 648 649 650 651 652 653 654 655 656 657 658 659 660 661 662 663 664 665 666 667 668 669 670 671 672 673 674 675 676 677 678 679 680 681 682 683 684 685 686 687 688 689 690 691 692 693 694 695 696 697 698 699 700 701 702 703 704 705 706 707 708 709 710 711 712 713 714 715 716 717 718 719 720 721 722 723 724 725 726 727 728 729 730 731 732 733 734 735 736 737 738 739 740 741 742 743 744 745 746 747 748 749 750 751 752 753 754 755 756 757 758 759 760 761 762 763 764 765 766 767 768 769 770 771 772 773 774 775 776 777 778 779 780 781 782 783 784 785 786 787 788 789 790 791 792 793 794 795 796 797 798 799 800 801 802 803 804 805 806 807 808 809 810 811 812 813 814 815 816 817 818 819 820 821 822 823 824 825 826 827 828 829 830 831 832 833 834 835 836 837 838 839 840 841 842 843 844 845 846 847 848 849 850 851 852 853 854 855 856 857 858 859 860 861 862 863 864 865 866 867 868 869 870 871 872 873 874 875 876 877 878 879 880 881 882 883 884 885 886 887 888 889 890 891 892 893 894 895 896 897 898 899 900 901 902 903 904 905 906 907 908 909 910 911 912 913 914 915 916 917 918 919 920 921 922 923 924 925 926 927 928 929 930 931 932 933 934 935 936 937 938 939 940 941 942 943 944 945 946 947 948 949 950 951 952 953 954 955 956 957 958 959 960 961 962 963 964 965 966 967 968 969 970 971 972 973 974 975 976 977 978 979 980 981 982 983 984 985 986 987 988 989 990 991 992 993 994 995 996 997 998 999 1000 1001 1002 1003 1004 1005 1006 1007 1008 1009 1010 1011 1012 1013 1014 1015 1016 1017 1018 1019 1020 1021 1022 1023 1024 1025 1026 1027 1028 1029 1030 1031 1032 1033 1034 1035 1036 1037 1038 1039 1040 1041 1042 1043 1044 1045 1046 1047 1048 1049 1050 1051 1052 1053 1054 1055 1056 1057 1058 1059 1060 1061 1062 1063 1064 1065 1066 1067 1068 1069 1070 1071 1072 1073 1074 1075 1076 1077 1078 1079 1080 1081 1082 1083 1084 1085 1086 1087 1088 1089 1090 1091 1092 1093 1094 1095 1096 1097 1098 1099 1100 1101 1102 1103 1104 1105 1106 1107 1108 1109 1110 1111 1112 1113 1114 1115 1116 1117 1118 1119 1120 1121 1122 1123 1124 1125 1126 1127 1128 1129 1130 1131 1132 1133 1134 1135 1136 1137 1138 1139 1140 1141 1142 1143 1144 1145 1146 1147 1148 1149 1150 1151 1152 1153 1154 1155 1156 1157 1158 1159 1160 1161 1162 1163 1164 1165 1166 1167 1168 1169 1170 1171 1172 1173 1174 1175 1176 1177 1178 1179 1180 1181 1182 1183 1184 1185 1186 1187 1188 1189 1190 1191 1192 1193 1194 1195 1196 1197 1198 1199 1200 1201 1202 1203 1204 1205 1206 1207 1208 1209 1210 1211 1212 1213 1214 1215 1216 1217 1218 1219 1220 1221 1222 1223 1224 1225 1226 1227 1228 1229 1230 1231 1232 1233 1234 1235 1236 1237 1238 1239 1240 1241 1242 1243 1244 1245 1246 1247 1248 1249 1250 1251 1252 1253 1254 1255 1256 1257 1258 1259 1260 1261 1262 1263 1264 1265 1266 1267 1268 1269 1270 1271 1272 1273 1274 1275 1276
```

1 

<a id="day-7"></a>

## Day 30-31：BGP 的十三条选路原则（完整版）

默认情况下，针对于某一个BGP路由，路由器会先认为其第一个转发路径的路由条目为最优路由，之后将会使得该路径的BGP路由与下一条路径的路由条目进行比较，胜出者继续与之后的路径路由条目进行比较，最终选择出最优路由。（BGP deterministic-med除外）

默认情况下，BGP针对于某一个路由条目，从不同路径收到该路由时，将会按照其接收的顺序来先后排列，按照从新到旧来排列。（BGP deterministic-med除外）

1、优选Weight值最大的BGP路由条目

Weight值仅本地有效 不会向任何BGP邻居通告weight值属性。不可在BGP的出行由挂载route-map修改weight值属性。当从BGP邻居收到的BGP路由没有weight属性时，默认其weight=0。当宣告路由条目进入自己的BGP表时，默认BGP的Weight=32768。始终选择自己宣告的路由条目作为最优。是最快修改本地路由器针对于最优路由选举的方式。只能够在EBGP的入方向或IBGP的入方向设定BGP路由条目的Weight。

> 图片内容：配置命令

```
R4(config)#access-list 1 permit 101.1.1.0
R4(config)#route-map R5-R4 permit 10
R4(config-route-map)#match ip address 1
R4(config-route-map)#set weight 666
R4(config-route-map)#exit
R4(config)#route-map R5-R4 permit 20
R4(config-route-map)#exit
R4(config)#router bgp 234
R4(config-router)#neighbor 10.10.5.5 route-map R5-R4 in //可以在入方向挂载route-map调整weight值属性。
R4(config-router)#end
```

2、优选本地优先级最大的路由条目

公认自宽属性。（EBGP之间传递路由不携带本地优先级属性。IBGP之间传递路由携带本地优先级属性）

当路由器宣告路由条目进入BGP表时，默认BGP路由条目的本地优先级为100。（选择路由器设定的本地优先级数值默认100）

当路由器收到BGP路由条目时，发现该路由没有本地优先级属性，则默认设置该BGP路由条目的本地优先级为180。（选择路由器设定的本地优先级数值默认180）

告知本AS内部的设备访问目的网段对应的出方向路径。（告知本AS的所有设备从哪个方向离开去访问目的网段。）

当需要通过本地优先级选举最优的BGP路由条目时，优选本地优先级属性值更大的路由条目作为最优。

```
R1(config)#router bgp 145
```

```
R1(config-router)#bgp default local-preference xx
```

> 💡 通过该命令可以修改路由器默认的本地优先级数值（默认=100）

该参数针对于所有的EBGP路由条目以及本路由器宣告的路由条目全部生效，作用范围很大。

可以使用route-map工具针对于路由条目调整本地优先级。

不可以在EBGP的出行向使用route-map调整路由条目的本地优先级，设置了本地优先级但是向EBGP邻居通告根本不携带本地优先级属性。

> 图片内容：配置命令

access-list 1 permit 10.10.2.0

route-map R2-R1 permit 10

match ip address 1

set local-preference 200

route-map R2-R1 permit 20

router bgp 145

neighbor 1.1.12.2 route-map R2-R1 in

可以在EBGP邻居关系的入方向以及IBGP的邻居的入方向和出方向都能够调用修改路由条目的本地优先级。

BGP的十三条选路原则，只有以上两条选路原则是越大越优先，其余的路选原则都是小的或者短的优先。

3、优选本地起源的BGP路由条目 （自己宣告的路由优先于从其它人那学习到的路由。）

自己宣告的BGP路由优先于从邻居学习到的BGP路由

自己network引入的BGP路由

自己重分布引入的BGP路由

**自己聚合产生的BGP路由**

Network > redistribute > aggregate

4、优选AS-Path属性长度最短的路由

AS-Path属性是EBGP之间的防环机制

当路由条目离开本AS时，将会在AS-Path属性当中插入自己的AS号进入属性当中。

当收到BGP路由条目时，如果AS-Path属性中包含了自己的AS号，则拒绝该路由条目进入自己的BGP表。

当路由聚合不同AS的BGP路由条目时，如果只聚合正常的AS号，不考虑联邦，将会产生（的AS-Path属性，称之为as-set当路由聚合不同AS的BGP路由条目时，如果聚合联邦的AS号，则会产生[]的AS-Path属性。

BGP会优选AS-Path当中属性长度最短的路由（最短=AS-Path属性中AS号码的数量最少的路由条目）由BGP路由聚合产生的（AS-SET的AS-Path属性，不论（中有多少个AS号，整个AS-SET统计数量为1由联邦以及联邦聚合产生的（[]AS-path属性，不论（[]中有多少个AS号，都不计数，统计为0AS-Path的属性，当添加AS号时，默认情况下将会在原有AS号的左侧添加，可以通过该顺序得出接口，路由条目AS-Path属性的最右侧AS号是BGP路由条目源头所在的AS，路由条目AS-Path属性最左侧的AS号是BGP路由条目所经过的最后一个AS。

可以利用Route-map工具调整BGP路由条目的AS-Path属性。只能够在EBGP邻居关系之间调整AS-Path属性号码。IBGP之间不能够调整AS-Path属性。一般情况下添加AS-Path属性号码时，添加自己的AS号。

只能够添加BGP路由条目的AS号，不能减去AS号码。

> 图片内容：配置命令

**R1:**

ip prefix-list 10.6 seq 5 permit 10.10.6.0/24 //使用前缀列表匹配路由

route-map R2-R1 permit 10 //创建Route-map工具

match ip address prefix-list 10.6 //匹配上对应的路由

set as-path prepend 123 456 //设置添加的AS-Path属性的AS号

router bgp 145 //进入BGP进程

neighbor 1.1.12.2 route-map R2-R1 in //针对于邻居给自己的路由中调用route-map工具做路由策略

当在BGP的入方向调整AS-Path属性，添加AS号时，将会在原有最后一个经过的AS号码的左侧添加AS号。

> 图片内容：R1#show ip bgp

*> 10.10.6.0/24 1.1.12.2 0 123 456 23(最后一个经过的AS) 600 i

> 图片内容：配置命令

**R2:**

ip prefix-list 10.6 seq 5 permit 10.10.6.0/24 //使用前缀列表匹配路由

route-map R2-R1 permit 10 //创建Route-map工具

match ip address prefix-list 10.6 //匹配上对应的路由

set as-path prepend 123 456 //设置添加的AS-Path属性的AS号

router bgp 23 //进入BGP进程

neighbor 1.1.12.1 route-map R2-R1 out 做路由策略

> 图片内容：R1#show ip bgp

*> 10.10.6.0/24 1.1.12.2 0 123 456 23(最后一个经过的AS) 123 456 600 i

> 图片内容：配置命令

**R2:**

access-list 1 permit 10.10.2.0

access-list 2 permit 6.6.6.0

route-map R2-R1 permit 10

match ip address 1

set as-path prepend 456

route-map R2-R1 permit 20

match ip address 2

set as-path prepend last-as 5 //将该路由条目AS-path属性中最右侧的AS号复制5次。

route-map R2-R1 permit 30

router bgp 23

neighbor 1.1.12.1 route-map R2-R1 out

默认情况下，当把BGP路由重分布引入到IGP协议时，会将BGP路由最左侧的AS-Path属性号码作为Tag写入到重分布以后的IGP路由数据库条目当中。

> 图片内容：配置命令

route-map AS-PATH permit 10

set as-path tag //将IGP路由条目的tag作为BGP的AS-Path属性

router bgp 145

redistribute eigrp 145 route-map AS-PATH //将IGP路由引入到BGP时，将IGP路由的tag作为BGP的AS-Path属性。

中出现N次bgp bestpath as-path ignore //可以使用该命令就过AS-Path属性的比较。

5、优选起源类型最小的路由条目

IGP //表明该BGP路由条目是通过Network命令引入的BGP路由。incomplete //表明该BGP路由条目是通过重分布引入的BGP路由EGP //表明该BGP路由条目是BGP的前身EGP路由协议引入的路由。（已被淘汰，可以不用在意）

```
R3(config)#route-map RED permit 10 2
R3(config-route-map)#match interface Loopback0 3
R3(config-route-map)#set origin igp 4
R3(config-route-map)#exit 5
R3(config)#router bgp 23 6
R3(config-router)#redistribute connected route-map RED 7
R2(config)#route-map ORI permit 10 8
R2(config-route-map)#set origin incomplete 9
R2(config-route-map)#exit 10
R2(config)#router bgp 23 11
R2(config-route-map)#network 10.10.2.0 mask 255.255.255.0 route-map ORI 12
R1(config)#access-list 1 permit 10.10.2.0 13
R1(config)#route-map R2- R1 permit 10 14
R1(config-route-map)#match ip address 1 15
R1(config-route-map)#set origin incomplete 16
R1(config-route-map)#exit 17
R1(config)#router bgp 145 18
R1(config-router)#neighbor 1.1.12.2 route-map R2- R1 in 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125 126 127 128 129 130 131 132 133 134 135 136 137 138 139 140 141 142 143 144 145 146 147 148 149 150 151 152 153 154 155 156 157 158 159 160 161 162 163 164 165 166 167 168 169 170 171 172 173 174 175 176 177 178 179 180 181 182 183 184 185 186 187 188 189 190 191 192 193 194 195 196 197 198 199 200 201 202 203 204 205 206 207 208 209 210 211 212 213 214 215 216 217 218 219 220 221 222 223 224 225 226 227 228 229 230 231 232 233 234 235 236 237 238 239 240 241 242 243 244 245 246 247 248 249 250 251 252 253 254 255 256 257 258 259 260 261 262 263 264 265 266 267 268 269 270 271 272 273 274 275 276 277 278 279 280 281 282 283 284 285 286 287 288 289 290 291 292 293 294 295 296 297 298 299 300 301 302 303 304 305 306 307 308 309 310 311 312 313 314 315 316 317 318 319 320 321 322 323 324 325 326 327 328 329 330 331 332 333 334 335 336 337 338 339 340 341 342 343 344 345 346 347 348 349 350 351 352 353 354 355 356 357 358 359 360 361 362 363 364 365 366 367 368 369 370 371 372 373 374 375 376 377 378 379 380 381 382 383 384 385 386 387 388 389 390 391 392 393 394 395 396 397 398 399 400 401 402 403 404 405 406 407 408 409 410 411 412 413 414 415 416 417 418 419 420 421 422 423 424 425 426 427 428 429 430 431 432 433 434 435 436 437 438 439 440 441 442 443 444 445 446 447 448 449 450 451 452 453 454 455 456 457 458 459 460 461 462 463 464 465 466 467 468 469 470 471 472 473 474 475 476 477 478 479 480 481 482 483 484 485 486 487 488 489 490 491 492 493 494 495 496 497 498 499 500 501 502 503 504 505 506 507 508 509 510 511 512 513 514 515 516 517 518 519 520 521 522 523 524 525 526 527 528 529 530 531 532 533 534 535 536 537 538 539 540 541 542 543 544 545 546 547 548 549 550 551 552 553 554 555 556 557 558 559 560 561 562 563 564 565 566 567 568 569 570 571 572 573 574 575 576 577 578 579 580 581 582 583 584 585 586 587 588 589 590 591 592 593 594 595 596 597 598 599 600 601 602 603 604 605 606 607 608 609 610 611 612 613 614 615 616 617 618 619 620 621 622 623 624 625 626 627 628 629 630 631 632 633 634 635 636 637 638 639 640 641 642 643 644 645 646 647 648 649 650 651 652 653 654 655 656 657 658 659 660 661 662 663 664 665 666 667 668 669 670 671 672 673 674 675 676 677 678 679 680 681 682 683 684 685 686 687 688 689 690 691 692 693 694 695 696 697 698 699 700 701 702 703 704 705 706 707 708 709 710 711 712 713 714 715 716 717 718 719 720 721 722 723 724 725 726 727 728 729 730 731 732 733 734 735 736 737 738 739 740 741 742 743 744 745 746 747 748 749 750 751 752 753 754 755 756 757 758 759 760 761 762 763 764 765 766 767 768 769 770 771 772 773 774 775 776 777 778 779 780 781 782 783 784 785 786 787 788 789 790 791 792 793 794 795 796 797 798 799 800 801 802 803 804 805 806 807 808 809 810 811 812 813 814 815 816 817 818 819 820 821 822 823 824 825 826 827 828 829 830 831 832 833 834 835 836 837 838 839 840 841 842 843 844 845 846 847 848 849 850 851 852 853 854 855 856 857 858 859 860 861 862 863 864 865 866 867 868 869 870 871 872 873 874 875 876 877 878 879 880 881 882 883 884 885 886 887 888 889 890 891 892 893 894 895 896 897 898 899 900 901 902 903 904 905 906 907 908 909 910 911 912 913 914 915 916 917 918 919 920 921 922 923 924 925 926 927 928 929 930 931 932 933 934 935 936 937 938 939 940 941 942 943 944 945 946 947 948 949 950 951 952 953 954 955 956 957 958 959 960 961 962 963 964 965 966 967 968 969 970 971 972 973 974 975 976 977 978 979 980 981 982 983 984 985 986 987 988 989 990 991 992 993 994 995 996 997 998 999 1000 1001 1002 1003 1004 1005 1006 1007 1008 1009 1010 1011 1012 1013 1014 1015 1016 1017 1018 1019 1020 1021 1022 1023 1024 1025 1026 1027 1028 1029 1030 1031 1032 1033 1034 1035 1036 1037 1038 1039 1040 1041 1042 1043 1044 1045 1046 1047 1048 1049 1050 1051 1052 1053 1054 1055 1056 1057 1058 1059 1060 1061 1062 1063 1064 1065 1066 1067 1068 1069 1070 1071 1072 1073 1074 1075 1076 1077 1078 1079 1080 1081 1082 1083 1084 1085 1086 1087 1088 1089 1090 1091 1092 1093 1094 1095 1096 1097 1098 1099 1100 1101 1102 1103 1104 1105 1106 1107 1108 1109 1110 1111 1112 1113 1114 1115 1116 1117 1118 1119 1120 1121 1122 1123 1124 1125 1126 1127 1128 1129 1130 1131 1132 1133 1134 1135 1136 1137 1138 1139 1140 1141 1142 1143 1144 1145 1146 1147 1148 1149 1150 1151 1152 1153 1154 1155 1156 1157 1158 1159 1160 1161 1162 1163 1164 1165 1166 1167 1168 1169 1170 1171 1172 1173 1174 1175 1176 1177 1178 1179 1180 1181 1182 1183 1184 1185 1186 1187 1188 1189 1190 1191 1192 1193 1194 1195 1196 1197 1198 1199 1200 1201 1202 1203 1204 1205 1206 1207 1208 1209 1210 1211 1212 1213 1214 1215 1216 1217 1218 1219 1220 1221 1222 1223 1224 1225 1226 1227 1228 1229 1230 1231 1232 1233 1234 1235 1236 1237 1238 1239 1240 1241 1242 1243 1244 1245 1246 1247 1248 1249 1250 1251 1252 1253 1254 1255 1256 1257 1258 1259 1260 1261 1262 1263 1264 1265 1266 1267 1268 1269 1270 1271 1272 1273 1274 1275 1276 1277
```

1 

9、负载分担（可选项，当前8条选路原则仍然选不出最优路由，则此时可以选择将这些几乎相同的路由条目一起提交到路由表，实现等价负载。）

负载分担是路由表中负载分担，可以把前8条选路原则相同的路由提交到路由表，但是数据库当中仍然只会选择唯一的一条最优路由，也只会向邻居通告一条最优路由。

```
R1(config-router)#maxium-paths ?
```

<1-32> Number of paths

eibgp Both eBGP and IBGP paths as multipath

**条目数量..**

1bgp IBGP-multipath

//选择可以负载分担的BGP条目数量，//可以实现EBGP负载分担路由条目的数量//可以同时设置EBGP和IBGP负载分担的路由//可以设置实现IBGP负载分担的路由条目数目

10、针对于EBGP路由条目，越老越优。

哪怕由于11，12，13条选路原则应当选举最新收到的数据库条目，但是不会这么做，依然选择BGP表中尽可能靠下的稳定的路由条目。

**第十条选路原则在以下条件下不会生效：**

针对于IBGP邻居以及联邦中EBGP邻居不会生效。

针对于删除了 clear ip bgp * 的路由器不会生效（大家都是重置BGP邻居最新学到的数据库条目，不能判断谁更稳定。）

针对于删除了 bgp deterministic-med 命令的路由器不会生效（删除了该命令后，BGP 表不再按照数据库条目接收顺序从新到旧排列了，而是按照最左侧的AS号分组排列，无法判断谁更老谁更新。）

使用了BGP Best-path compare-routerid的路由器（强制要求去比较第十一条选路原则，不考虑越老越优）

11、优选BGP Router-ID最小的路由条目

如果BGP路由经过了路由反射器反射，则进行比较时使用originator-ID代替Router-ID进行比较。

12、优选Cluster-ID长度短的路由条目。

13、优选Neighbor所指向的邻居地址最小的路由条目。

<a id="day-8"></a>

## Day 31-32：BGP综合实验中补充知识

可以直接修改与对方建立BGP邻居关系时Open消息中自身的AS号。

```
R5(config-router)#neighbor xxxx local-as 64513
```

定的AS号去建立。

既然假冒了AS就需要对别人负责，收到了EBGP路由条目时就会自动添加进去自己假冒的AS号。

```
R5(config-router)#neighbor xxxx local-as 64513 no-prepend
```

> 💡 收到路由时不添加假的AS号。

同步（Synchronization）

BGP当中的同步用于鼓励用户重分布或使用IGP协议的方式解决路由黑洞的方案。

默认关闭，一旦开启BGP同步，则最优路由的选举条件也将会发生变化，针对于BGP路由条目不受影响，只针对于IBGP路由条目有效。

当路由国收到了IBGP路由条目时，要求路由器的路由表中需要存在与当前IBGP路由条目完全一致的IGP协议路由，如果路由表中不存在该IBGP路由的IGP路由，则该IBGP路由永远不会成为最优路由，如果路由表中存在该IBGP路由的IGP路由，则只要满足以下条件，可以成为最优路由：

该IGP路由为OSPF协议的路径条目

该OSPF路由条目的Router-IO与接收到了IBGP路由条目的Router-IO一致，则该IBGP路由条目可以成为最优路由该OSPF路由条目的Router-IO与接收到的IBGP路由条目的Router-IO不一致，则该IBGP路由条目可以成为最优路由。

该IGP路由不是OSPF路由条目

如果IBGP路由条目的管理距离大于该IGP协议的路由条目管理距离，则该IBGP路由条目可以成为最优路由

如果IBGP路由条目的管理距离小于该IGP协议的路由条目管理距离，则该IBGP路由条目不可以成为最优路由。

OSPF使用Distance指令修改路由条目的管理距离：

```
R2(config)#access-list 1 permit 105.1.1.0 
R2(config)#router ospf 1 
R2(config-router)#distance 241 <Router-IO> <wildcardbits> <ACL> 
R2(config-router)#distance 241 5.5.5.5 0.0.0.0 1 路由修改管理距离241.
```

> 💡 匹配路由 //链路状态路由协议使用Router-ID //针对于Router-IO5.5.5.5通告的LSA计算得出的ACL1匹配的路

BGP使用Distance指令修改路由条目管理距离：

```
R2(config)#access-list 1 permit 105.1.1.0 
R2(config)#router bgp 235 
R2(config-router)#distance 241 <neighbor address> <wildcardbits> <ACL> 
R2(config-router)#distance 241 10.10.5.5 0.0.0.0 1 理距离241.
```

**BGP通告默认路由的方式：**

default-originate

```
R4(config)#router bgp 64512
```

```
R4(config-router)#neighbor 10.10.5.5 default-originate
```

**network宣告**

直接把路由表中的默认路由宣告进入到BGP。

```
R5(config-router)#network 0.0.0.0 mask 0.0.0.0
```

Redistribute

直接把路由表中默认路由重分布引入到BGP。

默认情况下，BGP不会允许将默认路由重分布引入到BGP。如果需要重分布引入默认路由进入BGP，需要多敲一句指令。

```
R5(config-router)#default-information originate
```

> 💡 开关，允许将IGP的默认路由重分布引入BGP.

**扩展访问控制列表匹配路由：**

access-list 100 permit ip

移除BGP路由条目中私有的AS-Path属性号码

```
R2(config-router)#neighbor x.x.x.x remove-private-as
```

**利用前缀列表过滤路由：**

```
R5(config)#ip prefix-list no-def permit 0.0.0.0/0 ge 1 le 32 
R5(config)#router bgp 235 
R5(config-router)#neighbor 10.10.2.2 prefix-list no-def out 
R5(config-router)#neighbor 10.10.3.3 prefix-list no-def out 
R5(config-router)#end
```

> 💡 利用前缀列表过滤掉默认路由。

**EBGP之间传递路由下一跳不变的方式：**

```
R5(config-router)#neighbor x.x.x.x next-hop-unchanged要求EBGP之间的邻居关系TTL≥2.
```

> 💡 向EBGP邻居通告路由时下一跳不变。

重分布BGP路由引入到IGP

默认情况下只能够重分布EBGP路由条目进入到IGP协议（OSPF，EIGRP）

```
R5(config)#router bgp 235
```

```
R5(config-router)#bgp redistribute-internal
```

> 💡 可以将IBGP路由重分布进入IGP协议。

WOLF-LAB 网络技术实验室

帮我识别每个PDF中的文字。所有文字都要识别输出，不要省略。不要总结。按照day日期大小进行排序

<a id="day-9"></a>

## Day 33：peer-group,listen range,address-family,BGP路由惩罚

针对多个BGP邻居采用相同的对等体配置时可以选择使用该技术。

```
R5(config)#router bgp 235
```

```
R5(config-router)#neighbor PEER peer-group
```

```
R5(config-router)#neighbor PEER remote-as 235
```

**于AS235**

```
R5(config-router)#neighbor PEER update-source Loopback0 loopback0作为更新源
```

```
R5(config-router)#neighbor PEER next-hop-self的路由下一跳变成自己。
```

```
R5(config-router)#neighbor 10.10.2.2 peer-group PEER与它建邻居将会使用其中命令
```

Listen range

正常情况下，路由器路由表中存在去往目标的明细路由，即可主动向对方发送BGP的连接请求。

当需要与多个BGP邻居建立关系时，且这些邻居所使用的配置也一致，即可使用listen range，listen range使用必须配置peer-group

```
R5(config)#router bgp 235
```

```
R5(config-router)#neighbor PEER peer-group
```

```
R5(config-router)#neighbor PEER remote-as 235于AS235
```

```
R5(config-router)#neighbor PEER update-source loopback0 loopback0作为更新源
```

```
R5(config-router)#neighbor PEER next-hop-self的路由下一跳变成自己。
```

```
R5(config-router)#bgp listen range 10.10.0.0/16 peer-group PEER的地址向自身发送的BGP邻居关系请求，并且默认此类地址都属于PEER-group PEER对等体组的邻居，采用对等体组当中的命令行。
```

不会主动发送BGP邻居关系请求，只能够被动收到邻居请求做出回复。

Address-family（地址簇） 多进程的BGP。

全局BGP：no address-family情况下的BGP。

router bgp 235neighbor 10.10.5.5 remote-as 235neighbor 10.10.5.5 update-source Loopback0neighbor 10.10.5.5 next-hop-self

address-family情况下的BGP。

router bgp 235neighbor 10.10.5.5 remote-as 235neighbor 10.10.5.5 update-source Loopback0

address-family IPv4中，调整IPv4的BGP邻居关系属性neighbor 10.10.5.5 activate（默认自动激活IPv4的BGP邻居）

关闭自动激活IPv4的BGP邻居）

neighbor 10.10.5.5 next-hop-self

BGP 路由惩罚机制（Dampening）

BGP的路由在AS与AS之间传递，如果一条BGP路由不断翻动，所影响到的不知自身一个AS，而是全局下的多个AS的BGP路由。

仅针对于EBGP的路由条目有效，IBGP的路由条目无法启用BGP路由惩罚机制。

惩罚值：当一条BGP路由每翻动一次，则路由条目的惩罚值+1000。惩罚值不能够被改变

半衰期：路由条目每隔一段时间没有再次翻动，则惩罚值自动降低一半。默认15分钟

抑制门限：当BGP的路由条目惩罚值到达抑制门限时，则该BGP路由条目将会被置为抑制状态，不会被提交到路由表，也不会传递给邻居。默认2000

重门限：当被抑制的BGP路由条目惩罚值降低到低于重门限时，该BGP路由条目将重新被使用，可以提交到路由表，可以传递给BGP邻居。750

最大抑制时长：相当于惩罚值的上限，如果惩罚值始终无上限，则一条不断翻动的BGP路由稳定之后要等待特别长的时间才能重新投入使用，因此设计最大抑制时长，一条BGP路由默认的最大惩罚值（12000），默认最大抑制时长为60分钟

```
R5(config)#router bgp 5
```

一旦一条路由条目超时了一次，则立刻将次路由条目置为h（history），认为该数据库条目不稳定，不会将其提交到路由表，但是数据库条目照样保留，同时也没有立刻向邻居发送update通告该路由条目不可用。

一旦一条路由条目惩罚值超过了抑制门限，则立刻将该BGP路由置为d（damped）状态，不将其提交到路由，不将其传递给BGP邻居，且只有惩罚值低于了重门限才会重新使用。

```
R5#show ip bgp dampening dampened-paths
```

```
R5#show ip bgp dampening flap-statistics
```

```
R5#clear ip bgp dampening
```

> 💡 查看所有被BGP惩罚机制抑制的路由

//查看BGP路由惩罚路由条目的翻动情况。

//清空所有抑制的BGP路由，并且惩罚值归零。

针对于单一路由开启BGP dampening并且设置其独特的惩罚参数

> 图片内容：配置命令

ip prefix-list A seq 5 permit 104.1.1.0/24 //匹配上需要路由惩罚的路由。

route-map DAM permit 10

match ip address prefix-list A

set dampening 10 750 2000 40 //设置其惩罚参数。

router bgp 5

bgp dampening route-map DAM //在BGP当中开启路由惩罚并调用route-map。

针对于单一路由设置特殊的BGP dampening参数，其它路由也开启BGP dampening

> 图片内容：配置命令

ip prefix-list A seq 5 permit 104.1.1.0/24 //匹配上需要路由惩罚的路由。

route-map DAM permit 10

match ip address prefix-list A

set dampening 10 750 2000 40 //设置其惩罚参数。

route-map DAM permit 20 //其它路由也开启BGP dampening

router bgp 5

bgp dampening route-map DAM //在BGP当中开启路由惩罚并调用route-map。

其它路由某一种BGP dampening参数，某一个单一路由特定的BGP dampening参数

> 图片内容：配置命令

ip prefix-list A seq 5 permit 104.1.1.0/24 //匹配上需要路由惩罚的路由。

route-map DAM permit 10

match ip address prefix-list A

set dampening 10 750 2000 40 //设置其惩罚参数。

route-map DAM permit 20 //其它路由也开启BGP dampening

set dampening 15 750 2000 50

router bgp 5

bgp dampening route-map DAM //针对于route-map匹配的路由开启BGP dampening，未设置参数的路由按照全局惩罚机制参数(15 750 2000 50),route-map中设定特殊参数的路由则(10 750 2000 40)。

<a id="day-10"></a>

## Day 34：BGP的重分布专题

**重分布定义：**

把某一个路由协议的数据库条目以 外部路由 的形式导入到另一个动态路由协议的数据库中，称之为重分布。

入多随信：当把某一个协议的数据库条目重分布引入到另一个协议时，需要对其设置初始的Metric值。因为不同协议计算路由条目Metric值的方式是不一致的。

只有提交到路由表的数据库条目才会被重分布（当A协议重分布引入到B协议时，被A协议的network命令所包括但未被B协议的network命令包括的直连路由的数据库条目也会被重分布。）

在哪一台路由器上做重分布就看哪一台路由器的路由表。

总结双点双向重分布次优路径的出现规律。

RIP < - - - > EIGRP 没有次优路由 EIGRP < - - - > OSPF 没有次优路由 RIP < - - - > OSPF 有次优路由

当进行双点双向或多点多向重分布时，如果将管理距离大的数据库对应路由条目引入到管理距离小的动态路由协议当中时，容易产生次优路径。

**解决双点双向的次优路径**

**·过滤（利用tag值。）**

> 图片内容：配置命令

```
R1(config)#router ospf 1
R1(config-router)#redistribute eigrp 90 subnets tag 100 //一重分布时可以设置tag标签。
R3(config)#route-map deny_tag deny 10 //创建route-map命名为deny_tag，行为deny,序列号为10的语句
R3(config-route-map)#match tag 100 //匹配上tag100的路由
R3(config-route-map)#exit
R3(config)#route-map deny_tag permit 20 //针对于其它路由放行，书写序列号为20的空节点
R3(config-route-map)#exit
R3(config)#router ospf 1
R3(config-router)#distribute-list route-map deny_tag in //在OSPF中调用route-map工具进行路由过滤
```

·改管理距离。（不能使用tag...只能用ACL一个个匹配需要调整的路由条目。）（比过滤的方法多了一点冗余性。）

> 图片内容：配置命令

```
R1(config)#access-list 1 permit 10.10.2.0 //利用acl匹配上需要修改管理距离的路由
R1(config)#router ospf 1
R1(config-router)#distance 171 3.3.3.3 0.0.0.0 1 //针对于3.3.3.3通告的该路由条目修改管理距离171。
```

<a id="day-11"></a>

## Day 35：PBR（Policy-Based Routing，策略路由）

利用策略路由工具，调整 数据流量 的转发方向，优先于路由表转发， 是一种非常有效的引流工具，可以将特定的数据流量设定特定的转发途径， 两种工具： ACL：访问控制列表 标准的ACL：匹配某一个用户发送出去的所有协议所有目的地址的数据流量 扩展的ACL：匹配某一个用户访问某一个地址特定协议的数据流量， route-map工具：针对于数据流量做操作= PBR， 使用route-map设定数据流量的下一跳时，不可以指定非直连的下一跳地址 如果PBR指定的下一跳对应的直连路由丢失，则默认该PBR失效，正常按照路由表转发，

> 图片内容：配置命令

access-list 1 permit 10.10.5.5 //利用acl1匹配上10.10.5.5发送给任何目的地址的所有数据流量

route-map PBR permit 10 //创建route-map命名为PBR并指定行为动作是放行,序列号10的语句

match ip address 1 //针对于ACL1匹配的数据流量

set ip next-hop 1.1.34.3 //设置这些数据流量的下一跳方向是1.1.34.3。

interface g0/2

ip policy route-map PBR //在收到数据流量的接口上调用PBR，优先于路由表进行策略转发

> 图片内容：配置命令

```
R4(config)#access-list 100 permit ip host 10.10.5.5 host 10.10.2.2
R4(config)#route-map PBR permit 10
R4(config-route-map)#match ip address 100
R4(config-route-map)#set ip next-hop 1.1.34.3
R4(config-route-map)#exit
R4(config)#interface g0/2
R4(config-if)#ip policy route-map PBR
R4(config-if)#end
```

> 图片内容：配置命令

access-list 100 permit ip host 10.10.5.5 host 10.10.2.2

route-map PBR permit 10

match ip address 100

set ip next-hop 1.1.34.3

set ip next-hop verify-availability //开启Cisco内部的下一跳可达性校验。

使用Cisco的CDP(cisco discovery protocol)协议。

默认Cisco设备运行CDP协议，一旦接口开启则会每隔60s向外发送自身的个人信息。超过180s收不到邻居的消息则认为邻居故障。

show cdp neighbors //查看Cisco的CDP邻居表。

> 图片内容：配置命令

```
R4(config)#ip sla 1 //创建1号探针
R4(config-ip-sla)#icmp-echo 1.1.34.3 source-interface g0/0 //选择使用ICMP协议周期性探测1.1.34.3的可达性。
R4(config-ip-sla-echo)#frequency 10 //修改探针的探测间隔时间，此处为10s
R4(config-ip-sla-echo)#threshold 400 //超过多少时间收不到回复认为探测失败，此处为400毫秒。
R4(config-ip-sla-echo)#timeout 500 //设定整个探测的总时长限制。
R4(config)#ip sla schedule 1 start-time now life forever //设定探针现在开始工作并且永远工作下去。
R4(config)#track 1 ip sla 1 reachability //创建一号跟踪项目跟踪探针的最终结果。
R4(config)#access-list 100 permit ip host 10.10.5.5 host 10.10.2.2
R4(config)#route-map PBR permit 10
R4(config-route-map)#match ip address 100
R4(config-route-map)#set ip next-hop verify-availability 1.1.34.3 1(第一个下一跳) track 1(跟踪的Track项目编号) //设定数据流量的第一个下一跳为1.1.34.3,并且启用track工具,当Track工具跟踪的内容为up,则认为该下一跳可以使用,当Track工具跟踪的内容为down,则认为该下一跳不可使用。
```

默认情况下SLA的探测周期为60s，意思是每隔60s发送一次探测。

1. 
R2(config)#access-list 100 permit ip host 10.10.2.2 host 10.10.5.5 2 
R2(config)#route-map PBR permit 10 3 
R2(config-route-map)#set ip next-hop 1.1.23.3 4 
R2(config-route-map)#match ip address 100 5 
R2(config-route-map)#exit 6 
R2(config)#ip local policy route-map PBR 量做PBR.

**路由器的转发机制：**

当路由器从接口收到数据包，拆开数据链路层查看网络层2. 根据目的IP地址查询路由表3. 依据最长匹配，递归查询的原则找到对应的路由4. 将数据包重新封装5. 将封装好的数据包从路由对应的出接口转发出去。

WOLF-LAB 网络技术实验室

---
