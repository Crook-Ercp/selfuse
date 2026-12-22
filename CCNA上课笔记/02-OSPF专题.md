# 二、OSPF 专题

> 来源：WOLF-LAB CCNP 课堂笔记（Day 1 ~ 57）· 整理版 v2 · 原文档《CCNP 上课笔记 v2》第 2 专题 / 共 6 个专题
> 开放最短路径优先

## 📑 本册目录

- [Day 12：OSPF引入,OSPF运行方式,分区域设计,选举DR和BDR,Router-ID](#day-1)
- [Day 13：OSPF建邻居的过程,OSPF的DR&BDR选举方式,影响OSPF建立邻居的条件(上)](#day-2)
- [Day 14：OSPF建立邻居的条件,OSPF的网络类型](#day-3)
- [Day 15-16：OSPF的LSA格式,LSA的比较,LSA的类型,LSA的作用详解](#day-4)
- [Day 17：OSPF的汇总,OSPF LSA过滤](#day-5)
- [Day 18-19：OSPF通告默认路由的方式,OSPF选路(上)(下),OSPF特殊区域](#day-6)
- [Day 20：OSPF的FA地址规则,OSPF的ON路由选路方式](#day-7)
- [Day 21-22：OSPF 路由过滤（TAG）与 OSPF 认证](#day-8)

---

<a id="day-1"></a>

## Day 12：OSPF引入,OSPF运行方式,分区域设计,选举DR和BDR,Router-ID

链路状态动态路由协议。

距离矢量路由协议存放到数据库中的是路由条目。

链路状态路由协议存放到数据库中的是运行该协议的接口所对应的链路状态信息。（接口地址，链接在哪一个网段，Metric）

Router-ID：路由器的ID号码，类似于“人的姓名”，与IPv4地址格式相同，表现为点分十进制。例如：1.1.1.1 2.2.2.2 3.3.3.3

**自动选举：**

路由器当中没有loopback接口

将会自动选举最大的物理接口IP地址作为OSPF Router-ID

路由器当中有loopback接口

将会选举最大的loopback接口IP地址作为OSPF Router-ID。哪怕Loopback接口没有运行OSPF，依然会选择最大的Loopback接口IP地

址作为Router-ID...

**手动指定：**

```
R1(config)#router ospf 1 
R1(config-router)#router-id 1.1.1.1 router-id x.x.x.x clear ip ospf process
```

**OSPF进程**

OSPF邻居关系将会全部重置，重新建立OSPF邻居。

**OSPF的三张表：**

邻居表：记录了OSPF的邻接关系。以及对方OSPF邻居状态，Router-ID，接口地址，DR/BDR等情况。

```
R3#show ip ospf neighbor
```

数据库表：存放了OSPF路由器的自身以及学习到的所有链路状态信息。

```
R1#show ip ospf database
```

```
R1#show ip ospf database Router
```

**态息。）**

路由表：通过OSPF的数据库条目计算可以得到的路由条目将被提交到路由表中。

**OSPF的运行方式：**

router ospf <process ID>

//创建OSPF进程。

OSPF接口激活方式之集中式宣告

被network命令后续网段匹配的接口地址，该地址对应的接口被激活运行OSPF

被network命令后续网段匹配的接口地址，该地址对应接口的直连路由被存放进入动态路由协议的数据库。

例如：需要激活172.16.12.1/24接口运行OSPF。

正确方式激活： network 172.16.12.0 255.255.255.0 area 0 //哪怕使用正确方式激活也会自动转成反掩码。

反掩码方式激活： network 172.16.12.0 0.0.0.255 area 0

精确方式激活： network 172.16.12.1 0.0.0.0 area 0

//老师个人最喜欢的方案。

以上都是方便理解的方法。

```
R1(config-router)# network <network number> <OSPF wildcard bits> area <area_ID >
```

通配符：帮助匹配前缀地址，使得单句命令行可以同时匹配上多个条目参数。通配符用0来表示前缀地址的对应位置固定，用1表示前缀地址的对应位置可以发生变化。

OSPF接口激活方式之接口下宣告

interface g0/0

ip ospf 1 area 0

ip ospf <process id> area <area_ID>

//直接在接口下运行OSPF进程1，区域0。

//☆☆☆☆☆☆

如果进程中激活接口运行的OSPF区域与接口下激活运行的区域不同，接口下激活运行的区域优先。

**分区域设计**

如果同一区域运行链路状态动态路由协议

数据库太过于庞大，占用设备的大部分资源。

为了保证始终LSDB同步，但凡网络中有某个设备链路状态信息发生了变化，则会全网泛洪，大家一起抖动。

所有设备必须要有详细的链路状态信息才能够算路由，如何汇总减少路由条目呢？

**普通区域**

**非Area0**

Stub Totally Stub

**特殊区域**

NSSA Totally NSSA

每一个区域当中的设备仅与本区域的路由交换链路状态数据库条目信息,仅保证区域内部的设备进行LSDB同步。

可以通过本区域的LSDB同步完成本区域所有路段的路由计算。

引入了ABR(Area Border Router):区域边界路由器 → 至少有一个接口运行在区域0,至少有一个接口运行在非区域0。ABR可能会同时地存放两个及两个以上区域的详细的链路状态数据库条目信息。

ABR可以将非区域0的详细的链路状态信息汇总成摘要的链路状态信息通告到区域0当中去,也可以将区域0当中的详细的链路状态信息通告到非区域0。

引入了ABR之后,每一个区域的路由器仅需要存放本区域详细的链路状态数据库条目以及其它区域的摘要链路状态数据库条目信息。

区域与区域之间互相访问都需要经过ABR。 → 区域与区域之间互相访问都需要经过区域0

每一个区域当中的设备数量不要超过38个。

**OSPF的包类型:**

Hello包:发现,建立,以及维护OSPF邻居关系,只要接口被激活运行了动态路由协议OSPF,则接口将会立刻马上加入到组播地址224.0.0.5,224.0.0.6,所有的路由器都会使用224.0.0.5来发送OSPF的Hello包。

Database Description(简称为DBD包):数据库描述,相当于目录,包含了路由器自己的数据库条目的头部信息。(1)

Link-State Request(简称为LSR包):通过DBD包的交换使得路由器清楚了自己数据库当中所缺少的链路状态信息,则通过LSR向对方请求自己所缺失的数据库条目。

Link-State Update(简称为LSU包):通过LSU将路由器数据库当中的链路状态信息打包发送给邻居,进行数据库条目更新。

Link-State Acknowledgement(简称为LSACK):当收到了邻居的LSU消息数据库通告之后需要做出回应,发送LSACK。

**DR/BDR:**

在多接入(一个链路上多个设备)网络中运行OSPF,会自动选举DR/BDR路由器。

链路上的所有路由器都将只与DR与BDR建立OSPF邻居关系以及交换机链路状态数据库条目。BDR只负责收集全网的链路状态数据库,DR在收集好了链路状态数据库条目之后会负责进行下发,能够减少OSPF邻居关系的数量,加快链路上的LSDB同步的速度。如果DR挂了,可以BDR转为DR接管DR的工作。

DR是路由器接口链路上的角色,不是区域当中的角色。

当链路上所有的路由器都与DR和BDR建立邻居关系之后,其它路由器都为Dother。

<a id="day-2"></a>

## Day 13：OSPF建邻居的过程,OSPF的DR&BDR选举方式,影响OSPF建立邻居的条件(上)

OSPF的包类型：Hello包：发现，建立，以及维护OSPF邻居关系，只要接口被激活运行了动态路由协议OSPF，则接口将会立刻马上加入到组播地址224.0.0.5，224.0.0.6，所有的路由器都会使用224.0.0.5来发送OSPF的Hello包。

OSPFhello包周期时间默认每隔10s发送一次Hello包，如果超过dead时间40s收不到对方发送的Hello包则认为对方出现故障。

Hello包都发送在224.0.0.5interface XXXip ospf hello-interval //调整接口发送Hello包的周期时间如果调整了hello-interval，则dead-interval会自动变成hello-interval的四倍。

ip ospf dead-interval //调整接口dead-interval时间。

如果只调hold时间则hello时间不被影响（Database Description（简称为DBD包）：数据库描述，相当于目录，包含了路由器自己的数据库条目的头部信息。（可以用来选举主从关系。

）Link-State Request（简称为LSR包）：通过DBD包的交换使得路由器清楚了自己数据库当中所缺少的链路状态信息，则通过LSR向对方请求自己所缺失的数据库条目。

Link-State Update（简称为LSU包）：通过LSU将路由器数据库当中的链路状态信息打包发送给邻居，进行数据库条目更新。

Link-State Acknowledgement（简称为LSACK）：当收到了邻居的LSU消息数据库通告之后需要做出回应，发送LSACK。

OSPF建立邻居关系的过程

debug ip ospf adj

//通过该命令可以查看OSPF邻居关系的变化过程。

Down：没有运行OSPF，没有收到任何的OSPF数据包。

Init：当两个设备激活接口运行OSPF时开始发送第一个Hello包，此时互相之间不认识，当路由器收到了对方Hello包时，并且发现对方的Hello包当中没有active neighbor字段，没有自己的Router-ID，则认识了该新的邻居，后续通过在Active neighbor当中填写对方的Router-ID，表示想要与对方互相之间认识，只要路由器收到了第一个对方发送的包含active neighbor router-id为自己的Hello包时，则立刻向对方单播回复一个Hello包并在active neighbor当中填写对方的Router-ID，表示同意与对方互相结识，互相在active neighbor当中填写上对方的Router-ID。（只要双方的Hello包当中active neighbor字段都有对方的Router-ID）则正式转为Two-way状态。

Two-WAY：当路由器双方进入Two-way状态，路由器将会在链路当中开始选举DR/BDR。如果不需要选举DR/BDR则可以跳过Two-way状态。

EXSTART：双方交换第一个DBD消息，该DBD消息当中不包含数据库条目的头部信息，主要的目的是选举主（master）从（slave）关系[比较路由器的OSPF Router-ID，Router-ID大的路由器将会成为主，Router-ID小的将会成为从]，选举主从之后所有的slave路由器都将会与master路由器的序列号同步，以保证后续的数据同步准确

EXCHANGE：双方交换第二个DBD消息，该DBD消息正式地包含了数据库的头部信息，当双方的DBD消息当中的more bit = 0 表示双方的数据库头部交换完成，没有更多的DBD消息需要交换机，则双方转入loading状态。

LOADING：路由器发送LSR消息请求自己的数据库当中所缺少的对方的数据库条目详细信息，当路由器收到了LSR之后将会把数据库详细的链路状态信息存放到LSU消息发送给对方链路状态更新，双方互相之间交换各自的链路状态数据库条目，当收到了对方的LSU消息之后会发送LSACK消息进行回复，表示对方的LSU已经收到了。路由器把收到了链路状态信息加载到自己的数据库并计算路由。

FULL：邻居关系建立成功。

**DR/BDR:**

在多接入（一个链路上多个设备）网络中运行OSPF，会自动选举DR/BDR路由器。

链路上的所有路由器都将只与DR与BDR建立OSPF邻居关系以及交换机链路状态数据库条目。BDR只负责收集全网的链路状态数据库，DR在收集好了链路状态数据库条目之后会负责进行下发，能够减少OSPF邻居关系的数量，加快链路上的LSDB同步的速度。如果DR挂了，可以BDR转为DR接替DR的工作。

DR是路由器接口链路上的角色，不是区域当中的角色。

当链路上所有的路由器都与DR和BDR建立邻居关系之后，其它路由器都为Dother。

减少邻居关系数量，加快LSDB同步

**如何选举DR/BDR**

DR Priority:DR的优先级（默认是1级）

```
R5(config)#interface g0/1
R5(config-if)#ip ospf priority ?
```

优先级。

<0-255> Priority

如果优先级设置为0则表示本路由器接口不参与DR/BDR的选举。

优先级越大越优先。

Router-ID最大的路由器成为DR。

show ip ospf interface brief OSPF哪个接口以及角色。

show ip ospf interface 的详细情况。

情况。

在 OSPF 当中，DR和BDR的角色不可抢占，哪怕将路由器的优先级调再大也抢夺不了DR和BDR的角色，只有DR或BDR断开OSPF邻居主动卸任，才会空出DR和BDR的位置

如果DR出现故障则BDR直接转正成为新的DR

当路由器之间的邻居关系进入Two-way状态下时将会选举DR/ BDR。

此时路由器发送的Hello包当中DR和BDR的地址都为0.0.0.0。

此时所有的路由器都将会在网络当中等待DR和BDR发消息，等待的时间wait=dead-interval=40s，如果等待了wait时长没有DR和BDR发送Hello包。则认为该链路上没有DR和BDR，才会进入到DR和BDR的选举。如果路由器在wait时间当中收到了DR/BDR发送的hello包，发现网络中有DR/BDR，则直接跳过Two-way状态，直接跟DR和BDR建立邻居关系并交换数据库。

先选举BDR，让BDR转为DR。

再选举新的BDR。

所有的路由器与DR和BDR建立邻居。

DRother之间保持为Two-way状态

DRother发送LSU给组播地址224.0.0.6. 将链路状态数据库条目上传给DR/BDR。DR收到了DRother的LSU消息之后回复LSACK也发送给224.0.0.6。

（DRother与DR，BDR之间交换数据库条目使用组播地址224.0.0.6） DRother上传信息给DR使用224.0.0.6

DR发送收集好的链路状态数据库条目信息给DRother时使用组播地址224.0.0.5。

（DR发送LSU给Dother使用组播地址224.0.0.5） DR下发信息给BDR使用224.0.0.5

影响到OSPF建立邻居的条件

Router-ID要求全网唯一。

Hello-interval需要一致。

Dead-interval需要一致。 特殊情况：ip ospf dead-interval minimal hello-multiplier XX //将接口的dead时间设置为1s并且该时间hello时间的X倍

因为Hello包当中Hello-Interval字段以秒为单位，并且需要取整，当时间小于1s时直接设置为0。

<a id="day-3"></a>

## Day 14：OSPF建立邻居的条件,OSPF的网络类型

影响到OSPF建立邻居的条件

Router-ID 要求全网唯一。

Hello-interval需要一致。

Dead-interval需要一致。 特殊情况:ip ospf dead-interval minimal hello-multiplier XX //将接口的dead时间设置为1s并且该时间hello时间的X倍

因为Hello包当中Hello-interval字段以秒为单位，并且需要取整，当时间小于1s时直接设置为0。

Area-ID需要保证一致。

OSPF的stub标识和nssa标识保证一致（特殊区域标识）

MTU需要保持一致（MTU不一致则双方会卡在Exstart状态）

在比较第一个DBD消息选举主从关系时会比较MTU大小。如果不一致则无法进入到exchange继续交换数据库头部。

MA网络环境（路由器接口的网络类型为Broadcast[广播]） ==> 需要选举R/BR的网络环境下要求掩码一致。

OSPF认证通过。

OSPF的版本号一致。

OSPF网络类型。

可以根据不同的链路类型来挑选和使用OSPF的网络类型。根据需求而选择使用自己所需要的OSPF网络类型，没有固定的组合。

默认情况下，OSPF将会根据路由器接口的数据链路层链路类型而自动选举对应的网络类型。

记住不同网络类型下OSPF工作的特点

show ip ospf interface

//查看OSPF接口的详细情况

RX(config)#interface xxx

RX(config-if)#ip ospf network ?

broadcast Specify OSPF broadcast multi-access network

non-broadcast Specify OSPF NBMA network

point-to-multipoint Specify OSPF point-to-multipoint network

point-to-point Specify OSPF point-to-point network

默认情况下，只要路由器的接口是FID（180Mbps），6口（180Mbps），等号以太网接口，默认情况下接口的OSPF网络类型为Broadcast

默认情况下，只要路由器的接口是S口，点到点的链路封装，OSPF网络类型默认是Point-to-Point

<table>OSPF网络类型二层链路类型Hello/DeadDR/BDR手动邻居/32路由POINT-TO-POINTHDLC、PPP、FR点对点子接口10/40NONONOBROADCAST以太网、令牌环网、FDDI10/40YesNONONBMA（单播）FR网络、FR多点子接口、X.25、ATM30/120YesYesNO点到多点（组播交互）没有默认二层的链路类型（工程中Hub-spoke）30/120NONOYes点到多点非广播（单播）CISCO私有（若工程中不支持组播）30/120NOYesYesLoopbackLoopbackTreat as host</table>

Point-to-Point：不用选举DR/BDR 默认Hello时间10s，dead时间40s 接口对端只能建立一个OSPF邻居，如果有多个邻居将会删动，使用组播建立邻居。

点到点网络类型说明路由器的接口对端只有一个设备，没有多台邻居，不需要选举DR/BDR减少邻居的数量并加快数据库同步。

Broadcast：需要选举DR/BDR 默认Hello时间10s，dead时间40s接口可以和多个设备建立邻居关系

广播的网络类型说明路由器的接口可能接入在一个多设备的网络，可能与多个设备建立邻居关系，默认接口需要选举DR/BDR，并跟DR/BDR建立邻居关系。

non-broadcast：接口不通过组播的方式建立OSPF邻居关系，通过单播的方式建立邻居，需要手动指定OSPF的邻居IP地址，hello时间30s，dead时间120s，会选择DR/BDR。可以跟多个设备起邻居 使用单播建立邻居。所有信息使用单播交互。

interface g0/0

ip ospf network non-broadcast

router ospf 1

neighbor 1.1.123.2

Point-to-multipoint：接口可以跟多个设备起邻居，但是可以不选举DR/BDR，Hello时间30s，dead时间120。但是会产生/32掩码的邻居地址路由条目。其它的路由不受影响，使用组播

Point-to-multipoint non-broadcast：接口可以跟多个设备其邻居，不用选举DR/BDR，Hello时间30s，dead时间120，需要手工指定单播邻居地址，通过单播与对方建立邻居关系单播

网络类型不影响OSPF邻居关系的建立，不同网络类型带来的Hello时间和dead时间不同才是影响到建立OSPF邻居关系的因素。

网络类型不同能够建立邻居，但是不同网络类型可能会影响到路由器条目计算。

p2p（不选DR/BDR）- broadcast（选DR/BDR） 没有路由p2p（不选DR/BDR）- p2mp（不选DR/BDR） 有路由nbma（选DR/BDR）- broadcast（选DR/BDR） 有路由nvma（选DR/BDR）- p2mp nbma（不选DR/BDR） 没有路由

都选举DR/BDR的网络类型路由器之间建立邻居关系可以计算路由器条目，都不选DR/BDR的网络类型路由器之间建立邻居关系可以计算路由器- 选举DR/BDR的网络类型和不选举DR/BDR的网络类型之间建立邻居关系则不能够计算路由器。

**链路状态信息当中LSA的链路类型：**

如果该接口没有建立OSPF邻居关系，则该接口的链路状态信息的链路类型为Stub network。

如果该接口建立了OSPF邻居关系，则该接口的链路状态信息的链路类型为Transit network。

<a id="day-4"></a>

## Day 15-16：OSPF的LSA格式,LSA的比较,LSA的类型,LSA的作用详解

1.1.1.1.1.1.1.1.1.1.1

LSA(Link-state advertisement):链路状态通告(路由器的链路状态信息。)

ABR(Area Border Router):区域边界路由器(路由器至少有一个接口运行在区域0,有一个接口运行在非区域0)

<table>LSA NumberLSA TypeLSA Link type1 Type LSA路由器的链路状态信息通告Router2 Type LSA由DR通告的LSANet3 Type LSA由ABR通告的LSA(区域之间的链路状态信息)Summary4 Type LSA由ABR通告的LSA(通告ASBR的位置)ASBR-Summary5 Type LSA由ASBR通告(外部路由的LSA)External7 Type LSA由NSSA/Totally NSSA特殊区域当中ASBR引入的LSA(特殊区域中外部路由的LSA)</table>

> 图片内容识别

LSA | Link-id | ADV-Router | Content | Area

1(P2P) | Route-id | Route-id | neighbor-id ; prefix/mask ; ip address ; metric | Intra-area

1(MA) | Route-id | Route-id | DR-address ; ip address ; metric no mask | Intra-area

2 | DR的地址 | DR-Route-id | mask ; attach neighbor | Intra-area

3 | 区域间路由 | ABR-Route-id | prefix/mask ; metric | Inter-area

4 | ASBR-Route-id | ABR-Route-id | metric | Intra-area

5 | 外部路由 | ASBR-Route-id | prefix/mask ; metric-type ; metric ; FA | All-area

show ip ospf database //查看OSPF数据库目录。

一类二类LSA能够计算得出本区域内部的路由条目,其产生的路由标识为0路由

三类LSA能够计算得出区域之间的路由条目

四类和五类LSA能够计算得出外部路由条目。

**其产生的路由标识为0路由**

Metric-type=1的五类LSA计算得出0E1路由;Metric-type=2的五类LSA计算得出0E2路由。

1- Type LSA.

show ip ospf database Router

//查看路由器的类LSA。

> 图片内容识别

LS age: 165 //寿命

(0-3600)

Options: (No TOS-capability, DC) //特性

LS Type: Router Links //标识

LSA link type

Link State ID: 1.1.1.1 //关于哪种类型的LSA。(由1.1.1.1通告关于router-id为1.1.1.1的路由器所对应的它的链路状态情况。)

Advertising Router: 1.1.1.1 //标识由谁通告的LSA。

LS Seq Number: 80000009 //LSA的序列号。(判断LSA的新旧,避免重复)

Checksum: 0x905F //校验位。

Length: 48 //LSA的长度

Number of Links: 2 //通告了几条链路的LSA。

Link connected to: a Stub Network

(Link ID) Network/subnet number: 10.18.1.1

(Link Data) Network Mask: 255.255.255.255

Number of MTID metrics: 0

TOS 0 Metrics: 1

Link connected to: a Transit Network

(Link ID) Designated Router address: 1.1.123.3 //该链路上DR的接口地址

(Link Data) Router Interface address: 1.1.123.1 //本路由器的1.1.123.1 接口地址链接在一条链路

Number of MTID metrics: 0 //Metric

TOS 0 Metrics: 1

19 (Link Data) Router Interface address: 1.1.123.1 //本路由器的1.1.123.1 接口地址链接在一条链路 20 Number of MTID metrics: 0 //Metri 21 TOS 0 Metrics: 1

**LSA的序列号：**

范围0x80000000 0x7FFFFFFF

**//LSA的范围.**

1000 0000 0000 0000 0000 0000 0000 0000 / 0111 1111 1111 1111 1111 1111 1111 1111

**1表示（- 号）**

**0表示（+号）**

//第一位不要看..雨管他.

**序列号越大约优异.**

路由器如何选举最优的LSA存放到数据库.

比较LSA的序列号，大的优先.

**比较校验位，大的优先.**

如果收到一条相同的LSA，且该LSA的老化时间为3600s，则选举它作为最优的LSA替换存放到数据库。（如果路由器收到了LSAage=3600s，则知道LSA已经不可用，需要老化，则直接将其作为最优的LSA存放到数据库。并最终将该数据库条目删除。）

如果两条相同内容的LSA其老化时间差距大于15分钟，则选举老化时间比较小的。

如果以上四条都比较不出，则认为两条LSA相同。

次.

OSPF既是触发更新，也是周期更新

EIGRP和BGP都是触发更新.

在OSPF的网络类型为Broadcast的情况下，必须使用一类和二类LSA才能够计算得出本区域当中的路由。

**LSA由谁通告**

**LSA通告的范围.**

**·如何算路由.**

一类LSA由路由器自己进行通告，通告关于自己的链路状态信息。

在本区域当中传递，本区域的所有路由器都能够看到全部区域设备的一类LSA。

**·LSA由谁通告**

**·LSA通告的范围.**

一类LSA由路由器自己进行通告，通告关于自己的链路状态信息。

在本区域当中传递，本区域的所有路由器都能够看到全部区域设备的一类LSA。

将会通告路由器链路的接口地址，链路上DR的地址，以及链路上的Metric.

没有链路的掩码

**二类LSA**

show ip ospf database network

**类LSA.**

//查看本区域的所有链路上DR通告的二

**类LSA.**

LSA age: 1090

Options: (No TOS-capability, DC)

LSA Type: Network Links

Link State ID: 1.1.123.3 (address of Designated Router)

对应链路上的情况.

Advertising Router: 3.3.3.3

LSA Seq Number: 80000002

Checksum: 6x2887

Length: 36

Network Mask: /27

Attached Router: 3.3.3.3

Attached Router: 1.1.1.1

Attached Router: 2.2.2.2

ID.

二类LSA是由本区域的DR进行通告，通告DR接口链路上的掩码以及链路上的成员Router-ID

在本区域当中传递，本区域的所有路由器都能够看到全部区域设备链路上的DR以及链路的掩码情况。

P2P网络类型的情况下，只需要一类LSA即可计算路由。

一类LSA由路由器自己通告，将会通告接口链路的地址，掩码，以及对端设备的Router-ID.

在本区域当中传递.

**三类LSA**

由ABR通告，直接通告区域之间的路由条目网络号+掩码，将路由条目在区域与区域之间通告。

·ABR可以将非区域0的一类、二类LSA，转化到区域0当中通告三类LSA.

通过以上两步可以解决区域0和非区域0之间互访的问题。

ABR可以将区域0的三类LSA通告的非区域0产生三类LSA。

ABR可以将区域0的三类LSA通告的非区域0产生三类LSA。

通过以上这一步可以解决非区域0与非区域0之间的互相访问。

ABR不会将非区域0的三类LSA再转换到区域0。（所有的非区域0的三类LSA都来自于区域0。）

ABR不会把非区域0已有一类二类LSA所对应的三类LSA条目再从区域0引入到非区域0。

**OSPF算路由：**

当路由器通过LSDB画出网络拓扑之后，将会计算每一个去往目的网段的Metric之和，最小的最优。

**Metric计算：**

计算本路由器去往目的网段的 出方向 链路Metric之和。 = 本路由器去往目的网段出方向的接口COST之和。

Metric = 接口的 cost = OSPF 参考带宽（默认 10^8 bps，即 100 Mbps） ÷ 接口带宽

参考带宽：auto-cost reference-bandwidth 100

**如何调整接口的COST：**

调整OSPF的参考带宽（很少用）

接口下直接使用“ip ospf cost <cost_value>” //使用该命令直接调整接口的COST

```
R1(config)#int g0/0
```

```
R1(config-if)#ip ospf cost 10000
```

**五类LSA**

**重分布：**

可以把其它协议的路由条目以外部路由的形式引入到本动态路由协议。

只有提交到路由表的数据库条目能够被重分布引入本动态路由协议

重分布需要讲究一个入向随俗。

router ospf 1

redistribute <type> subnets

//subnets必须添加。

```
R5#show ip ospf database external
```

OSPF Router with ID (5.5.5.5) (Process ID 1)

Type-5 AS External Link States

LS age: 219 Options: (No TOS-capability, DC, Upward) LS Type: AS External Link LS Link State ID: 100.1.1.0 (External Network Number) Advertising Router: 5.5.5.5 LS Seq Number: 80000001 Checksum: 0x2105 Length: 36 Network Mask: /24 Metric Type: 2 (Larger than any Link state path) MTID: 0 Metric: 20 Forward Address: 0.0.0.0 External Route Tag: 0

当重分布引入数据库条目进入OSPF时，OSPF默认会给这些外部路由条目种子Metric=20

OSPF引入的第五类LSA有两种Metric-Type，默认情况下OSPF会以Metric-type=2引入外部路由。

Metric-type=2，种子Metric默认为20，路由器针对于Metric-type=2的五类LSA计算得出的路由条目直接提交种子metric到路由表。

Metric-type=1，种子Metric默认为20，路由器针对于Metric-type=1的五类LSA计算得出的路由条目需要提交种子Metric+Forward-Metric

当五类LSA的Forward-address=0.0.0.0的情况是，Forward-Metric=本路由器去往ASBR的开销。

ASBR（自治系统边界路由器）：在OSPF里重分布引入五类LSA（外部路由）的路由器就是ASBR。

五类LSA由ASBR通告，可以在整个OSPF的网络传递，并且传递的过程当中ADV Router-ID不会发生变化，所有的路由器都将会知道该五类LSA是由谁引入的。

```
R5(config-router)#redistribute <type> subnets metric-type 1
```

> 💡 通过此命令可以将引入的五类LSA改为Metric-

由ABR通告，通告关于ASBR的位置，以及去往ASBR的Metric。

**解决非区域0未接壤区域0的方法：**

**方法一：魔道修法**

使用GRE隧道。

> 图片内容识别

**R2:**

interface Tunnel0

ip address 172.16.12.1 255.255.255.0 //指定隧道的IP地址。

tunnel source 1.1.24.2 //指定隧道源地址

tunnel destination 1.1.24.4 //指定隧道目的地址

ip ospf 1 area 0

**R4:**

interface Tunnel0

ip address 172.16.12.2 255.255.255.0

tunnel source 1.1.24.4

tunnel destination 1.1.24.2

ip ospf 1 area 0

R2 Tunnel口被激活运行OSPF,则将会

[(172.16.12.1 ---> 224.0.0.5 ospf Hello包。

1.1.24.2 ---> 1.1.24.4 )]

通过Tunnel建立起来的OSPF邻居关系默认是P2P网络类型,且Tunnel口的OSPF COST = 1000。

**方法二：正典 *******

**OSPF虚链路.**

> 图片内容识别

router ospf 1

area <area_ID> virtual-link <router-id>

跨越的区域 对方的Router-ID

本路由器需要跨过那一个区域与对方(router-id)建立起OSPF

路由器上会自动创建一个虚拟接口 OSPF_VL0接口,如果多个虚链

只能够跨越一个区域使用

不能够跨越特殊区域建立虚链路

**不能跨越区域0建立虚链路**

OSPF的路由条目过滤：邓典

使用工具：distribute-list

使用场景：仅限于入方向或本地重分布引入OSPF基于协议的过滤。

Distribute-list在距离矢量动态路由协议当中常常使用，主要用于过滤路由条目。

但是，OSPF通告的是LSA（链路状态信息）

Distribute-list在OSPF的入方向调用，意思是，当把数据库的条目计算得出路由，准备将路由提交到路由表时，进行过滤。

> 图片内容识别

router ospf 1

router-id 1.1.1.1

distribute-list 1 in

access-list 1 deny 10.10.5.0

access-list 1 permit any

当把LSA计算得出路由提交到路由表时,利用分发列表调用ACL做过滤,针对于10.10.5.0路由过滤掉,其它路由允许提交到路由表。

<a id="day-5"></a>

## Day 17：OSPF的汇总,OSPF LSA过滤

被汇总的类一类的LSA所在区域 汇总之后的类LSA的网络号和掩码

谁引入的LSA,让谁去做汇总。

**域间汇总:**

进行三类LSA的汇总。

当ABR将区域的一类二类LSA转换为三类LSA时才能够做汇总。.针对于三类LSA通告到其它区域时不能够进行汇总。

可以在ABR上做。

router ospf <process_ID>

area <area_ID> range <network number> <mask> //在ABR上做域间汇总

被汇总的一类二类LSA所在区域 汇总之后的类LSA的网络号和掩码

被汇总路由所包含的明细路由将会被抑制（即抑制明细）。只有至少存在一条明细路由,汇总才能够存在。路由器会自动产生一条指向null0的防环路由。

```
R2(config-router)#no discard-route internal
```

```
R1(config-router)#no discard-route external
```

**某种意义上的LSA过滤**

告,相当于过滤。

**域外汇总:**

进行五类LSA的汇总。

当ASBR将外部路由以五类LSA的方式引入到OSPF时才能够做汇总。

只能够在ASBR上做。

router ospf <process_ID>

summary-address <network number> <mask>

**某种意义上的LSA过滤**

summary-address <network number> <mask> not-advertise

当于过滤。

**OSPF的LSA过滤**

OSPF的三类LSA的过滤。

前缀列表: ip prefix-list permit/deny a.b.c.d/length ge X le Y

网络号/前面多少bit固定 掩码最小长度 掩码最大长度Y

如果不写ge,则ge=length

如果不写le,则le=32

如果不写ge,le,则ge=le=length。

ip prefix-list Test seq 5 deny 100.1.2.0/24

ip prefix-list Test seq 10 deny 100.1.3.0/24

ip prefix-list Test seq 15 permit 0.0.0.0/0 le 32

router ospf 1

area 2 filter-list prefix Test out

三类LSA时,调用前缀列表做过滤

ip prefix-list Test seq 5 deny 100.1.2.0/24

ip prefix-list Test seq 10 deny 100.1.3.0/24

ip prefix-list Test seq 15 permit 0.0.0.0/0 le 32

router ospf 1

area 0 filter-list prefix Test in

LSA时,调用前缀列表做过滤。

area <area_ID> filter-list prefix <word> out

过滤

area <area_ID> filter-list prefix <word> in

过滤。

//禁止100.1.2.0/24

//禁止100.1.3.0/24

//放行其它的全部所有路由

//将区域2的一类二类LSA通告到其它区域的

//禁止100.1.2.0/24

//禁止100.1.3.0/24

//放行其它的全部所有路由

//将其它区域的LSA引入到区域0产生三类

//将其它区域的LSA引入到区域0产生三类

帮我识别每个PDF中的文字。所有文字都要识别输出，不要省略。不要总结。按照day日期大小进行排序

<a id="day-6"></a>

## Day 18-19：OSPF通告默认路由的方式,OSPF选路(上)(下),OSPF特殊区域

OSPF通告默认路由。

OSPF下发的默认路由五类LSA会自带一个Tag值，Tag等于ASBR的OSPF进程ID。例如ASBR上使用的是router ospf 15，则下发的5类LSA会携带tag=15。路由器将会以五类LSA的方式向整个OSPF网络下发该默认路由。默认Metric-type 

2

=2 ，默认的种子Metric=1

有条件地注入默认路由

默认情况下，有条件注入默认路由的条件是：路由器路由表中需要有一条默认路由（任何协议的都可以）

```
R5(config)#router ospf 1
```

```
R5(config-router)#default-information originate
```

> 💡 有条件下发默认路由

```
R5(config-router)#default-information originate ? metric OSPF default metric metric-type OSPF metric type for default routes type,默认是2. route-map Route-map reference <cr>
```

**手工指定条件：**

路由器表中需要存在“某一条路由（自己指定）”，只要该路由存在，则可以下发默认路由

ip prefix-list DEF seq 5 permit 1.1.56.0/24 1.1.56.0/24 route-map DEF permit 10 行为是允许/匹配 match ip address prefix-list DEF router ospf 1 default-information originate route-map DEF 发默认路由。

//利用前缀列表匹配上 //创建名为DEF的route-map设定 //抓取出前缀列表匹配的路由 //当满足route-map的条件时下

**无条件地注入默认路由**

```
R5(config)#router ospf 1
```

```
R5(config-router)#default-information originate always
```

**OSPF的选路方式**

**0路由的选路**

通过相同区域的一类二类LSA计算得出相同的0路由。

先比较路由条目的Metric值，小的优先，如果Metric值相同，则等价负载。

通过不同区域的一类二类LSA计算得出的相同0路由

先比较路由条目的Metric值，小的优先，如果Metric值相同，则优选区域ID比较大的路由。

**0IA路由的选路**

0路由永远优先于0IA路由，不考虑Metric值大小。 0>0IA。

当通过不同区域的三类LSA计算得出相同的0IA路由时

当没有区域0的三类LSA时，先比较路由条目的Metric值，小的优先，Metric值相同，则等价负载。

**先。）**

当有区域0的三类LSA时，优先选择区域0的三类LSA，不考虑Metric。（所有非区域0的三类LSA都来自于区域0。区域0的三类LSA绝对优

**0E路由选路**

0IA路由永远优先于0E路由，不考虑Metric大小。 0IA 

>

> 0E

Metric-Type 

1

=1 >Metric 

2

=2 ，0E1 

>

> 0E2

**0E2路由的选路**

当存在两条5类LSA计算得出的相同0E2路由时，先比较种子Metric，小的优先。

种子Metric相同，则比较Forward-Metric，小的优先。Forward-metric相同，则等价负载。

当Forward-address 

0.0.0.0

=0.0.0.0 时，Forward-metric 

= 本路由器去往ASBR的Metric。

0E2路由只是提交5类LSA到路由表时直接提交种子Metric，但并不代表不计算。

**0E1路由的选路**

当存在两条五类LSA计算得出的相同0E1路由时，直接比较总Metric，总Metric小的优先，如果总Metric相同，则等价负载。

减少区域内部的LSA条目且不影响外部的访问。

Stub

Stub区域可以阻止其它区域的四类/五类LSA进入到stub特殊区域。ABR将会作为门神将其它区域四类/五类LSA隔离在外。

```
R1(config)#router ospf 1
```

```
R1(config-router)#area 2 stub
```

> 💡 将区域2配置为特殊区域stub。

设备会将运行在区域2当中的接口发送的Hello包当中external routing字段变为0，表示本区域不支持外部路由。

如果需要将一个区域配置为特殊区域，整个区域的所有设备都需要配置，否则邻居无法建立。

ABR在过滤四类五类LSA的同时会下发一条三类LSA的默认路由进入stub特殊区域以作代替，默认的初始Metric=1。

```
R2(config)#router ospf 1
```

```
R2(config-router)#area 2 default-cost 28
```

> 💡 调整ABR下发到stub的默认路由初始

Metric

stub区域不能够引入四类五类LSA，不可以存在ASBR。

area 8不能够成为stub特殊区域。

虚链路所在的区域也不可以成为stub特殊区域。

totally Stub

在原有stub特殊区域过滤四类/五类LSA的基础之上，再一次能够过滤掉三类LSA。其它区域的三类LSA也不能够进入到Totally Stub。

**只需要在ABR上做：**

```
R2(config)#router ospf 1
```

```
R2(config-router)#area 2 stub no-summary
```

> 💡 不要向区域2注入三类LSA。

同样，ABR会下发一条三类LSA的默认路由进入Totally stub特殊区域，默认初始Metric=1。

NSSA(not-so-stubby-area)

nssa特殊区域可以阻止其它区域的四类/五类LSA进入到nssa特殊区域。ABR将会作为门神将其它区域四类/五类LSA隔离在外。

但是NSSA区域中 可以存在ASBR，可以重分布 引入外部路由

```
R1(config)#router ospf 1
```

```
R1(config-router)#area 2 nssa
```

> 💡 将区域2配置为特殊区域nssa。

设备会将运行在区域2当中的所有接口发送的hello包当中NSSA字段置为1，表示本区域是nssa特殊区域。

如果需要将一个区域配置为特殊区域，整个区域的所有设备都需要配置，否则邻居无法建立。

NSSA特殊区域，ABR不会自动向区域当中注入默认路由。如果需要注入默认路由，可以在ABR上做：

```
R2(config)#router ospf 1
```

```
R2(config-router)#area 2 nssa default-information-originate
```

引入的7类LSA与五类LSA相同，种子metric=20，默认Metric-type=2。

```
R2(config-router)#area 2 nssa default-information-originate ?
```

metric OSPF default metric

metric-type OSPF metric type for default routes

Metric-type

```
R2#show ip ospf database nssa-external
```

Metric-type=1 的7类LSA计算得出的为0N1路由。

Metric-type=2 的7类LSA计算得出的为0N2路由。

只有NSSA特殊区域中才能够存在7类LSA。

当NSSA特殊区域的7类LSA需要向普通区域传递时，ABR将会把7类LSA转换成为五类LSA通告到普通区域。ABR将会成为普通区域中的ASBR，因为它引入了五类

LSA.

ABR在七转五的时候，LSA当中的参数都不会更改。

如果有多个ABR，则只有Router-id较大的路由器会做7转5。

Totally NSSA

在原有NSSA特殊区域过滤四类/五类LSA的基础之上，再一次能够过滤掉三类LSA。其它区域的三类LSA也不能够进入到Totally NSSA。

Totally NSSA也可以存在ASBR。引入的外部路由以7类LSA存在。

**只需要在ABR上做：**

```
R2(config)#router ospf 1
```

```
R2(config-router)#area 2 nssa no-summary
```

> 💡 ABR不向区域2注入三类LSA。

Totally NSSA区域中，ABR可以自动注入默认路由，以三类LSA的方式进行，默认的初始Metric=1。

```
R2(config)#router ospf 1
```

<a id="day-7"></a>

## Day 20：OSPF的FA地址规则,OSPF的ON路由选路方式

当Forward-address = 0.0.0.0时,Forward-Metric = 本路由器去往ASBR Router-ID的Metric。当Forward-address 不为0时,Forward-metric = 本路由器去往Forward-address的Metric。Forward-address真正指明引入外部路由的路由器是谁。

**ON路由的选路方式**

**ON2路由的选路**

与OE2路由的比较相同，先比较种子Metric，小的优先，种子metric相同，则比较Forward-metric，小的优先，如果Forward-metric相同，则等价负载。

**ON1路由的选路**

与OE1路由比较相同，直接比较总Metric，总metric小的优先，如果总Metric相同，则等价负载。

OE1路由VS ON1路由 小心bug V10S≤16.2 100%触发。

比较总Metric值，小的优先，如果总Metric相同，OE1>ON1

OE2路由VS ON2路由 小心bug

先比较种子Metric值，小的优先，种子Metric相同则比较Forward-metric，小的优先，如果Forward-metric相同，则OE2>ON2。

OE1路由 VS ON2路由

优选OE1路由，Metric-type=1的LSA永远优先于Metric-type=2的LSA，不考虑种子Metric和Forward-metric

OE2路由VS ON1路由

优选ON1路由，Metric-type=1的LSA永远优先于Metric-type=2的LSA，不考虑种子Metric和Forward-metric

整个OSPF的选路可以总结为 

0

>

0

0>0 IA>OE>ON，但是OE和ON有特殊情况，Metric-type=1>Metric-type=2

Forward-address 地址的规则。

在NSSA特殊区域重分布直连路由进入OSPF：

当路由器有Loopback接口运行OSPF

最早运行OSPF的Loopback接口地址将会成为Forward-address。

show ip ospf interface brief

//loopback接口会按照运行顺序从旧到新排列。

当路由器没有Loopback接口运行OSPF

最新运行OSPF的物理接口地址将会成为Forward-address。

show ip ospf interface brief

//物理接口会按照运行顺序从新到旧排列。

在NSSA特殊区域重分布其它协议路由进入OSPF：

如果运行其它协议的路由器接口并没有运行OSPF

结果与上方一致

如果运行其它协议的路由器接口也运行了OSPF

Forward-address = 被重分布协议的路由条目下一跳地址。

在普通区域重分布数据库条目进入OSPF时

重分布的直连路由，另一个协议的路由进入到OSPF并且运行其它协议的接口没有运行OSPF时

Forward-address = 0.0.0.0

重分布其它协议路由条目进入OSPF，并且运行该其它协议的接口同样运行了OSPF。

Forward-address = 被重分布协议的路由条目下一跳地址。

如果一台路由器既运行在普通区域也运行在NSSA特殊区域，则按照普通区域看待

<a id="day-8"></a>

## Day 21-22：OSPF 路由过滤（TAG）与 OSPF 认证

利用tag值针对于路由条目做过滤

summary-address 100.1.0.0 255.255.252.0 tag 2

route-map killtag2 deny 10

**匹配 TAG 2 并指定行为 deny。**

match tag 2

route-map killtag2 permit 20

放行其它所有路由

router ospf 1

distribute-list route-map killtag2 in

**OSPF的认证:**

**明文认证**

路由器之间的认证信息使用明文交互

**接口下开启OSPF认证**

在路由器的接口下配置明文密钥,接口下开启认证.

```
R4(config)#interface g0/1
```

```
R4(config-if)#ip ospf authentication-key cisco123
```

```
R4(config-if)#ip ospf authentication
```

```
R4(config)#router ospf 1
```

```
R4(config-router)#area 1 virtual-link 10.10.2.2 authentication-key cisco123 //虚链路接口配置认证密钥
```

```
R4(config-router)#area 1 virtual-link 10.10.2.2 authentication
```

**OSPF区域认证**

在路由器的接口下配置明文密钥,在进程下针对于区域开启认证.

```
R4(config)#interface g0/1
```

```
R4(config-if)#ip ospf authentication-key cisco123
```

```
R4(config)#router ospf 1
```

```
R4(config-router)#area 1 virtual-link 10.10.2.2 authentication-key cisco123 //虚链路接口配置认证密钥
```

```
R4(config-router)#area 0 authentication
```

本路由器所有运行在区域0的接口都会自动开启明文认证.

**加密认证**

路由器之间的认证信息使用加密交互

**MD5加密.**

**接口下开启OSPF认证**

在路由器的接口下配置MD5密钥,接口下开启认证.

```
R4(config)#interface g0/1
```

```
R4(config-if)#ip ospf message-digest-key 1 md5 cisco123
```

```
R4(config-if)#ip ospf authentication message-digest
```

```
R4(config)#router ospf 1
```

```
R4(config-router)#area 1 virtual-link 10.10.2.2 message-digest-key 1 md5 cisco123 //虚链路接口配置MD5加
```

密钥

```
R4(config-router)#area 1 virtual-link 10.10.2.2 authentication message-digest
```

**密认证.**

接口下使用非原生的MD5加密认证

```
R4(config)#key chain OSPF_AUTHER_N_STORE
```

```
R4(config-keychain)#key 1
```

```
R4(config-keychain-key)#key-string cci3
```

```
R4(config-keychain-key)#cryptographic-algorithm hmac-sha-384
```

```
R4(config)#interface g0/1
```

```
R4(config-if)#ip ospf authentication key-chain OSPF_AUTHER_N_STORE
```

**开启认证.**

**OSPF区域认证**

在路由器的接口下配置MD5密钥,在进程下针对于区域开启认证.

```
R4(config)#interface g0/1
```

```
R4(config-if)#ip ospf message-digest-key 1 md5 cisco123
```

```
R4(config)#router ospf 1
```

```
R4(config-router)#area 1 virtual-link 10.10.2.2 message-digest-key 1 md5 cisco123 //虚链路接口配置MD5加
```

密钥

启MD5认证。

**空认证**

路由器之间开启认证但是不需要交换认证信息路由器接口下没有配置任何的密钥但是开启了认证。

OSPF的冷门过滤LSA的命令。

```
R5(config)#int g0/0 
R5(config-if)#ip ospf database-filter all out LSA. 但收。
```

> 💡 该接口哪怕有邻居不向对方推送任何

OSPF忽略MTU检测。

```
R5(config)#int g0/1 
R5(config-if)#ip ospf mtu-ignore MTU检测。
```

> 💡 接口在建立邻居关系时忽略

WOLF-LAB 网络技术实验室

---
