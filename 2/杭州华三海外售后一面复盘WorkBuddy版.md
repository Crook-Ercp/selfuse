# 杭州华三 · 海外售后技术支持（海外二线）· 一面复盘（WorkBuddy 版）

> **面试时间**：2026 年 12 月 23 日
> **面试形式**：电话/线上 1 对 1，约 35–40 分钟；中途叫来同事做英文口语环节
> **面试官**：杭州华三海外售后团队负责人（主面）+ 同事（英文环节）
> **岗位**：海外技术支持 / 海外二线（维护交换机、路由器、无线、安全产品；7×24 支持，有值班）
> **你的背景**：计算机科学与技术 2026 届；现于东莞华为（软通动力 ODC）做 OLT（MA5800）自动化测试脚本开发；已过 CCIE 笔试、CCNP 水平
> **复盘方式**：逐题拆为「问题 → 你的回答 → 评价 → 正确答案/优化答法」四段，文末附知识补漏卡和二面准备清单

---

## 0. 面试全景与总体结论

### 0.1 这场面试的流程

| 阶段 | 内容 | 时长占比 | 面试官想确认 |
|---|---|---|---|
| ① 开场 | 自我介绍、现职情况、CCIE 来历、OLT 业务 | 约 15% | 履历真实性、表达是否有主线 |
| ② 现职深挖 | ONU 注册上线排查、自动化脚本开发流程 | 约 20% | 是否真懂 OLT 业务、排障是否有层次 |
| ③ 网络基础 | Route-Map、策略路由、OSPF 状态机、MTU、BGP 属性 | 约 30% | CCIE 笔试的底子还在不在、概念是否清晰 |
| ④ 履历与岗位 | 校招经历、人脉、岗位理解、英语、薪资 | 约 10% | 稳定性、匹配度、成本 |
| ⑤ 英文环节 | 自我介绍、为什么投这个岗位、排障思路 | 约 15% | 海外岗必备的口语能力 |
| ⑥ 收尾 | 反问、值班强度、其他 offer、转正 | 约 10% | 意向度、接受度 |

### 0.2 总体结论

**这场面试整体是正向的，一面大概率能过；但技术回答的"层次感"和"概念精确度"是明显短板。**

三个积极信号：

1. 面试官主动介绍了岗位产品线（交换机、路由器、无线、安全）、值班安排、薪资口径，这是**在向你交底**，通常是想要人的表现。
2. 专门叫来同事测英语，说明他在**认真评估你是否匹配海外岗**，而不是走过场。
3. 你反问"我哪里需要改进"时，他给了很具体的正面反馈：**"CCIE 底子还在""技术层面可以""口语是一个优势"**，只提了一个小问题——**语速偏快**。

三个需要正视的问题：

1. **回答没有层次**。ONU 注册不上线，你从"自动发现"直接跳到"端口、服务流、打流"，没有按"物理层 → 链路层 → 认证 → 配置 → 业务"自下而上分层；英文排障题也是想到哪说到哪。二线支持岗最看重的就是**结构化的排障方法论**。
2. **概念混淆**。把 Route-Map 说成"协议"、把"路由策略"说成 PBR、把 MTU 说成"最大帧长度"、把 ExStart 说成 Exchange。这些点面试官都当场纠正了（"route map 是个工具啊""用中文讲"），说明他对"CCIE 笔试"的含金量打了折扣。
3. **术语依赖**。讲自动化测试时满口 AW/SAW/TSE/门禁，被面试官打断要求"用通俗的话说"。对非本团队的人讲技术，要**先讲人话，再补术语**。

### 0.3 分项评分

| 维度 | 得分（10） | 说明 |
|---|---|---|
| 自我介绍 | 6.0 | 要素齐、踩点准（CCIE + Python + Linux + 硬件），但清单式罗列、无主线、无量化 |
| 动机与稳定性 | 5.5 | 诚实，但"开发没结果才转网络"是消极叙事，容易被理解为备胎选择 |
| OLT 业务理解 | 5.5 | 知道自动发现、端口、业务流、打流，但缺物理层/光功率/认证/注册流程分段 |
| 排障方法论 | 4.5 | 缺分层框架；被追问"代码层面注册过程"时直接推给开发，暴露黑盒思维 |
| 自动化测试 | 6.0 | 流程讲得清楚（用例→脚本→本地验证→提交→门禁→执行分析），但第一遍术语过密 |
| Route-Map / 策略路由 | 4.0 | 机制（match/set、tag、distribute-list）对，概念定性错，被连续纠正 |
| OSPF 状态机 | 6.0 | 七个状态基本说全，但 ExStart 漏名、顺序有口误 |
| OSPF 卡 ExStart / MTU | 3.5 | 记得 MTU 这个经典原因，但讲不清原理，MTU 与帧长混淆 |
| BGP 属性 | 5.0 | 记得 weight、local-pref、AS-PATH、MED，但方向、完整顺序、H3C 差异都没讲 |
| 岗位理解 | 5.5 | "二线、远程、解答客户疑问"方向对，但太单薄，缺工单/SLA/升级/报告/知识库 |
| 英文口语 | 6.0 | 敢开口、能连续表达、能听懂追问，是加分项；语法错误多、卡顿、缺项目亮点 |
| 薪资与反问 | 6.0 | 反问质量高（拿到真实反馈），薪资理由偏弱、涨幅预期偏高 |
| **综合** | **5.7** | 一面可通过；二面/后续需补：排障分层框架、OSPF 卡状态、MTU 原理、Route-Map/PBR 区分、BGP 选路全表、英文项目表达 |

---

## 一、开场与自我介绍

### Q1. 先简单做个自我介绍吧

**你的回答（要点）**

> 我是【姓名】，毕业于【毕业院校】计算机科学与技术专业。网络方面已经通过 CCIE 笔试认证，CCNP 内容学完，有 CCNP 水平。编程会 Java、C++、Python。毕业设计是用 Java 写的基于安卓 APP 的打卡定位系统。Python 会写脚本做交换机等设备的自动化配置，也做数据分析。Linux 会基础命令和 shell 脚本，硬件对服务器基础硬件有了解（RAID 等）。

**评价：6.0 / 10**

- ✅ 要素齐全：学校专业、网络认证、编程语言、毕设、自动化脚本、Linux、硬件，七样都点到了。
- ✅ 踩点准确：CCIE 笔试 + Python 自动化 + Linux + 硬件，正好是海外二线支持岗的画像。
- ❌ **纯清单式罗列，没有主线**。听完只记得"过了 CCIE 笔试"，记不住你最强的东西——**你在华为做 OLT 自动化测试、天天摸真实设备**，这段经历被压成了一句"会写脚本"。
- ❌ **零量化、零成果**。"会写脚本""了解一些"没有说清：给什么产品写、写了多少条用例、覆盖什么特性、有没有在产线跑。
- ❌ 自我贬低词过多："基础的 Linux 命令""一些了解""多多少少了解"。
- ❌ 顺序错：最值钱的"现职 + 真实设备经验"放在最后且一笔带过。

**更好的回答（约 90 秒，可直接背）**

> 面试官您好，我叫【姓名】，2026 年 6 月毕业于【毕业院校】计算机科学与技术专业，现在在东莞华为做 OLT 产品的自动化测试脚本开发，主要负责 MA5800 这类 OLT 设备的特性自动化验证。
>
> 我的情况可以分三块说：
> **第一块是网络**。我已经通过 CCIE 笔试（350-401），CCNP 的内容系统学完了，路由交换是主线，OSPF、BGP、VLAN、STP、QoS 这些我能配、能讲原理，也做过实验。
> **第二块是自动化和编程**。我会 Java、C++、Python。现在的工作是把手工测试用例写成 Python 自动化脚本——调框架里的原子操作和业务封装，本地跑通后提交、过门禁，再由自动化流水线执行。所以我对脚本排错、日志分析、批量操作是比较熟的。
> **第三块是 Linux 和硬件**。Linux 常用命令和 shell 脚本没问题，服务器硬件我自己装过机器、折腾过 NAS，对 RAID、硬盘、内存这些有实际接触。
>
> 我投这个岗位，是因为它是海外二线技术支持——既要用网络功底做深度定位，又要跟海外一线和客户用英语沟通，还要能写脚本提效，这三块正好是我在攒的能力。谢谢。

---

### Q2. 你了解服务器硬件，是因为现在的工作跟这个有关系吗？

**你的回答**：之前自己装过电脑，了解过，也想过组 NAS，个人的兴趣爱好，群晖，也玩过便宜的"洋垃圾"做 NAS。

**评价：6.5 / 10**

- ✅ 诚实、自然，兴趣爱好真实，聊起来有画面感。
- ✅ "自己装过机器 + 折腾 NAS" 对售后岗其实是加分项——说明你动手能力强、不怕硬件。
- ❌ 答得偏随意，没有顺势把它和岗位挂钩（售后要换板卡、看指示灯、判断硬件故障）。
- ⚠️ 注意"洋垃圾"这种词在正式面试里少用，可以换成"二手服务器配件/退役企业级硬件"。

**优化答法**

> 主要是个人兴趣。我自己装过台式机，也折腾过 NAS——用过群晖，也用退役的服务器配件自己组过。所以对主板、内存、硬盘、RAID 这些硬件形态有实际接触，装系统、配 RAID、看硬盘健康状态都做过。虽然不是专业服务器维护，但硬件层面的基本判断和动手能力是有的，售后如果需要换板卡、看指示灯、判断是硬件问题还是软件问题，我不会怵。

---

### Q3. 你 CCIE 是工作前考的吗？是学校要求还是自己想学？

**你的回答**：8 月底考的。自己想去学。一开始打算走开发，但春招秋招开发没什么结果，后面想着换方向，选了网络。觉得这一行比较稳定，技术能随工作年限积累。

**评价：5.5 / 10**

- ✅ 诚实，时间线清楚（8 月底 = 入职前）。
- ❌ **动机叙事是消极的**："开发没结果 → 所以转网络"。面试官听到的是"退而求其次"，而不是"主动选择"。
- ❌ "稳定"这个词说一次可以，说多了像在找养老岗位，海外售后是要值夜班、扛压力的。
- ✅ "技术能随年限积累"是好点，但没有展开。

**优化答法（把"退路"讲成"选择"）**

> 是入职前考的，8 月底。是我自己想学的，不是学校要求。
>
> 我大四确实先走的开发方向，但准备的过程中我发现自己更喜欢网络——做网络实验时，链路不通就是不通，报文在不在、邻居起没起来，都是有确定性答案的，这种"可验证、可定位"的感觉我很喜欢。所以我就把方向定了下来，集中精力考了 CCIE 笔试，也拿到了现在这份 OLT 自动化测试的工作。
>
> 我觉得网络这行是**越做越值钱**的：设备在换代，但协议原理、排障思路、现网经验是累加的。海外售后尤其如此，见过的现网问题越多，越难被替代。这也是我想长期做的原因。

---

### Q4. 之前学的 CCIE 知识，对现在的工作有帮助吗？

**你的回答**：有吧。基础的东西，比如链路聚合、QoS 这些，写脚本时对特性多少有些了解，不可能招一个纯开发过来写。

**评价：6.0 / 10**

- ✅ 结论对，而且"不可能招纯开发来写"这句话说到了点子上——**网络测试必须懂网络**。
- ❌ 太短、没有例子，显得是"顺口一说"。面试官问"有帮助吗"其实是想听**具体场景**。

**优化答法（必须带例子）**

> 帮助挺直接的。举两个例子：
>
> 一是 **QoS 限速**。脚本要验证双速三色桶（CIR/PIR/CBS/PBS），我得先明白颜色是怎么标的、超速后是丢弃还是降级、测试仪按 80%/100%/120% 打流应该看到什么结果，才能写对断言。不懂 QoS 原理，脚本跑通了也不知道对不对。
>
> 二是**链路聚合**。要判断聚合组有没有起来，得看 LACP 状态机、成员口的选中状态，脚本里就是去取这些状态字段做断言。
>
> 另外排错时也是靠协议知识：脚本跑挂了，我能大概判断是配置没下发成功、还是设备转发面没生效、还是脚本断言写错了，不会一上来就懵。

---

### Q5. 你做 OLT，跟 GPON/EPON 那种家庭宽带是一回事吗？

**你的回答**：对，就是家庭宽带的。光猫叫 ONT，ONT 往上就是 OLT。

**评价：6.5 / 10**

- ✅ 结论正确，ONT—OLT 的关系说对了。
- ❌ 只答了半句，没有展示你对 PON 架构的完整理解（ODN、分光器、GPON/EPON/XG-PON 区别、上下行速率），有点浪费送分题。
- ⚠️ 术语要更严谨：光猫叫 ONU，ONT 是 ONU 的一种（用户侧终端）。

**正确答案（口述版）**

> 对，就是运营商家庭宽带那一套。整个 PON 网络是这样的：
> **局端是 OLT**（我测的 MA5800 就是），**用户侧是 ONU/ONT**（光猫），中间是 **ODN**——光纤 + 分光器 + 法兰盘，一般 1:32 或 1:64 分光。
>
> 上行是 TDMA 时分复用，ONU 在 OLT 分配的时隙里发；下行是广播，OLT 发的所有 ONU 都能收到，靠 ONU-ID/GEM 端口过滤。
>
> 区分 GPON 和 EPON：GPON 下行 2.5G、上行 1.25G，用 GEM 封装，OAM 靠 OMCI；EPON 上下行对称 1G，以太网帧直接封装。现在还有 10G PON（XG-PON/XGS-PON）。
>
> 我在测试里做的，就是 OLT 上这些特性：业务模板、DBA、VLAN 映射、QoS 限速、主备倒换这些。

---

## 二、OLT 业务与自动化测试（现职深挖）

### Q6. 一个 ONU 无法正常注册上线，你们怎么排查？

**你的回答**

> 首先看 OLT 的自动发现开没开；开了之后看端口正不正常；再看服务流这些配置有没有配好；测试环境的话用测试仪打流看能不能通；如果还不通，看是不是有什么 bug，找开发定位。

**评价：5.0 / 10**

- ✅ 提到了自动发现、端口、业务流、打流、找开发，说明确实接触过现场。
- ❌ **没有分层**。正确的排障顺序应该是**自下而上**：物理层（光功率、光纤）→ 链路层（PON 口、同步、测距）→ 认证（SN/密码）→ 配置（线路模板/业务模板/业务流）→ 业务验证（VLAN、DBA、打流）。你从"自动发现"直接开始，跳过了最基础也最常见的物理层。
- ❌ **漏了光功率**。PON 网络里"注册不上"最常见的原因就是光衰过大、光模块收不到光、光纤脏了/弯了/法兰盘没插好。
- ❌ **漏了认证**。ONU 上线要认证（SN 自动认证 / 密码认证 / LOID），SN 不在白名单、密码错、被拉黑都会注册失败。
- ❌ **漏了查状态和失败原因**。OLT 上可以直接看 ONU 的状态和失败码（LOS、LOF、LOP、认证失败、测距失败），这是最快的定位手段。
- ❌ "服务流"放在第二三位，顺序不对——业务流配置错误一般表现为**上线了但业务不通**，而不是"注册不上"。
- ⚠️ 最后一句"找开发定位"是事实，但给面试官的印象是"不会深挖"。

**正确答案（面试口述版，按层次讲）**

> 我会分四层往下排：**物理层 → PON 链路与注册 → 认证 → 业务配置**。
>
> **第一层，物理层。**
> - ONU 是否上电、PON 口指示灯是否正常（LOS 闪说明没收到光）。
> - OLT 侧看 PON 口状态和光模块收发光功率：`display interface gpon 0/1`、`display transceiver diagnosis`，收光是否在灵敏度范围内。
> - 光路检查：光纤有没有弯折/脏污、法兰盘有没有插紧、分光器接错口没有、光衰是否超标（GPON 一般预算 28dB 左右，距离 20km 内）。
> - 光功率异常的话，用光功率计测，清洁端面、重插、换跳纤。
>
> **第二层，PON 链路和注册。**
> - OLT 的 PON 口有没有使能、有没有 shutdown、端口模式（GPON/XG-PON）对不对。
> - **自动发现有没有开**：`port auto-discovery` 或者 `ont auto-find enable`。
> - 看 OLT 有没有发现这个 ONU：`display ont autofind 0/1`，看有没有 SN、发现了几次。
> - 注册流程是：ONU 上电 → 下行帧同步（PLOAM 同步）→ 测距 Ranging → 认证 → OMCI 配置下发 → 上线。哪一步失败，OLT 上都会有对应的失败原因。
> - 用 `display ont info 0 1 0` 看状态：online/offline，失败原因码——LOS（收不到光）、LOF（帧失步）、LOP（PON 层失步）、LOM（消息错）、认证失败、测距失败（Ranging 超时/超距）。
>
> **第三层，认证。**
> - OLT 配的是哪种认证方式：SN 自动认证、密码认证、还是 SN+密码绑定。
> - ONU 的 SN 有没有在 OLT 上注册/绑定，SN 有没有输错（大小写、位数），密码对不对，有没有被加入黑名单。
> - 自动发现开了但认证失败：`display ont info` 里会显示 authentication failed，这时核对 SN/密码/认证模式。
>
> **第四层，业务配置和验证。**
> - 线路模板（line profile）：T-CONT、GEM 端口、映射关系。
> - 业务模板（service profile）：VLAN、流分类。
> - 业务流：GEM 端口 → VLAN → 上行口 VLAN 映射，service-port 有没有配。
> - 配完用测试仪打流验证，看 VLAN tag 对不对、带宽有没有被 DBA 限制。
>
> 另外，如果是测试环境，还要考虑**版本兼容性**和**设备 bug**——同样的配置在上一版是好的、这一版不行，那就是版本问题，我会保留配置、日志、抓包和复现步骤提给开发，而不是只说"找开发看"。

**补充：常用命令速查（华为 MA5800）**

| 目的 | 命令 |
|---|---|
| 看 PON 口状态 | `display interface gpon 0/1` |
| 看光模块收发光 | `display transceiver diagnosis 0/1` |
| 看自动发现的 ONU | `display ont autofind 0/1` |
| 看 ONU 状态/失败原因 | `display ont info 0 1 0` |
| 看 ONU 光功率 | `display ont optical-info 0 1 0` |
| 看业务流 | `display service-port all` |
| 看告警 | `display alarm active all` |

---

### Q7. 会不会看代码层面的注册过程？

**你的回答**：我们是找日志，把日志给开发，这个属于开发的。我这边其实做自动化脚本开发，手工的过程也比较少。

**评价：4.5 / 10**

- ✅ 诚实，没有不懂装懂。
- ❌ **"属于开发的"这句话太生硬**，等于告诉面试官"我只做黑盒，深层定位我不碰"。二线支持岗恰恰需要**能看懂流程、能定位到哪一段**。
- ❌ 没有展示你对注册流程本身的了解——其实你只要把"发现 → 同步 → 测距 → 认证 → OMCI 配置"说出来，就已经比"看日志给开发"强很多。
- ❌ "手工的过程比较少"是减分句，容易让人觉得你动手少、偏脚本工具人。

**优化答法**

> 代码我确实不直接改，那是开发的职责。但流程我是清楚的，我会把问题定位到**具体哪一段**再提给开发，而不是把日志一丢。
>
> ONU 注册大概是五步：ONU 上电后先做**下行帧同步**，拿到 PLOAM 同步；然后 **Ranging 测距**，OLT 算出均衡时延；接着 **认证**，校验 SN 或密码；认证过了 OLT 通过 **OMCI** 下发配置（T-CONT、GEM、VLAN）；最后业务通道建立、ONU 上线。
>
> 我看日志主要看几个点：ONU 是卡在同步、测距还是认证；失败原因码是什么；OMCI 配置有没有下发成功、有没有报错。把这些时间点和关键字标出来，再附上配置和复现步骤，开发拿到就能直接定位。我在测试里也是这么提问题的。

---

### Q8. 怎么把一个固定的人工测试流程，变成自动化脚本？举个例子，比如 QoS 限速

**你的回答**

> TSE 给出用例和测试步骤、测试点；华为内部有一个 Python 自动化项目，里面有 AW 和 SAW。AW 是原子操作，比较低级，像配 VLAN 这种；SAW 是高级的 AW，比如主备倒换需要多个操作组合。写脚本时按步骤调 AW 和 SAW，缺的 SAW 自己补方法加进去。本地跑 pass 后提交，过门禁，最后合入，交给自动化分析那边看脚本质量。

**评价：5.5 / 10**

- ✅ **流程本身讲清楚了**：用例 → 脚本 → 本地验证 → 提交 → 门禁 → 合入 → 执行分析，这条链路是完整的，说明你真做过。
- ✅ 对 AW/SAW 的分层理解是对的（底层原子操作 vs 业务级组合操作）。
- ❌ **术语密度过高**，面试官直接说"听不大懂"。对外讲技术，第一遍就要用类比和普通话。
- ❌ 没有落到"QoS 限速"这个具体例子上——面试官点名要例子，你却讲了框架分层。
- ❌ 没有讲**怎么校验结果**（断言、打流、读端口统计），而这是自动化脚本的核心。

**优化答法（先用大白话讲流程，再举 QoS 的例子）**

> 简单说就是三步：**把手工步骤拆成机器能执行的命令 → 用 Python 把这些命令串起来 → 加上自动判断对错的检查**。
>
> 具体流程是：测试设计同学给出用例，写明步骤和要验证的点；我照着手工测一遍，确认预期现象；然后用 Python 调框架里封装好的操作——**底层的、单个的动作**（比如配一个 VLAN、查一个端口状态）我们叫原子操作；**几个动作组合成的业务场景**（比如主备倒换）叫业务级操作。缺哪个业务级操作，我就自己补一个封装进去，方便后面复用。脚本本地跑通后提交到代码库，过门禁检查，再合入，由流水线统一执行。
>
> 拿 **QoS 限速**举例：手工测是"配流量模板 → 配 CIR/PIR、CBS/PBS → 绑到业务流 → 用测试仪按 80%/100%/120% 三档打流 → 看哪些包通过了"。
> 写成脚本就是：
> 1. 用接口创建流量模板、配双速三色桶参数，绑定到业务流；
> 2. 调测试仪的 API 起流，按三档速率分别打；
> 3. 读测试仪的收包统计和设备的端口统计；
> 4. 写断言：80% 档应该全通，100% 档基本全通，120% 档超出的部分应该被丢弃或降级；
> 5. 最后把结果写进报告，失败就打印出实际值 vs 期望值，方便定位。
>
> 这样新版本一出来，先跑一遍自动化，有问题再人工确认，效率比手工高很多。

---

### Q9. 你说的术语我听不太懂，能用通俗的话说一遍吗？

**你的回答**：领导给用例，说明测哪些步骤、哪些点，手工也有；我们先用 Python 连上固定环境写代码测试；跑不通就对照手工怎么测的改代码；本地 pass 后交到代码仓库，自动化分析的人把代码调起来跑，看是脚本问题还是能发现新的设备问题。

**评价：6.5 / 10**

- ✅ **改得很好**，去掉术语后逻辑清楚了，面试官也听明白了。
- ✅ "跑不通就对照手工怎么测的改代码"这个细节很真实，体现调试过程。
- ❌ 仍然没有讲"怎么判断通过/失败"（断言），也没有落到 QoS 例子。
- ⚠️ 第一遍的失败说明：**以后讲任何技术，先想"对面不是这个团队的"，第一句用人话**。

---

### Q10. 这些开发工作是流程化了的吗？把一个需求用工具实现，都是流程化的？

**你的回答**：对，这种不会让我们外包来写，肯定是先把框架搭起来。

**评价：6.0 / 10**

- ✅ 判断正确，说明你理解大厂的分工。
- ❌ "不会让我们这些外包来写"——**在面原厂正式岗时反复强调"我是外包"，会削弱你的价值感**。应该讲"框架是团队搭的，我在框架内做了哪些增量"。
- ❌ 没有顺势讲你的贡献（补了多少业务级封装、优化了什么、发现了什么问题），错失展示机会。

**优化答法**

> 大框架是团队统一搭好的，用例管理、执行调度、报告这些是平台能力，不需要每个人重造。我的工作是在框架里做**增量**：一是按用例写脚本、补业务级封装，缺的接口我封装好提交回库，别人能复用；二是脚本跑挂的时候定位是脚本问题还是设备问题；三是跑出来的失败项，我会复现、抓日志，确认是不是新版本的 bug 再提给开发。所以流程是标准的，但每条脚本、每个问题的定位还是靠人。

---

## 三、路由交换基础

### Q11. Route-Map 是什么协议？

**你的回答**：Route-Map 用来控制路由，比如给 OSPF 打 tag 标记，通过 tag 控制路由是否传递，再配合 distribute-list 分发列表来控制路由传递。后面补充：Route-Map 是思科的一个工具，先建模板，用 access-list 提取路由条目，match 再 set，给路由条目添加属性。

**评价：4.0 / 10**

- ✅ **机制说对了**：match/set、ACL 匹配、打 tag、配合分发列表，这些是真实理解过的。
- ❌ **定性错误**：它不是协议，是**路由策略工具/策略模板**。面试官纠正了两次（"route map 是个工具啊""用中文讲"）。
- ❌ 没讲清结构：多个序号节点（seq）、自上而下匹配、首个匹配即执行、末尾隐含 deny。
- ❌ 没区分 H3C 对应的是 `route-policy`，也没提 PBR 场景。
- ❌ "路由策略是 PBR"这句是概念性错误（见 Q12）。

**正确答案（口述版）**

> Route-Map 不是协议，它是一个**路由策略工具**，Cisco 叫 route-map，H3C 上对应的叫 **route-policy**。
>
> 它的结构是：由若干个**序号节点**组成（seq 10、seq 20……），每个节点里有一组 **match** 条件（匹配谁）和一组 **set** 动作（对它做什么）。
> - match 可以匹配：ACL、前缀列表（prefix-list）、AS-PATH 列表、团体属性列表、接口、下一跳、路由标记（tag）等。
> - set 可以设置：metric、metric-type、tag、local-preference、weight、community、next-hop、as-path 等。
>
> 执行逻辑是**自上而下按序号匹配，第一个匹配上的节点执行完就结束**（除非配了 continue）；如果某个节点只有 set 没有 match，表示匹配所有；所有节点都没匹配上，末尾有隐含的 deny，也就是不放行。
>
> 常见用途有四类：
> 1. **重分发时过滤/改属性**：把 OSPF 引入 BGP 时打 community 或改 metric；
> 2. **OSPF 打 tag 防环**：引入外部路由时 set tag，再在另一台设备上用 route-map 匹配 tag 过滤掉，防止路由回灌；
> 3. **BGP 属性控制**：给邻居进来的路由 set local-preference，或者用 as-path 过滤；
> 4. **策略路由 PBR**：匹配源地址/协议/端口，set next-hop 或出接口。
>
> 一句话：**Route-Map 就是"if 匹配条件 then 执行动作"的路由规则表，本身不是协议，是被各种协议和功能调用的工具。**

---

### Q12. 路由策略和策略路由有什么区别？（追问）

**你的回答**：策略路由是 PBR，policy-based routing，改变下一跳，让它不按路由表转发。路由策略"就好像就是路由表吧，我记得"。

**评价：4.0 / 10**

- ✅ 策略路由 = PBR、改下一跳、不按路由表转发——**答对了**。
- ❌ "路由策略就是路由表"——**错**。路由策略（Routing Policy）是控制**路由怎么进路由表、怎么发布出去**的一套规则和工具，不是路由表本身。
- ⚠️ 面试官问这个问题就是在验证你有没有真分清，回答含糊会被认为"背过但没理解"。

**正确答案（对比表 + 口述）**

| 维度 | 路由策略 Routing Policy | 策略路由 PBR Policy-Based Routing |
|---|---|---|
| 作用对象 | **路由**（控制路由表里有什么） | **报文**（控制数据包怎么走） |
| 作用平面 | 控制平面 | 数据转发平面 |
| 匹配依据 | 目的前缀、ACL、AS-PATH、community、tag、metric | 源地址、目的地址、协议、源/目的端口、报文长度、VLAN 等 |
| 动作 | 过滤、改属性、打 tag、设置优先级 | 指定下一跳、出接口、设置 DSCP/优先级 |
| 常用工具 | route-map / route-policy、filter-policy、distribute-list、prefix-list | policy-based-route（Cisco: route-map + ip policy） |
| 执行时机 | 路由学习、引入、发布、优选时 | **转发时，先于路由表查表** |
| 典型用途 | 防环、选路、流量工程、路由过滤 | 双出口分流、按源地址选线路、按业务走专线 |

口述版：

> 一句话区分：**路由策略管"路由"，策略路由管"报文"**。
> 路由策略是在路由产生、引入、发布、优选的时候起作用，决定这条路由能不能进路由表、带着什么属性进，工具就是 route-map、prefix-list、filter-policy 这些；
> 策略路由是在报文转发的时候起作用，先匹配报文的源地址、端口、协议这些，匹配上了就直接指定下一跳或出接口，**优先于查路由表**。比如内网两个出口，办公网段走电信、访客走联通，就是 PBR。
> 另外还有一类叫路由过滤（route filtering），是路由策略的一部分，就是单纯把某些路由挡掉。

---

### Q13. 讲一下 OSPF 的邻居状态机

**你的回答**：7 个状态。Down → 发 Hello 后 Init → Two-Way 选 DR/BDR → Exchange 选主从 → Exchange 交换第一个 DBD → Loading 交换剩下的 DBD、LSR、LSU、LSAck → Full 完全同步。

**评价：6.0 / 10**

- ✅ 七个状态基本都说到了，顺序大方向对，Loading 阶段的 LSR/LSU/LSAck 说得很准确。
- ❌ **口误/漏名**：选主从是 **ExStart** 阶段，不是 Exchange。你说了两次 Exchange，ExStart 没出现。
- ❌ DR/BDR 选举准确说是在 2-Way 阶段（广播网络，等 Wait Timer 40s 或收到 DR 的 Hello 后触发），你说"Two-Way 选 DR/BDR"可以接受，但最好说明"只在广播/多路访问网络选，点到点不选"。
- ❌ 没有提 DROther 之间停留在 2-Way 不建邻接，也没有提"邻居关系 vs 邻接关系"的区别。

**正确答案（标准口述版）**

> OSPF 有 7 个状态：
>
> 1. **Down**：没收到过邻居的 Hello，初始状态。
> 2. **Init**：收到了邻居的 Hello，但 Hello 的邻居列表里没有我自己——说明是单向的，对方还没收到我的 Hello。
> 3. **2-Way**：对方的 Hello 里看到我自己了，双向通信建立，**邻居关系建立**。广播网络里在这个阶段选 DR/BDR：优先级高者优先，优先级相同比 Router ID，优先级为 0 不参选。DROther 之间只停留在这个状态，不建邻接；只有和 DR/BDR 才继续往下走。
> 4. **ExStart**：开始建**邻接关系**，协商主从。Router ID 大的当 Master，负责控制 DD 序列号的增长；先发空的 DD 报文（不带 LSA 头）来协商。
> 5. **Exchange**：主从之间交互 DD 报文，DD 里带的是 LSDB 的摘要（LSA 头），用来对比双方谁有哪些 LSA。DD 是隐式确认，Master 每发一个 DD，Slave 回一个同序列号的 DD。
> 6. **Loading**：对比完摘要，发现自己缺的或者更新的 LSA，就发 LSR 去请求，邻居回 LSU，本地回 LSAck 确认。
> 7. **Full**：两边 LSDB 完全同步，邻接关系建立完成。
>
> 排障时看邻居卡在哪个状态很关键：卡 Init 一般是单向链路或 Hello 被过滤；卡 ExStart/Exchange 一般是 MTU 不一致或 Router ID 冲突；卡 Loading 一般是 LSA 传不过来（链路质量差、MTU 问题、LSA 太大）。

---

### Q14. OSPF 状态机卡在 ExStart，是什么原因？

**你的回答**：比较经典的是 MTU 问题，还有 Router ID 之类的，记得好像是。过了 Init 说明 Hello 参数（hello interval、dead interval）没问题。印象比较深的是 MTU。

**评价：5.0 / 10**

- ✅ 抓住了最经典的原因——**MTU 不一致**，而且能反推出"过了 Init 说明 Hello 参数没问题"，这个推理是对的。
- ✅ 记得 Router ID 冲突，方向对。
- ❌ 只说出了两个原因，没讲清楚为什么 MTU 会导致卡住（见 Q15），也没有排障手段。
- ❌ 没提其他常见原因：单通/双工不匹配、ACL 拦截、网络类型不一致、区域 ID 不匹配等。
- ❌ 没有说"怎么确认"——看日志、看 DD 报文、看 `display ospf error`。

**正确答案**

> 卡在 ExStart 说明 Hello 已经通了、2-Way 也过了，问题出在**主从协商 / DD 报文交互**这一步。常见原因有这些：
>
> 1. **MTU 不一致（最经典）**。ExStart 阶段发的 DD 报文里带 LSA 头，报文大小接近接口 MTU。如果一端 MTU 1500、另一端 1400，大的一端发的 DD 超过对端 MTU，而 OSPF 报文是 IP 层 DF 置位不分片的，对端直接丢弃，主从协商完不成，就一直卡在 ExStart。
> 2. **Router ID 冲突**。同一个区域里两台设备 Router ID 相同，主从选举无法收敛，会卡在 ExStart 或反复震荡。
> 3. **链路单通或双工不匹配**。一边能收到 Hello，但 DD 回不来，或者大量 CRC 错包。
> 4. **ACL/防火墙拦截**。OSPF 是 IP 协议号 89，组播 224.0.0.5/224.0.0.6，如果 ACL 放过了 Hello（组播）但没放行 DD，就会卡在这一步。
> 5. **接口网络类型不一致**。比如一端 broadcast、一端 p2p，DR 选举和 DD 交互对不上。
> 6. **区域 ID / 认证 / 版本不匹配**。这类通常更早失败，但区域不匹配有时会表现成收到 DD 后被拒绝、邻居反复停在 ExStart/Exchange。
>
> **怎么确认**：看邻居状态和日志（`display ospf peer`、`display ospf error`、`display logbuffer`），抓包看 DD 报文有没有发出去、对端有没有回；对比两端接口 MTU（`display interface`）。
>
> **怎么解决**：把两端接口 MTU 改一致；如果确实不能改，就忽略 MTU 检查（Cisco：`ip ospf mtu-ignore`；H3C 默认不检查 MTU，如果开了 `ospf mtu-enable` 就关掉）；Router ID 冲突就改 Router ID 后重启 OSPF 进程；ACL 放行协议号 89 和对应组播地址。

---

### Q15. MTU 不一致，实际上会影响什么？才会导致这个问题

**你的回答**：MTU 就是最大帧长度吧，基本上都是 1500。如果不一致，较大的帧发给较小的帧，可能就解析不了……这个我不太清楚，没怎么了解过。

**评价：3.5 / 10**

- ✅ 知道默认值是 1500，方向（大包发过去会出问题）没跑偏。
- ❌ **概念混淆**：MTU 是**最大传输单元**，指 IP 层能承载的最大报文长度（不含二层帧头），不是"最大帧长度"。以太网帧最大是 1518 字节（14 字节头 + 1500 数据 + 4 字节 FCS），带 VLAN tag 是 1522。
- ❌ 没说出关键机制：**OSPF 报文 DF 置位不分片**，所以超 MTU 的 DD 直接被丢弃，而不是分片后送达。
- ❌ 直接说"不太清楚"，没有尝试用已有知识推一下，面试官会记一笔。

**正确答案**

> MTU 是**最大传输单元**，指一个接口一次能承载的 IP 报文最大长度，以太网默认 1500 字节（不含 14 字节以太网头和 4 字节 FCS；整个帧最大 1518，带 VLAN tag 是 1522）。
>
> 在 OSPF 里，DD 报文会携带 LSA 头，长度可以接近接口 MTU。OSPF 报文封装在 IP 里，**DF 位是置 1 的，不允许分片**。
>
> 所以两端 MTU 不一致时：MTU 1500 的一端发出一个比如 1480 字节的 DD 报文，对端 MTU 只有 1400，这个包超了对端的 MTU 又没法分片，直接被丢掉。对端收不到 DD，就不会回确认，主从协商和 DD 交换都完不成，邻居就卡在 ExStart/Exchange。
>
> 本质上是：**大 MTU 端发的包，小 MTU 端收不了；小 MTU 端发的包大端能收，但整个交互是双向确认的，一边收不到就卡死。**
>
> 其他场景里 MTU 不一致也会出问题：比如 TCP 三次握手会协商 MSS，路径上 MTU 小的地方会丢大包，表现为"小包通、大包不通"（ping 小包正常、ping 大包不通，或者网页能开但传文件卡住）。这时候要么统一 MTU，要么调小 TCP MSS（`tcp adjust-mss`）。
>
> 验证方法：`ping -f -l 1472` 测路径 MTU（1472 + 8 ICMP 头 + 20 IP 头 = 1500），能通说明路径 MTU 至少 1500。

---

### Q16. BGP 接触过吗？做过实验的话，用过哪些属性来改变选路？

**你的回答**：做过实验。BGP 有 13 条选路原则，一般前几条用得多。第一条 weight，然后 local preference，然后 AS-PATH 长度，然后 MED。前面几个都做过，印象深的是 local preference、weight。

**评价：5.0 / 10**

- ✅ 知道有 13 条选路原则，记得 weight、local-preference、AS-PATH、MED 这几个名字，也说明做过实验。
- ❌ **没有讲方向**（谁大谁优、谁小谁优）——这是选路题的核心，只说名字等于没说。
- ❌ **顺序不完整**：漏了本地始发、Origin、eBGP 优于 iBGP、IGP metric 到下一跳、最老路由、Router ID 最小等。
- ❌ **没区分厂商**：weight 是 Cisco 私有属性，只在本地有效；H3C 上对应的是 preferred-value。面华三要能说出这个差异。
- ❌ 没有实验细节（怎么配、验证什么现象）。

**正确答案**

> BGP 选路是**逐条比较、一决胜负**，前面一条分出高低就不再往下看。Cisco 的 13 条顺序是：
>
> | 顺序 | 比较项 | 规则 | 方向 |
> |---|---|---|---|
> | 1 | Weight（H3C 叫 Preferred-Value） | 本地私有，只在本地有效 | **越大越优** |
> | 2 | Local Preference | 在 AS 内传播，影响出 AS 的选路 | **越大越优** |
> | 3 | 本地始发 | network 宣告 / aggregate 聚合的路由优先于从邻居学来的 | — |
> | 4 | AS_PATH 长度 | 经过的 AS 越少越优 | **越短越优** |
> | 5 | Origin | IGP(i) > EGP(e) > Incomplete(?) | i 最优 |
> | 6 | MED | 只在相邻 AS 之间比较，默认只比同一 AS 发来的路由 | **越小越优** |
> | 7 | eBGP 优于 iBGP | 同一条路由，从 eBGP 学的优先 | — |
> | 8 | 到 NEXT_HOP 的 IGP metric | 下一跳在 IGP 里越近越优 | **越小越优** |
> | 9 | 等价多路径 | 开了 maximum-path 就负载分担 | — |
> | 10 | 最老的路由 | eBGP 路由中最早收到的优先，减少抖动 | — |
> | 11 | Router ID | 最小者优 | **越小越优** |
> | 12 | 邻居 IP 地址 | 最小者优 | **越小越优** |
> | 13 | Cluster List 长度 | 最短者优（RR 场景） | **越短越优** |
>
> 按作用方向分三类更好记：
> - **影响出方向（本 AS 从哪个出口出去）**：Local Preference（大优）、Weight（大优，仅本地）。
> - **影响入方向（别人怎么进我的 AS）**：AS_PATH（短优，可用 prepend 加长）、MED（小优）。
> - **只在本地/兜底比较**：Origin、eBGP>iBGP、IGP metric、Router ID 等。
>
> 我做的实验：iBGP 里给邻居进来的路由 set local-preference 200，验证本 AS 出口选路切换；用 AS-path prepend 把某条路由加长，验证对端入方向选路变化；用 MED 影响相邻 AS 的入向选择；用 route-map 打 community 做标记，再用 community-list 过滤。
>
> 属性分类也要知道：公认必遵（ORIGIN、AS_PATH、NEXT_HOP）、公认自由决定（LOCAL_PREF、ATOMIC_AGGREGATE）、可选过渡（COMMUNITY、AGGREGATOR）、可选非过渡（MED、ORIGINATOR_ID、CLUSTER_LIST）。

---

## 四、履历与岗位认知

### Q17. 校招的时候有没有投过华三？

**你的回答**：没有。之前投过几个银行的开发岗，没面上，后面想着转网络了。

**评价：5.0 / 10**

- ✅ 诚实。
- ❌ 又是"开发没面上才转网络"的叙事，和 Q3 重复，且强化了"备胎"印象。
- ❌ 没有借机表达"为什么现在特别想来华三"。

**优化答法**

> 校招时没有投过华三，当时还停留在开发方向，投了几家银行的技术岗。后来我确定了走网络方向，考了 CCIE 笔试，先入职了现在的 OLT 自动化测试岗。做下来之后我觉得自己更喜欢网络这条线，也想从测试转到更贴近现网的技术支持，所以这次主动投了华三的海外售后。

---

### Q18. 有同学或者朋友在华三吗？

**你的回答**：有，燕伟宁，西安财经的 IE，前段时间找工作还跟我聊过，他就在那边，好像就坐在你旁边。我们是网上认识的，我先找到华为这边的工作，他刚考完 IE 投简历不顺利，我教他简历怎么写，最后很高兴他能找到华三的工作。

**评价：7.0 / 10**

- ✅ **真实、有温度**，体现你乐于分享、在圈子里活跃，这是加分项。
- ✅ 面试官明显接话了（"他是刚刚来的啊"），说明这个点聊得开。
- ⚠️ 说得略散，细节过多（"好像就坐在你旁边"这种不确定的话可以不说）。
- ⚠️ 注意别让面试官觉得"你是靠关系进来的"——要强调是网上认识、你自己投的。

**优化答法**

> 有，燕伟宁，我们是在网上认识的，他考完 IE 找工作那阵我帮他看过简历，后来他先入职了华三。他跟我讲过这边海外支持的节奏，也是我想来杭州的原因之一。不过这次是我自己投的简历，走正常流程。

---

### Q19. 你对我们这个岗位有什么理解？你认为这个岗位是做什么的？

**你的回答**：华三的二线。一线技术人员解决不了的故障，需要我们这边处理，做远程处理；客户有疑问的话，帮客户解答、帮客户处理。

**评价：5.5 / 10**

- ✅ 核心定位说对了：**二线 = 一线升级上来的问题 + 远程处理 + 客户答疑**。
- ❌ 太单薄，只说了"做什么"，没说"怎么做、对谁负责、交付什么"。
- ❌ 漏了：工单和 SLA、7×24 值班、远程登录/抓包/实验室复现、升级研发、输出根因报告、知识库沉淀、培训一线。
- ❌ 没提"海外"带来的特殊要求：英语沟通、时差、海外代表处协作、文档输出。
- ❌ 没有结合自己：CCIE 底子、自动化脚本能提效、英语。

**正确答案（四点法）**

> 我理解海外售后二线是这个角色：
>
> **第一，接单和响应。** 海外代表处的一线工程师或者客户提工单，按 SLA 响应。一线能处理的现场问题他们自己闭环，处理不了的——配置复杂、涉及协议底层、需要看设备内部日志、需要复现的——升级到二线。
>
> **第二，深度定位。** 二线的价值是"一线做不了的定位"。手段包括：远程登录设备看配置、状态、日志；抓包分析；在实验室搭环境复现；对比版本、查已知问题库；必要时拉研发一起看。最后给出结论：是配置问题、版本 bug、硬件故障还是客户侧问题。
>
> **第三，闭环和输出。** 给出解决方案或规避方案，需要补丁就推动研发出补丁，问题闭环后输出根因分析报告（RCA），把典型案例沉淀到知识库，反过来培训一线，减少同类问题再升级。
>
> **第四，海外岗位的特殊性。** 要跟海外一线和客户用英语沟通，要适应时差和 7×24 值班，文档也要用英文写。
>
> 我觉得自己匹配的点是：CCIE 的协议底子能支撑深度定位；做过 OLT 自动化测试，会写 Python 脚本，可以写批量巡检、日志采集、配置比对的小工具提效；英语能作为工作语言；也接受值班。

---

### Q20. 我看你有一个月的留学经验，英语口语怎么样？

**你的回答**：可以，需要我展示一下吗？

**评价：6.5 / 10**

- ✅ 主动、自信，直接接住了"展示一下"的邀请，态度好。
- ❌ 只说了"可以"，没有给证据（亚琛游学、英文授课、读英文文档、准备英文面试）。
- ⚠️ 注意：那是**暑期游学/交流项目**，不是学位留学，被追问时要如实说清楚，别让人误会。

**优化答法**

> 那段是学校组织的暑期交流项目，在德国亚琛工业大学上英文授课的数据分析课，用 NumPy 和 Jupyter 做数据处理，日常也用英语沟通。平时看英文技术文档、RFC、厂商配置手册没问题，口语能作为工作语言交流。需要的话我可以现在用英文做个自我介绍。

---

### Q21. 你当前薪资多少？

**你的回答**：8200。软通这边 6 个月试用期，试用期工资打八折，到手几乎剩不下来。

**评价：5.5 / 10**

- ✅ 如实回答，数字清楚。
- ⚠️ 主动抱怨试用期打折，虽然是事实，但**第一次沟通薪资就诉苦，容易显得计较**；而且会让对方觉得你"急着涨薪"。
- ⚠️ 8200 这个数偏低，后面谈期望时容易被锚定。
- ✅ 隐含信息有用：外包、试用期 6 个月、打折——这些是合理的离职/跳槽理由，但要换个说法。

**优化答法**

> 现在月薪是 8200，在东莞华为这边做 OLT 自动化测试，是软通的编制，6 个月试用期、试用期八折。薪资这块我了解外包的天花板，这也是我想转原厂的原因之一——更看重平台和长期成长。

---

## 五、英文口语环节（同事加入）

> 面试官叫来同事黄林，说明"简单聊一下，技术也可以"。对方语速正常，态度友好，全程给了你充分时间（"take your time"）。

### Q22. Could you briefly introduce yourself and maybe start with your education background? Which project are you most proud of?

**你的回答（原文整理）**

> I'm [Name]. I graduated from [University], and I majored in Computer Science. In network, I just passed the CCIE writing exam and have CCNP level. In programming, I know Java, C++, and C++ and Python. My graduation work is an Android-based attendance system written by Java. I can use Python to write some script to do automation work, and I also can use Python to do some data analysis. In Linux and service, I know the basic Linux command and I also know the shell script. And in service, I know the basic service hardware like RAID and so on. That's my introduce. Thank you.

**评价：6.0 / 10**

- ✅ **敢开口、能连续说完**，内容完整，对方完全听懂了，这是最大的加分项。
- ✅ 结构照搬了中文自我介绍，信息点齐全（学校、认证、语言、毕设、脚本、Linux、硬件）。
- ❌ **没有回答"最自豪的项目"**。对方明确问了 which project are you most proud of，你只做了自我介绍，项目一笔带过（毕设一句话），这是**审题遗漏**。
- ❌ 语法/用词错误：
  - "I'm graduated from" → **I graduated from**
  - "I study computer science in the school" → **I majored in Computer Science**
  - "CCIE writing exam" → **CCIE written exam**
  - "I know Java, C++, and C++ and Python" → 重复了 C++
  - "my graduation work" → **my graduation project**
  - "write some script" → **write scripts**
  - "in Linux and service" → **Linux and servers**（service 是服务，server 才是服务器）
  - "That's my introduce" → **That's my self-introduction**
- ❌ 发音/流利度：卡顿较多，句式重复（"I can use Python to..." 说了两遍）。
- ⚠️ 语速偏快（面试官后面专门提了），英文里语速快+语法错会放大理解难度。

**更好的英文回答（约 70 秒，背熟）**

> Good morning. My name is [Name]. I graduated from [University] this June, majoring in Computer Science and Technology. Right now I'm working in Dongguan at Huawei, as an automation test engineer for OLT products — I write Python scripts to automate the testing of OLT features.
>
> On the networking side, I've passed the CCIE written exam and completed all the CCNP content. I'm comfortable with routing and switching — OSPF, BGP, VLAN, STP and QoS — both configuring them and explaining how they work.
>
> On the programming side, I use Java, C++ and Python. My graduation project was an Android-based attendance and location system written in Java. In my current job, I use Python every day to write test scripts and do some data analysis.
>
> About the project I'm most proud of — it's the QoS rate-limiting automation I did for the OLT. The OLT shares uplink bandwidth among PON users, so QoS limits each user's traffic with CIR and PIR. I wrote scripts that configure the traffic profile, generate traffic at 80%, 100% and 120% of CIR, and check that the forwarded traffic matches the expected result. It saved a lot of manual testing time and is now part of our regression suite.
>
> That's my introduction. Thank you.

**关于"最自豪的项目"的英文 STAR 模板（备用）**

> The project I'm most proud of is the QoS rate-limiting automation on the OLT.
> **Situation**: OLT is the office-end device for home broadband. It shares uplink bandwidth among many ONU users, so QoS is used to guarantee each user's committed bandwidth.
> **Task**: My job was to turn the manual QoS test cases into Python automation scripts.
> **Action**: I configured the traffic profile with CIR/PIR and CBS/PBS, bound it to the service flow, used a traffic generator to send traffic at 80%, 100% and 120% of CIR, and wrote assertions on the port statistics.
> **Result**: The scripts run automatically in every regression, so we can catch QoS issues much earlier, and it reduced manual testing from hours to minutes.

---

### Q23. Why are you interested in this position?

**你的回答（原文整理）**

> When I was in university, I wanted to do development, but AI is coming, and I'm also not good at developing. So I want to change my job direction and choose the network. I think it's a stable industry, so as I work for long I can have better technical skills, and I can work in this industry for a long time.

**评价：5.0 / 10**

- ✅ 能表达完整意思，对方听懂了。
- ❌ **内容很危险**："I'm not good at developing""AI is coming"——在面试里主动说自己不擅长某件事，会让人怀疑你的自信和能力；"AI 来了"这个理由也显得被动。
- ❌ 只讲了"我为什么离开开发"，**没讲"为什么是这个岗位"**：海外技术支持、英语、客户沟通、二线深度定位，这些你一个都没提。
- ❌ 语法："I also don't good at" → "I'm not good at"；"change my job life" → "change my career direction"；"as I work for long" → "as I gain more experience"。
- ⚠️ 句子碎，缺少连接词，听起来像边想边说。

**更好的英文回答**

> Three reasons.
>
> First, **I enjoy networking more than pure development**. I like that problems in networking have clear answers — you can see the packets, check the neighbor state, and find the root cause. I've passed the CCIE written exam, and I want to keep growing in this direction.
>
> Second, **this position matches my strengths**. It's an overseas technical support role, so English is important — I studied in an English-taught program in Germany and I'm used to reading English technical documents. I also write Python scripts every day, so I can help automate log collection or batch checks to make the team more efficient.
>
> Third, **I want to work with customers and real networks**. Testing is important, but I want to be closer to real customer issues. Troubleshooting with engineers from different countries is exactly the kind of work I want to do for a long time.

---

### Q24. Have you had any networking troubleshooting experience?

**你的回答（原文整理）**

> I just do some experiments, like OSPF experiment and BGP experiment. I don't have real troubleshooting experience.

**评价：5.0 / 10**

- ✅ 诚实，没有编造现网经验。
- ❌ **太短、太消极**，一句"没有"就结束了，没有把实验中的排障、工作中的问题定位转化成经验。
- ❌ 其实你有：搭实验时邻居起不来、路由不通、脚本跑挂定位——这些都是 troubleshooting，只是场景不同。

**更好的英文回答**

> I haven't worked on live customer networks yet, but I do have troubleshooting experience in labs and in my current job.
>
> In labs, when I built OSPF and BGP topologies, I often ran into problems like neighbors stuck in ExStart, routes not being selected, or iBGP routes not reachable. I learned to check layer by layer — interface and MTU first, then neighbor state and logs, then routing tables.
>
> In my current job, when an automation script fails, I have to decide whether it's a script issue, a configuration issue, or a real device bug. That means reading logs, comparing expected and actual results, and reproducing the problem. So I'm comfortable with a structured troubleshooting process.

---

### Q25. Two devices are connected in the same network but cannot communicate. How would you troubleshoot?

**你的回答（原文整理）**

> First I want to know whether it's a router, a switch, or a computer. Then I want to know whether it's a Layer 2 switch or a Layer 3 switch. If it's a Layer 2 switch, I will check the port — if the port is down or not. Then I will check if the switch got the other switch's MAC address. If those are okay, that means Layer 2 is okay, then I will check Layer 3, I will check the routing table. That's what I can think of.

**评价：5.5 / 10**

- ✅ **思路是对的**：先明确设备类型，再分层排查（端口 → MAC → 路由表），这是标准的分层思路。
- ✅ 主动澄清设备类型（二层还是三层），有排障意识。
- ❌ 卡顿明显，中途中文脱口而出（"code 是怎么说来着"），影响了流畅度。
- ❌ 覆盖不全：漏了 VLAN 配置（access/trunk、allowed VLAN）、生成树状态（端口被 STP 阻塞）、IP 地址/掩码/网关、ARP、ACL、双工/速率、错包。
- ❌ 没有说验证手段（ping、tracert、display arp、抓包）和"从下往上"的完整顺序。

**更好的英文回答（分层框架，背熟）**

> I would troubleshoot layer by layer, from bottom to top.
>
> **First, physical layer.** Check whether the link is up, whether the cable and transceiver are okay, and whether the port has CRC errors or is in an error-down state. Also check speed and duplex.
>
> **Second, Layer 2.** Check the VLAN configuration — whether both ports are in the right VLAN, whether the trunk allows that VLAN, and whether the native VLAN matches. Then check the MAC address table to see if the switch has learned the peer's MAC. Also check STP — the port might be blocked, or the topology might have changed. And check port security or ACLs that might drop traffic.
>
> **Third, Layer 3.** Check whether both devices are in the same subnet with the correct mask, whether the gateway is reachable, and whether the routing table has the right entry. Check ARP to see if the IP has been resolved to a MAC.
>
> **Finally, verify with tools.** Ping the gateway and the peer, use tracert to see where it stops, check the ARP table, and capture packets on the interface to see whether the packets arrive and whether the reply comes back.
>
> If all of that looks correct, I would check logs, CPU, and whether there is a known issue with the software version.

---

## 六、HR 收尾环节

### Q26. 你老家在哪？

**你的回答**：安徽黄山，离杭州开车就 3 个小时，挺近的。

**评价：7.0 / 10**

- ✅ 回答干净，主动补"离杭州近"是很好的稳定性信号。
- ✅ 黄山（录音识别为"环山"）注意以后说清楚。

---

### Q27. 期望薪资多少？

**你的回答**：11000 到 12000 吧，杭州毕竟消费也挺高的，我在这待了 4 年了。

**评价：5.5 / 10**

- ✅ 给了区间，没有咬死一个数。
- ❌ **涨幅偏高**：8200 → 11000~12000，涨幅 34%~46%，对于应届 + 外包背景，需要更强的理由支撑。
- ❌ **理由太弱**："杭州消费高"是生活成本理由，不是能力理由。面试官不会因为你要租房就多给钱。
- ❌ 没有问薪资结构（几薪、有没有值班费、补贴、试用期是否打折），直接报数容易被压。

**优化答法**

> 我现在是 8200，期望在 11k 到 12k 这个区间。主要是基于三点：一是我已经过了 CCIE 笔试，协议底子在；二是我现在做的就是网络设备的自动化测试，能写脚本，不只是纯测试执行；三是海外售后要值夜班、要英语沟通，这块我都能接受。具体也想了解一下咱们这边的薪资结构，比如是几薪、值班费怎么算、试用期是否全额。

---

### Q28. 你还有什么想问的？（你问：我哪些地方需要改进？技术哪方面要加强？）

**面试官反馈（原话大意）**

> 技术的话，你考过 CIE，底子还在，可能隔很久没用，但对概念有印象；今年毕业，技术层面我觉得可以；口语也是一个优势；但个人语速稍微快了一点。

**评价：8.0 / 10（反问质量高）**

- ✅ 这是全场最好的一个问题：**直接把面试官的评价拿到了**，而且得到了明确的正向反馈。
- ✅ 面试官的反馈信息量很大：技术可以、口语是优势、语速快。说明**你在这个面试官这里印象是正面的**。
- ⚠️ 可以再追问一句："如果后续有二面，您建议我重点准备哪一块？"——能拿到更具体的准备方向。
- ⚠️ **语速快必须改**：以后回答每个问题，刻意放慢，句号处停顿半秒，技术名词咬清楚。

---

### Q29. 反问：工作强度怎么样？几点上下班？加班一周几天？

**你的回答**：接受，"我了解这个行业都这样"。

**面试官回答**：没有加班，但有值班；小夜可能上到 10 点；不是每天；值班额外算钱；对外承诺 7×24 支持，后面晚上也要上班。

**评价：7.0 / 10**

- ✅ 态度好，没有表现出抗拒。
- ✅ 问得实际，值班信息对决策很重要。
- ⚠️ 可以问得更细：值班频率（一周几次/一月几次）、有没有大夜、怎么调休、法定节假日怎么排、on-call 补贴标准、海外时差怎么覆盖。

**优化答法**

> 值班我完全能接受，7×24 的岗位本来就是这样。想再确认一下：值班大概什么频率？大夜和小夜怎么轮？值班之后有没有调休？另外海外支持有时差，夜班主要是对应哪个区域？

---

### Q30. 除了我们这边，还在面其他公司吗？

**你的回答**：还有一个 AWS 的外包，在宁夏中卫；还有一个北京的公司也在面。但还是希望来杭州，因为离家近。

**评价：6.5 / 10**

- ✅ 诚实，也说明你手上是有机会的，有一定议价空间。
- ✅ "希望来杭州、离家近"是真实的稳定性理由，面试官认这个。
- ⚠️ "AWS 外包、宁夏中卫"这种细节可以简化，重点放在"杭州是首选"。
- ⚠️ 后面被追问"为什么在杭州读书却没留在杭州"，你答"找不到工作，9 月投了半个多月，这边 offer 下得快，空窗期不能太长"——**诚实但略显被动**，可以讲得更主动一点。

**优化答法**

> 有在面一两个机会，但杭州是我第一选择，因为家离得近，我也在杭州读了四年书，长期想在这边定居。之前毕业时先接了东莞这边的 offer，是不想空窗期太长，先积累设备经验；现在有机会回杭州做海外支持，我会优先考虑。

---

### Q31. 在华为软通有机会转正吗？60 和 30 怎么区别？

**你的回答**：没有。要转正得是 30 和 00 编制。60 就是 ODC，完全外包；30 是 OD，跟外企德科签。这边 60 强度也不小，一周基本两到三天加班。

**评价：6.5 / 10**

- ✅ 对编制体系了解清楚，回答准确。
- ✅ 说明了离职原因（没转正通道、强度大），是合理的。
- ⚠️ 说"一周两到三天加班"时注意语气，别变成抱怨；可以客观陈述，然后落到"我想找一个能长期积累、有成长空间的平台"。

**优化答法**

> 我现在是 60 编制，属于纯 ODC 外包，没有转正通道；30 是 OD，签德科；要转正编得走 30 或 00 的通道。所以从长期看，外包的成长空间有限，我想趁现在积累的设备经验，去原厂做更深入的技术支持。

---

## 七、知识补漏卡（速查）

### 7.1 Route-Map / 路由策略 / 策略路由

| 概念 | 一句话 | 工具 |
|---|---|---|
| 路由策略 Routing Policy | 管**路由**：进不进路由表、带什么属性、发不发出去 | route-map / route-policy、prefix-list、filter-policy、distribute-list |
| 策略路由 PBR | 管**报文**：按源地址/端口/协议指定下一跳，先于路由表 | policy-based-route |
| 路由过滤 | 路由策略的子集，纯过滤 | ACL、prefix-list、filter-policy |

Route-map 结构：seq 节点 → match（ACL/prefix-list/as-path-list/community-list/接口/下一跳/tag）→ set（metric/metric-type/tag/local-pref/weight/community/next-hop）→ 自上而下首个匹配即执行 → 末尾隐含 deny。

### 7.2 OSPF 状态机与卡状态排查

| 状态 | 关键动作 | 卡在这里的常见原因 |
|---|---|---|
| Down | 未收到 Hello | 链路 down、接口未使能、组播被拦 |
| Init | 收到 Hello 但列表里没自己 | 单向链路、ACL 只放行单向、认证失败 |
| 2-Way | 双向可见，广播网选 DR/BDR | DROther 之间本就停在这（正常）；DR 选举异常 |
| ExStart | 选主从（Router ID 大者为 Master），空 DD | **MTU 不一致**、Router ID 冲突、单通、ACL 拦 DD |
| Exchange | 交互 DD（LSA 摘要） | MTU、链路误码、区域 ID 不匹配 |
| Loading | LSR/LSU/LSAck 请求缺失 LSA | LSA 传不过来、MTU、链路质量差 |
| Full | LSDB 同步完成 | — |

命令：`display ospf peer`、`display ospf interface`、`display ospf error`、`display logbuffer`、`display interface`（看 MTU）。

### 7.3 MTU 速记

- MTU = IP 层最大报文长度，以太网默认 **1500**（不含二层头）。
- 以太网帧最大 **1518**（14 头 + 1500 + 4 FCS），带 VLAN tag **1522**。
- OSPF 报文 **DF 置位、不分片** → 大 MTU 端发的 DD 被小 MTU 端丢弃 → 卡 ExStart。
- Cisco 默认检查 MTU（`ip ospf mtu-ignore` 关闭检查）；H3C 默认不检查（`ospf mtu-enable` 开启检查）。
- 路径 MTU 测试：`ping -f -l 1472`（1472 + 8 ICMP + 20 IP = 1500）。
- 其他影响：TCP MSS 协商、隧道封装后有效 MTU 变小、小包通大包不通。

### 7.4 BGP 选路 13 条（Cisco 顺序）

Weight(大) → Local-Pref(大) → 本地始发 → AS_PATH(短) → Origin(i>e>?) → MED(小) → eBGP>iBGP → 到 NEXT_HOP 的 IGP metric(小) → 等价多路径 → 最老 eBGP 路由 → Router ID(小) → 邻居 IP(小) → Cluster List(短)。

方向记忆：**出方向看 Local-Pref（大）、Weight（大）；入方向看 AS_PATH（短）、MED（小）**。
H3C 差异：没有 Weight，对应 **Preferred-Value**（本地有效，大优）。

### 7.5 ONU 注册上线排障四层

1. **物理层**：上电、光模块收发光、光衰、光纤/法兰盘/分光器、距离。
2. **PON 链路**：PON 口使能、自动发现、`display ont autofind`、帧同步/测距。
3. **认证**：SN/密码/LOID、白名单、黑名单、认证模式。
4. **业务**：线路模板（T-CONT/GEM）、业务模板（VLAN）、业务流（service-port）、DBA、打流验证。
5. 兜底：版本兼容、已知问题、日志/抓包提开发（带复现步骤和时间点）。

### 7.6 英文面试高频错句修正

| 你说的 | 应说 |
|---|---|
| I'm graduated from... | I graduated from... |
| I study computer science in the school | I majored in Computer Science |
| CCIE writing exam | CCIE written exam |
| I'm not good at developing | I'm more interested in networking / I enjoy networking more |
| change my job life | change my career direction |
| write some script | write scripts |
| in Linux and service | Linux and servers |
| That's my introduce | That's my self-introduction |

---

## 八、二面 / 后续准备清单

### 8.1 必须补的 5 个知识点（按优先级）

1. **排障分层框架**（物理 → 二层 → 三层 → 应用 → 验证），中文和英文各准备一版，任何排障题都套这个框架答。
2. **OSPF 卡状态排查**：7 个状态各自卡住的原因 + 查看命令 + 解决办法（重点 ExStart/Exchange 的 MTU 和 Router ID）。
3. **MTU 原理**：MTU vs 帧长、DF 不分片、路径 MTU 测试、MSS 调整。
4. **Route-Map / 路由策略 / 策略路由** 三者区分 + H3C 对应命令（route-policy）。
5. **BGP 选路 13 条完整顺序 + 方向 + H3C 的 Preferred-Value 差异**。

### 8.2 表达训练

- **语速放慢**：每句话结尾停顿半秒；技术名词（ExStart、Local Preference、OMCI）咬清楚。
- **先人话后术语**：任何技术回答，第一句用大白话给结论/类比，第二句再展开细节。
- **回答结构**：结论 → 分层/分点 → 例子 → 兜底（怎么验证/怎么排错）。控制在 60–90 秒。
- **英文**：把 Q22、Q23、Q25 三段英文答案背到能自然说出；每天朗读 15 分钟；准备 3 个英文项目故事（QoS 自动化、ONU 注册排查、OSPF 实验排障）。

### 8.3 面试前要确认的问题（二面可以问）

- 二线团队规模、覆盖区域（亚太/欧洲/中东等）、值班轮转方式。
- 新人培养机制：有没有导师、前三个月做什么、什么时候能独立接单。
- 岗位考核指标：工单量、响应时效、解决率、客户满意度？
- 后续发展路径：二线 → 专家/产品线/管理？
- 薪资结构：几薪、值班费、补贴、试用期是否全额、年终奖口径。

### 8.4 心态提醒

- 这场面试官对你的评价是正面的（"底子还在""技术可以""口语是优势"），**不要因为几个技术题没答好就否定自己**。
- 你最大的差异化优势是：**CCIE 笔试 + 真实 OLT 设备测试经验 + Python 自动化 + 英语**，这个组合对应届生来说不多见。回答任何问题时，尽量往这四个标签上靠。
- 被问住时不要直接说"不太清楚"，用这个句式过渡："这个点我了解得不够深，但我的理解是……我回去会补一下。"——展示思路比展示记忆更重要。

---

## 九、逐题索引（方便二刷）

| 编号 | 问题 | 模块 | 自评 |
|---|---|---|---|
| Q1 | 自我介绍 | 开场 | 6.0 |
| Q2 | 服务器硬件是工作相关吗 | 开场 | 6.5 |
| Q3 | CCIE 是工作前考的吗？为什么转网络 | 动机 | 5.5 |
| Q4 | CCIE 知识对现在工作有帮助吗 | 动机 | 6.0 |
| Q5 | OLT 跟 GPON/EPON 是一回事吗 | 业务 | 6.5 |
| Q6 | ONU 无法注册上线怎么排查 | 排障 | 5.0 |
| Q7 | 会不会看代码层面的注册过程 | 排障 | 4.5 |
| Q8 | 怎么把手工流程变成自动化脚本，举例 QoS | 自动化 | 5.5 |
| Q9 | 用通俗的话再说一遍 | 自动化 | 6.5 |
| Q10 | 开发工作是流程化的吗 | 自动化 | 6.0 |
| Q11 | Route-Map 是什么协议 | 路由 | 4.0 |
| Q12 | 路由策略和策略路由的区别 | 路由 | 4.0 |
| Q13 | OSPF 邻居状态机 | 路由 | 6.0 |
| Q14 | OSPF 卡在 ExStart 的原因 | 路由 | 5.0 |
| Q15 | MTU 不一致影响什么 | 路由 | 3.5 |
| Q16 | BGP 用过哪些选路属性 | 路由 | 5.0 |
| Q17 | 校招投过华三吗 | 履历 | 5.0 |
| Q18 | 有同学朋友在华三吗 | 履历 | 7.0 |
| Q19 | 对岗位的理解 | 岗位 | 5.5 |
| Q20 | 留学经验、英语口语怎么样 | 岗位 | 6.5 |
| Q21 | 当前薪资 | 薪资 | 5.5 |
| Q22 | 英文自我介绍 + 最自豪的项目 | 英语 | 6.0 |
| Q23 | 为什么对这个岗位感兴趣 | 英语 | 5.0 |
| Q24 | 有没有排障经验 | 英语 | 5.0 |
| Q25 | 两台设备同网段不通怎么排查 | 英语 | 5.5 |
| Q26 | 老家在哪 | 收尾 | 7.0 |
| Q27 | 期望薪资 | 薪资 | 5.5 |
| Q28 | 反问：我哪里需要改进 | 反问 | 8.0 |
| Q29 | 反问：工作强度、加班、值班 | 反问 | 7.0 |
| Q30 | 还在面哪些公司 | 收尾 | 6.5 |
| Q31 | 软通转正、60 与 30 的区别 | 收尾 | 6.5 |

---

*复盘生成：WorkBuddy · 2026-12-23*
