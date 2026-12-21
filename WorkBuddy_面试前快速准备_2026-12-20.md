# 面试前快速准备手册（网络工程师 / 网络测试 / 技术支持方向）

> **整理日期**：2026-12-20
> **适用场景**：面试前 1–2 小时快速过一遍；也适用于一面/二面/HR 面前的复盘。
> **素材来源**：`D:\面试` 全部 20 场面试（网络运维、网络工程师、设备测试、技术支持、售后、NOC）中反复出现的知识点 + 2 场行业前辈交流的技术提示。
> **重要度标记**：★★★ = 高频必背（几乎每场都问）｜★★ = 常考（被问过多次）｜★ = 偶发（知道即可）
> **配套文档**：《面试题汇总_2026-12-20.md》——按题给答案；本手册按**知识点系统讲解**，适合建立框架和临考冲刺。

---

- [零、考前 90 分钟怎么用这本手册](#guide)
- [模块一　网络基础与转发原理 ★★★](#m1)
  - [1.1 分层模型：一句话把 OSI 和 TCP/IP 对上](#s1)
  - [1.2 IP 地址：私网、特殊地址、掩码](#s2)
  - [1.3 二层转发：交换机到底做了什么](#s3)
  - [1.4 三层转发：PC1 ping PC2 的完整七步](#s4)
  - [1.5 跨 VLAN 通信：单臂路由 vs SVI（容易混的两个概念）](#s5)
  - [1.6 MTU 与分片 ★★](#s6)
  - [1.7 物理层与光模块/光纤 ★★](#s7)
  - [1.8 IPv4 vs IPv6 ★](#s8)
- [模块二　路由协议总论与静态路由 ★★](#m2)
  - [2.1 路由表与路由来源](#s9)
  - [2.2 三类路由协议（必背对比）](#s10)
  - [2.3 选型：为什么「EIGRP/OSPF/BGP 谁更好」是陷阱题](#s11)
  - [2.4 静态路由、默认路由、回程路由](#s12)
- [模块三　OSPF ★★★](#m3)
  - [3.1 基本术语（面试开场必背）](#s13)
  - [3.2 工作过程与配置](#s14)
  - [3.3 邻居状态机（7 状态 + 报文对应）](#s15)
  - [3.4 LSA 类型全表（高频）](#s16)
  - [3.5 特殊区域：从 Stub 到 Totally NSSA](#s17)
  - [3.6 邻居起不来排查矩阵（按状态背这一张表就够）](#s18)
  - [3.7 实验/项目话术（OSPF 多区域）](#s19)
- [模块四　BGP ★★★](#m4)
  - [4.1 基本概念](#s20)
  - [4.2 最简配置模板](#s21)
  - [4.3 EBGP / IBGP 差异与防环三件套](#s22)
  - [4.4 选路原则（必背顺序）](#s23)
  - [4.5 路由过滤工具全景](#s24)
  - [4.6 流量调度：Local_Pref / MED / AS_PATH / Community / PBR](#s25)
  - [4.7 邻居建立失败排查](#s26)
  - [4.8 MPLS L3VPN 要点（华三测试二面问过，★★）](#s27)
- [模块五　交换、二层特性与高可用 ★★](#m5)
  - [5.1 交换机开局配置清单（被问多次）](#s28)
  - [5.2 链路聚合与 LACP](#s29)
  - [5.3 VRRP / HSRP / GLBP](#s30)
  - [5.4 STP / RSTP / MSTP 与 BPDU ★★](#s31)
  - [5.5 堆叠与虚拟化 ★](#s32)
- [模块六　接入与应用协议 ★★](#m6)
  - [6.1 DHCP（必背）](#s33)
  - [6.2 3A 与远程登录（AAA / RADIUS / TACACS+ / SSH）](#s34)
  - [6.3 PoE ★](#s35)
  - [6.4 组播：IGMP / PIM / 组播转发 ★★](#s36)
  - [6.5 OLT / ONU / PON（接入网） ★](#s37)
- [模块七　网络安全与策略控制 ★★](#m7)
  - [7.1 ACL（访问控制列表）](#s38)
  - [7.2 ACL vs Route-Policy/Route-Map](#s39)
  - [7.3 静态路由 vs 策略路由（PBR）vs 路由策略](#s40)
  - [7.4 防火墙与安全体系](#s41)
  - [7.5 服务器安全检测（给一台服务器如何做安全检查）](#s42)
- [模块八　数据中心、云、虚拟化与广域网 ★★](#m8)
  - [8.1 Spine-Leaf（叶脊架构）](#s43)
  - [8.2 VXLAN / EVPN / SDN / SD-Access / SD-WAN](#s44)
  - [8.3 虚拟化](#s45)
  - [8.4 存储与 RAID](#s46)
  - [8.5 数据库高可用（会讲方案即可）](#s47)
  - [8.6 CDN / IDC 选址 / 全球多机房架构与监控 ★★](#s48)
  - [8.7 云网络（AWS）★](#s49)
- [模块九　Linux 运维基础 ★★★](#m9)
  - [9.1 命令地图（按场景背，不按字母背）](#s50)
  - [9.2 权限](#s51)
  - [9.3 磁盘/内存/CPU/硬件排查](#s52)
  - [9.4 Linux 网络配置](#s53)
  - [9.5 SSH/服务器无法登录 & ping 不通排障树（高频）](#s54)
- [模块十　Python、自动化测试与 AI ★★☆](#m10)
  - [10.1 Python 在网络工程/测试中的能力地图](#s55)
  - [10.2 自动化测试框架分层：AW / SAW / 用例](#s56)
  - [10.3 AI 时代对网络工程师的影响（观点题）](#s57)
  - [10.4 Python / Linux / AI 工具实测准备（面试常追问）](#s58)
- [模块十一　网络测试专项 ★★★（测试岗核心）](#m11)
  - [11.1 测试流程与缺陷管理](#s59)
  - [11.2 QoS 全解（PQ/WRR/CAR/双速三色桶——简历被追问的重灾区）](#s60)
  - [11.3 测试岗面试常见追问（答法）](#s61)
- [模块十二　场景排障与综合表达 ★★☆](#m12)
  - [12.1 排障方法论（所有「如何排查」题的万能骨架）](#s62)
  - [12.2 项目与经历表达（STAR + 三个素材卡）](#s63)
  - [12.3 非技术但技术相关的高频问答](#s64)
  - [12.4 面试前 15 分钟自检清单](#s65)
- [附录 A　考前 15 分钟速览卡（口诀 + 数字）](#appa)
- [附录 B　华为 VRP / 思科 IOS 命令速查对照](#appb)
- [附录 C　临考自检表（打勾用）](#appc)

---

<a id="guide"></a>
## 零、考前 90 分钟怎么用这本手册

| 时间 | 做什么 | 对应章节 |
|---|---|---|
| 0–15 min | 过一遍「高频口诀 + 易错清单」，把记混的概念纠偏（如单臂路由≠SVI、BGP 无 Hello） | 附录 A、各模块「一句话记忆」 |
| 15–45 min | 精读 ★★★ 模块：转发流程 → OSPF → BGP → Linux → 测试/QoS（按投递岗位取侧重） | 模块一～四、九、十一 |
| 45–65 min | 扫 ★★ 模块：交换高可用、DHCP/组播/OLT、安全策略、数据中心/云 | 模块五～八 |
| 65–80 min | 准备「项目话术 + 反问 + 英文 STAR」，并对简历逐词自查（写了的必须会） | 模块十二、附录 C |
| 80–90 min | 只看附录 A 速览卡 + 附录 B 命令速查，闭眼复述 | 附录 A、B |

**一分钟定位（按岗位取重点）**
- **网络运维/售后/技术支持**：模块一～七 + 模块十二（排障）＋ 设备开局/认证登录/VRRP/光模块。
- **网络设备测试（华为/新华三测试、自动化）**：模块十一（QoS、用例设计、缺陷）＋ 模块十（AW/SAW、AI 脚本）＋ 模块一/三/四（原理被追问）。
- **数据中心/云/CDN（白山云、IDC 类）**：模块八（Spine-Leaf、VXLAN、MPLS、选址与监控）＋ 模块一/十二（排障思路）。
- **外企/NOC（苹果、亚马逊类）**：模块九 Linux ＋ 模块十二（NOC 值班、英文 STAR、合规意识）＋ 运维流程（ITIL）。

---

<a id="m1"></a>
## 模块一　网络基础与转发原理 ★★★

<a id="s1"></a>
### 1.1 分层模型：一句话把 OSI 和 TCP/IP 对上

- **OSI 七层（自下而上）**：物理层 → 数据链路层 → 网络层 → 传输层 → 会话层 → 表示层 → 应用层。
- **TCP/IP 四层**：网络接口层（物理+链路）→ 网际层（IP）→ 传输层（TCP/UDP）→ 应用层（会话+表示+应用）；教学常用**五层**（物理、链路、网络、传输、应用）。
- **各层干什么/代表协议（背这一列就够答题）**：
  | 层 | 核心职责 | 代表协议/技术 |
  |---|---|---|
  | 物理层 | 比特流、电气/机械/介质、编码 | 以太网物理层、光纤/双绞线、光模块、RJ45 |
  | 数据链路层 | 成帧、MAC 寻址、差错检测、介质访问 | Ethernet、802.1Q(VLAN)、STP、PPP、HDLC、LACP、ARP（介于二三层） |
  | 网络层 | 逻辑寻址、路由转发、分片 | **IP、ICMP、OSPF(IP 89)、IS-IS、BGP(TCP 179)、IGMP(IP 2)、PIM(IP 103)、VRRP(IP 112)、IPsec、GRE** |
  | 传输层 | 端到端、端口复用、可靠/不可靠 | **TCP、UDP** |
  | 会话层 | 会话建立/管理/终止 | RPC、NetBIOS、TLS 握手部分 |
  | 表示层 | 编码、压缩、加密 | JPEG、ASCII、SSL/TLS 加密 |
  | 应用层 | 为用户提供服务 | HTTP/HTTPS(80/443)、DNS(53)、FTP(20/21)、SSH(22)、Telnet(23)、SMTP(25)、DHCP(67/68)、SNMP(161/162)、NTP(123) |
- **必背辨析**：OSPF 不是传输层！OSPF 直接跑在 IP 上（协议号 89）；BGP 跑在 TCP 179；RIP 跑在 UDP 520；DHCP 是应用层（UDP 67/68）；ARP 是「二层半」，把 IP 解析成 MAC。

<a id="s2"></a>
### 1.2 IP 地址：私网、特殊地址、掩码

- **私有地址（RFC1918，公网不可路由）**：`10.0.0.0/8`、`172.16.0.0/12`（**172.16–172.31**）、`192.168.0.0/16`。
- **特殊地址**：`127.0.0.0/8` 环回；`169.254.0.0/16` 链路本地（DHCP 失败自动分配）；`0.0.0.0/8` 本网络/默认路由；`224.0.0.0/4` 组播；`240.0.0.0/4` 保留（`255.255.255.255` 受限广播）；`100.64.0.0/10` 运营商 CGNAT。
- **陷阱**：`172.0.1.1` 是公网地址（只有 172.16–172.31 才是私网）。
- **掩码/反掩码**：子网掩码 1 表示网络位、0 表示主机位；**反掩码（通配符）**相反，0 表示必须匹配、255 表示忽略；`/24 = 255.255.255.0 = 0.0.0.255`。
- **CIDR/VLSM**：无类别域间路由（路由聚合，如 `192.168.0.0/24 + 192.168.1.0/24 → 192.168.0.0/23`）；变长子网掩码（不同网段不同掩码，省地址）；可用主机数 = 2^主机位 − 2（网络地址、广播地址不可用）；`/30` = 2 个可用（点对点互联常用），`/31` 可做点对点（RFC 3021），`/32` = 主机路由/Loopback。

<a id="s3"></a>
### 1.3 二层转发：交换机到底做了什么

- **三张关键表**：**MAC 地址表**（MAC + VLAN + 出接口 + 类型 + 老化时间）、**VLAN 表**、**ACL/端口安全等策略表**；交换机还有 **ARP 表**（三层交换机，SVI 用）。
- **转发流程（收到一个帧）**：
  1. 校验 FCS，错误丢弃；
  2. **源 MAC 学习**：在**入接口**把「源 MAC + 所属 VLAN + 入接口」写入 MAC 表（默认老化 300 s；若同一 MAC 出现在别的口 → 更新叫 **MAC 漂移**）；
  3. **查表**：按「目的 MAC + VLAN」查表；
  4. **转发**：命中单播 → 从出接口转发（若出接口=入接口则丢弃）；**未命中（未知单播）→ 同 VLAN 内泛洪**；**广播 → 同 VLAN 泛洪**；**组播 → 同 VLAN 泛洪（或按 IGMP Snooping 表转发）**；
  5. 干道链路打/剥 802.1Q **VLAN Tag**（4 字节，12 位 VID 支持 4094 个可用 VLAN），重算 FCS。**交换机不改 IP、不改 MAC。**
- **ARP 是谁的事**：「查不到 MAC 就发 ARP」是**主机或三层接口**的行为，不是交换机对未知单播的处理。主机流程：判断同网段？同网段直接 ARP 目的 IP；不同网段 ARP 网关 IP → 有 MAC 后封装。
- **VLAN 端口类型**（华为/H3C/Cisco 通用思想）：
  | 类型 | 收帧处理 | 发帧处理 | 用途 |
  |---|---|---|---|
  | **Access** | 无 tag 帧打上 PVID 的 tag | 剥离 tag 发无 tag | 接终端/服务器 |
  | **Trunk** | 带 tag 帧按 tag 接收（在 allow 列表内）；无 tag 帧打 PVID tag | 仅 **PVID VLAN 剥离 tag（untagged）**，其余 VLAN 带 tag | 交换机互联 |
  | **Hybrid（华为/H3C）** | 同 Trunk | 可自定义每个 VLAN 发 tag 或 untagged | 多 untagged VLAN 场景（如 IP 电话+PC 共口） |
  | **QinQ** | 外层再打一层运营商 VLAN tag（802.1ad） | 剥离外层 | 运营商二层 VPN 扩展 |
- **一句话记忆**：**源 MAC 入向学，目的 MAC 出向查；已知单播按表送，未知单播同 VLAN 泛；交换机不动 IP 和 MAC，只动 VLAN 标签。**

<a id="s4"></a>
### 1.4 三层转发：PC1 ping PC2 的完整七步

**场景**：PC1（192.168.1.10/24，网关 192.168.1.1）访问 PC2（192.168.2.20/24，网关 192.168.2.1），两台网关在三层交换机/路由器上，**所有 ARP、MAC 缓存已清空**。

1. **PC1 判网段**：`192.168.1.10/24` 与 `192.168.2.20` 不同网段 → 交给网关。
2. **ARP 网关**：ARP 缓存无网关 MAC → PC1 发 **ARP Request 广播**（谁是 192.168.1.1？）→ 网关回 **ARP Reply** → PC1 记录网关 MAC。
   - **所以清空缓存后第一个报文是 ARP 请求（广播），不是 ICMP。**
3. **PC1 封装发送**：源 IP=PC1、目的 IP=PC2、源 MAC=PC1、目的 MAC=**网关 MAC**；交换机/接入设备按二层转发到网关（三层交换机的 SVI/VLANIF 接口）。
4. **网关解封装查表**：检查目的 IP 非自己 → 查**路由表**做**最长匹配** → 找到去往 192.168.2.0/24 的路由（直连/静态/OSPF/BGP）→ **TTL 减 1、重算头部校验和** → 确定出接口与下一跳（若是直连 PC2，则先 ARP PC2 的 MAC；若有下一跳则 ARP 下一跳）。
5. **重封装（改写二层头）**：源 MAC=**出接口 MAC**，目的 MAC=**下一跳/PC2 的 MAC**；**IP 不变（无 NAT 时）**。
6. **逐跳重复第 4、5 步**：每台三层设备都是「解二层 → 查路由 → TTL−1 → 重写二层头」；二层交换机只查 MAC 表转发、不动 IP/TTL/MAC。
7. **PC2 回包（ICMP Echo Reply）**：PC2 同样要看网关（或路由此刻），**回程路由必须有**：若只有去程路由、没有回程路由，就是「去包能到、回包丢了 → ping 不通」的经典原因。

**记忆**：**IP 端到端不变；MAC 逐跳重写；TTL 逐跳减 1；回程对称才通。** 若中间有 NAT：源/目的 IP 与端口在 NAT 设备改写并建会话表，回包按会话表反向转换。

<a id="s5"></a>
### 1.5 跨 VLAN 通信：单臂路由 vs SVI（容易混的两个概念）

- **为什么要跨 VLAN 路由**：不同 VLAN = 不同广播域，二层隔离，互通必须经三层转发（网关）。
- **单臂路由**：一台**路由器**用**一个物理口**连**交换机 Trunk**，在路由器物理口上划**子接口**，每个子接口 `dot1Q termination vid X`（Cisco：`encapsulation dot1Q X`）+ 配该 VLAN 网关 IP + 开启 ARP 广播（`arp broadcast enable`）。数据：Host VLAN10 → Trunk 带 tag 10 → 路由器子接口剥 tag → 路由 → 从子接口重新打 tag 20 → 交换机转给 VLAN20 主机。
- **SVI / VLANIF（三层交换机）**：直接在**交换机**上为每个 VLAN 建三层接口（华为 `interface Vlanif 10` + IP；Cisco `interface Vlan 10` + IP；H3C `interface Vlan-interface 10`），主机网关指向各自接口；**交换机内部直连路由**完成 VLAN 间转发，数据不离开设备。
- **对比**：单臂路由省交换机三层能力成本、但单链路带宽瓶颈 + 单点、配置分散；SVI 线速硬件转发、网关与交换一体、可扩展性高，是园区/数据中心主流。**华为三层物理口**可用 `undo portswitch` → 直接配 IP 当路由口。
- **面试话术**：先讲清「跨 VLAN 必须走三层」，再讲两种实现，最后对比带宽/性能/场景。

<a id="s6"></a>
### 1.6 MTU 与分片 ★★

- **MTU**：接口一次能承载的最大 IP 报文长度，**以太网默认 1500 字节**（IP 层，不含 14 字节以太网头）；接口二层 MTU 常见 1518/1522（含头/标签）；巨型帧 Jumbo 可达 9000。
- **超限怎么办**：IPv4 若 **DF=1** → 直接丢弃并回 **ICMP 需要分片（Type 3, Code 4）**（实际被 ACL/防火墙挡掉更常见）；**DF=0** → 路由器分片（增加时延/分片丢失放大）。
- **协议对 MTU 的敏感点**：**OSPF 的 DD 报文不分片** → 两端 MTU 不一致会卡在 **ExStart/Exchange**；GRE 隧道额外 +24 字节、**VXLAN 额外 +50 字节**（外层 IP+UDP+VXLAN 头），覆盖网 MTU 不够会「小包通、大包挂」；TCP 用 **MSS** 协商（通常 = MTU−40），中间 MTU 小会丢包/PMTUD 黑洞。
- **排查方法**：`display interface X` / `show interface` 看接口 MTU；`ping -f -l 1472 对端`（**-f 不分片**，1472+28=1500；能通说明路径 MTU ≥1500）；`ping -f -l 1473` 应不通；逐跳改包长/抓包看 length；OSPF 可用 `ospf mtu-enable` 校验 DD MTU 或 `ignore mtu-check`（华为/思科相应命令）；核对覆盖网加封装后的要求。

<a id="s7"></a>
### 1.7 物理层与光模块/光纤 ★★

- **光模块封装**：SFP（1G/622M）、SFP+（10G）、SFP28（25G）、QSFP+（40G）、QSFP28（100G）、QSFP-DD（400G）；**双纤（TX/RX 各一芯）** vs **单纤双向 BiDi（一芯、两波长不同，如 1310/1550 配对）**；**单模模块必须配单模跳线，多模模块配多模跳线**。
- **单模 vs 多模**：
  | 项 | 单模（SMF） | 多模（MMF） |
  |---|---|---|
  | 纤芯 | 9/125 μm | 50/125 或 62.5/125 μm |
  | 护套颜色 | **黄色** | OM1/OM2 橙色、OM3/OM4 水蓝色（OM4 也有紫色）、OM5 绿色 |
  | 光源/波长 | 1310 nm / 1550 nm（DFB/EML） | 850 nm（VCSEL）多模激光 |
  | 距离 | 10 km–80 km+ | OM3 10G 300 m、OM4 10G 400 m、100G 100 m 左右 |
  | 典型场景 | 园区骨干/城域/运营商 | 机房内短距互联 |
- **接口起不来排查顺序**：① `display interface` 看物理 up/down、速率/双工是否两端一致、是否 shutdown；② 读**光功率**（`display transceiver verbose` / `show interfaces transceiver`，RX 是否在灵敏度~过载范围内，RX 弱=衰减/脏污/弯折/距离超限，RX 过强=需光衰）；③ 检查 **TX/RX 是否接反**（双纤要交叉）、BiDi 波长是否成对；④ 模块类型/速率/波长两端匹配、是否原厂兼容；⑤ 清洁端面、更换跳线、环回测试（`loopback internal`）区分模块/端口/链路；⑥ 光口 up 后看 STP 阻塞/VLAN 放行/聚合成员状态。
- **服务器硬件视角**（云上艾铂）：CPU（路×核）、内存（ECC/通道）、硬盘（SATA/SAS/NVMe 热插拔）、RAID 卡（带缓存/BBU）、网卡（电口/光口 1G/10G/25G/100G、Bond）、主板 PCIe、**BMC/带外管理口（iBMC/iDRAC/iLO/IPMI）**、冗余电源（1+1）、风扇；对应 Linux 查看见模块九。

<a id="s8"></a>
### 1.8 IPv4 vs IPv6 ★

- 地址 32 位（点分十进制）vs **128 位**（冒号十六进制，支持 `::` 零压缩、IPv4 映射 `::ffff:a.b.c.d`）。
- IPv6 报头固定 40 字节、**无首部校验和、无分片字段（由源端做分片、用扩展头）**、选项移到扩展头 → 路由器转发更简单。
- IPv6 **无广播**，只有单播、组播（`FF00::/8`）、任播；`2000::/3` 全球单播、`FE80::/10` 链路本地、`::1` 回环。
- **SLAAC**（无状态地址自动配置）：主机发 RS（路由请求），路由器回 RA（路由通告，含前缀）→ 主机自己生成接口 ID（EUI-64 或隐私扩展）完成配置；**NDP（邻居发现）** 用 NS/NA 替代 ARP，用 RS/RA 替代路由发现；DHCPv6 仍可用于有状态分配/DNS。
- 过渡：双栈、隧道（6to4/ISATAP/GRE）、翻译（NAT64/DNS64）。
- 面试答法：「长度/头部/地址类型/配置方式(NDP/SLAAC)/过渡」五点各一句即可。

---

<a id="m2"></a>
## 模块二　路由协议总论与静态路由 ★★

<a id="s9"></a>
### 2.1 路由表与路由来源

- **路由表项元素**：目的网络/掩码、协议来源、优先级（Preference）/管理距离（AD）、度量值（Metric）、下一跳、出接口。
- **来源**：直连（Connected）、静态（Static）、动态（IGP/EGP）；**最长匹配优先**（/32 主机路由最精确），同前缀比较**优先级小者优**，同协议比较**度量值小者优**，等价则负载分担（ECMP）。
- **默认优先级（Preference / 管理距离 AD，越小越优）**：华为 VRP——直连 0、OSPF 10（域外 ASE 150）、IS-IS 15、静态 60、RIP 100、BGP（EBGP/IBGP）255；思科 IOS——直连 0、静态 1、EBGP 20、OSPF 110、IS-IS 115、RIP 120、IBGP 200。答题时说清「直连最优先 → 静态/IGP → BGP 最后，同前缀比优先级、同协议比度量」的原则，数字以思科口径最常见。

<a id="s10"></a>
### 2.2 三类路由协议（必背对比）

| 类型 | 算法 | 知道什么 | 代表 | 防环 | 特点 |
|---|---|---|---|---|---|
| **距离矢量** | 贝尔曼-福特，向邻居通告「我到 X 网段距离 N」 | 只知距离和方向 | RIPv1/v2（UDP 520，跳数≤15，16 不可达）、EIGRP（混合型） | 水平分割、毒性逆转、抑制计时、最大跳数 | 简单、收敛慢、易环路、只看邻居 |
| **链路状态** | 泛洪 LSA 建 **LSDB** → **SPF（Dijkstra）** | 全网拓扑 | OSPF、IS-IS | 自己算树，天然无环 | 收敛快、分区域、耗 CPU/内存、适合单域 IGP |
| **路径矢量** | 携带 **AS_PATH** 路径列表，基于策略决定 | 经过的 AS 序列 + 属性 | BGP | AS_PATH 含本 AS 即丢弃；IBGP 水平分割 | 面向 AS 间、百万路由、超强策略、TCP 179 |

- **EIGRP**：思科私有（2013 年部分开放），**DUAL 算法**、**可行后继 FS**（防环核心）、复合度量（带宽+时延默认，负载/可靠性可选）、无区域概念但有 AS、支持非等价负载；仅思科系设备可用，多厂商网络不用。
- **IS-IS**：链路状态，直接跑在二层（CLNP），TLV 扩展好、运营商骨干/超大网常用，层次（Level-1/Level-2）。
- **组播路由（PIM）**不属于单播路由协议分类，别忘了区分。

<a id="s11"></a>
### 2.3 选型：为什么「EIGRP/OSPF/BGP 谁更好」是陷阱题

- 没有绝对好用：**EIGRP** 简单快但私有；**OSPF** 开放、企业网/DCI Underlay/园区主流，但规模大时 LSDB 大、SPF 频繁；**BGP** 慢收敛、配置重策略，但跨域/多线/超大规模不可替代；**IS-IS** 运营商骨干；**组播**是分发方式补充。
- **OSPF vs BGP（必背三点）**：① 规模与承载（LSDB 全量同步+SPF vs 增量更新+TCP）；② **策略能力**（BGP 属性 Local_Pref/MED/Community/AS_PATH 精细调度流量）；③ **域间/AS 边界**（OSPF 只在域内，BGP 做 AS 间防环与商业关系）。
- **现实分工**：**IGP 打通底层可达性（Loopback 互通），BGP 承载业务路由/跨域**——数据中心 Underlay 用 OSPF/IS-IS/eBGP，Overlay/业务入口用 BGP EVPN；运营商用 IS-IS + BGP/LDP。

<a id="s12"></a>
### 2.4 静态路由、默认路由、回程路由

- **配置**：华为 `ip route-static 目的 掩码 下一跳 [preference 值]`；Cisco `ip route 目的 掩码 下一跳 [管理距离]`；默认路由 `0.0.0.0 0.0.0.0`。
- **必须有回程**：A 能 ping 通 B 的前提是 A→B 与 B→A 两条路由都存在；「只有去程」是新手最常见错误。
- **浮动静态路由**：配高优先级数值（低优先级）作备份，主用动态路由失效时生效。
- **三台路由器/三层交换机互联怎么通（面试高频）**：接口 IP 同网段 up → 静态写双向路由或 OSPF 宣告 → 验证 `display ip routing-table`/`tracert`/ping；三层交换机串联还要建 **VLAN + VLANIF 网关**，互联口划 VLAN/三层口，中间设备两边网段路由都要有。
- **排错**：逐跳 `display ip routing-table 目的IP` 查最长匹配、下一跳是否可达（递归路由）、出接口 up、ARP 是否学到；ping 时看 `tracert` 断在哪跳。

---

<a id="m3"></a>
## 模块三　OSPF ★★★

<a id="s13"></a>
### 3.1 基本术语（面试开场必背）

- **链路状态协议**：每台路由器泛洪 LSA 描述「我连着谁、接口开销多少」，收到后组成同一份 **LSDB**，以自己为根跑 **SPF** 算最优路径树。
- **IP 协议号 89**；组播 **224.0.0.5**（所有 OSPF 路由器）、**224.0.0.6**（DR/BDR）；报头分 5 类：Hello、DD(DBD)、LSR、LSU、LSAck。
- **Router-ID**：唯一标识，优先手工 `router-id x.x.x.x`，否则自动取最大的 Loopback 地址，再取最大物理接口地址；冲突会导致邻居/SPF 异常。
- **Area 0 骨干区域**；**ABR**（连接骨干与非骨干）、**ASBR**（引入外部路由）、**DR/BDR**（广播/NBMA 选，减少邻接数，DR 拥有 224.0.0.6 监听权；优先级大者优先，都相等 Router-ID 大者胜，**非抢占**）、**DRother**。
- **Cost**：`10^8 / 接口带宽`（参考带宽可 `bandwidth-reference 10000` 调整）；千兆以上默认都是 1，需注意高链路被等同看待的问题。
- **hello 10s / dead 40s**（广播、P2P），NBMA 30/120；**邻居（Neighbor）≠ 邻接（Adjacency）**：Hello 互通即邻居；LSDB 同步到 Full 才是邻接（DRother 之间只停在 2-Way）。
- **网络类型**：Broadcast、P2P、NBMA、P2MP；Loopback 通告 /32；可手工 `ospf network-type p2p`。
- **报文验证**：认证（明文/MD5/HMAC-SHA，区域或接口下开启）、BFD 联动、`silent-interface`（只发不收/不收不发）。

<a id="s14"></a>
### 3.2 工作过程与配置

**四个阶段**：① Hello 建邻居；② 选举 DR/BDR（广播网）；③ 泛洪 LSA 同步 LSDB（DD/LSR/LSU/LSAck）；④ SPF 计算 → 生成路由。

**华为 VRP 配置（接口宣告法最常用）**
```
ospf 1 router-id 1.1.1.1
 area 0
  network 10.0.0.0 0.0.0.255        # 反掩码；也可 network 10.0.0.1 0.0.0.0 精确匹配
interface GigabitEthernet0/0/0
 ospf enable 1 area 0                # 或在接口下使能，无需 network
```
**Cisco IOS**
```
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.255 area 0
 !! 或 interface Gi0/0 -> ip ospf 1 area 0
```
**验证命令**
| 目的 | 华为 | 思科 |
|---|---|---|
| 邻居/状态 | `display ospf peer brief` / `display ospf peer verbose` | `show ip ospf neighbor` |
| 接口参数（Cost/DR/MTU/计时器） | `display ospf interface` | `show ip ospf interface` |
| LSDB | `display ospf lsdb` / `display ospf lsdb router 1.1.1.1` | `show ip ospf database` |
| 路由 | `display ospf routing`、`display ip routing-table protocol ospf` | `show ip route ospf` |
| 错误统计 | `display ospf error` | `show ip ospf statistics` |
| 配置摘要 | `display ospf brief` | `show ip ospf` |

**掩码写法**：OSPF 用**反掩码**（`network 10.0.0.0 0.0.0.255`，`0.0.0.0` 精确匹配）；**BGP 用正常掩码且要求路由表存在精确路由**。

<a id="s15"></a>
### 3.3 邻居状态机（7 状态 + 报文对应）

| # | 状态 | 发生了什么 | 报文 |
|---|---|---|---|
| 0 | Down | 初始，未收到 Hello | — |
| 1 | Init | 收到 Hello，但里面**没有自己的 Router-ID**（单向发现） | Hello（收） |
| 2 | 2-Way | Hello 双向可见；**广播网选举 DR/BDR**；DRother 间停留此态 | Hello |
| 3 | ExStart | **选主从**（Router-ID 大者 Master）、协商 DD 序列号 | 空 DD 报文 |
| 4 | Exchange | 互发 **DD（摘要）**，比对 LSDB 缺什么 | DD |
| 5 | Loading | 对缺失的 LSA 请求/更新/确认 | LSR → LSU → LSAck |
| 6 | Full | LSDB 完全同步，邻接建立 | — |
| — | Attempt（NBMA 专有） | 手工配置邻居但未收到 Hello 时主动发送 Hello 尝试建立 | Hello |

**记忆**：**"地（Down）下（Init）两（2-Way）个（ExStart）交（Exchange）流（Loading）满（Full）"**。

<a id="s16"></a>
### 3.4 LSA 类型全表（高频）

| 类型 | 名称 | 产生者 | 泛洪范围 | 内容/作用 |
|---|---|---|---|---|
| 1 | Router LSA | 每台路由器 | 本区域 | 接口/链路（Stub/Transit/P2P/virtual）、Cost、邻居 Router-ID |
| 2 | Network LSA | **DR** | 本区域 | 广播/NBMA 网段掩码 + 所连路由器列表 |
| 3 | Network-Summary LSA | **ABR** | 其他区域 | 域间路由（把本区域路由通告给其他区域） |
| 4 | ASBR-Summary LSA | **ABR** | 除 ASBR 所在区域外 | ASBR 的位置（Router-ID）与到 ASBR 的 Cost，供外部路由计算 |
| 5 | AS-External LSA | **ASBR** | 整个 AS（特殊区域除外） | 外部引入路由、Metric、Type1/2、Forwarding Address、Route Tag |
| 7 | NSSA-External LSA | NSSA 内 ASBR | **仅 NSSA** | NSSA 内外部路由，P-bit 控制是否由 ABR 转 5 类 |
| （6） | Group Membership LSA | — | — | MOSPF 组播扩展，基本不用 |
| 8/9/10/11 | Opaque LSA | — | — | 厂商扩展（TE、GR、router info 等） |

- **Type 2 使用条件**：只有**有 DR 的广播/NBMA** 链路才发；**P2P/P2MP 链路、Loopback 不发 Type 2**（由 Type 1 描述）。
- **Type 4 何时需要**：存在 Type 5 且 ASBR 在其他区域时；如果是 ASBR 所在区域内的路由器（或 ABR 自己）用 Type 1 的 ASBR 位即可。

<a id="s17"></a>
### 3.5 特殊区域：从 Stub 到 Totally NSSA

| 区域 | 拒绝 LSA | 允许外部引入 | 默认路由 | 配置要点 |
|---|---|---|---|---|
| 普通 | — | 允许（Type5） | — | — |
| Stub | 4、5 | 否 | ABR 自动下发 Type3 默认 `0.0.0.0/0` | 区域内所有设备都配 `stub` |
| Totally Stub | 4、5、**3（除默认）** | 否 | 同上 | 仅 ABR 配 `stub no-summary` |
| NSSA | 4、5（允许 **Type7**） | 是，区域内以 Type7 | 需 ABR 配 `nssa default-route-advertise` | 所有设备配 `nssa` |
| Totally NSSA | 4、5、3（除默认） | 是（Type7） | 同上 | ABR 配 `nssa no-summary` |

- **Type7 → Type5 转换**：只有 **P-bit 置 1** 的 Type7 才由 ABR 转换；转换由 **Translator** 角色完成（默认 Router-ID 大的 ABR，或配置 `translator-always`）；转换后 FA 保留；防环靠 DN-bit 与 Type7→Type5 的 route tag。
- **目的**：减小 LSDB 和 SPF 压力、屏蔽外部路由抖动、节省边缘设备资源；**NSSA 解决「Stub 不能引入外部路由」的问题**。
- **常见误区**：NSSA 并不过滤 Type3；只有 Totally NSSA 过滤 Type3（除默认）。

<a id="s18"></a>
### 3.6 邻居起不来排查矩阵（按状态背这一张表就够）

| 卡在 | 可能原因 | 关键检查 |
|---|---|---|
| **Down** | 接口 down/协议 down、两端 IP 不同网段、未宣告/未使能区域、silent-interface、ACL/防火墙挡 IP 89、组播 224.0.0.5 被挡、Router-ID 冲突 | `display ospf interface`、`display ip interface brief`、`display acl`、`display ospf error` |
| **Init** | **单通**（一端收不到）、认证失败/不一致、Area ID 不一致、区域类型/末节标志不一致、Hello/Dead/网络类型不一致（Hello 被丢弃）、MTU 极端异常 | `display ospf peer verbose`、抓包对比 Hello 的参数、逐项核对配置 |
| **2-Way** | 正常（DRother 间）；全卡 2-Way → **DR 选举失败**：优先级全 0、组播 224.0.0.5/6 不通、两端网络类型不一致、帧中继 | `display ospf interface` 看 DR/BDR、抓包、看网络类型 |
| **ExStart** | **MTU 不一致**（DD 不分片被丢）、Router-ID 冲突、重复收到同一 Hello（链路问题） | `display interface` 对 MTU、`display ospf error`、改 MTU/开忽略校验 |
| **Exchange** | 同上（MTU/链路质量/大包丢）、DD 重传严重 | 抓包看 DD、ping 大包 |
| **Loading** | LSA 传输无法完成：链路丢包、MTU、ACL、LSDB 异常 | `display ospf lsdb`、抓包、日志 |
| **Full 但没路由** | 区域类型/过滤（distribute-list/route-policy）、ABR/虚链路、Cost/路由优选、静默 | `display ospf routing`、`display ip routing-table protocol ospf`、`display ospf lsdb` |

**通用动作**：`display ospf peer verbose` + `display ospf interface` + `display ospf error` + `display logbuffer` + 抓包；**先定位卡在哪个状态，再针对该状态比对参数**。

<a id="s19"></a>
### 3.7 实验/项目话术（OSPF 多区域）

- **素材**：EVE-NG 5 台 Cisco 路由器；Area 0 + 非骨干区域 + NSSA；ABR；**virtual-link** 穿越非骨干连 Area 0；ASBR 引入外部路由（`redistribute`）；用 `distribute-list`/`route-map`/ACL 控制路由发布与过滤；观察 Type 1/2/3/4/5/7 LSA。
- **亮点细节**：虚链路两端必须都在同一穿越区域且是 ABR；虚链路成本 = 穿越区域内部 cost；NSSA 里 7 类转 5 类；过滤要讲清**方向（in/out）和落在哪台设备**；排障讲「邻居卡 ExStart 改 MTU」「过滤方向写反」等真实小坑。
- **反思**：模拟器理解原理，缺生产真机/大网排障经验 → 用模块十二的「诚实 + 迁移能力」话术补。

<a id="m4"></a>
## 模块四　BGP ★★★

<a id="s20"></a>
### 4.1 基本概念

- **AS（自治系统）**：同一管理域、统一路由策略的网络；AS 号 2 字节（1–65535，私有 64512–65534）或 4 字节（RFC 6793，私有 4200000000–4294967294）。
- **EBGP / IBGP**：不同 AS / 同 AS。**BGP 是路径矢量协议、策略路由协议**，用 **TCP 179** 建会话，只传增量更新。
- **四类报文**：**Open**（版本、My AS、Hold Time、BGP Identifier/Router-ID、能力协商 MP-BGP/Route-Refresh）、**Keepalive**（Hold/3，默认 60s，Hold 180s）、**Update**（Withdrawn Routes + NLRI + Path Attributes）、**Notification**（错误通知后断连）；扩展：**Route-Refresh**。
- **六状态机**：Idle → Connect → Active → OpenSent → OpenConfirm → Established。
  - **卡在 Active**：TCP 179 不通（路由不可达/ACL/防火墙/未监听）；**卡 OpenSent/OpenConfirm**：AS 号不匹配、Router-ID 冲突、认证/BFD 问题；**Established 后震荡**：路由策略/MTU/会话超时/硬件。
- **FIB/Adj-RIB**：BGP 表含 `*`（有效优选）、`>`（最优）；选优后放入 IP 路由表/转发表。

<a id="s21"></a>
### 4.2 最简配置模板

**华为 VRP（EBGP + 宣告网段）**
```
bgp 65001
 router-id 1.1.1.1
 peer 10.0.0.2 as-number 65002
 network 10.1.1.0 255.255.255.0      # 必须有精确匹配的本地路由
```
**IBGP（用 Loopback 建邻）**
```
bgp 65001
 peer 2.2.2.2 as-number 65001
 peer 2.2.2.2 connect-interface LoopBack0
 peer 10.0.0.2 next-hop-self           # 向 IBGP/EBGP 邻居发布时把下一跳改为自己
```
**非直连 EBGP**：`peer x ebgp-max-hop 2`（华为；思科 `neighbor x ebgp-multihop 2`）。
**路由反射器**：`peer x reflect-client`（RR 上）；`reflector cluster-id x.x.x.x`。
**Cisco**：`router bgp 65001` → `bgp router-id 1.1.1.1` → `neighbor 10.0.0.2 remote-as 65002` → `network 10.1.1.0 mask 255.255.255.0`。

**验证命令**：`display bgp peer [verbose]`（状态、AS、Up 时间、前缀数、收发包数）、`display bgp routing-table`、`display bgp routing-table 8.8.8.0`、`display bgp routing-table peer x received-routes`（需 `peer x enable`）/`advertised-routes`、`display bgp routing-table flap-info`；思科 `show bgp summary`、`show ip bgp 8.8.8.0`、`show ip bgp neighbor x received-routes`。

<a id="s22"></a>
### 4.3 EBGP / IBGP 差异与防环三件套

| 维度 | EBGP | IBGP |
|---|---|---|
| 默认 TTL | 1 | 255 |
| AS_PATH | 发时**追加本 AS**（收到含本 AS 丢弃） | 不追加 |
| 下一跳 | 默认改自身接口 | 默认**不变**（需 next-hop-self 或 IGP 可达） |
| Local_Pref | 不加（可传播） | 默认 100 |
| 防环 | AS_PATH 含本 AS 即丢 | **IBGP 水平分割**（从 IBGP 学的只给 EBGP，不给其他 IBGP） |

- **IBGP 全互联问题**：n 台需 n(n−1)/2 条会话 → **路由反射器 RR** 或 **联盟 Confederation**。
- **RR 两种防环属性**：**Originator-ID**（最初始发者的 Router-ID，收到含自身 Originator-ID 的丢弃）+ **Cluster-ID / Cluster-List**（防多 RR 集群间环）；客户端（Client）与非客户端（Non-Client）规则：Client 路由反射给全部（Client+Non-Client）；Non-Client 路由只反射给 Client。
- **联盟**：大 AS 拆成多个子 AS（成员 AS 间 EBGP 风格、对内部仍 IBGP）；外部看到的是 confed-ID；AS_PATH 中 AS_CONFED_SEQUENCE/SET 只在联盟内可见。
- **为什么 IBGP 默认下一跳不变**：避免破坏 EBGP 边界下一跳；但若对端 IGP 不可达该下一跳则路由无效，所以 **next-hop-self** 或运行 IGP 让 Loopback 互通（常见：**IGP + loopback 建 IBGP**）。

<a id="s23"></a>
### 4.4 选路原则（必背顺序）

**华为手册顺序（考到就按这个说）**：
1. **Preferred-Value**（私有、本地有效）大者优（思科对应 **Weight**）；
2. **Local_Preference** 大者优；
3. **本地始发**优先（network / aggregate / import-route）；
4. **AS_PATH 短者**优；
5. **Origin**：IGP（i）< EGP（e）< Incomplete（?）；
6. **MED** 小者优（仅来自**同一相邻 AS** 的路由比较，可 `always-compare-med` 强开）；
7. **EBGP 路由优于 IBGP**；
8. 到下一跳的 **IGP 开销（Cost）小**者优；
9. 以上全相同 → **负载分担**（前提开启 maximum load-balancing 且属性一致）。

（思科细节：再之后比较 oldest route、Router-ID 小、对端地址小、Cluster-List 短等。）

**等价路由题（北京华三）**：AS100 从 AS200、AS300 都收到 8.8.8.0/24 → **默认不会形成等价**（最终走到 IGP cost/Router-ID 等规则选一条）；**要形成等价**：
- 靠前属性一致：Local_Pref 手工设成一样、AS_PATH 长度均为 1、Origin 一致、MED 默认跨 AS 不比较（无需处理）；
- 调整 IGP Cost 一致，或配置忽略 IGP 开销比较；
- 开启多路径：华为 `maximum load-balancing ebgp`（或 `maximum load-balancing`），Cisco `maximum-paths` + **`bgp bestpath as-path multipath-relax`**（允许 AS_PATH 不同的 EBGP 多路径）；
- 确认路由都被接收（无 import 过滤）。

<a id="s24"></a>
### 4.5 路由过滤工具全景

| 工具 | 匹配对象 | 典型用法 |
|---|---|---|
| **ACL** | IP 前缀（标准/扩展） | 简单前缀过滤、配合其它策略 |
| **ip-prefix / prefix-list** | 前缀 + 掩码长度 + `greater-equal/less-equal`（range） | 精确过滤，默认「未匹配即拒绝」 |
| **route-policy / route-map** | ip-prefix/ACL/AS_PATH/Community/接口等 + **set 属性** | 过滤 + 改 Local_Pref/MED/Community/下一跳/AS_PATH |
| **AS_Path 过滤器** | AS_PATH 序列（正则） | 防接收某些 AS 的路由、基于 AS 打标 |
| **Community 过滤器** | COMMUNITY 属性 | 按标记过滤/统一策略（no-export、no-advertise、internet、私有 65001:100） |
| **distribute-list / filter-policy** | 地址前缀（分发列表） | OSPF/BGP 发布/接收过滤 |

- **BGP 过滤方向**：`peer x ip-prefix PPP import`（入向，只收指定路由）/ `export`（出向，只发指定路由）；`peer x route-policy RP import`；`peer x as-path-filter AP import`；`peer x community-filter CF export`。
- **典型题（只放行 100 条里的 10 条）**：写 `ip-prefix ONLY10`（10 条 permit + 末尾隐式拒绝），在邻居**入向** `ip-prefix ONLY10 import`；或用 `route-policy PASS permit node 10 if-match ip-prefix ONLY10` + 邻居 `route-policy PASS import`；需修改属性/打标时用 route-policy。验证：`display bgp routing-table peer x received-routes` 只看到这 10 条。

<a id="s25"></a>
### 4.6 流量调度：Local_Pref / MED / AS_PATH / Community / PBR

- **Local_Pref**：**在 AS 内传播，值大优先**；在边界路由器对**入向**路由设置 → 决定 AS 内所有设备出 AS 走哪家 → 常用于「主用运营商 A、备用 B」。
- **MED（Metric）**：传给**相邻 EBGP** 对端 AS，值小优先 → **邻居选入口**；默认只在来自同一邻 AS 的路由间比较；两家不同运营商都发同一前缀时 MED 不参与比较（除非 always-compare-med）。
- **AS_PATH prepend**：发向某邻居前把自己 AS 重复 2–4 次 → 对端看到路径变长 → 不优（控制对端入向）。
- **Community**：打标（如 `65001:100`）配合 route-policy 做全 AS 统一策略（局部偏好/黑名单/告知上游）；知名属性：`no-export`（不传出联邦）、`no-advertise`、`internet`。
- **PrefVal/Weight**：仅本地有效大者优，快速指定本机出口。
- **PBR**：内网口匹配源/目的，强制下一跳（不依赖 BGP 策略、无故障切换需配 track/NQA）。
- **一句话**：**Local_Pref 管「我对内的出流」；MED 管「我对邻居的入流」；prepend 管「别人选不选我」；Community 管「打标统一策略」；PrefVal 只在本机。**

<a id="s26"></a>
### 4.7 邻居建立失败排查

| 现象 | 原因 |
|---|---|
| 卡 Idle/Active | 邻居 IP 不可达、TCP 179 被 ACL/防火墙/安全组拦截、对端未配置该邻居、`update-source` 地址不匹配、Loopback 路由缺失 |
| 卡 OpenSent | 两端 AS 号配错、Router-ID 冲突、Open 报文参数不一致 |
| 卡 OpenConfirm | 认证（MD5/HMAC）key 不一致、Hold Time 极小、BGP 报文被过滤 |
| 已 Established 又断 | 超时（中间有状态防火墙会话老化，需加固/调 hold）、MTU 不一致大 Update 丢失（TCP MSS/PMTU）、路由震荡、CPU 高 |
| 邻居 up 但没路由 | 对端没有可发布路由（network 未精确匹配）、入/出向过滤、next-hop 不可达、AS 环丢弃、路由反射/同步问题 |

**排查手段**：`display bgp peer verbose`（State、Last Down reason）、`display bgp error`、`ping/telnet 179`、抓包看 TCP/Open/Notification 错误码、`display tcp status`、检查 ACL/安全组、`display logbuffer`。

<a id="s27"></a>
### 4.8 MPLS L3VPN 要点（华三测试二面问过，★★）

- 角色：**CE**（客户边缘）、**PE**（运营商边缘，面向客户）、**P**（骨干内部只按标签转）。
- **VRF**：PE 上为每个客户建虚拟路由转发表（独立路由表）；**RD**（Route Distinguisher）为前缀加 64 位前缀形成唯一 VPNv4 前缀；**RT**（Route Target）控制该 VPN 路由的**发布（export）/接收（import）**，实现互联、Hub-Spoke、Extranet。
- **MP-BGP**：地址族 **VPNv4（AFI=1 SAFI=128）** 在 PE 间传 VPN 路由 + 私网标签；PE 间跑 iBGP（常 RR）。
- **标签栈**：内层**私网/VPN 标签**（MP-BGP 分配，标识出站 PE 上的 VRF），外层**公网标签**（LDP/RSVP-TE/SR 分配，PE 到 PE）。
- **转发**：CE 发 IP 包 → 入 PE 查 VRF 表 → 压 VPN 标签 + 公网标签 → P 交换机按外层标签转发 → 出 PE 弹外层、按 VPN 标签查 VRF → 转发 CE。
- **CE-PE 路由**：静态/OSPF（防环：Domain-ID、DN-bit、Sham-link）/EBGP/RIP，重分发进 VRF。
- 排障：`display bgp vpnv4 all peer`、`display ip routing-table vpn-instance X`、`display mpls lsp`、抓包看两层标签。

---

<a id="m5"></a>
## 模块五　交换、二层特性与高可用 ★★

<a id="s28"></a>
### 5.1 交换机开局配置清单（被问多次）

1. 基础：主机名、管理 VLAN + 管理 IP（VLANIF）、缺省网关、Console/SSH 认证（AAA 本地或 RADIUS）、用户级别、远程 ACL 限源、关闭 Telnet；
2. 时间/日志：NTP、时区、日志服务器、`info-center`/Syslog、日志缓存；
3. 二层：建 VLAN、Access/Trunk 划分、PVID、边缘端口/STP 根桥规划、环路保护、链路聚合；
4. 三层：VLANIF 网关、互联路由口/OSPF/BGP/静态/默认路由、回程路由、路由策略；
5. 高可用：VRRP/HSRP、堆叠/M-LAG、双上联、BFD 联动；
6. 安全：关闭空闲端口、端口安全/DAI/DHCP Snooping、SSHv2、禁用明文管理、账号权限最小化、ACL 限制管理面；
7. 收尾：保存（`save`/`write memory`）、备份配置、基线核对。

<a id="s29"></a>
### 5.2 链路聚合与 LACP

- **作用**：带宽叠加、负载分担（哈希：源/目 MAC、IP、端口、VLAN 等组合）、链路冗余、替代 STP 阻塞（跨设备聚合 M-LAG/堆叠）。
- **模式**：**手工模式**（不协商，两端都 up 就转发，易单通/误配）；**LACP 动态模式**（通过 LACPDU 协商，**静态 LACP** 华为 `mode lacp-static`，H3C `link-aggregation mode dynamic`；思科 `channel-group 1 mode active/passive`）。
- **配置**（华为 VRP）：
  ```
  interface Eth-Trunk 1
   mode lacp-static
   trunkport Gig0/0/1 to Gig0/0/2
   port link-type trunk / port trunk allow-pass vlan ...
  ```
  Cisco：`interface range Gi0/1-2` → `channel-group 1 mode active`；`interface Port-channel 1` 配业务。H3C：`interface Bridge-Aggregation 1` → `link-aggregation mode dynamic`；成员口 `port link-aggregation group 1`。
- **LACP 协商细节**：
  - **LACPDU**：慢速 30 s / 快速 1 s；两端交换 **Actor（本端）** 与 **Partner（对端）** 的 System ID（优先级+MAC）、Key、Port ID/Priority、Port State；
  - **Port State 位**：Activity（主动）、Timeout、Aggregation、**Synchronization（同步）**、Collecting（收）、Distributing（发）、Expired、Defaulted；
  - **选主**：System ID/优先级小者决定主动方；成员按端口优先级/端口号选 **Selected**，其余 **Unselected**（备份）；
  - **聚合成功条件**：两端模式一致（不能都 passive）、速率/双工一致、VLAN/MTU/流控等参数一致、同一对设备；
  - **不一致体现**：LACPDU 中 **Synchronization 位不置位 / Partner 信息不匹配** → 端口 Unselected 不转发；`display eth-trunk`/`display lacp statistics`/`show lacp neighbor` 可见 Selected/Unselected；**两端都 passive 永远协商不成功**。
- **测试角度**：功能（Selected/Unselected、带宽叠加、哈希分担均匀）、边界（最大组数/成员数、超规格提示）、异常（断一条成员收敛/丢包、单通、LACP 报文丢失超时、两端参数不一致）、可靠性（主控/单板复位、设备重启后恢复、长时间稳定）、性能（吞吐/时延/丢包）。

<a id="s30"></a>
### 5.3 VRRP / HSRP / GLBP

| 项 | VRRP | HSRP（Cisco） | GLBP（Cisco） |
|---|---|---|---|
| 角色 | Master/Backup（虚拟路由器） | Active/Standby | AVG（网关）+ 最多 4 个 AVF |
| 标准/协议 | RFC 3768/5798，IP 协议 112，组播 224.0.0.18 | 私有，UDP 1985，224.0.0.2 | 私有，UDP 3222，224.0.0.102 |
| 虚拟 MAC | `0000-5E00-01xx`（xx=VRID，十六进制） | v1 `0000.0C07.ACxx`；v2 `0000.0C9F.Fxxx` | `0007.B400.xxyy` |
| 默认优先级 | 100（IP 拥有者 255） | 100 | 100 |
| 抢占 | 默认抢占（可关） | **默认不抢占**（`preempt` 开启） | 默认抢占 |
| 负载分担 | 默认主备；多组可实现 | 主备 | **支持**：round-robin/weighted/host-dependent |
| 计时 | 通告 1 s；Master_Down = 3×通告+skew | Hello 3 s，Hold 10 s | Hello 3 s |
- **华为配置**：`interface Vlanif10` → `vrrp vrid 1 virtual-ip 192.168.10.254` → `vrrp vrid 1 priority 120` → `vrrp vrid 1 preempt-mode timer delay 20`（防震荡）→ `vrrp vrid 1 track interface Gig0/0/1 reduced 30`（上行断降优先级）；也可 `vrrp vrid 1 track bfd-session`。Cisco：`vrrp 1 ip ... / hsrp 1 ip ... / glbp 1 ip ...` + `priority / preempt / track`。
- **要点**：主机网关填虚拟 IP；主备通过虚拟 MAC 转发；上行链路故障需 **track** 降优先级触发切换；VRRP 有 **认证**（v2 明文/MD5）；主备倒换会短暂丢包，可用 **BFD 联动** 加速检测。

<a id="s31"></a>
### 5.4 STP / RSTP / MSTP 与 BPDU ★★

- **STP（802.1D）**：选根桥（Bridge ID 小：优先级+MAC）→ 每台非根选根端口 → 每条链路选指定端口 → 阻塞其余防环；端口状态 Disabled/Blocking/Listening/Learning/Forwarding；计时 Hello 2s、Max Age 20s、Forward Delay 15s（收敛 30–50 s）。
- **RSTP（802.1w）**：端口角色 Root/Designated/Alternate/Backup；状态只有 **Discarding/Learning/Forwarding**；**P/A（Proposal/Agreement）机制**毫秒~秒级收敛；**边缘端口（edge）** 接终端立即转发；**RST BPDU**（版本 3）。
- **MSTP（802.1s）**：多生成树实例，VLAN 映射到实例实现负载分担；域（region）配置一致（域名、修订号、VLAN 映射）。
- **BPDU 三类**：
  1. **配置 BPDU（802.1D）**：根桥每 2 s 发出；字段含 Root ID、Root Path Cost、Bridge ID、Port ID、Message Age、Max Age、Hello、Forward Delay、Flags（含 TC/TCA 位）。
  2. **TCN BPDU（802.1D，类型 0x80）**：非根桥端口状态变化时逐级向根桥发送；根桥回配置 BPDU 置 **TCA** 位确认；根桥再向所有端口发置 **TC 位**的配置 BPDU，持续 Max Age+Forward Delay（35 s），让交换机把 MAC 表老化时间改为 Forward Delay（15 s）快速刷新。
  3. **RST/MST BPDU**：统一结构，用 Flags 字段中的 **TC 位** 通知拓扑变化；收到 TC 的交换机**立即清空（快速老化）除收到该 BPDU 及边缘端口外所有 MAC 表项**。
- **防护**：PortFast/边缘端口（接终端，不参与生成树）、**BPDU 保护**（边缘口收到 BPDU 即 shutdown/error-down，防私接）、**Root Guard**（防次优根抢根）、**环路保护（Loop Guard）**、**TCN 保护/TC-BPDU 限速**。
- **环路现象**：广播风暴（帧数/CPU 飙升）、MAC 漂移、端口利用率异常、丢包时延、大规模断网；处理：查日志 MAC 漂移/TC、`display interface` 找流量异常口、shutdown 隔离分段、`display mac-address` 定位漂移、查 STP/边缘口/BPDU 保护、查错误 trunk、路由环路排查 `tracert`。
- **三层路由本身无环**（SPF 树），环路多来自**二层**或**静态/重分发/PBR 误配**。

<a id="s32"></a>
### 5.5 堆叠与虚拟化 ★

- **堆叠/虚拟化**：多台物理设备逻辑上合成一台（华为 iStack/CSS、H3C IRF、Cisco StackWise/StackWise Virtual/StackWise；VSS 为两台）；统一管理、跨设备链路聚合（M-LAG/跨框 Eth-Trunk）、设备级冗余、消除 STP、端口扩展。
- **M-LAG/多活**：两台设备控制面独立、转发面协作，对下游呈现一台（虚拟 MAC/双活网关），比堆叠控制面隔离更好、升级可单机；需 peer-link/heartbeat、双主检测。
- **风险**：堆叠分裂（脑裂）→ 需 MAD 多活检测；升级重启影响整机；堆叠线缆/距离限制；主控故障切换。
- **数据中心对比**：近十年从「堆叠/STP 三层架构」向 **Spine-Leaf（三层 ECMP + VXLAN/EVPN）** 演进。

---

<a id="m6"></a>
## 模块六　接入与应用协议 ★★

<a id="s33"></a>
### 6.1 DHCP（必背）

- **作用**：自动分配 IP/掩码/网关/DNS/租期（动态、自动、静态绑定）。
- **四个核心报文（DORA）**：**Discover**（客户端广播，0.0.0.0:68 → 255.255.255.255:67）→ **Offer**（服务器应答）→ **Request**（客户端广播确认选择）→ **ACK**（确认）。其他：NAK、Release、Decline、Inform。
- **租期**：T1 = 50%（Renew 续租单播）、T2 = 87.5%（Rebind 广播renew）、过期 Expired；客户端最后一步会做**免费 ARP** 检测地址冲突。
- **8 种状态**：Init → Selecting → Requesting → Bound → Renewing → Rebinding；终端重启后可能直接 Request（已知地址）。
- **中继（Relay）**：
  - 原因：DHCP Discover 是广播，路由器隔离广播域 → 每网段都要服务器不现实。
  - 原理：中继接口（网关/三层口）配 `dhcp select relay` + `dhcp relay server-ip x.x.x.x`（Cisco `ip helper-address`）；把广播改成**单播**发给服务器，并在 **giaddr** 写入中继接口 IP（供服务器选池）；服务器回包发往 giaddr，中继再还原转发给客户端；**Option 82** 携带客户端接入信息（VLAN/Circuit ID），可防伪/供定位。
  - 排查「终端拿不到 IP」：① PC 抓包看 Discover 是否发出；② 接入交换机（VLAN/Trunk、端口 up、**DHCP Snooping 信任口**、端口安全）是否丢弃 Offer/ACK（Snooping 非信任口丢 Offer）；③ 中继设备：中继配置、地址池绑定、到服务器路由/ACL/安全组 UDP 67/68、giaddr 是否匹配地址池；④ 服务器抓包：是否收到 Discover、是否回 Offer、池是否耗尽/掩码网关配错；⑤ 回程路由/回包路径；⑥ 逐段抓包对比定位。
- **DHCP Snooping**：二层安全特性，区分信任口（接服务器/上联）与非信任口，拦截非信任口发来的 DHCP Offer/ACK（防私设 DHCP），并建立 **DHCP Snooping 绑定表**（MAC/IP/租期/VLAN/端口）供 DAI（动态 ARP 检测）/IPSG（IP 源防护）使用；Option 82 插入/透传。
- **面试要点**：别把 Discover 说成 Hello；记牢四个报文顺序与 UDP 67/68、giaddr、信任口。

<a id="s34"></a>
### 6.2 3A 与远程登录（AAA / RADIUS / TACACS+ / SSH）

- **3A**：**Authentication**（认证是谁）、**Authorization**（授权能做什么/命令级别）、**Accounting**（计费/审计记什么）。
- **RADIUS**：UDP **1812**（认证/授权，旧 1645）+ **1813**（计费，旧 1646）；只加密密码字段；NAS 与服务器；支持大量设备（交换机/无线/BRAS）。
- **TACACS+**：TCP **49**，整包加密；认证/授权/计费分离，更适合**设备管理**（细命令授权）。
- **华为配置骨架**：`aaa` → `local-user admin privilege level 15 password irreversible-cipher xxx`、`local-user admin service-type ssh terminal`；`authentication-scheme` / `radius-server template`；`stelnet server enable`（SSH）；`user-interface vty 0 4` → `authentication-mode aaa`、`protocol inbound ssh`；接口/域下挂 RADIUS 模板。
- **思科**：`aaa new-model`；`radius-server host 10.0.0.100 key xxx`；`aaa authentication login default group radius local`；`line vty 0 4` → `login authentication default`、`transport input ssh`；`username admin privilege 15 secret xxx`。
- **SSH**：TCP 22；建立流程：TCP 三次握手 → 版本协商 → 密钥交换（DH/DH-ECDH 生成会话密钥）→ 服务端公钥（客户端校验 known_hosts）→ 用户认证（密码或公钥：客户端用私钥签名，服务端用公钥验签）→ 加密通道；**SSHv2 替代 Telnet（明文）与 SSHv1（不安全）**。
- **安全加固**：VTY 用 ACL 限源、禁用 Telnet、Console 设密码、账号最小权限、密码复杂度/老化、登录失败锁定、`aaa accounting`、SSH 改端口/禁 root（Linux 视角）。

<a id="s35"></a>
### 6.3 PoE ★

- **PoE**：网线右边传数据边供电；**PSE**（供电设备：PoE 交换机/供电器）、**PD**（受电设备：IP 电话、AP、摄像头、门禁、传感器）。
- 标准：**802.3af**（PoE：PSE 15.4W / PD 12.95W）、**802.3at**（PoE+：PSE 30W / PD 25.5W）、**802.3bt**（PoE++：Type3 60W / Type4 90W，PD 最高 71W）；另有非标 24V 被动 PoE。
- 过程：端口检测合法 PD（签名电阻）→ 分级（Class 0–4/8）→ 供电（电压 44–57V）→ 监控过流/断开。
- 配置：`poe enable`、`poe max-power 30000`、`poe priority critical`（过载时按优先级断电）、`display poe power`；故障：PD 不达标/超功率/线路压降大导致无法启动。

<a id="s36"></a>
### 6.4 组播：IGMP / PIM / 组播转发 ★★

- **组播地址**：IPv4 `224.0.0.0/4`（D 类）；本地链路控制段 224.0.0.x（OSPF 224.0.0.5/6、PIM 224.0.0.13、IGMP 224.0.0.1/2、VRRP 224.0.0.18）；SSM 默认 `232.0.0.0/8`；常用业务 `239.0.0.0/8` 私有。IPv4 组播映射到二层 MAC `01-00-5E` + 组地址低 23 位。
- **IGMP**：主机—本地路由器「我要收这个组」的协议（IP 协议号 2）：
  - v1：主机发 Report，路由器发 Query，无 Leave（静默 180s）；
  - v2：加入 **Leave Group** + 特定组查询（Last Member Query，快速剪枝）；
  - v3：支持**源过滤**（INCLUDE/EXCLUDE）+ SSM；
  - 报文：Membership Query（General/Group-Specific/Group-and-Source-Specific）、Report、Leave。
  - **IGMP Snooping**：二层监听 Query/Report 建「组播 MAC→端口」表，只往成员口转发，避免 VLAN 内泛洪；未知组播可配置丢弃/泛洪；Proxy/Querier。
- **PIM 两种模式**：
  - **PIM-DM（密集）**：推模型；先泛洪组播 → 无成员的分叉口发 **Prune** 剪枝 → 需要时 **Graft** 嫁接恢复；**Assert** 选举（多路径同一组播流只留一条）；适合小网/成员密集。
  - **PIM-SM（稀疏）**：拉模型；核心 **RP**；接收端 DR 向 RP 发 Join 建**共享树 RPT `(*,G)`**；源端 DR 把流量 **Register** 单播封给 RP，RP 向源 Join 建源树；流量沿 RPT 下发，接收端 DR 收流后向源发 Join 切 **SPT `(S,G)`**，随后 Prune 掉 RPT 分支；**RP 发现**：静态、BSR（C-RP 发 Candidate，BSR 泛洪 RP-Set）、Anycast RP（MSDP）；适合大网/成员稀疏（Internet 主流）。
- **组播转发流程（点播节目）**：主机 IGMP Report 加入 G → 最后一跳（DR）建 `(*,G)` 表项（成员口）→ 若不知源则向 RP 发 PIM Join → RP 有 `(*,G)` 并收到源端 Register/注册流量 → 沿 RPT 下发 → DR 收到后触发 **SPT 切换**向源发 `(S,G)` Join → 建立源树 → 沿最优路径复制转发；**RPF 检查**：组播到达接口必须是去往源（S）或 RP（*）的最优路由出接口，否则丢弃（防环/防重复）。
- **组播测试（高频）**：**ping 不行**——ICMP 无组播成员加入语义、主机不会发 IGMP Report、设备无 `(*,G)` 表项、组播不可靠/不回 ICMP Echo；正确：**接收端**（VLC/iperf/自写脚本）发 IGMP Report 加入组 + **源端**持续打 UDP 组播流（`iperf -u -B 239.x.x.x`、VLC 流、测试仪），**测试仪**可模拟多成员/多组并发/加入离开；验证 `display igmp group`、`display pim routing-table`、抓包（IGMP Report/Query、PIM Join/Register）、接收端丢包/时延/乱序；边界：多组并发、组成员上限、离开/超时剪枝、源切换（SSM）、组播→单播分流。
- **应用场景**：IPTV/直播、视频会议、行情推送（金融组播）、集群分发/镜像、股票行情、软件分发、游戏/赛马等一对多。

<a id="s37"></a>
### 6.5 OLT / ONU / PON（接入网） ★

- **OLT**：运营商机房局端设备（华为 **MA5800/EA5800**、中兴 C 系列等），上联 GE/10GE/25GE/100GE（IP/MPLS/城域），下联 PON 口；功能：用户接入汇聚、认证（SN/MAC/LOID）、业务开通（VLAN、业务虚端口、流量模板）、限速 QoS、组播、管理 ONT、保护。
- **ONU/ONT**：用户侧「光猫」（ONU 是设备，ONT 是终端形态）；**ONU 上联 OLT**；家庭网关/企业型。
- **PON**：无源光网络（ODN：单模光纤 + 无源分光器 1:32/1:64/1:128）；**GPON**（下 2.5G/上 1.25G，GEM、T-CONT、DBA）、**EPON**（1.25G 对称，以太）、**XG-PON/XGS-PON**（10G）、**50G PON**；下行广播+TDM（GEM Port 区分）、上行 TDMA（DBA 动态带宽分配）。
- **业务概念**：PON 口、上联口、ONT Profile（line/service/traffic template）、T-CONT、GEM Port、**业务虚端口（service-port）**、**VLAN 映射**、DBA、IGMP 组播 VLAN、QoS 流量模板。
- **对应岗位**：OLT 设备自动化测试（QoS 限速、LACP/ETH line、流量模板、业务开通）——把「ONU 光猫→OLT 汇聚→上联」讲顺，能关联到路由器/三层交换概念。

<a id="m7"></a>
## 模块七　网络安全与策略控制 ★★

<a id="s38"></a>
### 7.1 ACL（访问控制列表）

- **作用**：匹配报文（或路由前缀）的条件列表，permit/deny；用于**接口过滤、NAT 匹配、PBR 匹配、路由过滤、QoS 分类、管理面限源**。
- **华为 VRP 编号**：
  - **基本 ACL 2000–2999**：只看**源 IP**；
  - **高级 ACL 3000–3999**：源/目的 IP、协议、源/目的端口、TCP 标志、DSCP、分片等；
  - **二层 ACL 4000–4999**：源/目 MAC、以太类型、802.1p、时间；
  - **用户 ACL 6000–6999**、**用户自定义 5000–5999**。
- **思科 IOS**：**标准 1–99、1300–1999**（仅源 IP）；**扩展 100–199、2000–2699**（源目 IP、协议、端口）。
- **匹配规则**：
  - 华为按**规则序号从小到大**匹配（步长默认 5；`rule 5 permit ...`），**末尾默认 permit any**（不写 deny 规则就全部放行！）；可用 `acl 3000 auto` 改成深度优先/配置顺序排序；反掩码中 0 必须匹配、255 忽略；`rule 5 permit source 10.0.0.0 0.0.0.255`、`rule 10 permit tcp source 10.0.0.0 0.0.0.255 destination 172.16.1.1 0 destination-port eq 80`。
  - 思科末尾**隐含 deny any**（记得配 permit）；华为默认 permit，写 `traffic-filter inbound acl 3000`（或 `traffic-filter acl 3000 inbound`）应用。
- **放置位置**：**标准 ACL 靠近目的**，**扩展 ACL 靠近源**（尽早丢，省带宽）；
- **只限制源 IP** → 基本/标准 ACL；**要限端口/协议** → 高级/扩展；
- **验证**：`display acl 3000`（看 rule 命中计数 counting）、`display traffic-filter applied-record`。
- **延伸**：ACL 不是防火墙——无状态、不防 IP 欺骗（需 uRPF）、不跟踪会话；大 ACL 影响性能需检测/聚合。

<a id="s39"></a>
### 7.2 ACL vs Route-Policy/Route-Map

- **ACL**：只能**匹配**（permit/deny），不能改属性；用于过滤报文/路由前缀条件；
- **route-map（思科）/ route-policy（华为/H3C）**：**匹配（if-match）+ 动作（set/apply）**，节点（node）按序匹配，permit 表示匹配成功继续执行动作，deny 表示匹配且不再看后续节点；末尾隐式 deny；
  - **可 set**：Local_Pref、MED、Community、AS_PATH（additive/prepend）、Next-Hop、Metric、Cost、Origin、Preference、Route-Tag、Expensive 等（BGP/OSPF 重分发常用）；
  - **使用场景**：路由重分发引入（redistribute ospf → bgp 时改属性/过滤）、BGP 邻居入出向策略（`peer x route-policy X import/export`）、OSPF 区域/重分发、PBR（`if-match acl` → `apply ip-address next-hop`）、QoS 策略。
- **配合**：route-policy 中 `if-match ip-prefix/ip-prefix`（前缀）、`if-match acl`、`if-match community-filter`、`if-match as-path-filter`；set `local-preference`、`community`、`as-path` 等。
- **典型问**：ACL 主要用于**接口流量过滤/限源/NAT/PBR/QoS**；route-map 用于**路由过滤与属性修改（控制面）**。

<a id="s40"></a>
### 7.3 静态路由 vs 策略路由（PBR）vs 路由策略

| 维度 | 静态路由 | 策略路由 PBR | 路由策略 Route-Policy |
|---|---|---|---|
| 工作对象 | 路由表（按**目的**地址） | **数据报文**按源/目的/协议/端口/长度等策略 | **路由**（控制面） |
| 是否改转发路径 | 通过路由表生效 | **直接指定下一跳/出接口/优先级/DSCP** | 本身不转发，只过滤/改属性 |
| 优先级 | 服从路由表选优（Preference/度量） | **优先于路由表** | 作用于路由发布/接收/重分发 |
| 场景 | 小网、默认路由、备份浮动静态 | 双出口按源网段/业务分流、流量牵引、逃生 | 重分发过滤、BGP 策略、OSPF 过滤 |
| 配置（华为） | `ip route-static 0.0.0.0 0.0.0.0 1.1.1.1` | `acl 3000 ...` → `policy-based-route P1 permit node 10 if-match acl 3000 apply ip-address next-hop x` → 接口 `ip policy-based-route P1 ` | `route-policy RP permit 10 if-match acl 3000 set metric 10` |
| 配置（思科） | `ip route` | `route-map PBR permit 10 match ... set ip next-hop ...` → 接口 `ip policy route-map PBR` | `route-map` 用于 redistribute/neighbor |
- **典型考点**：PBR 优先级高于路由表；路由策略不直接引导数据；OSPF 过滤用 `distribute-list/filter-policy` 也是路由策略考虑范畴。
- **注意**：PBR 有可能导致**回程路由不对称**，需对端也有回程/或加「default next-hop」逃生。

<a id="s41"></a>
### 7.4 防火墙与安全体系

- **防火墙**：**安全区域**（Trust 内网、Untrust 外网、DMZ 对外服务区、Local 设备自身）；**安全策略**基于源/目的区域+地址+服务（端口/协议）+应用+用户+时间；默认拒绝，按序匹配；**会话表**（状态检测：首包建会话、后续命中会话直接转发）、UDP/ICMP 伪会话。
- **NAT**：源 NAT（出向，私网→公网地址池/端口复用 PAT）、目的 NAT（公网→内网服务，可端口映射）、双向 NAT、NAT Server；华为 USG 配 `nat-policy`/`nat server`；Cisco ASA `object network` + `nat (inside,outside) dynamic`/`static`。
- **高可用**：双机热备（主备/负载分担，HRP/ASA failover + VRRP 联动）、心跳线、配置同步、会话同步（切换业务不中断）。
- **安全设备全景**：
  - 边界：防火墙、IPS（入侵防御，串联阻断）、IDS（入侵检测，旁路镜像告警）、WAF（Web 应用防火墙）、抗 DDoS/流量清洗、VPN 网关（IPsec/SSL VPN）、上网行为管理；
  - 内网：堡垒机（运维审计/统一入口/录音录像）、日志审计（留存≥6 个月）、数据库审计、终端准入（NAC/802.1X）、漏洞扫描、网络防病毒、沙箱（APT）、态势感知/蜜罐；
  - 等保 2.0（等级保护）：定级—备案—建设整改—等级测评—监督检查；三级要求「一个中心（安全管理中心）、三重防护（安全通信网络/安全区域边界/安全计算环境）」；常见技术点：身份鉴别、访问控制、安全审计、入侵防范、恶意代码防范、数据完整性与保密性、备份恢复、剩余信息保护、集中管控。
  - 行业合规：**金融/证券期货**（网络安全等级保护 + 证监会合规 + 灾备）、**电力监控系统**（安全分区、网络专用、横向隔离、纵向认证）。
- **机房安全采购与组网**（深圳 CA）：
  - 采购：出口路由器/多线负载&链路负载、防火墙 HA、IPS/IDS/WAF、抗 DDoS、VPN、上网行为、堡垒机、日志审计、数据库审计、准入、负载均衡（链路+服务器）、NMS 网管、核心/汇聚/接入交换机、AP/AC、服务器/存储/虚拟化、UPS/柴发/机柜/PDU/空调/动环/消防/综合布线；
  - 组网：`外网 → 出口路由 → 防火墙(HA) → 核心(双机/堆叠) → 汇聚 → 接入 → 终端`；DMZ 独立安全域挂防火墙；服务器区与办公区 VLAN 隔离 + ACL；双上联/双电源/跨设备聚合；管理区带外管理独立。
  - 原则：高可用（无单点）、分区隔离、纵深防御、最小权限、冗余可扩展、可审计。

<a id="s42"></a>
### 7.5 服务器安全检测（给一台服务器如何做安全检查）

- **账号与认证**：检查 `/etc/passwd`、`/etc/shadow` 中多余账号/空口令/Uid 0 用户；root 远程登录限制（sshd_config `PermitRootLogin no`）、改默认端口、仅密钥登录；密码策略（PAM pwquality/login.defs）、`faillock` 登录失败锁定；sudo 权限最小化。
- **服务与端口**：`ss -tlnp`/`netstat -tulnp`、`nmap 127.0.0.1` 看多余端口；关闭不必要服务（`systemctl disable --now postfix/rpc/cups...`）；`chkconfig`/`systemctl list-unit-files`；防火墙 `firewall-cmd --list-all` / `iptables -L -n` 最小放行；SELinux/AppArmor 开启。
- **补丁与基线**：`uname -r`、`cat /etc/os-release`、`yum/apt list --upgradable`/`rpm -q kernel` 补丁级别；对照 CIS 基线核查；内核参数（sysctl：ip_forward、SYN cookie、ICMP 重定向）。
- **漏洞扫描**：**Nessus / OpenVAS / 绿盟 RSAS / Qualys** 扫系统与服务漏洞；Web 应用 AWVS/AppScan 查 SQL 注入、XSS、目录遍历、弱口令、越权；给分级报告与加固建议。
- **后门与入侵痕迹**：`ps -ef`/`top` 异常进程；`ss -antp`/`lsof -i` 异常外联；`crontab -l`、`/etc/cron.*`、`/etc/rc.local`、systemd 服务、开机启动；`last`/`lastlog`/`/var/log/secure`/`journalctl`；`history`；`find / -mtime -3 -type f -perm -4000`（近期 SUID 文件）；rootkit 检测（rkhunter/chkrootkit）；文件完整性（AIDE/tripwire、rpm -Va、md5sum 比对）。
- **日志/审计**：rsyslog 外发、auditd 规则、登录/命令审计；日志留存；NTP 时间同步。
- **输出**：资产清单 + 基线核查表 + 漏洞报告 + 加固方案（先备份/快照 → 分批整改 → 复测/复扫 → 报告闭环）。

---

<a id="m8"></a>
## 模块八　数据中心、云、虚拟化与广域网 ★★

<a id="s43"></a>
### 8.1 Spine-Leaf（叶脊架构）

- **结构**：Spine 层（核心）与 Leaf 层（接入/服务器）；**每台 Leaf 全连所有 Spine**；**Leaf 之间不互连**；服务器/防火墙/Border 接 Leaf。
- **转发原理**：全三层路由（Leaf↔Spine 建立 eBGP/OSPF 邻居）+ **ECMP** 哈希分流到所有 Spine 路径；无 STP 阻塞、**所有链路全利用**；固定跳数「Leaf-Spine-Leaf」，时延可预测；扩容加 Spine（提带宽）或加 Leaf（提端口）。
- **收敛比**：上下行带宽比（1:1 无阻塞，常见 3:1/4:1 视业务）。
- **为什么适合东西向**：虚拟化/分布式存储/微服务/大数据/AI 训练都是服务器—服务器 any-to-any 大流量；传统三层架构「接入→汇聚→核心」南北向设计、跨机柜流量绕行、STP 阻塞一半链路、VLAN 4096 限制。
- **Overlay**：Underlay 是物理 Leaf-Spine 路由网；Overlay 常用 **VXLAN + BGP EVPN**（VTEP 在 Leaf/NVE，租户 VNI 隔离，控制面 BGP EVPN 传递 MAC/IP）。
- **对比表**（答题按四点）：防环（STP vs 三层 ECMP）、流量模型（南北 vs 东西）、扩展（上行收敛 vs 横向线性）、虚拟化支持（VLAN vs VXLAN）。

<a id="s44"></a>
### 8.2 VXLAN / EVPN / SDN / SD-Access / SD-WAN

- **SDN**：控制面与转发面分离；三层：应用层（业务/编排）—控制层（控制器，北向 REST API；南向 **OpenFlow/NETCONF/OVSDB/BGP-LS/PCEP**）—基础设施层（交换/路由/vSwitch）。
- **VXLAN**：MAC-in-UDP/IP 封装；**24 位 VNI**（约 1600 万）；**默认 UDP 目的端口 4789**（可配 8472）；**VTEP（NVE）** 负责封装解封装；BGP EVPN 作为控制平面（Type2 MAC/IP、Type3 VTEP 发现、Type5 路由），支持 VM 跨三层迁移/租户隔离/多活网关（Anycast Gateway）；MTU 需 +50 字节。
- **SD-Access（Cisco DNA Center）**：Underlay = IS-IS 路由 Fabric；Overlay = **VXLAN**；控制平面 = **LISP**（Map-Resolver/Map-Server、边界 Leaf 作 PxTR）；角色：**Edge 节点**（接终端/AP）、**Border 节点**（对外/出网）、**Control-Plane 节点**（LISP 映射+Pub/Sub 主机追踪）、**Intermediate 节点**（Underlay 转发）；身份 = **ISE（802.1X/Profiling）**；策略 = **SGT 安全组标签 + SGACL**；可跨园区有线/无线统一。
- **SD-WAN**：企业广域网 SDN；控制器编排（vManage/vSmart/vBond）+ cPE/vEdge；核心能力：**多链路混合（MPLS/Internet/4G/5G）+ 应用识别 + 策略选路 + 自动故障切换 + IPsec Overlay 全互联 + ZTP 零接触部署 + 集中可视化/SLA**；替代/补充传统静态 MPLS。
- **答题层次**：先说「控制转发分离」，再落到具体架构（Underlay 路由、Overlay VXLAN、控制器、策略）。

<a id="s45"></a>
### 8.3 虚拟化

- **Type 1（裸金属）**：Hypervisor 直接装在硬件：**VMware ESXi、KVM（Linux 内核内建）、Xen、Hyper-V**；企业/云数据中心，性能高、支持 vMotion/HA/DRS。
- **Type 2（宿主型）**：装在 OS 之上：**VMware Workstation、VirtualBox、Parallels**；个人桌面开发测试、性能损耗、依赖宿主。
- **虚拟化基础**：CPU 虚拟化需 BIOS 开 **VT-x/AMD-V**；全虚拟化/半虚拟化（virtio）；内存虚拟化（EPT/NPT）；**虚拟交换机**（vSwitch/Linux bridge/OVS）与**端口组**、VLAN/Trunk；虚拟磁盘（vmdk/qcow2，精简置备/厚置备）；快照/克隆/模板；**在线迁移 vMotion**（共享存储+网络同二层/或 vMotion 网络）；**HA**（主机宕机自动重启 VM）、**DRS**（负载均衡）。
- **部署（如实说没做过生产 ESXi）**：装 ESXi → 配管理 IP/DCUI → vCenter 添加主机/集群 → 配 vSwitch/端口组/存储（iSCSI/NFS/本地）→ 上传 ISO 建 VM → 装 VMware Tools → 配 HA/DRS；KVM 用 `virt-install/virsh/libvirt`、bridge/ovs。
- **虚拟机网络模式**：NAT（VM 共享宿主上网）、桥接（VM 与宿主同二层，可被局域网访问）、Host-Only（仅与宿主通信）、内部网络；排障先看模式与虚拟交换机/VLAN 配置。

<a id="s46"></a>
### 8.4 存储与 RAID

- **DAS/NAS/SAN/分布式/对象**：直连、文件级（NFS/SMB）、块级（FC/iSCSI，多路径 MPIO）、分布式（Ceph/三副本/EC 纠删码）、对象（S3/MinIO）。
- **RAID 表**（见 Q55 答案）：0 条带 N（无冗余）、1 镜像 N/2（容 1）、4 专用校验 N-1（容 1，淘汰）、5 分布式奇偶 N-1（容 1，写惩罚 2 读 2 写）、6 双校验 N-2（容 2，写惩罚更大、重建安全）、10 镜像+条带 N/2（容每组 1，性能好但成本高）。
- **关键概念**：条带化、奇偶校验、**热备盘（全局/局部）**、重建 rebuild（大容量慢、期间再坏风险高）、写缓存+BBU、硬 RAID vs 软 RAID（mdadm）、**RAID ≠ 备份**；数据库/虚拟化常用 RAID10/RAID6；4TB+ 盘建议 RAID6/RAID10 或分布式 EC。
- **云/分布式存储**：三副本（强一致、成本 3x）、纠删码 EC（省空间、恢复耗 IO）；HDFS/对象存储。

<a id="s47"></a>
### 8.5 数据库高可用（会讲方案即可）

- **MySQL**：主从复制（binlog → relay log；异步/半同步）→ 读写分离（ProxySQL/MyCat/ShardingSphere/应用层）；**MHA**（自动故障转移+VIP 漂移）；**MGR（组复制）**（Paxos 多数派、单主/多主、MySQL Shell InnoDB Cluster + Router 自动选主）；**InnoDB Cluster**；双主+Keepalived/VRRP；备份（mysqldump/XtraBackup 全备+增备）、监控复制延迟/主从一致性。
- **PostgreSQL**：流复制（WAL）+ 同步/异步；Patroni + etcd/Consul 自动选主；**高可用连接池**。
- **openGauss**：主备/一主多备 + DCF（分布式一致性）自动选主；cm 集群管理。
- **Oracle**：Data Guard 主备（物理/逻辑）、RAC（共享存储 Active-Active）、GoldenGate。
- **通用手段**：多副本/多可用区、自动选主+VIP/DNS 漂移、读写分离、连接池/负载均衡、备份恢复演练、分库分表、扇出/缓存（Redis）。

<a id="s48"></a>
### 8.6 CDN / IDC 选址 / 全球多机房架构与监控 ★★

- **CDN 选点维度**：
  ① **靠近用户**（人口密集城市、ISP 汇聚/接入层、大客户/下载/视频热点区域）；② **网络资源**（多线接入、本地 IXP、运营商互联、国际出口/海缆登陆站、到主干网跳数低）；③ **回源链路**（到源站/中心/对象存储的专线与带宽、回源率/回源时延可控）；④ **成本**（带宽单价、机柜租金、电价、人力、税）；⑤ **合规/牌照**（IDC/ISP 牌照、数据合规、内容合规）；⑥ **机房质量**（Tier 等级/电力冗余/网络冗余/空调/消防/安防/海拔台风洪水地震）；⑦ **可运维**（远程运维/本地驻场/供应商 SLA/扩容余量）。
  - 获取出口/主干道信息：当地运营商/ISP、IXP/PeeringDB、公开数据（Cloudflare Radar、RIPE Atlas、APNIC/BGP 路由表、Telegeography）、合作伙伴、实测 traceroute/拨测。
- **IDC 在海外新建（泰国等）维度**：网（运营商数量、IXP、海缆）、电（双路市电/电价/稳定性/UPS/柴发）、灾（洪水/台风/地震/海平面/地质）、政策法规（外资/牌照/数据本地化/土地/建设审批/税务/清关）、成本、人才市场、交通物流/机场、客户与生态（云 on-ramp、大客户）、可扩展性、安防/消防、气候对制冷/PUE 影响。
- **欧洲跨国稳定架构**（答题框架）：
  1. **核心枢纽 POP**：法兰克福（DE-CIX）、阿姆斯特丹（AMS-IX）、伦敦（LINX）、巴黎、都柏林等；
  2. **冗余**：至少 2 个核心 POP 互备，边缘节点双上联到核心（专线/IPLC/MPLS/SD-WAN）；每个 POP ≥2 家不同运营商、不同物理路由；多线 BGP + BFD/探针自动切换；OVERLAY（IPsec）备份；
  3. **合规**：GDPR、数据分类、跨境传输 SCC、日志留存；
  4. **云/回源**：混合云/Direct Connect/IX Peering；
  5. **运维**：7×24 集中 NOC + 当地现场支持，监控拨测、SOP、演练、备件。
  - 欧洲运营商：Vodafone（英国/德国/意大利/西班牙/葡萄牙/爱尔兰等）、DT（德电/T-Mobile）、Orange、Telefónica/O2、TIM、Proximus、KPN、Swisscom；各国固网 Openreach 等；MVNO 租网模式；城市覆盖率好、偏远山区弱；跨国需多国牌照/本地合作。
- **全球多机房监控与运营体系**：
  - **采集**：SNMP/Telemetry（gRPC）、NetFlow/sFlow、Syslog、**主动拨测**（全球探针 ICMP/TCP/HTTP/DNS/组播合成监控）、开关/温湿度/电源动环、云监控 API；
  - **平台**：Prometheus+Grafana+Alertmanager、Zabbix、ELK、NMS/CMDB/配置备份、跳板机；
  - **集中+分级**：总部 NOC 7×24 值班、区域/本地值守，告警分级（P0–P4）、升级矩阵、SOP/runbook、工单/复盘（Postmortem）、变更管理（ITIL）、演练；
  - **指标**：设备在线率/CPU/内存/温度/光功率/电源风扇/端口 up-down/错包丢包；链路带宽利用率/时延 RTT/抖动/丢包/可用率；BGP/OSPF 邻居、路由数/flapping；服务 HTTP 状态码/成功率/时延/首屏/TPS/QPS/DNS 解析时延/TCP 建连；CDN 命中率/回源率；容量趋势/扩容预测；SLA 可用率 99.9/99.99%、MTTR/MTTA。
  - **告警治理**：静态阈值+动态基线、同源聚合/依赖抑制/静默窗口、根因关联、降噪。

<a id="s49"></a>
### 8.7 云网络（AWS）★

- **AWS**：**EC2**（虚拟机/实例类型/AMI/安全组/弹性 IP）、**VPC**（子网 public/private、路由表、**IGW**、**NAT Gateway**、VPC Peering/Transit Gateway、VPC Endpoint、VPN/Direct Connect）、**安全组（有状态、默认拒绝、仅允许规则、实例级）** vs **NACL（无状态、子网级、允许+拒绝）**、**ELB/ALB/NLB**、**Route 53**（托管 DNS/健康检查/路由策略）、**CloudFront（CDN）**、**S3**、**RDS/Aurora**、**IAM**、**CloudWatch/Flow Logs**。
- **云网排障**：VPC Flow Logs → 安全组/NACL → 路由表/IGW/NAT → 端口/服务；多 AZ 高可用；混合云专线（Direct Connect）+ VPN 备份。
- **如实回答**：用过 DigitalOcean VPS（Droplet）+ 防火墙/SSH/公网 IP；没有深度使用 AWS 生产；可迁移的知识（TCP/IP、Linux、VPC 路由/安全组思想）。

---

<a id="m9"></a>
## 模块九　Linux 运维基础 ★★★

<a id="s50"></a>
### 9.1 命令地图（按场景背，不按字母背）

| 场景 | 命令 |
|---|---|
| 文件/目录 | `ls -lha`、`cd`、`pwd`、`mkdir -p`、`cp -r`、`mv`、`rm -rf`（慎）、`touch`、`ln -s`、`stat`、`file` |
| 查看/过滤 | `cat`、`less`、`head`、`tail -f`、`grep -rn`、`wc -l`、`sort -rh`、`uniq -c`、`cut`、`awk`、`sed` |
| 查找 | `find /path -name "*.log" -size +100M -mtime +7 -exec ls -lh {} \;`、`which/whereis`、`locate` |
| 磁盘 | `df -h`、`df -i`、`du -sh /*`、`du -ah /x` 再配合 `sort -rh` 与 `head`、`lsblk`、`fdisk -l`、`mount`、`umount`、`lsof +L1`（已删未释放） |
| 内存/CPU/进程 | `free -h`、`top`/`htop`、`ps -ef`/`ps aux`、`uptime`、`vmstat 1`、`iostat -x 1`、`sar`、`pidstat`、`kill -9`、`nice/renice` |
| 网络 | `ip a`、`ip r`、`ip neigh`、`ifconfig`、`ping`、`traceroute`/`mtr`、`ss -tlnp`/`netstat -tulnp`、`curl -I`/`wget`、`ssh/scp`、`telnet host port`/`nc -zv`、`tcpdump -i eth0 port 22 -nn`、`ethtool eth0`、`arping`、`dig/nslookup` |
| 用户/权限 | `useradd/usermod/userdel`、`passwd`、`groupadd`、`id`、`who/w/last/lastlog`、`su -`、`visudo`、`chmod`、`chown`、`umask` |
| 服务/日志 | `systemctl status/start/stop/restart/enable/disable xxx`、`journalctl -u sshd -f`、`/var/log/messages`、`/var/log/secure`（Ubuntu 为 `auth.log`）、`dmesg -T` |
| 软件/压缩 | `yum/dnf/apt install`、`rpm -qa`、`tar -zcvf/-zxvf`、`zip/unzip`、`gzip` |
| 计划任务/时间 | `crontab -l/-e`、`/etc/crontab`、`date`、`timedatectl`、`ntpdate/chronyc` |
| 系统信息 | `uname -a`、`cat /etc/os-release`、`hostnamectl`、`lscpu`、`lsblk`、`dmidecode`、`ipmitool sdr` |

<a id="s51"></a>
### 9.2 权限

- **数字法**：r=4、w=2、x=1；`755`（目录、脚本：rwxr-xr-x）、`644`（文件：rw-r--r--）、`600`（私钥：rw-------）、`700`（.ssh 目录）、`750`；`chmod u+x,g-w,o-r file` 符号法。
- **chown/chgrp**：`chown -R user:group /path`；**umask**：默认 022 → 新建文件 644、目录 755（root）；普通用户 002。
- **特殊位**：**SUID（4）** 以文件属主身份执行（`/usr/bin/passwd`，ls 显示 `rws`）；**SGID（2）** 继承属组（目录内新文件继承组）；**Sticky（1）** 仅属主/root 可删（`/tmp`，`rwxrwxrwt`）。
- **sudo**：`visudo` 编辑 `/etc/sudoers` 或 `/etc/sudoers.d/`，`%wheel ALL=(ALL) ALL`；最小权限。
- **文件属性**（扩展）：`lsattr/chattr +i` 防改；ACL `setfacl -m u:user:rw file`、`getfacl`。

<a id="s52"></a>
### 9.3 磁盘/内存/CPU/硬件排查

- **磁盘满**：`df -h`（空间）/`df -i`（inode）→ `du -sh /* | sort -rh` 找大目录 → `find / -xdev -type f -size +500M -exec ls -lh {} \;` 找大文件 → `lsof | grep deleted` 或 `lsof +L1` 看已删除仍占用的句柄（重启/truncate 释放）→ 日志清理（先 `: > file` 清空再排查 logrotate）；`/var/log`、/tmp、Docker/overlay、MySQL binlog 常见。
- **写 shell 清理脚本（安全步骤）**：`find LOG_DIR -type f -name "*.log*" -size +100M -mtime +7 -print > /tmp/bigfiles.txt`（先列出/人工确认）→ 再用 `while read` `: > "$f"` 或 `xargs -r rm -f`；别用 `rm -rf` 盲目删；优先截断正在写入的日志。
- **内存**：`free -h` 看 used/available/buff-cache；`top` 按 M 排序找进程；OOM 看 `dmesg | grep -i killed`；`/proc/meminfo`、`ps aux --sort=-%mem | head`。
- **CPU 高**：`top` 看 us/sy/wa/si 比例（us 用户程序、sy 内核/软中断、wa IO 等待、si 网络软中断攻击/流量、id 空闲）；`top -Hp PID` 找线程、`pidstat`、`perf top`、`cat /proc/interrupts`；多核用 `mpstat -P ALL 1`。
- **磁盘 IO**：`iostat -x 1` 看 %util、await、svctm、r/s w/s；`iotop` 找进程。
- **硬件查看**：`lscpu`/`cat /proc/cpuinfo`；`dmidecode -t memory`；`lsblk`/`fdisk -l`/`smartctl -a /dev/sda`；`lspci | grep -iE 'raid|eth'`；RAID 卡工具 `storcli64 /c0 show`（MegaCli -PDList）；网卡 `ethtool eth0`（Speed/Duplex/Link detected/错包）、`ip -s link`；电源/风扇/温度 `ipmitool sdr`、`ipmitool sensor`、`sel list`；`dmesg -T` 看硬件报错（MCE、SATA 超时、link down）。

<a id="s53"></a>
### 9.4 Linux 网络配置

- **临时**：`ip addr add 192.168.1.10/24 dev eth0`、`ip link set eth0 up`、`ip route add default via 192.168.1.1`、`echo "nameserver 8.8.8.8" > /etc/resolv.conf`、`ip addr del ...`。
- **永久**：
  - RHEL/CentOS/Rocky：`/etc/sysconfig/network-scripts/ifcfg-eth0`（`BOOTPROTO=static`、`ONBOOT=yes`、`IPADDR/NETMASK/GATEWAY/DNS1`）或 **nmcli**：`nmcli con mod eth0 ipv4.addresses 192.168.1.10/24 ipv4.gateway 192.168.1.1 ipv4.dns 8.8.8.8 ipv4.method manual` → `nmcli con up eth0`；
  - Ubuntu：`/etc/netplan/01-netcfg.yaml`（`addresses: [192.168.1.10/24]`、`routes: - to: default via: 192.168.1.1`、`nameservers`）→ `netplan apply`；
  - Debian 老版 `/etc/network/interfaces`；主机名 `hostnamectl set-hostname`；`/etc/hosts` 静态解析。
- **验证**：`ip a`、`ip r`、`cat /etc/resolv.conf`、`ping 网关`、`ping 8.8.8.8`、`nslookup/dig`、`ss -tlnp`、`curl -v`、`traceroute`；**`ping IP 通但域名不通`** = DNS 问题；**`ping 8.8.8.8 通但 ping 域名慢`** = DNS/解析。
- **虚拟机网络模式**：NAT、桥接、Host-Only、内部网络；桥接需选对物理网卡（宿主机 WLAN 常不支持桥接），NAT 模式端口转发/VirtualBox 端口转发。

<a id="s54"></a>
### 9.5 SSH/服务器无法登录 & ping 不通排障树（高频）

**A. ping 通但登录不上（22/SSH）**：
1. **服务**：`systemctl status sshd`、`ss -tlnp | grep ssh`（端口监听？改端口？）；服务崩溃重启。
2. **防火墙/安全组**：本机 `iptables -L -n -v` / `firewall-cmd --list-all` / `ufw status`；云安全组/网络 ACL；主机侧 `tcp_wrappers` `/etc/hosts.deny|allow`。
3. **抓包确认**：客户端 `tcpdump -i any port 22` 或服务端抓包，看 SYN 是否到达、是否有 RST/超时（SYN 到但无回应 = 丢在防火墙/规则；无 SYN = 路由/网络）。
4. **账号**：`id user`（存在？）、`passwd -S user`（锁定/过期）、`chage -l user`、`/etc/pam.d/system-auth`、`faillock`/`pam_tally2`（多次失败被锁）；shell `/sbin/nologin`；家目录权限（`chmod 700` 属主正确、`authorized_keys` 600、.ssh 700）。
5. **sshd_config**：`PermitRootLogin`、`PasswordAuthentication`、`AllowUsers`、`MaxAuthTries`、`UsePAM`；改完 `sshd -t` 再 reload；SELinux 端口（`semanage port`）/`setenforce 0` 验证。
6. **系统资源**：`df -h`/`df -i` 满（无法写 PAM 会话/临时文件）、`free`/`ps` 进程满（fork 上限）、`cat /proc/sys/kernel/...`、CPU 高；`dmesg` OOM。
7. **日志**：`/var/log/secure`/`auth.log`、`last`、`lastb`、`journalctl -u sshd`。
8. 其他：时间不同步（影响 Kerberos/证书）、DNS 反解慢、密钥格式错误、连接数限制（`MaxStartups`）、Fail2ban 封 IP。

**B. 连 ping 都不通**：
1. **本机**：`ip a`（IP/掩码/网卡 up）、`ip r`（默认网关）、`ip neigh`/`arping 网关`（ARP 是否解析，二层通不通）；`ip link` 看 LOWER_UP。
2. **防火墙/安全组**：ICMP 被禁 → 用 `nc -zv ip 22`/`telnet` 测端口；云安全组/VPC 路由/NACL。
3. **链路层**：网卡灯/速率/双工（`ethtool`）、网线/光模块/交换机端口 VLAN、虚拟机网络模式（NAT 时外部无法主动访问）、聚合/Bond。
4. **网络层**：`traceroute`/`mtr` 看断在哪一跳；中间路由/ACL/策略路由/不对称回程；跨网段网关/掩码错；MTU（小包通大包不通，`ping -f -s 1472`）。
5. **对端**：目标主机宕机/关机/网卡 down、IP 冲突/ARP 欺骗、禁 ping 但有端口开放（正常现象）。
6. **DNS**：ping 域名不通但 ping IP 通 → DNS。

**记住一句话**：**「通不通看三层（IP/路由），登录看应用（sshd/PAM/防火墙/资源），丢包看二层（链路/ARP/MTU）」**。

<a id="m10"></a>
## 模块十　Python、自动化测试与 AI ★★☆

<a id="s55"></a>
### 10.1 Python 在网络工程/测试中的能力地图

| 方向 | 常用库/工具 | 能做什么 |
|---|---|---|
| SSH 登录设备 | `Paramiko`（SSH2 协议）、`Netmiko`（多厂商封装）、`Scrapli`、`pexpect` | 批量登录下发配置、采集 `display` 回显、保存配置 |
| 编排调度 | `Nornir`、`Ansible`（Python 底层）、`Fabric` | 并发/分组/流水线执行 |
| 配置模板 | `Jinja2` + YAML/CSV/Excel 数据 | 根据变量生成标准配置 |
| 回显解析 | `TextFSM`、`Genie`、`ntc-templates`、正则 | 把回显变结构化字典 |
| 现代接口 | `ncclient`（NETCONF/YANG）、`RESTCONF`、`gRPC`、`requests` | 对接控制器/云 API |
| 测试框架 | **`pytest`**、`unittest`、`pyATS/Genie`、`RoboFramework` | 参数化用例、断言、夹具/前置清理、报告（JUnit/Allure） |
| 打流/抓包 | 测试仪 API（Spirent/Renesas）、`scapy`、`socket` | 构造报文、发包、验证/dataplane |
| 数据/系统 | `pandas`/`numpy`、`psutil`、`subprocess`、`logging`、`paramiko` | 分析测试数据、采集系统指标、调外部命令 |
| Web/平台 | `Flask`/`FastAPI` | 做简易测试平台/接口 |

**答题思路**：先说「我会基础语法 + pandas/numpy 做过数据分析」，再说「网络方向用 Paramiko/Netmiko 登录设备，pytest 组织用例，Jinja2 生成配置，requests 调 API」；**诚实说**未独立开发过完整软件。

<a id="s56"></a>
### 10.2 自动化测试框架分层：AW / SAW / 用例

- **AW（Atomic Work，原子操作）**：框架/开发提供的最小可复用动作单元，一般封装**一条/一组设备操作**（下发一条命令或一段 XML config、查询一个状态）；**与具体测试用例无关、可复用**。
- **SAW（Service Atomic Work，业务原子操作/服务步骤）**：把**多个 AW 按业务流程组合**成一个业务级步骤（如「创建流量模板并绑定到 VLAN」「建立 LACP 聚合组」）；
- **Test Case（用例脚本）**：Python 脚本按测试步骤调用 **SAW/AW**，用数据驱动参数化 + **断言** 预期结果 → 记录日志 → 清理恢复；通过框架接口/夹具拿到设备连接。
- **关系**：**AW（积木）→ SAW（组件）→ Test Case（成品）**；分层好处：屏蔽设备命令差异、复用、可维护、降低写用例门槛；缺点：**封装不透明**，写脚本的人容易只调用不理解特性，出问题定位难。
- **脚本执行 flow（QoS 限速用例）**：
  1. 读用例数据/规格（如 512 模板上限、CIR 80%）；
  2. 环境准备/清理残留（回初始态）；
  3. 调 AW/SAW 逐步下发配置（下发 XML config/CLI），每步检查返回值；
  4. 检查配置面（`display` 对象数、参数）+ 告警/单板状态；
  5. 数据面（如需）：调测试仪打流 → 读统计 → 与预期比对（速率/丢包/时延）；
  6. 异常/边界：第 513 个对象 → 应返回达上限错误而非 General Error；单板复位/主备倒换后恢复；
  7. 清理并恢复环境；日志/报告归档；有问题提单（版本、单板、步骤、预期/实际、返回值、日志）。
- **AI 辅助写脚本**：AI 生成初稿 → 人工 Review（测试点是否覆盖、断言、边界、清理、规范）→ 调试 → 门禁 → 修改 → 提交；常见问题：漏测试点/跳过断言、命名与格式不符门禁、残留未清理、命令/接口过时/幻觉、环境差异；**"调不过就跳过/重新生成"是坏习惯**——会掩盖缺陷；人工价值：**定义预期与断言、理解特性、环境协调、质量把关**。

<a id="s57"></a>
### 10.3 AI 时代对网络工程师的影响（观点题）

- 客观：AI 能辅助配置生成/脚本编写/日志分析/文档查询/知识问答，厂商有内部专用模型；但多厂商异构、现场环境、复杂故障隔离、方案权衡、责任归属仍需工程师。
- 应对：**原理 + 排障方法论 + 自动化能力 + 用 AI 提效 + 业务理解**；把 AI 当"外骨骼"而非"替身"；基础重复工作会被压缩，能定义问题/验证结果的人更值钱。
- 英文问答可按模块十二准备。

<a id="s58"></a>
### 10.4 Python / Linux / AI 工具实测准备（面试常追问）

- 准备 2 个可手讲的小例子：① 用 Paramiko/Netmiko 批量执行 `display version` 并把结果存文件；② 用 `find`/`awk` 统计日志中错误数；能说出**异常处理、超时、并发**。
- 会用工具（如实）：平时用 AI 编程助手（Claude Code/Codex 等）写脚本/查 bug；面试时强调"我会先读懂再提交"。
- **不会的不要写进简历**：简历上「CAR/WRR/双速三色桶」等词被逐条追问翻车（见模块十二）。

---

<a id="m11"></a>
## 模块十一　网络测试专项 ★★★（测试岗核心）

<a id="s59"></a>
### 11.1 测试流程与缺陷管理

- **流程**：需求分析 → 测试计划/测试方案 → 用例设计 → 用例评审 → 环境搭建 → 冒烟/执行 → **缺陷提交与跟踪** → 回归测试 → 测试报告/准出评审 → 上线验证；敏捷：需求→用例→持续集成（门禁/自动化）。
- **测试分类**：功能测试、规格/边界测试、异常测试、可靠性（稳定性/倒换/复位）、性能测试（吞吐/时延/丢包/背靠背）、兼容性（版本/单板/厂商互通）、安全测试、升级/搬迁测试。
- **缺陷单要素**：标题（版本+单板+现象）、优先级/严重级别（致命/严重/一般/提示）、环境（版本、组网、TOP+端口、License）、**步骤**、**预期结果**、**实际结果**、复现率、附件（日志、抓包、截图、配置）、责任人、状态流转（新建→确认→修复→验证→关闭/拒绝/延期）。
- **缺陷定级参考**：致命（设备重启/业务全断/数据错乱）、严重（功能失效/主备倒换失败/丢包超标）、一般（非核心功能异常/提示错误）、提示（易用性/文档）。
- 缺陷管理工具：Jira、Bugzilla、禅道、内部平台（DTS）。
- **测试用例设计方法**：
  - **等价类**：有效/无效等价类（减少用例）；
  - **边界值**：最小值、最小值-1、最大值、最大值+1、0、空、超长（规格测试核心：512/513、最大 VLAN 数、最大聚合组）；
  - **场景法**：正常主流程 + 异常流程 + 中断恢复；
  - **判定表/因果图**：多条件组合（如 VLAN+Trunk+聚合）；
  - **错误推测法**：非法参数、越权命令、重复配置、断链、重启、并发、上下限交错；
  - **状态迁移**：协议状态机（OSPF/LACP/VRRP 状态切换）；
  - **正交实验/组合测试**：参数组合覆盖；
  - **性能/压力**：并发、长稳、满规格、线速流量模型。
- **用例结构**：用例编号、标题、优先级、预置条件/组网、测试步骤（数据+操作）、预期结果、实际结果、结论/清理；**可执行、可重复、有明确预期**。
- **完整执行（以 QoS 限速为例）**：下发配置（建流量模板/策略）→ 绑定端口/VLAN → 打流（线速/超速/80% 模型）→ 读取测试仪统计（转发速率/丢包/时延/抖动）与设备统计（`display qos ... statistics`）→ **与预期比对（范围/允差）** → 检查告警/日志/单板状态 → 恢复环境（删配置、确认残留清空）→ 记录结果。

<a id="s60"></a>
### 11.2 QoS 全解（PQ/WRR/CAR/双速三色桶——简历被追问的重灾区）

**① QoS 是什么**：在带宽有限/拥塞时，对不同业务按策略区分服务——保障语音/关键业务低时延低丢包，限制低优先级业务。四大块：

1. **流分类与标记（Classification & Marking）**
   - 识别：ACL（五元组）、VLAN、入接口、DSCP（IP 头）、802.1p/CoS（VLAN 优先级）、MQC（**traffic classifier / traffic behavior / traffic policy**，华为/H3C；Cisco：class-map / policy-map / service-policy）。
   - 标记/重标记：DSCP、802.1p；信任边界（接入层信任终端或重标记）。
   - 常见 DSCP：EF(46) 语音、AF41(34) 视频、AF21(18) 数据、CS6/CS7 路由协议、BE(0)。
2. **流量监管/整形（Policing/CAR & Shaping）**
   - **CAR（Committed Access Rate）**：基于**令牌桶**的流量监管（入/出方向），超额**丢弃或重标记**（可能降级为 AF/BE）；实现简单、不缓存、丢包在入口；华为 `car cir 8000 cbs ... pir ...`（接口/策略行为下）。
   - **GTS/整形（Shaping）**：超额**缓存队列**（推迟发送、削峰），减少丢包但增加时延/内存；通常出方向用。
   - 常用命令/概念：CIR（承诺信息速率）、CBS（承诺突发尺寸）、PIR（峰值信息速率）、PBS（峰值突发尺寸）、EBS（超额突发尺寸）。
3. **队列调度（Queueing & Scheduling）**
   - **FIFO**：先入先出，简单无隔离。
   - **PQ（Priority Queue，严格优先级 SP）**：高优先级队列有包就先调度，低优先级**可能饥饿**（饿死）；适合**语音/信令**等时延敏感。
   - **WRR（Weighted Round Robin，加权轮询）**：按权重轮流调度各队列（权重表示份额），**各队列都能得到带宽，无严格时延保证**；适合能按比例共享的业务。
   - **DRR**（缺陷轮询，按报文大小扣额度，更公平）、**WFQ**、**CBQ**、**HQ**；**SP+WRR**：语音队列用 SP，其他用 WRR（主流部署）；**WRED** 拥塞避免（随机早期检测，低优先级先丢，避免 TCP 全局同步）。
   - 华为/H3C 配置：接口下 `qos wrr | qos sp` 指定队列调度方式、`qos queue 0 wrr weight 10`、`qos wrr be-weight / af-weight`（具体按设备）；MQC：classifier → behavior（`queue 0 sp` 或 `gts`/`car`/`remark dscp`）→ policy 绑定接口 `traffic-policy X inbound`；验证 `display qos queue statistics interface X`、抓包看 DSCP/VLAN pri。
4. **资源/其他**：带宽预留（LLQ）、MPLS QoS（EXP）、数据中心 ECN/PFC/ETS、拥塞标记。

**② CAR / 令牌桶 / 三色标记（必须能画图讲清楚）**
- **令牌桶模型**：桶容量 B（字节）；令牌以速率 CIR 注入；报文到达处理时需从桶取令牌 = 报文长度：
  - 桶里够 → **绿色**（承诺内，通过）；
  - 桶里不够 → 超出（红色/黄色，按策略丢弃/重标记/降优先级）。
- **单速三色 srTCM（RFC 2697）**：两桶（C 桶 CBS、E 桶 EBS），速率 CIR：
  - 报文先取 C 桶：够 → **绿**；
  - 不够再取 E 桶：够 → **黄**；
  - 都不够 → **红**。
- **双速三色 trTCM（RFC 2698）**：两桶（**C 桶 CBS** 注入 CIR、**P 桶 PBS** 注入 PIR），**先判 P 桶（峰值）再判 C 桶**：
  1. 报文长度 > P 桶可用令牌 → **红**（超出 PIR，直接超标）；
  2. 否则扣 P 桶，再看 C 桶：若 C 桶令牌不够 → **黄**（在 CIR 与 PIR 之间，可降优先级/丢弃）；
  3. C 桶够 → **绿**（≤ CIR，放行）。
  - 口诀：**「先 P 后 C；P 不够红，C 不够黄，都够绿」**（双速三色）；
  - 注意：华为的实现，C 桶满时多余令牌可流到 P 桶（增加峰值桶，按 RFC 版本/厂商实现，面试说「P 桶按 PIR 注入、C 桶按 CIR 注入，先 P 后 C」即可）。
- **颜色代表**：绿=承诺内通过；黄=超标但未超峰值（降级、允许通过）；红=严重超标（丢弃/重标记）。
- **考试式问法**：「限速 80%（CIR），打入 100% 流量，结果？」→ 理论上**约 80% 转发（绿色）**、**约 20% 被判黄/红**：若策略黄=丢弃/红=丢弃，则丢约 20%，转发率 ≈ 80%×线速；实际有桶突发 CBS 导致短时 >80%（突发），长时间平均收敛到 80%；**断言要设允差**（如 ±5%）并注明测试时长/稳定期/流量模型（恒定速率 vs 突发）。

**③ QoS 限速测试设计（限速 80% 打 100%）**
- **预期**：CIR = 接口线速的 80%（如 1G 口限速 800 Mbps），打入 1000 Mbps UDP 恒定流 → 转发 ≤ 800 Mbps + 允差，丢包 ≈ 200 Mbps；若多流/多队列，验证各队列调度权重与高优先级优先（PQ 下高优时延/丢包近 0，低优被挤占）。
- **验证方式**：测试仪统计：转发速率、丢包数、时延（min/max/avg/jitter）、乱序；设备：`display qos ... statistics` 转发/丢弃计数、队列统计；抓包看 DSCP/优先级标记是否改对（remark）。
- **步骤**：清理环境 → 配 classification（匹配流）→ behavior（car/限速 80%）→ 绑接口/入方向 → 打流（先短时 ramp-up 稳定 → 采样 60–120 s）→ 读统计 → 比对（含允差）→ 边界（100% 到 80%、90%、100%+、150% 过载；突发 CBS 大小）→ 恢复。
- **常见异常断言**：不丢包（配置未生效）、丢包 > 20%（限速过严/误匹配）、转速率波动大（队列/突发）、黄/红策略不一致、低优业务完全饿死（PQ 设计如此但需符合规格预期）。

**④ 测试维度（LACP 例，可套用其它特性）**
- 功能：基本配置、协议交互、状态机、组合场景；规格：最大实例/组/成员/超规格报错；异常：错配/参数不一致/断链/单通/误码；可靠性：主备倒换/单板复位/重启/长稳；性能：吞吐/时延/ECMP 分担均匀度；互通：多厂商/不同版本。

**⑤ 缺陷案例（要能讲一个完整故事）**
- **QoS 模板上限 512 返回 General Error**：现象：创建第 513 个 QoS 模板返回 General Error（通用错误）而非明确「规格达上限」；定位：非脚本问题，对比规格/返回码表确认是软件错误处理缺陷；处理：提缺陷（复现步骤、版本、第 512 成功/第 513 报错对比、日志）→ 开发修正错误码 → 回归 512/513 与删除后重建；反思：边界值测试要覆盖**上限、上限+1、错误码契约、资源释放**。
- **另一个「难题」素材**：新入职配置自动化环境，无文档/无熟人，用 3 天查内部网站/问同事分组验证成功 → 全部写文档给新人复用；体现主动学习/沉淀。

<a id="s61"></a>
### 11.3 测试岗面试常见追问（答法）

- **「一天写几个脚本？为何这么少？」**：如实说 1–2 个（长用例、环境依赖：单/双 OLT、单板/光模块、版本 bug 阻塞）；改进：复用 SAW、参数化、提前并行申请环境。
- **「覆盖率怎么保证？」**：规格逐条拆测试点（配置面/转发面/异常/边界/可靠性）矩阵；评审 + 缺陷反推补用例；自动化回归 + 手工探索。
- **「调试脚本怎么判断环境/设备/脚本的问题？」**：看返回码/错误信息 → 翻设备日志（logbuffer/告警）→ 对比预期（设备不支持/版本差异/命令写错）→ 最小复现（单条命令手工执行）→ 二分法隔离步骤 → 环境问题（单板/光模块/连线/拓扑）vs 设备 bug vs 脚本参数；记录到文档。
- **「你提过什么问题/有没有隐蔽 bug？」**：别答「没有」——用 512/513 的错误码缺陷 + 另一例（ONT 上线失败是流量模板没建好；重启后配置丢失需复位/清理残留）体现敏感度。

---

<a id="m12"></a>
## 模块十二　场景排障与综合表达 ★★☆

<a id="s62"></a>
### 12.1 排障方法论（所有「如何排查」题的万能骨架）

**五步**：
1. **定界与量化**：什么业务/网段/时间段/影响面？丢包率、时延、抖动、吞吐、错包计数（**先量化再动手**）；最近有无变更/割接/新业务；
2. **分层**：物理（光/电/模块/端口）→ 二层（VLAN/MAC/STP/环路/聚合）→ 三层（ARP/路由/邻居/策略）→ 承载/带宽/QoS → 主机/应用/DNS；
3. **分段**：从源到目的逐跳 ping/mtr/traceroute、逐段抓包或镜像——「**在哪一跳开始丢/开始不通**」；
4. **取证**：`display interface`（错包/利用率）、MAC 表/ARP 表/路由表、OSPF/BGP 邻居与 LSDB、ACL 计数、CPU/内存/告警、日志、抓包（tcpdump/Wireshark/设备 port-mirror）；
5. **闭环**：定位根因 → 止损/变更 → 验证恢复 → 复盘与预防（变更评审、监控告警、文档）。

**常见场景要点**：
- **抖动/不稳定**（见 Q78）：分层 + 硬件/光功率/错包 + 环路/MAC 漂移 + 路由 flap + 拥塞/QoS 丢包 + 线路丢包（分段 mtr）+ 非对称路由 + 应用/服务器；抓包看 TCP 重传/乱序。
- **环路**（见 Q79）：广播风暴 + MAC 漂移 + CPU 高 + 端口流量异常；`display mac-address`、日志 TC/MAC 漂移、shutdown 隔离二分；STP/边缘口/BPDU 保护/storm-control。
- **硬件排查**（见 Q80）：光模块/光纤/光功率/RX/TX、双工/速率、错包（CRC/giant/runts）、端口/板卡/电源/风扇/温度、单板复位/主备倒换、BMC/SEL；MTU 属协议层不是硬件，但会伪装成硬件丢包。
- **老旧酒店/园区网络慢**（见 Q81）：测速（有线/无线、忙闲）、带宽/并发/限速/P2P、无线干扰/信道/AP 老旧/覆盖、接入百兆/网线、环路、DNS/应用；对策从「扩容/限速/QoS/AP 升级+5G 频段/有线回传/认证/优化 DNS」。
- **DHCP 中继拿不到地址**（见 6.1）：PC/接入/中继/服务器分段抓包。
- **光口起不来**（见 1.7）：状态→光功率→收发→模块匹配→环回。
- **登录不上/ping 不通**（见 9.5）。
- **OSPF/BGP 邻居起不来**（见 3.6/4.7）。

<a id="s63"></a>
### 12.2 项目与经历表达（STAR + 三个素材卡）

- **结构**：背景（一句）→ 目标/我的职责 → 做了什么（技术细节 2–3 个点）→ 结果（数字/验证）→ 反思/收获。
- **素材 A：OSPF 多区域实验**（EVE-NG，5 台路由器，Area0 + NSSA + 虚链路 + 重分发 + distribute-list/route-map 过滤 + LSA 观察 + 排障）→ 体现协议理解；不足：模拟器，需要如实补充。
- **素材 B：OLT 自动化测试（工作项目）**（华为 MA5800 OLT，Python + AW/SAW 框架，QoS 限速/流量模板/ETH line/LACP 特性脚本，规格边界 512、返回码断言、单板复位/主备倒换检查，提缺陷 General Error，AI 辅助脚本 + 人工把关）→ 体现真实项目 + 测试思维 + 脚本能力。
- **素材 C：毕业设计打卡 APP**（Android/Java + Spring Boot + MySQL + Face AI Lab 人脸识别/GPS/WiFi/蓝牙）→ 体现编程基础、全栈了解；诚实说 AI 辅助、难点在人脸模型集成/前后端联调。
- **原则**：不夸大、不背稿感；被追问细节能展开 2 层（「为什么这样做」「遇到什么坑」「怎么验证」）；不会就说不熟并说出相邻知识。

<a id="s64"></a>
### 12.3 非技术但技术相关的高频问答

- **「为什么选网络/测试」「职业规划」「能接受出差/驻场/轮班吗」「为什么离开上一家」**：简洁正向、不抱怨前雇主；强调成长诉求（接触多厂商设备/学 IE、想做技术深耕/交付/测试）；外包/甲方经历如实。
- **离职原因**：求发展/薪资/想接触更大网络/通勤等客观表达，不贬低；敏感细节一笔带过。
- **「你还有什么问题」**（反问）：团队设备与业务场景？新人培训/导师机制？岗位后续成长路径？这个岗位目前最大的挑战？避免一上来问薪资/加班。
- **英文**：准备 1 分钟自我介绍、1 个 STAR 挑战故事（自动化环境搭建/排障/项目）、常用技术词（protocol, route, switch, packet loss, latency, configuration, troubleshooting, automation, test case, defect, root cause）；语速放慢、句子短、敢开口。
- **简历真实性**：AI 工具改的简历要逐条核查；**每个写在简历上的名词（CAR、WRR、双速三色桶、QoS、LACP、Python、OSPF 实验）都必须能讲 3 层**（是什么/为什么/怎么测或怎么配）；不熟的删掉；被问住坦诚承认并说自己的理解，切勿硬编。
- **NOC/值班情景**（苹果）：先上报、按 SOP 初判止损、记录留痕、交接清楚、不隐瞒不越权；7×24 轮班可接受；合规意识（数据不出境、云上贵州国有性质与 iCloud 中国区运营）。

<a id="s65"></a>
### 12.4 面试前 15 分钟自检清单

- [ ] 能 30 秒画出「PC1 → 网关 → 路由 → PC2」流程，并说出第一个报文是 ARP Request。
- [ ] 能背 OSPF 7 状态顺序 + 每个状态卡住的原因（Init 单通/认证；ExStart MTU/Router-ID）。
- [ ] 能背 LSA 1/2/3/4/5/7 的产生者与作用，NSSA 不过滤 Type3。
- [ ] 能说 BGP 四报文、六状态、IBGP 水平分割与 RR 防环属性、选路原则前 8 条。
- [ ] 能区分 单臂路由/SVI、PBR/路由策略、ACL/route-map、Access/Trunk/Hybrid。
- [ ] 能背 LACP 关键字段 Synchronization、聚合成功条件、两端都 passive 不成功。
- [ ] 能背 DHCP DORA + 中继 giaddr/Option82 + Snooping 信任口。
- [ ] 能说 QoS 组成、PQ vs WRR、trTCM 先 P 后 C（P 够不足红、C 不足黄、都够绿）、80% 限速打 100% 的预期与允差。
- [ ] 能说 RAID 0/1/5/6/10 的容量与容错；Spine-Leaf 为什么适合东西向、VXLAN VNI 24 位/UDP 4789。
- [ ] 能说 Linux 磁盘满/inode/已删未释放的排查、权限 755/644/600、登录不上排查链。
- [ ] 能讲 2 个 STAR 项目（OSPF 实验、OLT 自动化测试）+ 英文挑战故事。
- [ ] 简历逐词自查完成：所有技术名词都能讲；不会的已删或如实定位。

---

<a id="appa"></a>
## 附录 A　考前 15 分钟速览卡（口诀 + 数字）

| 主题 | 必背一句话 |
|---|---|
| 分层 | OSI 7 层/TCP-IP 4 层；OSPF=IP 89、BGP=TCP 179、RIP=UDP 520、DHCP=UDP 67/68、IGMP=IP 2、VRRP=IP 112、LACP=LACPDU/802.3ad |
| 二层 | 源 MAC 入向学、目的 MAC 查表；未知单播同 VLAN 泛洪；交换机不改 IP/MAC；交换机小表老化 300s |
| 三层 | IP 不变、MAC 逐跳重写、TTL 逐跳-1、最长匹配、必须有回程路由、清空缓存首个报文=ARP Request |
| 跨 VLAN | 单臂路由（路由器子接口+trunk）≠ SVI/VLANIF（交换机三层口） |
| VLAN 端口 | Access 收打标发剥标；Trunk 仅 PVID untagged 其余 tag；Hybrid 可自定义 |
| MTU | 1500；DF=1 丢包回 ICMP 需分片；`ping -f -l 1472`；VXLAN +50、GRE +24；OSPF DD 不分片→MTU 不一致卡 ExStart |
| 光模块 | 单模黄 9/125、1310/1550、10km+；多模橙/水蓝/绿 50/125、850nm、300~400m；排查：状态→光功率→收发→匹配→环回 |
| OSI 网络层协议 | IP、ICMP、OSPF、IS-IS、BGP、IGMP、PIM、VRRP、IPsec、GRE（TCP/UDP 属传输层！） |
| 路由协议分类 | 距离矢量（RIP/EIGRP）、链路状态（OSPF/IS-IS）、路径矢量（BGP）；EIGRP=DUAL/私有 |
| OSPF 状态 | Down→Init→2-Way→ExStart→Exchange→Loading→Full；2-Way 选 DR/BDR，ExStart 主从，Loading LSR/LSU/LSAck |
| OSPF 排障 | Init=单通/认证/区域/Hello 参数；2-Way 全卡=DR/组播；ExStart/Exchange=MTU/Router-ID；Loading=丢包/LSDB |
| OSPF LSA | 1 路由器(本区)、2 网络(DR, 广播/NBMA)、3 域间(ABR)、4 ASBR 位置(ABR)、5 外部(ASBR)、7 NSSA 内 |
| 特殊区域 | Stub 拒 4/5；Totally Stub 再拒 3(除默认)；NSSA 允许 Type7；Totally NSSA 再拒 3；7→5 看 P-bit |
| OSPF 掩码 | 反掩码/通配符（0 匹配 255 忽略）；BGP 正常掩码且需路由表精确存在 |
| BGP 报文/状态 | Open/Keepalive/Update/Notification（无 Hello）；Idle→Connect→Active→OpenSent→OpenConfirm→Established |
| IBGP | 水平分割；Loopback+update-source/connect-interface；next-hop-self；RR 防环=Originator-ID+Cluster-ID |
| BGP 选路 | PrefVal/Weight > Local_Pref > 本地始发 > AS_PATH 短 > Origin(IGP<EGP<?) > MED 小 > EBGP>IBGP > IGP cost |
| BGP 等价 | 前序属性一致 + IGP cost 相同 + 开多路径（maximum load-balancing / maximum-paths + multipath-relax）；默认不等价（选一条） |
| BGP 过滤 | ip-prefix + import/export（入向只收 10 条）；route-policy 改属性；as-path-filter/community-filter |
| BGP 调度 | Local_Pref 管自己出向；MED 管邻居入口（仅同邻 AS 比较）；prepend 让对端别选我；Community 打标；PrefVal 本地 |
| 链路聚合 | 两端 mode/速率/双工/VLAN/MTU 一致；LACP LACPDU 看 Synchronization；选中 Selected 否则 Unselected；都 passive 不成功 |
| VRRP 家族 | VRRP 主备 224.0.0.18 虚拟 MAC 0000-5E00-01xx 默认抢占；HSRP Active/Standby 224.0.0.2 默认不抢占；GLBP AVG+4AVF 可负载 |
| STP | 802.1D 配置 BPDU/TCN/TCA/TC（TC 触发 MAC 快速老化）；RSTP P/A 机制、Discarding/Learning/Forwarding；边缘口+BPDU 保护 |
| DHCP | Discover/Offer/Request/ACK；UDP 67/68；中继单播化+giaddr+Option82；Snooping 非信任口丢 Offer/ACK |
| 组播 | IGMP（主机-本地路由，v1/v2/v3，Report/Query/Leave）；PIM-SM：RP、(*,G) RPT → (S,G) SPT、RPF 检查；ping 不能测组播 |
| OLT/PON | OLT 局端 MA5800；ONU/ONT 光猫；PON=GPON 2.5G/1.25G、XGS-PON 10G；T-CONT/DBA/GEM/业务虚端口/VLAN 映射 |
| ACL | 华为基本 2000–2999 仅源 IP、高级 3000–3999；思科标准 1–99、扩展 100–199；华为末尾默认 permit，思科隐含 deny any |
| 策略 | PBR（数据面按策略选路，优先于路由表） ≠ 路由策略 Route-Policy（控制面过滤/改属性） ≠ 静态路由（按目的查表） |
| 安全 | 安全域 Trust/Untrust/DMZ/Local、状态检测会话表、源/目的 NAT、HA/HRP；安全设备：FW/IPS/IDS/WAF/抗 DDoS/堡垒机/日志审计/数据库审计/准入/WAF |
| Spine-Leaf | Leaf 全连 Spine、Leaf 互不连；三层路由 + ECMP；适合东西向；无 STP；VXLAN 24 位 VNI、UDP 4789、EVPN |
| SDN | 控制转发分离；应用/控制/基础设施三层；南向 OpenFlow/NETCONF；SD-Access=LISP+VXLAN+ISE+SGT；SD-WAN 多链路选路+IPsec Overlay |
| MPLS L3VPN | CE/PE/P；VRF、RD、RT（export/import）、MP-BGP VPNv4、内层私网标签+外层公网标签 |
| 虚拟化 | Type1 裸金属 ESXi/KVM；Type2 宿主 Workstation/VirtualBox；vSwitch/vMotion/HA/DRS；网络模式 NAT/桥接/Host-Only |
| RAID | 0=N 无冗余；1=N/2 容 1；5=N-1 容 1；6=N-2 容 2；10=N/2 性能好；RAID≠备份 |
| 数据库 HA | 主从复制/半同步/读写分离/MHA/MGR/Paxos/Patroni+etcd/VIP 漂移 |
| Linux 命令 | df -h / df -i / du -sh / free -h / top / iostat / ss -tlnp / ip a/r / tcpdump / find -size +100M / lsof +L1 |
| 权限 | 755 目录脚本、644 文件、600 密钥、700 .ssh；chmod/chown/umask 022；SUID/SGID/Sticky |
| 登录/网络排障 | ping 通登录不上：sshd 监听→防火墙/安全组→PAM/账号锁定→sshd_config→磁盘满/inode/进程→日志/抓包；ping 不通：ip a/r→网关 ARP→链路/VLAN→tracert→对端→MTU/DNS |
| 测试 | 流程（需求→计划→用例→评审→环境→执行→缺陷→回归→报告）；方法（等价类/边界/场景/判定表/错误推测/状态迁移）；缺陷要素（环境/步骤/预期/实际/日志） |
| QoS | 分类标记（ACL/DSCP/MQC）+ 监管 CAR/整形 GTS + 队列 PQ（严格/饿死，语音）/WRR（加权轮询）/SP+WRR + WRED |
| 三色桶 | srTCM 单速两桶（C/E）；trTCM 双速两桶（C/P），先 P 后 C：P 不够红、C 不够黄、都够绿 |
| 限速断言 | 限速 80% 打 100%：转发≈80%±允差、丢包≈20%；看测试仪转发/丢包/时延/抖动，看设备统计；有 CBS 突发需稳定期采样 |
| 项目话术 | STAR；OSPF 实验 + OLT 自动化测试（AW/SAW、512/513 General Error 缺陷）+ 打卡 APP；简历每个词都要能讲 |

---

<a id="appb"></a>
## 附录 B　华为 VRP / 思科 IOS 命令速查对照

| 功能 | 华为 VRP | 思科 IOS |
|---|---|---|
| 接口 IP | `interface Gi0/0/0` → `ip address 10.0.0.1 255.255.255.252` | `interface Gi0/0` → `ip address 10.0.0.1 255.255.255.252` |
| 查看接口 | `display ip interface brief`、`display interface Gi0/0/0` | `show ip interface brief`、`show interfaces Gi0/0` |
| VLAN | `vlan 10`、`port link-type access/trunk`、`port default vlan 10`、`port trunk allow-pass vlan 10 20` | `vlan 10`、`switchport mode access/trunk`、`switchport access vlan 10`、`switchport trunk allowed vlan 10,20` |
| SVI | `interface Vlanif10` → `ip address ...` | `interface Vlan10` → `ip address ...` |
| 三层口 | `interface Gi0/0/1` → `undo portswitch` → `ip address` | `interface Gi0/0` → `no switchport` → `ip address` |
| 静态/默认路由 | `ip route-static 0.0.0.0 0.0.0.0 1.1.1.1` | `ip route 0.0.0.0 0.0.0.0 1.1.1.1` |
| 路由表 | `display ip routing-table [protocol ospf]` | `show ip route [ospf]` |
| OSPF | `ospf 1 router-id 1.1.1.1` → `area 0` → `network 10.0.0.0 0.0.0.255` | `router ospf 1` → `router-id 1.1.1.1` → `network 10.0.0.0 0.0.0.255 area 0` |
| OSPF 查看 | `display ospf peer brief/verbose`、`display ospf interface`、`display ospf lsdb`、`display ospf error` | `show ip ospf neighbor`、`show ip ospf interface`、`show ip ospf database` |
| OSPF 特殊区域 | `area 1` → `stub` / `stub no-summary` / `nssa` / `nssa no-summary` | `area 1 stub [no-summary]` / `area 1 nssa [no-summary]` |
| BGP | `bgp 65001` → `peer 10.0.0.2 as-number 65002` → `network 10.1.1.0 24` | `router bgp 65001` → `neighbor 10.0.0.2 remote-as 65002` → `network 10.1.1.0 mask 255.255.255.0` |
| IBGP Loopback | `peer 2.2.2.2 connect-interface LoopBack0` | `neighbor 2.2.2.2 update-source LoopBack0` |
| next-hop-self | `peer x next-hop-self` | `neighbor x next-hop-self` |
| 路由过滤 | `ip ip-prefix P index 10 permit 10.1.0.0 24`、`peer x ip-prefix P import` | `ip prefix-list P permit 10.1.0.0/24`、`neighbor x prefix-list P in` |
| 路由策略 | `route-policy RP permit node 10` → `if-match ip-prefix P` → `apply local-preference 200` | `route-map RP permit 10` → `match ip address prefix-list P` → `set local-preference 200` |
| 链路聚合 | `interface Eth-Trunk 1` → `mode lacp-static` → 成员 `eth-trunk 1` | `interface range Gi0/1-2` → `channel-group 1 mode active` → `interface Port-channel 1` |
| VRRP | `vrrp vrid 1 virtual-ip 192.168.1.254`、`vrrp vrid 1 priority 120` | `vrrp 1 ip 192.168.1.254`、`vrrp 1 priority 120` |
| HSRP/GLBP | 不支持（华为私有替代为 VRRP） | `standby 1 ip / priority / preempt`、`glbp 1 ip / priority` |
| STP | `stp mode rstp/mstp`、`stp edged-port enable`、`stp root primary` | `spanning-tree mode rapid-pvst/mst`、`spanning-tree portfast`、`spanning-tree vlan 1 root primary` |
| DHCP 服务器/中继 | `dhcp enable`、`ip pool P` → `network 192.168.1.0 mask 24` → `gateway-list ...`；接口 `dhcp select global/relay`、`dhcp relay server-ip x` | `ip dhcp pool P` → `network ...` → `default-router ...`；接口 `ip helper-address x` |
| ACL | `acl 3000` → `rule 5 permit ip source 10.0.0.0 0.0.0.255 destination 10.1.1.1 0`；接口 `traffic-filter inbound acl 3000` | `access-list 100 permit ip 10.0.0.0 0.0.0.255 host 10.1.1.1`；接口 `ip access-group 100 in` |
| NAT（出向） | `acl 2000 rule permit source 192.168.1.0 0.0.0.255` → 出接口 `nat outbound 2000` | 接口 `ip nat inside/outside`、`ip nat inside source list 1 interface Gi0/1 overload` |
| 认证登录 | `aaa` → `local-user admin privilege level 15 password irreversible-cipher xxx`；`user-interface vty 0 4` → `authentication-mode aaa`、`protocol inbound ssh`；`stelnet server enable` | `username admin privilege 15 secret xxx`；`line vty 0 4` → `login local`、`transport input ssh`；`aaa new-model` + RADIUS |
| 保存配置 | `save` | `write memory` / `copy run start` |
| 查看配置 | `display current-configuration` / `display saved-configuration` | `show running-config` / `show startup-config` |
| 日志/告警 | `display logbuffer`、`display alarm active`、`display device` | `show logging`、`show facility-alarm status`、`show module` |
| 抓包/镜像 | `port-mirroring` / `mirror to observe-port` | `monitor session 1 source/destination` |
| 光模块 | `display transceiver verbose`、`display transceiver diagnosis interface X` | `show interfaces transceiver` / `show interfaces X transceiver detail` |
| 会话/连接 | `display tcp status`、`display nat session all` | `show tcp brief`、`show ip nat translations` |
| 清计数 | `reset counters interface` | `clear counters` |

---

<a id="appc"></a>
## 附录 C　临考自检表（打勾用）

**技术自检（能闭眼讲清才算过）**
- [ ] OSI/TCP-IP 各层与协议归属（尤其 OSPF/BGP/DHCP 各在哪层）
- [ ] 私网地址/特殊地址/掩码与反掩码
- [ ] 二层转发 5 步 + MAC 表字段 + 未知单播处理
- [ ] 三层转发 7 步（清空 ARP 的第一个报文、回程路由、MAC/TTL 变化）
- [ ] 单臂路由 vs SVI 区别与配置
- [ ] Access/Trunk/Hybrid + 802.1Q + QinQ
- [ ] MTU/分片/PMTUD 与 VXLAN/GRE 开销
- [ ] 光模块/单模多模/光功率排查
- [ ] IPv4 vs IPv6（NDP/SLAAC/无广播）
- [ ] 路由协议三大类对比 + EIGRP/IS-IS/OSPF/BGP 选型
- [ ] OSPF 配置模板 + 7 状态 + 5 类报文 + 排障矩阵
- [ ] LSA 1/2/3/4/5/6/7 + Type2 条件 + Type4 作用
- [ ] Stub/Totally Stub/NSSA/Totally NSSA + 7→5
- [ ] OSPF 多区域实验（虚链路、重分发、过滤）话术
- [ ] BGP 四报文/六状态/配置模板/邻居表字段
- [ ] EBGP/IBGP 六点差异 + RR/联盟/防环属性
- [ ] 选路 9 条 + 等价路由条件 + 只放行 10 条过滤
- [ ] Local_Pref/MED/prepend/Community/PBR 场景
- [ ] 链路聚合配置 + LACP 字段/Selected/一致条件 + 测试点
- [ ] VRRP/HSRP/GLBP 对比 + 配置 + track
- [ ] STP/RSTP BPDU 类型 + TC + 环路现象与排查
- [ ] 堆叠/M-LAG 目的与风险
- [ ] DHCP DORA + 中继/giaddr/Option82 + Snooping + 拿不到地址排查
- [ ] 3A/RADIUS/TACACS+/SSH 配置框架
- [ ] PoE 标准与功率
- [ ] IGMP v1/v2/v3 + PIM-DM/SM + (*,G)/(S,G)/RPF + 组播测试方法
- [ ] OLT/ONU/PON/GPON + 业务概念
- [ ] ACL 编号/规则/放置 + route-map 区别 + PBR/路由策略/静态
- [ ] 防火墙安全域/策略/会话/NAT/HA + 安全设备清单 + 等保
- [ ] 服务器安全检测完整步骤
- [ ] Spine-Leaf + 东西/南北 + 传统三层对比
- [ ] VXLAN/EVPN/SDN/SD-Access/SD-WAN + MPLS L3VPN
- [ ] 虚拟化 Type1/2 + vMotion/HA/DRS + 网络模式
- [ ] RAID 数字 + 热备/重建/RAID≠备份
- [ ] 数据库高可用方案（MHA/MGR/Patroni）
- [ ] CDN/IDC 选址 + 欧洲架构 + 全球监控指标
- [ ] Linux 命令地图 + 权限 + 磁盘满/inode/已删未释放
- [ ] Linux 硬件查看 + 网络配置（nmcli/netplan）
- [ ] ping 通登录不上 / ping 不通 两条排障链
- [ ] Python 网络库 + AW/SAW + AI 脚本把关注点 + AI 对网工影响
- [ ] 测试流程/缺陷要素/用例设计方法
- [ ] QoS 组成 + PQ/WRR/SP+WRR + WRED + CAR/GTS
- [ ] srTCM/trTCM 判定 + 80% 限速打 100% 的预期与断言
- [ ] 缺陷故事（512/513 General Error）+ 难例（环境/ONT/残留）
- [ ] 抖动/环路/硬件/酒店网络排障框架
- [ ] 2 个 STAR 项目 + 英文挑战故事 + 反问问题

**表达与材料**
- [ ] 简历逐词自查，所有技术词都能讲「是什么/为什么/我做过什么」
- [ ] 准备 2–3 个反问问题
- [ ] 准备 1 分钟自我介绍与 1 分钟英文自我介绍
- [ ] 了解目标公司业务与岗位方向（外包客户/厂商/云厂/测试团队）
- [ ] 心态：不会的坦诚说「这块我理解不深，我的理解是……」，把相邻知识讲出来

> **祝面试顺利。** 记住：面试官考核的不是背了多少，而是**是否真的理解 + 能否迁移到现场**；诚实 + 结构化表达 + 一个讲得透的项目，比堆概念更有说服力。