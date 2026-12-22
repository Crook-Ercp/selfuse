# Summary of network engineer interview questions (including reference answers) · M4 polished version

> **Compilation date**: 2026-12-20
> **Material source**: `D:\面试` Transcription of all interview recordings (including written test records), a total of 20 interviews/communications + 2 industry senior exchanges (only the technical test points are taken)
> **Organization Principles**:
> 1. Only keep **technical questions** (protocol principles, equipment configuration, troubleshooting, testing methods, Linux/Python, data center, etc.); personal information questions such as self-introduction, family situation, salary, reasons for leaving, career planning, etc. will not be included.
> 2. When the same question appears repeatedly in multiple interviews, it will be merged into one question and all sources will be listed in the "Occurrences" to facilitate the determination of the frequency.
> 3. Each question is given a **reference answer** (can be recited directly). Some questions are accompanied by "error-prone points/original interview performance", which are pitfalls that I have encountered in real life.

---

- [Overview of Interview Sessions](#overview)
- [Group 1: Network Basics and Forwarding Principles](#g1)
- [Q1. Which layers are the OSI seven-layer model and the TCP/IP model? What are the functions and typical protocols of each layer? ](#q1)
- [Q2. Which IP addresses cannot be used as public network addresses? (Private address and special address)](#q2)
- [Q3. What is the principle of layer 2 forwarding? What information is in the MAC address table? Is the MAC learned on the ingress interface or the egress interface? ](#q3)
- [Q4. After receiving the frame, how to deal with hits/misses in the destination MAC lookup table? What is the relationship with ARP? ](#q4)
- [Q5. When PC1 accesses PC2 on another network segment, what is the complete Layer 3 forwarding process? (The first message after clearing ARP/MAC)](#q5)
- [Q6. What is the basis for judging whether a Layer 3 switch performs Layer 2 forwarding or Layer 3 forwarding? ](#q6)
- [Q7. How to implement cross-VLAN communication? What is the difference between single-arm routing and SVI (VLANIF)? ](#q7)
- [Q8. What are the types of switch ports? How do they handle VLAN tags? ](#q8)
- [Q9. What configurations are generally required to deploy a new switch/router? ](#q9)
- [Q10. What is MTU? What problems can result from inconsistent MTUs? How to troubleshoot? ](#q10)
- [Q11. The two optical interfaces of the switch cannot come up. How to troubleshoot? How to distinguish single-mode/multi-mode optical fiber? ](#q11)
- [Q12. What is the difference between IPv4 and IPv6? ](#q12)
- [Group 2: Overview of routing protocols and static routing](#g2)
- [Q13. How are routing protocols classified? What are the common routing protocols and what are their differences? ](#q13)
- [Q14. What are EIGRP, OSPF, BGP, and multicast? Which one is "easy to use" and what's the difference? ](#q14)
- [Q15. Three routers are interconnected (or three layer 3 switches are connected in series). How to configure the network to connect it? ](#q15)
- [Q16. We already have OSPF, why do we need BGP? What's the difference between the two? ](#q16)
- [Group 3 OSPF](#g3)
- [Q17. Introduce OSPF: basic principles, area division, and working process? ](#q17)
- [Q18. The simplest configuration of two devices equipped with OSPF? How to view the results? What is the difference between OSPF and BGP in how they write masks when announcing networks? ](#q18)
- [Q19. What are the 7 states of the OSPF neighbor state machine? What work does each state accomplish? ](#q19)
- [Q20. The OSPF neighbor of two devices cannot be established. How to troubleshoot by status? ](#q20)
- [Q21. What LSA types are there in OSPF? What are the functions of each type? (Category 1/2/3/4/5/7)](#q21)
- [Q22. What is the role of Type 4 LSA? In what scenarios is Type 2 (Network LSA) not used? ](#q22)
- [Q23. What is the difference between Stub / Totally Stub / NSSA / Totally NSSA? How is Type 7 different from Type 5? ](#q23)
- [Q24. Tell us about the most successful OSPF multi-area experiment you have ever done (topology, virtual links, redistribution, filtering)? ](#q24)
- [Group 4: BGP](#g4)
- [Q25. What messages need to be exchanged to establish a BGP neighbor? How is the process (state machine)? ](#q25)
- [Q26. How to do simple configuration of BGP? (Huawei VRP/Cisco)](#q26)
- [Q27. What information will be displayed in the BGP neighbor table (show neighbor)? What are the commonly used verification commands? ](#q27)
- [Q28. What is the difference between EBGP and IBGP? Why are route reflectors (RRs) and confederation needed? ](#q28)
- [Q29. There are more than 100 BGP routes and I only want to allow 10 of them. How to filter them? ](#q29)
- [Q30. What are the BGP routing principles? AS100 receives one 8.8.8.0/24 from AS200 and AS300. Can an equal-cost route be formed? How to make it equivalent? ](#q30)
- [Q31. AS100 has two exits (AS200, AS300). How to control the traffic to go through the AS200 exit when accessing 8.8.8.0/24 from the intranet? ](#q31)
- [Group 5: Switches, Layer 2 features and high availability](#g5)
- [Q32. How to configure link aggregation? (Huawei Eth-Trunk/Cisco Port-Channel/H3C Bridge-Aggregation)](#q32)
- [Q33. What is LACP? How to interact (LACPDU fields)? What happens when the configurations at both ends are inconsistent? ](#q33)
- [Q34. What are the differences between the three first-hop redundancy protocols VRRP, HSRP, and GLBP? How to configure? ](#q34)
- [Q35. What types of BPDU are there in STP? Do you understand TC messages (topology changes)? ](#q35)
- [Q36. What is switch stacking? What's the purpose? What are the risks? ](#q36)
- [Group 6: Access Network and Application Protocol (DHCP/Authentication/Multicast/OLT)](#g6)
- [Q37. How many messages does DHCP have? What is the complete interaction process? ](#q37)
- [Q38. What is the difference between DHCP Relay and ordinary DHCP? How to troubleshoot if the terminal cannot obtain the address in the relay scenario? ](#q38)
- [Q39. How to configure the authentication method to log in to the switch/router (RADIUS/AAA/SSH)? What is 3A? ](#q39)
- [Q40. Do you understand PoE? Have you ever been exposed to access authentication (802.1X)? ](#q40)
- [Q41. What is the role of IGMP? What versions are there? How is the work process? ](#q41)
- [Q42. How to build a topology and simulate a multicast experiment? What is the difference between PIM-DM and PIM-SM? ](#q42)
- [Q43. Starting from the host requesting a multicast program, how do IGMP, PIM and multicast forwarding entries cooperate to deliver traffic? ](#q43)
- [Q44. How to simulate a host to join the multicast and send multicast traffic during multicast testing? Why doesn't ping work? ](#q44)
- [Q45. What is OLT / ONU / PON? How much do you know about access equipment? ](#q45)
- [Group 7 Network Security and Policy Control](#g7)
- [Q46. What are the types of ACLs? What is the number range? Which one should be used to limit only the source IP? ](#q46)
- [Q47. What are the differences between ACL and route-map (route-policy) and their respective application scenarios? ](#q47)
- [Q48. What are the differences between static routing, policy routing (PBR), and routing policy (Route-Policy)? Priorities and applicable scenarios? ](#q48)
- [Q49. How much do you know about network security? How well do you master firewalls? ](#q49)
- [Q50. Computer room network planning: What equipment should be purchased and how to connect it? What equipment should be purchased for security? ](#q50)
- [Q51. When a customer gives you a server, how do you do a security check (security check/reinforcement) for him? ](#q51)
- [Group 8 Data Center, Cloud, Virtualization and WAN Architecture](#g8)
- [Q52. Tell us about the Spine-Leaf network architecture? ](#q52)
- [Q53. Is Spine-Leaf more suitable for east-west or north-south traffic? How is it different from the traditional three-tier architecture? ](#q53)
- [Q54. How much do you know about virtualization? What is the difference between Type 1 virtualization and Type 2 virtualization? Have you ever deployed? ](#q54)
- [Q55. How much do you know about storage? What are RAID 0/1/4/5/6/10 and what are the differences? ](#q55)
- [Q56. What does the database know? How to achieve high availability in relational databases? ](#q56)
- [Q57. Do you know SDN / SD-Access / SD-WAN / VXLAN? Let’s talk about their respective principles and compositions. ](#q57)
- [Q58. How to deploy an MPLS L3VPN network? What technologies are involved? ](#q58)
- [Q59. When choosing a location for IDC computer room construction in a new country (such as Thailand), what dimensions would you consider? ](#q59)
- [Q60. European countries are scattered and transnational networks are unstable. How to design a stable and reliable European computer room architecture? Do you know European operators/Vodafone? ](#q60)
- [Q61. How to design the daily operation and network monitoring system in a global multi-computer room and dispersed user architecture? What monitoring indicators should we pay attention to? ](#q61)
- [Q62. Have you ever used AWS or domestic cloud services? How is the cloud network different from the traditional network? ](#q62)
- [Group 9 Linux, Python and Automation](#g9)
- [Q63. How well do you master Linux? What are the commonly used commands? How to change permissions? ](#q63)
- [Q64. What does df / free do? How can I check the disk size occupied by each folder, find large files and clean them with a shell script? ](#q64)
- [Q65. Do you know about Linux server hardware? What hardware does the server consist of and how to check it? ](#q65)
- [Q66. How to troubleshoot when a user cannot log in to the server? What if you can't even ping? How to configure the network in Linux? ](#q66)
- [Q67. How good is your Python ability? What can you do with Python in network engineering/testing? ](#q67)
- [Q68. What is the relationship between automated testing framework AW / SAW? How do you develop a script? ](#q68)
- [Q69. Now that AI assists in writing scripts, why do we still need manual control? How to check AI-generated scripts? The impact of AI on network engineers? ](#q69)
- [Group 10: Network Testing Project (QoS/Use Case Design/Defects)](#g10)
- [Q70. Do you understand the basic process of testing? What exactly does a network testing position do? ](#q70)
- [Q71. How to design functional test cases? Please talk about a complete use case execution process (delivering configuration or traffic, verification, recovery). ](#q71)
- [Q72. What is QoS? What features are included? What is the difference between PQ and WRR, and how to deploy it? ](#q72)
- [Q73. What is CAR/two-speed three-color barrel (trTCM)? How to determine the color of packets? ](#q73)
- [Q74. Tell me about the QoS speed limit automation project you did: how to distribute the script, how to judge whether the use case passes, and is there any flow verification? ](#q74)
- [Q75. From a testing perspective, what should be tested for LACP link aggregation? ](#q75)
- [Q76. What defects (problems) have you found in your work? Why does the QoS template return General Error when it reaches the upper specification limit? ](#q76)
- [Q77. How many scripts can you develop in one day? How is efficiency affected? How does automated testing ensure coverage? ](#q77)
- [Group 11 Troubleshooting and Scenario Design](#g11)
- [Q78. A certain computer room reported network jitter and instability. What is your troubleshooting idea? ](#q78)
- [Q79. How would you troubleshoot a loop? What are the common phenomena of loops? ](#q79)
- [Q80. From what aspects will you troubleshoot hardware problems? Why do you want to check MTU? ](#q80)
- [Q81. The network in an old hotel is very slow. How to determine the problem and solve it? ](#q81)
- [Q82. How do you understand the job responsibilities of Apple’s NOC? What is the relationship between macOS and Linux? What would you do if you found an abnormality and were on duty 5 minutes before shift handover? ](#q82)
- [Q83. Tell me about the most complex/successful project or experiment you have ever done (STAR ​​full expression)? ](#q83)
- [Q84. What is your graduation project? Technology stack, implemented functions, table structure, the most complex query, and technical difficulties? ](#q84)
- [Q85. What open source projects have you studied? Tell us about the technical details (Face AI Lab)? ](#q85)
- [Q86. In English, please introduce the biggest challenge/solution process/review (STAR) you encountered in your work? ](#q86)
- [Q87. You have only done experiments on the simulator and have never touched a real machine. How do you answer? Do you know the new H3C product line? ](#q87)
- [Q88. What should I do if I am asked about CAR, WRR, two-speed three-color barrel (or other unfamiliar technologies) on my resume? ](#q88)
- [Q89. How do you answer questions about job requirements when the interviewer asks "Do you have any questions?" ](#q89)
- [Attachment: List of frequently missed points in the answers (go over it 10 minutes before the exam)](#appendix)

---

<a id="overview"></a>
## Overview of interview sessions

| # | Company / Round | Position Direction | Characteristics of Technical Questions |
|---|---|---|---|
| 1 | Shanghai Nair · Yifian | Network operation and maintenance outsourcing (Cisco/Huawei/Fortnite, BGP dedicated line) | OSPF/BGP configuration and state machine, link aggregation, VRRP, authentication login |
| 2 | Aibo on the Cloud · Written test + one side | IT/Network Operation and Maintenance (fresh graduates) | Written test Linux/network/operation questions; BGP filtering, security detection, troubleshooting |
| 3 | Nanjing Ruihai · Yifian | Network Engineer (IDC/Integration) | OSPF, BGP, SDN, Linux commands, RAID, virtualization, database |
| 4 | Nanjing Ruihai · 2nd side | Network Engineer (IDC/Integration) | Spine-Leaf, stacking, DHCP, ACL, virtualization, project details |
| 5 | Hangzhou Microgroup · HR preliminary screening | Global supply chain network / intelligent routing VPN | Only confirm programming language and global network experience (low technical content) |
| 6 | Brother Wen Kunchuan · HR first interview | Production network/public control network engineer | No technical questions (HR only introduces the position direction) |
| 7 | Shenzhen CA · Technical aspect | Computer room network operation and maintenance + network security | Technical aspect is broad but shallow: network planning, security equipment, Python, Linux |
| 8 | iSoftStone · One side | Huawei access equipment test (OLT) | Layer 2/Layer 3 forwarding, DHCP, multicast, ACL/route-map, Python |
| 9 | iSoftStone · Side 2 | Network equipment testing | Layer 2/Layer 3 forwarding, DHCP, graduation project, Linux, access equipment |
| 10 | iSoftStone · Three Sides | Network Testing | OSI Layer 7, Network Layer Protocol, OSPF Experimental Project, Testing Process |
| 11 | H3C after-sales outsourcing · Technical aspect | After-sales network engineer (400 hotline) | Layer 2 and 3 forwarding, DHCP, interface type, OSPF, policy routing |
| 12 | Huaxun · Network Engineer | Network Delivery Engineer | OSPF neighbor troubleshooting and multicast application scenarios |
| 13 | Baishan Cloud · Network Engineer | Network Engineer (CDN/overseas IDC) | Troubleshooting ideas (jitter/loop/MTU/hardware), IDC site selection, CDN, monitoring |
| 14 | Apple · NOC second page | iCloud NOC (Guizhou on the cloud) | NOC responsibilities, macOS/Linux, English project description, duty handover |
| 15 | Beijing H3C · Network Engineer 1st | Second-line remote technical support (overseas) | Static routing networking, ARP/MAC process, STP BPDU, BGP routing/equivalence, DHCP relay troubleshooting |
| 16 | Beijing H3C · Network Engineer II | Technical Support | Mainly experienced and stable communication, with few technical questions (OLT, H3C product line) |
| 17 | H3C · Test post | Network equipment testing (switch) | QoS, PQ/WRR, two-speed three-color bucket, LACP principle, OSPF LSA, automation framework |
| 18 | H3C · Test Post 2 | Network Equipment Testing | MPLS L3VPN, Routing Protocol, LACP, AW/SAW, AI Script Writing, Defect Cases |
| 19 | Baishan Yun · Network Engineer II | Network Engineer (Overseas) | Routing protocol experiment experience, protocol comparison, open source projects |
| 20 | Amazon (Based on cloud data) · One side | HR phone screening (technical background verification) | OLT/ONU concept, data center operation and maintenance technology stack, cloud service experience, AI tools, English |
| — | 2026-12-12 Senior exchange (19:48) | Overseas network worker experience sharing (non-interview) | Japanese/foreign investment technical interview test: IPv6, single mode/multimode, OSPF MTU, Linux distribution network |
| — | 2026-12-12 Senior Exchange (21:44) | Overseas network worker experience sharing (non-interview) | Financial low-latency network, academic qualifications and job search awareness (only technology-related) |

> **Top list of high-frequency test points**: OSPF neighbor state machine and troubleshooting (6 sessions) | Layer 2/Layer 3 forwarding process (5 sessions) | DHCP process and relay (5 sessions) | Link aggregation/LACP (5 sessions) | BGP routing and IBGP/EBGP (4 sessions) | ACL and routing policies (4 sessions) | Linux basics and troubleshooting (5 sessions) | Project/Experiment Description (8 sessions).

**How ​​to read this table (review priority suggestions)**

- **First lay down the "forwarding principle" layer**: Q3-Q7 (Layer 2 forwarding, ARP, Layer 3 forwarding process, Layer 3 switch judgment, cross-VLAN) appear in more than 5 games in total, and are the basis for all subsequent troubleshooting questions - if you don't understand how the packet travels, you can't locate where the packet is stuck.
- **Another attack on "Protocol State Machine"**: OSPF neighbor 7 state (6 fields), BGP state machine, and DHCP four messages (5 fields) are all questions that can be answered if you can recite the process. They are deterministic benefits.
- **"Configuration" questions follow the manufacturer**: Huawei VRP and Cisco IOS have different command writing methods. Type the two sets of commands Q18, Q26, Q32, and Q34 at least once before the exam.
- **"Scenario" questions test expression**: Q78-Q86 (jitter, loop, hotel slow network, English STAR) is not about technical depth, but whether you can explain it clearly in the order of "first layering, then segmentation, and then positioning".
- **For consecutive positions in the same company, the questions will be progressive**: iSoftStone first/second/third side forwarding → DHCP → OSI and project; H3C starts from first-side principle → second-side stability communication. Before meeting with the same company, reviewing the points asked in the previous round can often predict the next round.

---

<a id="g1"></a>
## Group 1 Network Basics and Forwarding Principles

<a id="q1"></a>
### Q1. Which layers are the OSI seven-layer model and the TCP/IP model? What are the functions and typical protocols of each layer?
**Appearance**: iSoftStone three sides Q2, Q3

**Answer in one sentence (say this first)**: OSI is a seven-layer reference model (physical, data link, network, transport, session, representation, application), TCP/IP is the actual four layers (network interface layer, Internet layer, transport layer, application layer). The focus of the interview is "What does each layer do + Which layer does the typical protocol belong to + Who is encapsulated on each protocol".

**Reference answer**:
- **OSI seven layers (bottom-up)**: Physical layer → Data link layer → Network layer → Transport layer → Session layer → Presentation layer → Application layer.
1. Physical layer: Bit stream transmission, specifying electrical/mechanical/functional characteristics (medium, encoding, interface). ——It's about "what the electrical signal/optical signal looks like."
2. Data link layer: Framing, MAC addressing, error detection, media access control (Ethernet, PPP, HDLC, VLAN/802.1Q, STP). ——It deals with "how frames go from one port to another port on the same link."
3. Network layer: logical addressing and routing forwarding (IP, ICMP, OSPF, IS-IS, BGP, IPsec, IGMP, PIM). ——It's about "which way to take when crossing a network."
4. Transport layer: end-to-end communication, port multiplexing, reliable/unreliable transmission (TCP, UDP). ——What matters is "whether the channel between the processes at both ends is reliable."
5. Session layer: establishing/managing/terminating sessions and synchronization points.
6. Presentation layer: data format conversion, encryption/decryption, compression (ASCII, JPEG, SSL encryption are segmented in this layer).
7. Application layer: Provide network services (HTTP, DNS, FTP, SMTP, Telnet, SSH) to users.
- **TCP/IP four layers**: Network interface layer (physical + link) → Internet layer (IP) → Transport layer (TCP/UDP) → Application layer (session + presentation + application).
- **Five layers for teaching**: physical layer, data link layer, network layer, transport layer, and application layer.

**Intuition/Why it’s designed this way**
- The essence of layering is "each manages one section and is decoupled from each other": the lower layer only sends the data handed over by the upper layer to the opposite layer as it is. Changing the implementation of one layer in the middle (such as replacing Ethernet with optical fiber) does not affect other layers. When troubleshooting, also cut by layer: pinging works but the webpage cannot be opened → there is no problem at the network layer and below, check the transmission/application upwards.
- OSI is the **reference model** proposed by ISO, with many layers and clear boundaries, suitable for talking about principles; TCP/IP is the **actual running protocol stack**, which merges the session layer, presentation layer, and application layer, because these three layers are often intertwined in real implementations.
- Interviews often ask "Which layer does a certain protocol belong to?" It is essentially testing whether you know **what this protocol is used for** - wrong answers about attribution usually mean that the function is also understood incorrectly.

**Error-prone points**: The core protocol of the network layer is IP/ICMP/routing protocol; **TCP/UDP belongs to the transport layer**, OSPF is directly encapsulated in IP (protocol number 89), BGP is encapsulated in TCP (179), and RIP is encapsulated in UDP (520).

> 💡 **Memory tip**: "OSPF rides IP (89), BGP rides TCP (179), RIP rides UDP (520)" - When asking "who carries whom", think of these three examples first.

<a id="q2"></a>
### Q2. Which IP addresses cannot be used as public network addresses? (Private address and special address)
**Occurrence**: Cloud Aibo written test Q2

**Answer in one sentence (say this first)**: There are three main types of addresses that cannot be used as public network addresses - RFC1918 private addresses (10/8, 172.16/12, 192.168/16), special addresses such as loopback and link local (127/8, 169.254/16, 0/8), and multicast and reserved segments (224/4, 240/4); in addition, carrier-grade addresses The 100.64/10 used by NAT does not appear on the public network either.

**Reference answer**:
- **RFC1918 private address** (only available on the intranet, not routable on the public network):
- `10.0.0.0/8` (10.0.0.0 – 10.255.255.255)
- `172.16.0.0/12` (**172.16.0.0 – 172.31.255.255**, not 172.x, all private networks)
  - `192.168.0.0/16`
- **Other special addresses**: `127.0.0.0/8` loopback; `169.254.0.0/16` link local (automatically assigned on DHCP failure); `0.0.0.0/8` this network; `224.0.0.0/4` multicast; `240.0.0.0/4` reserved (with 255.255.255.255 restricted broadcast); `100.64.0.0/10` Carrier Grade NAT (CGNAT) shared address.
- **Trap in this question**: `172.0.1.x` is a **public network** address (172.0 < 172.16); `192.168.1.1` is a private address and cannot be used as a public network address.

**Intuition/Why it’s designed this way**
- The purpose of private addresses is to allow the whole world to reuse the same addresses: Your home `192.168.1.1` and my home `192.168.1.1` do not conflict, because they never appear in the public network routing table, and are replaced by NAT to public network addresses when going out. IPv4 only has 4.2 billion addresses, and it is no longer enough without reuse.
- The boundary of `/12` is the most common pitfall of this question: **172.16 to 172.31**. Mask /12 means that the first 12 bits are fixed (`10101100 0001`), the second segment takes 16 values ​​​​16–31, and the rest are public networks.
- `169.254/16` is a good troubleshooting signal: if the terminal gets this address, it means that it cannot find the DHCP server. The problem is often not with the terminal but with the access switch VLAN or DHCP relay.

**Memory formula**: "Ten (10) seven-two (172.16–31) one-nine-two (192.168) private network, 127 self-test, 169 dropped, 224 multicast, 240 reserved."

<a id="q3"></a>
### Q3. What is the principle of layer 2 forwarding? What information is in the MAC address table? Is the MAC learned on the ingress interface or the egress interface?
**Appearance**: iSoftStone Q3-Q5 | iSoftStone Q2 Q2 | H3C after-sales outsourcing Q2, Q4

**Answer in one sentence (say this first)**: The switch does three steps of "source MAC learning + destination MAC table lookup + forwarding according to the result"; the MAC table records "MAC + VLAN + outgoing interface + type + aging time", **there is no IP**; MAC is always learned from the **incoming interface**.

**Reference answer**:
- **Three steps for Layer 2 (within the same VLAN) forwarding**:
1. **Source MAC learning**: The frame enters the switch and writes "source MAC + VLAN + incoming interface" into the MAC address table (learned from **incoming interface**); if the MAC was originally on another interface, it is refreshed (MAC drift).
2. **Check table**: Check the MAC table using "destination MAC + VLAN".
3. **Forwarding**: hit → forwarded from the corresponding outbound interface (discarded if outbound interface = inbound interface); missed (unknown unicast)/broadcast/multicast → flooded within the same VLAN (except for the inbound interface).
4. When forwarding, the switch does not modify the IP and MAC, but only adds/removes the 802.1Q VLAN tag and recalculates the FCS on the trunk link.
- **MAC table includes**: MAC address, VLAN ID, outgoing interface, entry type (dynamic/static/blackhole), aging time (default is about 300 s), and learning status.
- **Error-prone points**: **There is no IP** in the MAC table; the switch does not perform ARP (ARP is the behavior of the host/layer 3 interface); the default dynamic aging of table entries is 300 s.

**Intuition/Why it’s designed this way**
- For example: the switch is like a courier sorter, **only remembering "who has come in through which door"** - it does not know the recipient, but as long as the recipient has appeared through a certain door before, it will deliver the package to that door. Why can I only learn from the entry interface? Because only the "source MAC" in the incoming frame is the real and trusted location information; the source MAC of the outbound frame belongs to the next device, and learning it will pollute the table entries.
- **Aging 300 s** is to adapt to the situation of "the network cable is removed and the device port is changed": MACs that have not appeared for a long time are automatically cleared to prevent the switch from constantly sending packets to an expired port (black hole). If the aging time is too short, it will cause frequent flooding and waste bandwidth; if the aging time is too short, the port will be redirected to the wrong port.
- **MAC drift** is an important alarm: the same MAC jumps from one port to another in a short period of time. The normal situation is that the terminal changes ports or wireless roaming; if it drifts in large pieces, it is basically a **loop** or the bridge is connected to the wrong line.

<a id="q4"></a>
### Q4. After receiving the frame, how to deal with the hit/miss of the destination MAC lookup table respectively? What is the relationship with ARP?
**Appearance**: iSoftStone Q6｜Beijing H3C Q3

**Answer in one sentence (say this first)**: If it hits, it will be forwarded by unicast. If it misses (unknown unicast), it will be flooded in the same VLAN, and broadcast/multicast will also be flooded; **The switch will not send ARP when it cannot find the MAC**. ARP is the behavior of the host or Layer 3 interface, and the switch just forwards the ARP broadcast transparently.

**Reference answer**:
- **Hit**: The destination MAC is unicast and the entry exists → unicast is forwarded to the egress interface.
- **Miss (unknown unicast)**: **Flooding** within the same VLAN (except the incoming interface); not sending ARP.
- **Broadcast frame** (FFFF.FFFF.FFFF)/**Multicast frame** (beginning with 01-00-5E, etc.): Flooding within the same VLAN (multicast can be forwarded by member interface with IGMP Snooping).
- **ARP location**: When the host wants to send a packet but does not know the MAC corresponding to the destination IP, it first sends an ARP broadcast request → receives the response to establish an ARP table → and then performs Layer 2 encapsulation. The switch only forwards ARP broadcasts transparently and will not convert "MAC not found" into ARP.
- **Original interview performance**: I once answered "Missed using ARP broadcast", which is confusing the host behavior with the switch behavior, and must be corrected.

**Intuition/Why it’s designed this way**
- The switch is a "**best-effort Layer 2 delivery person**", and it only has the MAC table as a clue. If you can't find it, just broadcast and ask around: Anyway, if the destination host is in this VLAN, it will definitely receive it; it will send back a frame, and the switch will learn its location. This is the idea of ​​​​"flooding for learning".
- The logic of ARP is completely different: ARP solves the problem of "**I know the IP, but not the MAC**". The questioner is the host/gateway that wants to send the packet. The switch does not have IP to send packets, so it does not need ARP; it is only responsible for passing the ARP broadcast in place.
- The interviewer usually pursues this point because he or she wants to see whether you can distinguish "whose problem" - on the same network, ARP is an action of the endpoint, and flooding is an action of the switch. Talking about them together will show your cowardice.

**Easily confused point comparison**: The destination MAC is unknown → flooding (switch behavior); the MAC of the destination IP is unknown → ARP (host/gateway behavior).

<a id="q5"></a>
### Q5. When PC1 accesses PC2 on another network segment, what is the complete Layer 3 forwarding process? (The first message after clearing ARP/MAC)
**Appearance**: iSoftStone First Page Q13 | iSoftStone Second Side Q3 | H3C After-Sales Outsourcing Q2 | Beijing H3C First Side Q3

**Answer in one sentence (say this first)**: PC1 first uses the mask to calculate that the destination is not in this network segment → ARP finds the gateway MAC → write the destination MAC to the gateway, source/destination IP and write PC1/PC2 to send → decapsulate the gateway and check the routing table for the longest match → subtract 1 from TTL and rewrite the layer 2 header (change the source MAC to the outbound interface and the destination MAC to the next hop) → repeat hop by hop until PC2; the whole process **IP No change, MAC is rewritten hop-by-hop, TTL is reduced by 1** on a hop-by-hop basis.

**Reference answer**:
1. **Host Judgment**: PC1 uses "local IP + mask" to determine whether PC2 is on a different network segment from itself ** → needs to be handed over to the gateway.
2. **ARP Gateway**: If there is no gateway MAC in the ARP cache → first send **ARP Request (broadcast)** "Who is the gateway IP" → the gateway returns **ARP Reply**.
3. **Encapsulation and forwarding**: Source IP=PC1, destination IP=PC2, source MAC=PC1, destination MAC=gateway MAC → The switch looks up the MAC table at Layer 2 and forwards it to the gateway (SVI/VLANIF interface).
4. **Three-layer table lookup**: The gateway decapsulates, checks the routing table for the longest match** (direct connection/static/dynamic) → TTL minus 1, recalculates the checksum → determines the outgoing interface and next hop.
5. **Re-encapsulation**: The source MAC is rewritten to the outbound interface MAC, and the destination MAC is changed to the next hop MAC (if directly connected to PC2, ARP is performed on PC2's IP before sending); the IP address remains unchanged throughout the process (without NAT).
6. **Hop-by-hop repetition**: Each layer 3 device in the middle does "check route → TTL-1 → rewrite layer 2 header".
7. **Return**: PC2 return packets also need to check the gateway/return route; if there is only an outbound route but no return route, ping will not work (a common pitfall).
- **Memory**: **IP remains unchanged end-to-end, MAC is rewritten hop by hop, TTL is reduced by 1 hop by hop, and the switch only changes VLAN tags**.

**Intuition/Why it’s designed this way**
- Why should we distinguish between "same network segment/different network segment"? Because **the same network segment can directly send packets to the other party's network card** (fill in the destination MAC), different network segments must be handed over to the gateway as the "output port". This judgment is only made once and determines the nature of the entire subsequent path.
- Why does the IP remain unchanged but the MAC changes every hop? It can be thought of as **sending express delivery**: the recipient address (IP) is the final target and remains unchanged throughout the entire process; the delivery person (MAC) changes every time he arrives at a site. The Layer 2 header is only meaningful within the current link and has no meaning beyond this link.
- **TTL minus 1** is used to prevent loops: if the packet cannot be forwarded out of the loop, it will be forwarded until the TTL returns to zero and is discarded to prevent the packet from endlessly looping in the network and occupying the bandwidth. When troubleshooting, if you capture packets and see that the TTL is abnormally small, it often means that the path is too far around or there is a loop.

**Common questions from interviewers**
- "What is the destination MAC in PC1's ARP request?" → `FFFF.FFFF.FFFF`, the destination IP is the **gateway IP**, not the IP of PC2.
- "Who is the destination MAC in the frame received by the gateway?" → The gateway's own VLANIF/interface MAC; if it is the MAC of PC2, it means that PC1 has a mismatched mask and regards the cross-network segment as the same network segment.
- "What will happen if there is only an outbound route?" → The request can arrive but the response cannot come back, which is manifested as ping failure or one-way communication; `tracert` You can confirm if the outbound route is normal and the return route fails.

<a id="q6"></a>
### Q6. What is the basis for judging whether a Layer 3 switch performs Layer 2 forwarding or Layer 3 forwarding?
**Appearance**: Beijing H3C Q4

**Answer in one sentence (say this first)**: Just check whether the destination MAC is the MAC of the local Layer 3 interface (VLANIF/SVI/routing port)** - If yes, it will be sent to the Layer 3 engine to check the route for Layer 3 forwarding; if not, it will be forwarded as a normal Layer 2 frame by checking the MAC table, regardless of whether it is configured with an IP.

**Reference answer**:
- The key is to see who the target MAC is:
- The destination MAC is the **host MAC** in the same VLAN (and not on the device's own interface) → **Layer 2 forwarding** (check the MAC table).
- The destination MAC is the MAC of the Layer 3 interface (VLANIF/SVI/routing port) of the device. → The frame is sent to the Layer 3 engine, and the FIB/routing table is checked. It belongs to Layer 3 forwarding. When forwarding, the source MAC is changed to the outbound interface MAC, and the destination MAC is changed to the next hop MAC.
- Implementation relies on **hardware forwarding table**: the switch maintains the MAC table + host routing (FIB entry of /32, pointing to the corresponding VLANIF); the MAC of the Layer 3 interface is the virtual MAC of the VLANIF (Huawei defaults to allocate from the device MAC pool, which can be viewed at `display interface Vlanif`).
- **Error-prone point**: Instead of looking at "whether there is an IP assigned", it depends on whether the destination MAC of the frame is the Layer 3 interface MAC of the device**; cross-VLAN forwarding by a Layer 3 switch must go through the CPU first packet/hardware FIB table lookup.

**Intuition/Why it’s designed this way**
- A Layer 3 switch is essentially a "switch that can read IP": it only makes one judgment between Layer 2 forwarding and Layer 3 forwarding, and the basis for judgment is "whether this frame is addressed to me." If it is written to me (the destination MAC is my interface MAC), it means that the other end regards me as a gateway, so I have to do some work (check routing); if it is not written to me, it means that it is just passing by, so just press Layer 2 to transfer.
- Why can hardware run at line speed? Because the first packet goes through the CPU to check the routing table to generate a FIB entry (/32 host route), subsequent packets in the same flow directly hit the hardware FIB and do not enter the CPU. Therefore, "the first package is slow and the subsequent package is fast" is a normal phenomenon.
- The interviewer likes to ask "Why does the first packet across VLANs have to go through the CPU?" The answer is this mechanism of "table creation for the first packet + subsequent hardware forwarding".

<a id="q7"></a>
### Q7. How to implement cross-VLAN communication? What is the difference between single-arm routing and SVI (VLANIF)?
**Appearance**: H3C after-sales outsourcing Q2 | H3C test second side Q20

**One sentence answer (say this first)**: You must find a "three-layer node" to serve as a gateway across VLANs. There are two solutions - **single-arm routing** (external router + multiple sub-interfaces on a trunk port) and **three-layer switching** (the switch itself builds VLANIF/SVI as a gateway); the former saves equipment but a single link will easily become a bottleneck, while the latter has hardware line speed and is the mainstream in campus/data centers.

**Reference answer**:
- **Single-arm routing**: The router has only one physical port connected to the switch trunk. Build a **sub-interface** on the physical port. Each sub-interface `dot1Q termination vid X` (Cisco: `encapsulation dot1Q X`) + IP (as the VLAN gateway) + turn on ARP broadcast (Huawei `arp broadcast enable`). The port on the switch side is configured as trunk to allow multiple VLANs.
- **Layer 3 switching (SVI/VLANIF)**: Build a Layer 3 logical interface for each VLAN on the switch and configure IP as the gateway (Huawei `interface Vlanif 10` / `ip address`; Cisco `interface vlan 10`). The host gateway points to each VLANIF, and the VLANs are interconnected by the internal direct routing of the switch.
- **Comparison**:
| Dimensions | Single-Arm Routing | SVI/Layer 3 Switching |
  |---|---|---|
| Gateway location | External router | Switch itself |
| Performance | A single link carries all VLANs, which can easily become a bottleneck | Hardware line-speed forwarding |
| Typical scenarios | Small network, saving equipment, traditional teaching | Campus network/data center mainstream |
- **Error-prone points**: SVI is not a single-arm routing, the two are two cross-VLAN solutions in parallel; Huawei layer 3 interfaces can also be used `undo portswitch` to turn physical interfaces into routing interfaces.

**Intuition/Why it’s designed this way**
- VLAN itself is **Layer 2 isolation**: frames of different VLANs are invisible to each other, which is equivalent to cutting one switch into several switches that are not connected to each other. In order for them to communicate, there must be a device that "stands in two VLANs at the same time" to do the translation. This is the gateway.
- Single-arm routing is called "single-arm" because the router only uses **one physical port**, and all VLAN traffic is crowded on this link (uplink and downlink each occupy half of the bandwidth). When there are more VLANs and more traffic, it becomes a bottleneck. So it now mainly appears in small networks and teaching environments.
- SVI is a **logical interface** that does not occupy a physical port and is not afraid of a link being broken - it will remain up as long as there is an up member port in the VLAN. This is why Layer 3 switching replaced single-arm routing.

**Common questions from interviewers**
- "Why does VLANIF go down?" → When there are no up member ports in the VLAN, or the VLAN itself has not been created, VLANIF may go down (the behavior of some manufacturers is slightly different).
- "What will happen if the sub-interface in the single-arm router forgets to open `arp broadcast enable`?" → The sub-interface does not respond to ARP, the host cannot get the gateway MAC, and cross-VLAN communication is completely blocked.

<a id="q8"></a>
### Q8. What are the types of switch ports? How do they handle VLAN tags?
**Appearance**: H3C After-Sales Outsourcing Q4｜Nanjing Ruihai Side Q6 (Extended)

**One sentence answer (let’s talk about this first)**: There are three common types - **Access** (only belongs to one VLAN, receives untagged frames and adds PVID, and strips the tag when sending), **Trunk** (carries multiple VLANs, only PVID is sent without tags), **Hybrid** (unique to Huawei/H3C, with or without tags can be specified on a VLAN-by-VLAN basis); on the operator side, there is also **QinQ** to add a layer of public network tags to user VLANs.

**Reference answer**:
- **Access**: only belongs to 1 VLAN; received untagged frames are tagged with PVID, stripped of tags when sent, and connected to the terminal/server.
- **Trunk**: carries multiple VLANs; only frames with PVID (default VLAN 1) are sent untagged, and the remaining VLANs are tagged; Huawei requires `port trunk allow-pass vlan ...` (or allow-pass vlan all), and Cisco requires `switchport trunk allowed vlan`. Used for switch interconnection.
- **Hybrid (unique to Huawei/H3C)**: Each VLAN can be flexibly specified to be sent with a tag or stripped of the tag (`port hybrid tagged/untagged vlan X`), and can carry multiple untagged VLANs at the same time (such as a mixed scenario of PC and voice/management VLAN).
- **QinQ**: Add a layer of public network VLAN tag (802.1ad) to the user's private network VLAN on the operator side for Layer 2 VPN expansion.
- **Note**: The interface can only have one link-type; the PVID of the Trunk is not equal to the allow list; the default PVID=1 and VLAN 1 cannot be deleted.

**Intuition/Why it’s designed this way**
- The meaning of the tag is to "allow one line to run several VLANs at the same time"**. Terminals (PCs, printers) do not recognize 802.1Q tags at all, so the interface connected to the terminal must **peel off the tag**; switches must distinguish VLANs, so they must **wear tags**. The three interface types are essentially different conventions on "where to add labels and where to remove labels."
- **The two most common pitfalls of Trunk**: one is "PVID ≠ allow list" - the default VLAN 1 can communicate, which does not mean that your newly added VLAN 10 can communicate, it must be `allow-pass`; the second is that when the native VLAN / PVID of the peer device is inconsistent, **VLAN leakage** will occur (the VLAN that should be isolated is assigned to another VLAN), which is a classic case of layer 2 troubleshooting.
- The value of Hybrid lies in "one port can connect PC and IP phone at the same time": PC uses untagged data VLAN, and IP phone uses tagged voice VLAN.

<a id="q9"></a>
### Q9. What configurations are generally required to deploy a new switch/router?
**Appearance**: Nanjing Ruihai Q6 | H3C After-Sales Outsourcing Q4 (Extended)

**Answer in one sentence (say this first)**: Follow the six steps of "Management → Time Log → Layer 2 → Layer 3 → High Availability → Security Operation and Maintenance". The core is to ** first manage (IP/AAA/SSH/NTP), then open up the business (Layer 2 VLAN + Layer 3 routing), and finally increase availability and security reinforcement, and `save` and leave a baseline after each step**.

**Reference answer**:
1. **Basic management**: host name, management IP (VLANIF/loopback), Console/SSH password, AAA local user, user permission level, ACL restricted management source.
2. **Time and log**: NTP, syslog/information center, time zone; `save` Save configuration, configuration backup.
3. **Layer 2**: Create service VLAN, Access/Trunk division, PVID, STP (edge ​​port, root bridge priority), link aggregation.
4. **Layer 3**: VLANIF gateway, interconnection Layer 3 interface, static/OSPF/BGP, default route, backhaul route, routing policy.
5. **High availability**: VRRP/M-LAG or stacking, dual uplinks, and BFD linkage.
6. **Security and Operation and Maintenance**: Close idle ports, port security/DAI/DHCP Snooping, SSH instead of Telnet, SNMPv3, log server, mirroring/detection, save and record baselines.

**Intuition/Why it’s designed this way**
- This order is not random: **The management aspect must be implemented first**. As soon as the device goes online, you may be hundreds of kilometers away. You must first configure SSH + AAA + management ACL to operate it remotely safely; conversely, configure business first and then configure management. If there is a problem and cannot be connected, you can only run into the computer room.
- **Why time is important**: Logs and alarms have timestamps. If NTP is not synchronized, "that device reported an error at 10 a.m." cannot be aligned with other devices, and subsequent review will not be able to catch the line at all.
- **Close idle ports and record baselines** are the key to preventing yourself from being tricked in the future: if someone inserts a wire into an air port, it may cause a loop or unauthorized access; the baseline configuration is the only reference for comparison in the event of an accident.

**Common questions from interviewers**
- "How to prevent others from plugging in?" → Close the air interface + port security (limit the number of MACs/static MAC) + DHCP Snooping + DAI.
- "How to accept the deployment configuration?" → Check item by item `display`, back up the configuration, do a power-off and restart verification `save` to take effect, leaving the topology and port table.

<a id="q10"></a>
### Q10. What is MTU? What problems can result from inconsistent MTUs? How to troubleshoot?
**Appearance**: Baishan Yunyan Q6–Q8｜Senior communication H Q5

**Answer in one sentence (say this first)**: MTU is the maximum length of IP packets that the interface can carry at one time, and Ethernet defaults to 1500 bytes; if the two ends are inconsistent or the intermediate link is smaller, it will manifest as ** small packets are passed, large packets are blocked **, OSPF will be stuck in ExStart/Exchange, and TCP services will be stuck; for troubleshooting, check MTU + `ping -f -l 1472` with DF hop-by-hop detection.

**Reference answer**:
- **MTU**: The maximum IP packet length that the interface can carry at one time. The Ethernet default is **1500 bytes** (excluding layer 2 header), and the jumbo frame can reach 9000; layer 2 also has the interface MTU (including frame header, common 1518/1522).
- **Consequences of inconsistent/excessive MTU**:
- IPv4 exceeds MTU and DF=1 → packet loss, returns ICMP and requires fragmentation (Type3 Code4); DF=0, fragmentation increases delay.
- **OSPF**: DD packets are not fragmented, and the MTU at both ends is inconsistent and stuck in **ExStart/Exchange**.
- MSS is negotiated during TCP establishment. If the MSS is too large, packets may be lost by the intermediate link; the additional overhead of GRE/VXLAN encapsulation (50B more for VXLAN and 24B more for GRE) causes the effective MTU to be reduced.
- The performance is that large packets cannot be accessed but small packets can be accessed (small packets are pinged normally, large packets time out, and web page/file transfer is stuck).
- **Troubleshooting method**: `display interface X` / `show interface` Check the MTU; `ping -f -l 1472 x.x.x.x` with DF detection (1472+28=1500); capture packets to check the frame/packet length; reduce the MTU hop by hop to locate the path MTU; check the configuration of both ends and the bearer network requirements.

**Intuition/Why it’s designed this way**
- Think of MTU as **truck height limit**: your truck is 4 meters tall (1500 for the package) and the tunnel is only allowed 3 meters 8 (1400 for the intermediate link). If the car can't be dismantled (DF=1), you can't get in, and it can only come back and tell you "you can't get through." If it can be dismantled (DF=0), you can split it into two cars and pull it over, but it will be slower and easier to lose.
- **Why is the most valuable clue that the small package can connect to the big package but not the big package? Because ping sends 32-byte small packets by default, almost any link can pass; once "large packets are blocked" and "small packets are normal", the MTU or fragmentation problem can basically be locked, not routing or ACL.
- **OSPF card ExStart** is the most typical manifestation of the MTU problem: OSPF DD packets carry the MTU field and are not fragmented. When the two ends are inconsistent, the master-slave negotiation cannot proceed, and the neighbor will always stay there and will not go down.

**Common questions from interviewers**
- "Where did 1472 come from?" → 1500 (IP MTU) − 20 (IP header) − 8 (ICMP header) = 1472, so `ping -f -l 1472` can indicate that the path MTU is at least 1500.
- "How to solve the tunnel scenario?" → Increase the lower MTU (for example, set the physical port to 1550/1600), or decrease the inner MSS to perform TCP MSS clamping.

<a id="q11"></a>
### Q11. The two optical interfaces of the switch cannot come up. How to troubleshoot? How to distinguish single-mode/multi-mode optical fiber?
**Appearance**: Ai Bo on the Cloud Q9｜Senior Exchange H Q3

**Answer in one sentence (say this first)**: Arrange in the order of "physical status → optical power → whether the transceiver and receiver are reversely connected → whether the module and jumper match → replacement and loopback"; for single mode, look at **yellow sheath, 9/125μm, 1310/1550nm, run more than ten kilometers**, for multimode, look at **orange/aqua/green sheath, 50 or 62.5/125μm, 850nm, running within a few hundred meters**, single-mode module with multi-mode jumper will definitely not work.

**Reference answer**:
- **Troubleshooting order**:
1. Check whether the physical status (up/down), speed/duplex of the interface are consistent at both ends (`display interface`/`show interface`), and whether it is shut down.
2. **Optical power**: `display transceiver verbose`/`show interfaces transceiver` Check whether the RX light collection is in the sensitivity-saturation range, the light is weak (attenuation/dirty/bending/distance exceeds the limit) or the light is overloaded.
3. **Transceiver connection is reversed**: The local TX is connected to the opposite end RX, and single-core bidirectional (BiDi) needs to be paired with wavelengths.
4. **Module matching**: speed (1G/10G/25G/40G/100G), wavelength (850/1310/1550), single-mode/multi-mode must be in pairs; single-mode modules must have single-mode jumpers and cannot be mixed; non-original/incompatible codes will not be used.
5. Clean the end face/replace jumpers/replace ports/loopback self-test (`loopback internal`) to eliminate module and port faults.
6. After the optical port is up: Check whether the service is blocked due to STP blocking or VLAN/aggregation failure.
- **Singlemode/Multimode Identification**: **Singlemode** SMF core 9/125μm, usually **yellow** jacket, laser 1310/1550nm, distance 10km–80km+; **Multimode** MMF core 50/125 or 62.5/125μm, **orange** (OM1/OM2), **aqua blue** (OM3/OM4), **green** (OM5), 850nm VCSEL, distance from tens of meters to about 400m (OM4 10G up to 400m).

**Intuition/Why it’s designed this way**
- In the field of optical fiber **"Light will attenuate"**: every time it passes through a flange, every additional bend, every additional meter, the optical power decreases. So just looking at "up/down" is not enough. You must look at whether the received light power falls between the sensitivity and saturation point. If it is too weak, it will not be received, and if it is too strong, it will burn the receiver into a saturated state. Both phenomena appear to be "not up".
- **Why single-mode transmits far and multi-mode transmits close**: The single-mode fiber core is only 9μm, the light travels almost in a straight line, the inter-mode dispersion is small, and it can travel dozens of kilometers; the multi-mode fiber core is thick (50/62.5μm), the light has multiple propagation paths, and the arrival time is inconsistent. The higher the speed and the longer the distance, the blurry it becomes, so it is only suitable for a few hundred meters in the computer room.
- **Color is the fastest on-site judgment method**: yellow = single mode, orange/aqua/green = multi-mode. When there is no instrument on site, first look at the color and module label (SM/MM, wavelength), which can eliminate half of the mismatches.

**Common questions from interviewers**
- "The optical power is normal but the interface is still down?" → Check that the rate/duplex force or auto-negotiation is inconsistent, the module rate does not match the port rate, the encoding is incompatible, and the port is shut down.
- "One end up and one end down?" → Typically the transceiver connection is reversed or the single-core BiDi wavelength is not paired.

<a id="q12"></a>
### Q12. What is the difference between IPv4 and IPv6?
**Appearance**: Senior exchange H Q2

**Answer in one sentence (say this first)**: The address is changed from 32 bits to 128 bits, the header is simplified (checksum, options, fragmentation is removed, fixed at 40 bytes), NDP (NS/NA, RS/RA) is used to replace ARP and route discovery, SLAAC stateless auto-configuration is supported, no broadcast, only unicast/multicast/anycast, IPsec is built-in for security, and no longer relies on NAT.

**Reference answer**:
- Address length: 32 bits (dotted decimal) vs **128 bits** (colon hexadecimal, 8 groups of 16 bits, supports `::` zero compression).
- Header: IPv6 is fixed at 40 bytes, and the checksum, options, and fragmentation fields are removed (the fragmentation is done by the source, and the extension header implements optional functions), making router forwarding simpler.
- Addressing: IPv6 no broadcast, uses **unicast/multicast/anycast**; has link local address `FE80::/10`, global unicast `2000::/3`, loopback `::1`.
- Configuration: Support for **SLAAC stateless auto-configuration** (RA+NDP), DHCP is no longer required; **NDP neighbor discovery** uses NS/NA instead of ARP and RS/RA instead of route discovery.
- Security: Built-in support for IPsec system; no forced NAT to solve address exhaustion (NAT64/dual stack/tunnel for transition).
- Others: IPv4 has ARP, broadcast, header checksum, and router can be fragmented; IPv6 corresponds to NDP, multicast, no header checksum, and PMTUD.

**Intuition/Why it’s designed this way**
- Almost every change in IPv6 points to the same goal: **Make routers more trouble-free**. The header checksum is removed (the link layer and transport layer are already checking, duplicating work), the fragmentation is handed over to the source (the router no longer cuts packets for others), and the address is lengthened to the point where there is no need to worry about exhaustion (no need to rely on NAT to continue life). The result is a shorter forwarding path and a lighter burden on the device.
- **No broadcast** This has a great impact: in the early days of IPv4, ARP and DHCP relied on broadcasting to "shout", and the entire network had to listen; IPv6 switched to multicast (multicast address of the requested node), only the relevant equipment received it, and the noise was much smaller.
- NDP is the "universal glue" of IPv6: ARP (address resolution), router discovery (RS/RA), duplicate address detection, and neighbor unreachability detection are all installed in ICMPv6 and completed by NS/NA/RS/RA messages.

**Common questions from interviewers**
- "Why does IPv6 still have a link-local address?" → Each interface automatically generates `FE80::/10`, which is used for NDP and routing protocol neighbor establishment on the local link. It does not rely on any configuration and does not require global reachability.
- "How to detect address conflicts in IPv6?" → Use NDP's DAD (Duplicate Address Detection). The interface address is tentative first, and it takes effect after confirming that no one responds.

---

<a id="g2"></a>
## Group 2: Overview of Routing Protocols and Static Routing

<a id="q13"></a>
### Q13. How are routing protocols classified? What are the common routing protocols and what are their differences?
**Appearance**: Nanjing Ruihai Side 1 Q1 | H3C Test Side 2 Q2 | Baishan Cloud Side 2 Q2

**One sentence answer (say this first)**: According to the scope, it is divided into IGP (RIP, OSPF, IS-IS, EIGRP, intra-AS) and EGP (BGP, between AS); according to the algorithm, it is divided into **distance vector** (RIP, EIGRP, only telling neighbors "how far I am to a certain network segment"), **link status** (OSPF, IS-IS, flooding LSA, building the whole network LSDB and then running SPF), **path vector** (BGP, with AS_PATH, route selection based on strategy).

**Reference answer**:
- **By scope**: IGP (intra-autonomous system: RIP, OSPF, IS-IS, EIGRP) | EGP (between-AS: BGP).
- **By Algorithm**:
| Type | Principle | Representation | Characteristics |
  |---|---|---|---|
| Distance vector | Only advertises the "distance/metric to the destination network segment" to neighbors, Bellman-Ford | RIP, EIGRP (hybrid) | Simple and easy loop implementation (relying on split horizon/poison reversal/suppression timing to prevent loops), slow convergence |
| Link status | Flooding LSA, building LSDB across the entire network, SPF (Dijkstra) calculating the shortest path tree | OSPF, IS-IS | Global topology, fast convergence, partitioning, no loops |
| Path vector | Carry AS_PATH list, route selection based on policy | BGP | For AS level/million routes, extremely rich policies, TCP 179 |
- **EIGRP**: Cisco private (later partially open), DUAL algorithm, feasible successor, composite metric (bandwidth/latency/load/reliability), no region concept, fast convergence, only Cisco equipment.
- **Common protocols**: RIP (UDP 520, hop count ≤ 15), OSPF (IP protocol 89), IS-IS (link status, commonly used in operator backbone/large networks), BGP (TCP 179), static routing, default routing.
- **Note**: **Multicast (PIM/IGMP) is not a unicast routing protocol**. PIM is a multicast routing protocol. Do not mix it into the "IGP list".

**Intuition/Why it’s designed this way**
- The three algorithms can be understood like this: the distance vector is the "guide" - the neighbor tells you "you are going to Beijing, there are 3 more days to go to me" Station", you choose the shortest one according to what others say, but you don't know the global road conditions, so it is easy to go around in circles (routing loop); the link status is **"send map"** - everyone sends out their connection status, everyone has a complete map in their hands, and calculates the shortest path by themselves, so it will not go around and converge quickly, at the cost of storing the entire network information; the path vector is **"itinerary with stops"** - BGP does not care about how the road goes, it only cares about which ASs it passes and whether the neighbors are willing to let you pass.
- **RIP limits 15 hops**. Anything exceeding 16 hops is considered unreachable. This is its self-protection mechanism: preventing bad routes from spreading indefinitely in the network.
- **Why do large networks use IS-IS instead of OSPF**: IS-IS packets are directly encapsulated at the link layer, have good scalability, support TLV, and are more commonly used in operator backbone networks; campuses and enterprises are dominated by OSPF.

**Easily confused**: EIGRP is "hybrid" - it uses the distance vector neighbor notification method, but uses the DUAL algorithm to ensure no loops and supports non-equivalent loads, so it does not just fall into the distance vector.

<a id="q14"></a>
### Q14. What are EIGRP, OSPF, BGP and multicast respectively? Which one is "easy to use" and what's the difference?
**Occurrences**: Baishan Cloud 2nd Side Q2 | H3C Test 2nd Side Q2

**Answer in one sentence (say this first)**: EIGRP is Cisco proprietary, has fast convergence but can only be used by Cisco equipment; OSPF is an open standard link state, the default choice for enterprise campus and data center underlay; BGP is a cross-AS path vector, relying on attributes and policies to control flow; multicast (PIM + IGMP) solves point-to-multipoint distribution. **There is no "which one is best", only scenario matching** - choose OSPF/IS-IS for multiple vendors, choose BGP for cross-domain multi-line, and choose multicast for point-to-multipoint.

**Reference answer**:
- **EIGRP**: Cisco private hybrid protocol, DUAL fast convergence, supports non-equivalent load, simple configuration, can only be used by Cisco equipment, not selected for multi-vendor networks.
- **OSPF**: open standard link state protocol, layered by Area, fast convergence, supports VLSM/equivalent load, suitable for enterprise campuses and data center underlay; when the scale is too large, LSDB will be large and SPF will be frequent.
- **BGP**: EGP path vector, not strongly dependent on topology, relying on attributes and policies to control routing, suitable for inter-AS, multi-operator egress, MPLS VPN, large-scale cloud networks; its own convergence is slow, and IGP is required to carry the next-hop.
- **Multicast (PIM-SM/DM + IGMP)**: Supplementary to unicast routing, build multicast distribution tree (RP/source tree) on demand, suitable for IPTV, live broadcast, market push, and video conferencing.
- **Selection logic**: single-vendor small and medium network → EIGRP/OSPF; multi-vendor/open → OSPF or IS-IS; cross-domain/multi-line/policy → BGP; point-to-multipoint distribution → multicast.
- **Original interview performance**: When asked "How is BGP better than OSPF?" If you can't answer it, you will lose points. It should fall into three words: **scale, strategy, and cross-domain**.

**Intuition/Why it’s designed this way**
- **OSPF’s weakness is BGP’s strength**: OSPF requires the entire network to have a consistent LSDB, which is too much for both LSDB and SPF when there are tens of thousands of devices and hundreds of thousands of routes; BGP only exchanges increments with neighbors and is based on TCP reliable transmission, so it is naturally suitable for millions of routes.
- **The weakness of BGP is slow convergence**: it does not recalculate the topology, but only selects routes based on attributes. If the link is broken, you have to wait for BGP convergence and the policy to take effect. Therefore, real networks use **IGP to open the base (to ensure that loopback/next-hop is reachable) + BGP to carry service routing**, each taking advantage of their strengths.
- **Multicast is not "another type of unicast routing"**: unicast is "a letter sent to one person", while multicast is "a live broadcast forwarded only to subscribers" - it relies on IGMP to collect "who wants to watch", and relies on PIM to build a distribution tree to decide "where to forward". The goal is to let one traffic serve many people instead of copying N copies.

**Common questions from interviewers**
- "What should I do if OSPF scales up?" → Divide areas, put area boundaries on ABR, and use Stub/NSSA to reduce LSA flooding when necessary.
- "Can multicast and unicast replace each other?" → No, multicast is a supplement: it saves bandwidth and source load, but it requires the entire network equipment to support IGMP/PIM, which makes operation and maintenance complicated.

<a id="q15"></a>
### Q15. If three routers are interconnected (or three layer 3 switches are connected in series), how to configure it to open up the network?
**Appearance**: H3C test second side Q3｜Beijing H3C first side Q2

**Answer in one sentence (say this first)**: First ensure that **the physical and protocol interfaces are up, and that both ends of the interconnection are on the same network segment**, and then each device has a route to **all destination network segments** - use static routing to **outbound and return in pairs**, use dynamic routing to ensure that all three devices run the same OSPF area; finally use `display ip routing-table` + `ping` + `tracert` for two-way verification.

**Reference answer**:
- **Router scenario**:
1. The interface is configured with IP/mask, and both ends of the interconnection are in the same network segment. `undo shutdown` ensures that the physical + protocol is up.
2. When dynamic routing is not used, write **static route**: both outbound and **return** are required (return is easy to miss); the default route `ip route-static 0.0.0.0 0.0.0.0 下一跳` can be written at the end.
3. Or use dynamic protocol: three units in two/serial connection OSPF (`ospf 1` → `area 0` → `network`) or RIP.
4. Verification: `display ip interface brief`, `display ip routing-table`, `ping`, `tracert`.
- **Three layer 3 switches are connected in series (PCs are connected to the left and right, and the gateway is directly connected to the switch)**:
1. Each switch has a VLAN and VLANIF (gateway), and the interconnection port is classified as a Layer 3 port or a dedicated interconnection VLAN.
2. The switches on both sides are each configured with static routes to the opposite PC network segment (the next hop is the interconnection address of the intermediate switch), and the intermediate switch is configured with two network segment routes on the left and right. **The return routes must be in pairs**.
3. The interface is up and the route is reachable in both directions; OSPF can be used instead of static.
- **Error-prone points**: Only configure single-sided routing; forget that intermediate devices also need routing; VLANIF is not up (VLANIF may be down when there is no up member interface in the VLAN).

**Intuition/Why it’s designed this way**
- The routing table is a "table lookup based on the destination address", it doesn't care about "return or not". Just because A can reach B does not mean that B can return to A, so static routes must be in pairs. This is the most classic and common overturning point in this question.
- **The intermediate device must also have routing**: Many people think it is connected after configuring routes on the left and right devices. However, if the device in the middle only has direct routing and does not know where the left and right PC network segments are, the packets will be discarded when it reaches it.
- Advantages of using **OSPF instead of static**: no need for manual maintenance, no need to change the configuration of the entire network when changing network segments, and automatic convergence when the link is broken; the cost is to understand the area, neighbor status and troubleshooting methods.

**Troubleshooting sequence (can be discussed directly during the interview)**
1. `display ip interface brief`——Whether the interface is up/up and whether the IP is misconfigured.
2. `display ip routing-table`——Whether the route to the destination network segment exists and whether the next hop is correct.
3. `ping` Next hop → `ping` Purpose → `tracert` Depends on which hop it breaks.
4. If nothing works, check the ACL, MTU, and security policy.

<a id="q16"></a>
### Q16. We already have OSPF, why do we need BGP? What's the difference between the two?
**Appearance**: H3C test side 2 Q19

**Answer in one sentence (let’s talk about this first)**: OSPF relies on the synchronization of the entire network LSDB + SPF path calculation, **the scale cannot be increased, and it cannot control inter-area policies**; BGP relies on incremental updates + TCP 179 + rich attributes (AS_PATH, Local_Pref, MED, Community), **can handle millions of routes, can finely control traffic according to business relationships, and can cross AS**. The real network is "IGP opens the base and BGP carries the business."

**Reference answer**:
- **Scale and Bearing**: OSPF link status requires the entire network to synchronize LSDB and run SPF. After tens of thousands of routes, the equipment burden will be heavy; BGP only transmits incremental updates, is based on TCP 179 reliable transmission, and supports millions of routes.
- **Inter-domain/policy**: OSPF is only within AS/domain and has no cross-domain policy capability; BGP is based on AS and carries **rich attributes** such as AS_PATH, Local_Pref, MED, Community, etc., which can finely control traffic (multi-line egress, traffic scheduling, traffic washing) based on business relationships.
- **Loop prevention**: OSPF relies on SPF to prevent loops; BGP relies on AS_PATH to prevent inter-domain loops, and IBGP split horizon/RR/confederation to prevent intra-domain loops.
- **Division of labor**: The actual network is "**IGP opens up Underlay/loopback reachable + BGP carries service routing/inter-domain**" (such as data center iBGP + IGP, MPLS L3VPN MP-BGP).
- **Original interview performance**: Only answering "OSPF database is large, BGP is suitable for large networks" will get half points, and "Policy Attributes" and "AS Inter-domain" need to be supplemented.

**Intuition/Why it’s designed this way**
- It can be compared like this: **OSPF is "company internal navigation" and BGP is "intercity traffic rules"**. Within the company, you only care about "which road is the fastest", so you use the map + the shortest path (link status); but when crossing cities, you not only look at the speed, but also "whether there is a toll on this highway, whether the other party will let you pass, and who you are cooperating with." These "business relationships" cannot be expressed by distance, but can only be expressed by BGP attributes.
- **Why does BGP not discover the topology by itself**: Because ASs do not trust each other and are unwilling to expose their internal structures to each other. BGP only exchanges "which network segment I have here and which AS I pass through." This not only protects the internal topology, but is also sufficient for making routing decisions.
- **The reason why BGP relies on IGP**: BGP neighbors are usually established using loopback, and the next-hop is often the loopback address. These addresses must be guaranteed to be reachable by OSPF/IS-IS first, otherwise the BGP neighbors and routes will not be loaded into the table.

**Common questions from interviewers**
- "Why do we need OSPF when we have BGP?" → BGP is not responsible for internal reachability; the underlying interconnection address and loopback must be opened through IGP, and the next hop of MP-BGP also relies on IGP.
- "How to prevent BGP loops?" → Use AS_PATH between domains (discard routes containing your own AS when received), and IBGP split horizon within a domain, or use route reflectors/confederations to relax.

<a id="g3"></a>
## Group 3 OSPF

<a id="q17"></a>
### Q17. Introduce OSPF: basic principles, area division, and working process?
**Appearance**: H3C After-Sales Outsourcing Q5｜Nanjing Ruihai Side Q3 (Extended)

**Answer in one sentence (say this first)**:
"OSPF is a **Link State** type IGP, encapsulated on IP (**Protocol number 89**). It first relies on Hello to establish neighbors, then floods **LSA** to synchronize **LSDB**, and then each device uses itself as the root to run **SPF (Dijkstra)** to calculate the shortest path tree. It divides the network into **Areas** to control the flooding scale. **Area 0 is the backbone**, and all other areas must be hung in Area 0. Go up."

**Reference answer**:

- **Essence**: Link status IGP, encapsulated on IP (**Protocol number 89**), multicast `224.0.0.5` (AllSPFRouters, Hello/normal message) and `224.0.0.6` (AllDRouters, DR/BDR monitoring).

> **Intuition**: The distance vector (RIP) is "I heard from my neighbor that it can be reached there", but I only know the direction but not the whole picture; the link status is "I wrote the connection status of this three-acre area into a **notice sheet (LSA)** and sent it to the neighbor, who then forwarded it to the neighbor. Finally, everyone has a **whole network map (LSDB)**". With a map, you can calculate the route by yourself, so there is no loop and the convergence is fast**.

- **Working process**: ① Establish adjacency (Hello, default broadcast network hello 10s / dead 40s) → ② Flood LSA synchronization **LSDB** → ③ Run **SPF (Dijkstra)** with itself as the root and calculate the shortest path tree → ④ Generate routing table. Compared with distance vector (RIP), it has **global topology**, no loops, and fast convergence.

> **Why create neighbors first and then synchronize**: LSA is "what my trusted neighbors say", so the neighbor relationship must be confirmed first (Hello is visible in both directions) before the map can be spread.

- **Area**: **Area 0 is the backbone area**, other areas must be connected to Area 0 (otherwise use **virtual-link** to traverse). Area Border Router **ABR** (Area Border Router, connecting Area0 with other areas), Autonomous System Boundary Router **ASBR** (Autonomous System Boundary Router, introducing external routes).

> **Why is it designed this way**: The scope of LSA flooding does not cross areas by default. Divide a large network into several areas, draw its own map within each area, and only transfer **summary (Type 3)** between areas through ABR. In this way, the impact of link jitter is contained in one area, and all routers in the entire network will not be required to rerun SPF.
  >
> **Intuition**: Like company divisions - meetings are held every day within the department (flooding), and only one page of weekly reports (Type 3 summary) are sent across departments. Area 0 is the "general manager's office". All departments must be able to access it, otherwise information cannot be transmitted.

- **Role**: **DR/BDR** (Designated Router / Backup Designated Router, designated/backup designated router; election in broadcast/NBMA network, reducing the number of adjacencies; default priority is 1, the larger one takes precedence, the larger Router-ID wins, **non-preemption**); DRother stays in 2-Way.

> **Why DR is needed**: If there are n routers on an Ethernet segment, n(n-1)/2 relationships are required to establish adjacencies between them, and LSA flooding is of n² magnitude. After the DR is selected, everyone only establishes **Full** adjacencies with the DR/BDR, DRothers maintain 2-Way, and the flooding volume is reduced from n² to O(n).
  >
> The meaning of **non-preemption**: Once the DR is selected, even if it later connects to a router with a higher priority, it will not seize the DR identity - because preemption will cause the entire network to resynchronize the LSDB and cause flapping. We can only wait for DR to fail and BDR to take over.

- **Measurement**: Cost = reference bandwidth (default 10^8, i.e. 100M) / interface bandwidth; the default is 1 for Gigabit and above, and it is recommended to adjust `bandwidth-reference`.

> ** Pitfalls **: The default reference bandwidth is 100M, so the calculated Cost of 1G/10G ports is all 1. **Gigabit and 10G are equally fast in the eyes of OSPF**, so routing loses distinction. Huawei uses `bandwidth-reference` (for example, set to 1000) to increase the reference bandwidth, but all devices in the entire network must be changed uniformly, otherwise the Cost at both ends of the same link will be inconsistent.

- **Network Type**: Broadcast, Point-to-Point, NBMA, Point-to-Multipoint; Loopback Announcement/32.

> **Loopback's /32 is a frequently asked question in interviews**: Loopback is a host route. OSPF treats it as a Stub link and advertises it as **/32** - regardless of whether your mask is written as /24 or /8. Therefore, "Loopback neighbor establishment is normal but /32 is shown in the routing table" is not a fault, but a design.

- **Special Areas**: Stub, Totally Stub, NSSA, Totally NSSA (see Q23).
- **Stability**: Authentication (plain text/MD5/HMAC-SHA), BFD linkage, SPF suppression/intelligent timing, Graceful Restart.

> **BFD linkage** solves the problem of "OSPF's default dead time of 40s before discovering that the neighbor is down" - the link is actually broken and it takes 40s to start to converge. After accessing BFD, **millisecond level** perception can be achieved.

<a id="q18"></a>
### Q18. What is the simplest configuration of OSPF on two devices? How to view the results? What is the difference between OSPF and BGP in how they write masks when announcing networks?
**Appearance**: Shanghai Nair Q2, Q5

**Answer in one sentence (say this first)**:
"The simplest configuration is to start the process + set the Router-ID + enter the area + declare the network segment** (or directly under the interface `ospf enable`). Verify whether the neighbor has arrived **Full** and whether the LSDB is synchronized. The difference in mask is: **OSPF uses anti-mask (wildcard)**, **BGP uses normal subnet mask, and this precise route must be in the routing table before it will be published**."

**Reference answer**:

- **HUAWEI VRP**:
  ```
  ospf 1 router-id 1.1.1.1          # 进程号 1（本地意义），手工指定 Router-ID
   area 0                           # 进入骨干区域 Area 0
    network 10.0.0.0 0.0.0.255      # 反掩码宣告：匹配 10.0.0.0~10.0.0.255 上有 OSPF 的接口
  ```
Or under the interface: ` ospf enable 1 area 0` (no network required). Cisco: `router ospf 1` → `router-id 1.1.1.1` → `network 10.0.0.0 0.0.0.255 area 0` or interface `ip ospf 1 area 0`.

> **The difference between the two declaration methods**: `network` means "batch interfaces by network segment" (it saves trouble when there are many interfaces on one device); `ospf enable` under the interface means "precisely specify this interface", the configuration intention is clearer, and other interfaces will not be added to OSPF by mistake.

- **Establishment conditions**: The interfaces at both ends are **the same network segment, the same area, the same hello/dead, the same authentication, the same area type/stub flag, and the same MTU**; Router-ID does not conflict.

> **Why do we need to align item by item**: The OSPF Hello message carries these parameters**. After receiving it, the peer compares them item by item. If any item is inconsistent, the Hello is discarded**. Therefore, 90% of "neighbors can't get up" is not because the protocol is broken, but because a certain parameter is not correct - this corresponds to the Q20 troubleshooting idea.
  >
> The consequences of **Router-ID conflict** are more subtle: two devices have the same Router-ID, and neighbors may be established, but **the same LSA from two sources** will appear in the LSDB, causing routing calculations to be messed up.

- **Verification command (Huawei)**: `display ospf peer brief`, `display ospf interface`, `display ospf lsdb`, `display ospf routing`, `display ospf brief`; Cisco: `show ip ospf neighbor / interface / database / route`. The neighbor reaches **Full**, the LSDB is synchronized, and the peer loopback/service route is learned, which means success.

> **Each of the four commands controls a section**. Checking in this order saves time:
> - `display ospf peer brief` → Whether the neighbor ** is there and what state it is in ** (see this first).
> - `display ospf interface` → Whether the interface** has entered OSPF**, network type, who is the DR, and how much hello/dead is configured.
> - `display ospf lsdb` → The map is **complete** and the LSA type is correct.
> - `display ospf routing` → Route **calculated not**.

- **Differences in mask writing**:
- **OSPF (Huawei)**: `network 10.0.0.0 0.0.0.255`, followed by **anti-mask (wildcard mask)**; `network 10.0.0.1 0.0.0.0 area 0` means an exact match of the interface address.

> **Intuition**: In the anti-mask, **0 = must match, 1 = don’t care**. `0.0.0.255` means "the first three bytes must be equal to 10.0.0, the last byte is whatever", which just encloses a /24 network segment.

- **OSPF (Cisco)**: Also anti-mask `network 10.0.0.0 0.0.0.255 area 0`.
- **BGP (Huawei/Cisco)**: Use **normal subnet mask**, `network 10.0.0.0 255.255.255.0` / `network 10.0.0.0 mask 255.255.255.0`, and **exact matching routes must exist in the routing table** before publishing.

> **Why is BGP so strict**: OSPF's `network` is "**Which interfaces participate in OSPF**", which is a **control plane** behavior; BGP's `network` is "**which route I want to announce to my neighbors**", which is a **route publishing** behavior. BGP itself does not create routes out of thin air - you write `network 10.1.1.0 255.255.255.0`, and if there is no such route in the routing table (for example, there is only a large segment like 10.1.0.0/16), it will send nothing and the neighbor will not receive any. This is the most common pitfall for newbies.

- **Error-prone points**: The original interview only answered "Write 0.0.0.0 for OSPF and normal mask for BGP", and did not explain the exact matching requirements between the concept of "anti-masking" and BGP.

> **Must be corrected**: Saying "OSPF writes 0.0.0.0" is **only half the story**. The precise statement is: OSPF writes **anti-mask/wildcard mask**, `0.0.0.0` is just a special case of "exactly matching an address". Moreover, anti-masking does not require continuity (you can write something strange like `0.0.0.254`), but continuous anti-masking is used in actual combat.

<a id="q19"></a>
### Q19. What are the 7 states of the OSPF neighbor state machine? What work does each state accomplish?
**Appearance**: Shanghai Nair Q3 | Nanjing Ruihai Q3 | iSoftStone Q15 | H3C after-sales outsourcing Q6 | H3C test Q11

**Answer in one sentence (say this first)**:
"**Down → Init → 2-Way → ExStart → Exchange → Loading → Full**. The first three steps are **recognition** (receive Hello, see each other, select DR), the middle three steps are **reconciliation** (select master and slave, exchange directory, request details), and the last step is **account alignment** (LSDB is completely consistent)."

**Reference answer** (recite in order: **Down → Init → 2-Way → ExStart → Exchange → Loading → Full**, NBMA also has Attempt):

1. **Down**: No Hello is received, the neighbor is in initial state (same when the interface is down or OSPF is not enabled).

> **What are you doing**: Not doing anything, haven’t seen each other yet.
> **Explanation for stuck here**: There is no physical connection/the interface is not declared to be in OSPF/the other party's Hello has not reached my side at all. This is "not even seeing anyone".

2. **Init**: Receive peer Hello, but **does not have its own Router-ID** (one-way discovery); enter 2-Way after seeing itself in both directions.

> **What are you doing**: I see you, but **I'm not sure yet if you see me**.
> **Why rely on Router-ID to determine**: There is a **Neighbor field** in the Hello message, which lists the "Router-ID of the neighbor I already know". If my Router-ID is not written in the Hello sent by the peer, it means that it has not received my Hello - **One-way communication**.
> **Stuck here explanation**: Typical **single pass** - a single fiber is broken, the ACL only allows one direction, and the authentication or area parameters are inconsistent, causing the peer to lose my Hello.

3. **2-Way**: Two-way communication is established; the broadcast network **elects DR/BDR** at this stage (wait for 40s Wait Timer or first come first served); DRother stays in 2-Way and enters the next state with DR/BDR.

> **What are you doing**: Confirming to each other "I know you and you know me" while **voting for DR/BDR**.
> **Why do DRothers stop at 2-Way**: This is the value of the DR mechanism - there is no need to establish Full adjacencies between non-DRs, and there is no need to synchronize LSDB, thus saving a large number of sessions.
> **Explanation of stuck here**: **It is usually normal for a single neighbor to stop in 2-Way** (between DRothers); but if **all neighbors stop in 2-Way** there is a problem: all priorities are configured to 0, resulting in no DR being selected, multicast 224.0.0.5/6 is unreachable, and the network types on both sides are inconsistent.

4. **ExStart**: **Select master and slave** (the one with the larger Router-ID is Master and controls the DD sequence number), and exchange empty DD messages to determine the initial sequence number.

> **What are you doing**: Before officially exchanging databases, first **separate the master and slave and agree on which serial number to start numbering**. What is exchanged in this step is **empty DD messages** (with only the I/M/MS flag bit and initial sequence number), which do not carry any LSA information.
> **Why choose master-slave**: If two devices send DD at the same time, there will be a serial number fight, so one party must be the Master and be responsible for advancing the serial number, and the Slave only confirms.
> **Explanation of stuck here**: **The most common cause is the MTU inconsistency at both ends** - the DD packet contains an MTU field, and the receiver discards it when it finds it is larger than its own, and the negotiation will never be completed; the second is Router-ID conflict.

5. **Exchange**: Exchange **DD (DBD, Database Description) packets** with only the LSA header summary, and compare them with the local LSDB to determine which LSAs are missing.

> **What are you doing**: **To directory**. The DD message contains the **header** (type, LS ID, Adv Router, sequence number, checksum) of each LSA, which is like the content page of a book, without the text.
> **Why should the directory be sent first**: LSDB may have hundreds or thousands of LSAs, and retransmitting all of them is too wasteful. First, check the directory and only find "which items I am missing", and then accurately fill them in the next stage.
> **Explanation for stuck here**: It is still mostly an MTU problem (same origin as ExStart), or link packet loss that causes DD to be transmitted incompletely.

6. **Loading**: Send **LSR** (Link State Request) to the missing LSA, the opposite end returns **LSU** (Link State Update), and the local end returns **LSAck**; enter Full after completing.

> **What are you doing**: **Please be detailed**. This is the stage where the LSA **text** is actually transmitted, using the LSR/LSU/LSAck trio.
> **Explanation for stuck here**: LSU cannot be transmitted - the link quality is poor, large packets are discarded by MTU/ACL, and the LSDB itself is abnormal.

7. **Full**: LSDB is fully synchronized and full adjacency is established (ABR/ASBR and DR, etc.).

> **What are you doing**: The accounts are aligned, the maps on both sides are exactly the same, and then each runs SPF to calculate the route.
> **Note**: **Full does not mean there is a route**. Full only means that the LSDB is synchronized; if the area type (such as Stub) blocks the LSA or is filtered by route-policy, the route will still not be learned - this is the situation in the last row of the Q20 table.

- **Memory method**: **D-I-2-E-E-L-F** ("2W select DR, ExStart select master-slave, Exchange publish directory, Loading requires details").

> **Give me a more vivid picture**:
> - Down = Not knocking on the door yet
> - Init = I saw someone at the door, but they didn't see me
> - 2-Way = Nod and greet each other (by the way, choose the "team leader" DR)
> - ExStart = Discuss "who will read and to what page"
> - Exchange = Report the book catalog to each other and mark "I don't have these pages"
> - Loading = photocopy the missing pages
> - Full = The books on both sides are exactly the same

- **Error-prone points**: Loading was missed three times in the original interview; LSR/LSU/LSAck was in **Loading** not Exchange; the first stage of the DD message was an empty message (ExStart).

> **Required memorization and correction**: **Exchange only sends "directory" (DD), and Loading only sends "text" (LSU)**. The interviewer will almost certainly ask this question: "In which state is LSU sent?" An incorrect answer means that the state machine is not answered correctly.

<a id="q20"></a>
### Q20. The OSPF neighbor between two devices cannot be established. How to troubleshoot by status?
**Appearances**: Shanghai Nair Q3 | Nanjing Ruihai Q4 | iSoftStone third Q6 | Huaxun Q1 | H3C test Q12 | Senior exchange H Q5

**Answer in one sentence (say this first)**:
"**First check which state the neighbor is stuck in** - the state itself is the most accurate clue; then compare the configuration one by one according to the dimensions corresponding to this stage (**Hello parameters are consistent, single and bidirectional communication, MTU, authentication**), coupled with `display ospf peer verbose` + `display ospf error` + three-piece packet capture set for verification."

**Reference answer**:

| Stuck status | Common causes | Troubleshooting methods |
|---|---|---|
| **Down (no neighbor)** | Physical/protocol down, IP different network segment, not announced in the area, `silent-interface`, ACL/firewall blocking IP 89, multicast 224.0.0.5 banned, Router-ID conflict | `display ospf interface`, `display ip interface brief`, `display ospf error`, `display acl`, `display current-configuration` |
| **Init** | **One-way communication** (only one end receives Hello): fiber single pass/optical attenuation, ACL/policy routing only passes through one side, authentication inconsistency, area ID/area type/Hello/Dead/network type inconsistency (remote Hello is discarded), MTU abnormality | `display ospf peer verbose`, `display ospf error`, packet capture (see Hello parameters), check the configuration of both ends and compare them item by item |
| **2-Way** | Normal (between DRothers); **If all neighbors stop in 2-Way**: DR election failed (priorities are all 0), multicast 224.0.0.5/6 is unreachable, and the network types on both sides are inconsistent | `display ospf interface` See DR/BDR, `display ospf peer`, packet capture |
| **ExStart / Exchange** | **MTU inconsistency at both ends** (DD packets are not fragmented), Router-ID conflict, repeated Hello reception hardware/link problems | `display interface` Compare MTU (Huawei can `ospf mtu-enable` verify DD MTU), `display ospf error`, change MTU to a smaller value/enable ignore |
| **Loading** | LSA cannot be transmitted: poor link quality, MTU, ACL packet loss, LSDB exception | `display ospf lsdb`, packet capture, `display logbuffer` |
| **Full but unable to learn routes** | Area type (Stub/NSSA) blocking, route-policy/distribute-list filtering, ABR/virtual link issues | `display ospf routing`, `display ospf lsdb`, check step by step |

> **How ​​to use this table**: During the interview, don't recite "MTU is inconsistent" right from the beginning, but first say "**It depends on the status**".
>
> - **Down** = I didn't even receive Hello → Check **Layer 2/Layer 3 connectivity + whether the interface is announced**.
> - **Init** = I received Hello, but the other party confiscated mine → Check **One-way + Hello parameters**.
> - **2-Way (all stop)** = Both see each other, but **cannot select DR** or **network type does not match**.
> - **ExStart/Exchange** = Recognition is completed, **Can't agree on exchanging directories** → The first choice is to suspect **MTU**.
> - **Loading** = Directory matching is completed, **details cannot be transmitted** → Check **packet loss/MTU/ACL**.
> - **Full cannot learn the route** = The neighbor is good, **the route is blocked** → Check the **area type/filtering policy**.
>
> **Why is the MTU stuck on ExStart**: The DD packet header carries the **Interface MTU** field, and both ends compare with each other. Huawei does not do this verification by default, so it may be possible to build an interface if the MTU at both ends is inconsistent. Once the interface is configured with `ospf mtu-enable`, the MTU will be inconsistent and will be stuck in ExStart forever. This is the standard answer to the favorite interview question "What's the situation with ExStart?"

- **One sentence**: "**First look at the neighbor status positioning stage, and then compare the four dimensions of Hello parameters/unidirectional/bidirectional/MTU/authentication** in this stage, and use `display ospf peer verbose` + `display ospf error` + packet capture to verify."

> **Add a practical sequence** (check this on site):
> 1. `display ospf peer brief` → Confirm which state the card is in.
> 2. `display ospf error` → The device’s own statistics of **error reasons** (hello packet loss, MTU mismatch, authentication failure are all counted), this is the most trouble-free clue.
> 3. `display ospf interface` → Compare hello/dead, area, network type, and DR** on both ends.
> 4. If it still doesn’t work, capture packets from both ends at the same time to see what parameters are included in Hello.

<a id="q21"></a>
### Q21. What LSA types are there in OSPF? What are the functions of each type? (Category 1/2/3/4/5/7)
**Appearance**: H3C after-sales outsourcing Q5 | H3C test side Q14–Q17

**Answer in one sentence (say this first)**:
"**Class 1/2 draws the topology within the area** (self + DR describes the network segment), **Class 3 transmits inter-area routing** (sent by ABR), **Class 4 tells others where the ASBR is** (sent by ABR), **Class 5 carries external routing** (sent by ASBR, full AS flooding), **Class 7 is the external route** in NSSA** (sent by ASBR within NSSA, only within NSSA)."

**Reference answer**:

| Type | Name | Producer | Flood Scope | Effect |
|---|---|---|---|---|
| **1** | Router LSA | Each router in the area | This area | Describe its own interface/link status, cost, neighbors, and calculate intra-area routes |
| **2** | Network LSA | **DR** (broadcast/NBMA network segment) | This area | Describes the mask and connected DRother list of the network segment, Type1+Type2 jointly draws the area topology |
| **3** | Network-Summary LSA | **ABR** | Other areas except this area | Inter-area routing advertisement (sending the routing summary of an area to other areas) |
| **4** | ASBR-Summary LSA | **ABR** | Except for the area where the ASBR is located | **Inform other areas where the ASBR is** to make external route calculations reachable |
| **5** | AS-External LSA | **ASBR** | Entire AS (except special areas) | External imported routes (redistribution) with Metric/Forwarding Address/External Type |
| **7** | NSSA-External LSA | ASBR within NSSA | **NSSA area only** | Advertise external routes within NSSA, at ABR **Category 7 to Category 5** |
| (6) | Group Membership LSA | — | — | MOSPF multicast extension, basically not used |

> **Remember in one sentence "who sent it, to whom it was sent, and what it was pretending to be"**:
>
> | Type | Who sent it | To whom (flood range) | What is inside |
> |---|---|---|---|
> | **1** | Each router | Within this area | What interfaces do I have, who is connected to them, and how much is the cost ("my own connection status") |
> | **2** | **DR** | Within this area | **Mask** of this network segment + **All routers** hanging on this network segment ("What does this network segment look like") |
> | **3** | **ABR** | Other areas | The prefix + cost of a certain **inter-area route** ("If other areas have this network segment, how far is it from me?") |
> | **4** | **ABR** | Areas outside the area** where the ASBR is located | **ASBR's Router-ID + its cost** ("The entrance to external routing is on this device") |
> | **5** | **ASBR** | Entire AS (except Stub/Totally Stub/NSSA) | **External Routing Prefix + Metric + Forwarding Address + External Type** |
> | **7** | ASBR within NSSA | **Only within this NSSA** | External routing prefix (the content is the same as Category 5, with the addition of P-bit to determine whether it can be converted to Category 5) |
>
> **Why do Category 1 and Category 2 need to cooperate**: Category 1 only says "Which network segment am I connected to", but the **mask** of the network segment and **what devices are attached to it** need to be completed by DR's Category 2. Together, the routers in the area can draw a complete topology diagram (this is the input of SPF).
>
> **Why is Class 3 not called "topology" but called "summary"**: ABR will not pass Class 1/2 of Area 1 to Area 2 as it is (then the flooding range will be out of control), but **regenerate a Class 3 with only prefix and overhead** - from the perspective of Area 2, it does not need to know what the inside of Area 1 looks like, it only knows "how far to get there from ABR". This is where "**Zone = Layered Map**" comes in.

- **Additional**: Type 8/9/10/11 is Opaque LSA (vendor extension: Traffic Engineering TE, Graceful Restart, etc.); P2P links are described with Type1 without Type2; Loopback is advertised through Type1 with /32 host route.

> **Opaque LSA numbering rule**: Category 8 local link range, Category 9 local area range, Category 10 local area range (for TE traffic engineering), Category 11 full AS range. In actual projects, the most common ones are Category 10 (MPLS TE) and Category 9 (Graceful Restart).

- **Error-prone points**: Category 4 is the **ASBR location** generated by ABR, not "external routing"; Category 6 is not a special area; Category 7 only exists in NSSA.

> **Must be corrected**: Many people refer to Category 4 as "external routing", which is **wrong**. The external route is **Category 5**, sent by **ASBR**; **Category 4 is the "guide sign"** sent by ABR, which only tells other areas "which device the ASBR is on".
  >
> **Why is this guide sign**: When other areas receive type 5 external routes, the prefix alone is useless - you also need to know **how to get to that ASBR** for the next hop. Routers in the area where the ASBR is located can find it by relying on type 1 LSA (marked with **E-bit**, which means "I am ASBR"); but routers outside the area cannot see the type 1, so the ABR specifically generates type 4 to report the location and cost of the ASBR across areas.
  >
> **Memory formula**: "**1, 2 draw pictures, 3 transmit routing, 4 guide, 5 out-of-band, 7 replaces 5** in NSSA".

<a id="q22"></a>
### Q22. What is the role of Type 4 LSA? In what scenarios is Type 2 (Network LSA) not used?
**Appearance**: H3C test side Q16, Q18

**Answer in one sentence (say this first)**:
"**Type 4 is a "guide sign"** sent by ABR, telling other areas "which device the ASBR is on and how much it costs to get there", so that they can follow this line to find the next hop of the Type 5 external route. **Type 2 is only available on networks with DR (Broadcast/NBMA)**; P2P, P2MP, and Loopback do not have DR, so Type 2 is not used, and all link information is written in Type 1 ”

**Reference answer**:

- **Type 4**: Generated by ABR, advertising "ASBR's Router-ID and the cost to reach the ASBR", so that **internal routers in other areas** can calculate "how to go to the ASBR", and then combine it with Type 5 to calculate the next hop and total cost of the external route. It is only required when there is an external route (Type5) and the ASBR is not in this area.

> **Intuition**: Think of ASBR as "the only customs to the outside world". Type 5 LSA is an "overseas package list" (which network segments are outside the AS), but the list does not say "which building the customs is in". Category 4 is the **Guide Sign**: "Customs is at Building X, walk 20 kilometers from here."
  >
> **So**: Routers in the area where the ASBR is located don't need Type 4 - they recognize the ASBR from the E-bit of the Type 1 LSA. Category 4 is only required in **other areas**. This also explains the "Flood range: except the area where ASBR is located" in the table.
  >
> **When will there be no Category 4 at all**: If there is **no redistribution** in the entire OSPF domain (no Category 5), then Category 4 will not exist either, since there is no "external entry" to point the way to.

- **Type 2 is not used**: Type 2 is only generated by DR on multi-access networks with DR such as **Broadcast and NBMA**; **Point-to-point P2P and P2MP links** do not have DR/BDR, so Type 2 is not needed and is directly described by the point-to-point link in Type 1; Loopback also only sends Type 1 Stub links.

> **Why P2P does not need Type 2**: The role of Type 2 is to "describe all members on a shared network segment". There are **only two devices** on the P2P link. It is enough to directly state "who I am connected to through this link and the cost" in the Type 1 LSA - **one person can complete the drawing with one Type 1**, and there is no need for the DR to come forward to summarize.
  >
> **Special processing of Loopback**: Loopback is described as **Stub link** (Stub Network) in Category 1. It has no neighbors and does not participate in topology calculation. It is just "I have this /32 hanging on me".

- **Extension**: If the broadcast interface is configured as `ospf network-type p2p`, Type 2 will no longer be sent.

> **Practical reminder**: `network-type` Both ends **must be consistent**. Broadcast on one end and P2P on the other will cause the neighbor to get stuck in 2-Way or ExStart (the network type field in the Hello parameter is inconsistent, and the DR election logic does not match). This is a typical reason for "neighbors dropped after changing network-type".

<a id="q23"></a>
### Q23. What is the difference between Stub / Totally Stub / NSSA / Totally NSSA? How is Type 7 different from Type 5?
**Appearance**: H3C test side Q14, Q15

**Answer in one sentence (say this first)**:
"**Stub blocks Category 5 (external routes)**, and ABR issues a default route instead; **Totally Stub also blocks Category 3**, leaving almost only one default route in the area; **NSSA retains the "less collection" feature of Stub, but allows itself to introduce external routes**, and uses **Type 7** to flood the area; **Totally NSSA is NSSA + Connect 3 Classes are also blocked. The core purpose is to reduce the size of LSDB and reduce the impact of external route flapping on SPF."

**Reference answer**:

| Area Type | Denied LSA | Allow external routes to be imported | Default route | Remarks |
|---|---|---|---|---|
| Normal area | None | Yes (Type5) | No | — |
| **Stub** | Type 4, 5 | No | ABR automatically delivers Type3 0.0.0.0/0 | All routers need to be configured `stub` |
| **Totally Stub** | Type 4, 5 ** and Type 3 (except default)** | No | Same as above | Only `stub no-summary` on ABR, almost only the default route at the edge of the area |
| **NSSA** | Type 4, 5 (Type7 allowed) | Yes (Type7 flooding in the area) | `nssa default-route-advertise` needs to be configured on the ABR to deliver the default | Retain inter-area Type3; solve the problem that Stub cannot import external routes |
| **Totally NSSA** | Type 4, 5, Type 3 (except default) | Yes (Type7) | Same as above | `nssa no-summary` |

> **Four sentences distinguish four areas**:
>
> - **Stub** = "**I don't care about external routes in other places**, just use ABR's default route if necessary." (Blocking Category 4/5)
> - **Totally Stub** = "**I don't care about the routes in other areas**, they all take the default route anyway." (block 4/5 + 3 categories, **only leave the default**)
> - **NSSA** = "**I don't receive external routes from outside, but I have external routes here that I want to send out**." (block 4/5, send and receive category 7)
> - **Totally NSSA** = NSSA + "**I don't want routes from other areas**." (blocks 4/5 + category 3, sends and receives category 7)
>
> **Why Stub is designed**: The router performance in the edge area (such as a branch office) is weak and the routing table is small. **There is no ability to maintain hundreds or thousands of external routes in the entire network**. Let it take only one default route, which saves resources and makes SPF run faster. This is a typical engineering trade-off of "**exchanging information for resources**".
>
> **Where does "Totally" of Totally Stub fall**: It is implemented by `stub no-summary` on ABR. **Note the configuration scope**: **Every** router in the `stub` area must be configured (because each other needs to confirm that the area type is consistent in Hello), but `no-summary` **is only configured on the ABR**.

- **Type 7 vs Type 5**:
- **Generated by**: Type7 is generated by ASBR inside **NSSA**; Type5 is generated by ASBR in the common area (after conversion by ABR in NSSA).
- **Flooding Scope**: Type7 **only within NSSA**; Type5 floods the entire AS (except special areas).
- **Flag bit**: Type7's **P-bit (Propagate bit)** is set to 1 to allow ABR to do **7→5 conversion**; FA/overhead is considered when calculating after conversion; the converter is used by the Router-ID with the larger one (or configured `translator-always`), and needs to prevent loops.
- **Purpose**: Reduce LSDB, reduce the impact of external route flapping on SPF, and isolate external routes.

> **Intuition**: NSSA is an area with "both walls and side entrances**". The wall blocks the Category 5 outside (saving resources), and the side door allows the ASBR in the area to send external routes out - but this route uses the "internal pass" of Category 7 in the area and is not flooded out as Category 5. When we got to ABR, ABR felt that "the outside world should know this route", so it changed it into a Category 5 pass (7→5 conversion) and then sent it out.
  >
> **P-bit meaning**: The **P-bit of this Category 7 route determines whether it can pass NSSA**. If ASBR only wants to use it locally and does not want the whole network to know, set the P-bit to 0 and ABR will not perform conversion. **This is a "disclosure to the public" switch**.
  >
> **Why should the converter choose a converter with a larger Router-ID**: An NSSA may have multiple ABRs. If they all perform 7→5 conversion, the same external route will be **repeatedly sent into multiple Category 5** copies. By default, the one with the larger **Router-ID** is elected as the converter, and the remaining ABRs are only used as backups - this not only avoids duplication, but also ensures that someone will take over when the main converter fails (requires loop prevention).

<a id="q24"></a>
### Q24. Tell us about the most successful OSPF multi-area experiment you have ever done (topology, virtual links, redistribution, filtering)?
**Appearance**: iSoftStone second page Q7 | iSoftStone third page Q5 | H3C test first page Q13

**Answer in one sentence (say this first)**:
"I built a multi-area topology of 5 Cisco routers on EVE-NG: Area 0 backbone + several non-backbone areas (including one NSSA), and accomplished four things: **Multi-area ABR transmission type 3**, **virtual links to connect island areas back to the backbone**, **ASBR redistribution to introduce external routes**, **use distribute-list / route-policy for route filtering**, press `neighbor → database → route` when verifying We confirmed it step by step, and finally checked out two problems: the neighbor couldn’t get up and the filtering direction was reversed.”

**Reference answer** (speak according to "Background → Topology → Technical Points → Troubleshooting → Harvest"):

- **Topology**: EVE-NG emulator, 5 routers (Cisco IOS), Area 0 backbone + several non-backbone areas (with NSSA).

- **Key technical points**:
1. **Multiple areas**: Different interfaces on the ABR are declared into different areas, `network` is declared; ABR generates Type3.

> **How ​​to confirm that you are paired**: The characteristic of ABR is "**There are interfaces in Area 0 and there are interfaces in other areas**". `show ip ospf` You can directly see "It is an area border router".

2. **Virtual link**: When the non-backbone area can only connect to Area 0 through other areas, configure `area x virtual-link 对端 Router-ID` between the ABRs in the traversing area (not within Stub/NSSA).

> **Why virtual links are needed**: OSPF stipulates that **all areas must be directly linked to Area 0**. If Area 2 is only connected to Area 1 (not connected to Area 0), the route from Area 2 cannot be transmitted. The virtual link is to build a logical link between two ABRs on Area 1 (traversing area), making Area 2 appear to be "directly connected" to Area 0.
     >
> **Why not within Stub/NSSA**: The essence of a virtual link is to **allow Type 1/Type 2 LSAs to pass through this area** to reestablish adjacencies, while Stub/NSSA just **filters LSA**, which is logically contradictory. Therefore, when configuring virtual links, the traversing area must be a normal area.
     >
> **Note**: **x in `area x virtual-link` is the traversing area number** (not the target area), followed by the **Router-ID** of the peer ABR. Writing these two incorrectly is the most common reason for failure among newbies.

3. **External route import**: Use `redistribute static/connected/rip subnets` and so on to import the route, with default metric/type; ASBR in NSSA uses redistribution to generate Type7.

> **`subnets` The keyword is very important**: Without adding `subnets`, the redistribution will only bring the main network** (for example, only 10.0.0.0/8 will be sent, and subnets such as 10.1.1.0/24 will be lost). This is the classic reason for "incomplete routing after redistribution".
     >
> **Default metric/type**: The default route for redistribution is **E2 (External Type 2)** - **The cost only looks at the external metric, and the internal cost to ASBR is not accumulated**. Therefore, multiple E2 routes introduced by the same ASBR have the same cost in the domain, and it is easy to select unreasonable paths. If you want to select routes based on topology, change it to **E1** (accumulated internal overhead).

4. **Route filtering**: `distribute-list/ip-prefix/route-policy` In inbound or outbound filtering, control which external/redistributed routes are published or received.

5. **Verification**: `show ip ospf neighbor`, `show ip ospf database`, `show ip route ospf`, and the LSDB of each region only contain the expected types.

> **Highest standard for verification**: In the NSSA area `show ip ospf database` should **not see Category 5 but can see Category 7**; in the Stub area should **not see Category 4/5 and only have a Category 3 default** issued by an ABR. **Whether the LSDB type is clean** is the gold standard for judging whether a special area is paired or not.

- **Troubleshooting experience**: Neighbors cannot get up (configuration error: zone/interface mask/authentication) → Check item by item; filtering rules do not take effect (direction in/out reversed) → Adjust `distribute-list in/out`.

> **Judgment formula for filtering direction**: `in` means "**Do I want to receive**", `out` means "**Do I want to send**". If you want to control "which messages are only sent out from this area" use `out`, and if you want to control "which messages are only received from neighbors" use `in`. The performance of the opposite direction is that the filtering seems to be completely ineffective (because you are controlling the other direction).

- **Improvement suggestions**: When describing, add "Which ABR/ASBR is it, where does the external route come from, the filtering direction, and the difference in routing tables before and after verification" to avoid just saying "I have done it and it went smoothly".

> **Three things the interviewer really wants to hear**:
> 1. **You know who is ABR and who is ASBR** in your topology (it means you understand the role and are not memorizing orders).
> 2. **You can tell where the routes come from and where they go** (it means you can read LSDB and routing tables).
> 3. **You have stepped on the pit and positioned it** (it means you have really done it, rather than following the tutorial).
  >
> So when answering, **take the initiative to draw the topology and say** ("R1 is ABR, R3 is ASBR, redistribute RIP in"), which is much more useful than reporting a bunch of commands.

<a id="g4"></a>
## Group 4 BGP

<a id="q25"></a>
### Q25. What messages need to be exchanged to establish a BGP neighbor? How is the process (state machine)?
**Appearance**: H3C test side 2 Q18

**Answer in one sentence (say this first)**:
"BGP **does not have Hello**. It first establishes a **TCP 179** connection, then sends an **Open** message to negotiate parameters after TCP is connected, and then confirms with **Keepalive**, and then uses **Update** to incrementally send routes; if an error occurs, it sends a **Notification** and disconnects. The state machine is **Idle → Connect → Active → OpenSent → OpenConfirm → Established**."

**Reference answer**:

- **Four types of core messages**: **Open** (version/local AS/Hold Time/Router-ID/capability), **Keepalive**, **Update** (NLRI + path attributes + Withdrawn Routes), **Notification** (error notification and disconnection); and **Route-Refresh** (route refresh).

> **Intuitive Correspondence**:
> - **Open** = hand over business card ("Which AS am I, my Router-ID, my version, how long can you last without contacting me and then consider me dead").
> - **Keepalive** = Regularly report that you are safe ("I am still alive").
> - **Update** = Real delivery (which prefixes are added, which prefixes are revoked, and what attributes are added).
> - **Notification** = Fall out and leave ("The parameters can't be agreed upon/something went wrong, I'm leaving", and then TCP is disconnected).
> - **Route-Refresh** = "Send me your route again" (you don't need to disconnect and restart after changing the inbound policy).

- **Not Hello**: BGP establishes a TCP connection (**port 179**, three-way handshake), and sends Open after successful TCP.

> **Why doesn’t BGP design its own Hello**: BGP is a **cross-AS** protocol. Neighbors may be on the other side of the earth with countless devices in between. Implementing "periodic detection" by yourself is neither reliable nor necessary. **TCP has guaranteed reliable and orderly transmission**, BGP is directly built on TCP, eliminating the need for a keep-alive mechanism.
  >
> **Side effects**: Because it is built on TCP, **TCP 179 unavailability is the number one reason why BGP neighbors cannot get up** - ACL forgets to release 179, the peer is not configured with `listen`, and there is a firewall in the middle, it will get stuck.

- **State Machine**: Idle → Connect → Active → **OpenSent** → **OpenConfirm** → **Established**.
1. Idle: initial, waiting for startup event;

> **What are you doing**: Not started yet. Wait for configuration/startup events (such as neighbor configuration, or retry timer expiration).
> **Explanation for being stuck here**: The neighbor **is not worthy at all**, or has been `shutdown`.

2. Connect: initiate TCP connection;

> **What are you doing**: Performing **TCP three-way handshake**, initiating a connection to the peer's port 179.

3. Active: Retry after connection failure (stuck in Active is usually TCP 179 unreachable/neighbor address unreachable/AS misconfiguration);

> **What are you doing**: TCP cannot connect, **retry repeatedly**. The name Active is actually ironic - it is the state of "the** is spinning around in anxiety but cannot connect to the**".
> **Explanation of stuck here (highest frequency)**: **TCP 179 unreachable** (ACL/firewall interception), **Neighbor address unreachable** (no routing, the peer does not use this address to establish a neighbor, IBGP uses Loopback but does not configure `connect-interface`), **AS number mismatch** (the peer will send a Notification rejection after receiving Open).

4. OpenSent: Open has been sent, waiting for the peer to open; check version, AS number, Hold Time;

> **What are you doing**: TCP is connected, **business card has been handed out**, waiting for the other party's business card.
> **Stuck here description**: **AS number does not match** (most common), **version incompatible**, **Router-ID conflict**, **capability negotiation failed**. The peer will send a Notification to tell you the reason. The fastest way is to check the log.

5. OpenConfirm: Receive Keepalive and wait for confirmation;

> **What is it doing**: Open negotiation passed, waiting for **Keepalive** from the peer for final confirmation.
> **Stuck here description**: Keepalive cannot be received - usually **authentication (MD5) mismatch**, or intermediate device interception/packet loss.

6. Established: After receiving Keepalive, the neighbor is established; then incrementally send Update.

> **What is it doing**: The neighbor is officially established and starts **exchanging routes**.
> **Note**: **Established does not mean there is a route**. It may be that the peer does not have `network`, or is filtered by prefix-list/route-policy, or the next hop is unreachable, causing the route to fail to enter the IP routing table.

- **Timer**: Keepalive defaults to Hold/3 (60s), Hold 180s; hold 0 means no keepalive.

> **Why Hold/3**: If no packets are received for 3 consecutive cycles, the neighbor is determined to be dead to avoid misjudgment caused by a single packet loss. Default **Hold 180s / Keepalive 60s**.
  >
> **Hold Time takes the smaller one**: When the two ends negotiate, take the smaller value of the **Hold Time** of both parties, and then calculate the Keepalive according to it. So one end is configured with 180, the other end is configured with 30, and the final effective value is 30.

- **Original interview performance**: The answer "Sending Hello first like OSPF" is a mistake. BGP does not have Hello, so it must be corrected to "TCP 179 + Open".

> **Required correction**: **BGP has no Hello**. The interviewer is waiting for you to make a mistake in this question - once you say "Hello first", you will immediately be asked "How does BGP survive?" The correct link is: **TCP three-way handshake (179) → Open → Keepalive → Update**.

<a id="q26"></a>
### Q26. How to do simple configuration of BGP? (Huawei VRP/Cisco)
**Appearance**: Shanghai Nair Q4

**Answer in one sentence (say this first)**:
"There are four steps to configure BGP: **Determine the Router-ID in the process → Specify the neighbor and its AS → Network announcement route (the routing table must have accurate routes) → Verify**. For IBGP, remember to use Loopback to establish neighbor + next-hop-self**; For indirect EBGP, you must turn on `ebgp-max-hop`."

**Reference answer**:

- **Huawei VRP (EBGP)**:
  ```
  bgp 65001                                # 启动 BGP 进程，本端 AS 号 65001
   router-id 1.1.1.1                       # 手工指定 Router-ID（建议与 Loopback 一致）
   peer 10.0.0.2 as-number 65002           # 声明邻居地址及其 AS（不同 AS = EBGP）
   network 10.1.1.0 255.255.255.0          # 宣告路由：必须是正常掩码，且路由表中须有精确匹配
  ```
- **Cisco**: `router bgp 65001` → `bgp router-id 1.1.1.1` → `neighbor 10.0.0.2 remote-as 65002` → `network 10.1.1.0 mask 255.255.255.0`.

- **IBGP Points**: In the same AS, it is recommended to use Loopback to establish neighbors (`peer x connect-interface LoopBack0` / `neighbor x update-source LoopBack0`); `next-hop-self` (or full network interconnection/RR) is required; when EBGP learns routes and sends them to IBGP, the default **next hop remains unchanged**, resulting in the peer being unable to iterate and requiring next-hop-self.

> **Why does IBGP use Loopback to establish neighbors**: IBGP has a default TTL of 255 and can establish **indirect connections** to establish neighbors. If physical interface IP is used to establish neighbors, once the link is broken, the neighbor relationship will be broken - even if there are other paths between the devices. Use **Loopback** instead. As long as any path in the entire network can reach that Loopback, the neighbor will be stable.
  >
> **Why it is necessary to next-hop-self (the easiest pitfall to take the exam)**:
> - **Rule**: When BGP passes the route learned from **EBGP** to the **IBGP** neighbor, the **next hop remains unchanged** (still the interface address of the EBGP neighbor).
> - **Problem**: There may be no IGP route reachable to this next hop in the IBGP domain. The peer cannot calculate the route, so this BGP route cannot be entered into the IP routing table** (it is available in `display bgp routing-table`, but not in `display ip routing-table`).
> - **Solution**: Configure `peer x next-hop-local` (Huawei)/ `neighbor x next-hop-self` (Cisco) on the device that transmits the route to the IBGP neighbor, and **change the next hop to yourself**.
  >
> **Intuition**: Just like "I transferred Zhang San's business card to you, but you can't find the address on the business card at all" - `next-hop-self` It means "change it to my address, you find me, and I will forward it to Zhang San".

- **RR configuration**: `peer x reflect-client`, equipped with `reflector cluster-id`; anti-loop relying on Originator-ID + Cluster-ID.

- **Multi-hop EBGP**: `peer x ebgp-max-hop 2` (usually the default is 1/255? Huawei VRP EBGP default TTL 1, requires `ebgp-max-hop` for non-direct connection); Note that EBGP default TTL=1, non-direct connection requires `ebgp-multihop`.

> **Why EBGP default TTL=1**: EBGP neighbors must be directly connected by default - this is for **security reasons** to prevent someone from forging the remote address to establish a BGP neighbor (TTL=1 means that the outgoing interface of the message is reduced to 0, and the remote end cannot receive it at all).
  >
> **Price**: When neighbors are not directly connected (for example, the border routers of two ASs are separated by a firewall or intermediate device), the TTL must be explicitly released: `peer x ebgp-max-hop 2` (Huawei) / `neighbor x ebgp-multihop 2` (Cisco). **Note that the hop value must be ≥ the actual number of hops**.

- **Verification**: `display bgp peer`, `display bgp routing-table`, `display bgp routing-table peer x received-routes`; Cisco `show bgp summary`, `show ip bgp`.

- **Error-prone points**: `network` is not "declaring the interface network segment" but accurately publishing the routes in the routing table; it can be imported with `import-route` (a large number is not recommended).

> **Correction required**: This is the fundamental difference between the way of thinking of OSPF and BGP——
> - `network`** for **OSPF: Match **interfaces**, let these interfaces "participate in OSPF", establish neighbors, and generate LSAs.
> - **BGP's `network`**: Match **routing table entry** and publish "this route that already exists in my routing table"** to neighbors**. If it is not in the routing table, nothing will be sent.
  >
> **Common phenomenon**: `network 10.1.0.0 255.255.255.0` is configured but cannot be sent out - because there is only `10.1.0.0/16` in the routing table (inexact match), or there is no such route at all. **Solution**: Let IGP (OSPF) bring this network segment in first, or use `import-route` to introduce it.
  >
> **Why not recommend a large number of `import-route`**: The introduced route ** does not carry the Origin attribute (becomes Incomplete) **, and has a lower priority ** than the route originating from `network` during route selection (see Q30 Article 3), and it is easy to bring out routes that should not be leaked.

<a id="q27"></a>
### Q27. What information will be displayed in the BGP neighbor table (show neighbor)? What are the commonly used verification commands?
**Appearance**: Ai Bo on the Cloud Q8

**Answer in one sentence (say this first)**:
"There are three core things to look at in the neighbor table: whether the status is Established, whether the AS number is correct, and how many prefixes have been received. By using `display bgp routing-table` to look at the routes and attributes, you can determine whether it is 'the neighbor is not up' or 'it is up but there is no route'."

**Reference answer**:

- **`display bgp peer verbose` / `show ip bgp summary` information**: peer address, **AS number**, **Router-ID/Peer Identifier**, status **Established**, **Up/Down time**, Hold Time, **number of received/sent prefixes (Prefixes Received)**, message sending and receiving count, route refresh capability, last reset reason, BFD status, table version number, etc.

> **What each field tells you**:
> - **State = Established** → The neighbor is **established**. If not, check the specific status name (Idle/Active/OpenSent...) for Q25 troubleshooting.
> - **AS number** → Mismatch will be directly stuck in OpenSent (rejected by the peer Notification).
> - **Up/Down time** → repeatedly reset to zero just after establishment = **Neighbor flapping**, usually because the underlying link is unstable, the Hold Time is too short, or the peer is restarting.
> - **Prefixes Received = 0** → The neighbor is good, but **not a single route has been received**: the peer does not have `network`, is blocked by prefix-list/route-policy, or the peer does not have a route.
> - **Last reset reason** → Locate the most direct evidence of the cause of historical disconnection (error code received from Notification).
> - **Message sending and receiving count** → Only sent but not received = one-way problem; abnormally fast count growth = frequent refresh of routes.

- **Purpose**: Check whether the neighbor is Established, whether the AS is paired, whether it is flapping wildly (up/down time is short, reset count increases), whether it only receives but not sends/the prefix is ​​0.

- **Common commands**: `display bgp routing-table` (local BGP table, including * > status, NextHop, AS_PATH, MED, LocalPref, Community and other attributes), `display bgp routing-table 8.8.8.0`, `display bgp routing-table peer x received-routes` (requires `peer x enable`), `display bgp routing-table peer x advertised-routes`, `display bgp routing-table flap-info`.

> **Two symbols to recognize**:
> - **`*`** = This route is **valid** (the next hop is reachable and can be used).
> - **`>`** = This is the **best path** (will be put into the IP routing table).
> - Yes `*` No `>` → The route is valid but **not selected**, indicating that there are other routes that are better (follow the route selection principle of Q30).
> - **Neither `*` nor `>`** → The next hop is **unreachable** and the route cannot be entered into the IP routing table (typically IBGP is not configured with `next-hop-self`).
  >
> **Three "direction" commands solve all filtering problems**:
> - `received-routes` → **What did I actually receive** (verification inbound filtering)
> - `advertised-routes` → **What did I actually send** (verify outbound filtering)
> - `flap-info` → **Which route is flapping repeatedly** (locating link/attribute problems)

<a id="q28"></a>
### Q28. What is the difference between EBGP and IBGP? Why are route reflectors (RRs) and confederation needed?
**Appearance**: Nanjing Ruihai Q5｜Shanghai Nair Q4 (extended)

**Answer in one sentence (say this first)**:
"**EBGP** is between different ASs, the TTL default is 1, append this AS when sending, and change the next hop to yourself; **IBGP** is within the same AS, the TTL default is 255, no AS_PATH is appended, **the next hop remains unchanged**. IBGP relies on **split horizon** to prevent loops, which leads to the need for **full interconnection** (n stations need n(n-1)/2 sessions) - it will explode when the scale is large, so **RR (Route Reflector)** is introduced Or **Confederation** to replace Full Internet.”

**Reference answer**:

| Dimensions | EBGP | IBGP |
|---|---|---|
| neighbor AS | different AS | same AS |
| Default TTL | 1 (requires ebgp-multihop for indirect connection) | 255, indirect connection is possible (Loopback is commonly used) |
| AS_PATH | **Add this AS** when issuing (anti-loop) | Do not add |
| Next hop | The default is changed to the own interface address | The default ** remains unchanged ** (requires next-hop-self) |
| Local_Pref | Not added (can be transmitted to the opposite end) | Default 100 |
| Anti-loop | If AS_PATH contains this AS, discard it | **IBGP split horizon**: Routes learned from IBGP are not forwarded to other IBGP neighbors |

> **Why EBGP relies on AS_PATH to prevent loops, and IBGP relies on split horizon**:
>
> - **EBGP**: Each time the route passes through an AS, it appends its own AS number** to the AS_PATH header**. When I received it, I saw "My own AS number is in this list", which means that this route has been circled back → **discarded directly**. This is a natural, free anti-ring mechanism.
> - **IBGP**: **Do not append the AS number** within the same AS (otherwise, AS_PATH will always be the same number and cannot prevent loops), so the AS_PATH line of defense is invalid. There is only one alternative: **Routes learned from IBGP are not allowed to be passed to other IBGP neighbors** (split horizon).
>
> **The cost of split horizon**: Since "what you learn cannot be transferred", if A wants C to know a certain route, **A and C must directly establish neighbors**. n devices establish neighbors in pairs, and the number of sessions is **n(n-1)/2**: 10 devices have 45 entries, 100 devices have **4950 entries** - each device needs to maintain 99 neighbors and 99 updates, which is a **disaster**.
>
> **This is the whole reason for the existence of RR and alliances**: to allow routes to be delivered "**through**" without destroying split horizon.
>
> **Why the default next hop of IBGP remains unchanged**: EBGP changed the next hop because "it's across ASs, I have to tell you how to find me"; IBGP did not change because of the **historical design** - by default all IBGP routers run IGP and are reachable to each other. Keeping the original next hop can maintain the "optimal exit" information. **But in real topology, it is often not fully reachable**, so it must be done manually `next-hop-self` - ​​This is the gap between design assumptions and reality.

- **Why RR/full interconnection**: IBGP split horizon requires **full interconnection** within IBGP (n units require n(n-1)/2 sessions), and the scale cannot be expanded.

- **RR**: client ↔ RR, RR ↔ non-client; RR reflects the route learned from the client to other clients/non-clients; **Originator-ID** (originator Router-ID, anti-backhaul) + **Cluster-ID** (anti-loop) ensures no loops; large networks use multiple RR + client/non-client partitions.

> **RR’s reflection rules (three sentences, often followed in interviews)**:
> - learned from **EBGP** → forwarded to **all** IBGP neighbors (client + non-client).
> - Learned from **client** → forwarded to **other clients** + **all non-clients**.
> - Learned from **non-clients** → **Only transferred to clients**, not to other non-clients.
  >
> **Two anti-ring attributes** (this is the most common part of this question):
> - **Originator-ID** = Router-ID that originally sent this route. RR will add it when reflecting the route; **When it is received, it is found that the Originator-ID is its own → it means that it is wrapped around and discarded**. The first line of defense to solve "loops between multiple RRs".
> - **Cluster-ID** = ID of the RR cluster (shared when multiple RRs serve as backups for each other). Add the Cluster-ID to **Cluster-List** during reflection; **when received, find that the Cluster-List has its own Cluster-ID → discard**. This is the second line of defense.
  >
> **Intuition**: Split horizon is "no transfer allowed", RR is "**I will transfer it for you, but I sign on it**" - the signature (Originator-ID / Cluster-List) is just in case it comes back and you can recognize "I did this".

- **Confederation**: Divide an AS into multiple sub-ASs. The sub-ASs have EBGP features and IBGP is still used internally, reducing the scale of single-domain IBGP full interconnection; externally the AS still appears as one AS (AS_CONFED_SEQUENCE).

> **The idea of ​​​​the alliance**: Since IBGP full interconnection cannot support it, then **cut a large AS into several small AS**, so that the internal scale of each small AS becomes smaller and the pressure of full interconnection is reduced; **EBGP** is used between small ASs (naturally relying on AS_PATH to prevent loops, and does not require full interconnection).
  >
> **Why is it still an AS to the outside world**: The sub-AS number is placed in the **AS_CONFED_SEQUENCE** **optional non-transitive attribute**, and **is not included in the length of the external AS_PATH**. For devices outside the AS, what they see is still a complete AS. **This is the essential difference between an alliance and "really split into multiple ASs"**.
  >
> **How ​​to choose RR vs Alliance**: RR has simple configuration and good scalability, and is the mainstream solution**; Alliance can retain the original IBGP structure (no need to change topology roles), and is not restricted by the Cluster-ID/Originator-ID mechanism**, so it is suitable for smooth transformation of existing entire Internet networks.

- **Original interview performance**: I know IBGP/EBGP and RR to solve the full interconnection, but I can’t explain the ring prevention attributes (Originator-ID/Cluster-ID) and split horizon details.

> **Required correction**: When answering RR, don't stop at "it helps us forward routes"**. The interviewer's next sentence will almost certainly be "**How ​​can RR prevent loops**" - you must take the initiative to say **Originator-ID (prevent it from being passed back to yourself) + Cluster-ID/Cluster-List (prevent multiple RR loops)**.

<a id="q29"></a>
### Q29. There are more than 100 BGP routes and I only want to allow 10 of them. How to filter them?
**Appearance**: Ai Bo on the Cloud Q5

**Answer in one sentence (say this first)**:
"Use **prefix list (ip-prefix) + hang ** in the neighbor's inbound direction (import/in), only permit these 10 items, and the rest are implicitly denied; if you need to change the attributes at the same time, change to **route-policy / route-map**; if you want to filter by AS or label, use **as-path-filter / community**."

**Reference answer**:

- **Option 1: Prefix list + inbound filtering (recommended)**:
  ```
  ip ip-prefix ONLY10 index 10 permit 10.1.0.0 24
  ... (10 条)
  bgp 65001
   peer 10.0.0.2 ip-prefix ONLY10 import
  ```
Cisco: `ip prefix-list ONLY10 permit 10.1.0.0/24` → `neighbor 10.0.0.2 prefix-list ONLY10 in`; H3C uses `filter-policy ip-prefix ONLY10 import`.

> **What is line by line doing**:
> - `index 10` → **Matching sequence number**, matching in ascending order, ending with the first hit (so the order is very important).
> - `permit 10.1.0.0 24` → Allow the exact prefix **10.1.0.0/24**. Note that Huawei's `24` defaults to `greater-equal 24 less-equal 24`, which means **only matches /24**; if you write `24 greater-equal 24 less-equal 32`, it means **matches /24 and longer** (all subnets).
> - `peer 10.0.0.2 ip-prefix ONLY10 import` → Hang this list to the incoming direction of neighbor 10.0.0.2.

- **Direction**: Filter the messages sent by the peer in the **inbound/in direction (import/in)**, and only receive these 10 messages; if you control the local end to publish to the outside world, use the **export/out** direction to filter (only announce these 10 messages).

> **Wrong direction selection = Need to do the opposite**:
> - The requirement is "**Don't let me see those 90 items**" → Import/in.
> - The requirement is "**I just want to tell the peer these 10 items**" → Outbound (export/out).
> - **Both methods can achieve the effect of "only 10"**, but the impact areas are completely different: inbound filtering **only affects the local machine**; outbound filtering **affects what the peer receives**, and the peer may have other paths.

- **Option 2: route-map / route-policy exact match**: `route-policy PASS permit node 10 if-match ip-prefix ONLY10` + `peer x route-policy PASS import`; attributes (local-pref, community) can be changed at the same time.

> **When must route-policy** be used: When filtering alone is not enough, and **attributes must be changed easily** - such as "let these 10 routes pass and set local-pref 200 for them". prefix-list can only be released/rejected, and the attributes cannot be changed.

- **Option 3: AS_Path filtering (as-path-filter)/Community filtering**: suitable for filtering based on passed AS or marking.

> **Typical scenario of as-path-filter**: "I don't want any route with AS 65005 appearing in AS_PATH" - you don't need to know the specific prefix, just one regular expression. **More suitable for "Batch by Source AS" than prefix lists**.

- **Note**: `ip-prefix` will deny if it does not match by default (there is an implicit deny). Make sure the allow list is complete; it can be used with `route-policy` tail deny; use `display bgp routing-table peer x received-routes` to verify.

> **"Implicit deny" is the easiest point to overturn**: there is an invisible deny any** at the end of the prefix list**. If you think "Ignore what is not written", the actual result is that 90 items are also lost** - but this is exactly the effect of this question; on the other hand, if you only want to block a few items and let the rest, you must ** explicitly add an `permit 0.0.0.0 0 less-equal 32`** at the end (all are allowed), otherwise they will all be implicitly denied.
  >
> **Verification must be done**: use `display bgp routing-table peer x received-routes` after configuration to see how many messages are actually received**. If the numbers don't match up (0 items received / 100 items received), there is something wrong with the list or direction.

<a id="q30"></a>
### Q30. What are the BGP routing principles? AS100 receives one 8.8.8.0/24 from AS200 and AS300. Can an equal-cost route be formed? How to make it equivalent?
**Appearance**: Beijing Huasan Q6

**Answer in one sentence (say this first)**:
"Route selection is in a fixed order **Compare one by one, whoever wins first** will be used**: **PrefVal → Local_Pref → Local origin → AS_PATH shortest → Origin → MED → EBGP is better than IBGP → IGP cost to the next hop**. The two routes in this question come from different ASs, and **cannot be equivalent by default** - no matter how the previous attributes are the same, they will fall into the last Router-ID/peer address comparison, and one must be selected. To be equal, the first one must be selected** All 8 items are tied + load sharing is enabled (`maximum load-balancing` + `as-path multipath-relax`)**.

**Reference answer**:

- **Principles of routing selection (Huawei/General, comparison in order)**:
1. **Preferred-Value (PrefVal)** The larger one takes precedence (Huawei proprietary, only valid locally); Cisco corresponds to **Weight**.

> **Why it ranks first**: It is an attribute of "**This machine has the final say**", which is only valid on this device and will not be passed to anyone. It is placed in the first place so that a single device can unconditionally cover all other rules - when operation and maintenance wants to intervene in an emergency, there is no need to change the entire network policy.

2. **Local_Preference** The larger one takes precedence (propagation within AS).

> **Why it ranks second**: Local_Pref is the embodiment of **AS's internal unified will** - "Our entire AS believes that we should take this path." It can propagate within the AS, so if one device is modified, it will take effect in the entire AS. It is the main tool for egress routing (see Q31).

3. **Local origination** (network/aggregate/import-route) takes precedence over those learned from neighbors.

> **Why it ranks third**: The routes I publish myself are **more trustworthy** than those told to me by the peer. It's also logically sound - "I'm closer to the source".

4. **AS_PATH is shortest** first.

> **Why it ranks fourth**: The shorter the AS_PATH, the fewer ASs passed through**, which usually means the path is shorter and more controllable. This is the only criterion for "**cross-AS objective facts**", so it is placed after local preferences but before MED.
     >
> **Note**: Confederation's **AS_CONFED_SEQUENCE does not count toward the length**.

5. **Origin**: IGP (i) < EGP (e) < Incomplete (?).

> **Why this order**: `i` (IGP) means that this route is **announced with `network`**, the source is the most reliable; `e` (EGP) means learned from the old EGP protocol; `?` (Incomplete) means **redistributed by `import-route`, the source is unknown**. So "credibility: i > e > ?".
     >
> **Practical Corollary**: This is also one of the reasons why **it is not recommended to use a lot of `import-route`** - the introduced routes are all `?`, which will suffer at the Origin level.

6. **MED (Multi_Exit_Disc)** The smaller one takes precedence (only compared between similar routes from the same adjacent AS, you can use `always-compare-med` to force).

> **Why is it ranked so late and only compared between the same adjacent AS by default**: The design purpose of MED is to **let the peer AS tell me "which entrance is better to enter my place"** - it is a "**suggestion**", not a "command". Because it is a suggestion, the default is to only compare routes from the same neighbor AS (the MED values ​​of different ASs are not comparable: you say 100 is expensive, he says 10 is cheap, and the units are different).
     >
> **Why the smaller one takes precedence**: MED is called "multi-exit authentication". The essence is to **give the other end a password** "Which entrance should I take?". The smaller the value, the smaller the value means "you are more welcome to take this road."

7. **EBGP routing is better than IBGP routing**.

> **Why**: EBGP neighbors are **external and truly reachable**; the routes told to me by IBGP neighbors are actually "**second-hand information heard from outside by my colleagues**". Of course, first-hand information will be used first.
     >
> **A side effect**: If a route is learned from both EBGP and IBGP, EBGP will be given priority - this sometimes results in "**There is obviously a better path in the domain, but it goes astray** because EBGP is preferred", which needs to be corrected in advance by Local_Pref.

8. The one with the smaller **IGP cost (cost)** to the next hop takes precedence.

> **Why put it at the end**: The previous ones are tied, which means that the two paths are "equally good from the BGP perspective", which is better than **who is closer to the next hop within this AS**. This is the embodiment of **hot-potato (hot potato) routing** - throw the traffic out of the AS as quickly as possible.
     >
> **This is the point of this question**: To be equivalent, the IGP costs to the two next hops must be the same**.

9. The above are all the same: perform **load sharing** (such as turning on equal-cost routing); when no longer sharing, compare: **The one with the smallest Router-ID is preferred → the shortest Cluster-List → the smallest peer address** (Cisco also has the oldest route, etc.).

> **Why these last few are purely "referee rules"**: The first ones are all business attributes. If they are all tied, there is no way to compare. We can only use some "non-business related but unique" things to break the deadlock - the smallest Router-ID, the shortest Cluster-List, and the smallest peer address. **They do not express any routing intention, just to make the results certain**.
     >
> **Key Conclusion**: As long as you get to the "Router-ID/Peer Address" in Article 9, you will **certainly choose one**, and it is **impossible to be equivalent**. Therefore, to make the two items equivalent, the first 8 items must be equalized + load sharing must be explicitly enabled.

> **Memory Tips**: "**Local value, local preference, self-sent, AS short, origin, M E D, E better than I, next hop closest, last look at ID**"
> (PrefVal → Local_Pref → Local origin → AS_PATH → Origin → MED → EBGP>IBGP → IGP cost → Router-ID)
  >
> **Why should we follow this order (overall intuition)**: The underlying logic of this order is **"from near to far, from subjective to objective"**——
> **The higher the rule, the more local the scope of influence and the more human intention it reflects** (PrefVal only controls the local machine → Local_Pref manages the AS → ...);
> **The later the rule, the more objective and difficult it is for manual intervention** (AS_PATH is the topology fact → IGP overhead is the measurement fact → Router-ID is the device identification).
> Designers want "**human policies to take precedence over topological facts**" because policies are used to override default behavior.

- **Conclusion of this question**: The two rules are from AS200/AS300 respectively. **They cannot be equivalent by default**: Even if the previous attributes are the same, one will be selected according to the later rules (Router-ID/Peer address).

> **Why the default doesn't work**: Two routes come from **different neighbor AS**. By default **MED does not participate in the comparison** (the 6th one is only compared within the same adjacent AS), so it will go all the way to the 9th one, and one is hard-selected based on **Router-ID/peer address**. **This is not "cannot be equivalent", but "no one has enabled equivalence"**.

- **Methods for forming equivalence**:
1. Ensure that the **preorder attributes such as Local_Pref, AS_PATH length (both 1 hop), Origin, and MED of the two routes are consistent**;

> **Item-by-item alignment list**: PrefVal is the same (both are 0), Local_Pref is the same (both are 100), both are non-locally originated, **AS_PATH length is the same** (both are 1), Origin is the same (both are `i` or both are `?`).

2. The MEDs of different neighbor ASs are not compared by default and do not need to be changed;

> **But please note**: If there are multiple entries** for the same AS in the topology (for example, AS200 sends the same route from two routers), then their MED **will be compared** and must be consistent, otherwise the winner will be determined in Article 6.

3. Adjust the **IGP costs to the two next hops to be the same** (or configure to ignore IGP metric comparison);

> **This step is most likely to be missed**: If the two EBGP neighbors are not on the same device, or one uses the 1G port and the other uses the 100M port, **the IGP cost is different → the winner will be determined in Article 8**, no matter how well matched the previous ones are, it will be in vain. The solution is to **adjust OSPF cost** (`bandwidth-reference` or interface `ospf cost`) to make the two equal.

4. Enable equal-cost load sharing: Huawei `maximum load-balancing ebgp` (or `maximum load-balancing`), Cisco `maximum-paths` and add `bgp bestpath as-path multipath-relax` (allowing multipathing of different ASs), and align `bgp bestpath med missing-as-worst` and other details if necessary.

> **Both commands are indispensable**:
> - `maximum-paths` / `maximum load-balancing` → **Allow** to install multiple equal-cost routes into the IP routing table (only 1 is installed by default).
> - `bgp bestpath as-path multipath-relax` → **Relax the default restriction of "Must be the same neighbor AS"**. The two routes in this question come from two different ASs, **AS200 and AS300**. Without this addition, Cisco will not consider them to be equal-cost paths. **This is the key command in this question**.

5. If you need to receive both, make sure that the opposite end is not discarded by AS loop detection/filtering.

> **Confirm "both are present" first**: If one of them is not received at all (for example, it is blocked by prefix-list, or the AS number in AS_PATH is discarded by the anti-ring), talking about equality is just a castle in the air. First use `display bgp routing-table 8.8.8.0` to see how many candidates there are.

<a id="q31"></a>
### Q31. AS100 has two exits (AS200, AS300). How to control the traffic to go through the AS200 exit when accessing 8.8.8.0/24 from the intranet?
**Appearance**: Beijing H3C Q7

**Answer in one sentence (say this first)**:
"**Preferred Local_Pref**: On the AS100 border router, set `local-preference 200` and AS300 to 100 for the incoming route from AS200, so that the entire AS100** will prefer AS200. If you only want to take effect on a single device, use PrefVal/Weight; if you want the opposite end not to send traffic to me, prepend AS_PATH; if you want to ignore BGP and forcibly specify it, use PrefVal/Weight. PBR.”

**Reference answer** (methods inbound that affect local routing, by priority):

1. **Local_Pref (most commonly used)**: On the border router of AS100, set `local-preference 200` for the neighbor inbound route-policy from AS200, and set `100` (or a low value) for the incoming neighbor from AS300 → All routers in AS100 will prefer the AS200 route.

> **Why it is preferred**:
> - **The scope of action is exactly "the entire AS"** - whichever device in the intranet the traffic originates from, AS200 will be preferred.
> - **Can propagate across IBGP** (EBGP does not), so if a border router is configured, the entire AS will know it.
> - **Ranked 2nd in the routing order**, with only PrefVal in front, and has a very high priority.
   >
> **The key is "inbound"**: The policy should be hung in the direction in which AS200 routes are received** (`import` to AS200 neighbors), because **Local_Pref is set when the route enters AS100**, and is then taken away when propagated within the AS. There is no point in hanging on the exit.

2. **PrefVal/Weight**: only takes effect locally on the configured device (suitable for quick control of single-outlet routers and will not be transmitted along with the route).

> **The difference between **and Local_Pref is just one sentence**: **PrefVal/Weight does not propagate, Local_Pref does**.
> - Only **one border router** is responsible for outbound traffic → Using PrefVal/Weight is enough, with minimal changes and minimal impact.
> - **Multiple border routers** must prefer AS200 → Local_Pref must be used, otherwise only the one you configure will take effect.

3. **AS_PATH length control (affects the peer route selection/can also be used locally)**: prepend this AS multiple times for routes you do not want to select, or prepend the AS300 direction to make the AS_PATH longer; it is often used by the peer to control our incoming traffic.

> **Don’t confuse the two directions**:
> - **Control our outbound traffic** (which exit do I choose): Lengthen the AS_PATH of the route that **does not want to choose** (preend the route of AS300), and we will lose when comparing AS_PATH.
> - **Control the other party's incoming traffic** (which entrance the other party chooses to enter me): prepend on our **external announcement** route, so that the other party feels that "it is too round to enter from you", so they use another entrance.
   >
> **This is the only BGP method in this question that can affect "inbound traffic"**.

4. **MED**: Affects the ingress selection of the peer AS; AS100 cannot use MED to control its own route selection.

> **Why MED can't control itself**: MED is a suggestion sent to me by the other party to tell me "Which entrance is better to enter your side". If AS100 wants to control its own outgoing traffic, it must use Local_Pref/PrefVal/AS_PATH; MED is a suggestion given to me by others, not something I can write.
   >
> **One sentence comparison**: **Local_Pref = I have the final say (outbound within the domain); MED = The other party’s suggestions to me (the other party’s entrance)**.

5. **PBR (Policy Routing)**: Match source/destination + `apply ip-address next-hop` on the intranet interface to force the AS200 next hop; does not rely on BGP route selection, but lacks automatic switching in case of failure.

> **Positioning of PBR**: It is "**a forced means to bypass BGP**" - no matter what optimal path is calculated by BGP, the traffic arriving on the interface will first be matched by PBR and **forcibly specify the next hop**.
> - **Advantages**: The finest granularity, and can be scheduled separately by **source address/destination address/protocol** (for example, only the R&D network segment uses AS200).
> - **Disadvantages**: **It is not aware of BGP status**. If the AS200 egress is down, BGP will automatically switch to AS300, but **PBR is still pointing to the dead next hop**, and the traffic will go into a black hole. Therefore, PBR must be combined with BFD/track or manual linkage, and cannot be used naked.

6. **Community attribute Community + policy**: Neighbors are marked with community, and the local route-policy is set to local-pref according to community, which facilitates unification of policies.

> **The value of Community**: If AS100 has **many routes and many border routers**, writing the prefix list one by one will be tiring. Let **neighbors/upstreams set community labels as agreed** (for example, `65001:200` means "This is the high-priority route I gave you"). The local end only needs one rule of `if-match community` + `apply local-preference`. **New routes are automatically classified**, and the policy size does not increase with the number of routes.

- **Original interview performance**: The direction is correct, but the scope of Local_Pref/Weight is confused with the direction; remember **Local_Pref manages outbound routing (within the local domain), MED manages neighbor entrance, AS_PATH prepend tells the peer not to choose me, and PBR forcibly specifies**.

> **Must be corrected by memorizing (remember the four "what to care" sentences)**:
  >
> | Means | Which side of the traffic is controlled | Scope of action |
  > |---|---|---|
> | **Local_Pref** | **Which exit does this AS take to the outside** | Propagation within the entire AS |
> | **PrefVal / Weight** | **Which exit should this AS take to the outside** | **This machine only** |
> | **MED** | **Peer AS comes in** Which entrance do I use | Pass to the peer AS (comparison between similar routes) |
> | **AS_PATH prepend** | **The peer AS comes in** Don’t choose my path | Pass to the peer |
> | **PBR** | Forcibly specify the next hop (ignore BGP) | This interface only |
  >
> **Summary in one sentence**:** Use Local_Pref for "I choose the outlet", use prepend for "Don't choose me", use MED for "the other party's suggestion", and use PBR for "forced". **

<a id="g5"></a>

## Group 5: Switches, Layer 2 features and high availability

<a id="q32"></a>
### Q32. How to configure link aggregation? (Huawei Eth-Trunk / Cisco Port-Channel / H3C Bridge-Aggregation)
**Appearance**: Shanghai Nair Q6 | Nanjing Ruihai Q12 | H3C test Q7

**Reference answer**:

**One sentence answer (say this first)**: Link aggregation is to "bundle" several physical network cables into a large logical water pipe. For the upper layer, there is only one interface - bandwidth superposition, mutual backup, and the elimination of layer 2 loops. There are only three core things in the configuration: **Create an aggregation port → plug in the member ports → write the business configuration (Trunk/VLAN) on the aggregation port**.

**Intuition**: Why should the business configuration be written on the aggregation port? Because for STP, routing protocols, and VLANs, Eth-Trunk/Port-channel is the "interface", and the member ports are just its "hands and feet." If you configure Trunk individually on the member interface, the configuration will be overwritten or an error will be reported as soon as it is added to the aggregation group.

- **HUAWEI VRP**:
  ```
  interface Eth-Trunk 1
   mode lacp-static                                    # 静态 LACP：两端协商，但仍走 LACPDU
   trunkport GigabitEthernet 0/0/1 to 0/0/2            # 批量把成员口加入；也可分别在成员口下 eth-trunk 1
  interface Eth-Trunk 1
   port link-type trunk / access ...（业务配置在聚合口上）  # VLAN/Trunk 属性只在这一个口上配
  ```
- **Cisco**:
  ```
  interface range Gi0/1 - 2
   channel-group 1 mode active                         # active = 主动发 LACPDU（LACP）；on = 手工强制
  interface Port-channel 1
   switchport trunk allowed vlan ...                    # 聚合口上配 Trunk 放行列表
  ```
- **H3C**: `interface Bridge-Aggregation 1` → `link-aggregation mode dynamic`; member mouth `port link-aggregation group 1`.
- **Aggregation success conditions**:
- **Pattern matching on both ends**: LACP static/dynamic, or manual on both ends; LACP on one end and manual on the other → cannot be aggregated.
- **Member port attributes are consistent**: **rate, duplex, VLAN/Trunk configuration, and MTU** must be consistent. Inconsistent ports will be set to Unselected.
- **The two terminals are connected to the same device/same aggregation group**: If they are connected to two different devices by mistake, and M-LAG is not performed, it will inevitably fail to get up.
- **Function**: Bandwidth overlay, link redundancy, load sharing (based on source/destination MAC, IP, port hash), loop prevention and STP simplification.
- **Common reasons for failure to aggregate** (interviewers love to ask "What should I do if I can't get up"): Inconsistent rate/duplex, one end is Trunk and the other is Access, the port is blocked by STP, and the correct mode is not specified.

> 💡 **Troubleshooting Tips**: First `display eth-trunk` (Cisco `show etherchannel summary`) check whether the member port is Selected or Unselected - Unselected means "this port is judged to be unqualified", and then compare the speed/duplex/VLAN/mode.

<a id="q33"></a>
### Q33. What is LACP? How to interact (LACPDU fields)? What happens when the configurations at both ends are inconsistent?
**Occurrences**: H3C test side Q7, Q8 | H3C test side 2 Q6

**Reference answer**:

**One sentence answer (say this first)**: LACP is the "negotiator" of link aggregation - both ends periodically send **LACPDU** to each other to report their respective system IDs, port IDs and port statuses. Only when both parties agree that "this link can be used together" (the Synchronization bit is set) will the member ports enter **Selected** and forward traffic.

**Intuition**: Manual binding can be done without LACP, but the manual mode is "I don't care who the peer is, force forwarding" - if the wrong line is connected, there may be a single pass or even a loop. The value of LACP is to **check the password first and then release the traffic**.

- **LACP (IEEE 802.3ad / 802.1AX)**: Dynamic Link Aggregation Control Protocol, which uses **LACPDU** (slow 30s / fast 1s) to allow both ends to negotiate which member links can join the aggregation group.
> **Why there are two levels of fast and slow**: long timeout (30s) saves overhead but slows fault detection; short timeout (1s) fast fault detection but high CPU/bandwidth overhead. It is a common implementation strategy to use a short timeout during negotiation and switch to a long timeout after stabilization.
- **System priority/port priority**: System ID = LACP system priority + system MAC (the smaller one is the main one); Port priority + port number determines Selected/Unselected (it also depends on the rate/duplex consistency).
> **Why compare to MAC**: Because the priority is controllable in manual configuration and MAC is "born", there must be a comprehensive comparison item to ensure a unique result.
- **LACPDU key fields**:
- **Actor (local)**: System ID, Key, Port ID, Port Priority, **Port State**;
- **Partner**: Same as above (record what I see as the peer);
- **Port State bit**: LACP_Activity (active/passive), Timeout (short/long timeout), Aggregation (aggregable), **Synchronization (synchronization/available)**, Collecting (receiving), Distributing (sending), Expired, Defaulted.
- **Status**: Selected (selected for forwarding) / Unselected (standby); aggregation groups are distinguished by Key (same rate, same attribute).
> **Meaning of Key**: Only a batch of ports with the same speed and attributes can enter the same aggregation group. Different Keys are "different types of water pipes". If they are mixed together, load sharing cannot be done.
- **How ​​the inconsistency manifests**: When the parameters at both ends do not match, the Synchronization bit of the **Port State in the LACPDU of the opposite end/local end is not set** (or the Partner information is inconsistent, and the Port ID is not in Selected), the member port is Unselected, and the traffic is not forwarded; Selected/Unselected and the opposite end information can be seen through `display eth-trunk`, `display lacp statistics`/`show lacp neighbor`.
- **model**:
- **Active (actively sends LACPDU)** / **Passive (only responds after receiving)** - **Passive will not be established at both ends** (because no one is willing to speak first).
- **Manual mode** does not send LACPDU, does not check the peer, and is prone to single pass/loop.
- **Original interview performance**: The LACP field and Synchronization bit were not answered correctly. I only knew "Tie two links into one" and needed to fill in "Negotiation, Selected/Unselected, LACPDU".

> 📌 **Memory Tips**: **Active, Passive, passive at both ends can never be achieved; Synchronization is the master switch of "can it be forwarded"; Inconsistent → Unselected → Not forwarded. **

<a id="q34"></a>
### Q34. What are the differences between the three first-hop redundancy protocols VRRP, HSRP, and GLBP? How to configure?
**Appearance**: Shanghai Nair Q8

**Reference answer**:

**Answer in one sentence (say this first)**: All three are protocols that "give the host a gateway IP that will never change". **VRRP is a public standard** (can be used by Huawei/H3C/H3C/ZTE), **HSRP and GLBP are Cisco proprietary**; HSRP is only active and backup, and **GLBP is the only one that natively supports gateway load sharing**.

**Intuition**: The host only recognizes one default gateway, and it cannot get out if the gateway is down. The redundancy protocol method is to "create a virtual gateway (virtual IP + virtual MAC)", and the real devices take turns/play it at the same time - the host is completely unaware.

| Dimensions | VRRP | HSRP (Cisco) | GLBP (Cisco) |
|---|---|---|---|
| Roles | Master / Backup | Active / Standby | AVG (Gateway) + up to 4 AVFs |
| Standard | RFC 3768/5798 | Private | Private |
| Virtual MAC | `0000-5E00-01xx` (xx=VRID) | v1 `0000.0C07.ACxx`, v2 `0000.0C9F.Fxxx` | `0007.B400.xxyy` |
| Multicast/Port | `224.0.0.18` (v2) | `224.0.0.2`, UDP 1985 | `224.0.0.102`, UDP 3222 |
| Default priority | 100 (bigger Master; IP address owner 255) | 100 | 100 (adjustable, preemption is on by default) |
| Preemption | On by default (can be turned off) | Off by default (preempt required) | On by default |
| Load sharing | Default active and standby, multiple groups can be configured | Active and standby | **Support** (polling/weight/host related), multiple AVFs forwarded at the same time |
| Timer | Announcement 1s | Hello 3s, Hold 10s | Hello 3s |

- **Manufacturer background (bonus points for interview)**:
- **VRRP**: IETF standard, **multi-vendor interoperability**, supported by Huawei/H3C/ZTE/Juniper, the first choice for operators and domestic equipment networks.
- **HSRP**: Cisco private, first born (around 1994), still common in pure Cisco networks; the multicast address of v1/v2 is different from the virtual MAC.
- **GLBP**: Cisco proprietary, created to solve the problem of HSRP "standby machine is idle and wastes bandwidth" - AVG is responsible for responding to ARP, assigning different hosts to different AVFs, allowing multiple devices to forward at the same time.
- **Common ground**: virtual IP + virtual MAC, host gateway points to virtual IP; uplink failover is achieved through priority/tracking interface (track).
> **Why track is needed**: If you only focus on "the device itself is alive", if the uplink is broken but the device is not dead, the master will still dominate the gateway, and the traffic will be a black hole. track makes "upside break" equivalent to "I should give way".
- **Huawei VRRP example**: `interface Vlanif10` → `vrrp vrid 1 virtual-ip 192.168.10.254` → `vrrp vrid 1 priority 120` → `vrrp vrid 1 preempt-mode timer delay 20` → `vrrp vrid 1 track interface GigabitEthernet0/0/1 reduced 30`; Cisco: `vrrp 1 ip ... / hsrp 1 ip ... / glbp 1 ip ...`.
> **Line by line description**: `virtual-ip` defines the gateway address; `priority 120` allows the local machine to be the master (default 100); `preempt-mode timer delay 20` is the preemption delay - to prevent the device from seizing back the master immediately after restarting, causing traffic jitter; `track ... reduced 30` means that when the uplink port is down, the priority will be reduced by 30, thus giving way.
- **Error-prone points**: In the original interview, I only remembered the name and "GLBP can be forwarded at the same time", and I couldn't answer the configuration and role (Active/Standby, AVG/AVF) at all.

> ⚠️ **Supplement**: The priority of the "IP address owner" in VRRP (the virtual IP is the real IP of a device interface) is fixed at 255, and only it can use certain default behaviors; this is generally not used in actual projects, but the priority is explicitly configured.

<a id="q35"></a>
### Q35. What types of BPDU are there in STP? Do you understand TC messages (topology changes)?
**Appearance**: Beijing H3C Q5

**Reference answer**:

**Answer in one sentence (say this first)**: BPDU is divided into three categories - **Configuration BPDU** (the root bridge regularly "reports peace" and maintains the tree structure), **TCN BPDU** (downstream notifies "my side's topology has changed"), **RST/MST BPDU** (the unified format of RSTP/MSTP). TC (Topology Change) has only one function: **Let the switch clear the expired MAC table as soon as possible**, otherwise the traffic will be sent to the old port and packets will be lost.

**Intuition**: STP loop prevention relies on "election + blocking", but it does not know that the host has moved. As soon as the topology changes, the old MAC table entry points in the wrong direction - so someone must shout "Refreshed!", and TC has this voice.

- **BPDU Type**:
1. **Configuration BPDU (Configuration BPDU, 802.1D)**: The root bridge sends out (Hello Time) every 2s. The fields include Root ID, Root Path Cost, Bridge ID, Port ID, Message Age, Max Age (20s), Hello (2s), and Forward Delay (15s).
> **Why is it sent by the root bridge**: The logic of STP is that "the root bridge is the only authority". All switches transmit the configuration of the root bridge downwards, so after receiving it, the non-root bridge will update its own Root ID / Root Path Cost and then forward (relay).
2. **TCN BPDU (Topology Change Notification, 802.1D)**: sent to the upstream root bridge step by step when the non-root bridge port is up/down; after receiving it, the root bridge will confirm with the **TCA bit** (set in the configuration BPDU), and set the **TC flag** in the subsequent configuration BPDU for Max Age+Forward Delay, allowing all switches to temporarily change the MAC table aging time to Forward Delay (15s) for fast refresh.
> **Why it is necessary to "report to the root step by step"**: Because only the configuration BPDU sent by the root bridge is authoritative, the TC flag must be "stamped" by the root bridge and then flooded throughout the network. This is one of the reasons for the slow convergence of 802.1D.
3. **RST BPDU / MST BPDU (802.1w / 802.1s, version 3)**: unified type (MST BPDU), with Flags (Proposal/Agreement/Role/Learning/Forwarding) and **TC flag**; RSTP Downport role (Root/Designated/Alternate/Backup), status (Discarding/Learning/Forwarding), edge port, P/A rapid convergence.
- **TC of RSTP**: When a port enters Forwarding from Learning or detects a topology change, the TC flag is set to flood RST BPDU, and the switch that receives the TC immediately **rapidly ages (clears) the MAC table entries of the non-edge port** (faster than the 802.1D timer).
> **Why RSTP is faster**: There is no need to wait for the root bridge to forward the TC, any device can be flooded directly, and the MAC table is "cleared immediately" instead of "change the aging time to 15s".
- **Other anti-loop/protection**: BPDU protection (edge ​​port receives BPDU that is err-disable), root protection (Root Guard, anti-suboptimal root), loop protection, TCN protection; **Loop phenomenon**: broadcast storm, MAC drift, high CPU, service interruption.
- **Original interview performance**: I only remember "STP anti-ring", and I didn't answer the BPDU classification and TC at all, which is an obvious shortcoming.

> 📌 **Memory Tips**: **Configure BPDU to report safe, TCN to shout upwards, and TC to flush downwards. Receive TC → clear MAC table (non-edge port). **

<a id="q36"></a>
### Q36. What is switch stacking? What's the purpose? What are the risks?
**Appearance**: Nanjing Ruihai Ermian Q4

**Reference answer**:

**One sentence answer (say this first)**: Stacking is to "horizontally virtualize" multiple physical switches into **one logical device** - unified management IP, unified configuration, and unified forwarding table. This can not only expand the port capacity, but also allow cross-device link aggregation to be established, thereby replacing the blocking waste of STP with dual-active.

**Intuition**: The idea of ​​STP is "leave one path and block the rest" (safe but wasteful); the idea of ​​stacking is "since everyone is the same device, the two links are the two legs of the same link" - they can all be used and can back up each other.

- **Concept**: Virtualize multiple switches into one **logical device** through stacking lines/service ports (Huawei iStack/CSS, H3C IRF, Cisco StackWise/StackWise Virtual), and uniformly manage IP, unified configuration, and unified forwarding tables.
- **Purpose/Benefits**:
1. **Simplified management and operation and maintenance** (one logical device, configured once and fully effective);
2. **Port density expansion**, on-demand expansion (adding a member is plug-and-play);
3. **Cross-device link aggregation** (M-LAG/cross-frame Eth-Trunk) replaces STP to achieve full link utilization and dual-active;
4. **Device-level redundancy/high availability** (active and standby master control, stack member failover);
5. **Eliminate Layer 2 loops** (because there is no logical loop in the aggregate link).
- **RISK**:
- **Stack split (split brain)**: The stack line is broken, and both devices think they are the "master". Each device sends its own configuration, IP conflicts, and forwarding chaos → **MAD (Multiple Master Detection)** mechanism is required for isolation.
- **Upgrade/restart may interrupt the entire machine's business**, and the maintenance window is large;
- **Stacking line quality affects stability** (aging of cables/optical modules will cause frequent splits);
- **Cross-cabinet deployment is limited by cable distance** (stacking cables usually only support short distances in the same computer room).
- **the difference**:
- **Stacking**: horizontal virtualization, **the control plane is also integrated** (really becomes one device);
- **VRRP/HSRP**: Gateway redundancy protocol, the devices are still independent entities and only share one virtual gateway;
- **M-LAG**: cross-device aggregation, **independent control plane** (two devices or two devices, just link level collaboration).

> 📌 **Memory Tips**: **Stacking = unified control plane (the risk is split brain, rely on MAD); M-LAG = independent control plane (the risk is inconsistent configuration, rely on peer-link and consistency check). **

<a id="g6"></a>
## Group 6 Access Network and Application Protocol (DHCP/Authentication/Multicast/OLT)

<a id="q37"></a>
### Q37. How many messages does DHCP have? What is the complete interaction process?
**Appearance**: iSoftStone First Page Q8 | iSoftStone Second Side Q4 | H3C After-Sales Outsourcing Q3 | Beijing H3C First Side Q8

**Reference answer**:

**Answer in one sentence (say this first)**: Four core messages **DORA**——**Discover (find the server) → Offer (give the address) → Request (I choose this) → ACK (confirm that it is available)**, the port is UDP **67/68** (client 68 → server 67).

**Intuition**: DHCP is "automatic renting a house": first shout "Is there a house for rent" on the street (Discover), the landlord makes a quotation (Offer), you say "rent this house" (Request), and the landlord signs a contract (ACK). The whole process has only one design goal - to get a non-conflicting address in a chaotic environment where there is no IP and there may be multiple servers.

- **Four core messages (DORA)**:
1. **Discover**: The client broadcasts to find the server (source 0.0.0.0, destination 255.255.255.255, UDP **67/68**, client 68 → server 67).
> **Why broadcasting is necessary**: At this moment, the client **does not have an IP** (the source can only be 0.0.0.0). It does not know where the server is, and there is no route to go. It can only rely on Layer 2 broadcast to "shout"; at the same time, broadcast can call out **all** DHCP servers in the network segment at once.
2. **Offer**: The server selects an IP from the address pool and broadcasts/unicasts a reply (including IP, mask, gateway, DNS, and lease period).
> **Why Offer can be unicast**: The server can use the client MAC to construct a Layer 2 unicast frame with "destination IP = newly assigned address" (`yiaddr` known + client MAC known), without relying on the client's broadcast flag.
3. **Request**: The client broadcasts a formal request for the address (at the same time, it announces which server is selected and other servers release it).
> **Why does Request need to be confirmed again after Offer** (high-frequency interview questions): Because **Discover is a broadcast, there may be several DHCP servers in the network segment, each sending an Offer**. The client can only choose one, and must use **broadcast** to announce loudly "I chose the address provided by server A", so that other servers **immediately release** the reserved addresses, otherwise the pool will be exhausted by "occupying unused reservations". The **Server Identifier option** in Request does this.
4. **ACK**: The server confirms, and the client starts to use and do free ARP conflict detection.
> **Why is ARP required after ACK**: The DHCP server does not do conflict detection itself (the standard is not mandatory), so the client uses Gratuitous ARP to shout "Does this IP have an owner?", someone responds to explain the conflict → Send **Decline** to change the address.
- **Other messages**:
- **NAK** (rejection, if the address has expired, the client will resend Discover);
- **Release** (active release);
- **Decline** (address conflict detected reject);
- **Inform** (only get the configuration but not the address, if you already have an IP, you only want the gateway/DNS).
- **Status**: Init → Selecting → Requesting → Bound → Renewing (T1, 50% of the lease period) → Rebinding (T2, 87.5%) → Expired.
> **Design intuition for T1/T2**: At T1 (50%), **unicast** to renew the lease on the original server (it knows your lease best); if the server does not respond, at T2 (87.5%), **broadcast** to any server for help (because the original server may be down). Two-level backoff not only reduces broadcasts but also ensures safety.
- **Wireshark broadcast**: Discover/Request is broadcast (unicast is not possible without IP); Offer/ACK depends on the client flag (broadcast flag) and the network.
- **Original interview performance**: Say Discover as Hello and miss ACK; remember **the order and function of the four words D-O-R-A**.

> 📌 **Memory formula**: **D broadcast to find, O to give the address, R to broadcast to select, A to confirm; T1 unicast continues, T2 broadcast saves; Decline if conflict, NAK if failure. **

<a id="q38"></a>
### Q38. What is the difference between DHCP Relay and ordinary DHCP? How to troubleshoot if the terminal cannot obtain the address in the relay scenario?
**Appearance**: iSoftStone Q8｜Beijing H3C Q9

**Reference answer**:

**Answer in one sentence (say this first)**: DHCP messages are broadcasts, **routers do not forward broadcasts**, so when crossing network segments, a relay must be configured on the gateway (layer 3 interface): rewrite the client's broadcast **Discover into unicast** and send it to the server, and fill in the relay interface IP in the **giaddr** field to let the server know "which address pool it should get the address from."

**Intuition**: The relay is the "messenger". The client is still shouting the broadcast, and the relay device hears it and does a job for it: it changes the request to unicast and sends it to the server, and writes "I live in the network segment 192.168.10.1" (giaddr) on the envelope. The server allocates an address according to this address segment, and sends the reply to the relay, which then forwards it back to the client.

- **Ordinary DHCP limitations**: Discover is a broadcast, and **routers do not forward broadcasts**, so a server per network segment is required across network segments.
- **Relay principle**: The router/layer 3 switch interface is configured with `dhcp select relay` + `dhcp relay server-ip X` (Cisco: `ip helper-address X`); after receiving the broadcast, it changes the message ** to unicast** and sends it to the server, and fills in the relay interface IP** in the **giaddr field; the server determines the network segment where the client is located based on this, selects the corresponding address pool, sends the packet back to giaddr, and then relays it back to the client. Carrying **Option 82** identifies the client access location (VLAN/port).
- **Difference**: After relaying, Discover changes from "broadcast" to "unicast", and the server response reaches the relay first; the packet has more giaddr/Option82 information; the server must have the corresponding network segment address pool and return route.
- **Troubleshooting if the address cannot be obtained (segment packet capture + segment-by-segment verification)**:
> **General outline of troubleshooting**: **If the packet is broken at which hop, the problem lies at that hop**. Follow the five-step sequence of "Client → Access Switch → Trunk → Server → Backhaul", don't jump and guess.

1. **Client side**: Capture packets to see if the client sends Discover (whether the network card/link/VLAN is connected, and whether the terminal DHCP service is enabled);
> The most common pitfall: **static IP** is installed on the terminal or the third-party DHCP client service is not started, and Discover is not sent at all.
2. **Access switch**: Whether the VLAN division/Trunk is allowed, whether the port is up, whether **DHCP Snooping** is enabled (the wrong configuration of the trusted port will lose Offer/ACK), whether the port security/DAI is restricted;
> Typical fault: Snooping only sets the **uplink port to untrusted and mismatches the **trusted port, causing the server return packet to be discarded - the phenomenon is "the client sent Discover but could not receive Offer".
3. **Relay/gateway device**: `display dhcp server statistics` / `display dhcp relay`, relay configuration (server-ip, source interface), whether the route to the DHCP server is reachable, whether the ACL/firewall allows UDP 67/68, and whether the VRRP gateway matches the address pool;
> Hidden pits: **The relay interface IP and the address pool network segment are inconsistent** → After receiving Discover, the server finds that giaddr does not belong to any pool and does not return it directly; and **There is no return route from the server to giaddr** → Offer cannot be sent.
4. **Server side**: Whether there is room in the address pool, whether the address segment/mask/gateway is mismatched, packet capture to see if Discover is received and Offer issued;
5. **Return**: Whether the server can return packets to giaddr (routing/session); after confirmation, compare step by step "at which hop the captured packet was broken."
- **Extensions**: DHCP conflicts/leases, DHCP relay Option 82 controls security.

> 📌 **One sentence positioning method**: **No Discover → client/access layer problem; Yes Discover but no Offer → Relay or server problem; Yes Offer but no ACK → Server address pool/lease conflict problem. **

<a id="q39"></a>
### Q39. How to configure the authentication method to log in to the switch/router (RADIUS/AAA/SSH)? What is 3A?
**Appearance**: Shanghai Nair Q7 | iSoftStone Q7

**Reference answer**:

**Answer in one sentence (say this first)**: **3A = Authentication (who are you) + Authorization (what can you do) + Accounting (what have you done)**. For implementation, use **RADIUS** (UDP 1812 authentication / 1813 accounting) or **TACACS+** (TCP 49, whole packet encryption, 3A detachable), and use **SSH** (TCP 22) instead of plaintext Telnet for the login channel.

**Intuition**: 3A is the three things of "access control + permission card + surveillance video". RADIUS is like a "password-only access control" (password is encrypted, the rest is clear text), TACACS+ is like a "safe where the entire session is encrypted" (command-level authorization is stronger, so it's more commonly used for device management).

- **3A**:
- **Authentication** - Verify account password;
- **Authorization** - what can be done/command level (for example, only level 3);
- **Accounting** - Record operations for auditing and accountability.
- Common protocols **RADIUS** (UDP 1812 authentication/1813 accounting, only encrypted password), **TACACS+** (TCP 49, whole packet encryption, detachable 3A); local users are locally authenticated.
- **Huawei VRP key configuration**:
  ```
  aaa
   local-user admin privilege level 15 password irreversible-cipher <pwd>   # 权限 15 = 最高；irreversible-cipher 不可逆加密存储
   local-user admin service-type ssh http terminal                          # 限定该账号可用于哪些接入方式
   radius-server template R1                                                # 定义 RADIUS 服务器模板
    radius-server shared-key cipher <key>                                   # 与服务器约定的共享密钥（加密显示）
    radius-server authentication 10.0.0.100 1812                            # 认证服务器地址 + UDP 1812
   authentication-scheme SCH                                                # 认证方案：先 RADIUS，失败回落本地
    authentication-mode radius local                                        # ★ 关键：RADIUS 挂了还能用本地账号登录
  stelnet server enable / ssh server enable                                 # 开启 SSH 服务端
  user-interface vty 0 4                                                    # 远程登录线路
   authentication-mode aaa                                                   # 走 AAA 认证（不是 password 简单密码）
   protocol inbound ssh                                                      # 只允许 SSH，禁止 Telnet
   user privilege level 15                                                   # 登录后默认权限级别
  ```
The RADIUS template also needs to specify authentication-scheme on the VTY/domain under `radius-server R1` in AAA view `domain xxx`.
> **Why write `radius local` instead of just writing `radius`**: If only RADIUS is configured, once the RADIUS server is unreachable, **no one can log in to the device** - this is a classic accident of locking the device out. Local backup is standard in production environments.
- **Cisco Key Configuration**: `aaa new-model` → `radius-server host 10.0.0.100 key ...` → `aaa authentication login default group radius local` → `aaa authorization exec default group radius local` → `line vty 0 4` → `login authentication default`, `transport input ssh`; `enable secret`, `username admin secret ...`.
- **SSH principle**: The client connects via TCP 22 first, the server sends a public key, and both parties negotiate a session key (DH) encrypted channel. After the client verifies the identity of the server, it uses the password/public key for user authentication; replacing Telnet plain text. The switch needs to generate an RSA key pair and enable it as an SSH server.
> **Why SSH must first establish an encrypted channel and then authenticate**: This way the password will not be captured by network sniffing. Compare Telnet - the username and password are all in clear text, and you can get administrator rights by capturing the packet.
- **Security Hardening**: VTY restricts source address ACL, SSH only allows v2, disables Telnet, password complexity and aging, minimized permissions, Console login authentication, aaa accounting records.
- **Original interview performance**: I can only speak "RADIUS remote authentication + SSH" and cannot write any commands; it is recommended to memorize a minimum available configuration framework.

> 📌 **It’s enough to memorize this skeleton**: **Create an account → Create a RADIUS template → Create an authentication scheme (radius local) → Open SSH → VTY binding aaa + ssh**.

<a id="q40"></a>
### Q40. Do you understand PoE? Have you ever been exposed to access authentication (802.1X)?
**Appearance**: iSoftStone Q7

**Reference answer**:

**Answer in one sentence (say this first)**: **PoE** uses a network cable to transmit data and power at the same time (the switch **PSE** supplies power to the AP/camera/IP phone **PD**); **802.1X** is a port-based access authentication - **The port only releases EAPoL** before passing the authentication, and the access is authorized after passing the authentication (can be used with dynamic VLAN/ACL).

- **PoE (Power over Ethernet)**: Power is supplied while transmitting data through an Ethernet network cable, and **PSE** (power supply equipment: switch) supplies power to **PD** (powered equipment: IP phone, AP, camera, access control).
> **Intuition**: One network cable handles "electricity + network". There is no need to pull power cords when deploying APs and cameras. It is especially suitable for places without sockets such as ceilings/weak current wells.
- **standard**:
- IEEE **802.3af** (PoE, PSE 15.4W/PD 12.95W);
- **802.3at** (PoE+, PSE 30W / PD 25.5W);
- **802.3bt** (PoE++ 60/90W, Type3/4);
- Non-standard (passive PoE) no handshake detection.
> **Why PD power is always lower than PSE**: Cables have losses, and the standard takes this part of the loss into account and leaves a margin.
- **Process**: Detect legitimate PD → Classification (power level) → Power supply → Monitor overload/disconnection/short circuit; interface command line `poe enable` (may be enabled by default), `poe max-power`, `poe priority`.
> **Why it is necessary to "detect first and then supply power"**: Standard PoE will first detect the characteristic resistance of the PD with low voltage, **confirm that it is a legal powered device before starting to power on**, otherwise the ordinary network card/PC network port may be burned. Non-standard passive PoE does not have this handshake, so it is risky.
- **802.1X**: Port-based access control, role Supplicant (client) / Authenticator (switch) / Authentication Server (RADIUS); EAP messages are encapsulated in EAPoL; the port only releases EAP/EAPoL traffic before the authentication is passed, and the port is authorized after passing the authentication; cooperates with dynamic VLAN/ACL. There are also MAC authentication and Portal authentication.
> **How ​​to choose between three types of authentication**: **802.1X** requires the client to install the authentication program (most secure, office network); **MAC authentication** uses MAC as an account (the easiest but easy to forge, suitable for printers/dumb terminals); **Portal** pops up a web page to enter an account (most common on guest networks).
- No actual experience → Tell the truth during the interview, "I have learned the concepts in the course, but have never done them" and add the above points.

> 💡 **Interview Technique**: "PoE I understand is that PSE supplies power to PD. It is tested first and then classified. The standard has three levels af/at/bt; 802.1X I have only done experimental environment, the role is Supplicant/Authenticator/RADIUS, and the front port without authentication can only pass EAPoL." - Make it clear "to what extent you know", it is better than hard coding.

<a id="q41"></a>
### Q41. What is the role of IGMP? What versions are there? How is the work process?
**Appearance**: iSoftStone Q10

**Reference answer**:

**Answer in one sentence (say this first)**: **IGMP manages the multicast membership relationship between the host and the local router** - letting the router know "who in this network segment wants to receive which group". It is **IP protocol number 2**, multicast address `224.0.0.1` (all hosts), `224.0.0.2` (all routers). **It is not responsible for pulling traffic across network segments, that is PIM's business. **

**Intuition**: The difficulty with multicast is that "the router doesn't know whether it should forward to this network segment". IGMP is the mechanism for hosts to register by raising their hands: I want to watch CCTV1 (239.1.1.1), so I raise my hand (Report); the router counts the number of people who raise their hands and decides whether to pull down the stream. This section of the network was cut without anyone raising a hand.

- **IGMP (Internet Group Management Protocol)**: **The multicast member management protocol between **the host and the local router, allowing the router to know which hosts in this network segment have joined a certain multicast group; **IP protocol number 2**, multicast address `224.0.0.1` (all hosts), `224.0.0.2` (all routers). Encapsulated in IP unicast/multicast.
- **Version**:
- **IGMPv1**: The host actively sends Report, and the router sends Query (60s). There is report suppression; there is no leaving message, and it relies on timeout (180s silence).
> **Report suppression**: 100 hosts in the network segment have all joined the same group, and only one host needs to reply to the report - so other hosts will "hear other people's reports and not send them again" to prevent report storms.
- **IGMPv2**: Added **Leave Group** message; supports **specific group query** (last member query); 70s query, group timeout 260s.
> **Why v2 needs to add Leave**: v1 can only wait 180s for timeout. Members will continue to send traffic after leaving the router, occupying bandwidth in vain. The v2 host takes the initiative to say "I don't want to read it", and the router immediately sends a "specific group query" to confirm that no one wants it and then prunes it.
- **IGMPv3**: supports **source filtering** (INCLUDE/EXCLUDE mode), the packet carries a source address list, and cooperates with SSM (source specific multicast).
> **Why source filtering is needed**: I only want "group G from source S" and do not want the same group traffic from other sources - SSM relies on this to implement "on-demand designated source".
- **Message**: Membership Query (General Query / Group-Specific / Group-and-Source-Specific), Membership Report (v1/v2), Leave Group (v2), v3 Report (including mode and source list).
- **Layer 2 Support**: **IGMP Snooping** monitors Report/Query to establish a "Multicast MAC/Group + Port" Layer 2 forwarding table, forwarding multicast only to member ports; optional Proxy; multicast is flooded in the VLAN when it is not enabled.
> **Why Snooping is needed**: The switch cannot understand IP multicast, and can only press multicast MAC by default **Full port flooding in VLAN** - HD video streaming will fill up the entire access switch. Snooping allows the switch to "eavesdrop on IGMP" and only send messages to ports that actually have members.
- **Verification**: `display igmp group`, `display igmp interface`, capture the packet and see Report/Query.

> 📌 **Memory Tips**: **IGMP controls "who will receive it" (host ↔ router); v1 relies on timeout, v2 adds Leave, and v3 selects the source; Snooping controls Layer 2 flooding. **

<a id="q42"></a>
### Q42. How to build a topology and simulate a multicast experiment? What is the difference between PIM-DM and PIM-SM?
**Appearance**: iSoftStone Q9 | Huaxun Q2 (application scenario)

**Reference answer**:

**Answer in one sentence (let’s talk about this first)**: The experiment uses 5 routers strung into a chain/ring, each with a host attached to it. The router enables multicast routing globally + PIM on the interface, and the hosts are added to the group using VLC/iperf. **PIM-DM is "flooding first and then pruning" (push model, no RP); PIM-SM is "pull only when there are people who need it" (pull model, relying on RP to build a shared tree)**.

- **Topology**: EVE-NG has 5 routers in series/ring, each connected to a host (VPC or Linux VM as multicast source/receiver); multicast routing is enabled on all routers `multicast routing-enable` / `ip multicast-routing`, and PIM is enabled on the interface.
- **PIM-DM (dense mode)**: **Push model**, assuming that all network segments have receivers → first **flood** multicast → send at the fork without members **Prune** → **Graft** recovery when necessary; and **Assert** election assertion winner; suitable for densely populated and small networks.
> **Intuition**: Like "splash water on the whole place, and then turn off the water pipes where no one is around". Therefore, when the network is large and there are few members, flooding at the beginning will be very harmful.
- **PIM-SM (Sparse Mode)**: **Pull Model**, requires core **RP (Rendezvous Point)**. The receiver joins → Last-Hop Router sends Join to RP to establish a shared tree **RPT (*,G)**; the first hop router at the source registers the multicast to RP (Register); the traffic is delivered along the RP; then LHR can switch to **source tree SPT (S,G)** (SPT switching). RP discovery: static configuration, BSR/Auto-RP; Last-Hop needs to know the multicast source/RP address (IGMPv3/SSM, RP addressing).
> **Intuition**: RP is like an "express transit station". Both the source and the receiver only know the transfer station, and first establish a connection (shared tree) through the transfer station; after the connection goes smoothly, the receiver finds that "I am closer to the source directly" and switches to the direct line (SPT).
- **Difference**: DM flood-pruning, no RP, simple but expensive; SM has RP, join on demand, suitable for large networks/sparse members (Internet mainstream), requires anti-loop/SPT switching.
- **Verification**: `display pim neighbor`, `display pim routing-table`, `display igmp group`; capture packets to see PIM Hello/Join/Prune (224.0.0.13, IP protocol number 103) and multicast messages.

> 📌 **Comparative sentence**: **DM=splash first and then shut down (without RP, small network); SM=only pull when someone wants it (with RP, big network). RP is SM's "Person Search Center." **

<a id="q43"></a>
### Q43. Starting from the host requesting a multicast program, how do IGMP, PIM and multicast forwarding entries cooperate to deliver traffic?
**Appearance**: iSoftStone Q12

**Reference answer**:

**Answer in one sentence (say this first)**: Three sentences of division of labor - **IGMP manages "who will receive it" (host ↔ last hop router), PIM manages "where to pull it from" (router ↔ router), forwarding table (*,G)/(S,G) manages "where to forward it"**, and the whole process relies on **RPF** to prevent loops.

**How ​​to speak without confusion**: Think of it as a "seven-step relay". Each step only answers two questions - **Who sent what message? Which device did it generate which entry? **

1. **Host joining**: The host uses IGMP to send **Membership Report** (join group G); the access router (DR/Last-Hop) records the members and forms a **(*,G)** multicast routing table entry (interface list: downstream member port).
> **Who's doing it**: Host → Last hop router. Table entry meaning: "Someone wants this group, downstream port = the interface where the member is located."
2. **Build a shared tree to the RP**: If the DR has a route to the RP, it sends **PIM Join(*,G)** to the RP hop by hop, and generates **(*,G)** entries along the way (the upstream port points to the RP, and the downstream port points to the receiver).
> **Who's doing it**: Last hop router → RP, hop-by-hop relay. Table entry meaning: "The upstream of this flow is RP, and the downstream is the member port just now."
3. **Source registration**: The multicast source continues to send packets. The first-hop router (source DR) encapsulates the multicast packet in a **PIM Register** unicast message and sends it to the RP; the RP decapsulates and forwards it, and at the same time sends **Join (S, G)** to the source to establish the SPT from the source to the RP.
> **Why the source needs to "register"**: Because the RP does not know where the source is in advance (no one registers by default in sparse mode), the first hop of the source can only actively unicast report "I am sending the flow of group G". Register is a multicast packet encapsulated in unicast.
4. **RP delivery**: Traffic is delivered along the shared tree of the RP to the receiver; the RP can send **Register-Stop** to stop registration (when the shared tree is connected).
> **Meaning of Register-Stop**: The source tree has been built and the RP can receive flows from the normal multicast path. There is no need to continue to follow the expensive path of "encapsulated unicast".
5. **SPT switching**: After receiving the traffic from RP, DR can directly send **Join (S,G)** to the source to establish **source tree SPT**. After completion, send Prune to cut off the dependence on RP on (*,G).
> **Why switch**: The shared tree may go far (the RP is not on the shortest path). Switching to SPT can save bandwidth and reduce latency.
6. **RPF Check**: Multicast forwarding must pass **RPF (Reverse Path Forwarding)** Verification: Whether the arrival interface is the route outbound interface to the multicast source (S,G) or RP (*,G), otherwise the loop prevention is discarded.
> **Intuition**: Unicast relies on TTL to prevent loops, while multicast TTL is often set very large so it cannot prevent loops. The rule of RPF is "Only accept packets coming from the "correct direction to the source"", and discard packets coming from other ports directly - this is the fundamental mechanism of multicast loop prevention.
7. **Multicast distribution completed**: Routers along the way copy and forward to member ports based on the **(S,G)/(*,G)** table entries; when leaving, the host sends IGMP Leave. If the last member query fails to respond, it will be pruned.
- **Memory**: **IGMP manages "who will receive it", PIM manages "where to pull it from", the forwarding table (*,G) points to RP, (S,G) points to the source**, RPF prevents loops.

> 📌 **Table entry formula**: **(*,G) = The asterisk represents "I don't know who the source is yet", the upstream points to RP; (S,G) = The source is clear, the upstream points to the source. **

<a id="q44"></a>
### Q44. How to simulate a host to join the multicast and send multicast traffic during multicast testing? Why doesn't ping work?
**Appearance**: iSoftStone Q11

**Reference answer**:

**Answer in one sentence (say this first)**: **ping cannot detect multicast**, because ping sends ICMP Echo, **ICMP does not have the semantics of "joining a multicast group"** - the host network card will not send an IGMP Report, the router will not generate (*,G) entries, and the traffic will not be pulled down at all. The correct approach is: **The receiving end uses tools to join the group (sends IGMP Report) + the source end uses tools to continuously send UDP multicast streams**, and both sides must be simulated.

- **Reasons for not being able to ping**: Ping is ICMP Echo (unicast/point-to-point response model), **ICMP does not have multicast member joining semantics**, the host network card will not send IGMP Report, and the router will not have (*,G) table entries; some operating systems/routers do not respond to ICMP for multicast addresses, and routers may not forward/drop them; therefore, pinging multicast can neither trigger group addition nor verify multicast forwarding.
> **A word for the interviewer**: "Ping verifies unicast connectivity; multicast verifies whether the control plane (IGMP/PIM) has a table** + **data plane (whether the traffic flows down the tree)**. Ping does not cover these two things."
- **Correct approach**:
1. **Real machine/VM is used as the receiving end**: Run the program to send IGMP Report (such as VLC to open `udp://@239.x.x.x`, `iperf -u -B 239.x.x.x -c ...` to join from the receiving end, or use multicast tools such as `socat`); capture the packet and confirm to send the Report.
> **Key point**: Success is not determined by "receiving the stream". You must first **capture the packet to confirm that the IGMP Report has actually been sent**, otherwise you will not be able to tell whether it is "not added to the group" or "the stream has not arrived" when it fails.
2. **Multicast source**: The sender uses tools to continuously send UDP streams to the group address (`iperf -u -c 239.x.x.x -t 60 -b 10M`, VLC stream push, traffic tester);
3. **Tester/Stress Test**: Spirent/Renesas tester simulates IGMP host join + multicast streaming;
4. **Router side simulation**: Configure `igmp static-group` (static join)/PIM static RP as a temporary replacement;
> **The purpose of static-group**: When there is no real host, let the router "pretend to have members" to verify whether the downstream forwarding path is correct - but it **cannot replace the test of the IGMP protocol itself**, this should be stated proactively.
5. **Verification**: `display igmp group` has members, `display pim routing-table` has (*,G)/(S,G), the receiving end collects traffic, and the intermediate device captures packets; boundary: switch station/leave/source switch/rejoin.
- **Interview Transcript**: "Multicast testing must simultaneously simulate **members' IGMP joining** and **source-side multicast streaming**, and define the number of streams/packet loss/delay at the receiving end and whether the table entries are correct. Ping only tests connectivity and does not trigger the multicast control plane."

> 📌 **Test case list (if you can tell it, it’s a bonus)**: ① Normal group addition and traffic collection; ② Whether to prune after Leave (`display pim routing-table` should disappear/downstream port is deleted); ③ Multicast source switching (whether SPT switching takes effect); ④ Repeatedly joining the same group; ⑤ RP failure/switchover; ⑥ Packet loss and RPF packet loss statistics under heavy traffic.

<a id="q45"></a>
### Q45. What is OLT / ONU / PON? How much do you know about access equipment?
**Appearance**: iSoftStone second side Q9｜Amazon first side Q2｜H3C test second side Q4, Q5｜Beijing H3C first side Q1

**Reference answer**:

**Answer in one sentence (say this first)**: **OLT** is the central office equipment in the operator's computer room (uplink backbone network, downlink PON port), **ONU/ONT** is the "optical cat" in the user's home, and the two are connected by **PON (Passive Optical Network)** - there are only optical fibers and optical splitters in the middle, and **does not require any active power supply equipment**.

**Intuition**: The "passive" nature of PON is the key to its cheapness and reliability - there are only glass fibers and optical splitters between the computer room and the user, and there is no intermediate equipment that requires power supply and operation and maintenance. One trunk optical fiber is distributed to 32/64/128 households through the optical splitter.

- **OLT (Optical Line Terminal, optical line terminal)**: **central office access equipment** (Huawei **MA5800/EA5800** series, etc.) on the operator's computer room side, uplink IP/MPLS backbone network (GE/10GE/100GE), downlink PON port to connect to multiple ONUs through optical splitter; main functions: aggregate and upload user data, business activation (authentication, speed limit, VLAN) mapping, multicast, QoS), management ONT.
- **ONU/ONT (Optical Network Unit/Terminal)**: User-side equipment, also commonly known as "**Optical Mode**" (ONT is the terminal form of ONU); responsible for photoelectric conversion and connecting home Internet/IPTV/telephone services.
> **Why mention "optical cat"**: When the interviewer hears this analogy, he immediately confirms that you understand it - but he must add "ONT is a terminal form of ONU" to show that you know that the two are not completely equivalent.
- **PON (Passive Optical Network)**: ODN is a passive optical distribution network (single-mode fiber + optical splitter, 1:32/1:64/1:128 splitting).
- **GPON**: downlink 2.5G/uplink 1.25G, GEM encapsulation, T-CONT/DBA dynamic bandwidth allocation;
- **EPON**: Uplink and downlink 1.25G symmetrical, Ethernet frame encapsulation;
- **XG-PON (10G/2.5G)**, **XGS-PON (10G symmetric)**, **50G PON** are evolutions.
> **Why downlink is fast but uplink is slow**: Home broadband is "more downloads and less uploads", and asymmetric design saves costs; XGS-PON is made symmetrical for enterprise dedicated lines/5G backhaul.
- **Key concepts**: PON port, uplink port, optical splitter, ONT configuration template (line/service/traffic profile), **DBA (dynamic bandwidth allocation)**, T-CONT, GEM Port, service virtual port (service-port), VLAN mapping, authentication (SN/MAC whitelist), multicast VLAN/IGMP.
> **How ​​to connect these concepts**: ONT passes the authentication (SN whitelist) → delivers **line profile** (PON port attributes) → delivers **service profile** (service and VLAN) → configure **service-port** to bind "a certain port of ONT + GEM Port + VLAN" into a service channel → **T-CONT** specifies the uplink bandwidth type, and **DBA** dynamically allocates time slots to it.
- **Job Connection**: Outsource OLT automated testing at Dongwan Huawei (Python debugging and testing framework to issue configurations, verify return values, and flow); during the interview, explain that "**The pit is OLT (MA5800), ONU is optical modem, and PON is GPON access**" and expand to feature testing.

> 💡 **If you are asked "What OLT tests have you done?"**: Start from the line of "service provisioning (ONT registration + service-port + VLAN mapping) → bandwidth limit/DBA verification → multicast (IPTV multicast VLAN + IGMP) → abnormal scenarios (ONT disconnection, authentication failure, inaccurate speed limit)", which not only has a sense of process but also can fall into specific check points.

<a id="g7"></a>

## Group 7 Network Security and Policy Control

<a id="q46"></a>
### Q46. What types of ACL are there? What is the number range? Which one should be used to limit only the source IP?
**Appearance**: Nanjing Ruihai 2nd Q6 | iSoftStone 1st Q17

**Answer in one sentence (say this first)**: ACL is a list of "who can pass and who cannot pass". Huawei is divided into basic (2000–2999, only source IP), advanced (3000–3999, see all five-tuples), Layer 2 (4000–4999, see MAC), user-defined (5000–5999), user ACL (6000–6999); Cisco standard ACL is 1–99, 1300–1999, extended ACL is 100–199, 2000–2699. **Use basic ACL/standard ACL to restrict source IP only. **

**Reference answer**:

**Establish intuition first**: ACL (Access Control List) itself **does not forward or intercept anything**, it is just a "condition list". The real work is to hook it up to the interface, NAT, and route filtering. Only after hooking it up, the device will compare the packets one by one against the list. If you understand it as two steps: "sieve" and "install the sieve on the water pipe", you will not call ACL a "firewall".

- **Huawei VRP (commonly used)**:

| Type | Number Range | Matching Conditions |
  |---|---|---|
| Basic ACL | **2000–2999** | Source IP address only (and anti-mask) |
| Advanced ACL | **3000–3999** | Source/destination IP, protocol number (TCP/UDP/ICMP), source/destination port, TCP flag, DSCP, etc. |
| Layer 2 ACL | 4000–4999 | Source/destination MAC, Ethertype, 802.1p |
| User ACL | 6000–6999 | Combined user groups |
| User-defined ACL | 5000–5999 | Custom rules |

- **Cisco IOS**: Standard ACL **1–99, 1300–1999** (only source IP, placed close to the destination); Extended ACL **100–199, 2000–2699** (source and destination IP/protocol/port, placed close to the source).

> **Why should standard ACLs be placed close to the destination and extended ACLs be placed close to the source? ** The standard ACL only recognizes the source IP. If it is blocked at the source end, normal traffic from the source to other network segments will also be accidentally killed. Therefore, it should be placed on the device "closest to the destination" and only block this part accurately. The extended ACL conditions are detailed enough and placed close to the source end to **discard useless traffic as early as possible and save link bandwidth**.

- **Restrict source IP only** → Huawei basic ACL (from 2000)/Cisco standard ACL.

- **Matching Rules** (This is the easiest to fall into):
- The end of Huawei ACL defaults to **permit any** (permit if no match is found); the end of Cisco ACL implies **deny any**. The same ACL behaves completely opposite on two devices - a must-read when migrating configurations.
- Huawei `rule 5 permit source 10.0.0.0 0.0.0.255`, **small sequence numbers are matched first** (default step size 5), and can also be sorted by `auto`; so if you want to "release exceptions first, and then reject large segments", you must write the exceptions on the small sequence numbers.
- 0 in the anti-mask (wildcard) means must match, 255 is ignored. Notation: **Inverse mask = Mask inversion**, `255.255.255.0` corresponds to `0.0.0.255`.
- **Sequential matching, stop once hit**: Exit after hitting the first one, and no longer look at the following rules; therefore, the writing method of "permit part + deny the rest", if the order is wrong, it means all is allowed or all rejected.

- **Application location**: interface inbound direction (inbound, close to the source, saving bandwidth) or outbound direction (outbound); can also be used for NAT, route filtering, PBR, snmp/ssh access control. `display acl 3000` View the hit count (`rule ... counting`).

> **Intuition**: Inbound direction (inbound) = packets are filtered as soon as they enter the interface; outbound direction (outbound) = after the route is checked, they are filtered again when they want to go out of the interface. **Block inbound traffic early to save bandwidth; for outbound traffic, you have to wait until the route is checked to know which port to take, which is suitable for "a certain outbound interface only allows certain traffic". ** When troubleshooting, first confirm the direction - the effect of hanging in and hanging out of the same ACL is completely different.

- **Memory Tips**: Huawei "2 Basic, 3 Advanced, 4 Layer 2, 5 Custom, 6 User"; Cisco "Standard 1–99/1300–1999, Extended 100–199/2000–2699".

<a id="q47"></a>
### Q47. What are the differences between ACL and route-map (route-policy) and their respective application scenarios?
**Appearance**: iSoftStone Q17

**Answer in one sentence (let’s talk about this first)**: ACL is **"matching condition"** - only answers "Is this package/route the type I am looking for"; route-map / route-policy is **"match + action"** - match first, and then decide what attributes to change and whether to release it. One is a sieve, and the other is a sieve plus a sorting robot arm behind it.

**Reference answer**:

- **ACL**: purely **matching tool/condition list** (permit/deny source and destination addresses, protocols, ports), commonly used for interface traffic filtering (traffic-filter/access-group), NAT, login restrictions, routing filtering (`distribute-list`), QoS classification (traffic classifier).

> **Intuition**: ACL only makes a "yes/no" determination, and does not know "what to do after the determination". So it can be referenced by others - interface filtering references it, NAT references it, route-map references it, QoS classifiers reference it.

- **route-map / route-policy**: **match + action** (if-match ACL/ip-prefix/community, `set` Local_Pref, MED, next-hop, community, metric, preference), used to **change attributes when redistributing routes, routing policy filtering, BGP inbound and outbound policies**; each node has permit/deny, and the default is deny at the end.

> **Why is deny by default at the end? ** The routing policy is "whitelist": routes that are not permitted by any node will not be allowed. Therefore, missing a permit is equivalent to the disappearance of routes in the entire network. This is the most frequent failure at the redistribution site. When troubleshooting, first look at the hit count of `display route-policy` to confirm whether the route was eaten up by denying in the end.

- **Coordination method**: ACL is used as the `match` condition of route-map; prefix-list matching can also be used directly. ACL matches data plane packets; route-policy is mainly used in **control plane routing** (import/export/redistribution) or PBR.

> **Note this confusing point**: ACL is a "universal condition" that can be used by both the data plane (interface filtering) and the control plane (referenced by `if-match` of route-policy). The difference is not in the ACL itself, but in who references it.

- **Typical Scenario**:
- **ACL** - restricts external network access to internal network ports, restricts SSH sources, NAT address translation matching, and interface inbound filtering;
- **route-policy**——OSPF ​​redistribution only introduces certain network segments and sets cost/type, BGP settings Local_Pref by community, and filtered routes.

- **Dimension of judgment (you can end the interview with this sentence)**: "ACL only does matching, route-policy does matching + changing attributes; ACL mainly manages data packets, and route-policy mainly manages routing."

<a id="q48"></a>
### Q48. What are the differences between static routing, policy routing (PBR), and routing policy (Route-Policy)? Priorities and applicable scenarios?
**Appearance**: iSoftStone Q18 | H3C after-sales outsourcing Q7 | Beijing H3C Q7

**One sentence answer (let’s talk about this first)**: The names of the three all have "routing", but the objects they manage are fundamentally different** - static routing and routing policies manage the routes in the routing table (control plane), while PBR manages the actual data packets that pass through (forwarding plane). So to judge, just ask two questions: **Is it in charge of routing or traffic? Does it affect "which route to choose" or "which port the packet goes out from"? **

**Reference answer**:

- **Static routing**: Manually configured by the administrator `ip route-static 目的 掩码 下一跳`, which is part of the **routing table** and forwarded according to the longest match of the **destination address; suitable for small networks, default routes, stubs, and backup floating static routes (with preference).

> **Intuition**: Static routing is "I drew a fixed route on the map, and I will take this route to point A". It only recognizes the **destination** - the same destination network segment. No matter who sends it or what protocol is used, they all go the same way.

- **Policy-Based Routing (PBR)**: Route selection based on **source address/destination address/protocol/port/packet length/VLAN, etc. **policy, action `apply next-hop / apply output-interface`, directly specify the forwarding exit, **priority to the routing table** (effective under interface `ip policy-based-route`). Scenario: Dual exits are diverted according to the source network segment, different operators are used according to the business, and the entire network traffic is scheduled and escaped. Belongs to the **forwarding (data) plane**.

> **Intuition**: PBR is a "VIP channel" - it does not look at the destination, only looks at "who you are (source address)/what you do (protocol port)", and specifies the exit according to identity. The routing table says "go to point A and go through the east gate", but PBR says "but packages from the finance department always go through the west gate".

- **Routing policy (route filtering/Route-Policy/Route-Map)**: **does not forward packets directly** and is used for routing protocols to filter and change attributes** (set metric/cost/local-pref/community, add or filter prefixes) when redistributing/introducing/publishing/receiving; it belongs to the **control plane**.

> **Intuition**: The routing policy is the "editing department's review rules" - it does not transport any newspaper (it does not forward messages), it only determines which route can be logged out and what title (attribute) should be changed when logged out. So it affects **what the map in other devices looks like**.

- **Three-dimensional comparison table (be sure to remember this)**:

| Dimension | Static routing | Policy routing PBR | Routing policy Route-Policy |
  |---|---|---|---|
| Where the plane is located | Control plane (written into the routing table) | **Forwarding (data) plane** | **Control plane** |
| Managed objects | Routing entries | **Data packets** | **Routing entries** (announcement/reception/redistribution) |
| Matching basis | Destination address (longest match) | Source/destination address, protocol, port, message length, VLAN, etc. | Prefix, ACL, community, tag, etc. |
| Action | Select next hop outgoing interface | `apply next-hop / output-interface` | permit/deny + `set` metric / cost / local-pref / community |
| Whether to forward packets directly | Yes (table forwarding) | Yes (mandatory designated exit) | **No** (only change routing) |
| Effective location | Global routing table | Under interface `ip policy-based-route` | Routing protocol view (import/export/redistribution) |
| Typical scenarios | Default route, stub, floating backup | Dual exports split according to source network segment, escape | Redistribution filtering, BGP change Local_Pref |

- **Priority**:
- **When forwarding data, PBR > routing table (both static and dynamic are obeyed)**. The reason is very straightforward: PBR is executed "before looking up the table" on the interface. Once the policy is hit, the egress is directly designated without looking up the routing table at all. The on-site performance is that "after PBR is configured, the original routing does not take effect no matter how much changes are made" - suspect PBR first.
- **Static and dynamic routing tables are compared based on Preference/Administrative distance + metric value** (Huawei static default 60, OSPF 10/150, etc.; Cisco static 1, OSPF 110, EBGP 20, IBGP 200). The rule is: **Compare the management distance (Preference) first, and the one with the smaller value wins; if they have the same agreement, compare the metric value (metric), and the one with the smaller value wins**.

- **One sentence**: "PBR forwards data according to policies. Routing policies govern how routes are selected/sent. Static routing is the basis for destination-based forwarding."

- **Question and Prejudgment**: Interviewers often ask "Which one has higher priority, PBR or routing policy?" - Standard answer: **The two are not on the same plane, and there is no priority relationship**. PBR manages packets and routing policies manage routes. There is "PBR priority" only between PBR and the routing table.

- **Memory Tip**: **"PBR manages traffic, routing policy manages routing, static routing is a dead record in the routing table"**; Forwarding order: **PBR → Routing Table (longest match)**.

<a id="q49"></a>
### Q49. How much do you know about network security? How well do you master firewalls?
**Appearance**: Nanjing Ruihai Q8 | Nanjing Ruihai Q13 | Shenzhen CA Q5

**Answer in one sentence (say this first)**: The core of the firewall is "**security domain + quintuple policy + stateful detection session table**": first divide the interface into several zones: Trust / Untrust / DMZ / Local, and then use quintuple to write "which zone goes to which zone, what service, release or deny", default rejection, explicit release; the first package builds a session table, and subsequent packets are quickly forwarded according to the table. I specialize in routing and switching, and my security is weak, but I can explain the system clearly.

**Reference answer**:

- **Firewall Basics**:
- **Security zone**: Trust internal network / Untrust external network / DMZ external service zone / Local device itself.
- **Security Policy**: Based on five-tuple (source/destination IP, source/destination port, protocol) + user/time/application (NGFW); denied by default, explicitly allowed.
- **Session table** (status detection, table creation in the first package, subsequent forwarding based on the table).
- **NAT** (source NAT Internet access, destination NAT publishing server, two-way NAT).

> **Why is status detection fast and safe? ** If you only do packet filtering, the return packets must also be matched on a packet-by-packet basis - which is slow and easy for someone to forge traffic that "looks like a return packet". The method of status detection is: **The first packet will pass the policy honestly. If it passes, a session (including five-tuple + direction) will be recorded; subsequent packets will be directly released as long as they hit the session table** without checking the policy. This is both fast and ensures that "requests that are not sent from me will not be returned."

- **High availability and reliability**: dual-machine hot backup (VRRP/HRP active and backup), uplink and downlink dual links, ByPass.

> **ByPass** is designed for "the firewall fails without bringing down the business": when the equipment fails or is powered off, the business traffic passes directly through the physical channel without being detected. The price is a complete loss of protection during this period - a sentence in the interview can reflect the "usability vs security" trade-off you have thought about.

- **Attack and Defense Side**:
- **IDS** (detection, bypass) vs **IPS** (blocking, inline).
- WAF (Web application protection); anti-virus/anti-botnet/anti-DDoS/vulnerability scanning; Internet behavior management/access control (802.1X/NAC); bastion host (operation and maintenance audit); log audit (level guarantee requires log retention ≥6 months).

> **IDS / IPS can be distinguished in one sentence**: **IDS bypass mirroring, only alarms but no blocking** - zero risk in deployment but can only be watched; **IPS string on the link, can directly drop packets** - strong protection, but misconfiguration will interrupt the business, and an observation period must be run before going online.

- **Common Security Practices**:
- Network partitioning (business/management/server/DMZ/office isolation, VLAN + ACL minimum permissions);
- Management plane security (SSH, AAA, ACL restricted sources);
- Close redundant ports/services, patch and baseline verification, minimize account permissions, log audit, and backup;
- Class 2.0 Level 3 (identity authentication, access control, security audit, intrusion prevention, data backup).

- **Interview Technique**: Admit that "mainly focus on routing and switching (CCIE direction), security is a weak point" but give the above structured understanding and propose plans that have been done/learned.

> **Why is this answer more stable? ** When the interviewer asks "how much do you know", he is essentially testing whether you can exaggerate. If you insist on saying "proficient", you will be questioned to the point; if you directly say "no", you will be recorded as a blank. **"Weak + but I can explain it clearly in a systematic way + I have a plan to make up for it"** is the answer that is least likely to overturn.

- **Financial/electricity and other industry projects**: It will also involve the "Safety Protection Regulations for Power Monitoring Systems", "Security Partition, Network Dedicated, Horizontal Isolation, Vertical Authentication", grade guarantee evaluation, etc.

<a id="q50"></a>
### Q50. Computer room network planning: What equipment should be purchased and how to connect it? What equipment should be purchased for security?
**Appearance**: Shenzhen CA side Q2–Q4

**Answer in one sentence (say this first)**: Make a hierarchical list according to "Exit → Border Security → Core → Aggregation → Access → Server Area → Operation and Maintenance Management", and do dual machines/dual links at each layer to remove single points; on the security side, "the serial ones (firewall, IPS, WAF) are responsible for blocking, and the bypass ones (IDS, auditing, logs) are responsible for discovery", and add the bastion machine management operation and maintenance entrance.

**Reference answer**:

- **Equipment Purchase List** (by level):
1. **Exit/WAN**: Exit router (dual machine), dedicated line/multiple operator links, VPN gateway;
2. **Border Security**: Firewall (dual-machine HA), IPS/IDS, WAF (external Web), anti-DDoS/traffic cleaning, Internet behavior management, terminal access, bastion host, log audit, database audit;
3. **Core and Aggregation**: 2 core switches (stack/virtualization/VSU), aggregation switch, access switch, PoE switch (AP/phone/camera);
4. **Wireless**: AC + AP (when necessary); **Flow control/load balancing**: link load/server load balancing;
5. **Server area**: servers, storage (SAN/NAS), virtualized servers, backup equipment; **computer room supporting equipment**: cabinets, PDU, UPS, precision air conditioners, dynamic environment monitoring, fire protection, integrated wiring (fiber optic/copper cable), patch panels;
6. **Operation and maintenance management**: NMS network management, monitoring and dialing test, springboard machine/bastion machine, configuration backup, clock NTP.

> **Answering Tips**: Don't read the device name in one breath, answer in **"by number of levels"** - the interviewer is listening to whether you have a "layered brain". After reading, add "I will remove single points on each layer", which is more valuable than memorizing five more device names.

- **Connection method (typical three-tier architecture)**:
`Internet/专线 → 出口路由器 → 防火墙（HA）→ 核心交换机（双机堆叠/VRRP）→ 汇聚/接入 → 终端`; The server area/DMZ is connected to an independent firewall security zone next to the core; core and aggregation dual uplinks, cross-device Eth-Trunk/VRRP; independent management VLAN, monitoring/operation and maintenance out-of-band.

> **Why does Out-of-Band need to be independent? ** When the business network is down, you still need to be able to log into the device. Therefore, the management VLAN is independent, and the operation and maintenance is out-of-band (independent management of switches/independent links) to ensure that "the fire can be put out even if the business is down." This sentence to mention during the interview shows that you have stepped into the pitfall of "business failure and management failure".

- **Security device access method**:
- **Inline (online blocking)**: Firewall / IPS / WAF (inline or reverse proxy in front of web);
- **Bypass mirroring (only viewing)**: IDS/Audit/Log;
- **Bypass operation and maintenance area**: bastion machine.

> **Why do we need to separate series connection and bypass? ** The serial device is "part of the business path". If it goes down, it will disconnect from the network, so HA / ByPass must be implemented; the bypass device only consumes mirrored traffic. If it goes down, it will not affect the business, but it cannot be blocked. Therefore, "the serial connection should be blocked and the bypass should be checked" is a clear purchasing logic.

- **Design principles**: High availability (no single point: dual machines, dual links, dual power supplies), partition isolation (VLAN + ACL + security domain), scalability, standardization, consistent redundancy and backhaul routing, address planning/VLAN planning reservation.

- **Original interview performance**: Only answered "routers, switches, servers, firewalls", without distinguishing between core/aggregation/access, and did not mention DMZ/dual machine/security zone/bastion host/audit.

> **Required memorization and correction**: Fix the answer into a four-stage formula of "six-layer list + a connection chain + serial connection/bypass judgment + no single point principle". It can be started in 20 seconds and the development is organized in a layered manner.

<a id="q51"></a>
### Q51. When a customer gives you a server, how do you do a security check (security check/reinforcement) for him?
**Appearance**: Ai Bo on the Cloud Q6

**Answer in one sentence (say this first)**: Follow the six steps of "**Touch assets → Check baseline → Scan for vulnerabilities → Check for backdoors → Reinforcement → Retest**". Use Nessus/OpenVAS/NSFOCUS RSAS to scan for vulnerabilities and chkrootkit/rkhunter to check for backdoors. Finally, you must submit the **reinforcement plan + retest report**, not just the scan report.

**Reference answer**:

1. **Asset and baseline check**: System version/kernel/patch; account and password policy (redundant accounts, empty passwords, root remote), sudo permissions, SSH configuration (disable root direct login, disable password only keys, change ports), close unnecessary services and ports, firewall policy (iptables/firewalld), SELinux, logs and auditing (rsyslog/auditd), scheduled tasks, and file permissions.

> **Intuition**: Baseline verification is "checking the boxes one by one according to the physical examination form" - without relying on any advanced tools, a new server can solve half of the problems for you `cat /etc/passwd`, `ss -lntp`, `systemctl list-unit-files`, `crontab -l`.

2. **Vulnerability Scanning**: Use **Nessus / OpenVAS / NSFOCUS RSAS** to scan for system vulnerabilities, weak passwords, and configuration defects; use AWVS/AppScan for web applications to check for SQL injection/XSS/violation of privileges; output scan reports and classify them (high risk/medium risk/low risk).

3. **Trojan/backdoor/abnormal troubleshooting**: `ps`/`top` Look at abnormal processes, `ss`/`netstat` Look at abnormal external connections, `crontab`/`/etc/rc.local`, startup items, `last`/`/var/log/secure`/`history`, rootkit detection (chkrootkit/rkhunter), file integrity verification (md5sum/AIDE, `rpm -Va`).

> **Intuition for troubleshooting sequence**: **First look at "who is connecting to the outside" (`ss -tnp` / `netstat`)**, then look back at "how it is started" (crontab / rc.local / startup items), and finally look at "what files it changed" (AIDE / `rpm -Va`). This chain is "phenomenon → entrance → trace", and it will leak if you look for it in reverse.

4. **Reinforcement and rectification**: patch upgrade, weak password rectification, minimum permissions, service minimization, firewall policy configuration, log outgoing audit, important file backup; output **reinforcement plan + retest**.

5. **Tools/Process**: Asset sorting → Baseline verification → Missing scan → Penetration/manual verification → Risk assessment report → Reinforcement → Secondary verification; meet customer compliance (classification guarantee evaluation) requirements.

> **Points for extra points in interviews**: Take the initiative to say "**The scan report does not mean that the rectification is completed, I will issue a reinforcement list and do a secondary verification**". Because what customers really want is "the problem is solved", not "the problem is listed" - this step best reflects the delivery awareness.

<a id="g8"></a>
## Group 8 Data Center, Cloud, Virtualization and WAN Architecture

<a id="q52"></a>
### Q52. Tell us about the Spine-Leaf (leaf spine) network architecture?
**Appearance**: Nanjing Ruihai Ermian Q1

**Answer in one sentence (say this first)**: Spine-Leaf is a two-layer Clos network: each Leaf (leaf, access) is interconnected with **all** Spine (spine, core), and the Leaf is not connected; the entire process uses three-layer routing + ECMP, any two servers have a fixed "Leaf→Spine→Leaf" three hops, no STP is required, and the bandwidth can be linearly expanded by adding equipment horizontally.

**Reference answer**:

- **Structure**: Two-layer Clos network - **Spine (spine, core switching layer)** and **Leaf (leaf, access/server layer)**; each Leaf is interconnected with **all** Spine, **Leaf are not interconnected**; the server/firewall is connected to the Leaf downstream port.

- **Forwarding**: All use Layer 3 routing (eBGP/OSPF neighbors are established between Leaf-Spine), data packets are routed hop by hop; **ECMP** equal cost multipath is used to distribute traffic hash to multiple Spine paths, linear expansion of bandwidth, **convergence ratio design (1:1 non-blocking)**.

- **Why no loop**: It is physically fully connected but does not form a Layer 2 loop (Layer 3 point-to-point interconnection), and does not require STP to block any ports.

> **Intuition**: Leafs are not directly connected, so there is no physical possibility of "two Layer 2 paths forming a loop"; each Leaf-Spine link is an independent Layer 3 point-to-point network segment, and the routing protocol itself guarantees no loops. **There are no loops, so no STP is needed, and no ports are blocked - all links are full. **

- **Underlay / Overlay**: Underlay = physical IP network (Leaf-Spine layer 3), Overlay = **VXLAN/EVPN** (tenant layer 2/layer 3 virtualization), Leaf also serves as VTEP; architecturally, **Spine is only responsible for high-speed forwarding, and Leaf carries terminals/gateways/VTEP**.

- **Advantages**: "Leaf→Spine→Leaf" three-stage fixed hop count between any two servers, predictable low latency; bandwidth can be expanded horizontally (adding Spine or adding Leaf); natural support for virtual machine/container migration; clear fault domain.

> **Why is "fault domain clarity" important? ** If one Spine is down, it will only affect the flows passing through it; because of ECMP, the traffic will be hashed to other Spine, ** it will be an insensitive switch to the business **. In traditional architecture, if there is a problem with the core/aggregation unit, the entire VLAN may be affected.

- **Design points**: The number of spines and port density determine the scale, convergence ratio calculation, routing loop prevention/clear address planning, BGP route reflection/AS number design, and firewall/exit Border Leaf.

> **How ​​to calculate the convergence ratio (Oversubscription)? ** Convergence ratio = sum of all leaf downlink bandwidths ÷ sum of all leaf uplink bandwidths. Achieving 1:1 means non-blocking (each server can run full uplinks at the same time), but the cost is that Spine has many ports and high costs; a common 2:1~4:1 is a cost-effective trade-off. **Being able to write this formula during the interview is much better than memorizing the three words "non-blocking". **

- **Original interview performance**: I know that leaf spines are not connected and have no loops, but ECMP/Underlay/Overlay is not expanded.

<a id="q53"></a>
### Q53. Is Spine-Leaf more suitable for east-west or north-south traffic? How is it different from the traditional three-tier architecture?
**Appearance**: Nanjing Ruihai Ermian Q2, Q3

**Answer in one sentence (say this first)**: **East-West** - traffic between servers within the data center (virtual machine migration, storage copy synchronization, microservice calls, big data, AI training). Traditional Layer 3 relying on STP to prevent loops will block half of the links, the number of hops is not fixed, and migration across Layer 2 domains is restricted by VLAN 4096; Spine-Leaf uses Layer 3 routing + ECMP to replace STP, which uses all links, has a fixed hop count of three segments, and naturally supports VXLAN across Layer 3 and Layer 2.

**Reference answer**:

- **Suitable for east-west traffic**: Internal server-server in the data center (virtual machine migration, distributed storage copy synchronization, microservice invocation, big data cluster, AI training/inference east-west), characterized by large traffic, burst, traffic pair four-wheel drive, matrix type (any-to-any). **North-south** is for users/external access to and from the data center. Spine-Leaf can still carry it through the border firewall/load balancing/egress, but its core advantage is the east-west direction.

> ⚠️ Supplement: The original text "traffic to four-wheel drive" is suspected to be a clerical error. The common expression is "traffic to the east and west / any-to-any matrix type" - that is, any two points can communicate, and there is no fixed center.

> **Why does the data center have to change like this? ** Because ** the traffic model has changed **. In the early years, the data center was mainly a "user access server" (north-south direction), with traffic concentrated on a few exits, and problems were solved layer by layer; now it is a "server access server" (east-west direction) - one data is written to three copies, one request is split into more than a dozen microservice calls, and one AI training synchronizes gradients among dozens of cards. **This traffic does not pass through the exit, but purely circulates inside the computer room**. The traditional three-layer convergence of bandwidth to the upper layers is equivalent to placing the widest path in the least crowded place; Spine-Leaf makes the uplinks of each Leaf an equal-cost multi-path, which just matches the east-west characteristics of "any-to-any, burst, and large volume".

- **Traditional three-tier (Access-Access/Convergence-Core) architecture**:
- Three-layer switches are layered, and the aggregation/core layer uses STP spanning tree to prevent loops → **Half of the links are blocked**, and the bandwidth utilization is low;
- There are bottlenecks in the layer-by-layer aggregation of cross-device traffic, and the number of hops is large and not fixed;
- Virtual machine migration is subject to VLAN/Layer 2 domain restrictions (VLAN 4096 upper limit), and migration across Layer 3 requires large Layer 2 technology.

- **Comparison**:

| Dimensions | Traditional three-layer | Spine-Leaf |
  |---|---|---|
| Anti-loop | STP/RSTP/MSTP blocked port | Layer 3 routing + ECMP all link utilization |
| Traffic model | Mainly north-south (core) - access | East-west any-to-any |
| Bandwidth expansion | Uplink layer-by-layer convergence | Horizontal plus Spine linear expansion |
| Latency | Undetermined number of hops, convergence bottleneck | Fixed three segments, predictable |
| Virtualization support | VLAN restrictions, dependencies on VXLAN | Native Underlay/Overlay (VXLAN/EVPN) |

- **Reminder**: Traditional Layer 3 is not "cannot do without STP", but relies on STP to achieve loop-free; Spine-Leaf uses routing to replace STP.

> **Remember the essential difference in one sentence**: Traditional Layer 3 is to trade "sacrifice half the link" for loop-free**; Spine-Leaf is to trade "Layer 3 routing + equal-cost multipath" for full link availability**. The former saves costs, and the latter saves delay and bandwidth.

<a id="q54"></a>
### Q54. How much do you know about virtualization? What is the difference between Type 1 virtualization and Type 2 virtualization? Have you ever deployed?
**Appearance**: Nanjing Ruihai Side 1 Q11 | Nanjing Ruihai Side 2 Q7

**Answer in one sentence (let’s talk about this first)**: Type 1 (bare metal) is a hypervisor that runs directly on the hardware - ESXi, KVM, Xen, Hyper-V. It has good performance and is used in data centers; Type 2 (host type) is to install the operating system first and then install the virtualization software - VMware Workstation and VirtualBox on it. It is simple to install, suitable for personal testing, and has high losses. I have only installed Workstation on my personal computer and have never deployed ESXi on a production server.

**Reference answer**:

- **Type 1 (bare metal)**: Hypervisor runs directly on hardware, no host OS required → **ESXi (VMware vSphere), KVM (Linux kernel module), Xen, Hyper-V**; good performance, used in data centers/clouds, enterprise-level features vMotion/HA/DRS.

- **Type 2 (host type)**: Install the host operating system first, and the hypervisor runs on it as an application → **VMware Workstation, VirtualBox, Parallels**; easy to install, used for personal development and testing, large performance loss, host crash affects the virtual machine.

> **Intuitive analogy**: Type 1 is like "a house built directly on the ground", with one floor being a virtual machine; Type 2 is like "building a compartment in someone else's house" - no matter how many compartments there are, they have to go through the "intermediary" layer of the host OS first, so it is slow; once the host OS collapses, all the compartments collapse. **Tip tip: Is there an operating system underneath the hypervisor? There is Type 2. **

- **Core Concept**:
- Virtualized resource pool (CPU/memory/storage/network);
- CPU virtualization requires **Intel VT-x / AMD-V** hardware assistance;
- Full virtualization/paravirtualization (virtio driver);
- Virtual switch (Linux bridge/OVS/vSwitch);
- **vMotion online migration**, HA high availability, snapshots, clones, templates;
- **Virtual machine network mode**: Bridge (same layer as the host, visible to the outside), NAT (share the host IP out of the network), Host-Only (host communication only), Internal.

> **How ​​to answer the questions in three network modes instantly? ** **Bridge** = The virtual machine is plugged into the same switch like an independent host, and others in the LAN can directly access it; **NAT** = The virtual machine hides behind the host and uses the host's IP to go out of the network, so it cannot be seen from the outside; **Host-Only** = Can only talk to the host, but cannot go out. When debugging, if you want to access the virtual machine from outside, choose bridging. If you just want the virtual machine to access the Internet, choose NAT.

- **Deployment experience (truthful)**: I have only seen it online/installed a desktop virtual machine (VMware Workstation) on a virtual machine. I have never installed ESXi on a production server. It can be said that "you need to enter the BIOS to open VT-x, install ESXi and configure management IP, vCenter management, create standard switches and port groups, upload ISO to build VM, and install VMware Tools."

> **Why don’t you suffer a loss by answering this way? ** The interviewer asked "Have you ever been deployed?" What I was most afraid of was the **editor**. But as long as you can explain the process clearly in order (turn on VT-x → install ESXi → configure management IP → vCenter management → build virtual switch and port group → upload ISO to build VM → install Tools), the other party will know that you "know how to do it, but you just don't have the chance to do it" - this is much better than vague words.

- **Note**: Strictly speaking, KVM belongs to Type 1 (built-in hypervisor in the kernel, non-independent bare metal kernel), and can be mentioned in the interview.

<a id="q55"></a>
### Q55. How much do you know about storage? What are RAID 0/1/4/5/6/10 and what are the differences?
**Appearance**: Nanjing Ruihai Q10

**Answer in one sentence (say this first)**: The essence of RAID is **exchanging multiple disks for one or more of the three "speed, capacity, and fault tolerance"** - RAID 0 only exchanges for speed (all bad blocks are lost), RAID 1 only exchanges for fault tolerance (the capacity is halved), RAID 5/6 uses parity to exchange for fault tolerance (allowing 1/2 blocks to be damaged respectively), RAID 10 uses mirroring to exchange speed + fault tolerance (the highest cost). When choosing a model, consider "whether it can be lost, whether reading and writing is important, and whether the disk is large or not."

**Reference answer**:

| Level | Minimum disk | Available capacity | Fault tolerance | Read and write characteristics | Scenario |
|---|---|---|---|---|---|
| **RAID 0** | 2 | N | **None** (all bad blocks are lost) | The fastest parallel reading and writing | Temporary/cache, not used for business data |
| **RAID 1** | 2 | N/2 | 1 (per group of mirrors) | Reading speed, writing is slightly slower | System disk, small capacity and high reliability |
| **RAID 4** | 3 | N-1 | 1 | The dedicated parity disk has become a write bottleneck and writes slowly | Has been replaced by 5 |
| **RAID 5** | 3 | N-1 | 1 | Distributed verification, fast reading **write penalty** (read old data + verification + write twice for each write) | General business, cost/reliability balance |
| **RAID 6** | 4 | N-2 | **2** (double parity) | Larger write penalty, safe reconstruction | Large capacity disk (4TB+)/important data |
| **RAID 10 (1+0)** | 4 (even number) | N/2 | 1 for each group of mirrors (usually ≤1~2) | Best for reading and writing, highest cost | Database, high IOPS business |

- **One sentence for applicable scenarios at each level**:
- **RAID 0**: Only put things that you don’t mind losing (temporary files, cache, test data);
- **RAID 1**: System disk, small capacity but high reliability requirements, if a disk fails, business will not stop;
- **RAID 4**: Historical solution, the parity disk became a write bottleneck, and was basically replaced by RAID 5;
- **RAID 5**: A cost-effective choice for general-purpose services. A damaged piece can be rebuilt, but the second piece cannot be damaged during the rebuilding period;
- **RAID 6**: Large-capacity disk (4TB+) or important data - the larger the disk, the longer it will take to rebuild, and the higher the probability of another piece being damaged during the rebuilding period, so there is an extra checksum;
- **RAID 10**: For databases and high IOPS services, go for it if you have the money** - the best for reading and writing, and the fastest rebuilding.

- **Concepts**: striping, mirroring, parity, **Hot Spare**, **rebuild**, write penalty, array card (hard RAID) cache writeback and battery protection (BBU).

> **Why does Write Penalty exist? ** When writing a piece of data in RAID 5, you cannot just write new data - the check value is the XOR result of all disks. If one disk is changed, the checksums of other disks will be wrong. So what one actually needs to do when writing is: **read old data → read old verification → write new data → write new verification** (read 2 + write 2). RAID 6 has one more checksum and a greater penalty; RAID 1 directly writes two copies (write 2), so random writing is faster than RAID 5.

- **Evaluation**: RAID ≠ backup (cannot prevent accidental deletion/ransomware/computer damage); large-capacity SATA disks take a long time to rebuild and are prone to failure again; and there is no risk of "reconstruction" → RAID6/RAID10 is preferred in the industry.

> **Why must "RAID not backup" be emphasized? ** RAID protects against "hard drive physical damage" failure. **Accidental deletion, ransomware virus, computer room fire, array card failure** - none of these four types of RAID can prevent it, because the data is only "still there", not "there is still a historical version". So backup is another independent line of defense.

- **Extension**: Distributed storage (Ceph) three copies/EC erasure coding; block/file/object storage (SAN/NAS/object).

- **Memory formula**: **"0 is fast, 1 is stable, 5 is balanced, 6 is more stable, 10 is fast and stable but the most expensive"**; minimum number of sets **2 / 2 / 3 / 3 / 4 / 4**, fault tolerance **none / 1 / 1 / 1 / 2 / 1 for each group**.

<a id="q56"></a>
### Q56. What does the database know? How to achieve high availability in relational databases?
**Occurrences**: Nanjing Ruihai Side Q12｜Nanjing Ruihai Side Q8 (database usage level)

**One sentence answer (let’s talk about this first)**: I have learned MySQL, PostgreSQL, and openGauss. I know basic SQL and create table indexes. I have no DBA-level operation and maintenance experience. The main line of MySQL high availability is: **Master-slave replication → Semi-synchronization → MHA/MGR automatic master selection**, coupled with read-write separation, backup and split-brain protection.

**Reference answer**:

- **Mastery level (truthful)**: I have taken courses on MySQL, PostgreSQL, and openGauss, and I know basic SQL additions, deletions, modifications, and table creation/primary keys and foreign keys/indexes; I used MySQL for my graduation project; I have no DBA-level operation, maintenance, and tuning experience.

- **MySQL high availability solution** (from "most basic" to "strongest consistency"):
1. **Master-slave replication (asynchronous)**: The main library writes binlog → the slave library IO thread pulls and writes relay log → SQL thread playback; read and write separation (ProxySQL/MyCat/ShardingSphere/MaxScale/middleware).

> **Intuition**: The risk of asynchronous replication is that **after the master database is submitted successfully, the slave database hangs up before receiving it - this small piece of data is lost**. What it exchanges is performance (the master library does not wait for the slave library).

2. **Semi-synchronous replication**: Transaction success will be returned only after at least one slave database confirms the disk placement, reducing the risk of data loss (rpl_semi_sync_master).

> **Why is it called "semi" synchronization? ** Because it is neither fully synchronous (waiting for all slave libraries, unacceptably slow), nor asynchronous (waiting for all slave libraries, possible loss). **"Wait for at least one"** is a compromise between performance and data security.

3. **MHA**: High-availability master-slave management tool, automatically selects a new master + VIP drift + compensation log in case of master database failure (relies on MySQL replication).

4. **MGR (MySQL Group Replication)**: Single-master/multi-master strong consistency solution based on Paxos/group communication, combined with **MySQL Shell InnoDB Cluster/Router** to achieve automatic master selection and failover.

> **The key difference** between MHA vs MGR**: MHA is **"firefighting"** on top of master-slave replication-it relies on identifying "which slave database has the latest data" to select a new master, and then completes the difference log; MGR is **the replication mechanism itself has a consistency protocol**, and the majority confirmation is considered as submission, so it is naturally consistent and does not need to manually judge who is the latest.

5. **Dual master + Keepalived/VRRP**: mutual master and slave, VIP drift; need to deal with double write conflicts/auto-increment ID settings.

6. **Cloud RDS**: Active and standby instances in multiple availability zones of cloud vendors, automatic switching.

- **Other databases**: PostgreSQL uses WAL streaming replication + Patroni/etcd/repmgr; openGauss active/standby/one active multiple standbys + DCF replication; Oracle RAC shared storage multi-instance/Data Guard active/standby.

- **Auxiliary**: backup and recovery (mysqldump, XtraBackup, full + incremental), monitoring (MGR status, replication delay), split-brain protection (quorum/arbitration), failover drills, sharding databases and tables (ShardingSphere/MyCat).

> **Why does Split-Brain happen? ** The network between the main database and the standby database is disconnected, but both sides are still alive - if you only rely on "cutting the master when the heartbeat times out", both sides will think that the other side is down, and both will promote themselves to the master, and **the data will be forked**. So there must be quorum (third-party witness): only the side that can contact the majority is qualified to be the leader. This is the most easily overlooked aspect of a high-availability solution.

<a id="q57"></a>
### Q57. Do you understand SDN / SD-Access / SD-WAN / VXLAN? Let’s talk about their respective principles and compositions.
**Appearance**: Nanjing Ruihai Q7

**Answer in one sentence (say this first)**: The core of SDN is **Separation of control plane and forwarding plane + centralized controller + programmable interface**; VXLAN is an overlay technology that encapsulates Layer 2 Ethernet frames into UDP (24-bit VNI, UDP 4789, VTEP encapsulation, BGP EVPN as control plane), used to break through VLAN 4096 restrictions and migrate across three layers; SD-WAN For WAN, we implement multi-link hybrid access + application identification routing + IPsec full interconnection + zero-touch deployment.

**Reference answer**:

- **SDN core**: **Separation of control plane and forwarding plane** + centralized controller + programmable interface; three-layer architecture:
- **Application layer** (business/orchestration);
- **Control Layer** (controller, northbound REST API facing application, southbound **OpenFlow / NETCONF / OVSDB / BGP-LS / PCEP** control device);
- **Infrastructure layer** (switches/routers/virtual switches perform forwarding).

> **Intuition**: In traditional networks, "each device makes its own decisions" (each device runs its own routing protocol and calculates its own forwarding table). To change a policy, you need to log in to each device one by one; SDN is **"concentrate the brain on one controller, and the devices only act as hands and feet"** - the forwarding devices only work according to the flow table, and the policy is uniformly issued by the controller. The benefits are global perspective, consistent strategy, and programmability; the cost is that the controller becomes the key point (so clustering and high availability are required).

- **VXLAN**: Overlay technology, encapsulates Layer 2 Ethernet frames into UDP/IP, **24-bit VNI (can support 16 million tenants)**, default destination UDP port **4789**; endpoint **VTEP** (NVE, usually Leaf/Gateway) is responsible for encapsulation and decapsulation; **BGP EVPN** serves as the control plane to learn MAC/IP/VTEP location, supports tenant isolation/virtual host migration; solves VLAN 4096 Limit the migration of Layer 2 domains across Layer 3.

> **Why do you need VXLAN? ** Two hard restrictions: ** VLAN ID is only 12 digits (4096), and the number of cloud environment tenants far exceeds this number **; ** The second-layer broadcast domain cannot span the third layer, and virtual machines cannot be migrated across network segments **. The approach of VXLAN is to "overlay a layer of virtual Layer 2 on top of the Layer 3 IP network" - stuffing the entire original Ethernet frame into a UDP packet and taking it away. The intermediate device only looks at the IP header, and wherever the route can reach, Layer 2 can reach it. The 24-bit VNI brings the number of tenants from 4,096 to about 16 million.

- **SD-Access (Cisco)**: Network automation/policy platform centered on **DNA Center** + **Fabric** (Underlay: IS-IS Layer 3 routing; Overlay: VXLAN); control plane uses **LISP** (Map-Resolver/Map-Server + Border Leaf); Node role:
- **Edge node Edge** (connected to end users);
- **Border node Border** (docking outside/exit);
- **Control node Control-Plane** (LISP mapping server + Pub/Sub);
- **Intermediate node Intermediate** (Underlay forwarding, can also serve as Border);
- **ISE** performs identity authentication + identity-based policy (SGT group label/security group gateway); it can unify Fabric across campus wired and wireless.

> **The core idea of ​​​​SD-Access**: No longer determine the policy based on "Which network segment the IP is on", but based on "**Who are you**" - after ISE authentication, the user is given an SGT security group label, and the policy is written based on the label. Therefore, requirements such as "the marketing department can access the printer, but the R&D department cannot" have nothing to do with which port the user plugs in or which IP they get.

- **SD-WAN**: Automation for enterprise WAN, control layer (vManage/controller) + orchestration + **vEdge/cPE**; core capabilities:
- **Multi-link hybrid access** (MPLS, Internet, 4G/5G coexist);
- **Application identification + policy routing** (low latency/automatic switching due to packet loss);
- **IPsec VPN Overlay Full Internet**;
- Zero-touch deployment (ZTP), centralized configuration delivery, visible SLA;
- Replaces traditional static MPLS networking and is more suitable for multi-branch/cloud access.

> **What pain points does SD-WAN solve? ** Traditional branch networking is "one MPLS dedicated line goes around the world" - it is expensive, slow to open, has a single link, and if it breaks, it will be completely broken. SD-WAN allows you to connect to broadband, 4G, and dedicated lines at the same time. The controller detects the delay/packet loss of each link in real time, and allocates it according to application: the one with the lowest delay for video conferencing, the cheapest broadband for file backup, and automatically switches to 4G when the main link is broken. **The essence is to change "routing selection" from a one-time configuration to a continuous optimization process. **

- **Architecture value**: Business intent → Controller → Automatic network delivery; reduce operation and maintenance complexity and end-to-end policy consistency.

- **Original interview performance**: A direct answer of "never learned" is obviously blank; at least you must be able to speak about concepts such as "control/forwarding separation, OpenFlow, VXLAN encapsulation, SD-WAN multi-link routing".

<a id="q58"></a>
### Q58. How to deploy an MPLS L3VPN network? What technologies are involved?
**Appearance**: H3C test side 2 Q1

**Answer in one sentence (say this first)**: Three roles - **CE** (client side), **PE** (operator edge, the key to VPN), **P** (backbone, only change labels). Five technologies - **VRF** for route isolation, **RD** to make the private network prefix unique, **RT** to control the incoming and outgoing routes, **MP-BGP** to transmit VPNv4 routes and private network labels between PEs, and **MPLS double-layer label stack** for forwarding. Process: First run the public network IGP + LDP to build an LSP, then build a VRF binding interface on the PE, and finally configure MP-BGP neighbors and enable the vpnv4 address family.

**Reference answer**:

- **Role**:
- **CE** (Customer Edge, customer edge device, belongs to the customer);
- **PE** (Provider Edge, operator edge, connected to CE);
- **P** (Provider, operator backbone, only transfers tags).

> **Why does P need to "turn tags only"? ** Because P does not need to know the customer route at all. **All VPN routes only exist on PE**, and P is only responsible for sending packets from the ingress PE to the egress PE according to the outer label - this is the essence of the design of MPLS L3VPN: **Put "routing intelligence" on the edge and turn the backbone into a pure label porter**. The backbone equipment does not need to build a routing table for each customer, so the scalability is good.

- **Core Technology**:

1. **VRF**: Build an independent routing table (VRF name + RD) for each customer on the PE to isolate the address space.

> **Intuition**: Both customers use `192.168.1.0/24`, and each puts a VRF routing table on the PE - **the same IP, but two completely unrelated network segments in different VRFs**. This is how "address space isolation" comes into effect.

2. **RD**: 8 bytes (AS:NN or IP:NN), add a unique prefix to the private network prefix to form a **VPNv4 address**, used to distinguish different customers on the same network segment.

> **RD's only function is to "make the address unique"** - it ensures that VPNv4 routing will not crash in MP-BGP. It does not control whether a route should be accepted by a PE. That is RT's job.

3. **RT (Route Target)**: BGP extended community attribute, **export RT** publishes along with routes, **import RT** decides to receive, and controls the publishing/introduction of VPN routes (can be used as Hub-Spoke, Extranet).

> **RD vs RT one sentence judgment**: **RD solves "duplicate name", RT solves "to whom"**. RD is the identity, and RT is the "pass" - my export RT happens to be your import RT, and this route enters your VRF. **Whether the route can be passed in both directions depends on whether the RTs at both ends are matched with "one out and one in". **

4. **MP-BGP**: Address family **VPNv4** (AFI=1, SAFI=128) transmits VPN routes + private network labels between PEs; iBGP full interconnection/RR between PEs.

5. **MPLS label stack**: Outer optional (public network label/Node-SID established by LDP/RSVP-TE/SR) for PMTU PE→PE, **Inner VPN label** (MP-BGP allocation) to allow the egress PE to identify the target VRF/CE.

> **What do the two layers of labels do? ** **The outer label (public network/IGP label) answers "Which PE should this packet be sent to"** - the P device only recognizes it; **The inner label (VPN label) answers "After reaching that PE, which VRF should it enter"** - the egress PE relies on it to find the customer routing table. The two-level division of labor corresponds to "how to move the backbone" and "who are the customers".

6. **Data forwarding**: CE sends a normal IP packet → the inbound PE checks the VRF table and presses "VPN label + IGP label" → P switches according to the outer label → the outbound PE pops the outer layer and checks the VRF according to the inner VPN label → forwards it to the CE.

7. **Route source**: OSPF between CE-PE (MP-BGP extended community loop prevention: Domain-ID/Shame-link/DN-bit), eBGP, static, RIP; redistributed into VRF.

8. **LDP Basics**: Public network IGP (OSPF/IS-IS) + LDP to establish LSP, ftbid/TTL, etc.

- **Deployment steps** (memorize this order during the interview):
1. Configure the operator's IGP + LDP (or SR) - first open the public network LSP;
2. Build VRF and bind interfaces on PE;
3. Configure MP-BGP neighbors and enable vpnv4 address family;
4. Configure VPN instance and RT;
5. CE-PE routing protocol interworking;
6. Verification: `display bgp vpnv4 all peer`, `display ip routing-table vpn-instance X`, `display mpls lsp`, ping/capture the packet and check the double-layer label.

> **Intuition on the troubleshooting sequence**: **Check the public network first and then the patient network** - `display mpls lsp` is unreachable, and everything behind it is empty; if the public network LSP is ok, then check the `display bgp vpnv4 all peer` neighbors and routes; if the route is available but unreachable, then check whether RT matches in both directions, and capture packets to see if the label stack is two-layered. **"Neighbor → Route → Label" is a three-step process with at least some detours. **

- **Extension**: Cross-domain Option A/B/C (VRF-to-VRF, MP-BGP neighbor, PE-CE); L2VPN (VPLS/VLL); Segment Routing MPLS (SR-MPLS) instead of LDP.

<a id="q59"></a>
### Q59. When you enter a new country (such as Thailand) and choose an IDC computer room construction site, what dimensions will you consider?
**Appearance**: Baishan Yunyan Q11, Q12

**One sentence answer (say this first)**: For CDN/IDC, **network resources always rank first** (ISP quantity and quality, IXP, submarine cable landing stations, RTT to user groups), second is **power and natural disasters** (Thailand should pay special attention to floods), and then **policy compliance, cost, operational support, business needs**. I will use PeeringDB, RIPE Atlas, APNIC data plus measured traceroute to verify, instead of just listening to sales presentations.

**Reference answer**:

- **Network resources (CDN/IDC are the most critical)**: local operator (ISP) quantity and quality, available bandwidth/bandwidth unit price, **IXP (Internet Exchange Center)** nodes and local interconnection, **international exit/submarine cable landing station** location and redundancy, whether the optical cable route is multi-path accessible, RTT and delay to the main user group/other POPs.

> **Why are IXP and submarine cable landing stations so critical? ** IXP is "the hall where local ISPs exchange traffic with each other" - ** Connecting to IXP is equivalent to accessing users of multiple operators at one time **; the submarine cable landing station determines the physical distance and redundancy of the "out to sea" road. The computer room is far away from the landing station and the international exit is single. The overseas return delay cannot be suppressed, and once the submarine cable is broken, it will be completely broken.

- **Power and reliability**: Mains dual circuit/stability and blackout frequency, **UPS/diesel generator** configuration, electricity price, expansion margin; natural disasters: **floods (Thailand needs special attention), typhoons, earthquakes, sea level rise** and other historical disaster records, geological conditions and altitude.

> **Why does Thailand need to mention floods in a single point? ** Bangkok and other places have low terrain and concentrated rainy seasons. Historically, urban waterlogging has affected computer rooms many times. **Select a point to look at historical hydrological data, look at the floor and altitude of the computer room, and look at the drainage of the park** - this is a concrete example of turning "natural disasters" from empty words into verifiable items.

- **Policies and Regulations**: Foreign investment access/license restrictions, land property rights/lease, data localization and cross-border data compliance, construction approval, taxes and incentives, customs clearance/equipment import.

- **Cost**: land price, construction, electricity, manpower, bandwidth, cabinet rent, TCO; reserved space for expansion.

- **Operation and Support**: to the airport/transportation, recruitment of professional operation and maintenance personnel, upstream and downstream network ecology, park security/fire compliance, impact of temperature, humidity and climate on cooling (PUE), whether to rent a third-party IDC computer room (Tier level) vs. self-built.

> **PUE (Power Usage Effectiveness, power utilization efficiency)** = Total power consumption of the computer room ÷ IT equipment power consumption. The closer it is to 1, the more power it saves. Cooling costs are high in tropical areas, and PUE is naturally high - so the location selection should be considered together with the climate and cooling methods, not just the electricity price.

- **Business requirements**: Covering population density/user distribution, key customer locations, cloud vendor interconnection points (cloud on-ramp), back-to-origin and origin site locations, and competitive product layout.

- **CDN point selection principle supplement**: CDN nodes should be as close as possible to end users (near access/aggregation, densely populated cities)**, close to local ISP aggregation and IXP, have multi-line access (Telecom/China Unicom/China Mobile multiple upstreams), have sufficient return-to-origin bandwidth and dedicated lines, and return-to-origin paths can be optimized; iteratively adjust nodes and weights based on real-time detection (RTT/packet loss/availability) of the scheduling system.

- **Information channels**: local operators/ISP business and technical network departments, IXP/PeeringDB, public network maps and data (Cloudflare Radar, RIPE Atlas, APNIC/BGP routing data, Telegraphy/TeleGeography reports), local colleagues/partners, actual measurement traceroute/dial testing.

- **Original interview performance**: Only answered four points: "Transportation, electricity, natural disasters, local policies". There were too few dimensions and lacked network resources and cost compliance.

> **Must be memorized and corrected**: Fix the dimensions as **"Network → Power and Disaster → Policy → Cost → Operation Support → Business Requirements"** Six paragraphs, **Network is always the first to talk about**, this is the biggest difference in thinking between IDC/CDN positions and traditional integration positions.

<a id="q60"></a>
### Q60. European countries are scattered and transnational networks are unstable. How to design a stable and reliable European computer room architecture? Do you know European operators/Vodafone?
**Appearance**: Baishan Yunyan Q15, Q16

**Answer in one sentence (say this first)**: **Multiple POPs + dual cores**: Build core POPs in hubs such as Frankfurt (DE-CIX), Amsterdam (AMS-IX), and London (LINX), and edge POPs are dual uplinked to the two cores; each POP connects ≥2 operators, takes different physical paths and different upstream ASs, and automatically switches BGP + BFD/synthetic monitoring; overlay SD-WAN/IPsec tunnels for logical redundancy; compliance GDPR implementation data classification and localization.

**Reference answer**:

- **Layout principle: multiple POPs + core hubs**: Choose network hub cities to build core POPs - **Frankfurt (DE-CIX)**, **Amsterdam (AMS-IX)**, **London (LINX)**, **Paris, Dublin**, etc., covering Southeastern Europe/Northern Europe edge POPs.

> **Why these cities? **Because they are **the location of large IXPs** - IXP means a mature local interconnection ecosystem, a large number of ISPs, and good routing accessibility. **Core POPs are placed in hub cities, and edge POPs only need to cover local users**. It is not necessary for each country to build its own full exports, and both cost and reliability can be taken into account.

- **High availability design**:
1. **Dual core + multi-edge**: At least 2 core POPs backup each other, edge to dual core dual uplink (DCI dedicated line/IPLC/MPLS/SD-WAN tunnel);
2. **Multi-operator multi-line**: Each POP has access to ≥2 mainstream operators, different physical paths, different upstream ASs, BGP multi-line + health detection (BFD/synthetic monitoring) automatic switching;
3. **Cloud + Local**: On the cloud/AWS Direct Connect as back-to-source/hot standby;
4. **overlay**: Use SD-WAN/IPsec tunnel to build a redundant logical topology on the public network without relying on a single line;
5. **Data Compliance**: GDPR, cross-border transmission SCC/data classification; sensitive logs/back-to-source localization; architecture diagram should reflect redundancy and boundary security;
6. **Monitoring and Disaster Recovery**: Cross-POP dial testing, Anycast DNS, centralized NOC remote operation and maintenance, configuration backup, drills; cost and manpower trade-off (do not blindly choose a big country, but need to balance ISP ecology/population/regulations).

> **Why should we emphasize "different physical paths, different upstream AS"? **Because** two operators in the same country are likely to share the same optical cable or the same upstream**. It looks like a double line, but it is actually a single point. **The value of dual-wire redundancy is equal to "the degree of difference between the physical path and the upstream AS"** - if the difference is zero, the redundancy is false. This is a sentence that can reflect engineering experience in an interview.

- **European operator perceptions (truthful)**: Vodafone Group (Vodafone) is a European multinational operator that operates mobile/fixed networks in the UK, Germany, Italy, Spain, Portugal, Ireland and other countries; self-built network + some MVNOs rent local networks; 4G/5G coverage** is good in cities, weak in remote mountainous areas**; there is also DT (Deutsche Telekom) in Europe T-Mobile), Orange, Telefónica/O2, TIM, Proximus, KPN, Swisscom, etc., as well as national fiber/fixed networks (Openreach, etc.).

- **Original interview performance**: Only answer "Germany and France have good infrastructure, and labor costs do not need to be considered too much"; lack of multi-line redundancy, dedicated line interconnection, compliance and monitoring.

> **Must be memorized and corrected**: The standard skeleton of the European architecture question is **"hub site selection → dual core dual uplink → multiple operators and different paths → hot backup on the cloud → Overlay → GDPR compliance → monitoring drill"**. It’s not that labor costs are not taken into consideration, but that they are prioritized after reliability. You cannot put the core in a place with poor network ecology for the sake of cheapness.

<a id="q61"></a>
### Q61. How to design the daily operation and network monitoring system in a global multi-computer room and dispersed user architecture? What monitoring indicators should we pay attention to?
**Appearance**: Baishan Yunyan Q17, Q18

**Answer in one sentence (say this first)**: Monitoring is divided into four layers - **Acquisition (SNMP / Telemetry / NetFlow / Syslog / Active Dial Test) → Platform (Prometheus + Grafana + Alertmanager, ELK, Zabbix) → Organization (Headquarters NOC + Regional Duty, P0–P4 classification, SOP work order review) → Visualization (global map, SLA dashboard)**. The indicators are divided into five categories: "Equipment/Link Quality/Service/Capacity/SLA", with the core being delay, jitter, packet loss, availability and MTTR.

**Reference answer**:

- **Monitoring system layering**:
1. **Data collection**: SNMP (device CPU/memory/port/optical power), Telemetry (gRPC high-speed collection), NetFlow/sFlow traffic, Syslog, **active dial test** (ICMP/TCP/HTTP/DNS/multicast detection of targets from nodes/probes in various places, synthetic monitoring), logs/indicators (Prometheus node_exporter/blackbox_exporter), intelligent ping/speed measurement;
2. **Platform**: Prometheus + Grafana timing + alarm (Alertmanager), Zabbix/Nagios/Cacti, ELK log, SolarWinds, cloud monitoring; **Unified NMS/CMDB/configuration backup**;
3. **Organization**: Headquarters centralized NOC + regional duty/graded response, 7×24 duty, alarm classification (P0 emergency ~ P4 prompt), deduplication/suppression/upgrade path, SOP, work order and review;
4. **Visualization**: global map + node health, link SLA dashboard, capacity trend, change/fault view, large screen.

> **Why is "active dialing and testing" the most important in a global scenario? ** SNMP tells you "my device is alive and well", but whether the user can access it and whether the access is good or not can only be known by testing it from the user side**. Under the global architecture, the link quality changes at any time - only by conducting ICMP/TCP/HTTP/DNS detection on the target from each POP can we find out at the first time that "a certain country to a certain source station is slow". **The device indicators look at "How am I doing?" and the dial test looks at "How happy is the user?", both of which are indispensable. **

- **Indicators**:
- **Equipment/Basic**: online rate, CPU/memory/temperature, power supply/fan, optical power (RX/TX), interface up/down, packet error/packet loss/CRC, board/abnormal alarm, BGP/OSPF neighbor state, number of routes/Flap;
- **Link/Network Quality**: bandwidth utilization, throughput, **latency RTT, jitter, packet loss rate**, availability, detection success rate, DNS resolution delay, TCP connection establishment delay, retransmission rate;
- **Business/Service**: HTTP status code (2xx/4xx/5xx), first packet/download delay, bandwidth/hit rate/return-to-origin rate (CDN), concurrent connections, certificate expiration, port survival;
- **Capacity/Trend**: hotspots/bottlenecks, capacity expansion forecast, electricity bill PUE;
- **SLA**: monthly availability 99.9%/99.99%, MTTR/MTTA, alarm response time.

> **Why is optical power (RX/TX) worth mentioning separately? ** Because the aging, bending, and connector contamination of the optical fiber link will first appear as a **reduction in light receiving power**, rather than an immediate break. **Set trend alarms on optical power in advance, so that modules can be replaced before business interruption** - This is the most typical example of "shifting from passive alarms to active early warnings".

- **Alarm management**: Static threshold + year-on-year/month-on-month/dynamic baseline, storm avoidance (same-origin aggregation, dependency suppression, maintenance silence), root cause analysis, and review improvement.

> **How ​​to deal with alarm storm? ** If a core link is broken, hundreds of downstream devices and thousands of interfaces will alarm at the same time - if no management is done, the people on duty will be overwhelmed. **Homologous aggregation** (alarms with the same root cause are combined into one), **Dependency suppression** (if the upstream fails, the downstream will not be reported), **Maintenance silence** (no alarms within the change window) - these three tricks are the basic skills of alarm management. **The more alarms the better, but "every one is worthy of being woken up". **

<a id="q62"></a>
### Q62. Have you ever used AWS or domestic cloud services? How is the cloud network different from the traditional network?
**Occurrences**: Amazon (based cloud data) side Q5

**Answer in one sentence (let’s talk about this first)**: I have never actually used the AWS production environment. I have only used DigitalOcean’s VPS to set up services. I am familiar with the basics of public network IP, security groups, SSH, and Linux. I learned AWS by reading documents and white papers. The core differences of the cloud network are: **There are no physical devices that can be logged in. The network is defined by SDN software - VPC isolation, security group (stateful) + NACL (stateless) instead of firewall, and troubleshooting relies on Flow Logs / CloudWatch / Reachability Analyzer**.

**Reference answer**:

- **Truthfully**: I have never used AWS production services. I have only used **DigitalOcean**'s VPS (Droplet) to build services. I am familiar with public network IP, firewall/security group, SSH login, and Linux basics; I usually use AWS documents/white papers to learn.

- **AWS Core Services**: **EC2** (Virtual Machines), **S3** (Object Storage), **VPC** (Virtual Private Cloud: Subnet, Route Table, Internet Gateway, NAT Gateway, Security Group SG, Network ACL, VPC Peering/Transit Gateway, VPN/Direct Connect), **ELB/ALB/NLB**, **RDS**, **Route 53** (DNS), **CloudFront** (CDN), **IAM**, **EKS/Lambda**.

> **First grasp the concept of VPC**: VPC is "a private network given to you in the cloud", in which you designate subnets, configure routing tables, and decide which subnet can go out of the public network (hang IGW / NAT Gateway). **Understand VPC as "a virtual router + virtual switch group that you are fully controllable", and all subsequent services will be easier to understand. **

- **Cloud network vs physical network**:
- The network in the cloud is SDN software defined: VPC isolation, routing tables, security groups (**stateful**, whitelist) and NACL (stateless) replace some firewalls;
- There is no physical switch/router to log in to, so troubleshooting relies on VPC Flow Logs, CloudWatch, and VPC Reachability Analyzer;
- Multi-Availability Zone (AZ)/Multi-Region design for high availability, low latency across AZs, and dedicated lines/tunnels across Regions;
- Hybrid cloud: Direct Connect/VPN to IDC and VPC.

> **How ​​to distinguish between security group vs NACL? ** **Security group stateful**: If you allow the outbound direction, the return packet will be released automatically, no need to write another one; **NACL stateless**: You need to write one each for incoming and outgoing packets, otherwise the return packet may be lost if it is not written. Another difference is scope - security groups are tied to the instance/NIC, NACLs are tied to the subnet. **Corresponding to traditional networks, security groups are like "session firewalls" and NACLs are like "interface ACLs". **

> **Why are the troubleshooting ideas different on the cloud? ** If there is a problem with the traditional network, you can `display interface`, check the optical power, and capture packets; there is no physical device to log in to the cloud, and you can only rely on the telemetry data provided by the platform** - Flow Logs to see whether the traffic has traveled and where it has been lost, Reachability Analyzer to perform configuration-level reachability deductions, and CloudWatch to look at indicators. **So cloud network troubleshooting relies more on "understanding platform data" rather than "logging into the device and typing commands." **

- **Bonus points**: Have basic concepts of VPC/security groups/subnets/routing tables, and be able to move to cloud network operation and maintenance positions.

<a id="g9"></a>

## Group 9 Linux, Python and Automation

<a id="q63"></a>
### Q63. How well do you master Linux? What are the commonly used commands? How to change permissions?
**Appearance**: Nanjing Ruihai Q9 | Shenzhen CA Q7 | iSoftStone second Q8 | Cloud AiBo Q1, Q7

**Reference answer**:

**Answer in one sentence (say this first)**:
> I use Linux virtual machines and servers daily for network experiments and troubleshooting. I am proficient in basic commands and common fault location; I have limited experience in production-level operation and maintenance (large-scale batch management, clustering, and in-depth tuning). The most commonly used link is "View → Filter → Locate". For example, if the disk is full, `df -h` → `du -sh /*` → `find` will look for large files → `lsof | grep deleted` to check whether they have been deleted or not released.

- **Truthful positioning**: Attended Linux courses/Daily use Linux virtual machines and servers, **Proficient in basic commands and troubleshooting, Limited production-level operation and maintenance depth**.
> When the interviewer asks "To what extent do you master Linux?", they are most afraid of two answers: one is "I am proficient in Linux" (you will know it as soon as you ask), and the other is "I only know ls/cd" (it seems unrealistic). The above sentence is the most stable: **Give a capability boundary + Give a specific chain of evidence**.

- **Commonly used command categories** (for each category, write down "What is it checking", which is much more useful than memorizing the command name):
- **File Directory**: `ls -la`, `cd`, `pwd`, `mkdir -p`, `cp -r`, `mv`, `rm -rf` (Shen), `touch`, `find`, `locate`;
- `ls -la` Look at what is in the current directory, **including hidden files**, with permissions and owners; `-l` You can see whether there is an execution bit in the rightmost column.
- `find` is **real-time search based on conditions** (name, size, time), `locate` searches the index database, which is fast but may expire.
- **View/Filter**: `cat`, `less`, `head/tail -f`, `grep -rn`, `wc`, `sort`, `uniq`, `awk`, `sed`, `cut`, `tr`;
- `tail -f` is an artifact for viewing **refreshing logs**; `grep -rn` recursively searches and merges **with line numbers**, so you can jump directly to that line when troubleshooting.
- `sort | uniq -c | sort -rn` is a classic three-way statistics of "who appears the most".
- **Disk/Memory**: `df -h`, `du -sh *`, `lsblk`, `fdisk -l`, `free -h`, `mount/umount`;
- `df -h` See how much space is left in the **partition**, `du -sh *` See who occupies more space** - one is "reservoir water level", the other is "who is using water".
- **Process/Performance**: `ps -ef`, `top/htop`, `kill -9`, `nice`, `lsof`, `uptime`, `vmstat`, `iostat`, `sar`, `dmesg`;
- `top` Find the process that eats CPU/memory**; `vmstat`/`iostat` Determine whether the bottleneck is CPU, memory or disk IO; `dmesg` See what the **kernel layer** reports (network card down, hard disk error, OOM).
- **Network**: `ip a/ip r`, `ifconfig`, `ping`, `traceroute/mtr`, `ss -tlnp`/`netstat`, `curl/wget`, `ssh/scp`, `telnet/nc`, `tcpdump`, `ethtool`, `arp`;
- `ip a` Check **local IP and network card status** (up/down), `ip r` check **routing table** (whether there is a default route determines whether it can go out of the network);
- `ss -tlnp` Check which ports on this machine are listening and who opened them - "The service is not up" is the first reaction;
- `tcpdump` is the final "truth": when you can't see/can't connect, packet capture can distinguish between "the package didn't come at all" or "the package came but was rejected."
- **User Permissions**: `useradd/usermod/passwd`, `groupadd`, `su/sudo`, `chmod/chown/chgrp`, `umask`, `id/who/w/last`;
- **Service/Log**: `systemctl start/status/enable`, `journalctl -u`, `/var/log/messages|secure|dmesg`, `crontab -e`, `tar -zcvf/-zxvf`, `date/hostnamectl`, `vi/vim`.
- `systemctl enable` means **Automatically start at boot**, only `start` means "get up this time", and it will disappear after restarting - this difference is often asked in interviews.

- **Permissions**: `chmod` numbers (r=4 w=2 x=1: `755` directories/scripts, `644` ordinary files, `600` keys, `700` private directories) or symbols (`u+x,g-w,o-r`); `chown user:group file`, `chgrp`; special bits: SUID(4) execute as owner (such as passwd), SGID(2) Inherited group, Sticky (1) directory, only the owner can delete (/tmp); root's umask 022, normal 002.
- **Intuition**: Permissions are three access cards of "who can read, who can write, and who can execute", which are issued to the **owner (u)**, **group (g)**, and **others (o)** respectively.
- **Memory formula**: `r=4、w=2、x=1`, add up in groups of three. `755` = The owner has full authority (7), others can only read and execute (5); `600` = Only the owner can read and write, **The private key must be like this**, if the permissions are too wide, ssh will directly refuse to load ("Unprotected private key file").
- **Why is there SUID**: If ordinary users want to change their password, they have to write `/etc/shadow` - ​​that is root's territory. So `passwd` the program hangs SUID, **temporarily borrows the identity of the owner (root)** during execution, and discards it after use. Sticky is to prevent you from deleting my files in `/tmp`.

- **Interview Note**: Don't just say `ls/cd`, click "View-Filter-Problem Location" to tell a link (such as checking that the disk is full: `df -h` → `du -sh /*` → `find` Large files → `lsof | grep deleted` to see if they have been deleted but not released).
- **Why this order**: First `df` is to confirm "which partition is full" - the full one may be `/var` rather than the root partition; then `du` is to reduce the range layer by layer from large to small; finally `lsof | grep deleted` is to catch the situation where **the file has been deleted but the process still occupies the handle** - at this time, `du` cannot see it, but `df` shows it is full, which is the most common pitfall for novices.

<a id="q64"></a>
### Q64. What does df / free do? How can I check the disk size occupied by each folder, find large files and clean them with a shell script?
**Appearance**: Ai Bo on the Cloud Q1, Q7

**Reference answer**:

**Answer in one sentence (say this first)**:
> `df -h` Look at "which partition is used and how much is left" by file system, `du -sh` look at "who occupies the space" by directory, `free -h` look at memory and swap. The standard way to clean up a disk is to first list it, then manually confirm it, and finally clear it (not delete it), and be sure to use `lsof` to check for "deleted but not released".

- **df -h**: View **used/available/mount points** (disk space) by file system; `df -i` See if **inode** is exhausted (there is space but the file cannot be created).
- **Intuition**: `df` The answer is "How much water is left in this reservoir?" `-h` is human-readable, replace KB with G/M.
- **`df -i` Why is it important**: inode is the "number of files". No matter how large the space is, new files cannot be created when the quota is used up - the phenomenon is "the disk clearly has 30G left, but it prompts No space left on device". At this time, the case can be solved at a glance at `df -i`.
- **du -sh /path**: Statistics of **directory/file actual occupation**; `du -sh /* 2>/dev/null | sort -rh | head -20` looks for top-level large users; `du -ah /path | sort -rh | head -30` looks for large files.
- `sort -rh` is "in **reverse order** according to human readable size", `head -20` only leaves the first 20 - a one-line command directly gives "who is the fattest".
- `2>/dev/null` Discard errors such as "Permission denied", otherwise the screen will be full of noise.
- **free -h**: View physical memory, used, buff/cache, available, swap; `free -m` in MB.
- **Don't be scared by used**: Linux will use free memory for cache (buff/cache), so used is often very high. What should really be looked at is **available** - "How much can be used by new programs". Only when swap continues to grow and `available` approaches 0 is there a real lack of memory.
- **Large file search**: `find / -xdev -type f -size +200M -exec ls -lh {} \; 2>/dev/null` (by size, `-mtime +30` by time).
- `-xdev` Limit **not to cross file systems**, otherwise it will crawl into NFS/other disks along the mount point, which is slow and easy to delete by mistake.
- **Shell script cleaning (safe writing method: list first→confirm→then delete)**:
  ```bash
  #!/bin/bash
  LOG_DIR="/var/log"
  # 第 1 步：只「列出」符合条件的文件，写到清单里，此时一个字节都没删
  find "$LOG_DIR" -type f -name "*.log*" -size +100M -mtime +7 -print > /tmp/bigfiles.txt
  # 先人工确认 /tmp/bigfiles.txt，再执行删除；优先清空而不是删除正在写入的日志
  # 第 2 步：清空文件内容（保留 inode 和文件本身，进程继续写也不会报错）
  cat /tmp/bigfiles.txt | while read -r f; do : > "$f"; done
  # 或删除：xargs -r rm -f < /tmp/bigfiles.txt
  ```
- **Why "clear" is safer than "delete"**: When the log file is being opened and written by the process, `rm` delete it, the process will not be aware of it immediately, and the disk space will not be released immediately (you have to wait for the process to restart), and may cause abnormal subsequent writing behavior; `: > "$f"` is to truncate the file to 0 bytes, the inode is still there, and the log service writes as usual.
- You can also use `logrotate` to do regular log rotation.
- **Note**: Files that have been deleted but are still occupied by the process `lsof +L1` need to be restarted/reopened to free up space after being found; do not `rm -rf` produce files directly.
- **Original interview performance**: Can tell the use of df/free, but must be able to write scripts and large file sorting on the spot.
> The hidden test point of this question is **manual ability**: the interviewer will ask you to "write one on the spot". Therefore, the above script must be able to write the skeleton of "find + condition + -print > list + loop clear" by default.

<a id="q65"></a>
### Q65. Do you know the hardware of Linux server? What hardware does the server consist of and how to check it?
**Appearance**: Ai Bo on the Cloud Q11

**Reference answer**:

**Answer in one sentence (say this first)**:
> The composition logic of servers and PCs is the same, but each piece has been strengthened in the direction of "redundant, hot-swappable, and remote management": the CPU has the number of channels × the number of cores, the memory has ECC, the hard disk has RAID, the power supply has 1+1 redundancy, and there is an additional **BMC out-of-band management port** (IPMI/iDRAC/iLO/iBMC) - you can remotely view logs and turn on and off the power even if the machine cannot be turned on. This is the biggest difference between a server and a PC.

- **Composition**:
- **CPU** (number of channels × number of cores, Intel Xeon/AMD EPYC/Kunpeng/Haiguang)
- "Several channels" = how many physical CPUs are plugged in; "number of cores" = how many computing units are in each. `Socket(s)` × `Core(s) per socket` in `lscpu` is the total physical core.
- **Memory** (DIMM, Channel, ECC)
- ECC = memory with error correction and checking, which can automatically correct single-bit errors. It is standard on the server; ordinary memory on the PC does not have it.
- **HDD/SSD** (SAS/SATA/NVMe, hot-swappable)
- **Hot-swappable**: If the hard disk is broken, it can be directly removed and replaced without shutting down - this is the bottom line capability of "non-interruption of business".
- **RAID Card** (with cache/BBU)
- RAID combines multiple disks into one logical disk (RAID1 mirroring protects data, RAID5/6 parity guarantees capacity), **with cache + BBU (battery)** so that the data in the cache will not be lost when power is lost.
- **Network card** (1GE/10GE/25GE/100GE electrical port/optical port, multi-port, network card aggregation)
- **Motherboard/PCIe**, **BMC/out-of-band management port (IPMI/iDRAC/iLO/iBMC)**, **Power supply (redundant 1+1)**, **Fans and cooling**, chassis/backplane; external SAN/NAS.
- **Why out-of-band management is important**: It uses an independent network port and independent chip, and can be accessed even if the main system crashes** - you can remotely view hardware sensors, read SEL logs, remotely power on and off, and install the system by mounting a virtual optical drive. Mention this in the interview and it immediately seems like you have seen a real server.

- **View command** (add "what to look at" after each item):
- **CPU**: `lscpu`, `cat /proc/cpuinfo`, `dmidecode -t processor`;
- `lscpu` View the full model, number of sockets, number of cores per socket, and main frequency on one screen; `/proc/cpuinfo` is more primitive but can be viewed core by core.
- **Memory**: `free -h`, `cat /proc/meminfo`, `dmidecode -t memory` (slot/capacity/rate);
- `dmidecode -t memory` You can see whether each slot is plugged in, what size it is plugged in, and what speed it is - rely on it to troubleshoot "memory not recognized".
- **Disk**: `lsblk`, `fdisk -l`, `df -h`, `lsblk -d -o NAME,SIZE,ROTA,MODEL`, `smartctl -a /dev/sda` (SMART Health), `cat /proc/mdstat`;
- `ROTA=0` means SSD, `1` means mechanical disk, you can tell the disk type at a glance; `smartctl` Look at the hard disk **self-check health indicators** (remapping sectors, power-on time); `/proc/mdstat` Look at the software RAID status (whether it is downgraded, synchronization progress).
- **RAID card**: `lspci | grep -i raid`, manufacturer tools `storcli64 /c0 show` (LSI/Broadcom), `MegaCli -PDList`;
- The physical disk status (Online/Offline/UGood) can only be viewed using the tool that comes with the RAID card. `lsblk` cannot be viewed.
- **Network card**: `ip -br link`, `ethtool eth0` (speed/duplex/link), `lspci | grep -i eth`;
- The three lines `Speed` / `Duplex` / `Link detected` in `ethtool eth0` are the most useful: negotiating for 100M instead of 1000M is a typical hidden danger.
- **Motherboard/BIOS**:`dmidecode -t system/baseboard/bios`;
- **Temperature/Power/Fan/Sensor**: `ipmitool sdr`, `ipmitool sensor`;
- **Power/fan status can only be seen from IPMI**, and usually cannot be seen at the operating system layer - this is the actual value of "out-of-band management".
- **Hardware Error**: `dmesg -T | grep -i error`, `sel`/`ipmitool sel list`.
- `-T` Convert the timestamp to a human-readable date to facilitate matching with the fault time; `ipmitool sel list` is the hardware event log recorded by the BMC, which records power outages, insertion and removal, and sensor limit violations.

- **Common server hardware failure phenomena**:
- **Memory ECC error (MCE)**: `Machine check events` / `EDAC` appears in the log. In serious cases, the system will directly panic. The typical cause is poor contact of the memory module or slot.
- **Hard drive offline/SMART error/RAID downgrade**: The array changes from Optimal to Degraded, and if another piece is dropped, the data will be completely lost - handle it as soon as you hear the beeping alarm.
- **Power alarm**, **Fan failure**: Failure to keep up with heat dissipation will trigger **CPU temperature overheating and frequency reduction**, which manifests as "business suddenly slows down but CPU usage is not high" - this type of problem is most easily misjudged as a software bottleneck.
- **Network card link/packet loss**: `ethtool` first check the negotiated rate, and then check the optical module receiving and receiving power.

- **Extra points**: I said that I have installed a computer and am familiar with hardware structure and troubleshooting (memory/hard disk positioning).
> The interviewer asks this question not to ask you to memorize the hardware parameters, but to confirm whether you "dare to touch a real machine". The experience of installing the computer, replacing the memory, and inserting the hard drive is the best proof.

<a id="q66"></a>
### Q66. How to troubleshoot when a user cannot log in to the server? What if you can't even ping? How to configure the network in Linux?
**Appearance**: Aibo on the Cloud Q10｜Senior Exchange H Q6 (Linux Distribution Network)

**Reference answer**:

**Answer in one sentence (say this first)**:
> First use ping fork: **ping works but cannot log in** → Check the sshd service, port monitoring, firewall, account status, SSH configuration, disk/resources, authentication log; **ping does not work** → Check from bottom to top: local network card and routing → local firewall → physical link → intermediate network → peer host. The core principle is **"First prove to yourself that there is nothing wrong with your own machine, then doubt others"**.

#### Scenario 1: Can ping but cannot log in (SSH failure)

Checking order and reasons:

1. **Service**: `systemctl status sshd`, `ss -tlnp | grep 22` Whether to monitor and whether the port has been changed;
- **Why check this first**: The most common reason for not being able to log in is that sshd is not started (restart policy, misoperation, port changed to 2222). One `ss -tlnp | grep ssh` can confirm "whether the door is open".
2. **Firewall/Security Group**: `iptables -L -n`, `firewall-cmd --list-all`, cloud security group release 22;
- **Why it ranks second**: The service is listening but the package cannot come in. It is probably blocked. The cloud host also needs to check the **security group** - it is outside the system and cannot be seen in `iptables` at all.
3. **Account**: `id user` exists, `passwd -S` is locked/expired (`chage -l`), PAM locked (`faillock`/`pam_tally2`), shell is `/sbin/nologin`;
- **Why is it ranked third**: I have tried everything before but still can't log in. The question comes down to "who are you" - the password has expired, you have been locked after entering incorrectly many times, and the shell is `nologin` (you can connect but you were kicked out immediately). The phenomenon is very similar to "wrong password".
4. **SSH configuration**: `PermitRootLogin`, `AllowUsers/DenyUsers`, `PasswordAuthentication`, key permissions `~/.ssh` 700, `authorized_keys` 600, hosts.deny/allow, `MaxAuthTries`;
- The key permissions are the most sinister: `~/.ssh` must be 700, `authorized_keys` must be 600, the permissions are too wide. sshd **will directly refuse to use this key for security reasons**, and there is only one line in the log `Authentication refused: bad ownership or modes`.
5. **Resources**: Disk full `df -h`/inode `df -i` (unable to write session), memory/number of processes exhausted `free`/`ps`, CPU 100%, `ulimit`;
- **Why put it here**: The password verification itself can pass when the disk is full, but the **session file cannot be written**, and the login will be stuck at the last step and then disconnected - the phenomenon is "the password is correct but cannot be entered".
6. **Log**: `/var/log/secure` (RHEL)/`/var/log/auth.log` (Ubuntu), `journalctl -u sshd`, `last`; capture packet `tcpdump port 22` to see if it has arrived/three-way handshake.
- **Why logs are full details rather than first-hand**: The first few steps are "guessing", and logs are "evidence". But once the clue is unclear, it is faster to just look at the log than to continue guessing.
7. **SELinux interception port**, **`sshd -t` configuration check**.
- `sshd -t` is **Configuration syntax self-check**: After changing sshd_config and forgetting to verify it, restarting may directly lock everyone out - this is the most classic suicide operation in operation and maintenance.

#### Scenario 2: Even ping fails

Checking order and reasons:

1. **This machine**: `ip a` network card is up/has IP, `ip r` is the default gateway correct, `ip neigh`/`arping` is the gateway MAC resolved;
- **Why always check the local machine first**: You can correct the problem of the local machine the fastest, and "no IP/no default route/network card down" can explain most of the "ping failure". Make sure you stand firm first before doubting the path.
2. **Whether ICMP is disabled in the local firewall/security group** (ping may be disabled but the business is accessible, use `nc -zv ip 22`/`telnet` to verify);
- **A pitfall that must be remembered**: many servers/cloud security groups **disable ICMP by default but business is normal**. So "ping unavailable ≠ unavailable", be sure to use `nc -zv ip 22` to check port 22, otherwise you may be busy in vain.
3. **Link**: network card light/speed, switch port, VLAN, optical module, cable; physical/virtual network mode (wrong NAT/bridging selection);
- In the virtual machine scenario, the most frequent reason is that **NAT/Bridge/Host Only** is selected incorrectly: Bridge can communicate with the host at the same layer 2.
4. **Intermediate network**: `traceroute/mtr` Depends on which hop is broken, routing table/ACL/policy routing, NAT, and dual-exit backhaul routing are asymmetric;
- **Return asymmetry** is a difficult problem: if the outbound route takes exit A and the return trip takes exit B, and there is no corresponding route on B or it is blocked by ACL, the ping will never work - `traceroute` can only see one direction, and if necessary, also catch it once in the opposite direction.
5. **Whether the target host is down/shutdown, has a network card down, IP conflict, or ARP spoofing; MTU problem** (small packets pass but large packets do not `ping -f -s 1472`); cloud VPC routing table/security group/NACL.
- **MTU Judgment Tips**: `ping -f -s 1472` (1472 + 28 byte header = 1500) If large packets are lost and small packets are passed, it is basically because the MTU on the path is inconsistent or PMTUD is banned.

#### Linux distribution network

- **Temporary**: `ip addr add 192.168.1.10/24 dev eth0`, `ip link set eth0 up`, `ip route add default via 192.168.1.1`, `echo nameserver 8.8.8.8 >> /etc/resolv.conf` (invalid after restart).
- **Intuition**: The four commands correspond to four things - **give address, open network card, give gateway, and give DNS**. If any one of them is missing, you will be "able to ping the neighbor but unable to access the Internet" or "able to access the IP but unable to open the domain name".
- **permanent**:
- RHEL/CentOS: `/etc/sysconfig/network-scripts/ifcfg-eth0` (`BOOTPROTO=static`, `IPADDR`, `NETMASK/PREFIX`, `GATEWAY`, `DNS1`, `ONBOOT=yes`) or `nmcli con mod ... ipv4.addresses ...`;
- Ubuntu: `/etc/netplan/01-netcfg.yaml` (`netplan apply`);
- Change the host name `hostnamectl set-hostname`; `/etc/hosts`.
- **An easy mistake**: `ONBOOT=yes` Forgot to write, the network card cannot work after restarting - "It works fine when configured, but there is no network after restarting" Nine times out of ten, it is this.
- **Verification**: `ip a`, `ip r`, `ping`, `ss`, `curl`; Virtual machine network mode:
- **NAT** (borrowing the host to access the Internet): The virtual machine hides behind the host, and the host can access the Internet; the virtual machine cannot be accessed from the outside.
- **Bridge** (same layer 2, direct external connection): The virtual machine and the host are on the same level, like two machines under the same switch, and can be directly accessed from the outside.
- **Host only**, **Internal network**: only communicate with the host/virtual machines in the same group, completely isolated.
> Interviews often ask "the difference between NAT and bridging". In one sentence: **NAT means relying on others (borrowing the host's exit), while bridging means standing on its own (occupying an independent IP)**.

<a id="q67"></a>
### Q67. How good is your Python ability? What can you do with Python in network engineering/testing?
**Appearance**: iSoftStone side 1 Q19｜iSoftStone side 2 Q1｜SoftStone side 3 Q1｜Shenzhen CA side 1 Q6｜HSC test side 2 Q15

**Reference answer**:

**Answer in one sentence (say this first)**:
> My main language is Java. I have learned basic syntax, functions/classes, files and exception handling in Python, used numpy/pandas for data analysis, and also used subprocess/requests to write scripts. In the network scenario, I can put Python into this chain: **Login device batch delivery → Parse echo → Assert result**, which is a complete closed loop of automated test scripts; the weakness lies in framework design and underlying library development.

- **Truthfully**: Learned Java/C++/Python (main language Java, partial development); Python has done **numpy/pandas data analysis**, can write basic syntax, functions, classes, files/exception handling, subprocess/requests; has not done a complete software project independently.

- **Network engineering/operation and maintenance/testing purposes** (understood in the order of "from connecting the device to getting the results"):
1. **Equipment automation**: `Paramiko` (SSH), `Netmiko` (multi-vendor packaging), `NAPALM`, `Scrapli` Log in to the device to issue/collect configurations in batches; `Nornir` concurrent orchestration; `Telnetlib` (old equipment).
- **Why are there so many libraries**: `Paramiko` is a universal SSH bottom layer; `Netmiko` on top of it ** shields the differences in CLIs of various manufacturers ** (Huawei `display`, Cisco `show`, prompts, paging processing); `Nornir` solves the concurrency and task orchestration of "**100 devices at the same time**".
2. **Template configuration**: `Jinja2` template + YAML/CSV data generation configuration.
- **Intuition**: The template is the "fill-in-the-blank question" and YAML/CSV is the "answer". 100 devices with different configurations but the same structure should not be copied and pasted 100 times.
3. **Echo analysis**: `TextFSM`/`Genie`/regular analysis `display` Output structured data.
- **Why it must be parsed**: The CLI echo is a string that people can see, and what the program wants is the **field**. Only after parsing into structured data can comparisons, statistics, and assertions be made.
4. **Modern interface**: `NETCONF/YANG` (ncclient), `RESTCONF/gRPC`, `requests` call controller/cloud API.
- The advantage of using the YANG model is that it is configured with schema verification and rollback transactions, and you no longer have to guess at commands to spell strings.
5. **Testing framework**: `pytest`/`unittest` Organize use cases, parameterization, assertions, `pyATS/Genie` do network device testing, connect tester API streaming.
- **Parameterization** is the key to improving automation efficiency: the same set of steps with different data will automatically expand into a bunch of use cases.
6. **Operation and maintenance tools**: `socket`/`scapy` Structure and issue contracts, `pexpect`, `psutil` collect system indicators, `pandas` analyze test data, scheduled tasks/Flask simple platform.
- `scapy` You can **manually create any packet** (change DSCP, change VLAN tags), which is especially useful for QoS testing - because what you want to verify is "the device's processing of different tags".

- **Speech Skills**: Ability to apply "grammar skills" to the actual scenario of "login to device, batch execution + parsing + assertion"; also truthfully explain the differences between data analysis and automated test scripts (can call encapsulated interfaces to write business scripts, weak in framework design and underlying library development).
> What the interviewer really wants to hear is **what real problems have you solved using Python**. So prepare a specific example: how many devices, what was done, how long it took to run, and how many manual operations were replaced.

<a id="q68"></a>
### Q68. What is the relationship between the automated testing framework AW / SAW? How do you develop a script?
**Appearance**: H3C test side 2 Q7, Q8, Q16 | H3C test side 1 Q1, Q5

**Reference answer**:

**Answer in one sentence (say this first)**:
> AW is an atomic operation (one AW corresponds to a device command or a check action), and SAW combines multiple AWs into business-level steps according to business processes. Use case scripts (Python) complete testing and assertions by calling SAW/AW and adding data drivers. AW is the building block, SAW is the prefabricated component, and Test Case is the finished product.

- **Layering**: underlying use cases/public libraries → **AW (Atomic Work, atomic operation/keyword)**: The **minimum reusable operation unit** provided by the framework, usually one AW corresponds to a/a group of devices CLI, XML config delivery or a check action (such as "Create VLAN", "Create traffic template", "Query board status"); **SAW (Service/Service-level Atomic Work)**: Combine multiple AWs Combine and encapsulate business processes into business-level steps (such as "Create QoS rate-limiting business flow"). The use case script (Python) completes the test steps and assertions by calling SAW/AW + data driver.

**Why Layering (Intuition)**:
- Assume that the code "Create VLAN" is used in 200 use cases. Without layering, it will be copied 200 times; once the device command changes, all 200 places will be changed.
- After layering: **AW shields device differences** (different versions and different boards have different commands, which are encapsulated in AW, regardless of the use case); **SAW shields business details** (the use case only needs to say "build a speed-limited business flow"). In this way, testers focus on **test logic** when writing use cases, rather than **how the device operates**.
- You should also be aware of the side effects: the thicker the package, the more difficult it is to locate when a problem occurs - only the people at the upper level will be called, and if an error is reported, you will not know what the device has received.

- **Relationship**: AW is a building block, SAW is a prefabricated component, and Test Case is a finished product; AW is encapsulated by the framework/development team (to interface with the device). Testers give priority to calling SAW when writing scripts, and use AW for fine-grained operations; advantages: reuse, shielding device command differences, and lowering the use case threshold. Disadvantages: encapsulation changes require maintenance, and require high understanding of feature implementation (otherwise it will only be called at the upper layer).

- **Script development process (taking QoS speed limit as an example)**:
1. **Read requirements/specifications** (for example, specification upper limit of 512 templates, speed limit bandwidth accuracy);
- Writing scripts without reading the specifications means not knowing "what are the criteria for correctness".
2. **Design use case**: Pre-clean environment → Configure traffic template/QoS policy → Business port binding/traffic → Read device return value/alarm/board status → Traffic meter statistics (packet loss/forwarding rate/delay) → Assert expectations → Clean up residuals and restore the environment;
- **The two before and after are the most likely to leak**: "Pre-cleanup" is to ensure that the residue from the last time is not inherited (otherwise the reason for the error is unclear), and "Post-recovery" is to ensure that the next use case/next regression is not contaminated.
3. **Use Python to call AW/SAW to deliver config (XML message)**, `assert` determine the return value/expected error code/statistical data, record logs, and retry after timeout;
4. **Run access control, submit, and question the bill of lading**.

- **Interview Reminder**: The original interview admitted that "I did not read the script generated by AI carefully, and the use case points may not be complete." Here you must be able to tell examples of **your own design of assertions and expectations** (such as 512/513 boundaries, General Error vs upper limit error codes).
> The dividing line in this question is: **Are you just a "script runner" or a "person who designs the criteria"**. The interviewer will definitely ask "Why is this assertion written like this?" "Why does this boundary value need to be measured?" Failure to answer is equivalent to admitting that it is just a transfer.

<a id="q69"></a>
### Q69. Now that AI assists in writing scripts, why do we still need manual control? How to check AI-generated scripts? The impact of AI on network engineers?
**Occurrences**: H3C test side Q9, Q10｜Baishanyun side Q3｜Amazon side Q6

**Reference answer**:

**Answer in one sentence (say this first)**:
> Because AI does not know the on-site environment (networking, single boards, optical modules, versions), it is easy to miss assertions and cleanups, and may also fabricate command interfaces; but the responsibility for bill of lading and online lies with the person. My approach is: AI generation → Review segment by segment (steps/assertions/boundaries/cleaning) → Run logs → Check test points one by one against specifications → Pass the access control → Change names and variables according to specifications → Submit.

- **Why do we need people**:
① **Environment dependence** (networking, single board, optical module, version) AI does not understand the scene;
② **Use case point coverage** AI is easy to miss/skip assertions;
③ **Quality and specifications** (access control, naming, cleaning residue, exception handling, compatibility);
④ **Responsibility**: The person responsible for submitting the online/bill of lading;
⑤ AI may "hallucinate" commands/interfaces.
- **Article ⑤ is the most dangerous**: AI will write **commands that are grammatically fluent but do not exist at all**. It will not report an error, it will only appear in the form of "device return error" when you run it - if you don't look at the return value, this is considered "use case failure", and the real reason is that you fed a fake interface.

- **Check process**: AI generation → Manual segment-by-segment review (steps, assertions, boundaries, cleanup) → Debug and run to view logs → Check test points one by one against requirements/specifications → Access control/pipeline inspection → Modify variables/naming to comply with specifications → Submit; record commonly used prompt word templates and feed framework interface documents to AI to improve efficiency.
- **The last trick is the most effective**: feed **framework interface documents** to AI, and it will not be easy for it to make up interfaces - because the answer is in the context.

- **Current situation (truthful)**: Almost all scripts generated by AI have to be adjusted several times by humans and reworked after passing the access control; common problems are non-compliance with specifications, missing test points, incomplete cleaning, and insufficient consideration of device command compatibility; the habit of "skipping/regenerating scripts written by AI if they cannot be adjusted" needs to be reflected on (covering up defects).
- **This sentence should be said proactively**: When the interviewer asks "Will AI replace you?", the best answer is to admit that you have stepped on the pitfalls - **"Skip if you can't adjust it" is equivalent to hiding the flaws**, which is much more serious than not being able to write scripts.

- **The impact of AI on network workers (Baishan Cloud)**:
- AI-assisted troubleshooting, configuration generation, document query, and script development improve efficiency; however, manufacturers’ internal models are mostly limited to their own devices/forms, and engineers are still needed for multi-vendor heterogeneous networks, complex fault isolation, and on-site changes/network design**;
- Future network engineers must have **troubleshooting methodology + protocol principles + automation/scripting capabilities + business understanding**, and use AI to write code/tools to turn themselves into "engineers who can use tools";
- Low-level repetitive work (simple configuration, templated scripts, basic guarding) is the easiest to replace, which in turn requires stronger problem definition and verification capabilities.
- **Summary in one sentence**: AI replaces the action of "doing it", but cannot replace the ability to "judge whether it is done correctly" - and the core of the test post is precisely the latter.

<a id="g10"></a>
## Group 10: Network Testing Project (QoS/Use Case Design/Defects)

<a id="q70"></a>
### Q70. Do you understand the basic process of testing? What exactly does a network testing position do?
**Occurrences**: iSoftStone three-side Q8 | H3C test side Q10

**Reference answer**:

**Answer in one sentence (say this first)**:
> The standard process is: requirement analysis → test plan/scheme → use case design → use case review → environment construction → execution and defect management → test report and approval review. The daily routine of the network testing position revolves around these six things: functional verification, specification boundaries, abnormal reliability, performance, automated regression, defect tracking, and network reproduction of customer problems.

- **Standard test process**: Requirements analysis → Test plan/scheme (scope, strategy, environment, schedule, risk) → **Test case design** (function, performance, reliability, specification boundaries, exceptions, compatibility, security) → Use case review → Environment construction (topology, version, single board, tester) → Test execution & defect management (submit → Track → Regression → Close) → Test report & accurate review.
- **Why there is a "use case review"**: The test points one thinks of must have blind spots. The review is to let the development/product/senior tester help you fill in the blind spots - this step saves the most rework later.
- **Why there is a "Qualified Review"**: It determines "whether the version can be released" to prevent the disease from going online.

- **Network equipment testing post daily**:
1. **Functional Test**: Whether the protocol features/commands/services work according to specifications (such as VLAN, LACP, QoS, multicast, OSPF);
- This is "verification one by one according to the specifications", which is the most basic and the most extensive.
2. **Specification/boundary test**: maximum number (VLAN, AC, template, aggregation group), maximum specification value + 1 behavior, boundary combination;
- **Why it is necessary to test "upper limit +1"**: The upper limit value can often be passed, but the **behavior when exceeded** (error code, whether resources are leaked, whether it affects existing business) is the most vulnerable place for defects.
3. **Abnormal/Reliability Test**: Single board reset, active/standby switchover, power outage/restart, module insertion and removal, business traffic impact, long-term stability (aging), switching packet loss;
- **Intuition**: Everyone can detect normal situations. **Staying normal even when something goes wrong** is the real skill.
4. **Performance test**: throughput/latency/packet loss/back-to-back frames, flow meter (TestCenter/Spirent) traffic model, line-speed forwarding;
5. **Automated testing**: Python + framework writing scripts for repeated execution, assertions, and regressions;
- The real value of automation is not the "first run", but the ability to rerun every version update - regression is where time is saved.
6. **Defect Management**: Bill of Lading (description, steps, expected/actual, version, phenomenon, log), rating (fatal/critical/general/prompt), tracking repair, regression verification, closure;
7. **Network Reproduction/Customer Questionnaire**: Topology reproduction, packet capture and positioning, and communication with development/customers.

- **Defect elements**: clear and searchable title, environment (version/board/network), operation steps, expected results, actual results, recurrence rate, attachments (logs/captures/screenshots), severity level.
- **"Expected results" are most likely to be missed**: only write "problem" instead of "what should be according to the specifications". The developer has no way to judge whether it is a defect or a design.

- **Original interview performance**: ISoftCom directly answered "I don't understand the standard test process" in three interviews, so I need to make up for it.
> This is a lesson-oriented question: Even if you have never done the process in a big factory, you can explain it clearly according to the logic of "Requirements → Design → Execution → Regression → Reporting" and explain which links you actually corresponded to in the project.

<a id="q71"></a>
### Q71. How to design functional test cases? Please talk about a complete use case execution process (delivering configuration or traffic, verification, recovery).
**Appearance**: H3C test side Q10

**Reference answer**:

**Answer in one sentence (say this first)**:
> Use case design relies on five tools: **equivalence class division, boundary value analysis, scenario method, decision table/cause and effect diagram, and error speculation**. A complete use case must go through the five steps of "pre-production → delivery → verification → exception → recovery". The key to verification is to read the actual value from the tester and compare it with the expected interval, rather than "if the script does not report an error, it will pass".

- **Design Method**:
- **Equivalence class division** (valid/invalid class): Divide the input into two categories: "should succeed" and "should report an error". Take several representative values ​​​​for each category without exhaustion.
- **Boundary value analysis** (upper limit, upper limit +1, 0, 1, minimum/maximum/extra long): **Defects are most concentrated on the boundary** - 512 can be built, 513 reports an error, this "513" is a must-test point.
- **Scenario Method** (Main Process/Exception Branch): Ensure that the main process is passed first, and then take the exception branch.
- **Decision Table/Causation Diagram** (Multiple Condition Combination): When multiple switches are combined, the human brain is prone to leaks, so use a table to list them all.
- **Error speculation** (illegal commands, parameter out-of-bounds, no permissions, broken links, restarts, concurrency): Based on experience, go to the "most vulnerable place".
- Orthogonal/combinatorial testing, state migration.

- **Complete use case structure**: use case number, title, priority, preconditions/networking, test steps (including specific commands), test data, expected results, actual results, conclusion, remarks/cleanup.
- "Expected results" must be **determinable** (with specific values/status/error codes), and cannot be written with unverifiable words such as "functioning normally".

- **Example (QoS rate limit template)**:
1. **Premium**: device version, board in place, port up, clear old configuration, verify that there are no residues;
- **Consequences of unclear environment**: There are 300 templates left in the previous use case. This time, the upper limit is reported when 213 templates are built. You think it is a defect, but in fact it is because the environment is not clear.
2. **Delivery**: Create traffic template/policy according to specifications (legal value, boundary value 512);
3. **Verification**: Return value/configuration takes effect, `display` Check the number of objects and parameters; flow verification rate (80% speed limit input 100% traffic pass rate/packet loss/delay); out of bounds (513th) should return the correct error message; check the board status/alarms/logs for no abnormalities;
4. **Exception**: Whether the configuration is restored after single board reset/active/standby switchover, and whether the business is normal;
5. **Restore**: Delete the configuration, confirm that there are no residues, release the tester and network.
- **Recovery is not polite, it is necessary**: Failure to recover is tantamount to laying the groundwork for the next use case, and also makes the results of the next rerun untrustworthy.

- **Assertion design (speed limit 80%, hit 100%)**:
- Expected output rate ≈ CIR×80% (consider tolerance such as ±5%); the excess is discarded or slowed down (green = pass, yellow/red = discard strategy);
- **Read the actual forwarding rate/packet loss/delay from the statistics port of the tester, and compare it with the expected range**, instead of just reading the script without error;
- Tolerance, test time (sampling after stabilization), preheating, and averaging multiple times;
- It is necessary to distinguish whether the packet loss is **congestion drop** or **error drop**.
- **Intuition**: The assertion is to answer "is the **equipment done correctly**", not "has the **command been executed**". If the script does not report an error, it only means that the command has been accepted. There is no limit to the speed limit. This can only be seen from the **data surface** (tester statistics).
- **Why ±5% tolerance is allowed**: The token bucket issues tokens according to time slices, and the actual rate will jitter; the tester sampling also has errors. Assertions without tolerance will be falsely reported every day.

- **Original interview performance**: It is admitted that the functional use case has not been completely executed independently, the script relies on AI, and the "anticipation-measurement-judgment-recovery" closed loop needs to be completed.

<a id="q72"></a>
### Q72. What is QoS? What features are included? What is the difference between PQ and WRR, and how to deploy it?
**Appearance**: H3C test side Q2, Q3 | H3C test side 2 Q17

**Reference answer**:

**Answer in one sentence (say this first)**:
> QoS is to let the device "look at what others are doing" under the premise that the **bandwidth is not enough**: first **classification mark** who is who, then **queuing scheduling** to decide who goes first, then **speed limiting/shaping** to restrict who runs too fast, and finally **congestion avoidance** to drop low-priority packets in advance when the queue is almost full. The purpose is to allow key services (voice, signaling) to obtain low latency and guaranteed bandwidth.

**Why we need to classify, queue, and speed limit (business intuition)**:
- The bandwidth of the network is **fixed**, while the traffic is **burst**. A 10G link is running video conferencing, file downloading, and background backup at the same time—if no distinction is made, the downloading will fill up the bandwidth, and the video will become stuck in mosaics.
- So it must be done in three steps:
1. **Recognize who is who first** (classification mark) - otherwise the device will not know which packet is voice;
2. **Decide who goes first** (queue scheduling) - there is only one exit, and the queuing rule is the priority;
3. **Don’t restrict anyone too hard** (rate limiting/shaping) - Some services just cannot be given unlimited bandwidth.
- **One sentence note**: Classification is "labeling", scheduling is "seat arrangement", speed limit is "limit", and congestion avoidance is "advance departure".

- **Core Components**:
1. **Traffic classification and marking**: ACL/quintuple/DSCP/802.1p identifies services and re-marks DSCP/CoS; MQC (**traffic classifier → traffic behavior → traffic policy**; Huawei/H3C).
- **The three-stage form of MQC must be written tacitly**: `traffic classifier` (Who to match) → `traffic behavior` (What to do with it: mark/rate limit/queue) → `traffic policy` (Tie the first two together), and finally apply the policy to the interface direction.
2. **Traffic policing/shaping**: CAR (rate limiting, excess discarding), GTS/shaping (caching excess, smooth sending); token bucket algorithm.
- **Intuition of supervision vs plastic surgery**: Supervision is "throw it away when it exceeds the limit" (hard), while plastic surgery is "save it and release it slowly when it exceeds the limit" (soft). Therefore, there will be a delay in shaping, but there will be packet loss in supervision.
3. **Queue scheduling**: FIFO, **PQ (strict priority, SP)**, **WRR (weighted polling)**, **DRR**, WFQ, **SP+WRR hybrid**.
4. **Congestion avoidance**: Tail drop, RED/WRED (weighted random early detection, randomly dropping low-priority packets in advance to avoid TCP global synchronization).
- **Why can't you wait until the queue is full before discarding**: "Tail discarding" as soon as the queue is full, a large number of packets will be lost in one go, causing all TCP connections to time out and retransmit at the same time, slow down at the same time, and increase again at the same time - this **global synchronization** will keep the bandwidth utilization very low. RED/WRED **randomly** loses a portion in advance to stagger the speed reduction of each connection.
5. **Resource reservation/call admission** (voice), **Load balancing/link bandwidth**, MPLS DiffServ, campus/data center QoS.

- **PQ vs WRR**:

| Dimensions | PQ (SP strict priority) | WRR (weighted round robin) |
  |---|---|---|
| Mechanism | Strictly based on priority: always schedule the high queue first when the high queue is not empty | Allocate scheduling opportunities to each queue in turn according to weight |
| Latency | High-priority services have low latency and small jitter | Each queue shares bandwidth according to weight, and there is no absolute delay guarantee |
| Disadvantages | Low-priority queues may **starve to death** | High-priority queues do not get absolute priority (but can be given higher shares according to weight) |
| Applicable | Delay-sensitive voice, signaling, etc. | Multiple services that can tolerate a certain delay are allocated proportionally |

- **Intuitive Analogy**: PQ is like **emergency room** - critically ill patients are seen first, and ordinary patients wait forever; WRR is like **call meal** - each restaurant takes turns serving meals, and the meal proportion is based on weight. No one can starve to death, but no one can jump in the queue.
- **"Starvation" needs to be explained**: As long as there are packets in the high-priority queue, the low-priority queue will never get its turn, and the packets will be backlogged until they are discarded. So pure PQ cannot be used randomly.
- **Interview question "How can we learn from each other's strengths and offset our weaknesses"**: The answer is the following SP+WRR.

- **Deployment**: **SP+WRR** combination - use SP for voice queues and WRR for other queues based on weight; Huawei/H3C binds `qos wrr`, `qos sp` on the interface/port group; first do trust/classification (trust DSCP/interface default), then configure the queue weight and scheduling mode (`queue 0 to 7`), and finally MQC maps the business into the queue and uses `display qos queue statistics`/ to flow for verification.
- **Why the order is "First trust/classify → then allocate queue → last MQC mapping"**: Because the queue is the **export resource allocation plan**, there must be a queue and weight before the business can have a place to put it. In reverse configuration, the business is mapped to a queue that has not been configured yet, and the behavior is unpredictable.
- **Verification depends on two things**: use `display qos queue statistics` on the control surface to see if the queue count increases as expected, and use a flow meter on the data surface to see the actual rate/packet loss distribution - **Only when the control surface counts match and the data surface values ​​fall within the expected range, the verification is passed**.

- **Original interview performance**: I only answered "speed limit, discard in congestion", but failed to answer PQ/WRR (and wrote it on my resume), which are key areas for improvement.
> You must be able to write a resume. The path to follow up on this question is usually: What are the parts of QoS → Differences between PQ/WRR → Why SP+WRR is needed → How to verify that the configuration takes effect. Four questions must be answered consecutively.

<a id="q73"></a>
### Q73. What is CAR/two-speed three-color barrel (trTCM)? How to determine the color of packets?
**Appearance**: H3C test side Q4 | H3C test side 2 Q21

**Reference answer**:

**Answer in one sentence (say this first)**:
> CAR (Committed Access Rate, committed access rate) is **traffic supervision**, which uses token buckets to "issue passes" to traffic: tokens are put into the bucket at a fixed rate. When a packet comes, the token must be deducted. If the packet can be deducted, it will be released. If it cannot be deducted, it will be discarded or downgraded. Two-speed three-color (trTCM) uses two barrels - **P barrel peak value, C barrel commitment**, first determine P and then C, and the determination result is red/yellow/green three colors.

**Why there is a token bucket (intuition)**:
- Think of a **funnel catching water in a bucket**: water (tokens) drips into the bucket at a constant rate. Every time a message comes, a certain amount of water must be "drinked". There is water in the bucket → pass; there is no water → speeding and disposed of.
- The size of the bucket determines "how much burst can be tolerated": the larger the bucket, the larger the bucket is, the more packets are allowed to pass through in an instant (because water has been saved before); the smaller the bucket, the more stringent it is.
- **Why is it called "double speed"**: Because there are two commitments - **CIR (the rate guaranteed to you)** and **PIR (the maximum speed you are allowed to reach)**. The two buckets correspond to these two rates respectively.

- **CAR (Committed Access Rate, Committed Access Rate)**: Traffic Policing, based on **Token Bucket**, the inbound/outbound direction traffic rate limit on the interface, if it exceeds (red) discard or re-mark; the difference is **Shaping (Shaping)**: excess cache is queued instead of dropped.
- **The difference between policing and shaping must be clearly explained**: policing (policing) overspeeding is directly dropped, **no delay is introduced**; shaping (shaping) overspeeding is cached and queued first, **will introduce delay but does not drop packets**. If the upstream doesn't want to lose packets, it should reshape them; if the egress bandwidth is tight and needs to be hard-limited, then it should be regulated.

- **Single-speed three-color srTCM (RFC 2697)**: two buckets **C bucket (CBS)/E bucket (EBS)**, parameters CIR, CBS, EBS; the message is first judged according to C bucket → E bucket: green (≤CBS), yellow (exceeding C bucket but within E bucket), red (exceeding); corresponding actions are pass/remark/drop.
- **Intuition**: Single rate = **Only one rate CIR**, the tokens in the second bucket (E bucket, excess bucket) are the overflow of the C bucket. Green = within commitment, yellow = unexpected but tolerable, red = exceeded.

- **Double-speed three-color trTCM (RFC 2698)**: two buckets **C bucket (CBS) / P bucket (PBS)**, parameters **CIR, PIR, CBS, PBS**, **first determine the P bucket (peak value) and then determine the C bucket**:
1. The message arrives, if **P bucket token is insufficient (B < Bp)** → **red** (exceeds PIR, discarded);
2. Otherwise, the P bucket will be deducted first, and then the judgment will be made: if **C bucket is insufficient (B < Bc)** → **Yellow** (between PIR and CIR, the priority can be downgraded/remarked/discarded);
3. Otherwise (C bucket foot) → **Green** (within CIR, passed).
- **Why P must be determined first**: Because **peak value is a hard upper limit**. If we look at C first, a packet that exceeds the peak value may be released because there is still room in bucket C - which means that the peak value is not limited.
- **Bucket update rate**: P bucket is injected into PIR, C bucket is injected into CIR; if there is more in bucket C, it can overflow into bucket P (RFC versions are different, Huawei's trTCM: When bucket C is full, it overflows into bucket P - just follow the "P first, then C" formula during the interview).
> ⚠️ Supplement: The fact that C bucket overflows into P bucket is different between different manufacturers' implementations and RFC versions (the color-blind / color-aware mode of RFC 2698 and whether overflow is allowed have different interpretations). During the interview, the main line of judgment is "P first, then C". When asked about overflow details, it is more secure to say "it depends on the implementation".

- **Judgment formula**: **Two-speed three-color: first look at P (peak) and then C (commitment), not enough P bucket = red, not enough C bucket = yellow, both are enough = green**; single-speed three-color: first C and then E (excess bucket).
- **Business meanings corresponding to the three colors**: **Green = Within the contract, normal forwarding**; **Yellow = Burst quota is used, marked for downgrade (such as changing DSCP, lowering priority)**; **Red = Exceeded, discarded**.
- **Memory Tips**: "**Red** light stops (lost), **Yellow** light slows (downgrades), **Green** light goes (releases)".

- **Resume reminder**: The original interview resume mentioned CAR/WRR/double-speed three-color bucket but I didn’t master it, so I was questioned on the spot; **If you write it, you must know it**, don’t write it if you are not familiar with it.

<a id="q74"></a>
### Q74. Tell us about the QoS speed limit automation project you did: how to distribute the script, how to judge whether the use case passes, and is there any flow verification?
**Appearance**: H3C test side Q1, Q5, Q6

**Reference answer**:

**Answer in one sentence (say this first)**:
> The project is the QoS rate limiting feature test of the operator's OLT (MA5800) equipment. I used Python to adjust AW/SAW in the automation framework, and sent XML/config messages to the device to create traffic templates and policies until the specification limit was 512. Then, I built the 513th to verify whether the correct error code was returned, and checked the board status and alarms. For use cases involving the forwarding plane, flow control was performed, and the read rate/packet loss/latency from the tester was compared with the expected interval.

- **Background**: Operator OLT equipment (MA5800) testing, QoS rate limiting feature; delivering **XML/config messages** to the equipment through the automation framework (Python, encapsulating AW/SAW); creating traffic templates, policies and other objects up to the specification limit, and verifying boundaries and exceptions; responsible for script development (mostly newcomers are relatively simple use cases, difficult use cases are written by senior/Party A personnel), discovering problems, and incorporating scripts into versions for reuse if there are no problems.

- **Script structure**: Read use case data (template parameters/bandwidth) → Adjust AW/SAW to create configurations one by one → Verify the return value of each step (success/expected error code) → Rebuild after reaching the upper limit of the specification should fail and return the correct prompt → Check the board/alarm log → Clean up.
- **Pay attention to "verification at each step" rather than "final unified verification"**: When a problem occurs, you must be able to immediately locate the error in which item, otherwise, an error will be reported after 512 items are built, and you will have to run it again.

- **Whether to stream**: Use cases that do not involve streaming only verify the configuration surface (number of objects, return values, board reset, etc.); use cases involving the forwarding surface will use Python (such as calling the tester API/encapsulation) to **stream** and read tester statistics to determine packet loss/rate. **Honest**: As a newcomer, most of the scripts I wrote were simple configuration/boundary scripts, and I didn’t write the flow use cases in depth.
- **Why it is necessary to distinguish between the configuration plane and the data plane**: The configuration plane only proves that "the command was accepted and the table entry was created"; **Whether the speed limit is in effect can only be proven by the data plane**. This is the core intention of the interviewer asking "Have you ever had an abortion?"

- **How ​​to judge whether it has passed**: In addition to "no error reported by the command", you should also look at the expected return value/error code, configuration table items, and alarm status; **On the data side, you should look at the results of the flowmeter and the expected bandwidth range, packet loss, delay, and whether it was accidentally lost**; the assertion is not just pass.
- **"Whether it is accidentally lost" is worth expanding**: When the speed limit is 80%, you expect to lose 20%, but if the tester shows a loss of 60%, then it is not a speed limit problem but **accidental loss** (other queues are accidentally damaged, and the QoS policy scope is misconfigured). Just judging "whether there is packet loss" cannot detect such defects.

- **Reflection on Weak Points**: I once admitted that "I didn't read the AI-generated script carefully, I just submitted it after looking at the general pass" and "there were too many use case points and it was too late" → During the interview, you should be able to explain how you verified the key test points (upper limit, boundary, error code, board exception, traffic data).
> Suggested answer posture: **Confess first, then talk about improvements**. Taking the initiative to say, "I did have this habit at the time, and later I fixed five must-check points: upper limit, boundary value, error code, board exception, and traffic data" is much more credible than insisting that I have always been rigorous.

<a id="q75"></a>
### Q75. From a testing perspective, what should be tested for LACP link aggregation?
**Occurrence**: H3C test side Q9｜H3C test side 2 Q5

**Reference answer**:

**Answer in one sentence (say this first)**:
> The LACP test is divided into five parts: **Function** (LACPDU interaction, Selected status, bandwidth overlay, load sharing, member addition and deletion), **Specification Boundary** (maximum number of groups/members, mixed insertion at different rates), **Abnormal Reliability** (link disconnection switching time, active/standby switching/reset recovery, timeout exit, configuration inconsistency), **Security Compatibility** (interoperability between different vendors, LACP packets sent to the CPU Speed limit), **Performance** (line speed, delay, long-term stability after aggregation).

- **Functional class**: normal interaction of LACP messages (LACPDU), active/passive combination at both ends, normal addition of member ports to Selected, aggregation group bandwidth superposition, **load sharing** (different traffic models/hashes, observation of traffic distribution of each member link), addition and deletion of members (hot plug/configuration switching Unselected).
- **Why load sharing is emphasized separately**: Link aggregation is not simply "thickening", but relies on **hash algorithm** to distribute traffic to multiple member links. Uneven hashing (for example, one link is full and another is empty) will make the aggregated bandwidth much lower than the theoretical value - this is the most typical on-site pitfall.

- **Specifications/Boundaries**: The maximum number of aggregation groups, the maximum number of members per group, and error reporting when specifications are exceeded; member speed/duplex/auto-negotiation combinations, and whether mixed insertion of different rates can be aggregated (should not be possible/negotiation behavior).

- **Exception/Reliability**: Member link is disconnected and a traffic switch is performed (convergence time, packet loss/disconnection), master/backup switchover/board reset/aggregation recovery after device restart, LACP message loss (member exits after timeout), port remains Unselected when configurations at both ends are inconsistent (VLAN/rate/MTU) and should not be forwarded incorrectly, single pass/line error.
- **"Stay Unselected and should not forward incorrectly when the configurations at both ends are inconsistent" is a key test point**: If the device forwards directly without checking, it will lead to VLAN confusion and broadcast storms - this is the most dangerous type of flaw in link aggregation.

- **Security/Compatibility**: Interoperability with peer devices from different manufacturers, manual mode vs LACP mode mixing behavior, LACP packets sent to the CPU/rate limiting (attack prevention), cross-device aggregation (M-LAG/stack) scenarios.
- **Why is the rate of LACP packets limited**: LACPDU is sent to the CPU for processing. If someone maliciously forges a large number of LACPDU, it will **fill up the CPU and cause the entire protocol to hang**. Therefore, the device must have CPU speed limit protection, which is very good in the interview.

- **Performance**: Post-aggregation throughput/line speed, latency, ECMP/HASH effect of multiple links, long-term stability.

- **Assertion**: `display eth-trunk` Selected/Unselected status, `display lacp statistics`, packet capture LACPDU, streaming packet loss rate, switching time threshold.
- **The "switching time threshold" needs to be quantified**: You can't just say "the switch has passed", but also give "whether the time for business recovery after the link is broken is less than the specification requirement (such as 50ms/200ms)", and calculate it based on the number of packet losses on the tester.

<a id="q76"></a>
### Q76. What defects (problems) have you found in your work? Why does the QoS template return General Error when it reaches the upper specification limit?
**Appearance**: H3C test side 2 Q16

**Reference answer**:

**Answer in one sentence (say this first)**:
> I found an error code flaw: the QoS traffic template specification limit is 512, and the 1st to 512th ones were successfully created. When the 513th one was created, the device returned a **General Error** (general error), and the specifications required that a clear prompt of "reaching the upper specification limit" be returned. This is a test point of **Specification Boundary + Exception Handling**. The root cause is that there is no dedicated error code mapping when the specification is exceeded. The impact was that the automated assertion could not distinguish between "normal overrun" and "true error". I raised the order and regressed to verify the 512/513 boundary and resource release.

- **Problem Description**: Create a QoS traffic template with an upper specification limit of **512**; the 1st to 512th ones are created successfully. When the **513rd** is created, the device returns a **General Error** (general error), and the specification definition should return a clear prompt of "**Specification upper limit reached**".

- **Analysis/Positioning**: It is not a script problem, but a software **error code processing defect** (no dedicated error code/prompt returned when exceeding specifications); it is a test point belonging to **Specification Boundary + Exception Handling**; the root cause may be that the new version/specific board does not implement the specification checking logic, or the error code mapping is missing.
- **Why we are sure it is not a script problem**: The same script succeeds in all items 1 to 512, but only the return value of item 513 does not meet the specifications - **The behavior changes with the number, indicating that the specification check logic of the device is triggered**, and the script itself has not changed.

- **Processing**: Submit a defect ticket (reproduction steps, version, board, return value comparison, log) → track development and repair (the repair should return the correct error code and be deleted/released normally) → regression verification 512/513 boundaries and resource release.
- **Why do you need to check "Resource Release" when returning**: Some defects are "an error is reported saying that the limit is exceeded, but the resources are still occupied" - although the 513th one reports an error, the resources occupy the quota, which will result in deleting one and not building 512 back. To return, you must confirm that the error code has been fixed and the resources are not occupied.

- **Impact and Rating**: Although it does not affect the function, it is an **unfriendly error prompt/inconsistent interface contract**, which affects automated script assertions and user troubleshooting; it is a general defect/suggestion level, but the automation dependency error code must be mentioned.
- **Extra points for this question**: Most people will say that "if it functions normally, it is not a defect." You have to make it clear - the error code is an interface contract. Both automated scripts and operation and maintenance personnel rely on it to distinguish "normal overrun" and "system exception". Returning a General Error is equivalent to erasing the information, which will mislead the direction when troubleshooting.

- **Answer extension**: The reason why the frequency of daily defects (about 1 per month) is low is that most of them are simple use cases + missed tests; express attitude: In the future, use case coverage and assertion quality should be improved.

- **Add an example of "difficult/hidden problems" (H3C Q12/Q13, Baishan Cloud Q2)**: such as "There is no documentation for the automation environment configuration for new employees, and it takes 3 days to check the internal website/collaborate with colleagues to configure it" "The failure of ONT online is that the traffic template is not built/the configuration is lost after the device is restarted/the residual configuration is not cleaned up"; it is necessary to explain the phenomenon clearly→troubleshooting→root cause→solve→prevent ** closed loop.
> The iron rule of talking about defect problems: **Don’t just talk about the phenomenon, but talk about the closed loop**. The interviewer is listening to your troubleshooting ideas. Only when the five steps of "phenomenon → troubleshooting → root cause → solution → prevention" are complete will it appear that you have really done it.

<a id="q77"></a>
### Q77. How many scripts can you develop in one day? How is efficiency affected? How does automated testing ensure coverage?
**Appearance**: H3C test side 2 Q14, Q13 | H3C test side 1 Q10

**Reference answer**:

**Answer in one sentence (say this first)**:
> In the early stage, there were 3~4 simple scripts a day; in the later stage, a script had more than a dozen steps, 1~2 a day, and 5~6 a week. Efficiency is mainly stuck in **environmental dependencies** (single/dual OLT, special boards, 100G optical modules, network availability) and **version bug blocking**, rather than writing the code itself. Coverage depends on ** unpacking test points from specifications + review and comparison matrix tracking + automated regression and manual exploration complement each other + using defects to infer missing use cases**.

- **Efficiency (truthful)**: 3~4 simple scripts a day in the early stage; more than a dozen steps in a script later, 1~2 a day, 5~6 a week; affected by **use case length, environmental dependencies (single/double OLT, special single board, 100G optical module, optical module/networking availability), and version bug blocking**.
- **Why the environment is the strongest constraint**: Just because the script is written does not mean it can be run. 100G optical modules, special single boards, and dual OLT networking are not always available—**the time spent waiting in line for the environment often exceeds the time spent writing scripts**. This is why "parallel application for the environment in advance" is a key action to improve efficiency.

- **Improvement methods**: reusing AW/SAW and common steps, parameterization/templating, AI-assisted first draft generation, parallel application for environments in advance, reasonable marking of failed use cases (cannot directly skip to cover defects), environment pooling.
- **"Reasonable Marking of Failed Use Cases" should be emphasized**: Use case failure may be an environmental problem or a real defect. **Skip = Hide the defect**, the correct approach is to mark the cause and follow up, rather than letting it disappear from the coverage.

- **Coverage**: Decompose test points (configuration surface, forwarding surface, exceptions, boundaries, reliability) from requirements/specifications, use case review and tracking coverage based on specification matrix; automated regression + manual exploration complement each other; use defects to infer missing use cases.
- **Why automation cannot pursue 100%**: Automation is suitable for **repetitive, determinable, fixed path** scenarios; exploratory testing (abnormal combinations, unconventional operations) is more effective based on human intuition. Therefore, "automated regression + manual exploration" complement each other, rather than choosing one or the other.
- **"Use defects to deduce missing use cases" is the most practical approach**: every time a defect occurs, ask "what kind of use case can catch it in advance", and then add this use case to automation - this is the way to truly increase coverage.

<a id="g11"></a>

## Group 11 Troubleshooting and Scenario Design

<a id="q78"></a>
### Q78. A certain computer room reported network jitter and instability. What is your troubleshooting idea?
**Appearances**: Baishan Yunyiyi Q4｜Beijing Huasan 2nd Noodle (extended)

**Answer in one sentence (say this first)**:
> "Don't rush to move the equipment. The first step is to quantify the word "jitter": whether it is packet loss, delay jitter, or throughput decline, and whether it affects one network segment or the entire network. The second step is to check from bottom to top by layer (physical layer → layer 2 → layer 3 → bearer and application). The third step is to segment by segment to locate the problem. Finally, capture the packet/check the counter to see if there have been recent changes."

**Reference Answer** (layered + from easy to difficult):

**Why this order? **
Because the characteristic of network problems is that "the lower you go, the cheaper, the more certain, and the easier it is to eliminate." The higher you go, the more expensive and vague it becomes. Check the physical layer and the second layer first because these two layers account for the highest proportion of problems and have a bunch of hard indicators (error packet count, optical power, MAC drift) that can be seen at a glance; check the upper-layer applications first, and often check for a long time to find out that the network cable is loose. Therefore, the essence of the troubleshooting sequence is "use the lowest cost information for the fastest elimination"**.

1. **Confirm the phenomenon and scope** (This step is most easily skipped, but the interviewer wants to hear it the most):
- Which services/network segments/time periods are affected? Is jitter **delay jitter, packet loss, or throughput degradation**? (The three reasons are completely different: packet loss depends on physical/layer 2, delay jitter depends on congestion and queues, and throughput decline depends on bandwidth and speed limit)
- Single point or global? Are there any changes (recent cutover/new services/loop risks)?
- Methods: `ping`/`mtr`/long-term packet loss statistics, streaming meter/dial measurement (packet loss rate, delay jitter, packet error CRC). **Don’t start guessing without data**.
2. **Physical/hardware layer**: Interface packet error (CRC/extra long/extra short/conflict), optical power (RX weak/overload), optical module/optical fiber/network cable, port negotiation (rate/duplex mismatch → half-duplex conflict), board/power supply/fan/temperature, high CPU (interruption/protocol packet impact).
3. **Layer 2**: **Loop/broadcast storm** (MAC drift, port traffic anomaly, STP topology changes/frequent TC), VLAN configuration, MAC aging anomaly, unknown unicast flooding, link aggregation member jitter/uneven hashing, MTU inconsistency.
4. **Layer 3**: routing protocol flapping (OSPF/BGP flap, neighbor reset, CPU), routing loop/suboptimal/asymmetric routing, ECMP path failure, ARP exception/gateway switching (VRRP preemption), ACL/policy mismatch, NAT session table full.
5. **Bearer and upper layer**: Bandwidth utilization/burst congestion (QoS queue packet loss, speed limit, queue starvation/buffer overflow), operator line packet loss (segmented ping/traceroute positioning hop), TCP retransmission/number of connections, server/application itself (CPU/GC, disk IO, network card queue/offload, DNS slow).
6. **Methods**: Segmented dial test (RTT/packet loss for each hop), mirror packet capture (look at retransmission/out-of-order/error packets), device logs/alarms, `display` statistical comparison before and after, interface counter growth rate, port mirroring/NetFlow; change backtracking; replacement method.

**Original interview performance**: Only answered three questions "Hardware → Loop → MAC Drift", lacking the methodology of "first quantify the scope, segment positioning, and capture packets".
> Review: The three answers are correct in themselves, but they are "three knowledge points" and not "a set of methods." The interviewer asked "Troubleshooting Ideas", and the real test is whether you can first define the problem, quantify it first, and then narrow down the scope step by step** - this is the most obvious dividing line between senior and junior.

<a id="q79"></a>
### Q79. How would you troubleshoot loops? What are the common phenomena of loops?
**Appearance**: Baishan Yunyan Q9, Q10

**Answer in one sentence (say this first)**:
> "The phenomenon of Layer 2 loops is very identifiable: Broadcast/unknown unicast frames surge to nearly line speed, switch CPU surges, MAC addresses repeatedly drift between multiple ports, STP TCs are frequent, and services are disrupted on a large scale. When troubleshooting, first look at logs and counters to locate suspicious ports, and then use the "segment isolation method" - shutdown/unplug wires one by one to see if the storm disappears - to narrow the scope to a specific wire."

**Reference answer**:

**Typical phenomena**:
1. **Broadcast Storm**: The number of broadcast/unknown unicast/multicast frames skyrockets (can approach line speed), and the switch CPU surges (protocol packets are interrupted/the gateway is unreachable).
> Intuition: A broadcast frame in the loop will be forwarded and copied infinitely. One copy will become two copies, and two copies will become four copies. Within a few hundred milliseconds, the forwarding capability and CPU of the entire switch can be consumed. Therefore, the performance of the loop is not "slow", but "the entire network is paralyzed almost immediately."
2. **MAC Flapping**: The same MAC is learned repeatedly across multiple ports, causing log alarms.
> Why drift: The same source MAC appears repeatedly from different directions of the loop, and the switch continuously rewrites the record of "which port this MAC is on" - this is the origin of the drift alarm, and it is also the fastest clue to locate the loop location.
3. **Exceptionally high port traffic/utilization** (incoming > outgoing or double high), massive packet loss, and sharp increase in latency.
4. **Large area of ​​business interruption**, login device lag, SSH disconnection, ping packet loss/large delay.
5. **STP topology changes frequently** (logs with many TC packets); ARP anomaly/gateway hijacking.

**Troubleshooting** (the order is also "cheap first, then expensive"):
1. Check the device logs/alarms for MAC drift and STP TC.
2. `display cpu-usage`, `display interface brief`/`display interface` Look for sudden traffic increases and wrong packets.
3. `display mac-address` Find the drifting MAC and locate the port.
4. Capture packets to see the proportion of broadcast storms (ARP requests, unknown unicast).
5. **Segmented Isolation Method**: Shutdown the suspicious port/unplug/disconnect the downlink in order to see if the storm disappears and narrow the scope (troubleshooting piece by piece).
> This is the most effective but "unsophisticated" method: **Dichotomy method of pulling out the line**. Pull out half of the lower link at a time. If the storm stops, it means that the loop is in this half. Divide it in half again and you can lock it in two or three times.
6. Check whether **STP/RSTP/MSTP** is enabled, whether the root bridge planning is reasonable, whether the edge port (edged-port) is incorrectly connected to the device, BPDU Protect, whether the port is added to the aggregation/whether trunk is missing and released.
7. Check **Outside the Layer 2/Layer 3 loop**: Routing loops (OSPF/BGP configuration/redistribution, policy routing pointing) will cause TTL exhaustion/packet loss. See `tracert` for loops and TTL exceeded at certain hops.
> Distinguish between two types of loops: Layer 2 loops rely on "frames without TTL" so they loop infinitely; Layer 3 loops rely on "IP has TTL" so data packets are dropped after dozens of hops, showing as packet loss rather than storm.

**Prevention**: STP + edge port BPDU protection, broadcast storm suppression (storm-control), loopback detection/Loopback Detection, standardized VLAN, stacking/M-LAG for redundancy; **The normal convergence of the three-layer routing protocol itself prevents loops**, and the problems mostly arise from static/redistribution/PBR/error redistribution.
> Why the three-layer protocol "prevents loops by itself" while the second layer relies on STP: OSPF/BGP have anti-loop mechanisms (SPF calculation, AS_PATH, split horizon), and the design assumes that the topology will have loops; while the second-layer forwarding is a simple logic of "forwarding as received" without any anti-loop field, so an external STP must be plugged in to logically disconnect the redundant link.

<a id="q80"></a>
### Q80. In what aspects will you troubleshoot hardware problems? Why do you want to check MTU?
**Appearance**: Baishan Yunyan Q5

**Answer in one sentence (say this first)**:
> "For hardware, go through the line "Optical/Electrical Interfaces and Cables → Ports and Boards → CPU/Memory → Power Supply Fan Temperature → Device Error Log → Active/Backup Switchover". As for MTU, it is not a hardware problem, but the symptoms are very similar to hardware - large packet loss, small packet communication, intermittent failure - so compare them together at the protocol configuration level, and do not include MTU in the hardware when answering questions. "

**Reference answer**:
- **Hardware Troubleshooting Checklist**:
- **Optical/electrical interfaces and cables**: optical module model/wavelength matching, RX/TX optical power, fiber jumpers, network cables, port indicators, CRC/error packet counting, duplex/rate negotiation.
- **Port/Board**: Port is broken, board alarm/reset, service port down.
- **CPU/Memory**: high usage, memory leak/failure, overload and packet loss.
- **Power/Fan/Temperature**: Alarm, overheating and frequency reduction.
- **Device hardware error log**: `display logbuffer`/`display device`, `display alarm`, `display alarm active`, transceiver information.
- **Dual machine/active/standby switchover**: Switching causes service jitter.
- **Optical module aging/temperature drift**.
- MTU originally belongs to the **protocol/configuration layer**, but will show intermittent blockage similar to "hardware packet loss"; because MTU inconsistency will cause "**large packets to be blocked but small packets to be connected**", protocols (OSPF card ExStart, ICMP Need Frag), and TCP to be stuck, so the jitter/service abnormality troubleshooting list must include MTU comparison (interface MTU at both ends, path MTU, ping with DF, packet capture to see large packets).
> Intuition: MTU is "the largest box that can be packed on this road." The size of the box with a hop in the middle is smaller than others, and the small box that happens to be smaller than it passes smoothly, and the large box is dismantled or discarded on the spot - so your ping gateway (64-byte packet) always works, but downloading large files or establishing OSPF neighbors is stuck. Symptoms are erratic, so it is most likely to be misdiagnosed as hardware.
- **Recommended answer order**: Phenomenon (packet loss/packet error/optical power) → Physical layer/board → CPU/device health → MTU/protocol configuration → packet capture; avoid classifying MTU as "hardware".
> The pitfall that the interviewer buried here is "Is the MTU a hardware problem?" The answer is hardware = the concept boundary is unclear; proactively explain "it belongs to the configuration layer, but the symptoms are like hardware, so check it after this step" = extra points.

<a id="q81"></a>
### Q81. The network in an old hotel is very slow. How to determine the problem and solve it?
**Appearance**: Baishan Yunyan Q14

**Answer in one sentence (say this first)**:
> "Quantify first and then segment: Split "slowness" into four separate measurements: bandwidth, delay, packet loss, and jitter. Measure at multiple times and at multiple locations, and separately for wired and wireless. Then locate according to the four segments of "Intranet → Exit → Wireless → DNS/Application". The most common reason for old hotels is the stacking of three things: shared egress bandwidth + 2.4G interference + 100M wired access."

**Reference answer**:
- **DIAGNOSIS**:
1. Speed ​​test/dial test (multiple time periods, multiple locations, wired vs. wireless, distinguishing insufficient bandwidth vs. high latency/packet loss).
> Why time periods: slow at 8pm, not slow during the day = egress bandwidth/concurrency issues; slow at any time = equipment or cabling bottleneck. This distinction can cut off half of the possibilities.
2. Check the export bandwidth signed with the operator (old hotel multi-shared bandwidth/commercial broadband/speed limit), peak concurrency count, and whether there are people downloading/P2P is full.
3. Wireless: AP number and location, 2.4G interference/channel congestion, signal strength/roaming, old AP only 802.11n, terminal concurrency and air interface utilization.
4. Wired/intranet: 100M access/Category 5 lines/old switch bottlenecks, loops, broadcast storms, DHCP/gateway performance, intranet P2P; `ping` Compare the gateway with the outside to determine whether the internal network or the egress is slow.
> Key action: Ping the gateway and ping the external network at the same time. The gateways all lose packets → the problem lies in the internal network; the gateways are stable but the external network loses → the problem lies in the egress or the operator. A command is divided into two parts.
5. The server/application/DNS is slow (resolution time and resources; use `nslookup`, `curl -w` to measure the delay in sections).
- **Solution (layered)**: Export capacity expansion/package replacement/multi-line load; **QoS/speed limit** Allocate bandwidth by room/user, limit P2P; wireless upgrade Gigabit/AC+AP unified management, reasonable deployment, 5G frequency band and channel planning, wired backhaul (avoid wireless relay); access to Gigabit switch/Category 5e or above cabling; guide 5GHz, guest isolation, authentication optimization; optimization DNS (local cache/acceleration); monitoring and operation and maintenance alarms; overall transformation (FTTH+PON/all-optical) when necessary.
- **Answer Highlights**: Explain clearly "First quantify (measure bandwidth/delay/packet loss/jitter separately), and then distinguish the four segments of intranet, egress, wireless, and DNS applications."
> The trap of this question is "directly prescribing" - just say "increase bandwidth, change AP". Bandwidth is not a panacea: if the bottleneck is 2.4G interference or 100M access, adding egress bandwidth is of no use at all. Only by positioning in sections first and then giving a plan will it look like you have done it on site.

<a id="q82"></a>
### Q82. How do you understand the job responsibilities of Apple’s NOC? What is the relationship between macOS and Linux? What would you do if you found an abnormality and were on duty 5 minutes before shift handover?
**Appearance**: Apple·NOC Side 2 Q1–Q4

**Answer in one sentence (say this first)**:
> "NOC is the 7×24 eyes and first responder: keeping an eye on the alarms of the network, servers, services and computer room environment, making preliminary judgments on grading, making necessary stop losses according to SOP, and then assigning/escalating the problem to the second line or manufacturer, following up on the closed loop, and making records and handovers. I summarize the principle into three sentences: don't let go, don't overstep your authority, and don't delay."

**Reference answer**:
- **NOC Responsibilities Understanding**: 7×24 centralized monitoring (network/server/service/computer room environment), alarm reception and preliminary classification, necessary stop loss actions (according to SOP Restart/switch/isolate), **dispatch/upgrade** to second-line/manufacturer, **cross-team communication**, record work orders, follow up closed loop, shift handover, change cooperation, regular reports and reviews; require shifts (including night shifts), pressure resistance, process awareness; "**Don't let go, don't exceed authority, don't delay**".
> The subtext of three words: "Don't let go" = don't ignore any alarm; "Don't exceed authority" = NOC's front-line authority is limited, you should not change configurations/restart core equipment by yourself, everything must follow SOP; "Don't delay" = upgrade when you are unsure, don't carry it yourself.
- **macOS and Linux**: The macOS kernel is **Darwin (XNU = Mach + BSD)**, derived from **Unix (BSD)**, and passed POSIX certification; the terminal, Shell, and command line tools (ls/grep/ssh) are **highly versatile** with Linux; but the system service management (launchd vs systemd), file system, software package/driver ecology are different; Apple Silicon (M series ARM architecture) has excellent energy efficiency, and iCloud data center can run on a large scale Linux/self-developed chips (macOS is for terminals, and servers are mostly Linux). For NOC: **Linux commands are the core, macOS can operate and basic troubleshooting is enough**.
> Remember in one sentence: macOS and Linux are "cousins" - the same Unix ancestor, so the command line feels almost the same; but the service management (launchd vs systemd) and software installation methods are completely different.
- **Abnormality is discovered 5 minutes before shift handover**: Do not pretend not to see it, do not handle it without permission → **Report first** (shift leader/second line/according to the upgrade matrix), **implement SOP immediately Preliminary judgment and stop loss** (confirm the impact area: single user/region/global); **handover the abnormality to the successor completely during handover** (phenomenon, timeline, operations done, current status, unfinished items, whether the alarm has been placed) and **continue to follow up until someone takes over**, and do not "leave when the point is reached"; delay the handover when necessary.
> This question tests **professional integrity**. Three wrong answers: ① Pretend not to see it (conceal it); ② Secretly change the configuration yourself (overstepping authority); ③ Leave it to the successor and leave (not closing the loop). The correct answer is "report + stop loss according to SOP + complete handover + follow up until someone takes over."
- **Value Statement**: Safety and compliance, customer experience, honest reporting without concealment, record keeping; English self-introduction/English-speaking challenge preparation STAR.
- **Data Compliance**: **Cloud Guizhou** is a state-owned enterprise (Guizhou Provincial State-owned Assets Supervision and Administration Commission/related parties + Cloud Guizhou Big Data Group) and is the sole operator of iCloud in China; in accordance with the requirements of the "Cybersecurity Law", "Data Security Law", "Personal Information Protection Law" and other requirements, **Chinese citizens' personal information/data is stored domestically and not exported** (iCloud China data is stored in China); understand the significance of "data localization + security compliance" for multinational technology companies.
> The interviewer’s question is not to test the legal provisions, but to test whether you realize that data has boundaries. Multinational companies must comply with local data sovereignty requirements in different countries. This is a hard constraint on architecture design and operation and maintenance processes.

<a id="q83"></a>
### Q83. Tell me about the most complex/successful project or experiment you have ever done (STAR ​​full expression)?
**Appearances**: Nanjing Ruihai Q2 | iSoftStone Q1 | iSoftStone third Q4, Q5 | H3C after-sales outsourcing Q1 | Baishan Cloud second Q1 | Cloud Aibo/Others |

**Answer in one sentence (say this first)**:
> "I use STAR to explain: first explain the background and scale, and then explain which part I am responsible for, and then press "Design → Configuration → Verification → Troubleshooting" to talk about what I did specifically and what pitfalls I encountered. Finally, I use numbers to describe the results, and add a sentence about how I would change it if I redo it."

**Reference answer (general structure + two available materials)**:

**STAR Speech Skeleton (can be spoken directly)**:
1. **S Background** (how large-scale/why it is done): Explain the scene, scale, and why it is done in one sentence.
2. **Task Responsibilities** (Which part am I responsible for): Clearly say "I am responsible for X" instead of "We did it".
3. **A Action** (step by step: planning and design → configuration → verification → troubleshooting, focusing on technical points): This is the main body, accounting for 60% of the time.
4. **R results** (digitalization: several devices, several areas, what was passed, how long, what was learned): there must be numbers.
5. **Reflection**: Say "If I had to do it over again, I would...", proactively give the interviewer an opportunity to ask questions.

- **Material 1: OSPF multi-area hybrid routing experiment (most commonly used)**: EVE-NG 5 routers; topology: Area 0 backbone + non-backbone + NSSA; technical points: multi-area division and ABR, virtual link connection to non-backbone, external route redistribution, ACL/route-policy/distribute-list filtering, LSA observation (1/2/3/4/5/7 class), troubleshooting (neighbors cannot get up, route filtering direction); results: routes in each area are interoperable as designed, abnormal routes are filtered, and understanding of LSDB/SPF is deepened. **Limitations**: No real machine, no production traffic.
- **Material 2: OLT automated testing at work (updated and harder)**: Background Huawei outsourced OLT testing, using the Python automation framework (AW/SAW) to issue configurations for features such as QoS speed limit/traffic templates, verify specification boundaries (512 upper limit), check return values ​​and board status; Results: The script was completed and reused, and defects (General Error) were raised; Difficulties: The new team had no reference documents, many environmental dependencies, and the AI ​​script required manual inspection.
> Material 2 is more valuable than Material 1 because it is **real equipment + real delivery + someone to reuse**. If you can speak both, give priority to Material 2 and use Material 1 as a supplement.

**Don’t say that (minefield)**:
- "I've done a lot of experiments" and "it went pretty smoothly" - without details, it's like not saying anything.
- "We" throughout - the interviewer cannot hear what you personally did.
- Only talk about successes and not about pitfalls - projects without troubleshooting details sound like plagiarism.
- Actively magnify limitations ("They are all simulators, boring") - limitations can be mentioned, but they must be placed after the results, and followed by the sentence "So I am making up for XXX".

**An in-depth digging point that must be prepared**: a **specific technical details** and **troubleshooting screenshot details** (where the error/status card is and what has been changed). For example, "OSPF neighbor is stuck in ExStart because the MTU at both ends is inconsistent. Change it to consistent and then go to Full" - this sentence is more convincing than the ten sentences "Multiple zones are configured."

**Reflection material (often pursued by the interviewer)**: "If I had to do it again, I would learn more manufacturers' practices in advance, document the experiments, and not just stay in the simulator."

<a id="q84"></a>
### Q84. What is your graduation project? Technology stack, implemented functions, table structure, the most complex query, and technical difficulties?
**Appearance**: iSoftStone 2nd page Q5, Q6 | iSoftStone 3rd page Q7 | Nanjing Ruihai 2nd page Q9, Q10 | iSoftStone 3rd page Q4

**Answer in one sentence (say this first)**:
> "It is a student check-in/attendance management APP: Android (Java) front-end + Spring Boot back-end + MySQL, about 2000-3000 lines of code, 2-3 weeks to complete, and supports four check-in methods: GPS, WiFi, Bluetooth, and face recognition. The most difficult part is face recognition. I used an open source facial feature extraction project to convert the photos into feature vectors for comparison."

**Reference answer**:
- **Project**: Student punch-in/attendance management APP. Front-end **Android (Java, Android Studio)**; back-end **Java + Spring Boot** (HTTP/JSON REST interface, running locally on the computer); database **MySQL**; the code volume is about **2000–3000 lines**, the development cycle is 2–3 weeks, and AI (Claude, etc.) is used to assist in generating part of the code.
- **Roles and functions**: divided into two identities: **teacher/student**; teacher releases tasks/checks student check-in status; student check-in supports **GPS, WiFi, Bluetooth, face recognition** four ways; statistics and query.
- **Table structure**: about 3 tables - **personnel table** (user: id, name, account, password, role teacher/student), **task table** (task: id, teacher id, task name, time/location requirements, deadline), **check-in record table** (checkin: id, student id, task id, time, check-in method, location/device information, status); foreign key association.
> Memory method: The three tables are "who / what to do / whether to do it or not", strung together with IDs - this is the most basic skeleton of all business systems.
- **The most complex query**: Task table **JOIN punch-in table JOIN personnel table**, by task/student **GROUP BY** Count the number of punch-ins, un-check-in list, filter by time range (reduced to multi-table association + aggregation); two SQL example ideas (`SELECT t.title, COUNT(c.id) FROM task t LEFT JOIN checkin c ON c.task_id=t.id GROUP BY t.id`).
> Why use LEFT JOIN instead of JOIN: To count the "number of people who clocked in", you must keep the tasks that have not been clocked in (otherwise, the tasks that no one has clocked in will disappear directly); if you want to check the "unchecked list", you must use LEFT JOIN to find the record of `c.id IS NULL`. This is the real point of this question.
- **Difficulties**: ① Integration of four check-in methods, especially **Face recognition** directly uses **Face AI Lab open source project** to convert static face pictures into features (such as 1024 dimensions) for comparison; ② Bluetooth/WiFi positioning/check-in; ③ Front-end and back-end joint debugging, Android and HTTP interface debugging; **Difficulties don't answer "no difficulty"** (the original interview has no difficulty, it is a point loss)→ You can choose to talk about "Face recognition model integration and compatibility/network request and local service joint debugging"; honestly speaking, the proportion of AI assistance is high.
> Minefield: Saying "there are no difficulties" is equivalent to saying "I didn't do anything". Even if the project is simple, there is still one point that stuck with me for the longest time. For example, "Android was denied access to the computer IP during local service joint debugging, so I changed the network permission configuration."
- **Java basics to know**: object-oriented, collections, exceptions, Maven/Gradle, Spring Boot annotations (@RestController/@RequestMapping), JDBC/MyBatis; Android’s four major components (Activity/Service/BroadcastReceiver/ContentProvider), Intent.
- **Reflection**: As a network position, the focus of the resume is still CCIE/network skills; the completion is used to prove the basics of programming.
> Positioning needs to be correct: The interviewer asked Bi She not to recruit you to do Android, but to confirm "whether you can write code and run a system from scratch." After finishing speaking, remember to bring the topic back to the network: "This project allows me to transfer my experience in packet capture and interface joint debugging to network automation."

<a id="q85"></a>
### Q85. What open source projects have you studied? Tell us about the technical details (Face AI Lab)?
**Appearance**: Baishan Yun Ermen Q3

**Answer in one sentence (say this first)**:
> "It is an open source project for face recognition called Face AI Lab (InsightFace Ecosystem), which is used in the check-in function of the graduation project. The process is four steps: detecting faces → aligning and cropping → extracting feature vectors → comparing the similarity with the features in the library. What I do is to deploy the model, connect to Android and server interfaces, and adjust the comparison threshold."

**Reference answer**:
- **Project**: **Face AI Lab** (face recognition open source project/InsightFace and other ecology), used for face check-in for graduation project.
- **Principle process**: ① Detect face area (MTCNN/RetinaFace, etc.) → ② Align/crop → ③ Extract **feature vector (embedding, such as 1024/512 dimensions)** → ④ Do **similarity comparison (cosine similarity/Euclidean distance)** with the features in the library, and use the threshold to determine the same person.
> Intuition: Instead of comparing the pictures themselves, the face is compressed into a series of numbers (vectors). The closer the two vectors are in direction, the more similar they are to the same person. This makes the comparison faster (a few KB instead of a few MB) and allows for flexible adjustment of stringency using a threshold.
- **What I did**: Deploy the model/reference library → Take pictures and collect images → Register the facial feature library → Extract features for comparison when checking in → Connect to Android and server interface; adjust the threshold (tradeoff between false recognition rate vs. rejection rate).
> The threshold must be mentioned proactively: lower the threshold → you will recognize the wrong person (the misrecognition rate will increase); raise the threshold → you will not be able to get in (the rejection rate will increase). This is a common trade-off for all biometrics, and saying it makes it look like you really paid attention.
- **Bonus points for details**: Explain the advantages of "feature vector comparison vs direct image comparison" (lightweight, thresholdable), lack of live body detection (photos can be attacked) and improvements, model CPU/inference constraints.
- **If asked "How deep"**: Tell the truth about open source code integration and unmodified model training; just be able to explain the principles and limitations clearly.
> Minefield: Call "database integration" as "training model". As long as the interviewer asks "What is the loss function used?", it will be revealed, and it will be more harmful than admitting that it is shallow - integrity is the bottom line.

<a id="q86"></a>
### Q86. In English, introduce the biggest challenge/solution process/review (STAR) you encountered in your work?
**Appearance**: Apple·NOC 2nd Q3｜Amazon 1st Q8 (English communication)

**Answer in one sentence (say this first)**:
> "Give the conclusion first, and then speak in four steps: First / Then / After / What I learned. Slow down and pause after finishing a sentence. You will get higher scores than speaking quickly but vaguely."

**Reference answer (English short version, 60–90 seconds)**:
> "The biggest challenge I faced was setting up the development environment for our Python automation project when I joined the team. It was a brand-new team, and there was little documentation. I needed to configure several internal tools, accounts, and test environments to run test scripts on OLT devices. I searched the company's internal website, asked senior colleagues for help, and tried step by step with small tests. After about three days, I completed the setup on my own and ran my first script successfully. I documented the steps so that other new team members could set it up faster. This experience taught me that when there is no guidance, I should break the problem into small parts, test each step, and share what I learn with the team."

**Why this paragraph is useful**: The structure is complete (S The new team has no documents → T Set up the environment → A Check the intranet/ask colleagues/verify in small steps → R Complete it in three days + write the document → reflect on the small steps and be willing to share), and **"write the document for future generations" is a strong bonus** - NOC and operation and maintenance positions value this kind of reusability awareness the most.

- **Common expressions**: The biggest challenge was… / I was responsible for… / First, I… Then… / After …, I finally… / What I learned is that… / If I did it again, I would…
- **Preparation**: Memorize Self-introduction and this STAR story; prepare technical vocabulary (automation test, script, environment, configure, tool, documentation, colleague, troubleshoot, root cause); pronounce clearly and slowly; speak English truthfully, as usual, but finish speaking.
> Minefields: ① I don’t dare to speak because I generally don’t dare to speak—silence will reduce points more than accent; ② Memorize it quickly like reading a manuscript, and proper pauses will make it appear natural; ③ The wording is too difficult and will lead to stuck, simple sentences + clear logic is the best solution.

<a id="q87"></a>
### Q87. You have only done experiments on the simulator and have never touched a real machine. How do you answer? Do you know the new H3C product line?
**Appearance**: iSoftStone first side Q1, Q2 | H3C after-sales outsourcing Q1 | H3C test second side Q? | Beijing H3C second side Q2 | Shenzhen CA first side Q1 | Nanjing Ruihai second side Q11

**Answer in one sentence (say this first)**:
> "Let me tell the truth: The routing and switching experiments were done on the EVE-NG/HCL simulator. I have no experience in operating production equipment, but I know the differences between the simulator and the real machine (optical module compatibility, version command differences, configuration persistence, active and backup switching). At the same time, I have been exposed to real OLT equipment and automated testing in Huawei outsourcing. This is practical equipment experience that can be transferred."

**Reference answer**:
- **True statement**: "Currently, I am completing OSPF, BGP, multicast, VLAN and other experiments on **EVE-NG/HCL simulator**. I have no experience in operating real production equipment; but I understand the difference between simulator and real machine - real machine pays more attention to **interface module/optical module compatibility, cables, version command differences, configuration persistence and active/standby switching**; after joining the job, I can get started with real machine/laboratory equipment as soon as possible according to the documentation." + Currently studying/preparing for H3C certification or experiments.
> The key is to **proactively tell the difference**. There's no shame in admitting that you don't have a real machine, but if you can explain clearly "what pitfalls a real machine has compared to a simulator", the interviewer will know that you are knowledgeable and just lack the opportunity, not that you have never seen the equipment.
- **Those who have already practiced it tell the truth**: Working in Huawei outsourcing, exposed to **OLT (MA5800)** test environment/equipment, Python automation, flowmeter, single board/optical module, etc. - This is real equipment practical experience (although it is not a router).
> This sentence is the winner of this answer: immediately replace "I have no real machine experience" with "But I have another kind of real machine experience." OLT is an access network device, in the form of a chassis + single board + optical module, and is consistent with the operation and maintenance logic of the router.
- **H3C (New H3C) Product Line (at least remember)**:
- Routers: MSR series access/branch, SR6600/CR16000 high-end routing.
- Switch: S5500/S6800/S7500/S12500, etc.
- Operating System: **Comware (Comware V5/V7)**.
- Wireless: AC/AP.
- Security: F1000/F5000 firewall, SecPath series.
- Tools and platforms: **HCL Simulator**, **iMC Network Management/U-Center**, hyper-converged UIS.
- Solutions: **SDN/AD-Campus, AD-DC, AD-WAN solutions**.
- Others: Carrier-grade CR/NR series, Cloudnet.
- The company is positioned as a "leader in digital solutions" for operators/government and enterprises/wireless/cloud and encore.
- **H3C after-sales/second-line remote technical support** is characterized by answering 400 hotline/work orders, remote positioning, reproducing problems, and upgrading to R&D according to SOP; it will involve **document review, packet capture, log collection, and version compatibility query**.
> Memorization skills: Memorize the seven categories of "Routing/Switching/System Comware/Wireless/Security/Network Management and Simulator/SDN Solution". It is enough to remember one model for each category. Don't memorize it all. Memorizing it will make it look like you've memorized it all.
- **Interview Expression**: Don’t make up for areas you haven’t touched (H3C real machines), express “willingness to learn + existing transferable experience (protocol principles + testing/troubleshooting methods)”.
> Minefield: Hard-coded "I have configured XX on H3C equipment". This kind of lie will collapse after just two sentences, and the cost is far greater than admitting that it has never been touched.

<a id="q88"></a>
### Q88. What should I do if I am asked about CAR, WRR, two-speed three-color barrel (or other unfamiliar technologies) on my resume?
**Appearance**: H3C test side Q4 | H3C test side 2 Q21

**Answer in one sentence (say this first)**:
> "The first principle is to go through every word on your resume before the interview, and delete any unfamiliar words. The second principle is to be honest and say, 'I understand the concept but the principle is not solid enough. I will explain the concept as I understand it, and go back and make up for it.' Don't make it up or pass the blame, and then use what you have really done to win back trust."

**Reference answer**:
- **Original on-site lessons**: The resume was modified by AI to add words such as "CAR, WRR, two-speed three-color barrel". The interviewer asked questions one by one (PQ vs WRR, two-speed three-color barrel determination, whether the CAR has been tested), and the candidate answered "Unclear/It is an AI-modified resume", which seriously lost points and exposed **false resume + integrity risk**.
> Why is this answer fatal: "It was changed by AI" is equivalent to admitting that the resume has not been reviewed by oneself - what the interviewer hears is not "I don't understand this technology", but "This resume is not trustworthy".
- **Correct Strategy**:
1. **Immediately understand every technical term on the resume and be able to cite actual use cases** (not just memorize the definition) - self-check word by word before the interview (Doc2 of this project is the checklist); delete if you are not familiar with it, and read it through by yourself after the AI ​​correction.
> Self-examination criteria: Can you explain the principle clearly in one sentence + give a scenario you have used. If you cannot answer both questions, delete them from your resume.
2. If you have been asked, you will not: **Don’t lie, don’t shirk the blame** - "I understand the concept of this word/have written relevant scripts, but the principle level is not solid enough for me. I will say it based on my understanding...I will make it up when I go back."; Do not make up nonsense (such as saying WRR as "strict priority").
3. Talk about "what you have done" to the point where you can prove it yourself (QoS projects, LACP scripts, OSPF experiments), and use real details to win back trust.
- **One sentence**: **Every word on your resume is a question you have asked yourself. You must either explain it thoroughly or delete it. **

<a id="q89"></a>
### Q89. How to answer the interviewer’s question “Do you have any questions”/job requirements?
**Occurrences**: Multiple interviews with rhetorical questions (comprehensive)

**Answer in one sentence (say this first)**:
> "This is an opportunity to score extra points. Don't give up. Ask one or two questions about the direction of technical growth - such as which devices and protocols are most commonly encountered daily, the team's biggest technical challenges at present, and how to train new people. This can not only show how serious you are about the position, but also help you judge whether the team is suitable for you."

**Reference answer**:
- Questions that can be asked regarding the development direction of technology: ① What equipment/protocols/scenarios does this position most often come into contact with on a daily basis? ② What is the team’s biggest technical challenge or how to train new people? ③ Which manufacturers' equipment and automation/SDN systems are involved? ④ Follow-up technical interviews/project practice arrangements?
> Questioning method: Ask ② and ① first. "The biggest technical challenge" will make the interviewer start talking, and you will hear the real pain points of this position by the way; and after he talks, you can also add "I have encountered a similar situation in XX before", which is equivalent to adding another self-recommendation.
- It is not appropriate to ask: salary/overtime/can you not stay on site/can you transfer to another position (avoid in the first interview); avoid "I don't have any problems".
> Minefield: "No problem" equals "I'm not interested in this position." It's not that you can't ask about salary, overtime, and residency. You should leave it until the HR interview or after you get your interest. Asking about it at the first interview will make the interviewer worry that your focus is on comfort rather than technology.
- Job matching skills (for outsourcing/technical support/testing): Highlight "solid protocol foundation (passed the CCIE written test) + real project experience in OLT automated testing + willingness to travel/resident/shift work + quick learning", and transform "no real machine experience" into "quick learning, and have done equipment testing".
> Formula: Translate shortcomings into positive abilities. "No real device experience" → "I have done real device testing and learn quickly" - the same thing, depending on which label you use.

---

<a id="appendix"></a>
## Attachment: List of frequently missed points in the answers (go over it 10 minutes before the exam)

1. OSPF status: **Down→Init→2-Way→ExStart→Exchange→Loading→Full** (don’t miss Loading; 2-Way selects DR/BDR, ExStart selects master-slave).
> Why it’s easy to make a mistake: Just memorize Exchange and jump to Full. Loading is real - after the database digest is exchanged, the missing LSA must be requested. Only when Loading is completed can it be said that "database synchronization is completed".
2. OSPF stuck location: **Init=One-way/Authentication/Area/Hello Parameters**; **ExStart/Exchange=MTU or Router-ID**; **2-Way=DR/Multicast**.
> Mental model: Whichever step you are stuck on means that the "things to be negotiated at this step" are not correct. Init requires Hello parameters, ExStart requires MTU and master-slave, and 2-Way reflects DR election and multicast reachability.
3. OSPF mask = **anti-mask (wildcard)**; BGP mask = **normal mask and requires the routing table to exist accurately**.
> Why it’s easy to get confused if you write it backwards: OSPF’s `network` means “declaring which interfaces are participating” and uses wildcards; BGP’s `network` means “declaring a certain route”, so it must be exactly the same as the one in the routing table. The purpose is different, the writing method is different.
4. **LSA**: 1 router, 2 network (DR), 3 inter-area (ABR), 4 ASBR location (ABR), 5 external (ASBR), 7 NSSA internal (ABR does 7→5); **P2P does not have Type2**; **NSSA does not filter Type3, Totally NSSA only filters**.
> Mental model: Type1/2 describes the topology within the area, Type3/4 is the "cross-area summary" sent by the ABR, and Type5/7 is the external route. Type2 can only be generated by the DR, so there is no one on the P2P link - P2P does not need to elect a DR at all.
5. BGP: **TCP 179**, message **Open/Keepalive/Update/Notification**, **no Hello**; status Idle→Connect→Active→OpenSent→OpenConfirm→Established.
> Why there is no Hello: Because BGP runs on TCP, TCP's own three-way handshake is responsible for "how are you", and BGP only needs to send Open after the connection is established. So "BGP has Hello messages" is a typical wrong answer.
6. IBGP **Split Horizon**; RR uses **Originator-ID + Cluster-ID** to prevent loops; IBGP defaults to the next hop unchanged and requires **next-hop-self**.
> Why does IBGP require additional loop prevention: IBGP does not change the AS_PATH (the source and destination are in the same AS), and there is no anti-loop mark on the path, so the rule "do not pass the route learned by IBGP to IBGP" is used to prevent loops - the cost is full interconnection or the need to go to RR.
7. Routing selection: **PrefVal/Weight > Local_Pref > Local origin > AS_PATH short > Origin(IGP<EGP<?) > MED small > EBGP > IBGP > to the next hop IGP cost**; **MEDs from different neighbor ASs are not compared by default**; **Equality requires consistent attributes + open multipath/as-path multipath-relax**.
> Memory skills: The attributes that are higher up are more "subjective/strategic" (local preference determines which exit to take), and the attributes farther back are more "objective/metric" (the overhead is smaller). MED is only compared within the same neighbor AS to prevent the internal indicators of one AS from interfering with the routing selection of another AS.
8. **Unknown unicast floods in the VLAN (not ARP)**; the switch learns the source MAC on the **incoming interface**; the switch does not change the IP/MAC, only changes the VLAN tag.
> Why it's wrong: Many people confuse "unknown unicast flooding" with ARP. The former is the behavior of the switch itself (flooding if the MAC table cannot be found), and the latter is the protocol behavior of the host looking for the MAC.
9. Cross-network segment: **IP remains unchanged, MAC is rewritten hop-by-hop, TTL is -1**; **return route** must be present; the first message after clearing ARP is **ARP Request broadcast**.
> Mental model: IP is the "final address" and remains unchanged all the way; MAC is the "address of the next stop" and changes every hop. When ping fails, first suspect the return route, because the outbound route may be carried by the default route, but the return route has no route and is lost directly.
10. **Single-arm routing (router sub-interface + trunk) ≠ SVI (switch VLANIF)**; Layer 3 forwarding judgment depends on "whether the destination MAC is the Layer 3 interface of this device."
> One sentence distinction: One-arm routing means "one router uses one trunk to do all VLAN work", while SVI means "the switch itself has a VLANIF interface as a gateway." To determine whether a device will perform Layer 3 forwarding, just look at whether the destination MAC is its Layer 3 interface.
11. **Trunk only has PVID untagged, and the rest are tagged; Access receives untagged/sends tags; Hybrid can be customized**; **Only the Ethernet broadcast link has DR and Type2**.
> Mental model: Tag is "the ID card of which VLAN this frame belongs to." Trunk frames with only one VLAN do not carry an ID card (PVID), because the peer only needs to process one VLAN without additional stripping of labels; Hybrid allows you to decide whether to carry it or not.
12. **Link aggregation/LACP**: LACPDU looks at the **Synchronization bit**; passive cannot be established at both ends; **Selected only if the **rate/duplex/VLAN/MTU/mode are consistent**.
> Why passive on both ends does not work: LACP requires at least one end to actively send messages. If both ends "only listen but do not speak", the handshake will never succeed. This is the same reason that STP ports with `passive` on both ends cannot learn neighbors.
13. **VRRP** Master/Backup, virtual MAC `0000-5E00-01xx`; **HSRP** Active/Standby does not preempt by default; **GLBP** AVG+multiple AVFs can load share.
> Mental model: All three are gateway redundancies. The difference lies in "who will be responsible" and "can they be used at the same time". VRRP/HSRP is active and backup (only one is forwarding), and GLBP allows multiple devices to forward at the same time (AVG assigns virtual MACs to multiple AVFs), so it can load-share.
14. **STP BPDU**: Configuration BPDU, TCN BPDU, RST/MST BPDU; **TC flag triggers rapid aging of MAC table**; RSTP port status Discarding/Learning/Forwarding.
> Why TC is needed: The topology has changed, and the entries in the old MAC table pointing to the expired port will always mislead forwarding, so the switch uses TC messages to notify everyone to "temporarily shorten the aging time of the MAC table" and learn again.
15. DHCP **DORA** (Discover/Offer/Request/ACK) + NAK; the relay changes broadcast to unicast and writes **giaddr**; **Option 82**; UDP **67/68**.
> Mental model: DORA is "broadcast to find DHCP → server quotation → client confirms who to choose → server officially releases." The giaddr of the relay is to "tell the server which network segment the client is on", otherwise the server cannot select an address from the correct address pool.
16. Policy routing **PBR** (data plane, takes precedence over routing table) ≠ routing policy **Route-Policy** (control plane attribute change/filtering) ≠ static routing (table lookup based on purpose).
> One sentence to distinguish: PBR manages "where this data packet goes" (the export can be determined based on source address, protocol, and port); Route-Policy manages "whether this route can be sent and what attributes it will carry when sent." One is the forwarding level and the other is the routing information level.
17. ACL: Huawei basic 2000-2999 (source IP only), advanced 3000-3999; Cisco standard 1-99, extended 100-199; Huawei defaults to permit at the end, and Cisco implicitly denies any.
> Why it’s wrong: The two default actions are opposite. Cisco didn’t write the rules = all rejections (so add `permit ip any any` at the end), Huawei didn’t write the rules = all permissions (so be careful not to expect it to tell the truth).
18. **MTU too large** (VXLAN +50, GRE +24) → Fragmentation/packet loss/OSPF card ExStart/Exchange; `ping -f -l 1472` detection.
> Mental model: Encapsulation is to put a shell on the data packet, and the shell has thickness. VXLAN sets 50 bytes and GRE sets 24 bytes, so the payload that can be loaded on the inner layer becomes less - if the MTU in the middle path is not enough, packets will be depackaged or lost. `1472 + 28（IP+ICMP 头）= 1500`, add `-f` to disable fragmentation, just for pathfinding.
19. **QoS**: Classification marking, supervision CAR, queue scheduling PQ/WRR/SP+WRR, congestion avoidance WRED; **trTCM first P then C: P is not enough red, C is not enough yellow, both are green enough**.
> Mental model: CAR is the rate limiter of "drop/downgrade when overspeeding", WRR/PQ is the scheduler of "who goes first when queuing", and WRED is "throw away part of the queue in advance when the queue is almost full" to avoid the overall avalanche. The judgment order of trTCM is fixed: first look at the peak bucket P (whether it is bursty enough), and then look at the commitment bucket C.
20. **Spine-Leaf** serves **east-west** traffic, Layer 3 routing + **ECMP**, no STP blocking, and Overlay uses **VXLAN (VNI 24bit, UDP 4789) + EVPN**.
> Why not use STP: STP will block redundant links and waste bandwidth; Spine-Leaf relies on ECMP to spread traffic to multiple equal-cost paths, and all links will be available. VNI 24bit means that the tenant isolation space is on the order of 16 million, which is enough for many tenants.
21. **RAID**: 0 stripe without redundancy; 1 mirror; 5 single parity (N-1, one failure can be recovered); 6 double parity (N-2, two failures can be recovered); 10 mirror + stripe (N/2); **RAID is not a backup**.
> Why RAID is not a backup: RAID protects against "physical hard drive failure" but cannot protect against "accidental deletion, ransomware viruses, and fires". All copies of deleted files in RAID are lost together, so separate backups must be made.
22. **Virtualization**: Type1 bare metal (ESXi/KVM), Type2 host type (Workstation/VirtualBox).
> One sentence distinction: Type1 is installed on the physical machine (there is no operating system underneath), and Type2 is installed on the existing system. Type1 is closer to production, and Type2 is suitable for doing experiments on your own computer - EVE-NG/HCL belongs to the latter.
23. **NSSA/Stub**, **MP-BGP VPNv4 + VRF + RD + RT + double-layer label** (inner VPN label + outer LSP label).
> Mental model: MPLS VPN uses two layers of labels so that "the outer layer sends the packet to the correct PE, and the inner layer lets the PE know which VRF to enter." RD is responsible for ensuring that the same network segments of different customers do not conflict in the routing table, and RT is responsible for controlling who can receive this route.
24. **Multicast**: IGMP (Host-Router Member Management, v1/v2/v3), PIM-SM (RP, RPT (*,G) → SPT (S,G), RPF check); **ping cannot replace multicast testing** (need to simulate IGMP joining + multicast source streaming).
> Why ping cannot measure multicast: Ping is point-to-point ICMP, and multicast requires "a receiver to send IGMP to join first" to have a forwarding path. Therefore, when testing multicast, both ends must cooperate - while the multicast stream is playing, a host joins the group.
25. Troubleshooting tips: **Quantify the phenomenon/scope first → Layer (Physical - Layer 2 - Layer 3 - Application) → Segmented positioning → Capture packets/read logs/read counters → Trace back changes → Verify closed loop**.
> This is the skeleton of the entire set of troubleshooting questions and the answer to question Q78. There is only one logic behind the sequence: **Each step reduces the hypothesis space, and the cheapest and most certain possibilities are eliminated first**. The last link, "verification closed loop", is most often forgotten - be sure to retest after making changes and confirm that alarms will no longer occur.
26. All technologies written on your resume (CAR, WRR, two-speed three-color bucket, QoS, LACP, Python, etc.) must be able to explain the principles + your own actual use cases; delete them if you are not familiar with them. Don’t let AI change your resume and you will not read it.
> Mental model: Every word on the resume is an entry point for "the interviewer will inevitably ask questions." If you are not good at writing, it is equivalent to arranging a question for yourself that will definitely lose points - so you can either explain it thoroughly or delete it, there is no third option.

> **Usage Suggestions**: This summary is used for "checking questions + memorizing answers"; the accompanying "Quick Preparation Before Interview (Intensive Lecture on Knowledge Points)" is used to systematically go through the knowledge points 1-2 hours before the exam.
