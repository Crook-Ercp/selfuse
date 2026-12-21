# 网络工程师面试题汇总（含参考答案）

> **整理日期**：2026-12-20
> **素材来源**：`D:\面试` 下全部面试录音转写（含笔试记录），共 20 场面试/沟通 + 2 场行业前辈交流（仅取其中技术考点）
> **整理原则**：
> 1. 只保留**技术类提问**（协议原理、设备配置、排障、测试方法、Linux/Python、数据中心等）；自我介绍、家庭情况、薪资、离职原因、职业规划等个人信息类问题一律不收录。
> 2. 同一道题在多场面试中重复出现时**合并为一条**，在「出现场次」中列出所有来源，方便判断高频程度。
> 3. 每题给出**参考答案**（可直接背诵），部分题目附「易错点/原面试表现」，是本人实面中踩过的坑。

---

- [面试场次总览](#overview)
- [第一组　网络基础与转发原理](#g1)
  - [Q1. OSI 七层模型与 TCP/IP 模型分别是哪几层？各层作用与典型协议？](#q1)
  - [Q2. 哪些 IP 地址不能作为公网地址？（私有地址与特殊地址）](#q2)
  - [Q3. 二层转发原理是什么？MAC 地址表里有哪些信息？MAC 在入接口还是出接口学习？](#q3)
  - [Q4. 收到帧后，目的 MAC 查表命中 / 未命中分别如何处理？与 ARP 是什么关系？](#q4)
  - [Q5. PC1 访问另一网段的 PC2，完整的三层转发流程是什么？（清空 ARP/MAC 后的第一个报文）](#q5)
  - [Q6. 三层交换机做二层转发与三层转发的判断依据是什么？](#q6)
  - [Q7. 跨 VLAN 通信怎么实现？单臂路由与 SVI（VLANIF）有什么区别？](#q7)
  - [Q8. 交换机端口分哪几种类型？各自对 VLAN 标签如何处理？](#q8)
  - [Q9. 一台新交换机/路由器开局，一般要做哪些配置？](#q9)
  - [Q10. MTU 是什么？MTU 不一致会导致什么问题？如何排查？](#q10)
  - [Q11. 交换机两个光口接口起不来，如何排查？单模/多模光纤怎么区分？](#q11)
  - [Q12. IPv4 与 IPv6 有什么区别？](#q12)
- [第二组　路由协议总论与静态路由](#g2)
  - [Q13. 路由协议怎么分类？常见的路由协议有哪些、区别是什么？](#q13)
  - [Q14. EIGRP、OSPF、BGP、组播分别是什么？哪个「好用」，区别在哪？](#q14)
  - [Q15. 三台路由器互联（或三台三层交换机串联），如何配置才能把网络打通？](#q15)
  - [Q16. 已经有了 OSPF，为什么还需要 BGP？两者有什么区别？](#q16)
- [第三组　OSPF](#g3)
  - [Q17. 介绍一下 OSPF：基本原理、区域划分、工作过程？](#q17)
  - [Q18. 两台设备配 OSPF 的最简配置？如何查看结果？OSPF 与 BGP 宣告网络时掩码写法有什么区别？](#q18)
  - [Q19. OSPF 邻居状态机有哪 7 个状态？每个状态完成什么工作？](#q19)
  - [Q20. 两台设备 OSPF 邻居起不来，如何按状态排查？](#q20)
  - [Q21. OSPF 有哪些 LSA 类型？各类作用是什么？（1/2/3/4/5/7 类）](#q21)
  - [Q22. Type 4 LSA 的作用？什么场景下 Type 2（Network LSA）用不上？](#q22)
  - [Q23. Stub / Totally Stub / NSSA / Totally NSSA 有什么区别？Type 7 与 Type 5 有何不同？](#q23)
  - [Q24. 讲讲你做过的最成功的 OSPF 多区域实验（拓扑、虚链路、重分发、过滤）？](#q24)
- [第四组　BGP](#g4)
  - [Q25. BGP 邻居建立要交互哪些报文？过程如何（状态机）？](#q25)
  - [Q26. BGP 的简单配置怎么做？（华为 VRP / Cisco）](#q26)
  - [Q27. BGP 邻居表（show neighbor）里会显示哪些信息？常用验证命令有哪些？](#q27)
  - [Q28. EBGP 与 IBGP 有什么区别？为什么需要路由反射器（RR）和联盟？](#q28)
  - [Q29. 有 100 多条 BGP 路由，只想放行其中 10 条，怎么过滤？](#q29)
  - [Q30. BGP 选路原则有哪些？AS100 从 AS200 和 AS300 各收到一条 8.8.8.0/24，能否形成等价路由？如何让它等价？](#q30)
  - [Q31. AS100 有两个出口（AS200、AS300），内网访问 8.8.8.0/24 如何控制流量走 AS200 出口？](#q31)
- [第五组　交换机、二层特性与高可用](#g5)
  - [Q32. 链路聚合怎么配置？（华为 Eth-Trunk / Cisco Port-Channel / H3C Bridge-Aggregation）](#q32)
  - [Q33. LACP 是什么？如何交互（LACPDU 字段）？两端配置不一致时通过什么体现？](#q33)
  - [Q34. VRRP、HSRP、GLBP 三个第一跳冗余协议有什么区别？如何配置？](#q34)
  - [Q35. STP 中 BPDU 有哪几类？了解 TC 报文（拓扑变化）吗？](#q35)
  - [Q36. 交换机堆叠是什么？目的是什么？有什么风险？](#q36)
- [第六组　接入网与应用协议（DHCP / 认证 / 组播 / OLT）](#g6)
  - [Q37. DHCP 有几个报文？完整交互流程是什么？](#q37)
  - [Q38. DHCP 中继（Relay）与普通 DHCP 有什么区别？中继场景下终端获取不到地址如何排查？](#q38)
  - [Q39. 要用认证方式登录交换机/路由器（RADIUS/AAA/SSH）怎么配置？3A 是什么？](#q39)
  - [Q40. PoE 了解吗？接入认证（802.1X）接触过吗？](#q40)
  - [Q41. IGMP 的作用是什么？有哪些版本？工作过程如何？](#q41)
  - [Q42. 组播实验怎么搭建拓扑、怎么模拟？PIM-DM 和 PIM-SM 有什么区别？](#q42)
  - [Q43. 从主机点播一个组播节目开始，IGMP、PIM 和组播转发表项是如何配合下发流量的？](#q43)
  - [Q44. 组播测试时如何模拟主机加入组播并发送组播流量？为什么用 ping 不行？](#q44)
  - [Q45. OLT / ONU / PON 是什么？接入设备了解多少？](#q45)
- [第七组　网络安全与策略控制](#g7)
  - [Q46. ACL 有哪些类型？编号范围是多少？只限制源 IP 用哪种？](#q46)
  - [Q47. ACL 和 route-map（route-policy）的区别及各自应用场景？](#q47)
  - [Q48. 静态路由、策略路由（PBR）、路由策略（Route-Policy）三者有什么区别？优先级和适用场景？](#q48)
  - [Q49. 网络安全这块了解多少？防火墙掌握到什么程度？](#q49)
  - [Q50. 机房网络规划：要采购哪些设备、怎么连接？安全方面采购哪些设备？](#q50)
  - [Q51. 客户给你一台服务器，如何帮他做一次安全检测（安全检查/加固）？](#q51)
- [第八组　数据中心、云、虚拟化与广域网架构](#g8)
  - [Q52. 讲一下 Spine-Leaf（叶脊）网络架构？](#q52)
  - [Q53. Spine-Leaf 更适合东西向还是南北向流量？它与传统三层架构的区别？](#q53)
  - [Q54. 虚拟化了解多少？一型虚拟化与二型虚拟化有什么区别？你有没有部署过？](#q54)
  - [Q55. 存储了解多少？RAID 0/1/4/5/6/10 分别是什么，有什么区别？](#q55)
  - [Q56. 数据库了解哪些？关系型数据库如何实现高可用？](#q56)
  - [Q57. 了解 SDN / SD-Access / SD-WAN / VXLAN 吗？讲讲各自原理和组成。](#q57)
  - [Q58. 部署一个 MPLS L3VPN 组网要怎么做？涉及哪些技术？](#q58)
  - [Q59. 新进入一个国家（如泰国）做 IDC 机房建设选点，你会从哪些维度考虑？](#q59)
  - [Q60. 欧洲国家分散、跨国网络不稳定，如何设计一个稳定可靠的欧洲机房架构？你了解欧洲运营商/Vodafone 吗？](#q60)
  - [Q61. 全球多机房、用户分散的架构下，日常运营与网络监控体系如何设计？关注哪些监控指标？](#q61)
  - [Q62. 用过 AWS 或国内云服务吗？云上网络与传统网络有何不同？](#q62)
- [第九组　Linux、Python 与自动化](#g9)
  - [Q63. 你的 Linux 掌握到什么程度？常用命令有哪些？权限怎么改？](#q63)
  - [Q64. df / free 是干什么的？如何查看每个文件夹占用磁盘大小、找出大文件并用 shell 脚本清理？](#q64)
  - [Q65. 你对 Linux 服务器的硬件了解吗？服务器由哪些硬件组成、如何查看？](#q65)
  - [Q66. 用户无法登录服务器怎么排查？如果连 ping 都不通呢？Linux 怎么配置网络？](#q66)
  - [Q67. 你的 Python 能力如何？用 Python 在网络工程/测试中能做什么？](#q67)
  - [Q68. 自动化测试框架 AW / SAW 是什么关系？你如何开发一条脚本？](#q68)
  - [Q69. 现在有 AI 辅助写脚本，为什么还要人工把关？如何核对 AI 生成的脚本？AI 对网络工程师的影响？](#q69)
- [第十组　网络测试专项（QoS / 用例设计 / 缺陷）](#g10)
  - [Q70. 你了解测试的基本流程吗？网络测试岗位具体做什么？](#q70)
  - [Q71. 功能测试用例怎么设计？请讲一个完整的用例执行过程（下发配置或流量、验证、恢复）。](#q71)
  - [Q72. QoS 是什么？包含哪些功能？PQ 与 WRR 有何区别，如何部署？](#q72)
  - [Q73. 什么是 CAR / 双速三色桶（trTCM）？如何判定报文颜色？](#q73)
  - [Q74. 讲讲你做的 QoS 限速自动化项目：脚本怎么下发、怎么判断用例通过、有没有打流验证？](#q74)
  - [Q75. 从测试角度，LACP 链路聚合要测哪些东西？](#q75)
  - [Q76. 你工作中发现过什么缺陷（问题）？QoS 模板达到规格上限返回 General Error 怎么回事？](#q76)
  - [Q77. 你一天能开发多少脚本？效率受什么影响？自动化测试如何保证覆盖率？](#q77)
- [第十一组　故障排查与场景设计](#g11)
  - [Q78. 某机房反馈网络抖动、不稳定，你的排查思路是什么？](#q78)
  - [Q79. 环路你会怎么排查？环路一般有什么现象？](#q79)
  - [Q80. 硬件问题你会从哪些方面排查？为什么想到排查 MTU？](#q80)
  - [Q81. 老旧酒店网络很慢，如何判断问题并解决？](#q81)
  - [Q82. 你如何理解苹果 NOC 岗位职责？macOS 与 Linux 什么关系？交接班前 5 分钟发现异常、值班时你会怎么做？](#q82)
  - [Q83. 讲一个你做过的最复杂/最成功的项目或实验（STAR 完整表达）？](#q83)
  - [Q84. 你的毕业设计是什么？技术栈、实现的功能、表结构、最复杂的查询、技术难点？](#q84)
  - [Q85. 你研究过的开源项目是什么？讲讲技术细节（Face AI Lab）？](#q85)
  - [Q86. 用英文介绍一下你工作中遇到的最大挑战 / 解决过程 / 复盘（STAR）？](#q86)
  - [Q87. 你只在模拟器做过实验、没碰过真机，怎么回答？你了解新华三产品线吗？](#q87)
  - [Q88. 简历上写了 CAR、WRR、双速三色桶（或其它不熟的技术）被追问怎么办？](#q88)
  - [Q89. 面试官问「你还有什么问题」/岗位要求类问题怎么答？](#q89)
- [附：答案中的高频易错点清单（考前 10 分钟过一遍）](#appendix)

---

<a id="overview"></a>
## 面试场次总览

| # | 公司 / 轮次 | 岗位方向 | 技术题特征 |
|---|---|---|---|
| 1 | 上海耐尔 · 一面 | 网络运维外包（思科/华为/飞塔，BGP 专线） | OSPF/BGP 配置与状态机、链路聚合、VRRP、认证登录 |
| 2 | 云上艾铂 · 笔试+一面 | IT/网络运维（应届） | 笔试 Linux/网络/操作题；BGP 过滤、安全检测、排障 |
| 3 | 南京瑞海 · 一面 | 网络工程师（IDC/集成） | OSPF、BGP、SDN、Linux 命令、RAID、虚拟化、数据库 |
| 4 | 南京瑞海 · 二面 | 网络工程师（IDC/集成） | Spine-Leaf、堆叠、DHCP、ACL、虚拟化、项目细节 |
| 5 | 杭州微群 · HR 初筛 | 全球供应链网络 / 智能路由 VPN | 仅确认编程语言与全球网络经验（技术含量低） |
| 6 | 温兄昆川 · HR 初面 | 生产网/公控网络工程师 | 无技术提问（HR 仅介绍岗位方向） |
| 7 | 深圳 CA · 技术面 | 机房网络运维 + 网络安全 | 技术面宽而浅：组网规划、安全设备、Python、Linux |
| 8 | 软通动力 · 一面 | 华为接入设备测试（OLT） | 二层/三层转发、DHCP、组播、ACL/route-map、Python |
| 9 | 软通动力 · 二面 | 网络设备测试 | 二层/三层转发、DHCP、毕业设计、Linux、接入设备 |
| 10 | 软通动力 · 三面 | 网络测试 | OSI 七层、网络层协议、OSPF 实验项目、测试流程 |
| 11 | 华三售后外包 · 技术面 | 售后网络工程师（400 热线） | 二三层转发、DHCP、接口类型、OSPF、策略路由 |
| 12 | 华迅 · 网络工程师一面 | 网络交付工程师 | OSPF 邻居排障、组播应用场景 |
| 13 | 白山云 · 网络工程师一面 | 网络工程师（CDN/海外 IDC） | 排障思路（抖动/环路/MTU/硬件）、IDC 选址、CDN、监控 |
| 14 | 苹果 · NOC 二面 | iCloud NOC（云上贵州） | NOC 职责、macOS/Linux、英文项目讲述、值班交接 |
| 15 | 北京华三 · 网络工程师一面 | 二线远程技术支持（海外） | 静态路由组网、ARP/MAC 流程、STP BPDU、BGP 选路/等价、DHCP 中继排障 |
| 16 | 北京华三 · 网络工程师二面 | 技术支持 | 以经历稳定性沟通为主，技术题少（OLT、H3C 产品线） |
| 17 | 华三 · 测试岗一面 | 网络设备测试（交换机） | QoS、PQ/WRR、双速三色桶、LACP 原理、OSPF LSA、自动化框架 |
| 18 | 华三 · 测试岗二面 | 网络设备测试 | MPLS L3VPN、路由协议、LACP、AW/SAW、AI 写脚本、缺陷案例 |
| 19 | 白山云 · 网络工程师二面 | 网络工程师（海外方向） | 路由协议实验经历、协议对比、开源项目 |
| 20 | 亚马逊（基云数据）· 一面 | HR 电话初筛（技术背景核实） | OLT/ONU 概念、数据中心运维技术栈、云服务经验、AI 工具、英语 |
| — | 2026-12-12 前辈交流（19:48） | 海外网工经验分享（非面试） | 日本/外资技术面常考：IPv6、单模/多模、OSPF MTU、Linux 配网 |
| — | 2026-12-12 前辈交流（21:44） | 海外网工经验分享（非面试） | 金融低延迟网络、学历与求职认知（仅取技术相关） |

> **高频考点 Top 榜**：OSPF 邻居状态机与排障（6 场）｜ 二层/三层转发流程（5 场）｜ DHCP 流程与中继（5 场）｜ 链路聚合/LACP（5 场）｜ BGP 选路与 IBGP/EBGP（4 场）｜ ACL 与路由策略（4 场）｜ Linux 基础与排障（5 场）｜ 项目/实验描述（8 场）。

---

<a id="g1"></a>
## 第一组　网络基础与转发原理

<a id="q1"></a>
### Q1. OSI 七层模型与 TCP/IP 模型分别是哪几层？各层作用与典型协议？
**出现场次**：软通动力三面 Q2、Q3

**参考答案**：
- **OSI 七层（自下而上）**：物理层 → 数据链路层 → 网络层 → 传输层 → 会话层 → 表示层 → 应用层。
  1. 物理层：比特流传输，规定电气/机械/功能特性（介质、编码、接口）。
  2. 数据链路层：成帧、MAC 寻址、差错检测、介质访问控制（以太网、PPP、HDLC、VLAN/802.1Q、STP）。
  3. 网络层：逻辑寻址与路由转发（IP、ICMP、OSPF、IS-IS、BGP、IPsec、IGMP、PIM）。
  4. 传输层：端到端通信、端口复用、可靠/不可靠传输（TCP、UDP）。
  5. 会话层：建立/管理/终止会话、同步点。
  6. 表示层：数据格式转换、加密/解密、压缩（ASCII、JPEG、SSL 加密在此层分段）。
  7. 应用层：为用户提供网络服务（HTTP、DNS、FTP、SMTP、Telnet、SSH）。
- **TCP/IP 四层**：网络接口层（物理+链路）→ 网际层（IP）→ 传输层（TCP/UDP）→ 应用层（会话+表示+应用）。
- **教学用五层**：物理层、数据链路层、网络层、传输层、应用层。
- **易错点**：网络层核心协议是 IP/ICMP/路由协议；**TCP/UDP 属于传输层**，OSPF 直接封装在 IP（协议号 89）、BGP 封装在 TCP（179）、RIP 封装在 UDP（520）。

<a id="q2"></a>
### Q2. 哪些 IP 地址不能作为公网地址？（私有地址与特殊地址）
**出现场次**：云上艾铂笔试 Q2

**参考答案**：
- **RFC1918 私有地址**（仅内网可用，公网不可路由）：
  - `10.0.0.0/8`（10.0.0.0 – 10.255.255.255）
  - `172.16.0.0/12`（**172.16.0.0 – 172.31.255.255**，不是 172.x 全是私网）
  - `192.168.0.0/16`
- **其他特殊地址**：`127.0.0.0/8` 环回；`169.254.0.0/16` 链路本地（DHCP 失败自动分配）；`0.0.0.0/8` 本网络；`224.0.0.0/4` 组播；`240.0.0.0/4` 保留（含 255.255.255.255 受限广播）；`100.64.0.0/10` 运营商级 NAT（CGNAT）共享地址。
- **本题陷阱**：`172.0.1.x` 是**公网**地址（172.0 < 172.16）；`192.168.1.1` 是私有地址，不能作公网地址。

<a id="q3"></a>
### Q3. 二层转发原理是什么？MAC 地址表里有哪些信息？MAC 在入接口还是出接口学习？
**出现场次**：软通动力一面 Q3–Q5｜软通动力二面 Q2｜华三售后外包 Q2、Q4

**参考答案**：
- **二层（同一 VLAN 内）转发三步**：
  1. **源 MAC 学习**：帧进入交换机，把「源 MAC + VLAN + 入接口」写入 MAC 地址表（从**入接口**学习）；若该 MAC 原本在别的接口则刷新（MAC 漂移）。
  2. **查表**：以「目的 MAC + VLAN」查 MAC 表。
  3. **转发**：命中 → 从对应出接口转发（若出接口=入接口则丢弃）；未命中（未知单播）/广播/组播 → 在同一 VLAN 内泛洪（除入接口外）。
  4. 转发时交换机**不修改 IP 与 MAC**，只在干道链路上加/剥 802.1Q VLAN 标签、重算 FCS。
- **MAC 表包含**：MAC 地址、VLAN ID、出接口、表项类型（动态/静态/黑洞）、老化时间（默认 300 s 左右）、学习状态。
- **易错点**：MAC 表里**没有 IP**；交换机不做 ARP（ARP 是主机/三层接口的行为）；表项默认动态老化 300 s。

<a id="q4"></a>
### Q4. 收到帧后，目的 MAC 查表命中 / 未命中分别如何处理？与 ARP 是什么关系？
**出现场次**：软通动力一面 Q6｜北京华三一面 Q3

**参考答案**：
- **命中**：目的 MAC 是单播且表项存在 → 单播转发到出接口。
- **未命中（未知单播）**：在同一 VLAN 内**泛洪**（除入接口）；不是发 ARP。
- **广播帧**（FFFF.FFFF.FFFF）/ **组播帧**（01-00-5E 开头等）：同 VLAN 内泛洪（组播可配合 IGMP Snooping 按成员口转发）。
- **ARP 的位置**：主机要发包但不知道目的 IP 对应 MAC 时，自己先发 ARP 广播请求 → 收应答建立 ARP 表 → 再做二层封装。交换机只是透明转发 ARP 广播，**不会把「查不到 MAC」转成 ARP**。
- **原面试表现**：曾答成「未命中用 ARP 广播」，属于把主机行为与交换机行为混淆，必背纠正。

<a id="q5"></a>
### Q5. PC1 访问另一网段的 PC2，完整的三层转发流程是什么？（清空 ARP/MAC 后的第一个报文）
**出现场次**：软通动力一面 Q13｜软通动力二面 Q3｜华三售后外包 Q2｜北京华三一面 Q3

**参考答案**：
1. **主机判断**：PC1 用「本机 IP + 掩码」判断 PC2 与自己**不同网段** → 需交给网关。
2. **ARP 网关**：若 ARP 缓存无网关 MAC → 先发 **ARP Request（广播）**「谁是网关 IP」→ 网关回 **ARP Reply**。
3. **封装与上送**：源 IP=PC1、目的 IP=PC2、源 MAC=PC1、目的 MAC=网关 MAC → 交换机查 MAC 表二层转发给网关（SVI/VLANIF 接口）。
4. **三层查表**：网关解封装，查**路由表做最长匹配**（直连/静态/动态）→ TTL 减 1、重算校验和 → 确定出接口与下一跳。
5. **重封装**：源 MAC 改写为出接口 MAC，目的 MAC 改为下一跳 MAC（若直连 PC2，则发送前先对 PC2 的 IP 做 ARP）；IP 地址全程不变（无 NAT 时）。
6. **逐跳重复**：中间每台三层设备都做「查路由 → TTL-1 → 重写二层头」。
7. **回程**：PC2 回包同样要查网关/回程路由；若只有去程路由没有回程路由，ping 不通（常见坑）。
- **记忆**：**IP 端到端不变、MAC 逐跳重写、TTL 逐跳减 1、交换机只动 VLAN 标签**。

<a id="q6"></a>
### Q6. 三层交换机做二层转发与三层转发的判断依据是什么？
**出现场次**：北京华三一面 Q4

**参考答案**：
- 关键看**目的 MAC 是谁**：
  - 目的 MAC 是**同一 VLAN 内的主机 MAC**（且不在设备自身接口上）→ **二层转发**（查 MAC 表）。
  - 目的 MAC 是**本设备三层接口（VLANIF/SVI/路由口）的 MAC** → 帧被**上送三层引擎**，查 FIB/路由表，属于**三层转发**；转发时把源 MAC 改为出接口 MAC，目的 MAC 改为下一跳 MAC。
- 实现上靠**硬件转发表**：交换机维护 MAC 表 + 主机路由（/32 的 FIB 表项，指向对应 VLANIF）；三层接口的 MAC 即 VLANIF 的虚拟 MAC（华为默认从设备 MAC 池分配，可用 `display interface Vlanif` 查看）。
- **易错点**：不是看「有没有配 IP」，而是看**帧的目的 MAC 是否是本设备三层接口 MAC**；三层交换机跨 VLAN 转发必经 CPU 首包/硬件 FIB 查表。

<a id="q7"></a>
### Q7. 跨 VLAN 通信怎么实现？单臂路由与 SVI（VLANIF）有什么区别？
**出现场次**：华三售后外包 Q2｜华三测试二面 Q20

**参考答案**：
- **单臂路由**：路由器只有一个物理口连交换机 trunk，在物理口上建**子接口**，每个子接口 `dot1Q termination vid X`（Cisco：`encapsulation dot1Q X`）+ IP（作为该 VLAN 网关）+ 开启 ARP 广播（华为 `arp broadcast enable`）。交换机侧该口配 trunk 放行多个 VLAN。
- **三层交换（SVI/VLANIF）**：在交换机上为每个 VLAN 建三层逻辑接口并配 IP 作为网关（华为 `interface Vlanif 10` / `ip address`；Cisco `interface vlan 10`），主机网关指向各 VLANIF，VLAN 间由交换机内部直连路由互通。
- **对比**：
  | 维度 | 单臂路由 | SVI/三层交换 |
  |---|---|---|
  | 网关位置 | 外部路由器 | 交换机自身 |
  | 性能 | 单链路承载所有 VLAN，易成瓶颈 | 硬件线速转发 |
  | 典型场景 | 小网络、节省设备、传统教学 | 园区网/数据中心主流 |
- **易错点**：SVI 不是单臂路由，两者是并列的两种跨 VLAN 方案；华为三层口也可用 `undo portswitch` 将物理口变路由口。

<a id="q8"></a>
### Q8. 交换机端口分哪几种类型？各自对 VLAN 标签如何处理？
**出现场次**：华三售后外包 Q4｜南京瑞海一面 Q6（延伸）

**参考答案**：
- **Access**：只属于 1 个 VLAN；收无标签帧打上 PVID 的 tag，发出时剥离 tag，接终端/服务器。
- **Trunk**：承载多个 VLAN；只有 PVID（默认 VLAN 1）的帧发出时 untagged，其余 VLAN 带 tag；华为需 `port trunk allow-pass vlan ...`（或 allow-pass vlan all），Cisco 需 `switchport trunk allowed vlan`。用于交换机互联。
- **Hybrid（华为/华三特有）**：可灵活指定每个 VLAN 发出时带 tag 或剥离 tag（`port hybrid tagged/untagged vlan X`），可同时承载多个 untagged VLAN（如 PC 与语音/管理 VLAN 混合场景）。
- **QinQ**：在运营商侧给用户私网 VLAN 再套一层公网 VLAN tag（802.1ad），用于二层 VPN 扩展。
- **注意**：接口只能有一种 link-type；Trunk 的 PVID 不等于允许列表；缺省 PVID=1 且 VLAN 1 不能删。

<a id="q9"></a>
### Q9. 一台新交换机/路由器开局，一般要做哪些配置？
**出现场次**：南京瑞海一面 Q6｜华三售后外包 Q4（延伸）

**参考答案**：
1. **基础管理**：主机名、管理 IP（VLANIF/loopback）、Console/SSH 密码、AAA 本地用户、用户权限级别、ACL 限制管理源。
2. **时间与日志**：NTP、syslog/信息中心、时区；`save` 保存配置、配置备份。
3. **二层**：创建业务 VLAN、Access/Trunk 划分、PVID、STP（边缘端口、根桥优先级）、链路聚合。
4. **三层**：VLANIF 网关、互联三层接口、静态/OSPF/BGP、默认路由、回程路由、路由策略。
5. **高可用**：VRRP/M-LAG 或堆叠、双上联、BFD 联动。
6. **安全与运维**：关闭空闲端口、端口安全/DAI/DHCP Snooping、SSH 替代 Telnet、SNMPv3、日志服务器、镜像/探测、保存并记录基线。

<a id="q10"></a>
### Q10. MTU 是什么？MTU 不一致会导致什么问题？如何排查？
**出现场次**：白山云一面 Q6–Q8｜前辈交流 H Q5

**参考答案**：
- **MTU**：接口一次能承载的最大 IP 报文长度，以太网默认 **1500 字节**（不含二层头），巨型帧可达 9000；二层还有接口 MTU（含帧头，常见 1518/1522）。
- **MTU 不一致/过大后果**：
  - IPv4 超过 MTU 且 DF=1 → 丢包，返回 ICMP 需要分片（Type3 Code4）；DF=0 则分片增加时延。
  - **OSPF**：DD 报文不分片，两端 MTU 不一致卡在 **ExStart/Exchange**。
  - TCP 建立时 MSS 协商，MSS 过大可能被中间链路丢包；GRE/VXLAN 封装额外开销（VXLAN 多 50B、GRE 多 24B）导致有效 MTU 减小。
  - 表现为大包不通、小包能通（ping 小包正常、大包超时、网页/文件传输卡住）。
- **排查方法**：`display interface X` / `show interface` 看 MTU；`ping -f -l 1472 x.x.x.x` 带 DF 探测（1472+28=1500）；抓包看 frame/packet length；逐跳缩小 MTU 定位路径 MTU；核对两端配置与承载网要求。

<a id="q11"></a>
### Q11. 交换机两个光口接口起不来，如何排查？单模/多模光纤怎么区分？
**出现场次**：云上艾铂一面 Q9｜前辈交流 H Q3

**参考答案**：
- **排查顺序**：
  1. 看接口物理状态（up/down）、速率/双工是否两端一致（`display interface`/`show interface`），是否被 shutdown。
  2. **光功率**：`display transceiver verbose`/`show interfaces transceiver` 看 RX 收光是否在灵敏度—饱和范围，光弱（衰减/脏污/弯折/距离超限）或光过载。
  3. **收发接反**：本端 TX 接对端 RX，单芯双向（BiDi）需成对波长配对。
  4. **模块匹配**：速率（1G/10G/25G/40G/100G）、波长（850/1310/1550）、单模/多模必须成对；单模模块必须单模跳线，不能混插；非原厂/编码不兼容也会不起。
  5. 清洁端面/换跳线/换端口/环回自测（`loopback internal`）排除模块与端口故障。
  6. 光口 up 后：查是否因 STP 阻塞、VLAN/聚合未放通导致业务不通。
- **单模/多模识别**：**单模** SMF 纤芯 9/125μm，通常**黄色**护套，激光器 1310/1550nm，距离 10km–80km+；**多模** MMF 纤芯 50/125 或 62.5/125μm，**橙色**（OM1/OM2）、**水蓝色**（OM3/OM4）、**绿色**（OM5），850nm VCSEL，距离几十米到 400m 左右（OM4 10G 可达 400m）。

<a id="q12"></a>
### Q12. IPv4 与 IPv6 有什么区别？
**出现场次**：前辈交流 H Q2

**参考答案**：
- 地址长度：32 位（点分十进制）vs **128 位**（冒号十六进制，8 组 16 位，支持 `::` 零压缩）。
- 报头：IPv6 固定 40 字节，**去掉了校验和、选项、分片字段**（分片由源端做，扩展头实现可选功能），路由器转发更简单。
- 寻址：IPv6 无广播，使用**单播/组播/任播**；有链路本地地址 `FE80::/10`、全球单播 `2000::/3`、回环 `::1`。
- 配置：支持 **SLAAC 无状态自动配置**（RA+NDP），不再必需 DHCP；**NDP 邻居发现**用 NS/NA 替代 ARP，用 RS/RA 替代路由发现。
- 安全：IPsec 体系内置支持；不强制 NAT，解决地址枯竭（NAT64/双栈/隧道用于过渡）。
- 其他：IPv4 有 ARP、广播、首部校验和、路由器可分片；IPv6 对应 NDP、组播、无首部校验、PMTUD。

<a id="g2"></a>
## 第二组　路由协议总论与静态路由

<a id="q13"></a>
### Q13. 路由协议怎么分类？常见的路由协议有哪些、区别是什么？
**出现场次**：南京瑞海一面 Q1｜华三测试二面 Q2｜白山云二面 Q2

**参考答案**：
- **按作用范围**：IGP（自治系统内部：RIP、OSPF、IS-IS、EIGRP）｜EGP（AS 之间：BGP）。
- **按算法**：
  | 类型 | 原理 | 代表 | 特点 |
  |---|---|---|---|
  | 距离矢量 | 只向邻居通告「到目的网段的距离/度量」，贝尔曼-福特 | RIP、EIGRP（混合型） | 实现简单、易环路（靠水平分割/毒性逆转/抑制计时防环）、收敛慢 |
  | 链路状态 | 泛洪 LSA，全网组建 LSDB，SPF（Dijkstra）算最短路径树 | OSPF、IS-IS | 全局拓扑、收敛快、分区域、无环路 |
  | 路径矢量 | 携带 AS_PATH 列表，基于策略选路 | BGP | 面向 AS 级/百万路由、策略极其丰富、TCP 179 |
- **EIGRP**：Cisco 私有（后部分开放），DUAL 算法、可行后继、复合度量（带宽/时延/负载/可靠性），无区域概念、收敛快、仅思科系设备。
- **常见协议**：RIP（UDP 520，跳数≤15）、OSPF（IP 协议 89）、IS-IS（链路状态，运营商骨干/大网常用）、BGP（TCP 179）、静态路由、默认路由。
- **注意**：**组播（PIM/IGMP）不是单播路由协议**，PIM 属于组播路由协议，别混进「IGP 列表」。

<a id="q14"></a>
### Q14. EIGRP、OSPF、BGP、组播分别是什么？哪个「好用」，区别在哪？
**出现场次**：白山云二面 Q2｜华三测试二面 Q2

**参考答案**：
- **EIGRP**：Cisco 私有混合协议，DUAL 快速收敛、支持非等价负载、配置简单，只能思科设备用，多厂商网络不选。
- **OSPF**：开放标准链路状态协议，按 Area 分层、收敛快、支持 VLSM/等价负载，适合企业园区、数据中心 Underlay；规模过大时 LSDB 大、SPF 频繁。
- **BGP**：EGP 路径矢量，不强依赖拓扑，依靠属性与策略控制路由，适合 AS 间、多运营商出口、MPLS VPN、大规模云网；自身收敛慢，需要 IGP 承载 next-hop。
- **组播（PIM-SM/DM + IGMP）**：单播路由的补充，按需构建组播分发树（RP/源树），适合 IPTV、直播、行情推送、视频会议。
- **选型逻辑**：单厂商中小网 → EIGRP/OSPF 均可；多厂商/开放 → OSPF 或 IS-IS；跨域/多线/策略 → BGP；一点对多点分发 → 组播。
- **原面试表现**：被问「BGP 比 OSPF 好用在哪」时答不上来是失分点，应落到**规模、策略、跨域**三个词。

<a id="q15"></a>
### Q15. 三台路由器互联（或三台三层交换机串联），如何配置才能把网络打通？
**出现场次**：华三测试二面 Q3｜北京华三一面 Q2

**参考答案**：
- **路由器场景**：
  1. 接口配 IP/掩码，互联两端同网段，`undo shutdown` 保证物理+协议 up。
  2. 不用动态路由时写**静态路由**：去程 + **回程**都要有（易漏回程）；末端可写默认路由 `ip route-static 0.0.0.0 0.0.0.0 下一跳`。
  3. 或用动态协议：三台两两/串接 OSPF（`ospf 1` → `area 0` → `network`）或 RIP。
  4. 验证：`display ip interface brief`、`display ip routing-table`、`ping`、`tracert`。
- **三台三层交换机串联（左右各挂 PC，网关在直连交换机）**：
  1. 每台交换机建 VLAN 与 VLANIF（网关），互联口划为三层口或专用互联 VLAN。
  2. 两侧交换机各配去往对端 PC 网段的静态路由（下一跳为中间交换机互联地址），中间交换机配左右两条网段路由，**回程路由必须成对**。
  3. 接口 up 且路由双向可达才通；可再用 OSPF 替代静态。
- **易错点**：只配单边路由；忘记中间设备也需要路由；VLANIF 未 up（VLAN 内无 up 成员口时 VLANIF 可能 down）。

<a id="q16"></a>
### Q16. 已经有了 OSPF，为什么还需要 BGP？两者有什么区别？
**出现场次**：华三测试二面 Q19

**参考答案**：
- **规模与承载**：OSPF 链路状态要全网同步 LSDB、运行 SPF，路由上万后设备负担大；BGP 只传增量更新、基于 TCP 179 可靠传输、支持百万级路由。
- **域间/策略**：OSPF 只在 AS/域内，无跨域策略能力；BGP 以 AS 为单位，携带 AS_PATH、Local_Pref、MED、Community 等**丰富属性**，可以按商业关系精细控流（多线出口、流量调度、洗流量）。
- **防环**：OSPF 靠 SPF 无环；BGP 靠 AS_PATH 防域间环、IBGP 水平分割/RR/联盟防域内环。
- **分工**：现实网络是「**IGP 打通 Underlay/loopback 可达 + BGP 承载业务路由/域间**」（如数据中心 iBGP + IGP、MPLS L3VPN MP-BGP）。
- **原面试表现**：只答「OSPF 数据库大、BGP 适合大网」得一半分，需补「策略属性」与「AS 域间」。

<a id="g3"></a>
## 第三组　OSPF

<a id="q17"></a>
### Q17. 介绍一下 OSPF：基本原理、区域划分、工作过程？
**出现场次**：华三售后外包 Q5｜南京瑞海一面 Q3（延伸）

**参考答案**：
- **本质**：链路状态 IGP，封装在 IP 之上（**协议号 89**），组播 `224.0.0.5`（AllSPFRouters，Hello/普通报文）与 `224.0.0.6`（AllDRouters，DR/BDR 监听）。
- **工作过程**：① 建立邻接关系（Hello，默认广播网 hello 10s / dead 40s）→ ② 泛洪 LSA 同步 **LSDB** → ③ 以自身为根运行 **SPF（Dijkstra）** 算最短路径树 → ④ 生成路由表。与距离矢量（RIP）相比拥有**全局拓扑**、无环路、收敛快。
- **区域**：**Area 0 为骨干区域**，其他区域必须与 Area 0 相连（否则用 **virtual-link** 穿越）。区域边界路由器 **ABR**（连接 Area0 与其他区域）、自治系统边界路由器 **ASBR**（引入外部路由）。
- **角色**：DR/BDR（广播/NBMA 网络中选举，减少邻接数；优先级默认 1、大者优先、Router-ID 大者胜、**非抢占**）；DRother 之间停留在 2-Way。
- **度量**：Cost = 参考带宽（默认 10^8，即 100M）/ 接口带宽；千兆及以上默认都是 1，建议 `bandwidth-reference` 调整。
- **网络类型**：Broadcast、Point-to-Point、NBMA、Point-to-Multipoint；Loopback 通告 /32。
- **特殊区域**：Stub、Totally Stub、NSSA、Totally NSSA（见 Q23）。
- **稳定性**：认证（明文/MD5/HMAC-SHA）、BFD 联动、SPF 抑制/智能定时、Graceful Restart。

<a id="q18"></a>
### Q18. 两台设备配 OSPF 的最简配置？如何查看结果？OSPF 与 BGP 宣告网络时掩码写法有什么区别？
**出现场次**：上海耐尔一面 Q2、Q5

**参考答案**：
- **华为 VRP**：
  ```
  ospf 1 router-id 1.1.1.1
   area 0
    network 10.0.0.0 0.0.0.255
  ```
  或接口下：` ospf enable 1 area 0`（无需 network）。Cisco：`router ospf 1` → `router-id 1.1.1.1` → `network 10.0.0.0 0.0.0.255 area 0` 或接口 `ip ospf 1 area 0`。
- **建立条件**：两端接口**同网段、同区域、同 hello/dead、同认证、同区域类型/末节标志、MTU 一致**；Router-ID 不冲突。
- **验证命令（华为）**：`display ospf peer brief`、`display ospf interface`、`display ospf lsdb`、`display ospf routing`、`display ospf brief`；Cisco：`show ip ospf neighbor / interface / database / route`。邻居到 **Full** 且 LSDB 同步、学到对端 loopback/业务路由即成功。
- **掩码写法区别**：
  - **OSPF（华为）**：`network 10.0.0.0 0.0.0.255`，后面是**反掩码（通配符）**；`network 10.0.0.1 0.0.0.0 area 0` 表示精确匹配该接口地址。
  - **OSPF（Cisco）**：同样是反掩码 `network 10.0.0.0 0.0.0.255 area 0`。
  - **BGP（华为/Cisco）**：用**正常子网掩码**，`network 10.0.0.0 255.255.255.0` / `network 10.0.0.0 mask 255.255.255.0`，且**必须路由表中存在精确匹配路由**才发布。
- **易错点**：原面试只答「OSPF 写 0.0.0.0、BGP 写正常掩码」，未说明「反掩码」概念与 BGP 精确匹配要求。

<a id="q19"></a>
### Q19. OSPF 邻居状态机有哪 7 个状态？每个状态完成什么工作？
**出现场次**：上海耐尔一面 Q3｜南京瑞海一面 Q3｜软通动力一面 Q15｜华三售后外包 Q6｜华三测试一面 Q11

**参考答案**（顺序背诵：**Down → Init → 2-Way → ExStart → Exchange → Loading → Full**，NBMA 另有 Attempt）：
1. **Down**：未收到任何 Hello，邻居初始状态（接口 down 或未启用 OSPF 时同）。
2. **Init**：收到对端 Hello，但里面**没有自己的 Router-ID**（单向发现）；双向看到自己后进入 2-Way。
3. **2-Way**：双向通信建立；广播网在此阶段**选举 DR/BDR**（等 40s Wait Timer 或先到先得）；DRother 之间停留 2-Way，与 DR/BDR 进入下一状态。
4. **ExStart**：**选主从**（Router-ID 大者为 Master，控制 DD 序列号），交互空 DD 报文确定初始序列号。
5. **Exchange**：交换**DD（DBD）报文**，只带 LSA 头部摘要，比对本地 LSDB，确定还缺哪些 LSA。
6. **Loading**：对缺失的 LSA 发 **LSR**，对端回 **LSU**，本端回 **LSAck**；补齐后进入 Full。
7. **Full**：LSDB 完全同步，建立完全邻接关系（ABR/ASBR 与 DR 等）。
- **记忆法**：**D-I-2-E-E-L-F**（"2W 选 DR、ExStart 选主从、Exchange 发目录、Loading 要明细"）。
- **易错点**：原面试 3 次漏掉 Loading；LSR/LSU/LSAck 是在 **Loading** 不是 Exchange；DD 报文第一阶段是空报文（ExStart）。

<a id="q20"></a>
### Q20. 两台设备 OSPF 邻居起不来，如何按状态排查？
**出现场次**：上海耐尔一面 Q3｜南京瑞海一面 Q4｜软通动力三面 Q6｜华迅一面 Q1｜华三测试一面 Q12｜前辈交流 H Q5

**参考答案**：
| 卡住状态 | 常见原因 | 排查手段 |
|---|---|---|
| **Down（无邻居）** | 物理/协议 down、IP 不同网段、未在区域宣告、`silent-interface`、ACL/防火墙拦截 IP 89、组播 224.0.0.5 被禁、Router-ID 冲突 | `display ospf interface`、`display ip interface brief`、`display ospf error`、`display acl`、`display current-configuration` |
| **Init** | **单向通信**（只看一端收到 Hello）：光纤单通/光衰、ACL/策略路由只通一侧、认证不一致、区域 ID/区域类型/Hello/Dead/网络类型不一致（对端 Hello 被丢弃）、MTU 异常 | `display ospf peer verbose`、`display ospf error`、抓包（看 Hello 参数）、检查两端配置逐项对照 |
| **2-Way** | 正常（DRother 之间）；**若所有邻居都停在 2-Way**：DR 选举失败（优先级全 0）、组播 224.0.0.5/6 不通、两边网络类型不一致 | `display ospf interface` 看 DR/BDR、`display ospf peer`、抓包 |
| **ExStart / Exchange** | **两端 MTU 不一致**（DD 报文不分片）、Router-ID 冲突、重复收到 Hello 硬件/链路问题 | `display interface` 比对 MTU（华为可 `ospf mtu-enable` 校验 DD MTU）、`display ospf error`、改小 MTU/开忽略 |
| **Loading** | LSA 无法传输：链路质量差、MTU、ACL 丢包、LSDB 异常 | `display ospf lsdb`、抓包、`display logbuffer` |
| **Full 但学不到路由** | 区域类型（Stub/NSSA）阻断、route-policy/distribute-list 过滤、ABR/虚链路问题 | `display ospf routing`、`display ospf lsdb`、逐级查 |

- **一句话话术**：「**先看邻居状态定位阶段，再对照该阶段的 Hello 参数/单双向/MTU/认证四个维度**，同时用 `display ospf peer verbose` + `display ospf error` + 抓包验证。」

<a id="q21"></a>
### Q21. OSPF 有哪些 LSA 类型？各类作用是什么？（1/2/3/4/5/7 类）
**出现场次**：华三售后外包 Q5｜华三测试一面 Q14–Q17

**参考答案**：
| 类型 | 名称 | 产生者 | 泛洪范围 | 作用 |
|---|---|---|---|---|
| **1** | Router LSA | 区域内每台路由器 | 本区域 | 描述自身接口/链路状态、Cost、邻居，计算区域内路由 |
| **2** | Network LSA | **DR**（广播/NBMA 网段） | 本区域 | 描述该网段的掩码与连接的 DRother 列表，Type1+Type2 共同绘制区域拓扑 |
| **3** | Network-Summary LSA | **ABR** | 除本区域外的其他区域 | 域间路由通告（把某区域的路由摘要发送到其他区域） |
| **4** | ASBR-Summary LSA | **ABR** | 除 ASBR 所在区域外 | **告知其他区域 ASBR 在哪里**，使外部路由计算可达 |
| **5** | AS-External LSA | **ASBR** | 整个 AS（特殊区域除外） | 外部引入路由（重分发），带 Metric/Forwarding Address/External Type |
| **7** | NSSA-External LSA | NSSA 内 ASBR | **仅 NSSA 区域** | 在 NSSA 内通告外部路由，ABR 处 **7 类转 5 类** |
| （6） | Group Membership LSA | — | — | MOSPF 组播扩展，基本不用 |
- **补充**：Type 8/9/10/11 为 Opaque LSA（厂商扩展：流量工程 TE、Graceful Restart 等）；P2P 链路用 Type1 描述而无需 Type2；Loopback 以 /32 主机路由通过 Type1 通告。
- **易错点**：4 类是 **ABR 产生的 ASBR 位置**，不是「外部路由」；6 类不是特殊区域；7 类仅存在于 NSSA。

<a id="q22"></a>
### Q22. Type 4 LSA 的作用？什么场景下 Type 2（Network LSA）用不上？
**出现场次**：华三测试一面 Q16、Q18

**参考答案**：
- **Type 4**：由 ABR 产生，通告「ASBR 的 Router-ID 以及到达 ASBR 的开销」，使**其他区域的内部路由器**能够算出「去往 ASBR 怎么走」，再结合 Type 5 计算外部路由的下一跳与总开销。只有**存在外部路由（Type5）且 ASBR 不在本区域**时才需要。
- **Type 2 用不上**：Type 2 只在**广播（Broadcast）和 NBMA** 这类有 DR 的多路访问网络上由 DR 产生；**点到点 P2P、P2MP 链路**没有 DR/BDR，不需 Type 2，直接由 Type 1 中的点到点链路描述；Loopback 也只发 Type 1 的 Stub 链路。
- **延伸**：若广播接口被配置为 `ospf network-type p2p`，也将不再发 Type 2。

<a id="q23"></a>
### Q23. Stub / Totally Stub / NSSA / Totally NSSA 有什么区别？Type 7 与 Type 5 有何不同？
**出现场次**：华三测试一面 Q14、Q15

**参考答案**：
| 区域类型 | 拒绝的 LSA | 允许引入外部路由 | 默认路由 | 备注 |
|---|---|---|---|---|
| 普通区域 | 无 | 是（Type5） | 否 | — |
| **Stub** | Type 4、5 | 否 | ABR 自动下发 Type3 的 0.0.0.0/0 | 所有路由器需配置 `stub` |
| **Totally Stub** | Type 4、5 **及 Type 3（除默认）** | 否 | 同上 | 仅需 ABR 上 `stub no-summary`，区域边缘几乎只剩默认路由 |
| **NSSA** | Type 4、5（允许 Type7） | 是（区域内以 Type7 泛洪） | 需 ABR 上配置 `nssa default-route-advertise` 才下发默认 | 保留域间 Type3；解决 Stub 不能引入外部路由的问题 |
| **Totally NSSA** | Type 4、5、Type 3（除默认） | 是（Type7） | 同上 | `nssa no-summary` |
- **Type 7 vs Type 5**：
  - 产生者：Type7 由 **NSSA 内部的 ASBR** 产生；Type5 由普通区域的 ASBR（NSSA 内由 ABR 转换后）产生。
  - 泛洪范围：Type7 **只在 NSSA 内**；Type5 泛洪整个 AS（除特殊区域）。
  - 标志位：Type7 的 **P-bit（Propagate bit）** 置 1 才允许 ABR 做 **7→5 转换**；转换后计算时考虑 FA/开销；转换器通过 Router-ID 较大者（或配置 `translator-always`）担任，需防环。
  - **目的**：缩小 LSDB、减少外部路由震荡对 SPF 的影响、隔离外部路由。

<a id="q24"></a>
### Q24. 讲讲你做过的最成功的 OSPF 多区域实验（拓扑、虚链路、重分发、过滤）？
**出现场次**：软通动力二面 Q7｜软通动力三面 Q5｜华三测试一面 Q13

**参考答案**（按「背景→拓扑→技术点→排障→收获」讲）：
- **拓扑**：EVE-NG 模拟器，5 台路由器（Cisco IOS），Area 0 骨干 + 若干非骨干区域（含 NSSA）。
- **关键技术点**：
  1. **多区域**：ABR 上不同接口宣告进不同区域，`network` 声明；ABR 生成 Type3。
  2. **虚链路**：非骨干区域只能穿越其他区域连到 Area 0 时，在穿越区域的 ABR 间配 `area x virtual-link 对端 Router-ID`（不能在 Stub/NSSA 内）。
  3. **外部路由引入**：ASBR 上用 `redistribute static/connected/rip subnets` 等引入，默认 metric/type；NSSA 内 ASBR 用 redistribution 生成 Type7。
  4. **路由过滤**：`distribute-list/ip-prefix/route-policy` 在入向或出向过滤，控制哪些外部/重分发路由被发布或接收。
  5. **验证**：`show ip ospf neighbor`、`show ip ospf database`、`show ip route ospf`、各区域 LSDB 只含应有类型。
- **排障经历**：邻居起不来（配置错误：区域/接口掩码/认证）→ 逐项核对；过滤规则不生效（方向 in/out 弄反）→ 调整 `distribute-list in/out`。
- **提升建议**：描述时补上「哪台是 ABR/ASBR、外部路由从哪来、过滤方向、验证前后路由表差异」，避免只说「做过、挺顺的」。

<a id="g4"></a>
## 第四组　BGP

<a id="q25"></a>
### Q25. BGP 邻居建立要交互哪些报文？过程如何（状态机）？
**出现场次**：华三测试二面 Q18

**参考答案**：
- **四类核心报文**：**Open**（版本/本端 AS/Hold Time/Router-ID/能力）、**Keepalive**、**Update**（NLRI + 路径属性 + Withdrawn Routes）、**Notification**（差错通知并断连）；另有 **Route-Refresh**（路由刷新）。
- **不是 Hello**：BGP 建立 TCP 连接（**端口 179**，三次握手），TCP 成功后发 Open。
- **状态机**：Idle → Connect → Active → **OpenSent** → **OpenConfirm** → **Established**。
  1. Idle：初始，等待启动事件；
  2. Connect：发起 TCP 连接；
  3. Active：连接失败重试（卡在 Active 通常是 TCP 179 不通/邻居地址不可达/AS 配错）；
  4. OpenSent：已发 Open，等对端 Open；检查版本、AS 号、Hold Time；
  5. OpenConfirm：收到 Keepalive，等待确认；
  6. Established：收到 Keepalive，邻居建立；之后增量发 Update。
- **定时器**：Keepalive 默认 Hold/3（60s），Hold 180s；hold 0 表示不保活。
- **原面试表现**：曾答「像 OSPF 一样先发 Hello」属硬伤，BGP 无 Hello，务必纠正为「TCP 179 + Open」。

<a id="q26"></a>
### Q26. BGP 的简单配置怎么做？（华为 VRP / Cisco）
**出现场次**：上海耐尔一面 Q4

**参考答案**：
- **华为 VRP（EBGP）**：
  ```
  bgp 65001
   router-id 1.1.1.1
   peer 10.0.0.2 as-number 65002
   network 10.1.1.0 255.255.255.0     # 必须路由表已有精确路由
  ```
- **Cisco**：`router bgp 65001` → `bgp router-id 1.1.1.1` → `neighbor 10.0.0.2 remote-as 65002` → `network 10.1.1.0 mask 255.255.255.0`。
- **IBGP 要点**：同一 AS，建议用 Loopback 建邻（`peer x connect-interface LoopBack0` / `neighbor x update-source LoopBack0`）；需 `next-hop-self`（或全网全互联/RR）；EBGP 学习路由发给 IBGP 时默认 **下一跳不变**，导致对端无法迭代，需 next-hop-self。
- **RR 配置**：`peer x reflect-client`，配 `reflector cluster-id`；防环靠 Originator-ID + Cluster-ID。
- **多跳 EBGP**：`peer x ebgp-max-hop 2`（通常默认为 1/255？华为 VRP EBGP 默认 TTL 1，需 `ebgp-max-hop` 当非直连）; 注意 EBGP 默认 TTL=1，非直连要 `ebgp-multihop`。
- **验证**：`display bgp peer`、`display bgp routing-table`、`display bgp routing-table peer x received-routes`；Cisco `show bgp summary`、`show ip bgp`。
- **易错点**：`network` 不是「宣告接口网段」而是精确发布路由表中的路由；可用 `import-route` 引入（不推荐大量）。

<a id="q27"></a>
### Q27. BGP 邻居表（show neighbor）里会显示哪些信息？常用验证命令有哪些？
**出现场次**：云上艾铂一面 Q8

**参考答案**：
- **`display bgp peer verbose` / `show ip bgp summary` 的信息**：对端地址、**AS 号**、**Router-ID/Peer Identifier**、状态 **Established**、**Up/Down 时间**、Hold Time、**收到/发送的前缀数（Prefixes Received）**、消息收发计数、路由刷新能力、最后一次 reset 原因、BFD 状态、表版本号等。
- **用途**：看邻居是否 Established、AS 是否配对、是否疯狂震荡（Up/Down 时间短、reset 计数增长）、是否只收不发/前缀为 0。
- **常用命令**：`display bgp routing-table`（本地 BGP 表，含 * > 状态、NextHop、AS_PATH、MED、LocalPref、Community 等属性）、`display bgp routing-table 8.8.8.0`、`display bgp routing-table peer x received-routes`（需 `peer x enable`）、`display bgp routing-table peer x advertised-routes`、`display bgp routing-table flap-info`。

<a id="q28"></a>
### Q28. EBGP 与 IBGP 有什么区别？为什么需要路由反射器（RR）和联盟？
**出现场次**：南京瑞海一面 Q5｜上海耐尔一面 Q4（延伸）

**参考答案**：
| 维度 | EBGP | IBGP |
|---|---|---|
| 邻居 AS | 不同 AS | 同一 AS |
| 默认 TTL | 1（非直连需 ebgp-multihop） | 255，可非直连（常用 Loopback） |
| AS_PATH | 发出时**追加本 AS**（防环） | 不追加 |
| 下一跳 | 默认改为自身接口地址 | 默认**不变**（需 next-hop-self） |
| Local_Pref | 不加（可传对端的） | 默认 100 |
| 防环 | AS_PATH 含本 AS 则丢弃 | **IBGP 水平分割**：从 IBGP 学到的路由不向其他 IBGP 邻居转发 |
- **为什么要 RR/全互联**：IBGP 水平分割要求 IBGP 内部必须**全互联**（n 台需 n(n-1)/2 条会话），规模不可扩展。
- **RR**：客户端↔RR、RR↔非客户端；RR 将从客户端学到的路由反射给其他客户端/非客户端；**Originator-ID**（始发者 Router-ID，防回传）+ **Cluster-ID**（防环）保证无环；大型网用多 RR + 客户端/非客户端分区。
- **联盟（Confederation）**：把一个 AS 划分为多个子 AS，子 AS 间是 EBGP 特性、内部仍用 IBGP，降低单域 IBGP 全互联规模；对 AS 外仍表现为一个 AS（AS_CONFED_SEQUENCE）。
- **原面试表现**：知道 IBGP/EBGP 与 RR 解决全互联，但说不清防环属性（Originator-ID/Cluster-ID）和水平分割细节。

<a id="q29"></a>
### Q29. 有 100 多条 BGP 路由，只想放行其中 10 条，怎么过滤？
**出现场次**：云上艾铂一面 Q5

**参考答案**：
- **方案一：前缀列表 + 入向过滤（推荐）**：
  ```
  ip ip-prefix ONLY10 index 10 permit 10.1.0.0 24
  ... (10 条)
  bgp 65001
   peer 10.0.0.2 ip-prefix ONLY10 import
  ```
  Cisco：`ip prefix-list ONLY10 permit 10.1.0.0/24` → `neighbor 10.0.0.2 prefix-list ONLY10 in`；H3C 用 `filter-policy ip-prefix ONLY10 import`。
- **方向**：在**入方向（import/in）**过滤对端发来的，仅接收这 10 条；若控制本端对外发布，用 **export/out** 方向过滤（只通告这 10 条）。
- **方案二：route-map / route-policy 精确匹配**：`route-policy PASS permit node 10 if-match ip-prefix ONLY10` + `peer x route-policy PASS import`；可同时改属性（local-pref、community）。
- **方案三：AS_Path 过滤（as-path-filter）/ Community 过滤**：适合按经过的 AS 或打标过滤。
- **注意**：`ip-prefix` 默认不匹配则拒绝（有隐式 deny），要保证允许列表写全；可配合 `route-policy` 尾部 deny；用 `display bgp routing-table peer x received-routes` 验证。

<a id="q30"></a>
### Q30. BGP 选路原则有哪些？AS100 从 AS200 和 AS300 各收到一条 8.8.8.0/24，能否形成等价路由？如何让它等价？
**出现场次**：北京华三一面 Q6

**参考答案**：
- **选路原则（华为/通用，按顺序比较）**：
  1. **Preferred-Value（PrefVal）** 大者优先（华为私有，仅本地有效）；Cisco 对应 **Weight**。
  2. **Local_Preference** 大者优先（AS 内传播）。
  3. **本地始发**（network / aggregate / import-route）优先于从邻居学到的。
  4. **AS_PATH 最短**优先。
  5. **Origin**：IGP（i）< EGP（e）< Incomplete（?）。
  6. **MED（Multi_Exit_Disc）** 小者优先（只在来自同一相邻 AS 的同类路由间比较，可用 `always-compare-med` 强制）。
  7. **EBGP 路由优于 IBGP 路由**。
  8. 去往下一跳的 **IGP 开销（cost）** 小者优先。
  9. 以上都相同：进行**负载分担**（如开启等价路由）；不再分担时比较：**Router-ID 最小者优先 → Cluster-List 最短 → 对端地址最小**（Cisco 还有 oldest route 等）。
- **本题结论**：两条分别来自 AS200/AS300，**默认不能形成等价**：即使前面属性相同，也会走到后面规则（Router-ID/Peer 地址）选出一条。
- **形成等价的方法**：
  1. 保证两条路由的 Local_Pref、AS_PATH 长度（都 1 跳）、Origin、MED 等**前序属性一致**；
  2. 不同邻居 AS 的 MED 默认不比较，无需改；
  3. 调成到两个下一跳的 **IGP 开销相同**（或配置忽略 IGP metric 比较）；
  4. 开启等价负载分担：华为 `maximum load-balancing ebgp`（或 `maximum load-balancing`）、Cisco `maximum-paths` 并加 `bgp bestpath as-path multipath-relax`（允许不同 AS 的多路径），必要时 `bgp bestpath med missing-as-worst` 等细节对齐。
  5. 若需两条都接收，确保对端未被 AS 环检测/过滤丢掉。

<a id="q31"></a>
### Q31. AS100 有两个出口（AS200、AS300），内网访问 8.8.8.0/24 如何控制流量走 AS200 出口？
**出现场次**：北京华三一面 Q7

**参考答案**（入向影响本地选路的方法，按优先级）：
1. **Local_Pref（最常用）**：在 AS100 的边界路由器上对来自 AS200 的邻居入向 route-policy 设 `local-preference 200`，对来自 AS300 的设 `100`（或低值）→ AS100 内所有路由器优选 AS200 路由。
2. **PrefVal / Weight**：仅在配置的这台设备本地生效（适合单出口路由器快速控制，不随路由传递）。
3. **AS_PATH 长度操纵（影响对端选路 / 也可用于本地）**：对不希望选的路由 prepend 本 AS 多次，或对 AS300 方向做 prepend 使其 AS_PATH 变长；对端控制我方入流常用。
4. **MED**：影响对端 AS 的入口选择；AS100 无法用 MED 控制自己的选路。
5. **PBR（策略路由）**：内网接口上匹配源/目的 + `apply ip-address next-hop` 强制走 AS200 下一跳；不依赖 BGP 选路，但故障时缺乏自动切换。
6. **社区属性 Community + 策略**：邻居打 community 标记，本端 route-policy 按 community 设 local-pref，便于统一策略。
- **原面试表现**：方向正确，但把 Local_Pref/Weight 的作用范围与方向说混；记住 **Local_Pref 管内出站（本地域内）选路、MED 管邻居入口、AS_PATH prepend 让对端别选我、PBR 强行指定**。

<a id="g5"></a>
## 第五组　交换机、二层特性与高可用

<a id="q32"></a>
### Q32. 链路聚合怎么配置？（华为 Eth-Trunk / Cisco Port-Channel / H3C Bridge-Aggregation）
**出现场次**：上海耐尔一面 Q6｜南京瑞海一面 Q12｜华三测试一面 Q7

**参考答案**：
- **华为 VRP**：
  ```
  interface Eth-Trunk 1
   mode lacp-static
   trunkport GigabitEthernet 0/0/1 to 0/0/2   # 或分别在成员口下 eth-trunk 1
  interface Eth-Trunk 1
   port link-type trunk / access ...（业务配置在聚合口上）
  ```
- **Cisco**：
  ```
  interface range Gi0/1 - 2
   channel-group 1 mode active
  interface Port-channel 1
   switchport trunk allowed vlan ...
  ```
- **H3C**：`interface Bridge-Aggregation 1` → `link-aggregation mode dynamic`；成员口 `port link-aggregation group 1`。
- **聚合成功条件**：两端聚合模式匹配（LACP 静态/动态，或手工）；成员接口**速率、双工、VLAN/Trunk 配置、MTU** 一致；对端接的是同一设备/同一聚合组。
- **作用**：带宽叠加、链路冗余、负载分担（基于源/目 MAC、IP、端口哈希）、防环路配合 STP 简化；**不能聚合的常见原因**：速率/双工不一致、一端 Trunk 一端 Access、端口被 STP 阻塞、未指定正确模式。

<a id="q33"></a>
### Q33. LACP 是什么？如何交互（LACPDU 字段）？两端配置不一致时通过什么体现？
**出现场次**：华三测试一面 Q7、Q8｜华三测试二面 Q6

**参考答案**：
- **LACP（IEEE 802.3ad / 802.1AX）**：动态链路聚合控制协议，通过 **LACPDU**（慢速 30s / 快速 1s）让两端协商哪些成员链路可以加入聚合组。
- **系统优先级/端口优先级**：System ID = LACP 系统优先级 + 系统 MAC（小者为主）；端口优先级+端口号决定 Selected/Unselected（同时还要看速率/双工一致）。
- **LACPDU 关键字段**：Actor（本端）System ID、Key、Port ID、Port Priority、**Port State**；Partner（对端）同上；**Port State 位**：LACP_Activity（主动/被动）、Timeout（短/长超时）、Aggregation（可聚合）、**Synchronization（同步/是否可用）**、Collecting（收）、Distributing（发）、Expired、Defaulted。
- **状态**：Selected（选中转发）/ Unselected（备用）；聚合组按 Key（同速率同属性）区分。
- **不一致如何体现**：两端参数不匹配时，对端/本端在 LACPDU 中的 **Port State 的 Synchronization 位不置位**（或 Partner 信息不一致、Port ID 未进入 Selected），该成员口处于 Unselected，流量不转发；通过 `display eth-trunk`、`display lacp statistics`/`show lacp neighbor` 可看到 Selected/Unselected 及对端信息。
- **模式**：Active（主动发 LACPDU）/ Passive（只在收到后回应），两端都 Passive 不会建立；手工模式不发 LACPDU，不检查对端，易出单通/环路。
- **原面试表现**：LACP 字段、Synchronization 位没答上，只知「把两条链路绑成一条」，需补「协商、Selected/Unselected、LACPDU」。

<a id="q34"></a>
### Q34. VRRP、HSRP、GLBP 三个第一跳冗余协议有什么区别？如何配置？
**出现场次**：上海耐尔一面 Q8

**参考答案**：
| 维度 | VRRP | HSRP（Cisco） | GLBP（Cisco） |
|---|---|---|---|
| 角色 | Master / Backup | Active / Standby | AVG（网关）+ 最多 4 个 AVF |
| 标准 | RFC 3768/5798 | 私有 | 私有 |
| 虚拟 MAC | `0000-5E00-01xx`（xx=VRID） | v1 `0000.0C07.ACxx`，v2 `0000.0C9F.Fxxx` | `0007.B400.xxyy` |
| 组播/端口 | `224.0.0.18`（v2） | `224.0.0.2`，UDP 1985 | `224.0.0.102`，UDP 3222 |
| 默认优先级 | 100（大者 Master；IP 地址拥有者 255） | 100 | 100（可调、抢占默认开） |
| 抢占 | 默认开启（可关） | 默认关闭（需 preempt） | 默认开启 |
| 负载分担 | 默认主备，可配多组 | 主备 | **支持**（轮询/权重/主机相关），多 AVF 同时转发 |
| 计时器 | 通告 1s | Hello 3s，Hold 10s | Hello 3s |
- **共同点**：虚拟 IP + 虚拟 MAC，主机网关指向虚拟 IP；通过优先级/跟踪接口（track）实现上行故障切换。
- **华为 VRRP 示例**：`interface Vlanif10` → `vrrp vrid 1 virtual-ip 192.168.10.254` → `vrrp vrid 1 priority 120` → `vrrp vrid 1 preempt-mode timer delay 20` → `vrrp vrid 1 track interface GigabitEthernet0/0/1 reduced 30`；Cisco：`vrrp 1 ip ... / hsrp 1 ip ... / glbp 1 ip ...`。
- **易错点**：原面试只记得名字和「GLBP 可同时转发」，配置与角色（Active/Standby、AVG/AVF）完全答不上。

<a id="q35"></a>
### Q35. STP 中 BPDU 有哪几类？了解 TC 报文（拓扑变化）吗？
**出现场次**：北京华三一面 Q5

**参考答案**：
- **BPDU 类型**：
  1. **配置 BPDU（Configuration BPDU，802.1D）**：根桥每 2s 发出（Hello Time），字段含 Root ID、Root Path Cost、Bridge ID、Port ID、Message Age、Max Age（20s）、Hello（2s）、Forward Delay（15s）。
  2. **TCN BPDU（拓扑变化通知，802.1D）**：非根桥端口 up/down 时向上游根桥逐级发送；根桥收到后回 **TCA 位**（在配置 BPDU 中置位）确认，并在后续配置 BPDU 中置 **TC 标志**持续 Max Age+Forward Delay，让所有交换机把 MAC 表老化时间临时改为 Forward Delay（15s）以快速刷新。
  3. **RST BPDU / MST BPDU（802.1w / 802.1s，版本 3）**：统一类型（MST BPDU），带 Flags（Proposal/Agreement/Role/Learning/Forwarding）与 **TC 标志位**；RSTP 下端口角色（Root/Designated/Alternate/Backup）、状态（Discarding/Learning/Forwarding）、边缘端口、P/A 快速收敛。
- **RSTP 的 TC**：当端口从 Learning 进入 Forwarding 或检测到拓扑变化时，置 TC 标志泛洪 RST BPDU，收到 TC 的交换机立即**快速老化（清空）非边缘端口的 MAC 表项**（比 802.1D 的计时器更快）。
- **其他防环/保护**：BPDU 保护（边缘口收到 BPDU 即 err-disable）、根保护（Root Guard，防次优根）、环路保护、TCN 保护；**环路现象**：广播风暴、MAC 漂移、CPU 高、业务中断。
- **原面试表现**：只记得「STP 防环」，BPDU 分类与 TC 完全没答上，是明显短板。

<a id="q36"></a>
### Q36. 交换机堆叠是什么？目的是什么？有什么风险？
**出现场次**：南京瑞海二面 Q4

**参考答案**：
- **概念**：把多台交换机通过堆叠线/业务口（华为 iStack/CSS、H3C IRF、Cisco StackWise/StackWise Virtual）虚拟成一**台逻辑设备**，统一管理 IP、统一配置、统一转发表。
- **目的/好处**：① 简化管理与运维（一台逻辑设备）；② 端口密度扩展、按需扩容；③ **跨设备链路聚合**（M-LAG/跨框 Eth-Trunk）替代 STP，实现链路全利用和双活；④ 设备级冗余/高可用（主备主控、堆叠成员故障切换）；⑤ 消除二层环路。
- **风险**：堆叠分裂（脑裂）→ 需 **MAD（多主检测）** 机制隔离；升级/重启可能整机业务中断，维护窗口大；堆叠线质量影响稳定；跨机柜部署受线缆距离限制。
- **区别**：堆叠是「横向虚拟化」成一台；VRRP/HSRP 是网关冗余协议；M-LAG 是跨设备聚合（控制面独立）。

<a id="g6"></a>
## 第六组　接入网与应用协议（DHCP / 认证 / 组播 / OLT）

<a id="q37"></a>
### Q37. DHCP 有几个报文？完整交互流程是什么？
**出现场次**：软通动力一面 Q8｜软通动力二面 Q4｜华三售后外包 Q3｜北京华三一面 Q8

**参考答案**：
- **四个核心报文（DORA）**：
  1. **Discover**：客户端广播查找服务器（源 0.0.0.0，目的 255.255.255.255，UDP **67/68**，客户端 68 → 服务器 67）。
  2. **Offer**：服务器从地址池挑一个 IP，广播/单播回复（含 IP、掩码、网关、DNS、租期）。
  3. **Request**：客户端广播正式请求该地址（同时通告选择了哪台服务器，其他服务器释放）。
  4. **ACK**：服务器确认，客户端开始使用并做免费 ARP 冲突检测。
- **其他报文**：**NAK**（拒绝，如地址已失效，客户端重发 Discover）、**Release**（主动释放）、**Decline**（检测到地址冲突拒绝）、**Inform**（只取配置不取地址）。
- **状态**：Init → Selecting → Requesting → Bound → Renewing（T1，租期 50%）→ Rebinding（T2，87.5%）→ Expired。
- **Wireshark 播报**：Discover/Request 为广播（无 IP 时无法单播）；Offer/ACK 视客户端标志位（broadcast flag）与网络而定。
- **原面试表现**：把 Discover 说成 Hello，漏 ACK；记牢 **D-O-R-A 四个词的顺序与作用**。

<a id="q38"></a>
### Q38. DHCP 中继（Relay）与普通 DHCP 有什么区别？中继场景下终端获取不到地址如何排查？
**出现场次**：软通动力一面 Q8｜北京华三一面 Q9

**参考答案**：
- **普通 DHCP 局限**：Discover 是广播，**路由器不转发广播**，因此跨网段需每网段一台服务器。
- **中继原理**：路由器/三层交换机接口配 `dhcp select relay` + `dhcp relay server-ip X`（Cisco：`ip helper-address X`）；收到广播后，把报文**改为单播**发给服务器，并在 **giaddr 字段填入中继接口 IP**；服务器据此判断客户端所在网段、选择对应地址池，回包发给 giaddr，中继再转回客户端。携带 **Option 82** 标识客户端接入位置（VLAN/端口）。
- **区别**：中继后 Discover 由「广播」变「单播」，服务器响应先到中继；报文多了 giaddr/Option82 信息；服务器必须有对应网段地址池和回程路由。
- **拿不到地址排查（分段抓包 + 逐段验证）**：
  1. **客户端侧**：抓包看客户端是否发出 Discover（网卡/链路/VLAN 是否通、终端 DHCP 服务是否启用）；
  2. **接入交换机**：VLAN 划分/Trunk 是否放行、端口是否 up、是否开启了 **DHCP Snooping**（信任口配置错误会丢 Offer/ACK）、端口安全/DAI 是否限制；
  3. **中继/网关设备**：`display dhcp server statistics` / `display dhcp relay`、中继配置（server-ip、源接口）、到 DHCP 服务器的路由是否可达、ACL/防火墙是否放行 UDP 67/68、VRRP 网关与地址池是否匹配；
  4. **服务器侧**：地址池是否有余量、地址段/掩码/网关是否配错、抓包看是否收到 Discover 并发出 Offer；
  5. **回程**：服务器到 giaddr 是否能回包（路由/会话）；确认后逐段对比「抓包在哪一跳断掉」。
- **延伸**：DHCP 冲突/租期、DHCP 中继 Option 82 控制安全。

<a id="q39"></a>
### Q39. 要用认证方式登录交换机/路由器（RADIUS/AAA/SSH）怎么配置？3A 是什么？
**出现场次**：上海耐尔一面 Q7｜软通动力一面 Q7

**参考答案**：
- **3A**：Authentication（身份认证）、Authorization（授权，能做什么/命令级别）、Accounting（计费/审计，记录操作）；常见协议 **RADIUS**（UDP 1812 认证/1813 计费，仅加密密码）、**TACACS+**（TCP 49，整包加密、可分离 3A）；本地用户为本地认证。
- **华为 VRP 关键配置**：
  ```
  aaa
   local-user admin privilege level 15 password irreversible-cipher <pwd>
   local-user admin service-type ssh http terminal
   radius-server template R1
    radius-server shared-key cipher <key>
    radius-server authentication 10.0.0.100 1812
   authentication-scheme SCH
    authentication-mode radius local
  stelnet server enable / ssh server enable
  user-interface vty 0 4
   authentication-mode aaa
   protocol inbound ssh
   user privilege level 15
  ```
  RADIUS 模板还需在 AAA 视图 `domain xxx` 下 `radius-server R1`、在 VTY/域上指定 authentication-scheme。
- **Cisco 关键配置**：`aaa new-model` → `radius-server host 10.0.0.100 key ...` → `aaa authentication login default group radius local` → `aaa authorization exec default group radius local` → `line vty 0 4` → `login authentication default`、`transport input ssh`；`enable secret`、`username admin secret ...`。
- **SSH 原理**：客户端先 TCP 22 连接，服务端发公钥，双方协商会话密钥（DH）加密通道，客户端验证服务端身份后，用密码/公钥做用户认证；替代 Telnet 明文。交换机作为 SSH server 需生成 RSA 密钥对并启用。
- **安全加固**：VTY 限制源地址 ACL、SSH 仅允许 v2、禁用 Telnet、密码复杂度与老化、权限最小化、Console 登录认证、aaa accounting 记录。
- **原面试表现**：只会说「RADIUS 远程认证 + SSH」，写不出任何命令；建议背一个最小可用配置框架。

<a id="q40"></a>
### Q40. PoE 了解吗？接入认证（802.1X）接触过吗？
**出现场次**：软通动力一面 Q7

**参考答案**：
- **PoE（Power over Ethernet）**：通过以太网网线在传输数据的同时供电，由 **PSE**（供电设备：交换机）给 **PD**（受电设备：IP 电话、AP、摄像头、门禁）供电。
- **标准**：IEEE **802.3af**（PoE，PSE 15.4W / PD 12.95W）、**802.3at**（PoE+，PSE 30W / PD 25.5W）、**802.3bt**（PoE++ 60/90W，Type3/4）；非标（被动 PoE）无握手检测。
- **过程**：检测合法 PD → 分级（功率等级）→ 供电 → 监控过载/断开/短路；接口命令行 `poe enable`（默认可能开启）、`poe max-power`、`poe priority`。
- **802.1X**：基于端口的接入控制，角色 Supplicant（客户端）/ Authenticator（交换机）/ Authentication Server（RADIUS）；EAP 报文封装在 EAPoL；认证通过前端口只放行 EAP/EAPoL 流量，通过后授权端口；配合动态 VLAN/ACL。还有 MAC 认证、Portal 认证。
- 未实际接触过 → 面试时如实说「课程学过概念、未做过」并补充上述要点。

<a id="q41"></a>
### Q41. IGMP 的作用是什么？有哪些版本？工作过程如何？
**出现场次**：软通动力一面 Q10

**参考答案**：
- **IGMP（Internet Group Management Protocol）**：**主机与本地路由器之间**的组播成员管理协议，让路由器知道本网段哪些主机加入了某个组播组；**IP 协议号 2**，组播地址 `224.0.0.1`（所有主机）、`224.0.0.2`（所有路由器）。封装在 IP 单播/组播中。
- **版本**：
  - **IGMPv1**：主机主动发 Report，路由器发 Query（60s），存在报告抑制；无离开报文，靠超时（静默 180s）。
  - **IGMPv2**：新增 **Leave Group** 报文；支持 **特定组查询**（最后成员查询）；70s 查询，组超时 260s。
  - **IGMPv3**：支持**源过滤**（INCLUDE/EXCLUDE 模式），报文携带源地址列表，配合 SSM（源特定组播）。
- **报文**：Membership Query（General Query / Group-Specific / Group-and-Source-Specific）、Membership Report（v1/v2）、Leave Group（v2）、v3 Report（含模式与源列表）。
- **二层配套**：**IGMP Snooping** 监听 Report/Query 建立「组播 MAC/组 + 端口」二层转发表，只向成员口转发组播；可选 Proxy；未开时组播在 VLAN 内泛洪。
- **验证**：`display igmp group`、`display igmp interface`、抓包看 Report/Query。

<a id="q42"></a>
### Q42. 组播实验怎么搭建拓扑、怎么模拟？PIM-DM 和 PIM-SM 有什么区别？
**出现场次**：软通动力一面 Q9｜华迅一面 Q2（应用场景）

**参考答案**：
- **拓扑**：EVE-NG 中 5 台路由器串联/环状，每台下挂一台主机（VPC 或 Linux VM 作组播源/接收者）；路由器全部开启组播路由 `multicast routing-enable` / `ip multicast-routing`，接口开 PIM。
- **PIM-DM（密集模式）**：**推模型**，假定所有网段都有接收者 → 先**泛洪**组播 → 无成员处分叉口发 **Prune（剪枝）** → 需要时 **Graft（嫁接）** 恢复；还有 **Assert** 选举断言胜者；适合成员密集、小网络。
- **PIM-SM（稀疏模式）**：**拉模型**，需要核心 **RP（汇聚点）**。接收者加入 → Last-Hop Router 向 RP 发 Join 建立共享树 **RPT (*,G)**；源端第一跳路由器把组播注册到 RP（Register）；流量沿 RP 下发；之后 LHR 可切换到**源树 SPT (S,G)**（SPT 切换）。RP 发现：静态配置、BSR/ Auto-RP；Last-Hop 需知道组播源/RP 地址（IGMPv3/SSM、RP 寻址）。
- **区别**：DM 泛洪剪枝、无 RP、简单但开销大；SM 有 RP、按需加入、适合大网/成员稀疏（Internet 主流），需要防环/SPT 切换。
- **验证**：`display pim neighbor`、`display pim routing-table`、`display igmp group`；抓包看 PIM Hello/Join/Prune（224.0.0.13，IP 协议号 103）、组播报文。

<a id="q43"></a>
### Q43. 从主机点播一个组播节目开始，IGMP、PIM 和组播转发表项是如何配合下发流量的？
**出现场次**：软通动力一面 Q12

**参考答案**：
1. **主机加入**：主机用 IGMP 发 **Membership Report**（加入组 G）；接入路由器（DR/Last-Hop）记录成员，形成 **(*,G)** 组播路由表项（接口列表：下游成员口）。
2. **向 RP 建共享树**：DR 若有到 RP 的路由，发出 **PIM Join（*,G）** 逐跳发向 RP，沿途生成 **(*,G)** 表项（上游口指向 RP，下游口指向接收者）。
3. **源端注册**：组播源持续发包，第一跳路由器（源 DR）把组播包封装在 **PIM Register** 单播报文中发往 RP；RP 解封装并转发，同时向源发 **Join（S,G）** 建立源到 RP 的 SPT。
4. **RP 下发**：流量沿 RP 到接收者的共享树下发；RP 可发 **Register-Stop** 停止注册（当共享树已通）。
5. **SPT 切换**：DR 收到来自 RP 的流量后，可直接向源发 **Join（S,G）**，建立**源树 SPT**，完成后发 Prune 剪掉 (*,G) 上对 RP 的依赖。
6. **RPF 检查**：组播转发必须通过 **RPF（逆向路径转发）** 校验：到达接口是否为去往组播源（S,G）或 RP（*,G）的路由出接口，否则丢弃防环。
7. **组播分发完成**：沿途路由器依据 **(S,G)/(*,G)** 表项向成员口复制转发；离开时主机发 IGMP Leave，最后成员查询无响应则剪枝。
- **记忆**：**IGMP 管「谁来收」，PIM 管「从哪拉」，转发表 (*,G) 指向 RP、(S,G) 指向源**，RPF 防环。

<a id="q44"></a>
### Q44. 组播测试时如何模拟主机加入组播并发送组播流量？为什么用 ping 不行？
**出现场次**：软通动力一面 Q11

**参考答案**：
- **不能 ping 的原因**：ping 是 ICMP Echo（单播/点到点应答模型），**ICMP 没有组播成员加入语义**，主机网卡不会发 IGMP Report，路由器也不会有 (*,G) 表项；部分操作系统/路由器不对组播地址回应 ICMP，路由器也可能不转发/丢弃；因此 ping 组播既不能触发加组，也不能验证组播转发。
- **正确做法**：
  1. **真机/VM 作接收端**：运行程序发 IGMP Report（如 VLC 打开 `udp://@239.x.x.x`、`iperf -u -B 239.x.x.x -c ...` 由接收端加入，或用 `socat` 等组播工具）；抓包确认发出 Report。
  2. **组播源**：发送端用工具持续向组地址发 UDP 流（`iperf -u -c 239.x.x.x -t 60 -b 10M`、VLC 推流、流量测试仪）；
  3. **测试仪/压力测试**：Spirent/Renesas 测试仪模拟 IGMP 主机加入 + 组播流；
  4. **路由器侧模拟**：配置 `igmp static-group`（静态加入）/ PIM 静态 RP 作为临时替代；
  5. **验证**：`display igmp group` 有成员、`display pim routing-table` 有 (*,G)/(S,G)、接收端收流、中间设备抓包；边界：切台/离开（Leave）/源切换/重复加入。
- **面试话术**：「组播测试必须同时模拟**成员的 IGMP 加入**和**源端组播打流**，并定义接收端收流数/丢包/时延以及表项是否正确，ping 只测连通性、不触发组播控制面。」

<a id="q45"></a>
### Q45. OLT / ONU / PON 是什么？接入设备了解多少？
**出现场次**：软通动力二面 Q9｜亚马逊一面 Q2｜华三测试二面 Q4、Q5｜北京华三一面 Q1

**参考答案**：
- **OLT（Optical Line Terminal，光线路终端）**：运营商机房侧的**局端接入设备**（华为 **MA5800/EA5800** 系列等），上联 IP/MPLS 骨干网（GE/10GE/100GE），下联 PON 口经光分路器接多台 ONU；主要功能：把用户数据汇聚上送、业务开通（认证、限速、VLAN 映射、组播、QoS）、管理 ONT。
- **ONU/ONT（光网络单元/终端）**：用户侧设备，也就是平常说的「**光猫**」（ONT 是 ONU 的终端形态）；负责光电转换、把家里的上网/IPTV/电话业务接入。
- **PON（无源光网络）**：ODN 为无源光分配网（单模光纤 + 分光器，1:32/1:64/1:128 分光）。
  - **GPON**：下行 2.5G / 上行 1.25G，GEM 封装、T-CONT/DBA 动态带宽分配；
  - **EPON**：上下行 1.25G 对称，以太帧封装；
  - **XG-PON（10G/2.5G）**、**XGS-PON（10G 对称）**、**50G PON** 为演进。
- **关键概念**：PON 口、上联口、分光器、ONT 配置模板（line/service/traffic profile）、**DBA（动态带宽分配）**、T-CONT、GEM Port、业务虚端口（service-port）、VLAN 映射、认证（SN/MAC 白名单）、组播 VLAN/IGMP。
- **岗位衔接**：在东菀华为外包做 OLT 自动化测试（Python 调测试框架下发配置、校验返回值、打流）；面试时说明「**坑位是 OLT（MA5800）、ONU 是光猫、PON 是 GPON 接入**」并展开到特性测试。

<a id="g7"></a>
## 第七组　网络安全与策略控制

<a id="q46"></a>
### Q46. ACL 有哪些类型？编号范围是多少？只限制源 IP 用哪种？
**出现场次**：南京瑞海二面 Q6｜软通动力一面 Q17

**参考答案**：
- **华为 VRP（常用）**：
  | 类型 | 编号范围 | 匹配条件 |
  |---|---|---|
  | 基本 ACL | **2000–2999** | 仅源 IP 地址（及反掩码） |
  | 高级 ACL | **3000–3999** | 源/目的 IP、协议号（TCP/UDP/ICMP）、源/目的端口、TCP 标志、DSCP 等 |
  | 二层 ACL | 4000–4999 | 源/目的 MAC、以太类型、802.1p |
  | 用户 ACL | 6000–6999 | 结合用户组 |
  | 用户自定义 ACL | 5000–5999 | 自定义规则 |
- **思科 IOS**：标准 ACL **1–99、1300–1999**（只看源 IP，放在靠近目的端）；扩展 ACL **100–199、2000–2699**（源目 IP/协议/端口，放在靠近源端）。
- **只限制源 IP** → 华为基本 ACL（2000 起）/ 思科标准 ACL。
- **匹配规则**：华为 ACL 末尾默认 **permit any**（无匹配则放行）；思科末尾隐含 **deny any**；华为 `rule 5 permit source 10.0.0.0 0.0.0.255`，**序号小的先匹配**（缺省步长 5），也可 `auto` 排序；反掩码（通配符）中 0 表示必须匹配、255 忽略。
- **应用位置**：接口入方向（inbound，靠近源，节省带宽）或出方向（outbound）；也可用于 NAT、路由过滤、PBR、snmp/ssh 访问控制。`display acl 3000` 查看命中计数（`rule ... counting`）。

<a id="q47"></a>
### Q47. ACL 和 route-map（route-policy）的区别及各自应用场景？
**出现场次**：软通动力一面 Q17

**参考答案**：
- **ACL**：纯粹是**匹配工具/条件列表**（permit/deny 源目地址、协议、端口），常用于接口流量过滤（traffic-filter/access-group）、NAT、登录限制、路由过滤（`distribute-list`）、QoS 分类（traffic classifier）。
- **route-map / route-policy**：**匹配 + 动作**（if-match ACL/ip-prefix/community，`set` Local_Pref、MED、next-hop、community、metric、preference），用于**重分发路由时改属性、路由策略过滤、BGP 入出向策略**；每条节点有 permit/deny，末尾默认 deny。
- **配合方式**：ACL 作 route-map 的 `match` 条件；也可以直接用 prefix-list 匹配。ACL 匹配数据面报文；route-policy 主要作用在**控制面路由**（导入/导出/重分发）或 PBR。
- **典型场景**：ACL——限制外网访问内网端口、限制 SSH 来源、NAT 地址转换匹配、接口入向过滤；route-policy——OSPF 重分发只引入某些网段并设 cost/type、BGP 按社区设置 Local_Pref、过滤路由。

<a id="q48"></a>
### Q48. 静态路由、策略路由（PBR）、路由策略（Route-Policy）三者有什么区别？优先级和适用场景？
**出现场次**：软通动力一面 Q18｜华三售后外包 Q7｜北京华三一面 Q7

**参考答案**：
- **静态路由**：管理员手工配 `ip route-static 目的 掩码 下一跳`，属于**路由表**的一部分，按**目的地址最长匹配**转发；适用于小网络、默认路由、末梢、备份浮动静态路由（配 preference）。
- **策略路由（PBR，Policy-Based Routing）**：基于**源地址/目的地址/协议/端口/报文长度/VLAN 等**策略选路，动作 `apply next-hop / apply output-interface`，直接指定转发出口，**优先于路由表**（在接口下 `ip policy-based-route` 生效）。场景：双出口按源网段分流、按业务走不同运营商、整网流量调度、逃生。属于**转发（数据）平面**。
- **路由策略（路由过滤/Route-Policy/Route-Map）**：**本身不直接转发报文**，用于路由协议在重分发/引入/发布/接收时做**过滤和改属性**（set metric/cost/local-pref/community、添加或过滤前缀）；属于**控制平面**。
- **优先级**：数据转发时 **PBR > 路由表（静态/动态都服从）**；路由表中静态与动态靠 **Preference/管理距离 + 度量值** 比较（华为静态默认 60，OSPF 10/150 等；Cisco 静态 1、OSPF 110、EBGP 20、IBGP 200）。
- **一句话**：「PBR 是按策略转发数据，路由策略是管路由怎么选/怎么发，静态路由是按目的转发的基础。」

<a id="q49"></a>
### Q49. 网络安全这块了解多少？防火墙掌握到什么程度？
**出现场次**：南京瑞海一面 Q8｜南京瑞海二面 Q13｜深圳 CA 一面 Q5

**参考答案**：
- **防火墙基础**：**安全域**（Trust 内网 / Untrust 外网 / DMZ 对外服务区 / Local 设备自身）；**安全策略**基于五元组（源/目的 IP、源/目的端口、协议）+ 用户/时间/应用（NGFW）；默认拒绝，显式允许；**会话表**（状态检测，首包建表、后续按表转发）；**NAT**（源 NAT 上网、目的 NAT 发布服务端、双向 NAT）。
- **高可用与可靠性**：双机热备（VRRP/HRP 主备）、上下行双链路、ByPass。
- **攻防面**：IDS（检测，旁路）vs IPS（阻断，串联）；WAF（Web 应用防护）；防病毒/防僵尸网络/抗 DDoS/漏洞扫描；上网行为管理/准入控制（802.1X/NAC）；堡垒机（运维审计）；日志审计（等保要求日志留存 ≥6 个月）。
- **常见安全实践**：网络分区分域（业务/管理/服务器/DMZ/办公隔离，VLAN + ACL 最小权限）、管理面安全（SSH、AAA、ACL 限定源）、关闭多余端口/服务、补丁与基线核查、账号权限最小化、日志审计、备份、等保 2.0 三级（身份鉴别、访问控制、安全审计、入侵防范、数据备份）。
- **面试话术**：承认「主攻路由交换（CCIE 方向），安全是薄弱项」但给出上述结构化认识，并提做过/学过的计划。
- **金融/电力等行业项目**：还会涉及《电力监控系统安全防护规定》「安全分区、网络专用、横向隔离、纵向认证」、等保测评等。

<a id="q50"></a>
### Q50. 机房网络规划：要采购哪些设备、怎么连接？安全方面采购哪些设备？
**出现场次**：深圳 CA 一面 Q2–Q4

**参考答案**：
- **设备采购清单**（按层次）：
  1. **出口/广域网**：出口路由器（双机）、专线/多条运营商链路、VPN 网关；
  2. **边界安全**：防火墙（双机 HA）、IPS/IDS、WAF（对外 Web）、抗 DDoS/流量清洗、上网行为管理、终端准入、堡垒机、日志审计、数据库审计；
  3. **核心与汇聚**：核心交换机 2 台（堆叠/虚拟化/VSU）、汇聚交换机、接入交换机、PoE 交换机（AP/电话/摄像头）；
  4. **无线**：AC + AP（必要时）；**流控/负载均衡**：链路负载/服务器负载均衡；
  5. **服务器区**：服务器、存储（SAN/NAS）、虚拟化服务器、备份设备；**机房配套**：机柜、PDU、UPS、精密空调、动环监控、消防、综合布线（光纤/铜缆）、配线架；
  6. **运维管理**：NMS 网管、监控拨测、跳板机/堡垒机、配置备份、时钟 NTP。
- **连接方式（典型三层架构）**：
  `Internet/专线 → 出口路由器 → 防火墙（HA）→ 核心交换机（双机堆叠/VRRP）→ 汇聚/接入 → 终端`；服务器区/DMZ 挂核心旁独立防火墙安全域；核心与汇聚双上联、跨设备 Eth-Trunk/VRRP；管理 VLAN 独立，监控/运维走带外。
- **安全设备接入方式**：防火墙/IPS 串接（在线阻断），IDS/审计/日志 旁路镜像；WAF 串接或反向代理在 Web 前面；堡垒机旁路旁挂运维区。
- **设计原则**：高可用（无单点：双机、双链路、双电源）、分区隔离（VLAN + ACL + 安全域）、可扩展、标准化、冗余与回程路由一致、地址规划/VLAN 规划预留。
- **原面试表现**：只答「路由器、交换机、服务器、防火墙」，未区分核心/汇聚/接入，未提 DMZ/双机/安全域/堡垒机/审计。

<a id="q51"></a>
### Q51. 客户给你一台服务器，如何帮他做一次安全检测（安全检查/加固）？
**出现场次**：云上艾铂一面 Q6

**参考答案**：
1. **资产与基线核查**：系统版本/内核/补丁；账号与口令策略（多余账号、空口令、root 远程）、sudo 权限、SSH 配置（禁 root 直登、禁密码仅密钥、改端口）、关闭不必要服务与端口、防火墙策略（iptables/firewalld）、SELinux、日志与审计（rsyslog/auditd）、计划任务、文件权限。
2. **漏洞扫描**：用 **Nessus / OpenVAS / 绿盟 RSAS** 等扫描系统漏洞、弱口令、配置缺陷；Web 应用用 AWVS/AppScan 查 SQL 注入/XSS/越权；输出扫描报告并分级（高危/中危/低危）。
3. **木马/后门/异常排查**：`ps`/`top` 看异常进程、`ss`/`netstat` 看异常外连、`crontab`/`/etc/rc.local`、启动项、`last`/`/var/log/secure`/`history`、rootkit 检测（chkrootkit/rkhunter）、文件完整性校验（md5sum/AIDE、`rpm -Va`）。
4. **加固与整改**：补丁升级、弱口令整改、最小权限、服务最小化、配置防火墙策略、日志外发审计、重要文件备份；输出**加固方案 + 复测**。
5. **工具/流程**：资产梳理 → 基线核查 → 漏扫 → 渗透/人工验证 → 风险评估报告 → 加固 → 二次验证；符合客户合规（等保测评）要求。

<a id="g8"></a>
## 第八组　数据中心、云、虚拟化与广域网架构

<a id="q52"></a>
### Q52. 讲一下 Spine-Leaf（叶脊）网络架构？
**出现场次**：南京瑞海二面 Q1

**参考答案**：
- **结构**：两层 Clos 网络——**Spine（脊，核心交换层）**与 **Leaf（叶，接入/服务器层）**；每台 Leaf 与**所有** Spine 互连，**Leaf 之间不互连**；服务器/防火墙接在 Leaf 下联口。
- **转发**：全部走三层路由（Leaf-Spine 之间建立 eBGP/OSPF 邻居），数据包逐跳查路由；利用 **ECMP** 等价多路径把流量哈希分担到多条 Spine 路径，带宽线性扩展、**收敛比设计（1:1 无阻塞）**。
- **为什么无环路**：物理上是全连接但不形成二层环路（三层点对点互联），不需要 STP 阻塞任何端口。
- **Underlay / Overlay**：Underlay = 物理 IP 网络（Leaf-Spine 三层），Overlay = **VXLAN/EVPN**（租户二层/三层虚拟化），Leaf 兼作 VTEP；架构上 **Spine 只管高速转发、Leaf 承载终端/网关/VTEP**。
- **优点**：任意两台服务器间「Leaf→Spine→Leaf」三段固定跳数、可预测低时延；带宽可横向扩容（加 Spine 或加 Leaf）；天然支持虚拟机/容器迁移；故障域清晰。
- **设计要点**：Spine 数量与端口密度决定规模、收敛比计算、路由防环/清晰地址规划、BGP 路由反射/AS 号设计、与防火墙/出口的 Border Leaf。
- **原面试表现**：知道叶脊不相连无环路，但对 ECMP/Underlay/Overlay 未展开。

<a id="q53"></a>
### Q53. Spine-Leaf 更适合东西向还是南北向流量？它与传统三层架构的区别？
**出现场次**：南京瑞海二面 Q2、Q3

**参考答案**：
- **适合东西向流量**：数据中心内部服务器—服务器（虚拟机迁移、分布式存储副本同步、微服务调用、大数据集群、AI 训练/推理东西向），特点是流量大、突发、流量对四驱、矩阵型（any-to-any）。**南北向**是用户/外部进出数据中心，经边界防火墙/负载均衡/出口，Spine-Leaf 仍可承载，但它的核心优势是东西向。
- **传统三层（Access-Access/汇聚-Core）架构**：
  - 三层交换机分层，汇聚/核心层用 STP 生成树防环 → **一半链路被阻塞**，带宽利用率低；
  - 跨设备流量逐层汇聚存在瓶颈、跳数多且不固定；
  - 虚拟机迁移受 VLAN/二层域限制（VLAN 4096 上限），跨三层迁移需大二层技术。
- **对比**：
  | 维度 | 传统三层 | Spine-Leaf |
  |---|---|---|
  | 防环 | STP/RSTP/MSTP 阻塞端口 | 三层路由 + ECMP 全部链路利用 |
  | 流量模型 | 南北向为主（核心)—接入 | 东西向 any-to-any |
  | 带宽扩展 | 上行层层收敛 | 横向加 Spine 线性扩展 |
  | 时延 | 跳数不定、汇聚瓶颈 | 固定三段、可预测 |
  | 虚拟化支持 | VLAN 限制、依赖 VXLAN | 天然 Underlay/Overlay（VXLAN/EVPN）|
- **提醒**：传统三层不是"不用 STP 不行"，而是靠 STP 做无环；Spine-Leaf 用路由替代 STP。

<a id="q54"></a>
### Q54. 虚拟化了解多少？一型虚拟化与二型虚拟化有什么区别？你有没有部署过？
**出现场次**：南京瑞海一面 Q11｜南京瑞海二面 Q7

**参考答案**：
- **Type 1（裸金属）**：Hypervisor 直接跑在硬件上，无需宿主 OS → **ESXi（VMware vSphere）、KVM（Linux 内核模块）、Xen、Hyper-V**；性能好、用于数据中心/云，企业级特性 vMotion/HA/DRS。
- **Type 2（宿主型）**：先装宿主操作系统，Hypervisor 作为应用跑在其上 → **VMware Workstation、VirtualBox、Parallels**；安装简单，用于个人开发测试、性能损耗大、宿主崩溃影响虚拟机。
- **核心概念**：虚拟化资源池（CPU/内存/存储/网络）；CPU 虚拟化需 **Intel VT-x / AMD-V** 硬件辅助；全虚拟化/半虚拟化（virtio 驱动）；虚拟交换机（Linux bridge/OVS/vSwitch）；**vMotion 在线迁移**、HA 高可用、快照、克隆、模板；**虚拟机网络模式**：桥接（与宿主同二层、对外可见）、NAT（共享宿主 IP 出网）、Host-Only（仅宿主通信）、Internal。
- **部署经历（如实）**：只在网上看过/虚拟机上装过桌面虚拟机（VMware Workstation）未在生产服务器装过 ESXi；可以说清「要进 BIOS 开 VT-x、装 ESXi 配管理 IP、vCenter 纳管、创建标准交换机与端口组、上传 ISO 建 VM、装 VMware Tools」。
- **注意**：KVM 严格说属于 Type 1（内核内建 hypervisor，非独立裸机内核），面试可提。

<a id="q55"></a>
### Q55. 存储了解多少？RAID 0/1/4/5/6/10 分别是什么，有什么区别？
**出现场次**：南京瑞海一面 Q10

**参考答案**：
| 级别 | 最少磁盘 | 可用容量 | 容错 | 读写特点 | 场景 |
|---|---|---|---|---|---|
| **RAID 0** | 2 | N | **无**（坏一块全丢） | 并行读写最快 | 临时/缓存，不用于业务数据 |
| **RAID 1** | 2 | N/2 | 1（每组镜像） | 读快、写两份略降 | 系统盘、小容量高可靠 |
| **RAID 4** | 3 | N-1 | 1 | 专用校验盘成为写瓶颈，写慢 | 已被 5 取代 |
| **RAID 5** | 3 | N-1 | 1 | 分布式校验、读快**写惩罚**（每写一次读旧数据+校验+写两次） | 通用业务，成本/可靠性平衡 |
| **RAID 6** | 4 | N-2 | **2**（双校验） | 写惩罚更大、重建安全 | 大容量盘（4TB+）/重要数据 |
| **RAID 10（1+0）** | 4（偶数） | N/2 | 每组镜像各 1（通常 ≤1~2） | 读写最好、成本最高 | 数据库、高 IOPS 业务 |
- **概念**：条带化(striping)、镜像(mirroring)、奇偶校验(parity)、**热备盘（Hot Spare）**、**重建（rebuild）**、写惩罚、阵列卡（硬 RAID）缓存写回与电池保护（BBU）。
- **评价**：RAID ≠ 备份（不能防误删/勒索/整机损坏）；大容量 SATA 盘重建时间长且易再次故障；且读不到「重构」风险 → 业内偏好 RAID6/RAID10。
- **延伸**：分布式存储（Ceph）三副本/EC 纠删码；块/文件/对象存储（SAN/NAS/对象）。

<a id="q56"></a>
### Q56. 数据库了解哪些？关系型数据库如何实现高可用？
**出现场次**：南京瑞海一面 Q12｜南京瑞海二面 Q8（数据库使用程度）

**参考答案**：
- **掌握程度（如实）**：上过 MySQL、PostgreSQL、openGauss 的课程，会基础 SQL 的增删改查、建表/主键外键/索引；毕业设计用 MySQL；没有 DBA 级的运维和调优经验。
- **MySQL 高可用方案**：
  1. **主从复制（异步）**：主库写 binlog → 从库 IO 线程拉取写 relay log → SQL 线程回放；读写分离（ProxySQL/MyCat/ShardingSphere/MaxScale/中间件）。
  2. **半同步复制**：至少一个从库确认落盘才返回事务成功，降低丢数据风险（rpl_semi_sync_master）。
  3. **MHA**：高可用主从管理工具，主库故障自动选新主 + VIP 漂移 + 补偿日志（依赖 MySQL 复制）。
  4. **MGR（MySQL Group Replication）**：基于 Paxos/组通信的单主/多主强一致方案，配合 **MySQL Shell InnoDB Cluster / Router** 实现自动选主、故障切换。
  5. **双主 + Keepalived/VRRP**：互为主从，VIP 漂移；需处理双写冲突/自增 ID 设置。
  6. **云 RDS**：云厂商多可用区主备实例、自动切换。
- **其他数据库**：PostgreSQL 用 WAL 流复制 + Patroni/etcd/repmgr；openGauss 主备/一主多备 + DCF 复制；Oracle RAC 共享存储多实例 / Data Guard 主备。
- **辅助**：备份恢复（mysqldump、XtraBackup、全量+增量）、监控（MGR 状态、复制延迟）、脑裂防护（quorum/仲裁）、故障切换演练、分库分表（ShardingSphere/MyCat）。

<a id="q57"></a>
### Q57. 了解 SDN / SD-Access / SD-WAN / VXLAN 吗？讲讲各自原理和组成。
**出现场次**：南京瑞海一面 Q7

**参考答案**：
- **SDN 核心**：**控制平面与转发平面分离** + 集中控制器 + 可编程接口；三层架构：**应用层**（业务/编排）、**控制层**（控制器，北向 REST API 面向应用，南向 **OpenFlow / NETCONF / OVSDB / BGP-LS / PCEP** 控制设备）、**基础设施层**（交换机/路由器/虚拟交换机执行转发）。
- **VXLAN**：Overlay 技术，把二层以太帧封装进 UDP/IP，**24 位 VNI（可支持 1600 万租户）**、默认目的 UDP 端口 **4789**；端点 **VTEP**（NVE，通常 Leaf/网关）负责封装解封装；**BGP EVPN** 作为控制平面学习 MAC/IP/VTEP 位置、支持租户隔离/虚拟主机迁移；解决 VLAN 4096 限制与二层域跨三层的迁移。
- **SD-Access（Cisco）**：以 **DNA Center** 为中心的网络自动化/策略平台 + **Fabric**（Underlay：IS-IS 三层路由；Overlay：VXLAN）；控制平面用 **LISP**（Map-Resolver/Map-Server + 边界 Leaf）；节点角色：**边缘节点 Edge**（接终端用户）、**边界节点 Border**（对接外部/出口）、**控制节点 Control-Plane**（LISP 映射服务器+Pub/Sub）、**中间节点 Intermediate**（Underlay 转发，可兼作 Border）；**ISE** 做身份认证 + 基于身份的策略（SGT 组标签/安全组网关）；可跨园区有线无线统一 Fabric。
- **SD-WAN**：面向企业广域网的自动化，控制层（vManage/控制器）+ 编排 + **vEdge/cPE**；核心能力：**多链路混合接入**（MPLS、Internet、4G/5G 并存）、**应用识别 + 策略选路**（低时延/丢包自动切换）、**IPsec VPN Overlay 全互联**、零接触部署（ZTP）、集中配置下发、可视 SLA；取代传统静态 MPLS 组网，更适合分支多/云访问。
- **架构价值**：业务意图 → 控制器 → 网络自动下发；降低运维复杂度、端到端策略一致性。
- **原面试表现**：直接答「没学过」，属明显空白；至少要能说出「控制/转发分离、OpenFlow、VXLAN 封装、SD-WAN 多链路选路」等概念。

<a id="q58"></a>
### Q58. 部署一个 MPLS L3VPN 组网要怎么做？涉及哪些技术？
**出现场次**：华三测试二面 Q1

**参考答案**：
- **角色**：**CE**（客户边缘设备，属于客户）、**PE**（运营商边缘，连 CE）、**P**（运营商骨干，只转标签）。
- **核心技术**：
  1. **VRF**：PE 上为每个客户建独立路由表（VRF 名 + RD），隔离地址空间；
  2. **RD**：8 字节（AS:NN 或 IP:NN），给私网前缀加唯一前缀形成 **VPNv4 地址**，用于区分不同客户相同网段；
  3. **RT（Route Target）**：BGP 扩展团体属性，**export RT** 随路由发布、**import RT** 决定接收，控制 VPN 路由的发布/引入（可做 Hub-Spoke、Extranet）；
  4. **MP-BGP**：地址族 **VPNv4**（AFI=1, SAFI=128）在 PE 间传递 VPN 路由 + 私网标签；PE 间 iBGP 全互联/RR；
  5. **MPLS 标签栈**：外层可选（LDP/RSVP-TE/SR 建立的公网标签/Node-SID）用于 PMTU PE→PE，**内层 VPN 标签**（MP-BGP 分配）让出口 PE 识别目标 VRF/CE；
  6. **数据转发**：CE 发普通 IP 包 → 入站 PE 查 VRF 表，压「VPN 标签 + IGP 标签」→ P 按外层标签交换 → 出站 PE 弹外层、按内层 VPN 标签查 VRF → 转发给 CE；
  7. **路由来源**：CE-PE 间用 OSPF（MP-BGP 扩展 community 防环：Domain-ID/Shame-link/DN-bit）、eBGP、静态、RIP；重分发进 VRF；
  8. **LDP 基础**：公网 IGP（OSPF/IS-IS）+ LDP 建立 LSP、ftbid/TTL 等。
- **部署步骤**：配置运营商 IGP + LDP（或 SR）→ PE 上建 VRF、绑定接口 → 配 MP-BGP 邻居、使能 vpnv4 地址族 → 配 VPN 实例与 RT → CE-PE 路由协议互通 → 验证：`display bgp vpnv4 all peer`、`display ip routing-table vpn-instance X`、`display mpls lsp`、ping/抓包看双层标签。
- **延伸**：跨域 Option A/B/C（VRF-to-VRF、MP-BGP 邻居、PE-CE 间）；L2VPN（VPLS/VLL）；Segment Routing MPLS（SR-MPLS）替代 LDP。

<a id="q59"></a>
### Q59. 新进入一个国家（如泰国）做 IDC 机房建设选点，你会从哪些维度考虑？
**出现场次**：白山云一面 Q11、Q12

**参考答案**：
- **网络资源（CDN/IDC 最关键）**：当地运营商（ISP）数量与质量、可用带宽/带宽单价、**IXP（互联网交换中心）**节点与本地互联、**国际出口/海缆登陆站**位置与冗余、光缆路由是否多路径可达、到主要用户群/其他 POP 的 RTT 与时延。
- **电力与可靠性**：市电双路/稳定性和停电频率、**UPS/柴发**配置、电价、扩容余量；自然灾害：**洪水（泰国尤其需关注）、台风、地震、海平面上升**等历史灾害记录、地质条件与海拔。
- **政策法规**：外资准入/牌照限制、土地产权/租赁、数据本地化与跨境数据合规、建设审批、税收与优惠、清关/设备进口。
- **成本**：地价、建设、电力、人力、带宽、机柜租金、TCO；扩张预留空间。
- **运营与配套**：到机场/交通、专业运维人员招聘、上下游网络生态、园区安保/消防合规、温湿度气候对制冷影响（PUE）、是否第三方 IDC 机房（Tier 等级）租用 vs 自建。
- **业务需求**：覆盖人口密度/用户分布、大客户位置、云厂商互联点（云 on-ramp）、回源与源站位置、竞品布局。
- **CDN 选点原则补充**：CDN 节点尽量**靠近终端用户（接入/汇聚附近、人口密集城市）**、靠近本地 ISP 汇聚与 IXP、具备多线接入（电信/联通/移动多个上游）、有足够回源带宽与专线、回源路径可优化；基于调度系统的实时探测（RTT/丢包/可用性）迭代调整节点与权重。
- **信息渠道**：当地运营商/ISP 商务与技术网络部门、IXP/PeeringDB、公开网络地图与数据（Cloudflare Radar、RIPE Atlas、APNIC/BGP 路由数据、Telegraphy/TeleGeography 报告）、驻当地同事/合作伙伴、实测 traceroute/拨测。
- **原面试表现**：只答「交通、电力、自然灾害、当地政策」四点，维度太少且缺网络资源与成本合规。

<a id="q60"></a>
### Q60. 欧洲国家分散、跨国网络不稳定，如何设计一个稳定可靠的欧洲机房架构？你了解欧洲运营商/Vodafone 吗？
**出现场次**：白山云一面 Q15、Q16

**参考答案**：
- **布局原则：多 POP + 核心枢纽**：选网络枢纽城市建核心 POP——**法兰克福（DE-CIX）**、**阿姆斯特丹（AMS-IX）**、**伦敦（LINX）**、**巴黎、都柏林**等，覆盖东南欧/北欧边缘 POP。
- **高可用设计**：
  1. **双核心 + 多边缘**：至少 2 个核心 POP 互为备份，边缘到双核心双上联（DCI 专线/IPLC/MPLS/SD-WAN 隧道）；
  2. **多运营商多线**：每个 POP 接入 ≥2 家主流运营商，不同物理路径、不同上游 AS，BGP 多线 + 健康探测（BFD/合成监控）自动切换；
  3. **云 + 本地**：位在云上/AWS Direct Connect 作为回源/热备；
  4. **overlay**：用 SD-WAN/IPsec 隧道在公网上构建冗余逻辑拓扑，不依赖单线；
  5. **数据合规**：GDPR，跨境传输 SCC/数据分类；敏感日志/回源本地化；架构图要体现冗余与边界安全；
  6. **监控与容灾**：跨 POP 拨测、Anycast DNS、集中 NOC 远程运维、配置备份、演练；成本与人力权衡（不盲目选大国，要 ISP 生态/人口/法规平衡）。
- **欧洲运营商认知（如实）**：Vodafone Group（沃达丰）是欧洲跨国运营商，在英国、德国、意大利、西班牙、葡萄牙、爱尔兰等国运营移动/固网；自建网络 + 部分 MVNO 租用本地网；4G/5G 覆盖**城市好、偏远山区弱**；欧洲另有 DT（德国电信 T-Mobile）、Orange、Telefónica/O2、TIM、Proximus、KPN、Swisscom 等，以及各国光纤/固网（Openreach 等）。
- **原面试表现**：只答「德国法国基础设施好、人力成本不用太考虑」；缺多线冗余、专线互联、合规与监控。

<a id="q61"></a>
### Q61. 全球多机房、用户分散的架构下，日常运营与网络监控体系如何设计？关注哪些监控指标？
**出现场次**：白山云一面 Q17、Q18

**参考答案**：
- **监控体系分层**：
  1. **数据采集**：SNMP（设备 CPU/内存/端口/光功率）、Telemetry（gRPC 高速采集）、NetFlow/sFlow 流量、Syslog、**主动拨测**（从各地节点/探针对目标做 ICMP/TCP/HTTP/DNS/组播探测，合成监控）、日志/指标（Prometheus node_exporter/blackbox_exporter）、智能 ping/测速；
  2. **平台**：Prometheus + Grafana 时序 + 告警（Alertmanager）、Zabbix/Nagios/Cacti、ELK 日志、SolarWinds、云监控；**统一 NMS/CMDB/配置备份**；
  3. **组织**：总部集中 NOC + 区域值班/分级响应，7×24 值班，告警分级（P0 紧急～P4 提示）、去重/抑制/升级路径、SOP、工单与复盘；
  4. **可视化**：全球地图+节点健康、链路 SLA 看板、容量趋势、变更/故障视图、大屏。
- **指标**：
  - **设备/基础**：在线率、CPU/内存/温度、电源/风扇、光功率（RX/TX）、接口 up/down、错包/丢包/CRC、板卡/异常告警、BGP/OSPF 邻居 state、路由数/Flap；
  - **链路/网络质量**：带宽利用率、吞吐、**时延 RTT、抖动、丢包率**、可用性、探测成功率、DNS 解析时延、TCP 建连时延、重传率；
  - **业务/服务**：HTTP 状态码（2xx/4xx/5xx）、首包/下载时延、带宽/命中率/回源率（CDN）、并发连接、证书到期、端口存活；
  - **容量/趋势**：热点/瓶颈、扩容预测、电费 PUE；
  - **SLA**：月可用率 99.9%/99.99%、MTTR/MTTA、告警响应时间。
- **告警治理**：阈值静态 + 同比/环比/动态基线，避免风暴（同源聚合、依赖抑制、维护静默）、根因分析、复盘改进。

<a id="q62"></a>
### Q62. 用过 AWS 或国内云服务吗？云上网络与传统网络有何不同？
**出现场次**：亚马逊（基云数据）一面 Q5

**参考答案**：
- **如实**：个人没用过 AWS 生产服务，只用过 **DigitalOcean** 的 VPS（Droplet）搭过服务，熟悉公网 IP、防火墙/安全组、SSH 登录、Linux 基础；平时用 AWS 文档/白皮书学习。
- **AWS 核心服务**：**EC2**（虚拟机）、**S3**（对象存储）、**VPC**（虚拟私有云：子网、路由表、Internet Gateway、NAT Gateway、安全组 SG、网络 ACL、VPC Peering/Transit Gateway、VPN/Direct Connect）、**ELB/ALB/NLB**、**RDS**、**Route 53**（DNS）、**CloudFront**（CDN）、**IAM**、**EKS/Lambda**。
- **云上网络 vs 物理网络**：
  - 云内网络是 SDN 软件定义：VPC 隔离、路由表、安全组（**有状态**、白名单）与 NACL（无状态）替代部分防火墙；
  - 无物理交换机/路由器可登，排障靠 VPC Flow Logs、CloudWatch、VPC Reachability Analyzer；
  - 多可用区（AZ）/多 Region 设计高可用，跨 AZ 低时延、跨 Region 需专线/隧道；
  - 混合云：Direct Connect/VPN 连 IDC 与 VPC。
- **加分**：有 VPC/安全组/子网/路由表的基本概念，能迁移到云网运维岗位。

<a id="g9"></a>
## 第九组　Linux、Python 与自动化

<a id="q63"></a>
### Q63. 你的 Linux 掌握到什么程度？常用命令有哪些？权限怎么改？
**出现场次**：南京瑞海一面 Q9｜深圳 CA 一面 Q7｜软通动力二面 Q8｜云上艾铂一面 Q1、Q7

**参考答案**：
- **如实定位**：上过 Linux 课程 / 平时用 Linux 虚拟机与服务器，**基础命令和排障熟练，生产级运维深度有限**。
- **常用命令分类**：
  - 文件目录：`ls -la`、`cd`、`pwd`、`mkdir -p`、`cp -r`、`mv`、`rm -rf`（慎）、`touch`、`find`、`locate`；
  - 查看/过滤：`cat`、`less`、`head/tail -f`、`grep -rn`、`wc`、`sort`、`uniq`、`awk`、`sed`、`cut`、`tr`；
  - 磁盘/内存：`df -h`、`du -sh *`、`lsblk`、`fdisk -l`、`free -h`、`mount/umount`；
  - 进程/性能：`ps -ef`、`top/htop`、`kill -9`、`nice`、`lsof`、`uptime`、`vmstat`、`iostat`、`sar`、`dmesg`；
  - 网络：`ip a/ip r`、`ifconfig`、`ping`、`traceroute/mtr`、`ss -tlnp`/`netstat`、`curl/wget`、`ssh/scp`、`telnet/nc`、`tcpdump`、`ethtool`、`arp`；
  - 用户权限：`useradd/usermod/passwd`、`groupadd`、`su/sudo`、`chmod/chown/chgrp`、`umask`、`id/who/w/last`；
  - 服务/日志：`systemctl start/status/enable`、`journalctl -u`、`/var/log/messages|secure|dmesg`、`crontab -e`、`tar -zcvf/-zxvf`、`date/hostnamectl`、`vi/vim`。
- **权限**：`chmod` 数字（r=4 w=2 x=1：`755` 目录/脚本、`644` 普通文件、`600` 密钥、`700` 私密目录）或符号（`u+x,g-w,o-r`）；`chown user:group file`、`chgrp`；特殊位：SUID(4) 以属主身份执行（如 passwd）、SGID(2) 继承属组、Sticky(1) 目录内仅属主可删（/tmp）；root 的 umask 022、普通 002。
- **面试注意**：别只说 `ls/cd`，按「查看—过滤—问题定位」讲一条链（如排查磁盘满：`df -h` → `du -sh /*` → `find` 大文件 → `lsof | grep deleted` 看已删未释放）。

<a id="q64"></a>
### Q64. df / free 是干什么的？如何查看每个文件夹占用磁盘大小、找出大文件并用 shell 脚本清理？
**出现场次**：云上艾铂一面 Q1、Q7

**参考答案**：
- **df -h**：按文件系统看**已用/可用/挂载点**（磁盘空间）；`df -i` 看 **inode** 是否耗尽（有空间但无法创建文件）。
- **du -sh /path**：统计**目录/文件实际占用**；`du -sh /* 2>/dev/null | sort -rh | head -20` 找顶层大户；`du -ah /path | sort -rh | head -30` 找大文件。
- **free -h**：看物理内存、已用、buff/cache、available、swap；`free -m` 以 MB。
- **大文件查找**：`find / -xdev -type f -size +200M -exec ls -lh {} \; 2>/dev/null`（按大小、`-mtime +30` 按时间）。
- **Shell 脚本清理（安全写法：先列出→确认→再删）**：
  ```bash
  #!/bin/bash
  LOG_DIR="/var/log"
  find "$LOG_DIR" -type f -name "*.log*" -size +100M -mtime +7 -print > /tmp/bigfiles.txt
  # 先人工确认 /tmp/bigfiles.txt，再执行删除；优先清空而不是删除正在写入的日志
  cat /tmp/bigfiles.txt | while read -r f; do : > "$f"; done
  # 或删除：xargs -r rm -f < /tmp/bigfiles.txt
  ```
  也可用 `logrotate` 做正规日志轮转。**注意**：已删除但进程仍占用的文件 `lsof +L1` 找到后需重启/重开文件释放空间；不要直接 `rm -rf` 生产文件。
- **原面试表现**：能说出 df/free 用途，但脚本与大文件排序要能当场写出来。

<a id="q65"></a>
### Q65. 你对 Linux 服务器的硬件了解吗？服务器由哪些硬件组成、如何查看？
**出现场次**：云上艾铂一面 Q11

**参考答案**：
- **组成**：**CPU**（路数×核数，Intel Xeon/AMD EPYC/鲲鹏/海光）、**内存**（DIMM、通道、ECC）、**硬盘/SSD**（SAS/SATA/NVMe，热插拔）、**RAID 卡**（带缓存/BBU）、**网卡**（1GE/10GE/25GE/100GE 电口/光口、多口、网卡聚合）、**主板/PCIe**、**BMC/带外管理口（IPMI/iDRAC/iLO/iBMC）**、**电源（冗余 1+1）**、**风扇与散热**、机箱/背板；外接 SAN/NAS。
- **查看命令**：
  - CPU：`lscpu`、`cat /proc/cpuinfo`、`dmidecode -t processor`；
  - 内存：`free -h`、`cat /proc/meminfo`、`dmidecode -t memory`（槽位/容量/速率）；
  - 磁盘：`lsblk`、`fdisk -l`、`df -h`、`lsblk -d -o NAME,SIZE,ROTA,MODEL`、`smartctl -a /dev/sda`（SMART 健康）、`cat /proc/mdstat`；
  - RAID 卡：`lspci | grep -i raid`、厂商工具 `storcli64 /c0 show`（LSI/Broadcom）、`MegaCli -PDList`；
  - 网卡：`ip -br link`、`ethtool eth0`（速率/双工/链路）、`lspci | grep -i eth`；
  - 主板/BIOS：`dmidecode -t system/baseboard/bios`；
  - 温度/电源/风扇/传感器：`ipmitool sdr`、`ipmitool sensor`；
  - 硬件错误：`dmesg -T | grep -i error`、`sel`/`ipmitool sel list`。
- **服务器硬件常见故障现象**：内存 ECC 报错（MCE）、硬盘掉线/SMART 报错/RAID 降级、电源告警、风扇故障、网卡链路/丢包、CPU 温度过高降频。
- **加分**：说过自己装过电脑、对硬件结构和排障（内存/硬盘定位）比较熟。

<a id="q66"></a>
### Q66. 用户无法登录服务器怎么排查？如果连 ping 都不通呢？Linux 怎么配置网络？
**出现场次**：云上艾铂一面 Q10｜前辈交流 H Q6（Linux 配网）

**参考答案**：
- **能 ping 通但登录不了（SSH 故障）**：
  1. 服务：`systemctl status sshd`、`ss -tlnp | grep 22` 是否监听、端口是否被改；
  2. 防火墙/安全组：`iptables -L -n`、`firewall-cmd --list-all`、cloud security group 放行 22；
  3. 账号：`id user` 是否存在、`passwd -S` 是否锁定/过期（`chage -l`）、PAM 锁定（`faillock`/`pam_tally2`）、shell 是否 `/sbin/nologin`；
  4. SSH 配置：`PermitRootLogin`、`AllowUsers/DenyUsers`、`PasswordAuthentication`、密钥权限 `~/.ssh` 700、`authorized_keys` 600、hosts.deny/allow、`MaxAuthTries`；
  5. 资源：磁盘满 `df -h`/inode `df -i`（无法写会话）、内存/进程数耗尽 `free`/`ps`、CPU 100%、`ulimit`；
  6. 日志：`/var/log/secure`（RHEL）/`/var/log/auth.log`（Ubuntu）、`journalctl -u sshd`、`last`；抓包 `tcpdump port 22` 看是否到达/三次握手。
  7. SELinux 拦截端口、`sshd -t` 配置检查。
- **连 ping 都不通**：
  1. 本机：`ip a` 网卡 up/有 IP、`ip r` 默认网关是否正确、`ip neigh`/`arping` 网关 MAC 是否解析；
  2. 本机防火墙/安全组是否禁 ICMP（可能禁 ping 但业务通，用 `nc -zv ip 22`/`telnet` 验证）；
  3. 链路：网卡灯/速率、交换机端口、VLAN、光模块、线缆；物理/虚拟网络模式（NAT/桥接选错）；
  4. 中间网络：`traceroute/mtr` 看在哪一跳断、路由表/ACL/策略路由、NAT、双出口回程路由不对称；
  5. 目标主机是否宕机/关机、网卡 down、IP 冲突、ARP 欺骗；MTU 问题（小包通大包不通用 `ping -f -s 1472`）；云上 VPC 路由表/安全组/NACL。
- **Linux 配网**：
  - 临时：`ip addr add 192.168.1.10/24 dev eth0`、`ip link set eth0 up`、`ip route add default via 192.168.1.1`、`echo nameserver 8.8.8.8 >> /etc/resolv.conf`（重启失效）。
  - 永久：RHEL/CentOS `/etc/sysconfig/network-scripts/ifcfg-eth0`（BOOTPROTO=static、IPADDR、NETMASK/PREFIX、GATEWAY、DNS1、ONBOOT=yes）或 `nmcli con mod ... ipv4.addresses ...`；Ubuntu `/etc/netplan/01-netcfg.yaml`（`netplan apply`）；改主机名 `hostnamectl set-hostname`；/etc/hosts。
  - 验证：`ip a`、`ip r`、`ping`、`ss`、`curl`；虚拟机网络模式：**NAT**（借宿主上网）、**桥接**（同二层、对外直连）、**仅主机**、内部网络。

<a id="q67"></a>
### Q67. 你的 Python 能力如何？用 Python 在网络工程/测试中能做什么？
**出现场次**：软通动力一面 Q19｜软通动力二面 Q1｜软通动力三面 Q1｜深圳 CA 一面 Q6｜华三测试二面 Q15

**参考答案**：
- **如实**：学过 Java/C++/Python（主语言 Java 偏开发）；Python 做过 **numpy/pandas 数据分析**，能写基础语法、函数、类、文件/异常处理、subprocess/requests；未独立做过完整软件项目。
- **网络工程/运维/测试用途**：
  1. **设备自动化**：`Paramiko`（SSH）、`Netmiko`（多厂商封装）、`NAPALM`、`Scrapli` 登录设备批量下发/采集配置；`Nornir` 并发编排；`Telnetlib`（老设备）。
  2. **模板化配置**：`Jinja2` 模板 + YAML/CSV 数据生成配置。
  3. **回显解析**：`TextFSM`/`Genie`/正则解析 `display` 输出结构化数据。
  4. **现代接口**：`NETCONF/YANG`（ncclient）、`RESTCONF/gRPC`、`requests` 调用控制器/云 API。
  5. **测试框架**：`pytest`/`unittest` 组织用例、参数化、断言、`pyATS/Genie` 做网络设备测试、连接测试仪 API 打流。
  6. **运维工具**：`socket`/`scapy` 构造发包、`pexpect`、`psutil` 采集系统指标、`pandas` 分析测试数据、定时任务/Flask 简易平台。
- **话术**：能把「会语法」落到「登录设备批量执行 + 解析 + 断言」的实际场景；也如实说数据分析与自动化测试脚本的差别（会调用封装接口写业务脚本，弱在框架设计与底层库开发）。

<a id="q68"></a>
### Q68. 自动化测试框架 AW / SAW 是什么关系？你如何开发一条脚本？
**出现场次**：华三测试二面 Q7、Q8、Q16｜华三测试一面 Q1、Q5

**参考答案**：
- **分层**：底层用例/公共库 → **AW（Atomic Work，原子操作/关键字）**：框架提供的**最小可复用操作单元**，通常一个 AW 对应一条/一组设备 CLI、XML config 下发或一个检查动作（如「创建 VLAN」「创建流量模板」「查询单板状态」）；**SAW（Service/Service-level Atomic Work）**：把多个 AW 按业务流程**组合封装**成业务级步骤（如「创建 QoS 限速业务流」）。用例脚本（Python）通过调用 SAW/AW + 数据驱动完成测试步骤与断言。
- **关系**：AW 是积木，SAW 是预制组件，Test Case 是成品；AW 由框架/开发团队封装（对设备接口），测试人员写脚本时优先调 SAW，细粒度操作用 AW；好处：复用、屏蔽设备命令差异、降低用例门槛，坏处：封装变更需维护、对特性实现理解要求高（否则只会在上层调用）。
- **脚本开发流程（以 QoS 限速为例）**：
  1. 读需求/规格（例如规格 512 个模板上限、限速带宽精度）；
  2. 设计用例：前置清理环境 → 配置流量模板/QoS 策略 → 业务口绑定/打流 → 读取设备返回值/告警/单板状态 → 打流仪统计（丢包/转发率/时延）→ 断言预期 → 清理残留、恢复环境；
  3. 用 Python 调用 AW/SAW 下发 config（XML 报文）、`assert` 判断返回值/预期错误码/统计数据、记录日志、超时重试；
  4. 跑门禁、提交、问题提单。
- **面试提醒**：原面试承认「AI 生成的脚本自己没细看、用例点可能不全」，这里要能讲出**自己设计断言和预期**的例子（例如 512/513 边界、General Error vs 达上限错误码）。

<a id="q69"></a>
### Q69. 现在有 AI 辅助写脚本，为什么还要人工把关？如何核对 AI 生成的脚本？AI 对网络工程师的影响？
**出现场次**：华三测试二面 Q9、Q10｜白山云一面 Q3｜亚马逊一面 Q6

**参考答案**：
- **为什么要人**：① **环境依赖**（组网、单板、光模块、版本）AI 不懂现场；② **用例点覆盖** AI 容易遗漏/跳过断言；③ **质量与规范**（门禁、命名、清理残留、异常处理、兼容性）；④ **责任**：提交上线/提单由人负责；⑤ AI 可能"幻觉"编造命令/接口。
- **核对流程**：AI 生成 → 人工逐段 Review（步骤、断言、边界、清理）→ 调试运行看日志 → 对着需求/规格逐条核对测试点 → 门禁/流水线检查 → 修改变量/命名符合规范 → 提交；记录常用提示词模板、把框架接口文档喂给 AI 提效。
- **现状（如实）**：AI 生成的脚本几乎都要人调几遍、过门禁还返工；常见问题是不符合规范、漏测试点、清理不完整、对设备命令兼容性考虑不足；对「AI 写的脚本调不过就跳过/重新生成」的习惯要反思（掩盖缺陷）。
- **AI 对网工影响（白山云）**：
  - AI 辅助排错、配置生成、文档查询、脚本开发，提高效率；但厂商内部模型多限于自家设备/形态，**多厂商异构网络、复杂故障隔离、现场变更/组网设计仍需工程师**；
  - 未来网工要有 **排错方法论 + 协议原理 + 自动化/脚本能力 + 业务理解**，用 AI 写代码/工具把自己变成"会用工具的工程师"；
  - 低阶重复工作（简单配置、模板化脚本、基础值守）最容易被替代，反过来也要求更强的问题定义与验证能力。

<a id="g10"></a>
## 第十组　网络测试专项（QoS / 用例设计 / 缺陷）

<a id="q70"></a>
### Q70. 你了解测试的基本流程吗？网络测试岗位具体做什么？
**出现场次**：软通动力三面 Q8｜华三测试一面 Q10

**参考答案**：
- **标准测试流程**：需求分析 → 测试计划/方案（范围、策略、环境、进度、风险）→ **测试用例设计**（功能、性能、可靠性、规格边界、异常、兼容性、安全）→ 用例评审 → 环境搭建（拓扑、版本、单板、测试仪）→ 测试执行 & 缺陷管理（提交→跟踪→回归→关闭）→ 测试报告 & 准出评审。
- **网络设备测试岗日常**：
  1. **功能测试**：协议特性/命令/业务是否按规格工作（如 VLAN、LACP、QoS、组播、OSPF）；
  2. **规格/边界测试**：最大数量（VLAN、AC、模板、聚合组）、最大规格值+1 行为、边界组合；
  3. **异常/可靠性测试**：单板复位、主备倒换、断电/重启、插拔模块、业务流量冲击、长时间稳定性（老化）、倒换丢包；
  4. **性能测试**：吞吐/时延/丢包/背靠背帧、打流仪（TestCenter/Spirent）流量模型、线速转发；
  5. **自动化测试**：Python + 框架写脚本重复执行、断言、回归；
  6. **缺陷管理**：提单（描述、步骤、预期/实际、版本、现象、日志）、定级（致命/严重/一般/提示）、跟踪修复、回归验证、关闭；
  7. **组网复现/客户问题单**：搭拓扑复现、抓包定位，与开发/客户沟通。
- **缺陷要素**：标题清晰可搜索、环境（版本/单板/组网）、操作步骤、期望结果、实际结果、复现率、附件（日志/抓包/截图）、严重级别。
- **原面试表现**：软通三面直接答「不了解标准测试流程」，需补上。

<a id="q71"></a>
### Q71. 功能测试用例怎么设计？请讲一个完整的用例执行过程（下发配置或流量、验证、恢复）。
**出现场次**：华三测试一面 Q10

**参考答案**：
- **设计方法**：**等价类划分**（有效/无效类）、**边界值分析**（上限、上限+1、0、1、最小/最大/超长）、**场景法**（主流程/异常分支）、**判定表/因果图**（多条件组合）、**错误推测**（非法命令、参数越界、无权限、断链、重启、并发）、正交/组合测试、状态迁移。
- **完整用例结构**：用例编号、标题、优先级、前置条件/组网、测试步骤（含具体命令）、测试数据、预期结果、实际结果、结论、备注/清理。
- **示例（QoS 限速模板）**：
  1. **前置**：设备版本、单板在位、端口 up、清空旧配置、验证无残留；
  2. **下发**：按规格创建流量模板/策略（合法值、边界值 512）；
  3. **验证**：返回值/配置生效、`display` 检查对象数与参数；打流验证速率（80% 限速输入 100% 流量的通过率/丢包/时延）；越界（第 513 个）应返回正确错误提示；检查单板状态/告警/日志无异常；
  4. **异常**：单板复位/主备倒换后配置是否恢复、业务是否正常；
  5. **恢复**：删除配置、确认无残留、释放测试仪与组网。
- **断言设计（限速 80% 打 100%）**：预期输出速率 ≈ CIR×80%（考虑允差如 ±5%）；超出部分被丢弃或降速（绿色=通过、黄/红=丢弃策略）；**从测试仪统计口读实际转发速率/丢包数/时延，与预期区间比较**，不是只看脚本无报错；允差、测试时间（稳定后采样）、预热、多次取均值；需区分丢包是拥塞丢弃还是错误丢弃。
- **原面试表现**：承认功能用例没完整独立执行过、脚本靠 AI，需补齐「预期—测量—判定—恢复」闭环。

<a id="q72"></a>
### Q72. QoS 是什么？包含哪些功能？PQ 与 WRR 有何区别，如何部署？
**出现场次**：华三测试一面 Q2、Q3｜华三测试二面 Q17

**参考答案**：
- **QoS（服务质量）**：在有限带宽下，对不同业务流量按**分类与标记、队列调度、限速整形、拥塞避免**等机制区别对待，保障关键业务（低时延/低丢包/保证带宽）。
- **核心组件**：
  1. **流分类与标记**：ACL/五元组/DSCP/802.1p 识别业务，重标记 DSCP/CoS；MQC（**traffic classifier → traffic behavior → traffic policy**；华为/H3C）。
  2. **流量监管/整形**：CAR（限速，超额丢弃）、GTS/整形（缓存超额，平滑发送）；令牌桶算法。
  3. **队列调度**：FIFO、**PQ（严格优先级，SP）**、**WRR（加权轮询）**、**DRR**、WFQ、**SP+WRR 混合**。
  4. **拥塞避免**：尾丢弃、RED/WRED（加权随机早期检测，提前随机丢低优先级报文，避免 TCP 全局同步）。
  5. **资源预留/呼叫准入**（语音）、**负载均衡/链路带宽**、MPLS DiffServ、园区/数据中心 QoS。
- **PQ vs WRR**：
  | 维度 | PQ（SP 严格优先级） | WRR（加权轮询） |
  |---|---|---|
  | 机制 | 严格按优先级：高队列非空时一直先调度高队列 | 按权重轮流给每个队列分配调度机会 |
  | 时延 | 高优先级业务时延低、抖动小 | 各队列按权重分享带宽，无绝对时延保证 |
  | 缺点 | 低优先级队列可能**饿死** | 高优先级得不到绝对优先（但按权重可给更高份额） |
  | 适用 | 语音、信令等时延敏感 | 能接受一定时延的多业务按比例分配 |
- **部署**：**SP+WRR** 结合——语音队列用 SP、其余队列按权重 WRR；华为/H3C 在接口/端口组上 `qos wrr`、`qos sp` 绑定；先做信任/分类（信任 DSCP/接口 default），再配置队列权重与调度模式（`queue 0 to 7`），最后 MQC 把业务映射进队列，用 `display qos queue statistics`/打流验证。
- **原面试表现**：只答「限速、拥塞时丢弃」，PQ/WRR 没答上（且简历写了），是重点补强项。

<a id="q73"></a>
### Q73. 什么是 CAR / 双速三色桶（trTCM）？如何判定报文颜色？
**出现场次**：华三测试一面 Q4｜华三测试二面 Q21

**参考答案**：
- **CAR（Committed Access Rate，承诺访问速率）**：流量监管（Traffic Policing），基于**令牌桶**对接口入/出方向流量限速，超出（红）丢弃或重标记；区别**整形（Shaping）**：超额缓存排队而非丢。
- **单速三色 srTCM（RFC 2697）**：两个桶 **C 桶（CBS）/E 桶（EBS）**，参数 CIR、CBS、EBS；报文先按 C 桶→E 桶判定：绿（≤CBS）、黄（超出 C 桶但在 E 桶内）、红（超出）；对应动作 pass/重标记/丢弃。
- **双速三色 trTCM（RFC 2698）**：两个桶 **C 桶（CBS）/ P 桶（PBS）**，参数 **CIR、PIR、CBS、PBS**，**先判 P 桶（峰值）再判 C 桶**：
  1. 报文到达，若 **P 桶令牌不足（B < Bp）** → **红**（超出 PIR，丢弃）；
  2. 否则先扣 P 桶，再判：若 **C 桶不足（B < Bc）** → **黄**（在 PIR 与 CIR 之间，可降优先级/重标记/丢弃）；
  3. 否则（C 桶足）→ **绿**（在 CIR 内，通过）。
  - 桶更新速率：P 桶注入 PIR、C 桶注入 CIR；C 桶有余可溢出到 P 桶（RFC 版本不同，华为的 trTCM: C 桶满时溢出至 P 桶——面试按"先 P 后 C"口诀即可）。
- **判定口诀**：**双速三色：先看 P（峰）再看 C（承诺），P 桶不够=红，C 桶不够=黄，都够=绿**；单速三色：先 C 后 E（超额桶）。
- **简历提醒**：原面试简历写了 CAR/WRR/双速三色桶却没掌握，被当场追问；**写了就要会**，不熟别写。

<a id="q74"></a>
### Q74. 讲讲你做的 QoS 限速自动化项目：脚本怎么下发、怎么判断用例通过、有没有打流验证？
**出现场次**：华三测试一面 Q1、Q5、Q6

**参考答案**：
- **背景**：运营商 OLT 设备（MA5800）测试，QoS 限速特性；通过自动化框架（Python，封装 AW/SAW）向设备下发 **XML/config 报文** 创建流量模板、策略等对象直到规格上限，验证边界与异常；负责脚本开发（新人多为较简单用例，难用例由资深/甲方人员编写），发现问题提单，没问题脚本纳入版本复用。
- **脚本结构**：读用例数据（模板参数/带宽）→ 调 AW/SAW 逐条创建配置 → 每步校验返回值（成功/预期错误码）→ 达到规格上限后再建应失败并返回正确提示 → 检查单板/告警日志 → 清理。
- **是否打流**：不涉及打流的用例仅验证配置面（对象数、返回值、单板复位等）；涉及转发面的用例会用 Python（如调用测试仪 API/封装）**打流**，读测试仪统计判断丢包/速率。**诚实**：自己作为新人写的多为简单配置/边界脚本，打流用例原来没深入写。
- **如何判断通过**：除了「命令没报错」，应看预期返回值/错误码、配置表项、告警状态；**数据面要看打流仪结果与预期带宽区间、丢包、时延、是否误丢**；断言不是只 pass 就行。
- **薄弱点反思**：曾承认「AI 生成的脚本没仔细看，只看大体 pass 就提交」「用例点太多来不及」→ 面试要能说清自己怎么验证关键测试点（上限、边界、错误码、单板异常、流量数据）。

<a id="q75"></a>
### Q75. 从测试角度，LACP 链路聚合要测哪些东西？
**出现场次**：华三测试一面 Q9｜华三测试二面 Q5

**参考答案**：
- **功能类**：LACP 报文（LACPDU）正常交互、两端 active/passive 组合、成员口正常加入 Selected、聚合组带宽叠加、**负载分担**（不同流量模型/哈希，观察各成员链路流量分布）、成员的增删（热插拔/配置切换 Unselected）。
- **规格/边界**：最大聚合组数、每组最大成员数、超出规格报错；成员速率/双工/自协商组合、不同速率混插能否聚合（应不能/协商行为）。
- **异常/可靠性**：成员链路断一条流量切换（收敛时间、是否丢包/断流）、主备倒换/单板复位/设备重启后聚合恢复、LACP 报文丢失（超时后成员退出）、两端配置不一致（VLAN/速率/MTU）时端口保持 Unselected 不应误转发、单通/线路误码。
- **安全/兼容**：与 Peer 设备不同厂商互通、手工模式 vs LACP 模式混配行为、LACP 报文上送 CPU/限速（防攻击）、跨设备聚合（M-LAG/堆叠）场景。
- **性能**：聚合后吞吐/线速、时延、多条链路的 ECMP/HASH 效果、长时间稳定性。
- **断言**：`display eth-trunk` Selected/Unselected 状态、`display lacp statistics`、抓包 LACPDU、打流丢包率、倒换时间门限。

<a id="q76"></a>
### Q76. 你工作中发现过什么缺陷（问题）？QoS 模板达到规格上限返回 General Error 怎么回事？
**出现场次**：华三测试二面 Q16

**参考答案**：
- **问题描述**：创建 QoS 流量模板，规格上限为 **512**；创建第 1~512 个成功，创建**第 513 个**时设备返回 **General Error**（通用错误），而规格定义应返回「**达到规格上限**」的明确提示。
- **分析/定位**：不是脚本问题，是软件**错误码处理缺陷**（超出规格未返回专用错误码/提示）；属于**规格边界+异常处理**的测试点；根因可能是新版本/特定单板未走规格检查逻辑，或错误码映射缺失。
- **处理**：提交缺陷单（复现步骤、版本、单板、返回值对比、日志）→ 跟踪开发修复（修复应返回正确错误码并能正常删除/释放）→ 回归验证 512/513 边界及资源释放。
- **影响与定级**：虽然不影响功能，但属于**错误提示不友好/接口契约不符**，影响自动化脚本断言与用户排障；一般缺陷/建议级，但自动化依赖错误码必须提。
- **答题延伸**：说出日常缺陷频率（约一个月 1 个）少的原因是多是简单用例 + 漏测；表态度：以后要提高用例覆盖和断言质量。
- **补一个「困难/隐蔽问题」例子（华三二面 Q12/Q13、白山云 Q2）**：如「新员工配自动化环境无文档，用 3 天查内部网站/与同事协作配通」「ONT 上线失败是流量模板没建好/设备重启后配置丢失/残留配置未清理」；要讲清**现象→排查→根因→解决→预防**闭环。

<a id="q77"></a>
### Q77. 你一天能开发多少脚本？效率受什么影响？自动化测试如何保证覆盖率？
**出现场次**：华三测试二面 Q14、Q13｜华三测试一面 Q10

**参考答案**：
- **效率（如实）**：初期简单脚本一天 3~4 个；后期一个脚本十几个步骤，一天 1~2 个，一周 5~6 个；受**用例长度、环境依赖（单/双 OLT、特殊单板、100G 光模块、光模块/组网是否具备）、版本 bug 阻塞**影响。
- **提升方式**：复用 AW/SAW 与公共步骤、参数化/模板化、AI 辅助生成初稿、提前并行申请环境、失败用例合理标记（不能直接跳过掩盖缺陷）、环境池化。
- **覆盖率**：从需求/规格拆测试点（配置面、转发面、异常、边界、可靠性），用例评审对照规格矩阵 tracking 覆盖；自动化回归 + 手工探索互补；用缺陷反推遗漏用例。

<a id="g11"></a>
## 第十一组　故障排查与场景设计

<a id="q78"></a>
### Q78. 某机房反馈网络抖动、不稳定，你的排查思路是什么？
**出现场次**：白山云一面 Q4｜北京华三二面（延伸）

**参考答案**（分层 + 由易到难）：
1. **确认现象与范围**：哪些业务/网段/时间段？抖动是**时延抖动、丢包、还是吞吐下降**？单点还是全局？有变更吗（最近割接/新业务/环路风险）；用 ping/mtr/长时丢包统计、打流仪/拨测量化（丢包率、时延抖动、错包 CRC）。
2. **物理/硬件层**：接口错包（CRC/超长/超短/冲突）、光功率（RX 弱/过载）、光模块/光纤/网线、端口协商（速率/双工不匹配 → 半双工冲突）、板卡/电源/风扇/温度、CPU 高（中断/协议报文冲击）。
3. **二层**：**环路/广播风暴**（MAC 漂移、端口流量异常、STP 拓扑变化/TC 频繁）、VLAN 配置、MAC 老化异常、未知单播泛洪、链路聚合成员抖动/哈希不均、MTU 不一致。
4. **三层**：路由协议震荡（OSPF/BGP flap、邻居复位、CPU）、路由环路/次优/不对称路由、ECMP 某条路径故障、ARP 异常/网关切换（VRRP 抢占）、ACL/策略误匹配、NAT 会话表满。
5. **承载与上层**：带宽利用率/突发拥塞（QoS 队列丢包、限速、队列饿死/缓存溢出）、运营商线路丢包（分段 ping/traceroute 定位跳）、TCP 重传/连接数、服务器/应用自身（CPU/GC、磁盘 IO、网卡队列/offload、DNS 慢）。
6. **手段**：分段拨测（各跳 RTT/丢包）、镜像抓包（看重传/乱序/错包）、设备日志/告警、`display` 统计前后对比、接口计数器增长速率、端口镜像/NetFlow；变更回溯；替换法。
- **原面试表现**：只答「硬件→环路→MAC 漂移」三条，缺少"先量化范围、分段定位、抓包"的方法论。

<a id="q79"></a>
### Q79. 环路你会怎么排查？环路一般有什么现象？
**出现场次**：白山云一面 Q9、Q10

**参考答案**：
- **典型现象**：
  1. **广播风暴**：广播/未知单播/组播帧数暴涨（可接近线速），交换机 CPU 飙升（协议报文中断/网关不可达）；
  2. **MAC 地址漂移（MAC Flapping）**：同一 MAC 在多个端口间反复学习，日志告警；
  3. **端口流量/利用率异常高**（入>出或双高）、大量丢包、时延急剧上升；
  4. **业务大面积中断**、登录设备卡顿、SSH 掉线、ping 丢包/时延大；
  5. **STP 拓扑变化频繁**（TC 报文多的日志）；ARP 异常/网关劫持。
- **排查**：
  1. 看设备日志/告警中的 MAC 漂移、STP TC；
  2. `display cpu-usage`、`display interface brief`/`display interface` 找流量突增口和错包；
  3. `display mac-address` 找漂移 MAC，定位到端口；
  4. 抓包看广播风暴比例（ARP 请求、未知单播）；
  5. **分段隔离法**：依次 shutdown 可疑端口/拔线/断开下联，看风暴是否消失，缩小范围（逐段排障）；
  6. 检查 **STP/RSTP/MSTP** 是否启用、是否根桥规划合理、边缘端口（edged-port）错误接入设备、BPDU Protect、端口加入聚合/是否漏配 trunk 放行；
  7. 查 **二层/三层环路外**：路由环路（OSPF/BGP 配置/重分发、策略路由指向）会造成 TTL 耗尽/丢包，看 `tracert` 在某几跳循环、TTL exceeded。
- **预防**：STP + 边缘端口 BPDU 保护、广播风暴抑制（storm-control）、环路检测/Loopback Detection、规范 VLAN、冗余用堆叠/M-LAG；**三层路由协议正常收敛本身防环**，问题多出在静态/重分发/PBR/错误重发布。

<a id="q80"></a>
### Q80. 硬件问题你会从哪些方面排查？为什么想到排查 MTU？
**出现场次**：白山云一面 Q5

**参考答案**：
- **硬件排查清单**：**光/电接口与线缆**（光模块型号/波长匹配、RX/TX 光功率、光纤跳线、网线、端口指示灯、CRC/错包计数、双工/速率协商）、**端口/板卡**（端口坏、单板告警/复位、业务口 down）、**CPU/内存**（高占用、内存泄漏/失败，过载丢包）、**电源/风扇/温度**（告警、过热降频）、**设备硬件报错日志**（`display logbuffer`/`display device`、`display alarm`、`display alarm active`、transceiver 信息）、**双机/主备倒换**（切换导致业务抖动）、**光模块老化/温度漂移**。
- MTU 原属**协议/配置层**，但会表现出类似"硬件丢包"的间歇不通；因为 MTU 不一致会让「**大包不通小包通**」、协议（OSPF 卡 ExStart、ICMP Need Frag）、TCP 卡顿，所以抖动/业务异常的排查清单里要包含 MTU 比对（两端接口 MTU、路径 MTU、带 DF 的 ping、抓包看大包）。
- **建议答题顺序**：现象（丢包/错包/光功率）→ 物理层/单板 → CPU/设备健康 → MTU/协议配置 → 抓包；避免把 MTU 归成"硬件"。

<a id="q81"></a>
### Q81. 老旧酒店网络很慢，如何判断问题并解决？
**出现场次**：白山云一面 Q14

**参考答案**：
- **诊断**：
  1. 测速/拨测（多时段、多位置、有线 vs 无线，区分带宽不足 vs 时延高/丢包）；
  2. 查出口带宽与运营商签约（老旧酒店多共享带宽/商业宽带/限速）、高峰并发数、是否有人下载/P2P 占满；
  3. 无线：AP 数量与位置、2.4G 干扰/信道拥挤、信号强度/漫游、老旧 AP 仅 802.11n、终端并发与空口利用率；
  4. 有线/内网：百兆接入/五类线/老旧交换机瓶颈、环路、广播风暴、DHCP/网关性能、内网 P2P；`ping` 网关与外部比较，定位内网还是出口慢；
  5. 服务器/应用/DNS 慢（解析耗时、资源；用 `nslookup`、curl -w 分段测时延）。
- **解决（分层）**：出口扩容/更换套餐/多线负载；**QoS/限速**按房/用户分配带宽、限 P2P；无线升级千兆/AC+AP 统一管理、合理布放、5G 频段与信道规划、有线回传（避免无线中继）；接入换千兆交换机/超五类以上布线；引导 5GHz、访客隔离、认证优化；优化 DNS（本地缓存/加速）；监测与运维告警；必要时整体改造（FTTH+PON/全光）。
- **答题亮点**：说清「先量化（带宽/时延/丢包/抖动分别测），再区分内网、出口、无线、DNS 应用四段」。

<a id="q82"></a>
### Q82. 你如何理解苹果 NOC 岗位职责？macOS 与 Linux 什么关系？交接班前 5 分钟发现异常、值班时你会怎么做？
**出现场次**：苹果·NOC 二面 Q1–Q4

**参考答案**：
- **NOC 职责理解**：7×24 集中监控（网络/服务器/服务/机房环境）、告警接收与分级初判、必要止损动作（按 SOP 重启/切换/隔离）、**派单/升级**到二线/厂商、**跨团队沟通**、记录工单、跟进闭环、值班交接、变更配合、定期报表与复盘；要求轮班（含夜班）、抗压、流程意识；「**不放过、不越权、不拖延**」。
- **macOS 与 Linux**：macOS 内核是 **Darwin（XNU = Mach + BSD）**，源于 **Unix（BSD）**，通过 POSIX 认证；终端、Shell、命令行工具（ls/grep/ssh）与 Linux **高度通用**；但系统服务管理（launchd vs systemd）、文件系统、软件包/驱动生态不同；Apple Silicon（M 系列 ARM 架构）能效优秀，iCloud 数据中心大规模跑 Linux/自研芯片（macOS 面向终端，服务器多为 Linux）。对 NOC 而言：**Linux 命令是核心，macOS 能操作、会基础排查即可**。
- **交接班前 5 分钟发现异常**：不装看不见、不擅自处理 → **先上报**（值班组长/二线/按升级矩阵）、**立即执行 SOP 初步判断与止损**（确认影响面：单用户/区域/全局）；**交接时把异常完整交接给接班人**（现象、时间线、已做操作、当前状态、未完成事项、告警是否已建单）并**持续跟进到有人接手**，不"到点就走"；必要时延迟交接。
- **价值观表述**：安全与合规、客户体验、诚实上报不隐瞒、记录留痕；英文自我介绍/英文讲挑战准备 STAR。
- **数据合规**：**云上贵州**是国有企业（贵州省国资委/相关方 + 云上贵州大数据集团），是 iCloud 中国区的唯一运营方；依据《网络安全法》《数据安全法》《个人信息保护法》等要求，**中国公民个人信息/数据境内存储、不出境**（iCloud 中国区数据存放在中国境内）；理解「数据本地化 + 安全合规」对跨国科技公司的意义。

<a id="q83"></a>
### Q83. 讲一个你做过的最复杂/最成功的项目或实验（STAR 完整表达）？
**出现场次**：南京瑞海一面 Q2｜软通动力一面 Q1｜软通动力三面 Q4、Q5｜华三售后外包 Q1｜白山云二面 Q1｜云上艾铂/其他多场 |

**参考答案（通用结构 + 两个可用素材）**：
- **STAR 框架**：**S 背景**（多大规模/为什么做）→ **T 任务职责**（我负责哪部分）→ **A 行动**（按步骤讲：规划设计→配置→验证→排障，讲技术点）→ **R 结果**（数据化：几台设备、几个区域、通了什么、多久、学到什么）→ 反思。
- **素材一：OSPF 多区域混合路由实验（最常用）**：EVE-NG 5 台路由器；拓扑：Area 0 骨干 + 非骨干 + NSSA；技术点：多区域划分与 ABR、虚链路连接非骨干、外部路由重分发、ACL/route-policy/distribute-list 过滤、LSA 观察（1/2/3/4/5/7 类）、排错（邻居起不来、路由过滤方向）；结果：各区域路由按设计互通、异常路由被过滤，对 LSDB/SPF 理解加深。**局限**：无真机、无生产流量。
- **素材二：工作中的 OLT 自动化测试（更新、更硬）**：背景华为外包 OLT 测试，用 Python 自动化框架（AW/SAW）对 QoS 限速/流量模板等特性下发配置、验证规格边界（512 上限）、检查返回值与单板状态；成果：完成脚本并被复用，提缺陷（General Error）；难点：新团队无参考文档、环境依赖多、AI 脚本需人工把关。
- **禁忌**：只说「做过很多实验」「挺顺利的」；必须有一个深挖的**具体技术细节**和**排障截图式细节**（报错/状态卡在哪、改了什么）。
- **反思素材（面试官常追）**：「如果重做一次，我会提前学更多厂商实操、把实验做成文档、不只停留在模拟器」。

<a id="q84"></a>
### Q84. 你的毕业设计是什么？技术栈、实现的功能、表结构、最复杂的查询、技术难点？
**出现场次**：软通动力二面 Q5、Q6｜软通动力三面 Q7｜南京瑞海二面 Q9、Q10｜软通动力三面 Q4

**参考答案**：
- **项目**：学生打卡/考勤管理 APP。前端 **Android（Java，Android Studio）**；后端 **Java + Spring Boot**（HTTP/JSON REST 接口，运行在电脑本地）；数据库 **MySQL**；代码量约 **2000–3000 行**，开发周期 2–3 周，用 AI（Claude 等）辅助生成部分代码。
- **角色与功能**：分**老师/学生**两种身份；老师发布任务/查看学生打卡情况；学生打卡支持 **GPS、WiFi、蓝牙、人脸识别**四种方式；统计与查询。
- **表结构**：约 3 张表——**人员表**（user：id、姓名、账号、密码、角色老师/学生）、**任务表**（task：id、老师 id、任务名、时间/地点要求、截止时间）、**打卡记录表**（checkin：id、学生 id、任务 id、时间、打卡方式、位置/设备信息、状态）；外键关联。
- **最复杂查询**：任务表 **JOIN 打卡表 JOIN 人员表**，按任务/学生 **GROUP BY** 统计打卡人数、未打卡名单、按时间范围过滤（退化为多表关联 + 聚合）；两条 SQL 示例思路（`SELECT t.title, COUNT(c.id) FROM task t LEFT JOIN checkin c ON c.task_id=t.id GROUP BY t.id`）。
- **难点**：① 四种打卡方式集成，尤其**人脸识别**直接用 **Face AI Lab 开源项目**把静态人脸图片转成特征（如 1024 维）比对；② 蓝牙/WiFi 定位/签到；③ 前后端联调、Android 与 HTTP 接口调试；**难点别答"没有难点"**（原面试答没难点，是失分点）→ 可选讲「人脸识别模型集成与兼容性/网络请求与本地服务联调」；诚实说 AI 辅助比例高。
- **Java 基础要知道**：面向对象、集合、异常、Maven/Gradle、Spring Boot 注解（@RestController/@RequestMapping）、JDBC/MyBatis；Android 四大组件（Activity/Service/BroadcastReceiver/ContentProvider）、Intent。
- **反思**：作为网络岗，简历重点仍是 CCIE/网络技能；毕设用来证明编程基础。

<a id="q85"></a>
### Q85. 你研究过的开源项目是什么？讲讲技术细节（Face AI Lab）？
**出现场次**：白山云二面 Q3

**参考答案**：
- **项目**：**Face AI Lab**（人脸识别开源项目/InsightFace 等生态），用于毕业设计的人脸打卡。
- **原理流程**：① 检测人脸区域（MTCNN/RetinaFace 等）→ ② 对齐/裁剪 → ③ 提取 **特征向量（embedding，如 1024/512 维）** → ④ 与库中特征做 **相似度比对（余弦相似度/欧氏距离）**，阈值判定同一人。
- **我做了什么**：部署模型/引用库 → 拍照采集图片 → 注册人脸特征存库 → 打卡时提取特征比对 → 接入 Android 与服务端接口；调阈值（误识率 vs 拒识率权衡）。
- **细节加分**：解释「特征向量比对 vs 图片直接比对」优势（轻量、可阈值化）、活体检测的缺失（照片可攻击）与改进、模型 CPU/推理约束。
- **如被问「多深」**：如实说调用开源代码集成、未改模型训练；能说清原理与局限即可。

<a id="q86"></a>
### Q86. 用英文介绍一下你工作中遇到的最大挑战 / 解决过程 / 复盘（STAR）？
**出现场次**：苹果·NOC 二面 Q3｜亚马逊一面 Q8（英语交流）

**参考答案（英文短版，60–90 秒）**：
> "The biggest challenge I faced was setting up the development environment for our Python automation project when I joined the team. It was a brand-new team, and there was little documentation. I needed to configure several internal tools, accounts, and test environments to run test scripts on OLT devices. I searched the company's internal website, asked senior colleagues for help, and tried step by step with small tests. After about three days, I completed the setup on my own and ran my first script successfully. I documented the steps so that other new team members could set it up faster. This experience taught me that when there is no guidance, I should break the problem into small parts, test each step, and share what I learn with the team."
- **常用表述**：The biggest challenge was… / I was responsible for… / First, I… Then… / After …, I finally… / What I learned is that… / If I did it again, I would…
- **准备**：把 Self-introduction 与这个 STAR 故事背熟；技术词汇准备（automation test, script, environment, configure, tool, documentation, colleague, troubleshoot, root cause）；发音清晰、慢一点；如实说英语口语一般，但要开口讲完。

<a id="q87"></a>
### Q87. 你只在模拟器做过实验、没碰过真机，怎么回答？你了解新华三产品线吗？
**出现场次**：软通动力一面 Q1、Q2｜华三售后外包 Q1｜华三测试二面 Q?｜北京华三二面 Q2｜深圳 CA 一面 Q1｜南京瑞海二面 Q11

**参考答案**：
- **如实表述**：「目前是在 **EVE-NG/HCL 模拟器** 上完成 OSPF、BGP、组播、VLAN 等实验，没有真实生产设备操作经验；但我理解模拟器与真机的差异——真机更关注**接口模块/光模块兼容、线缆、版本命令差异、配置持久化与主备切换**；入职后能按文档尽快上手真机/实验室设备。」+ 正在学/准备 H3C 认证或实验。
- **已有实操的如实说**：在华为外包工作，接触 **OLT（MA5800）** 测试环境/设备、Python 自动化、打流仪、单板/光模块等 —— 这是真实的设备实操经验（虽不是路由器）。
- **H3C（新华三）产品线（至少记住）**：路由器（MSR 系列接入/分支、SR6600/CR16000 高端路由）、交换机（S5500/S6800/S7500/S12500 等）、**Comware（Comware V5/V7）** 操作系统；无线（AC/AP）、安全（F1000/F5000 防火墙、SecPath 系列）、**HCL 模拟器**、**iMC 网管/U-Center**、超融合 UIS、**SDN/AD-Campus、AD-DC、AD-WAN 解决方案**、运营商级 CR/NR 系列、云简网络（Cloudnet）等；公司定位「数字化解决方案领导者」，运营商/政企/无线/云与安可； **H3C 售后/二线远程技术支持**特点是接 400 热线/工单、远程定位、复现问题、按 SOP 升级到研发；会涉及**文档查阅、抓包、日志收集、版本兼容性查询**。
- **面试表达**：对没接触的领域（H3C 真机）别硬编，表达「学习意愿 + 已有可迁移经验（协议原理 + 测试/排障方法）」。

<a id="q88"></a>
### Q88. 简历上写了 CAR、WRR、双速三色桶（或其它不熟的技术）被追问怎么办？
**出现场次**：华三测试一面 Q4｜华三测试二面 Q21

**参考答案**：
- **原现场教训**：简历经 AI 修改加入「CAR、WRR、双速三色桶」等词，面试官逐条追问（PQ vs WRR、双速三色桶判定、是否测过 CAR），候选人答「不清楚/是 AI 改的简历」，严重失分，且暴露**简历不实 + 诚信风险**。
- **正确策略**：
  1. **立刻把简历上每一个技术名词都弄懂并能举出实际用例**（不只是背定义）——面试前逐词自查（本项目 Doc2 即为清单）；不熟就删掉，AI 改完要自己通读。
  2. 若已被问到不会：**不撒谎、不甩锅**——「这个词我了解概念/写过相关脚本，但原理层面我还不够扎实，我按我的理解说……回去再补」；切忌嘴硬乱编（如把 WRR 说成「严格优先级」）。
  3. 把「做过的事」讲到能自证（QoS 项目、LACP 脚本、OSPF 实验），用真实细节赢回信任。
- **一句话**：**简历上的每个词都是你给自己挖的题，要么讲透，要么删掉。**

<a id="q89"></a>
### Q89. 面试官问「你还有什么问题」/岗位要求类问题怎么答？
**出现场次**：多场面试反问环节（综合）

**参考答案**：
- 可问的**技术成长向**问题：① 这个岗位日常最常接触的设备/协议/场景？② 团队目前最大的技术挑战或新人培养方式？③ 涉及哪些厂商设备与自动化/SDN 体系？④ 后续技术面试/项目实践安排？
- 不宜问：薪资/加班/能不能不驻场/能否转岗（初面避免）；避免「我没有什么问题」。
- 岗位匹配话术（面向外包/技术支持/测试）：突出「协议基础扎实（CCIE 笔试通过）+ 在 OLT 自动化测试的真实项目经验 + 愿意出差/驻场/倒班 + 学习快」，把「无真机经验」转化为「学得快、做过设备测试」。

---

<a id="appendix"></a>
## 附：答案中的高频易错点清单（考前 10 分钟过一遍）

1. OSPF 状态：**Down→Init→2-Way→ExStart→Exchange→Loading→Full**（别漏 Loading；2-Way 选 DR/BDR，ExStart 选主从）。
2. OSPF 卡住定位：**Init=单向/认证/区域/Hello 参数**；**ExStart/Exchange=MTU 或 Router-ID**；**2-Way=DR/组播**。
3. OSPF 掩码=**反掩码（通配符）**；BGP 掩码=**正常掩码且要求路由表精确存在**。
4. **LSA**：1 路由器、2 网络(DR)、3 区域间(ABR)、4 ASBR 位置(ABR)、5 外部(ASBR)、7 NSSA 内(ABR 做 7→5)；**P2P 无 Type2**；**NSSA 不过滤 Type3，Totally NSSA 才过滤**。
5. BGP：**TCP 179**，报文 **Open/Keepalive/Update/Notification**，**没有 Hello**；状态 Idle→Connect→Active→OpenSent→OpenConfirm→Established。
6. IBGP **水平分割**；RR 用 **Originator-ID + Cluster-ID** 防环；IBGP 默认下一跳不变需 **next-hop-self**。
7. 选路：**PrefVal/Weight > Local_Pref > 本地始发 > AS_PATH 短 > Origin(IGP<EGP<?) > MED 小 > EBGP>IBGP > 到下一跳 IGP 开销**；**来自不同邻居 AS 的 MED 默认不比较**；**等价需属性一致 + 开多路径/as-path multipath-relax**。
8. **未知单播在 VLAN 内泛洪（不是 ARP）**；交换机在**入接口**学源 MAC；交换机不改 IP/MAC、只改 VLAN tag。
9. 跨网段：**IP 不变、MAC 逐跳改写、TTL 逐跳-1**；**回程路由**必须有；清空 ARP 后第一个报文是 **ARP Request 广播**。
10. **单臂路由（路由器子接口 + trunk）≠ SVI（交换机 VLANIF）**；三层转发判断看「目的 MAC 是否本设备三层接口」。
11. **Trunk 仅 PVID untagged、其余带 tag；Access 收无标打标/发剥标；Hybrid 可自定义**；**只有以太广播链路上有 DR 和 Type2**。
12. **链路聚合/LACP**：LACPDU 看 **Synchronization 位**；两端都 passive 建不起来；**速率/双工/VLAN/MTU/mode 一致**才 Selected。
13. **VRRP** Master/Backup，虚拟 MAC `0000-5E00-01xx`；**HSRP** Active/Standby 默认不抢占；**GLBP** AVG+多 AVF 可负载分担。
14. **STP BPDU**：配置 BPDU、TCN BPDU、RST/MST BPDU；**TC 标志触发 MAC 表快速老化**；RSTP 端口状态 Discarding/Learning/Forwarding。
15. DHCP **DORA**（Discover/Offer/Request/ACK）+ NAK；中继把广播变单播、写 **giaddr**；**Option 82**；UDP **67/68**。
16. 策略路由 **PBR**（数据面，优先于路由表）≠ 路由策略 **Route-Policy**（控制面改属性/过滤）≠ 静态路由（按目的查表）。
17. ACL：华为基本 2000-2999（仅源 IP）、高级 3000-3999；思科标准 1-99、扩展 100-199；华为末尾默认 permit，思科隐含 deny any。
18. **MTU 过大**（VXLAN +50、GRE +24）→ 分片/丢包/OSPF 卡 ExStart/Exchange；`ping -f -l 1472` 探测。
19. **QoS**：分类标记、监管 CAR、队列调度 PQ/WRR/SP+WRR、拥塞避免 WRED；**trTCM 先 P 后 C：P 不足红、C 不足黄、都够绿**。
20. **Spine-Leaf** 服务**东西向**流量，三层路由 + **ECMP**，没有 STP 阻塞，Overlay 用 **VXLAN（VNI 24bit, UDP 4789）+ EVPN**。
21. **RAID**：0 条带无冗余；1 镜像；5 单校验（N-1，一坏可恢复）；6 双校验（N-2，二坏可恢复）；10 镜像+条带（N/2）；**RAID 不是备份**。
22. **虚拟化**：Type1 裸金属（ESXi/KVM）、Type2 宿主型（Workstation/VirtualBox）。
23. **NSSA/Stub**、**MP-BGP VPNv4 + VRF + RD + RT + 双层标签**（内层 VPN 标签 + 外层 LSP 标签）。
24. **组播**：IGMP（主机-路由器成员管理，v1/v2/v3）、PIM-SM（RP、RPT (*,G) → SPT (S,G)、RPF 检查）；**ping 不能替代组播测试**（需模拟 IGMP 加入 + 组播源打流）。
25. 排障口诀：**先量化现象/范围 → 分层（物理-二层-三层-应用）→ 分段定位 → 抓包/看日志/看计数器 → 变更回溯 → 验证闭环**。
26. 简历凡是写上的技术（CAR、WRR、双速三色桶、QoS、LACP、Python 等）都要能讲出原理 + 自己的实际用例；不熟就删，别让 AI 改简历后自己没读过。

> **使用建议**：本汇总用于「查题 + 背答案」；配套《面试前快速准备（知识点精讲）》用于临考前 1–2 小时系统过一遍知识点。
