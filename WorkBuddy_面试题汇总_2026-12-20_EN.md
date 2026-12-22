# Summary of network engineer interview questions (including reference answers)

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

---

<a id="g1"></a>
## Group 1 Network Basics and Forwarding Principles

<a id="q1"></a>
### Q1. Which layers are the OSI seven-layer model and the TCP/IP model? What are the functions and typical protocols of each layer?
**Appearance**: iSoftStone three sides Q2, Q3

**Reference answer**:
- **OSI seven layers (bottom-up)**: Physical layer → Data link layer → Network layer → Transport layer → Session layer → Presentation layer → Application layer.
1. Physical layer: Bit stream transmission, specifying electrical/mechanical/functional characteristics (medium, encoding, interface).
2. Data link layer: Framing, MAC addressing, error detection, media access control (Ethernet, PPP, HDLC, VLAN/802.1Q, STP).
3. Network layer: logical addressing and routing forwarding (IP, ICMP, OSPF, IS-IS, BGP, IPsec, IGMP, PIM).
4. Transport layer: end-to-end communication, port multiplexing, reliable/unreliable transmission (TCP, UDP).
5. Session layer: establishing/managing/terminating sessions and synchronization points.
6. Presentation layer: data format conversion, encryption/decryption, compression (ASCII, JPEG, SSL encryption are segmented in this layer).
7. Application layer: Provide network services (HTTP, DNS, FTP, SMTP, Telnet, SSH) to users.
- **TCP/IP four layers**: Network interface layer (physical + link) → Internet layer (IP) → Transport layer (TCP/UDP) → Application layer (session + presentation + application).
- **Five layers for teaching**: physical layer, data link layer, network layer, transport layer, and application layer.
- **Error-prone points**: The core protocol of the network layer is IP/ICMP/routing protocol; **TCP/UDP belongs to the transport layer**, OSPF is directly encapsulated in IP (protocol number 89), BGP is encapsulated in TCP (179), and RIP is encapsulated in UDP (520).

<a id="q2"></a>
### Q2. Which IP addresses cannot be used as public network addresses? (Private address and special address)
**Occurrence**: Cloud Aibo written test Q2

**Reference answer**:
- **RFC1918 private address** (only available on the intranet, not routable on the public network):
- `10.0.0.0/8` (10.0.0.0 – 10.255.255.255)
- `172.16.0.0/12` (**172.16.0.0 – 172.31.255.255**, not 172.x, all private networks)
  - `192.168.0.0/16`
- **Other special addresses**: `127.0.0.0/8` loopback; `169.254.0.0/16` link local (automatically assigned on DHCP failure); `0.0.0.0/8` this network; `224.0.0.0/4` multicast; `240.0.0.0/4` reserved (with 255.255.255.255 restricted broadcast); `100.64.0.0/10` Carrier Grade NAT (CGNAT) shared address.
- **Trap in this question**: `172.0.1.x` is a **public network** address (172.0 < 172.16); `192.168.1.1` is a private address and cannot be used as a public network address.

<a id="q3"></a>
### Q3. What is the principle of layer 2 forwarding? What information is in the MAC address table? Is the MAC learned on the ingress interface or the egress interface?
**Appearance**: iSoftStone Q3-Q5 | iSoftStone Q2 Q2 | H3C after-sales outsourcing Q2, Q4

**Reference answer**:
- **Three steps for Layer 2 (within the same VLAN) forwarding**:
1. **Source MAC learning**: The frame enters the switch and writes "source MAC + VLAN + incoming interface" into the MAC address table (learned from **incoming interface**); if the MAC was originally on another interface, it is refreshed (MAC drift).
2. **Check table**: Check the MAC table using "destination MAC + VLAN".
3. **Forwarding**: hit → forwarded from the corresponding outbound interface (discarded if outbound interface = inbound interface); missed (unknown unicast)/broadcast/multicast → flooded within the same VLAN (except for the inbound interface).
4. When forwarding, the switch does not modify the IP and MAC, but only adds/removes the 802.1Q VLAN tag and recalculates the FCS on the trunk link.
- **MAC table includes**: MAC address, VLAN ID, outgoing interface, entry type (dynamic/static/blackhole), aging time (default is about 300 s), and learning status.
- **Error-prone points**: **There is no IP** in the MAC table; the switch does not perform ARP (ARP is the behavior of the host/layer 3 interface); the default dynamic aging of table entries is 300 s.

<a id="q4"></a>
### Q4. After receiving the frame, how to deal with the hit/miss of the destination MAC lookup table respectively? What is the relationship with ARP?
**Appearance**: iSoftStone Q6｜Beijing H3C Q3

**Reference answer**:
- **Hit**: The destination MAC is unicast and the entry exists → unicast is forwarded to the egress interface.
- **Miss (unknown unicast)**: **Flooding** within the same VLAN (except the incoming interface); not sending ARP.
- **Broadcast frame** (FFFF.FFFF.FFFF)/**Multicast frame** (beginning with 01-00-5E, etc.): Flooding within the same VLAN (multicast can be forwarded by member interface with IGMP Snooping).
- **ARP location**: When the host wants to send a packet but does not know the MAC corresponding to the destination IP, it first sends an ARP broadcast request → receives the response to establish an ARP table → and then performs Layer 2 encapsulation. The switch only forwards ARP broadcasts transparently and will not convert "MAC not found" into ARP.
- **Original interview performance**: I once answered "Missed using ARP broadcast", which is confusing the host behavior with the switch behavior, and must be corrected.

<a id="q5"></a>
### Q5. When PC1 accesses PC2 on another network segment, what is the complete Layer 3 forwarding process? (The first message after clearing ARP/MAC)
**Appearance**: iSoftStone First Page Q13 | iSoftStone Second Side Q3 | H3C After-Sales Outsourcing Q2 | Beijing H3C First Side Q3

**Reference answer**:
1. **Host Judgment**: PC1 uses "local IP + mask" to determine whether PC2 is on a different network segment from itself ** → needs to be handed over to the gateway.
2. **ARP Gateway**: If there is no gateway MAC in the ARP cache → first send **ARP Request (broadcast)** "Who is the gateway IP" → the gateway returns **ARP Reply**.
3. **Encapsulation and forwarding**: Source IP=PC1, destination IP=PC2, source MAC=PC1, destination MAC=gateway MAC → The switch looks up the MAC table at Layer 2 and forwards it to the gateway (SVI/VLANIF interface).
4. **Three-layer table lookup**: The gateway decapsulates, checks the routing table for the longest match** (direct connection/static/dynamic) → TTL minus 1, recalculates the checksum → determines the outgoing interface and next hop.
5. **Re-encapsulation**: The source MAC is rewritten to the outbound interface MAC, and the destination MAC is changed to the next hop MAC (if directly connected to PC2, ARP is performed on PC2's IP before sending); the IP address remains unchanged throughout the process (without NAT).
6. **Hop-by-hop repetition**: Each layer 3 device in the middle does "check route → TTL-1 → rewrite layer 2 header".
7. **Return**: PC2 return packets also need to check the gateway/return route; if there is only an outbound route but no return route, ping will not work (a common pitfall).
- **Memory**: **IP remains unchanged end-to-end, MAC is rewritten hop by hop, TTL is reduced by 1 hop by hop, and the switch only changes VLAN tags**.

<a id="q6"></a>
### Q6. What is the basis for judging whether a Layer 3 switch performs Layer 2 forwarding or Layer 3 forwarding?
**Appearance**: Beijing H3C Q4

**Reference answer**:
- The key is to see who the target MAC is:
- The destination MAC is the **host MAC** in the same VLAN (and not on the device's own interface) → **Layer 2 forwarding** (check the MAC table).
- The destination MAC is the MAC of the Layer 3 interface (VLANIF/SVI/routing port) of the device. → The frame is sent to the Layer 3 engine, and the FIB/routing table is checked. It belongs to Layer 3 forwarding. When forwarding, the source MAC is changed to the outbound interface MAC, and the destination MAC is changed to the next hop MAC.
- Implementation relies on **hardware forwarding table**: the switch maintains the MAC table + host routing (FIB entry of /32, pointing to the corresponding VLANIF); the MAC of the Layer 3 interface is the virtual MAC of the VLANIF (Huawei defaults to allocate from the device MAC pool, which can be viewed at `display interface Vlanif`).
- **Error-prone point**: Instead of looking at "whether there is an IP assigned", it depends on whether the destination MAC of the frame is the Layer 3 interface MAC of the device**; cross-VLAN forwarding by a Layer 3 switch must go through the CPU first packet/hardware FIB table lookup.

<a id="q7"></a>
### Q7. How to implement cross-VLAN communication? What is the difference between single-arm routing and SVI (VLANIF)?
**Appearance**: H3C after-sales outsourcing Q2 | H3C test second side Q20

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

<a id="q8"></a>
### Q8. What are the types of switch ports? How do they handle VLAN tags?
**Appearance**: H3C After-Sales Outsourcing Q4｜Nanjing Ruihai Side Q6 (Extended)

**Reference answer**:
- **Access**: only belongs to 1 VLAN; received untagged frames are tagged with PVID, stripped of tags when sent, and connected to the terminal/server.
- **Trunk**: carries multiple VLANs; only frames with PVID (default VLAN 1) are sent untagged, and the remaining VLANs are tagged; Huawei requires `port trunk allow-pass vlan ...` (or allow-pass vlan all), and Cisco requires `switchport trunk allowed vlan`. Used for switch interconnection.
- **Hybrid (unique to Huawei/H3C)**: Each VLAN can be flexibly specified to be sent with a tag or stripped of the tag (`port hybrid tagged/untagged vlan X`), and can carry multiple untagged VLANs at the same time (such as a mixed scenario of PC and voice/management VLAN).
- **QinQ**: Add a layer of public network VLAN tag (802.1ad) to the user's private network VLAN on the operator side for Layer 2 VPN expansion.
- **Note**: The interface can only have one link-type; the PVID of the Trunk is not equal to the allow list; the default PVID=1 and VLAN 1 cannot be deleted.

<a id="q9"></a>
### Q9. What configurations are generally required to deploy a new switch/router?
**Appearance**: Nanjing Ruihai Q6 | H3C After-Sales Outsourcing Q4 (Extended)

**Reference answer**:
1. **Basic management**: host name, management IP (VLANIF/loopback), Console/SSH password, AAA local user, user permission level, ACL restricted management source.
2. **Time and log**: NTP, syslog/information center, time zone; `save` Save configuration, configuration backup.
3. **Layer 2**: Create service VLAN, Access/Trunk division, PVID, STP (edge ​​port, root bridge priority), link aggregation.
4. **Layer 3**: VLANIF gateway, interconnection Layer 3 interface, static/OSPF/BGP, default route, backhaul route, routing policy.
5. **High availability**: VRRP/M-LAG or stacking, dual uplinks, and BFD linkage.
6. **Security and Operation and Maintenance**: Close idle ports, port security/DAI/DHCP Snooping, SSH instead of Telnet, SNMPv3, log server, mirroring/detection, save and record baselines.

<a id="q10"></a>
### Q10. What is MTU? What problems can result from inconsistent MTUs? How to troubleshoot?
**Appearance**: Baishan Yunyan Q6–Q8｜Senior communication H Q5

**Reference answer**:
- **MTU**: The maximum IP packet length that the interface can carry at one time. The Ethernet default is **1500 bytes** (excluding layer 2 header), and the jumbo frame can reach 9000; layer 2 also has the interface MTU (including frame header, common 1518/1522).
- **Consequences of inconsistent/excessive MTU**:
- IPv4 exceeds MTU and DF=1 → packet loss, returns ICMP and requires fragmentation (Type3 Code4); DF=0, fragmentation increases delay.
- **OSPF**: DD packets are not fragmented, and the MTU at both ends is inconsistent and stuck in **ExStart/Exchange**.
- MSS is negotiated during TCP establishment. If the MSS is too large, packets may be lost by the intermediate link; the additional overhead of GRE/VXLAN encapsulation (50B more for VXLAN and 24B more for GRE) causes the effective MTU to be reduced.
- The performance is that large packets cannot be accessed but small packets can be accessed (small packets are pinged normally, large packets time out, and web page/file transfer is stuck).
- **Troubleshooting method**: `display interface X` / `show interface` Check the MTU; `ping -f -l 1472 x.x.x.x` with DF detection (1472+28=1500); capture packets to check the frame/packet length; reduce the MTU hop by hop to locate the path MTU; check the configuration of both ends and the bearer network requirements.

<a id="q11"></a>
### Q11. The two optical interfaces of the switch cannot come up. How to troubleshoot? How to distinguish single-mode/multi-mode optical fiber?
**Appearance**: Ai Bo on the Cloud Q9｜Senior Exchange H Q3

**Reference answer**:
- **Troubleshooting order**:
1. Check whether the physical status (up/down), speed/duplex of the interface are consistent at both ends (`display interface`/`show interface`), and whether it is shut down.
2. **Optical power**: `display transceiver verbose`/`show interfaces transceiver` Check whether the RX light collection is in the sensitivity-saturation range, the light is weak (attenuation/dirty/bending/distance exceeds the limit) or the light is overloaded.
3. **Transceiver connection is reversed**: The local TX is connected to the opposite end RX, and single-core bidirectional (BiDi) needs to be paired with wavelengths.
4. **Module matching**: speed (1G/10G/25G/40G/100G), wavelength (850/1310/1550), single-mode/multi-mode must be in pairs; single-mode modules must have single-mode jumpers and cannot be mixed; non-original/incompatible codes will not be used.
5. Clean the end face/replace jumpers/replace ports/loopback self-test (`loopback internal`) to eliminate module and port faults.
6. After the optical port is up: Check whether the service is blocked due to STP blocking or VLAN/aggregation failure.
- **Singlemode/Multimode Identification**: **Singlemode** SMF core 9/125μm, usually **yellow** jacket, laser 1310/1550nm, distance 10km–80km+; **Multimode** MMF core 50/125 or 62.5/125μm, **orange** (OM1/OM2), **aqua blue** (OM3/OM4), **green** (OM5), 850nm VCSEL, distance from tens of meters to about 400m (OM4 10G up to 400m).

<a id="q12"></a>
### Q12. What is the difference between IPv4 and IPv6?
**Appearance**: Senior exchange H Q2

**Reference answer**:
- Address length: 32 bits (dotted decimal) vs **128 bits** (colon hexadecimal, 8 groups of 16 bits, supports `::` zero compression).
- Header: IPv6 is fixed at 40 bytes, and the checksum, options, and fragmentation fields are removed (the fragmentation is done by the source, and the extension header implements optional functions), making router forwarding simpler.
- Addressing: IPv6 no broadcast, uses **unicast/multicast/anycast**; has link local address `FE80::/10`, global unicast `2000::/3`, loopback `::1`.
- Configuration: Support for **SLAAC stateless auto-configuration** (RA+NDP), DHCP is no longer required; **NDP neighbor discovery** uses NS/NA instead of ARP and RS/RA instead of route discovery.
- Security: Built-in support for IPsec system; no forced NAT to solve address exhaustion (NAT64/dual stack/tunnel for transition).
- Others: IPv4 has ARP, broadcast, header checksum, and router can be fragmented; IPv6 corresponds to NDP, multicast, no header checksum, and PMTUD.

<a id="g2"></a>
## Group 2: Overview of Routing Protocols and Static Routing

<a id="q13"></a>
### Q13. How are routing protocols classified? What are the common routing protocols and what are their differences?
**Appearance**: Nanjing Ruihai Side 1 Q1 | H3C Test Side 2 Q2 | Baishan Cloud Side 2 Q2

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

<a id="q14"></a>
### Q14. What are EIGRP, OSPF, BGP and multicast respectively? Which one is "easy to use" and what's the difference?
**Occurrences**: Baishan Cloud 2nd Side Q2 | H3C Test 2nd Side Q2

**Reference answer**:
- **EIGRP**: Cisco private hybrid protocol, DUAL fast convergence, supports non-equivalent load, simple configuration, can only be used by Cisco equipment, not selected for multi-vendor networks.
- **OSPF**: open standard link state protocol, layered by Area, fast convergence, supports VLSM/equivalent load, suitable for enterprise campuses and data center underlay; when the scale is too large, LSDB will be large and SPF will be frequent.
- **BGP**: EGP path vector, not strongly dependent on topology, relying on attributes and policies to control routing, suitable for inter-AS, multi-operator egress, MPLS VPN, large-scale cloud networks; its own convergence is slow, and IGP is required to carry the next-hop.
- **Multicast (PIM-SM/DM + IGMP)**: Supplementary to unicast routing, build multicast distribution tree (RP/source tree) on demand, suitable for IPTV, live broadcast, market push, and video conferencing.
- **Selection logic**: single-vendor small and medium network → EIGRP/OSPF; multi-vendor/open → OSPF or IS-IS; cross-domain/multi-line/policy → BGP; point-to-multipoint distribution → multicast.
- **Original interview performance**: When asked "How is BGP better than OSPF?" If you can't answer it, you will lose points. It should fall into three words: **scale, strategy, and cross-domain**.

<a id="q15"></a>
### Q15. If three routers are interconnected (or three layer 3 switches are connected in series), how to configure it to open up the network?
**Appearance**: H3C test second side Q3｜Beijing H3C first side Q2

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

<a id="q16"></a>
### Q16. We already have OSPF, why do we need BGP? What's the difference between the two?
**Appearance**: H3C test side 2 Q19

**Reference answer**:
- **Scale and Bearing**: OSPF link status requires the entire network to synchronize LSDB and run SPF. After tens of thousands of routes, the equipment burden will be heavy; BGP only transmits incremental updates, is based on TCP 179 reliable transmission, and supports millions of routes.
- **Inter-domain/policy**: OSPF is only within AS/domain and has no cross-domain policy capability; BGP is based on AS and carries **rich attributes** such as AS_PATH, Local_Pref, MED, Community, etc., which can finely control traffic (multi-line egress, traffic scheduling, traffic washing) based on business relationships.
- **Loop prevention**: OSPF relies on SPF to prevent loops; BGP relies on AS_PATH to prevent inter-domain loops, and IBGP split horizon/RR/confederation to prevent intra-domain loops.
- **Division of labor**: The actual network is "**IGP opens up Underlay/loopback reachable + BGP carries service routing/inter-domain**" (such as data center iBGP + IGP, MPLS L3VPN MP-BGP).
- **Original interview performance**: Only answering "OSPF database is large, BGP is suitable for large networks" will get half points, and "Policy Attributes" and "AS Inter-domain" need to be supplemented.

<a id="g3"></a>
## Group 3 OSPF

<a id="q17"></a>
### Q17. Introduce OSPF: basic principles, area division, and working process?
**Appearance**: H3C After-Sales Outsourcing Q5｜Nanjing Ruihai Side Q3 (Extended)

**Reference answer**:
- **Essence**: Link status IGP, encapsulated on IP (**Protocol number 89**), multicast `224.0.0.5` (AllSPFRouters, Hello/normal message) and `224.0.0.6` (AllDRouters, DR/BDR monitoring).
- **Working process**: ① Establish adjacency (Hello, default broadcast network hello 10s / dead 40s) → ② Flood LSA synchronization **LSDB** → ③ Run **SPF (Dijkstra)** with itself as the root and calculate the shortest path tree → ④ Generate routing table. Compared with distance vector (RIP), it has **global topology**, no loops, and fast convergence.
- **Area**: **Area 0 is the backbone area**, other areas must be connected to Area 0 (otherwise use **virtual-link** to traverse). Area border router **ABR** (connects Area0 with other areas), autonomous system border router **ASBR** (introduces external routes).
- **Role**: DR/BDR (election in broadcast/NBMA network, reducing the number of adjacencies; the default priority is 1, the larger one takes precedence, the larger Router-ID wins, **non-preemption**); DRother stays in 2-Way.
- **Measurement**: Cost = reference bandwidth (default 10^8, i.e. 100M) / interface bandwidth; the default is 1 for Gigabit and above, and it is recommended to adjust `bandwidth-reference`.
- **Network Type**: Broadcast, Point-to-Point, NBMA, Point-to-Multipoint; Loopback Announcement/32.
- **Special Areas**: Stub, Totally Stub, NSSA, Totally NSSA (see Q23).
- **Stability**: Authentication (plain text/MD5/HMAC-SHA), BFD linkage, SPF suppression/intelligent timing, Graceful Restart.

<a id="q18"></a>
### Q18. What is the simplest configuration of OSPF on two devices? How to view the results? What is the difference between OSPF and BGP in how they write masks when announcing networks?
**Appearance**: Shanghai Nair Q2, Q5

**Reference answer**:
- **HUAWEI VRP**:
  ```
  ospf 1 router-id 1.1.1.1
   area 0
    network 10.0.0.0 0.0.0.255
  ```
Or under the interface: ` ospf enable 1 area 0` (no network required). Cisco: `router ospf 1` → `router-id 1.1.1.1` → `network 10.0.0.0 0.0.0.255 area 0` or interface `ip ospf 1 area 0`.
- **Establishment conditions**: The interfaces at both ends are **the same network segment, the same area, the same hello/dead, the same authentication, the same area type/stub flag, and the same MTU**; Router-ID does not conflict.
- **Verification command (Huawei)**: `display ospf peer brief`, `display ospf interface`, `display ospf lsdb`, `display ospf routing`, `display ospf brief`; Cisco: `show ip ospf neighbor / interface / database / route`. The neighbor reaches **Full**, the LSDB is synchronized, and the peer loopback/service route is learned, which means success.
- **Differences in mask writing**:
- **OSPF (Huawei)**: `network 10.0.0.0 0.0.0.255`, followed by **antimask (wildcard)**; `network 10.0.0.1 0.0.0.0 area 0` means an exact match of the interface address.
- **OSPF (Cisco)**: Also anti-mask `network 10.0.0.0 0.0.0.255 area 0`.
- **BGP (Huawei/Cisco)**: Use **normal subnet mask**, `network 10.0.0.0 255.255.255.0` / `network 10.0.0.0 mask 255.255.255.0`, and **exact matching routes must exist in the routing table** before publishing.
- **Error-prone points**: The original interview only answered "Write 0.0.0.0 for OSPF and normal mask for BGP", and did not explain the exact matching requirements between the concept of "anti-masking" and BGP.

<a id="q19"></a>
### Q19. What are the 7 states of the OSPF neighbor state machine? What work does each state accomplish?
**Appearance**: Shanghai Nair Q3 | Nanjing Ruihai Q3 | iSoftStone Q15 | H3C after-sales outsourcing Q6 | H3C test Q11

**Reference answer** (recite in order: **Down → Init → 2-Way → ExStart → Exchange → Loading → Full**, NBMA also has Attempt):
1. **Down**: No Hello is received, the neighbor is in initial state (same when the interface is down or OSPF is not enabled).
2. **Init**: Receive peer Hello, but **does not have its own Router-ID** (one-way discovery); enter 2-Way after seeing itself in both directions.
3. **2-Way**: Two-way communication is established; the broadcast network **elects DR/BDR** at this stage (wait for 40s Wait Timer or first come first served); DRother stays in 2-Way and enters the next state with DR/BDR.
4. **ExStart**: **Select master and slave** (the one with the larger Router-ID is Master and controls the DD sequence number), and exchange empty DD messages to determine the initial sequence number.
5. **Exchange**: Exchange **DD (DBD) packets** with only LSA header digests, and compare them with the local LSDB to determine which LSAs are missing.
6. **Loading**: Send **LSR** to the missing LSA, the opposite end returns **LSU**, and the local end returns **LSAck**; enter Full after completion.
7. **Full**: LSDB is fully synchronized and full adjacency is established (ABR/ASBR and DR, etc.).
- **Memory method**: **D-I-2-E-E-L-F** ("2W select DR, ExStart select master-slave, Exchange publish directory, Loading requires details").
- **Error-prone points**: Loading was missed three times in the original interview; LSR/LSU/LSAck was in **Loading** not Exchange; the first stage of the DD message was an empty message (ExStart).

<a id="q20"></a>
### Q20. The OSPF neighbor between two devices cannot be established. How to troubleshoot by status?
**Appearances**: Shanghai Nair Q3 | Nanjing Ruihai Q4 | iSoftStone third Q6 | Huaxun Q1 | H3C test Q12 | Senior exchange H Q5

**Reference answer**:
| Stuck status | Common causes | Troubleshooting methods |
|---|---|---|
| **Down (no neighbor)** | Physical/protocol down, IP different network segment, not announced in the area, `silent-interface`, ACL/firewall blocking IP 89, multicast 224.0.0.5 banned, Router-ID conflict | `display ospf interface`, `display ip interface brief`, `display ospf error`, `display acl`, `display current-configuration` |
| **Init** | **One-way communication** (only one end receives Hello): fiber single pass/optical attenuation, ACL/policy routing only passes through one side, authentication inconsistency, area ID/area type/Hello/Dead/network type inconsistency (remote Hello is discarded), MTU abnormality | `display ospf peer verbose`, `display ospf error`, packet capture (see Hello parameters), check the configuration of both ends and compare them item by item |
| **2-Way** | Normal (between DRothers); **If all neighbors stop in 2-Way**: DR election failed (priorities are all 0), multicast 224.0.0.5/6 is unreachable, and the network types on both sides are inconsistent | `display ospf interface` See DR/BDR, `display ospf peer`, packet capture |
| **ExStart / Exchange** | **MTU inconsistency at both ends** (DD packets are not fragmented), Router-ID conflict, repeated Hello reception hardware/link problems | `display interface` Compare MTU (Huawei can `ospf mtu-enable` verify DD MTU), `display ospf error`, change MTU to a smaller value/enable ignore |
| **Loading** | LSA cannot be transmitted: poor link quality, MTU, ACL packet loss, LSDB exception | `display ospf lsdb`, packet capture, `display logbuffer` |
| **Full but unable to learn routes** | Area type (Stub/NSSA) blocking, route-policy/distribute-list filtering, ABR/virtual link issues | `display ospf routing`, `display ospf lsdb`, check step by step |

- **One sentence**: "**First look at the neighbor status positioning stage, and then compare the four dimensions of Hello parameters/unidirectional/bidirectional/MTU/authentication** in this stage, and use `display ospf peer verbose` + `display ospf error` + packet capture to verify."

<a id="q21"></a>
### Q21. What LSA types are there in OSPF? What are the functions of each type? (Category 1/2/3/4/5/7)
**Appearance**: H3C after-sales outsourcing Q5 | H3C test side Q14–Q17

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
- **Additional**: Type 8/9/10/11 is Opaque LSA (vendor extension: Traffic Engineering TE, Graceful Restart, etc.); P2P links are described with Type1 without Type2; Loopback is advertised through Type1 with /32 host route.
- **Error-prone points**: Category 4 is the **ASBR location** generated by ABR, not "external routing"; Category 6 is not a special area; Category 7 only exists in NSSA.

<a id="q22"></a>
### Q22. What is the role of Type 4 LSA? In what scenarios is Type 2 (Network LSA) not used?
**Appearance**: H3C test side Q16, Q18

**Reference answer**:
- **Type 4**: Generated by ABR, advertising "ASBR's Router-ID and the cost to reach the ASBR", so that **internal routers in other areas** can calculate "how to go to the ASBR", and then combine it with Type 5 to calculate the next hop and total cost of the external route. It is only required when there is an external route (Type5) and the ASBR is not in this area.
- **Type 2 is not used**: Type 2 is only generated by DR on multi-access networks with DR such as **Broadcast and NBMA**; **Point-to-point P2P and P2MP links** do not have DR/BDR, so Type 2 is not needed and is directly described by the point-to-point link in Type 1; Loopback also only sends Type 1 Stub links.
- **Extension**: If the broadcast interface is configured as `ospf network-type p2p`, Type 2 will no longer be sent.

<a id="q23"></a>
### Q23. What is the difference between Stub / Totally Stub / NSSA / Totally NSSA? How is Type 7 different from Type 5?
**Appearance**: H3C test side Q14, Q15

**Reference answer**:
| Area Type | Denied LSA | Allow external routes to be imported | Default route | Remarks |
|---|---|---|---|---|
| Normal area | None | Yes (Type5) | No | — |
| **Stub** | Type 4, 5 | No | ABR automatically delivers Type3 0.0.0.0/0 | All routers need to be configured `stub` |
| **Totally Stub** | Type 4, 5 ** and Type 3 (except default)** | No | Same as above | Only `stub no-summary` on ABR, almost only the default route at the edge of the area |
| **NSSA** | Type 4, 5 (Type7 allowed) | Yes (Type7 flooding in the area) | `nssa default-route-advertise` needs to be configured on the ABR to deliver the default | Retain inter-area Type3; solve the problem that Stub cannot import external routes |
| **Totally NSSA** | Type 4, 5, Type 3 (except default) | Yes (Type7) | Same as above | `nssa no-summary` |
- **Type 7 vs Type 5**:
- Produced by: Type7 is generated by the ASBR inside **NSSA**; Type5 is generated by the ASBR in the normal area (after conversion by ABR in NSSA).
- Flooding scope: Type7 **Only within NSSA**; Type5 floods the entire AS (except special areas).
- Flag bit: Type7's **P-bit (Propagate bit)** is set to 1 to allow ABR to do **7→5 conversion**; FA/overhead is considered when calculating after conversion; the converter is used by the Router-ID with the larger one (or configured `translator-always`), and needs to prevent loops.
- **Purpose**: Reduce LSDB, reduce the impact of external route flapping on SPF, and isolate external routes.

<a id="q24"></a>
### Q24. Tell us about the most successful OSPF multi-area experiment you have ever done (topology, virtual links, redistribution, filtering)?
**Appearance**: iSoftStone second page Q7 | iSoftStone third page Q5 | H3C test first page Q13

**Reference answer** (speak according to "Background → Topology → Technical Points → Troubleshooting → Harvest"):
- **Topology**: EVE-NG emulator, 5 routers (Cisco IOS), Area 0 backbone + several non-backbone areas (with NSSA).
- **Key technical points**:
1. **Multiple areas**: Different interfaces on the ABR are declared into different areas, `network` is declared; ABR generates Type3.
2. **Virtual link**: When the non-backbone area can only connect to Area 0 through other areas, configure `area x virtual-link 对端 Router-ID` between the ABRs in the traversing area (not within Stub/NSSA).
3. **External route import**: Use `redistribute static/connected/rip subnets` and so on to import the route, with default metric/type; ASBR in NSSA uses redistribution to generate Type7.
4. **Route filtering**: `distribute-list/ip-prefix/route-policy` In inbound or outbound filtering, control which external/redistributed routes are published or received.
5. **Verification**: `show ip ospf neighbor`, `show ip ospf database`, `show ip route ospf`, and the LSDB of each region only contain the expected types.
- **Troubleshooting experience**: Neighbors cannot get up (configuration error: zone/interface mask/authentication) → Check item by item; filtering rules do not take effect (direction in/out reversed) → Adjust `distribute-list in/out`.
- **Improvement suggestions**: When describing, add "Which ABR/ASBR is it, where does the external route come from, the filtering direction, and the difference in routing tables before and after verification" to avoid just saying "I have done it and it went smoothly".

<a id="g4"></a>
## Group 4 BGP

<a id="q25"></a>
### Q25. What messages need to be exchanged to establish a BGP neighbor? How is the process (state machine)?
**Appearance**: H3C test side 2 Q18

**Reference answer**:
- **Four types of core messages**: **Open** (version/local AS/Hold Time/Router-ID/capability), **Keepalive**, **Update** (NLRI + path attributes + Withdrawn Routes), **Notification** (error notification and disconnection); and **Route-Refresh** (route refresh).
- **Not Hello**: BGP establishes a TCP connection (**port 179**, three-way handshake), and sends Open after successful TCP.
- **State Machine**: Idle → Connect → Active → **OpenSent** → **OpenConfirm** → **Established**.
1. Idle: initial, waiting for startup event;
2. Connect: initiate TCP connection;
3. Active: Retry after connection failure (stuck in Active is usually TCP 179 unreachable/neighbor address unreachable/AS misconfiguration);
4. OpenSent: Open has been sent, waiting for the peer to open; check version, AS number, Hold Time;
5. OpenConfirm: Receive Keepalive and wait for confirmation;
6. Established: After receiving Keepalive, the neighbor is established; then incrementally send Update.
- **Timer**: Keepalive defaults to Hold/3 (60s), Hold 180s; hold 0 means no keepalive.
- **Original interview performance**: The answer "Sending Hello first like OSPF" is a mistake. BGP does not have Hello, so it must be corrected to "TCP 179 + Open".

<a id="q26"></a>
### Q26. How to do simple configuration of BGP? (Huawei VRP/Cisco)
**Appearance**: Shanghai Nair Q4

**Reference answer**:
- **Huawei VRP (EBGP)**:
  ```
  bgp 65001
   router-id 1.1.1.1
   peer 10.0.0.2 as-number 65002
   network 10.1.1.0 255.255.255.0     # 必须路由表已有精确路由
  ```
- **Cisco**: `router bgp 65001` → `bgp router-id 1.1.1.1` → `neighbor 10.0.0.2 remote-as 65002` → `network 10.1.1.0 mask 255.255.255.0`.
- **IBGP Points**: In the same AS, it is recommended to use Loopback to establish neighbors (`peer x connect-interface LoopBack0` / `neighbor x update-source LoopBack0`); `next-hop-self` (or full network interconnection/RR) is required; when EBGP learns routes and sends them to IBGP, the default **next hop remains unchanged**, resulting in the peer being unable to iterate and requiring next-hop-self.
- **RR configuration**: `peer x reflect-client`, equipped with `reflector cluster-id`; anti-loop relying on Originator-ID + Cluster-ID.
- **Multi-hop EBGP**: `peer x ebgp-max-hop 2` (usually the default is 1/255? Huawei VRP EBGP default TTL 1, requires `ebgp-max-hop` for non-direct connection); Note that EBGP default TTL=1, non-direct connection requires `ebgp-multihop`.
- **Verification**: `display bgp peer`, `display bgp routing-table`, `display bgp routing-table peer x received-routes`; Cisco `show bgp summary`, `show ip bgp`.
- **Error-prone points**: `network` is not "declaring the interface network segment" but accurately publishing the routes in the routing table; it can be imported with `import-route` (a large number is not recommended).

<a id="q27"></a>
### Q27. What information will be displayed in the BGP neighbor table (show neighbor)? What are the commonly used verification commands?
**Appearance**: Ai Bo on the Cloud Q8

**Reference answer**:
- **`display bgp peer verbose` / `show ip bgp summary` information**: peer address, **AS number**, **Router-ID/Peer Identifier**, status **Established**, **Up/Down time**, Hold Time, **number of received/sent prefixes (Prefixes Received)**, message sending and receiving count, route refresh capability, last reset reason, BFD status, table version number, etc.
- **Purpose**: Check whether the neighbor is Established, whether the AS is paired, whether it is flapping wildly (up/down time is short, reset count increases), whether it only receives but not sends/the prefix is ​​0.
- **Common commands**: `display bgp routing-table` (local BGP table, including * > status, NextHop, AS_PATH, MED, LocalPref, Community and other attributes), `display bgp routing-table 8.8.8.0`, `display bgp routing-table peer x received-routes` (requires `peer x enable`), `display bgp routing-table peer x advertised-routes`, `display bgp routing-table flap-info`.

<a id="q28"></a>
### Q28. What is the difference between EBGP and IBGP? Why are route reflectors (RRs) and confederation needed?
**Appearance**: Nanjing Ruihai Q5｜Shanghai Nair Q4 (extended)

**Reference answer**:
| Dimensions | EBGP | IBGP |
|---|---|---|
| neighbor AS | different AS | same AS |
| Default TTL | 1 (requires ebgp-multihop for indirect connection) | 255, indirect connection is possible (Loopback is commonly used) |
| AS_PATH | **Add this AS** when issuing (anti-loop) | Do not add |
| Next hop | The default is changed to the own interface address | The default ** remains unchanged ** (requires next-hop-self) |
| Local_Pref | Not added (can be transmitted to the opposite end) | Default 100 |
| Anti-loop | If AS_PATH contains this AS, discard it | **IBGP split horizon**: Routes learned from IBGP are not forwarded to other IBGP neighbors |
- **Why RR/full interconnection**: IBGP split horizon requires **full interconnection** within IBGP (n units require n(n-1)/2 sessions), and the scale cannot be expanded.
- **RR**: client ↔ RR, RR ↔ non-client; RR reflects the route learned from the client to other clients/non-clients; **Originator-ID** (originator Router-ID, anti-backhaul) + **Cluster-ID** (anti-loop) ensures no loops; large networks use multiple RR + client/non-client partitions.
- **Confederation**: Divide an AS into multiple sub-ASs. The sub-ASs have EBGP features and IBGP is still used internally, reducing the scale of single-domain IBGP full interconnection; externally the AS still appears as one AS (AS_CONFED_SEQUENCE).
- **Original interview performance**: I know IBGP/EBGP and RR to solve the full interconnection, but I can’t explain the ring prevention attributes (Originator-ID/Cluster-ID) and split horizon details.

<a id="q29"></a>
### Q29. There are more than 100 BGP routes and I only want to allow 10 of them. How to filter them?
**Appearance**: Ai Bo on the Cloud Q5

**Reference answer**:
- **Option 1: Prefix list + inbound filtering (recommended)**:
  ```
  ip ip-prefix ONLY10 index 10 permit 10.1.0.0 24
  ... (10 条)
  bgp 65001
   peer 10.0.0.2 ip-prefix ONLY10 import
  ```
Cisco: `ip prefix-list ONLY10 permit 10.1.0.0/24` → `neighbor 10.0.0.2 prefix-list ONLY10 in`; H3C uses `filter-policy ip-prefix ONLY10 import`.
- **Direction**: Filter the messages sent by the peer in the **inbound/in direction (import/in)**, and only receive these 10 messages; if you control the local end to publish to the outside world, use the **export/out** direction to filter (only announce these 10 messages).
- **Option 2: route-map / route-policy exact match**: `route-policy PASS permit node 10 if-match ip-prefix ONLY10` + `peer x route-policy PASS import`; attributes (local-pref, community) can be changed at the same time.
- **Option 3: AS_Path filtering (as-path-filter)/Community filtering**: suitable for filtering based on passed AS or marking.
- **Note**: `ip-prefix` will deny if it does not match by default (there is an implicit deny). Make sure the allow list is complete; it can be used with `route-policy` tail deny; use `display bgp routing-table peer x received-routes` to verify.

<a id="q30"></a>
### Q30. What are the BGP routing principles? AS100 receives one 8.8.8.0/24 from AS200 and AS300. Can an equal-cost route be formed? How to make it equivalent?
**Appearance**: Beijing Huasan Q6

**Reference answer**:
- **Principles of routing selection (Huawei/General, comparison in order)**:
1. **Preferred-Value (PrefVal)** The larger one takes precedence (Huawei proprietary, only valid locally); Cisco corresponds to **Weight**.
2. **Local_Preference** The larger one takes precedence (propagation within AS).
3. **Local origination** (network/aggregate/import-route) takes precedence over those learned from neighbors.
4. **AS_PATH is shortest** first.
5. **Origin**: IGP (i) < EGP (e) < Incomplete (?).
6. **MED (Multi_Exit_Disc)** The smaller one takes precedence (only compared between similar routes from the same adjacent AS, you can use `always-compare-med` to force).
7. **EBGP routing is better than IBGP routing**.
8. The one with the smaller **IGP cost (cost)** to the next hop takes precedence.
9. The above are all the same: perform **load sharing** (such as turning on equal-cost routing); when no longer sharing, compare: **The one with the smallest Router-ID is preferred → the shortest Cluster-List → the smallest peer address** (Cisco also has the oldest route, etc.).
- **Conclusion of this question**: The two rules are from AS200/AS300 respectively. **They cannot be equivalent by default**: Even if the previous attributes are the same, one will be selected according to the later rules (Router-ID/Peer address).
- **Methods for forming equivalence**:
1. Ensure that the **preorder attributes such as Local_Pref, AS_PATH length (both 1 hop), Origin, and MED of the two routes are consistent**;
2. The MEDs of different neighbor ASs are not compared by default and do not need to be changed;
3. Adjust the **IGP costs to the two next hops to be the same** (or configure to ignore IGP metric comparison);
4. Enable equal-cost load sharing: Huawei `maximum load-balancing ebgp` (or `maximum load-balancing`), Cisco `maximum-paths` and add `bgp bestpath as-path multipath-relax` (allowing multipathing of different ASs), and align `bgp bestpath med missing-as-worst` and other details if necessary.
5. If you need to receive both, make sure that the opposite end is not discarded by AS loop detection/filtering.

<a id="q31"></a>
### Q31. AS100 has two exits (AS200, AS300). How to control the traffic to go through the AS200 exit when accessing 8.8.8.0/24 from the intranet?
**Appearance**: Beijing H3C Q7

**Reference answer** (methods inbound that affect local routing, by priority):
1. **Local_Pref (most commonly used)**: On the border router of AS100, set `local-preference 200` for the neighbor inbound route-policy from AS200, and set `100` (or a low value) for the incoming neighbor from AS300 → All routers in AS100 will prefer the AS200 route.
2. **PrefVal/Weight**: only takes effect locally on the configured device (suitable for quick control of single-outlet routers and will not be transmitted along with the route).
3. **AS_PATH length control (affects the peer route selection/can also be used locally)**: prepend this AS multiple times for routes you do not want to select, or prepend the AS300 direction to make the AS_PATH longer; it is often used by the peer to control our incoming traffic.
4. **MED**: Affects the ingress selection of the peer AS; AS100 cannot use MED to control its own route selection.
5. **PBR (Policy Routing)**: Match source/destination + `apply ip-address next-hop` on the intranet interface to force the AS200 next hop; does not rely on BGP route selection, but lacks automatic switching in case of failure.
6. **Community attribute Community + policy**: Neighbors are marked with community, and the local route-policy is set to local-pref according to community, which facilitates unification of policies.
- **Original interview performance**: The direction is correct, but the scope of Local_Pref/Weight is confused with the direction; remember **Local_Pref manages outbound routing (within the local domain), MED manages neighbor entrance, AS_PATH prepend tells the peer not to choose me, and PBR forcibly specifies**.

<a id="g5"></a>
## Group 5: Switches, Layer 2 features and high availability

<a id="q32"></a>
### Q32. How to configure link aggregation? (Huawei Eth-Trunk / Cisco Port-Channel / H3C Bridge-Aggregation)
**Appearance**: Shanghai Nair Q6 | Nanjing Ruihai Q12 | H3C test Q7

**Reference answer**:
- **HUAWEI VRP**:
  ```
  interface Eth-Trunk 1
   mode lacp-static
   trunkport GigabitEthernet 0/0/1 to 0/0/2   # 或分别在成员口下 eth-trunk 1
  interface Eth-Trunk 1
   port link-type trunk / access ...（业务配置在聚合口上）
  ```
- **Cisco**:
  ```
  interface range Gi0/1 - 2
   channel-group 1 mode active
  interface Port-channel 1
   switchport trunk allowed vlan ...
  ```
- **H3C**: `interface Bridge-Aggregation 1` → `link-aggregation mode dynamic`; member mouth `port link-aggregation group 1`.
- **Aggregation success conditions**: The aggregation modes at both ends match (LACP static/dynamic, or manual); the member interfaces **rate, duplex, VLAN/Trunk configuration, and MTU** are consistent; the opposite end is connected to the same device/same aggregation group.
- **Function**: Bandwidth overlay, link redundancy, load sharing (based on source/destination MAC, IP, port hash), loop prevention and STP simplification; **Common reasons for failure to aggregate**: inconsistent rate/duplex, one end of Trunk and one end of Access, the port is blocked by STP, and the correct mode is not specified.

<a id="q33"></a>
### Q33. What is LACP? How to interact (LACPDU fields)? What happens when the configurations at both ends are inconsistent?
**Occurrences**: H3C test side Q7, Q8 | H3C test side 2 Q6

**Reference answer**:
- **LACP (IEEE 802.3ad / 802.1AX)**: Dynamic Link Aggregation Control Protocol, which uses **LACPDU** (slow 30s / fast 1s) to allow both ends to negotiate which member links can join the aggregation group.
- **System priority/port priority**: System ID = LACP system priority + system MAC (the smaller one is the main one); Port priority + port number determines Selected/Unselected (it also depends on the rate/duplex consistency).
- **LACPDU key fields**: Actor (local) System ID, Key, Port ID, Port Priority, **Port State**; Partner (opposite) the same as above; **Port State bit**: LACP_Activity (active/passive), Timeout (short/long timeout), Aggregation (aggregable), **Synchronization (synchronization/availability)**, Collecting (receiving), Distributing (sending), Expired, Defaulted.
- **Status**: Selected (selected for forwarding) / Unselected (standby); aggregation groups are distinguished by Key (same rate, same attribute).
- **How ​​the inconsistency manifests**: When the parameters at both ends do not match, the Synchronization bit of the **Port State in the LACPDU of the opposite end/local end is not set** (or the Partner information is inconsistent, and the Port ID is not in Selected), the member port is Unselected, and the traffic is not forwarded; Selected/Unselected and the opposite end information can be seen through `display eth-trunk`, `display lacp statistics`/`show lacp neighbor`.
- **Mode**: Active (actively sends LACPDU)/Passive (only responds after receiving), Passive will not be established at both ends; manual mode does not send LACPDU, does not check the opposite end, and is prone to single pass/loop.
- **Original interview performance**: The LACP field and Synchronization bit were not answered correctly. I only knew "Tie two links into one" and needed to fill in "Negotiation, Selected/Unselected, LACPDU".

<a id="q34"></a>
### Q34. What are the differences between the three first-hop redundancy protocols VRRP, HSRP, and GLBP? How to configure?
**Appearance**: Shanghai Nair Q8

**Reference answer**:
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
- **Common ground**: virtual IP + virtual MAC, host gateway points to virtual IP; uplink failover is achieved through priority/tracking interface (track).
- **Huawei VRRP example**: `interface Vlanif10` → `vrrp vrid 1 virtual-ip 192.168.10.254` → `vrrp vrid 1 priority 120` → `vrrp vrid 1 preempt-mode timer delay 20` → `vrrp vrid 1 track interface GigabitEthernet0/0/1 reduced 30`; Cisco: `vrrp 1 ip ... / hsrp 1 ip ... / glbp 1 ip ...`.
- **Error-prone points**: In the original interview, I only remembered the name and "GLBP can be forwarded at the same time", and I couldn't answer the configuration and role (Active/Standby, AVG/AVF) at all.

<a id="q35"></a>
### Q35. What types of BPDU are there in STP? Do you understand TC messages (topology changes)?
**Appearance**: Beijing H3C Q5

**Reference answer**:
- **BPDU Type**:
1. **Configuration BPDU (Configuration BPDU, 802.1D)**: The root bridge sends out (Hello Time) every 2s. The fields include Root ID, Root Path Cost, Bridge ID, Port ID, Message Age, Max Age (20s), Hello (2s), and Forward Delay (15s).
2. **TCN BPDU (Topology Change Notification, 802.1D)**: sent to the upstream root bridge step by step when the non-root bridge port is up/down; after receiving it, the root bridge will confirm with the **TCA bit** (set in the configuration BPDU), and set the **TC flag** in the subsequent configuration BPDU for Max Age+Forward Delay, allowing all switches to temporarily change the MAC table aging time to Forward Delay (15s) for fast refresh.
3. **RST BPDU / MST BPDU (802.1w / 802.1s, version 3)**: unified type (MST BPDU), with Flags (Proposal/Agreement/Role/Learning/Forwarding) and **TC flag**; RSTP Downport role (Root/Designated/Alternate/Backup), status (Discarding/Learning/Forwarding), edge port, P/A rapid convergence.
- **TC of RSTP**: When a port enters Forwarding from Learning or detects a topology change, the TC flag is set to flood RST BPDU, and the switch that receives the TC immediately **rapidly ages (clears) the MAC table entries of the non-edge port** (faster than the 802.1D timer).
- **Other anti-loop/protection**: BPDU protection (edge ​​port receives BPDU that is err-disable), root protection (Root Guard, anti-suboptimal root), loop protection, TCN protection; **Loop phenomenon**: broadcast storm, MAC drift, high CPU, service interruption.
- **Original interview performance**: I only remember "STP anti-ring", and I didn't answer the BPDU classification and TC at all, which is an obvious shortcoming.

<a id="q36"></a>
### Q36. What is switch stacking? What's the purpose? What are the risks?
**Appearance**: Nanjing Ruihai Ermian Q4

**Reference answer**:
- **Concept**: Virtualize multiple switches into one **logical device** through stacking lines/service ports (Huawei iStack/CSS, H3C IRF, Cisco StackWise/StackWise Virtual), and uniformly manage IP, unified configuration, and unified forwarding tables.
- **Purpose/Benefits**: ① Simplify management and operation and maintenance (one logical device); ② Port density expansion, on-demand expansion; ③ **Cross-device link aggregation** (M-LAG/cross-chassis Eth-Trunk) replaces STP to achieve full link utilization and active-active; ④ Device-level redundancy/high availability (active/standby master control, stack member failover); ⑤ Eliminate layer 2 loops.
- **Risk**: Stack split (split-brain) → **MAD (Multi-Master Detection)** mechanism isolation is required; upgrade/restart may interrupt the entire machine business, resulting in a large maintenance window; stacking line quality has a stable impact; cross-cabinet deployment is limited by cable distance.
- **Difference**: Stacking is "horizontal virtualization" into one; VRRP/HSRP is a gateway redundancy protocol; M-LAG is cross-device aggregation (control plane is independent).

<a id="g6"></a>
## Group 6 Access Network and Application Protocol (DHCP/Authentication/Multicast/OLT)

<a id="q37"></a>
### Q37. How many messages does DHCP have? What is the complete interaction process?
**Appearance**: iSoftStone First Page Q8 | iSoftStone Second Side Q4 | H3C After-Sales Outsourcing Q3 | Beijing H3C First Side Q8

**Reference answer**:
- **Four core messages (DORA)**:
1. **Discover**: The client broadcasts to find the server (source 0.0.0.0, destination 255.255.255.255, UDP **67/68**, client 68 → server 67).
2. **Offer**: The server selects an IP from the address pool and broadcasts/unicasts a reply (including IP, mask, gateway, DNS, and lease period).
3. **Request**: The client broadcasts a formal request for the address (at the same time, it announces which server is selected and other servers release it).
4. **ACK**: The server confirms, and the client starts to use and do free ARP conflict detection.
- **Other messages**: **NAK** (rejection, if the address has expired, the client resends Discover), **Release** (active release), **Decline** (rejection when an address conflict is detected), **Inform** (only the configuration is taken but not the address).
- **Status**: Init → Selecting → Requesting → Bound → Renewing (T1, 50% of the lease period) → Rebinding (T2, 87.5%) → Expired.
- **Wireshark broadcast**: Discover/Request is broadcast (unicast is not possible without IP); Offer/ACK depends on the client flag (broadcast flag) and the network.
- **Original interview performance**: Say Discover as Hello and miss ACK; remember **the order and function of the four words D-O-R-A**.

<a id="q38"></a>
### Q38. What is the difference between DHCP Relay and ordinary DHCP? How to troubleshoot if the terminal cannot obtain the address in the relay scenario?
**Appearance**: iSoftStone Q8｜Beijing H3C Q9

**Reference answer**:
- **Ordinary DHCP limitations**: Discover is a broadcast, and **routers do not forward broadcasts**, so a server per network segment is required across network segments.
- **Relay principle**: The router/layer 3 switch interface is configured with `dhcp select relay` + `dhcp relay server-ip X` (Cisco: `ip helper-address X`); after receiving the broadcast, it changes the message ** to unicast** and sends it to the server, and fills in the relay interface IP** in the **giaddr field; the server determines the network segment where the client is located based on this, selects the corresponding address pool, sends the packet back to giaddr, and then relays it back to the client. Carrying **Option 82** identifies the client access location (VLAN/port).
- **Difference**: After relaying, Discover changes from "broadcast" to "unicast", and the server response reaches the relay first; the packet has more giaddr/Option82 information; the server must have the corresponding network segment address pool and return route.
- **Troubleshooting if the address cannot be obtained (segment packet capture + segment-by-segment verification)**:
1. **Client side**: Capture packets to see if the client sends Discover (whether the network card/link/VLAN is connected, and whether the terminal DHCP service is enabled);
2. **Access switch**: Whether the VLAN division/Trunk is allowed, whether the port is up, whether **DHCP Snooping** is enabled (the wrong configuration of the trusted port will lose Offer/ACK), whether the port security/DAI is restricted;
3. **Relay/gateway device**: `display dhcp server statistics` / `display dhcp relay`, relay configuration (server-ip, source interface), whether the route to the DHCP server is reachable, whether the ACL/firewall allows UDP 67/68, and whether the VRRP gateway matches the address pool;
4. **Server side**: Whether there is room in the address pool, whether the address segment/mask/gateway is mismatched, packet capture to see if Discover is received and Offer issued;
5. **Return**: Whether the server can return packets to giaddr (routing/session); after confirmation, compare step by step "at which hop the captured packet was broken."
- **Extensions**: DHCP conflicts/leases, DHCP relay Option 82 controls security.

<a id="q39"></a>
### Q39. How to configure the authentication method to log in to the switch/router (RADIUS/AAA/SSH)? What is 3A?
**Appearance**: Shanghai Nair Q7 | iSoftStone Q7

**Reference answer**:
- **3A**: Authentication (identity authentication), Authorization (authorization, what can be done/command level), Accounting (accounting/auditing, recording operations); common protocols **RADIUS** (UDP 1812 authentication/1813 accounting, only encrypted password), **TACACS+** (TCP 49, whole packet encryption, detachable 3A); local users are local authentication.
- **Huawei VRP key configuration**:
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
The RADIUS template also needs to specify authentication-scheme on the VTY/domain under `radius-server R1` in AAA view `domain xxx`.
- **Cisco Key Configuration**: `aaa new-model` → `radius-server host 10.0.0.100 key ...` → `aaa authentication login default group radius local` → `aaa authorization exec default group radius local` → `line vty 0 4` → `login authentication default`, `transport input ssh`; `enable secret`, `username admin secret ...`.
- **SSH principle**: The client connects via TCP 22 first, the server sends a public key, and both parties negotiate a session key (DH) encrypted channel. After the client verifies the identity of the server, it uses the password/public key for user authentication; replacing Telnet plain text. The switch needs to generate an RSA key pair and enable it as an SSH server.
- **Security Hardening**: VTY restricts source address ACL, SSH only allows v2, disables Telnet, password complexity and aging, minimized permissions, Console login authentication, aaa accounting records.
- **Original interview performance**: I can only speak "RADIUS remote authentication + SSH" and cannot write any commands; it is recommended to memorize a minimum available configuration framework.

<a id="q40"></a>
### Q40. Do you understand PoE? Have you ever been exposed to access authentication (802.1X)?
**Appearance**: iSoftStone Q7

**Reference answer**:
- **PoE (Power over Ethernet)**: Power is supplied while transmitting data through an Ethernet network cable, and **PSE** (power supply equipment: switch) supplies power to **PD** (powered equipment: IP phone, AP, camera, access control).
- **Standards**: IEEE **802.3af** (PoE, PSE 15.4W/PD 12.95W), **802.3at** (PoE+, PSE 30W/PD 25.5W), **802.3bt** (PoE++ 60/90W, Type3/4); non-standard (passive PoE) no handshake detection.
- **Process**: Detect legitimate PD → Classification (power level) → Power supply → Monitor overload/disconnection/short circuit; interface command line `poe enable` (may be enabled by default), `poe max-power`, `poe priority`.
- **802.1X**: Port-based access control, role Supplicant (client) / Authenticator (switch) / Authentication Server (RADIUS); EAP messages are encapsulated in EAPoL; the port only releases EAP/EAPoL traffic before the authentication is passed, and the port is authorized after passing the authentication; cooperates with dynamic VLAN/ACL. There are also MAC authentication and Portal authentication.
- No actual experience → Tell the truth during the interview, "I have learned the concepts in the course, but have never done them" and add the above points.

<a id="q41"></a>
### Q41. What is the role of IGMP? What versions are there? How is the work process?
**Appearance**: iSoftStone Q10

**Reference answer**:
- **IGMP (Internet Group Management Protocol)**: **The multicast member management protocol between **the host and the local router, allowing the router to know which hosts in this network segment have joined a certain multicast group; **IP protocol number 2**, multicast address `224.0.0.1` (all hosts), `224.0.0.2` (all routers). Encapsulated in IP unicast/multicast.
- **Version**:
- **IGMPv1**: The host actively sends Report, and the router sends Query (60s). There is report suppression; there is no leaving message, and it relies on timeout (180s silence).
- **IGMPv2**: Added **Leave Group** message; supports **specific group query** (last member query); 70s query, group timeout 260s.
- **IGMPv3**: supports **source filtering** (INCLUDE/EXCLUDE mode), the packet carries a source address list, and cooperates with SSM (source specific multicast).
- **Message**: Membership Query (General Query / Group-Specific / Group-and-Source-Specific), Membership Report (v1/v2), Leave Group (v2), v3 Report (including mode and source list).
- **Layer 2 Support**: **IGMP Snooping** monitors Report/Query to establish a "Multicast MAC/Group + Port" Layer 2 forwarding table, forwarding multicast only to member ports; optional Proxy; multicast is flooded in the VLAN when it is not enabled.
- **Verification**: `display igmp group`, `display igmp interface`, capture the packet and see Report/Query.

<a id="q42"></a>
### Q42. How to build a topology and simulate a multicast experiment? What is the difference between PIM-DM and PIM-SM?
**Appearance**: iSoftStone Q9 | Huaxun Q2 (application scenario)

**Reference answer**:
- **Topology**: EVE-NG has 5 routers in series/ring, each connected to a host (VPC or Linux VM as multicast source/receiver); multicast routing is enabled on all routers `multicast routing-enable` / `ip multicast-routing`, and PIM is enabled on the interface.
- **PIM-DM (dense mode)**: **Push model**, assuming that all network segments have receivers → first **flood** multicast → send at the fork without members **Prune** → **Graft** recovery when necessary; and **Assert** election assertion winner; suitable for densely populated and small networks.
- **PIM-SM (Sparse Mode)**: **Pull Model**, requires core **RP (Rendezvous Point)**. The receiver joins → Last-Hop Router sends Join to RP to establish a shared tree **RPT (*,G)**; the first hop router at the source registers the multicast to RP (Register); the traffic is delivered along the RP; then LHR can switch to **source tree SPT (S,G)** (SPT switching). RP discovery: static configuration, BSR/Auto-RP; Last-Hop needs to know the multicast source/RP address (IGMPv3/SSM, RP addressing).
- **Difference**: DM flood-pruning, no RP, simple but expensive; SM has RP, join on demand, suitable for large networks/sparse members (Internet mainstream), requires anti-loop/SPT switching.
- **Verification**: `display pim neighbor`, `display pim routing-table`, `display igmp group`; capture packets to see PIM Hello/Join/Prune (224.0.0.13, IP protocol number 103) and multicast messages.

<a id="q43"></a>
### Q43. Starting from the host requesting a multicast program, how do IGMP, PIM and multicast forwarding entries cooperate to deliver traffic?
**Appearance**: iSoftStone Q12

**Reference answer**:
1. **Host joining**: The host uses IGMP to send **Membership Report** (join group G); the access router (DR/Last-Hop) records the members and forms a **(*,G)** multicast routing table entry (interface list: downstream member port).
2. **Build a shared tree to the RP**: If the DR has a route to the RP, it sends **PIM Join(*,G)** to the RP hop by hop, and generates **(*,G)** entries along the way (the upstream port points to the RP, and the downstream port points to the receiver).
3. **Source registration**: The multicast source continues to send packets. The first-hop router (source DR) encapsulates the multicast packet in a **PIM Register** unicast message and sends it to the RP; the RP decapsulates and forwards it, and at the same time sends **Join (S, G)** to the source to establish the SPT from the source to the RP.
4. **RP delivery**: Traffic is delivered along the shared tree of the RP to the receiver; the RP can send **Register-Stop** to stop registration (when the shared tree is connected).
5. **SPT switching**: After receiving the traffic from RP, DR can directly send **Join (S,G)** to the source to establish **source tree SPT**. After completion, send Prune to cut off the dependence on RP on (*,G).
6. **RPF Check**: Multicast forwarding must pass **RPF (Reverse Path Forwarding)** Verification: Whether the arrival interface is the route outbound interface to the multicast source (S,G) or RP (*,G), otherwise the loop prevention is discarded.
7. **Multicast distribution completed**: Routers along the way copy and forward to member ports based on the **(S,G)/(*,G)** table entries; when leaving, the host sends IGMP Leave. If the last member query fails to respond, it will be pruned.
- **Memory**: **IGMP manages "who will receive it", PIM manages "where to pull it from", the forwarding table (*,G) points to RP, (S,G) points to the source**, RPF prevents loops.

<a id="q44"></a>
### Q44. How to simulate a host to join the multicast and send multicast traffic during multicast testing? Why doesn't ping work?
**Appearance**: iSoftStone Q11

**Reference answer**:
- **Reasons for not being able to ping**: Ping is ICMP Echo (unicast/point-to-point response model), **ICMP does not have multicast member joining semantics**, the host network card will not send IGMP Report, and the router will not have (*,G) table entries; some operating systems/routers do not respond to ICMP for multicast addresses, and routers may not forward/drop them; therefore, pinging multicast can neither trigger group addition nor verify multicast forwarding.
- **Correct approach**:
1. **Real machine/VM is used as the receiving end**: Run the program to send IGMP Report (such as VLC to open `udp://@239.x.x.x`, `iperf -u -B 239.x.x.x -c ...` to join from the receiving end, or use multicast tools such as `socat`); capture the packet and confirm to send the Report.
2. **Multicast source**: The sender uses tools to continuously send UDP streams to the group address (`iperf -u -c 239.x.x.x -t 60 -b 10M`, VLC stream push, traffic tester);
3. **Tester/Stress Test**: Spirent/Renesas tester simulates IGMP host join + multicast streaming;
4. **Router side simulation**: Configure `igmp static-group` (static join)/PIM static RP as a temporary replacement;
5. **Verification**: `display igmp group` has members, `display pim routing-table` has (*,G)/(S,G), the receiving end collects traffic, and the intermediate device captures packets; boundary: switch station/leave/source switch/rejoin.
- **Interview Transcript**: "Multicast testing must simultaneously simulate **members' IGMP joining** and **source-side multicast streaming**, and define the number of streams/packet loss/delay at the receiving end and whether the table entries are correct. Ping only tests connectivity and does not trigger the multicast control plane."

<a id="q45"></a>
### Q45. What is OLT / ONU / PON? How much do you know about access equipment?
**Appearance**: iSoftStone second side Q9｜Amazon first side Q2｜H3C test second side Q4, Q5｜Beijing H3C first side Q1

**Reference answer**:
- **OLT (Optical Line Terminal, optical line terminal)**: **central office access equipment** (Huawei **MA5800/EA5800** series, etc.) on the operator's computer room side, uplink IP/MPLS backbone network (GE/10GE/100GE), downlink PON port to connect to multiple ONUs through optical splitter; main functions: aggregate and upload user data, business activation (authentication, speed limit, VLAN) mapping, multicast, QoS), management ONT.
- **ONU/ONT (Optical Network Unit/Terminal)**: User-side equipment, also commonly known as "**Optical Mode**" (ONT is the terminal form of ONU); responsible for photoelectric conversion and connecting home Internet/IPTV/telephone services.
- **PON (Passive Optical Network)**: ODN is a passive optical distribution network (single-mode fiber + optical splitter, 1:32/1:64/1:128 splitting).
- **GPON**: downlink 2.5G/uplink 1.25G, GEM encapsulation, T-CONT/DBA dynamic bandwidth allocation;
- **EPON**: Uplink and downlink 1.25G symmetrical, Ethernet frame encapsulation;
- **XG-PON (10G/2.5G)**, **XGS-PON (10G symmetric)**, **50G PON** are evolutions.
- **Key concepts**: PON port, uplink port, optical splitter, ONT configuration template (line/service/traffic profile), **DBA (dynamic bandwidth allocation)**, T-CONT, GEM Port, service virtual port (service-port), VLAN mapping, authentication (SN/MAC whitelist), multicast VLAN/IGMP.
- **Job Connection**: Outsource OLT automated testing at Dongwan Huawei (Python debugging and testing framework to issue configurations, verify return values, and flow); during the interview, explain that "**The pit is OLT (MA5800), ONU is optical modem, and PON is GPON access**" and expand to feature testing.

<a id="g7"></a>
## Group 7 Network Security and Policy Control

<a id="q46"></a>
### Q46. What types of ACL are there? What is the number range? Which one should be used to limit only the source IP?
**Appearance**: Nanjing Ruihai 2nd Q6 | iSoftStone 1st Q17

**Reference answer**:
- **Huawei VRP (commonly used)**:
| Type | Number Range | Matching Conditions |
  |---|---|---|
| Basic ACL | **2000–2999** | Source IP address only (and anti-mask) |
| Advanced ACL | **3000–3999** | Source/destination IP, protocol number (TCP/UDP/ICMP), source/destination port, TCP flag, DSCP, etc. |
| Layer 2 ACL | 4000–4999 | Source/destination MAC, Ethertype, 802.1p |
| User ACL | 6000–6999 | Combined user groups |
| User-defined ACL | 5000–5999 | Custom rules |
- **Cisco IOS**: Standard ACL **1–99, 1300–1999** (only source IP, placed close to the destination); Extended ACL **100–199, 2000–2699** (source and destination IP/protocol/port, placed close to the source).
- **Restrict source IP only** → Huawei basic ACL (from 2000)/Cisco standard ACL.
- **Matching rules**: The end of Huawei ACL defaults to **permit any** (permit if no match); the end of Cisco implies **deny any**; Huawei `rule 5 permit source 10.0.0.0 0.0.0.255`, **smaller numbers are matched first** (default step size 5), and can also be sorted by `auto`; 0 in the anti-mask (wildcard) means that it must be matched, and 255 is ignored.
- **Application location**: interface inbound direction (inbound, close to the source, saving bandwidth) or outbound direction (outbound); can also be used for NAT, route filtering, PBR, snmp/ssh access control. `display acl 3000` View the hit count (`rule ... counting`).

<a id="q47"></a>
### Q47. What are the differences between ACL and route-map (route-policy) and their respective application scenarios?
**Appearance**: iSoftStone Q17

**Reference answer**:
- **ACL**: purely **matching tool/condition list** (permit/deny source and destination addresses, protocols, ports), commonly used for interface traffic filtering (traffic-filter/access-group), NAT, login restrictions, routing filtering (`distribute-list`), QoS classification (traffic classifier).
- **route-map / route-policy**: **match + action** (if-match ACL/ip-prefix/community, `set` Local_Pref, MED, next-hop, community, metric, preference), used to **change attributes when redistributing routes, routing policy filtering, BGP inbound and outbound policies**; each node has permit/deny, and the default is deny at the end.
- **Coordination method**: ACL is used as the `match` condition of route-map; prefix-list matching can also be used directly. ACL matches data plane packets; route-policy is mainly used in **control plane routing** (import/export/redistribution) or PBR.
- **Typical scenarios**: ACL - restrict external network access to internal network ports, restrict SSH sources, NAT address translation matching, interface inbound filtering; route-policy - OSPF redistribution only introduces certain network segments and sets cost/type, BGP sets Local_Pref by community, and filters routes.

<a id="q48"></a>
### Q48. What are the differences between static routing, policy routing (PBR), and routing policy (Route-Policy)? Priorities and applicable scenarios?
**Appearance**: iSoftStone Q18 | H3C after-sales outsourcing Q7 | Beijing H3C Q7

**Reference answer**:
- **Static routing**: Manually configured by the administrator `ip route-static 目的 掩码 下一跳`, which is part of the **routing table** and forwarded according to the longest match of the **destination address; suitable for small networks, default routes, stubs, and backup floating static routes (with preference).
- **Policy-Based Routing (PBR)**: Route selection based on **source address/destination address/protocol/port/packet length/VLAN, etc. **policy, action `apply next-hop / apply output-interface`, directly specify the forwarding exit, **priority to the routing table** (effective under interface `ip policy-based-route`). Scenario: Dual exits are diverted according to the source network segment, different operators are used according to the business, and the entire network traffic is scheduled and escaped. Belongs to the **forwarding (data) plane**.
- **Routing policy (route filtering/Route-Policy/Route-Map)**: **does not forward packets directly** and is used for routing protocols to filter and change attributes** (set metric/cost/local-pref/community, add or filter prefixes) when redistributing/introducing/publishing/receiving; it belongs to the **control plane**.
- **Priority**: When forwarding data, **PBR > Routing Table (both static and dynamic)**; Static and dynamic routing tables rely on **Preference/Administrative Distance + Metric Value** to compare (Huawei static default 60, OSPF 10/150, etc.; Cisco static 1, OSPF 110, EBGP 20, IBGP 200).
- **One sentence**: "PBR forwards data according to policies. Routing policies govern how routes are selected/sent. Static routing is the basis for destination-based forwarding."

<a id="q49"></a>
### Q49. How much do you know about network security? How well do you master firewalls?
**Appearance**: Nanjing Ruihai Q8 | Nanjing Ruihai Q13 | Shenzhen CA Q5

**Reference answer**:
- **Firewall basics**: **Security domain** (Trust intranet/Untrust external network/DMZ external service area/Local device itself); **Security policy** based on five-tuple (source/destination IP, source/destination port, protocol) + user/time/application (NGFW); Denied by default, explicitly allowed; **Session table** (status detection, table creation for the first package, subsequent table forwarding); **NAT** (source NAT for Internet access, destination NAT Publishing server, two-way NAT).
- **High availability and reliability**: dual-machine hot backup (VRRP/HRP active and backup), uplink and downlink dual links, ByPass.
- **Attack and defense surface**: IDS (detection, bypass) vs IPS (blocking, series); WAF (Web application protection); anti-virus/anti-botnet/anti-DDoS/vulnerability scanning; Internet behavior management/access control (802.1X/NAC); bastion host (operation and maintenance audit); log audit (log retention is required for ≥6 months).
- **Common security practices**: Network partitioning and zoning (business/management/server/DMZ/office isolation, VLAN + ACL minimum permissions), management plane security (SSH, AAA, ACL restricted sources), closing redundant ports/services, patch and baseline verification, minimizing account permissions, log auditing, backup, and Level 3 Protection 2.0 (identity authentication, access control, security audit, intrusion prevention, data backup).
- **Interview Technique**: Admit that "mainly focus on routing and switching (CCIE direction), security is a weak point" but give the above structured understanding and propose plans that have been done/learned.
- **Financial/electricity and other industry projects**: It will also involve the "Safety Protection Regulations for Power Monitoring Systems", "Security Partition, Network Dedicated, Horizontal Isolation, Vertical Authentication", grade guarantee evaluation, etc.

<a id="q50"></a>
### Q50. Computer room network planning: What equipment should be purchased and how to connect it? What equipment should be purchased for security?
**Appearance**: Shenzhen CA side Q2–Q4

**Reference answer**:
- **Equipment Purchase List** (by level):
1. **Exit/WAN**: Exit router (dual machine), dedicated line/multiple operator links, VPN gateway;
2. **Border Security**: Firewall (dual-machine HA), IPS/IDS, WAF (external Web), anti-DDoS/traffic cleaning, Internet behavior management, terminal access, bastion host, log audit, database audit;
3. **Core and Aggregation**: 2 core switches (stack/virtualization/VSU), aggregation switch, access switch, PoE switch (AP/phone/camera);
4. **Wireless**: AC + AP (when necessary); **Flow control/load balancing**: link load/server load balancing;
5. **Server area**: servers, storage (SAN/NAS), virtualized servers, backup equipment; **computer room supporting equipment**: cabinets, PDU, UPS, precision air conditioners, dynamic environment monitoring, fire protection, integrated wiring (fiber optic/copper cable), patch panels;
6. **Operation and maintenance management**: NMS network management, monitoring and dialing test, springboard machine/bastion machine, configuration backup, clock NTP.
- **Connection method (typical three-tier architecture)**:
`Internet/专线 → 出口路由器 → 防火墙（HA）→ 核心交换机（双机堆叠/VRRP）→ 汇聚/接入 → 终端`; The server area/DMZ is connected to an independent firewall security zone next to the core; core and aggregation dual uplinks, cross-device Eth-Trunk/VRRP; independent management VLAN, monitoring/operation and maintenance out-of-band.
- **Security device access method**: Firewall/IPS serial connection (online blocking), IDS/audit/log bypass mirroring; WAF serial connection or reverse proxy in front of the Web; bastion host bypass operation and maintenance area.
- **Design principles**: High availability (no single point: dual machines, dual links, dual power supplies), partition isolation (VLAN + ACL + security domain), scalability, standardization, consistent redundancy and backhaul routing, address planning/VLAN planning reservation.
- **Original interview performance**: Only answered "routers, switches, servers, firewalls", without distinguishing between core/aggregation/access, and did not mention DMZ/dual machine/security zone/bastion host/audit.

<a id="q51"></a>
### Q51. When a customer gives you a server, how do you do a security check (security check/reinforcement) for him?
**Appearance**: Ai Bo on the Cloud Q6

**Reference answer**:
1. **Asset and baseline check**: System version/kernel/patch; account and password policy (redundant accounts, empty passwords, root remote), sudo permissions, SSH configuration (disable root direct login, disable password only keys, change ports), close unnecessary services and ports, firewall policy (iptables/firewalld), SELinux, logs and auditing (rsyslog/auditd), scheduled tasks, and file permissions.
2. **Vulnerability Scanning**: Use **Nessus / OpenVAS / NSFOCUS RSAS** to scan for system vulnerabilities, weak passwords, and configuration defects; use AWVS/AppScan for web applications to check for SQL injection/XSS/violation of privileges; output scan reports and classify them (high risk/medium risk/low risk).
3. **Trojan/backdoor/abnormal troubleshooting**: `ps`/`top` Look at abnormal processes, `ss`/`netstat` Look at abnormal external connections, `crontab`/`/etc/rc.local`, startup items, `last`/`/var/log/secure`/`history`, rootkit detection (chkrootkit/rkhunter), file integrity verification (md5sum/AIDE, `rpm -Va`).
4. **Reinforcement and rectification**: patch upgrade, weak password rectification, minimum permissions, service minimization, firewall policy configuration, log outgoing audit, important file backup; output **reinforcement plan + retest**.
5. **Tools/Process**: Asset sorting → Baseline verification → Missing scan → Penetration/manual verification → Risk assessment report → Reinforcement → Secondary verification; meet customer compliance (classification guarantee evaluation) requirements.

<a id="g8"></a>
## Group 8 Data Center, Cloud, Virtualization and WAN Architecture

<a id="q52"></a>
### Q52. Tell us about the Spine-Leaf (leaf spine) network architecture?
**Appearance**: Nanjing Ruihai Ermian Q1

**Reference answer**:
- **Structure**: Two-layer Clos network - **Spine (spine, core switching layer)** and **Leaf (leaf, access/server layer)**; each Leaf is interconnected with **all** Spine, **Leaf are not interconnected**; the server/firewall is connected to the Leaf downstream port.
- **Forwarding**: All use Layer 3 routing (eBGP/OSPF neighbors are established between Leaf-Spine), data packets are routed hop by hop; **ECMP** equal cost multipath is used to distribute traffic hash to multiple Spine paths, linear expansion of bandwidth, **convergence ratio design (1:1 non-blocking)**.
- **Why no loop**: It is physically fully connected but does not form a Layer 2 loop (Layer 3 point-to-point interconnection), and does not require STP to block any ports.
- **Underlay / Overlay**: Underlay = physical IP network (Leaf-Spine layer 3), Overlay = **VXLAN/EVPN** (tenant layer 2/layer 3 virtualization), Leaf also serves as VTEP; architecturally, **Spine is only responsible for high-speed forwarding, and Leaf carries terminals/gateways/VTEP**.
- **Advantages**: "Leaf→Spine→Leaf" three-stage fixed hop count between any two servers, predictable low latency; bandwidth can be expanded horizontally (adding Spine or adding Leaf); natural support for virtual machine/container migration; clear fault domain.
- **Design points**: The number of spines and port density determine the scale, convergence ratio calculation, routing loop prevention/clear address planning, BGP route reflection/AS number design, and firewall/exit Border Leaf.
- **Original interview performance**: I know that leaf spines are not connected and have no loops, but ECMP/Underlay/Overlay is not expanded.

<a id="q53"></a>
### Q53. Is Spine-Leaf more suitable for east-west or north-south traffic? How is it different from the traditional three-tier architecture?
**Appearance**: Nanjing Ruihai Ermian Q2, Q3

**Reference answer**:
- **Suitable for east-west traffic**: Internal server-server in the data center (virtual machine migration, distributed storage copy synchronization, microservice invocation, big data cluster, AI training/inference east-west), characterized by large traffic, burst, traffic pair four-wheel drive, matrix type (any-to-any). **North-south** is for users/external access to and from the data center. Spine-Leaf can still carry it through the border firewall/load balancing/egress, but its core advantage is the east-west direction.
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

<a id="q54"></a>
### Q54. How much do you know about virtualization? What is the difference between Type 1 virtualization and Type 2 virtualization? Have you ever deployed?
**Appearance**: Nanjing Ruihai Side 1 Q11 | Nanjing Ruihai Side 2 Q7

**Reference answer**:
- **Type 1 (bare metal)**: Hypervisor runs directly on hardware, no host OS required → **ESXi (VMware vSphere), KVM (Linux kernel module), Xen, Hyper-V**; good performance, used in data centers/clouds, enterprise-level features vMotion/HA/DRS.
- **Type 2 (host type)**: Install the host operating system first, and the hypervisor runs on it as an application → **VMware Workstation, VirtualBox, Parallels**; easy to install, used for personal development and testing, large performance loss, host crash affects the virtual machine.
- **Core concepts**: Virtualization resource pool (CPU/memory/storage/network); CPU virtualization requires **Intel VT-x / AMD-V** hardware assistance; full virtualization/paravirtualization (virtio driver); virtual switch (Linux bridge/OVS/vSwitch); **vMotion online migration**, HA High availability, snapshots, clones, templates; **Virtual machine network mode**: Bridge (same as the host, visible to the outside), NAT (shared host IP outbound), Host-Only (host communication only), Internal.
- **Deployment experience (truthful)**: I have only seen it online/installed a desktop virtual machine (VMware Workstation) on a virtual machine. I have never installed ESXi on a production server. It can be said that "you need to enter the BIOS to open VT-x, install ESXi and configure management IP, vCenter management, create standard switches and port groups, upload ISO to build VM, and install VMware Tools."
- **Note**: Strictly speaking, KVM belongs to Type 1 (built-in hypervisor in the kernel, non-independent bare metal kernel), and can be mentioned in the interview.

<a id="q55"></a>
### Q55. How much do you know about storage? What are RAID 0/1/4/5/6/10 and what are the differences?
**Appearance**: Nanjing Ruihai Q10

**Reference answer**:
| Level | Minimum disk | Available capacity | Fault tolerance | Read and write characteristics | Scenario |
|---|---|---|---|---|---|
| **RAID 0** | 2 | N | **None** (all bad blocks are lost) | The fastest parallel reading and writing | Temporary/cache, not used for business data |
| **RAID 1** | 2 | N/2 | 1 (per group of mirrors) | Reading speed, writing is slightly slower | System disk, small capacity and high reliability |
| **RAID 4** | 3 | N-1 | 1 | The dedicated parity disk has become a write bottleneck and writes slowly | Has been replaced by 5 |
| **RAID 5** | 3 | N-1 | 1 | Distributed verification, fast reading **write penalty** (read old data + verification + write twice for each write) | General business, cost/reliability balance |
| **RAID 6** | 4 | N-2 | **2** (double parity) | Larger write penalty, safe reconstruction | Large capacity disk (4TB+)/important data |
| **RAID 10 (1+0)** | 4 (even number) | N/2 | 1 for each group of mirrors (usually ≤1~2) | Best for reading and writing, highest cost | Database, high IOPS business |
- **Concepts**: striping, mirroring, parity, **Hot Spare**, **rebuild**, write penalty, array card (hard RAID) cache writeback and battery protection (BBU).
- **Evaluation**: RAID ≠ backup (cannot prevent accidental deletion/ransomware/computer damage); large-capacity SATA disks take a long time to rebuild and are prone to failure again; and there is no risk of "reconstruction" → RAID6/RAID10 is preferred in the industry.
- **Extension**: Distributed storage (Ceph) three copies/EC erasure coding; block/file/object storage (SAN/NAS/object).

<a id="q56"></a>
### Q56. What does the database know? How to achieve high availability in relational databases?
**Occurrences**: Nanjing Ruihai Side Q12｜Nanjing Ruihai Side Q8 (database usage level)

**Reference answer**:
- **Mastery level (truthful)**: I have taken courses on MySQL, PostgreSQL, and openGauss, and I know basic SQL additions, deletions, modifications, and table creation/primary keys and foreign keys/indexes; I used MySQL for my graduation project; I have no DBA-level operation, maintenance, and tuning experience.
- **MySQL High Availability Solution**:
1. **Master-slave replication (asynchronous)**: The main library writes binlog → the slave library IO thread pulls and writes relay log → SQL thread playback; read and write separation (ProxySQL/MyCat/ShardingSphere/MaxScale/middleware).
2. **Semi-synchronous replication**: Transaction success will be returned only after at least one slave database confirms the disk placement, reducing the risk of data loss (rpl_semi_sync_master).
3. **MHA**: High-availability master-slave management tool, automatically selects a new master + VIP drift + compensation log in case of master database failure (relies on MySQL replication).
4. **MGR (MySQL Group Replication)**: Single-master/multi-master strong consistency solution based on Paxos/group communication, combined with **MySQL Shell InnoDB Cluster/Router** to achieve automatic master selection and failover.
5. **Dual master + Keepalived/VRRP**: mutual master and slave, VIP drift; need to deal with double write conflicts/auto-increment ID settings.
6. **Cloud RDS**: Active and standby instances in multiple availability zones of cloud vendors, automatic switching.
- **Other databases**: PostgreSQL uses WAL streaming replication + Patroni/etcd/repmgr; openGauss active/standby/one active multiple standbys + DCF replication; Oracle RAC shared storage multi-instance/Data Guard active/standby.
- **Auxiliary**: backup and recovery (mysqldump, XtraBackup, full + incremental), monitoring (MGR status, replication delay), split-brain protection (quorum/arbitration), failover drills, sharding databases and tables (ShardingSphere/MyCat).

<a id="q57"></a>
### Q57. Do you understand SDN / SD-Access / SD-WAN / VXLAN? Let’s talk about their respective principles and compositions.
**Appearance**: Nanjing Ruihai Q7

**Reference answer**:
- **SDN Core**: **Separation of control plane and forwarding plane** + centralized controller + programmable interface; three-layer architecture: **Application layer** (business/orchestration), **Control layer** (controller, northbound REST API for applications, southbound **OpenFlow / NETCONF / OVSDB / BGP-LS / PCEP** control device), **Infrastructure layer** (switches/routers/virtual switches perform forwarding).
- **VXLAN**: Overlay technology, encapsulates Layer 2 Ethernet frames into UDP/IP, **24-bit VNI (can support 16 million tenants)**, default destination UDP port **4789**; endpoint **VTEP** (NVE, usually Leaf/Gateway) is responsible for encapsulation and decapsulation; **BGP EVPN** serves as the control plane to learn MAC/IP/VTEP location, supports tenant isolation/virtual host migration; solves VLAN 4096 Limit the migration of Layer 2 domains across Layer 3.
- **SD-Access (Cisco)**: Network automation/policy platform centered on **DNA Center** + **Fabric** (Underlay: IS-IS Layer 3 routing; Overlay: VXLAN); control plane uses **LISP** (Map-Resolver/Map-Server + Border Leaf); Node roles: **Edge node Edge** (connected to end users), **Border node Border** (connected to external/egress), **Control node Control-Plane** (LISP mapping server + Pub/Sub), **Intermediate node Intermediate** (Underlay forwarding, can also be used as Border); **ISE** does identity authentication + identity-based policy (SGT group label/security group gateway); can unify Fabric across campus wired and wireless.
- **SD-WAN**: Automation for enterprise wide area networks, control layer (vManage/controller) + orchestration + **vEdge/cPE**; core capabilities: **Multi-link hybrid access** (MPLS, Internet, 4G/5G coexistence), **Application identification + policy routing** (low latency/packet loss automatic switching), **IPsec VPN Overlay full interconnection**, zero-touch deployment (ZTP), centralized configuration delivery, visibility SLA; replaces traditional static MPLS networking and is more suitable for multi-branch/cloud access.
- **Architecture value**: Business intent → Controller → Automatic network delivery; reduce operation and maintenance complexity and end-to-end policy consistency.
- **Original interview performance**: A direct answer of "never learned" is obviously blank; at least you must be able to speak about concepts such as "control/forwarding separation, OpenFlow, VXLAN encapsulation, SD-WAN multi-link routing".

<a id="q58"></a>
### Q58. How to deploy an MPLS L3VPN network? What technologies are involved?
**Appearance**: H3C test side 2 Q1

**Reference answer**:
- **Role**: **CE** (customer edge equipment, belongs to the customer), **PE** (operator edge, connected to CE), **P** (operator backbone, only transfers tags).
- **Core Technology**:
1. **VRF**: Build an independent routing table (VRF name + RD) for each customer on the PE to isolate the address space;
2. **RD**: 8 bytes (AS:NN or IP:NN), add a unique prefix to the private network prefix to form a **VPNv4 address**, used to distinguish different customers on the same network segment;
3. **RT (Route Target)**: BGP extended community attribute, **export RT** publishes along with routes, **import RT** decides to receive, and controls the release/introduction of VPN routes (can be used as Hub-Spoke, Extranet);
4. **MP-BGP**: Address family **VPNv4** (AFI=1, SAFI=128) transmits VPN routes + private network labels between PEs; iBGP full interconnection/RR between PEs;
5. **MPLS label stack**: The outer optional (public network label/Node-SID established by LDP/RSVP-TE/SR) is used for PMTU PE→PE, **Inner VPN label** (MP-BGP allocation) allows the egress PE to identify the target VRF/CE;
6. **Data forwarding**: CE sends a normal IP packet → the inbound PE checks the VRF table and presses "VPN label + IGP label" → P switches according to the outer label → the outbound PE pops the outer layer and checks the VRF according to the inner VPN label → forwards it to the CE;
7. **Route source**: OSPF between CE-PE (MP-BGP extended community loop prevention: Domain-ID/Shame-link/DN-bit), eBGP, static, RIP; redistributed into VRF;
8. **LDP Basics**: Public network IGP (OSPF/IS-IS) + LDP to establish LSP, ftbid/TTL, etc.
- **Deployment steps**: Configure operator IGP + LDP (or SR) → Build VRF on PE, bind interface → Configure MP-BGP neighbor, enable vpnv4 address family → Configure VPN instance and RT → CE-PE routing protocol interoperability → Verification: `display bgp vpnv4 all peer`, `display ip routing-table vpn-instance X`, `display mpls lsp`, ping/capture packets to see the double-layer label.
- **Extension**: Cross-domain Option A/B/C (VRF-to-VRF, MP-BGP neighbor, PE-CE); L2VPN (VPLS/VLL); Segment Routing MPLS (SR-MPLS) instead of LDP.

<a id="q59"></a>
### Q59. When you enter a new country (such as Thailand) and choose an IDC computer room construction site, what dimensions will you consider?
**Appearance**: Baishan Yunyan Q11, Q12

**Reference answer**:
- **Network resources (CDN/IDC are the most critical)**: local operator (ISP) quantity and quality, available bandwidth/bandwidth unit price, **IXP (Internet Exchange Center)** nodes and local interconnection, **international exit/submarine cable landing station** location and redundancy, whether the optical cable route is multi-path accessible, RTT and delay to the main user group/other POPs.
- **Power and reliability**: Mains dual circuit/stability and blackout frequency, **UPS/diesel generator** configuration, electricity price, expansion margin; natural disasters: **floods (Thailand needs special attention), typhoons, earthquakes, sea level rise** and other historical disaster records, geological conditions and altitude.
- **Policies and Regulations**: Foreign investment access/license restrictions, land property rights/lease, data localization and cross-border data compliance, construction approval, taxes and incentives, customs clearance/equipment import.
- **Cost**: land price, construction, electricity, manpower, bandwidth, cabinet rent, TCO; reserved space for expansion.
- **Operation and Support**: to the airport/transportation, recruitment of professional operation and maintenance personnel, upstream and downstream network ecology, park security/fire compliance, impact of temperature, humidity and climate on cooling (PUE), whether to rent a third-party IDC computer room (Tier level) vs. self-built.
- **Business requirements**: Covering population density/user distribution, key customer locations, cloud vendor interconnection points (cloud on-ramp), back-to-origin and origin site locations, and competitive product layout.
- **CDN point selection principle supplement**: CDN nodes should be as close as possible to end users (near access/aggregation, densely populated cities)**, close to local ISP aggregation and IXP, have multi-line access (Telecom/China Unicom/China Mobile multiple upstreams), have sufficient return-to-origin bandwidth and dedicated lines, and return-to-origin paths can be optimized; iteratively adjust nodes and weights based on real-time detection (RTT/packet loss/availability) of the scheduling system.
- **Information channels**: local operators/ISP business and technical network departments, IXP/PeeringDB, public network maps and data (Cloudflare Radar, RIPE Atlas, APNIC/BGP routing data, Telegraphy/TeleGeography reports), local colleagues/partners, actual measurement traceroute/dial testing.
- **Original interview performance**: Only answered four points: "Transportation, electricity, natural disasters, local policies". There were too few dimensions and lacked network resources and cost compliance.

<a id="q60"></a>
### Q60. European countries are scattered and transnational networks are unstable. How to design a stable and reliable European computer room architecture? Do you know European operators/Vodafone?
**Appearance**: Baishan Yunyan Q15, Q16

**Reference answer**:
- **Layout principle: multiple POPs + core hubs**: Choose network hub cities to build core POPs - **Frankfurt (DE-CIX)**, **Amsterdam (AMS-IX)**, **London (LINX)**, **Paris, Dublin**, etc., covering Southeastern Europe/Northern Europe edge POPs.
- **High availability design**:
1. **Dual core + multi-edge**: At least 2 core POPs backup each other, edge to dual core dual uplink (DCI dedicated line/IPLC/MPLS/SD-WAN tunnel);
2. **Multi-operator multi-line**: Each POP has access to ≥2 mainstream operators, different physical paths, different upstream ASs, BGP multi-line + health detection (BFD/synthetic monitoring) automatic switching;
3. **Cloud + Local**: On the cloud/AWS Direct Connect as back-to-source/hot standby;
4. **overlay**: Use SD-WAN/IPsec tunnel to build a redundant logical topology on the public network without relying on a single line;
5. **Data Compliance**: GDPR, cross-border transmission SCC/data classification; sensitive logs/back-to-source localization; architecture diagram should reflect redundancy and boundary security;
6. **Monitoring and Disaster Recovery**: Cross-POP dial testing, Anycast DNS, centralized NOC remote operation and maintenance, configuration backup, drills; cost and manpower trade-off (do not blindly choose a big country, but need to balance ISP ecology/population/regulations).
- **European operator perceptions (truthful)**: Vodafone Group (Vodafone) is a European multinational operator that operates mobile/fixed networks in the UK, Germany, Italy, Spain, Portugal, Ireland and other countries; self-built network + some MVNOs rent local networks; 4G/5G coverage** is good in cities, weak in remote mountainous areas**; there is also DT (Deutsche Telekom) in Europe T-Mobile), Orange, Telefónica/O2, TIM, Proximus, KPN, Swisscom, etc., as well as national fiber/fixed networks (Openreach, etc.).
- **Original interview performance**: Only answer "Germany and France have good infrastructure, and labor costs do not need to be considered too much"; lack of multi-line redundancy, dedicated line interconnection, compliance and monitoring.

<a id="q61"></a>
### Q61. How to design the daily operation and network monitoring system in a global multi-computer room and dispersed user architecture? What monitoring indicators should we pay attention to?
**Appearance**: Baishan Yunyan Q17, Q18

**Reference answer**:
- **Monitoring system layering**:
1. **Data collection**: SNMP (device CPU/memory/port/optical power), Telemetry (gRPC high-speed collection), NetFlow/sFlow traffic, Syslog, **active dial test** (ICMP/TCP/HTTP/DNS/multicast detection of targets from nodes/probes in various places, synthetic monitoring), logs/indicators (Prometheus node_exporter/blackbox_exporter), intelligent ping/speed measurement;
2. **Platform**: Prometheus + Grafana timing + alarm (Alertmanager), Zabbix/Nagios/Cacti, ELK log, SolarWinds, cloud monitoring; **Unified NMS/CMDB/configuration backup**;
3. **Organization**: Headquarters centralized NOC + regional duty/graded response, 7×24 duty, alarm classification (P0 emergency ~ P4 prompt), deduplication/suppression/upgrade path, SOP, work order and review;
4. **Visualization**: global map + node health, link SLA dashboard, capacity trend, change/fault view, large screen.
- **Indicators**:
- **Equipment/Basic**: online rate, CPU/memory/temperature, power supply/fan, optical power (RX/TX), interface up/down, packet error/packet loss/CRC, board/abnormal alarm, BGP/OSPF neighbor state, number of routes/Flap;
- **Link/Network Quality**: bandwidth utilization, throughput, **latency RTT, jitter, packet loss rate**, availability, detection success rate, DNS resolution delay, TCP connection establishment delay, retransmission rate;
- **Business/Service**: HTTP status code (2xx/4xx/5xx), first packet/download delay, bandwidth/hit rate/return-to-origin rate (CDN), concurrent connections, certificate expiration, port survival;
- **Capacity/Trend**: hotspots/bottlenecks, capacity expansion forecast, electricity bill PUE;
- **SLA**: monthly availability 99.9%/99.99%, MTTR/MTTA, alarm response time.
- **Alarm management**: Static threshold + year-on-year/month-on-month/dynamic baseline, storm avoidance (same-origin aggregation, dependency suppression, maintenance silence), root cause analysis, and review improvement.

<a id="q62"></a>
### Q62. Have you ever used AWS or domestic cloud services? How is the cloud network different from the traditional network?
**Occurrences**: Amazon (based cloud data) side Q5

**Reference answer**:
- **Truthfully**: I have never used AWS production services. I have only used **DigitalOcean**'s VPS (Droplet) to build services. I am familiar with public network IP, firewall/security group, SSH login, and Linux basics; I usually use AWS documents/white papers to learn.
- **AWS Core Services**: **EC2** (Virtual Machines), **S3** (Object Storage), **VPC** (Virtual Private Cloud: Subnet, Route Table, Internet Gateway, NAT Gateway, Security Group SG, Network ACL, VPC Peering/Transit Gateway, VPN/Direct Connect), **ELB/ALB/NLB**, **RDS**, **Route 53** (DNS), **CloudFront** (CDN), **IAM**, **EKS/Lambda**.
- **Cloud network vs physical network**:
- The network in the cloud is SDN software defined: VPC isolation, routing tables, security groups (**stateful**, whitelist) and NACL (stateless) replace some firewalls;
- There is no physical switch/router to log in to, so troubleshooting relies on VPC Flow Logs, CloudWatch, and VPC Reachability Analyzer;
- Multi-Availability Zone (AZ)/Multi-Region design for high availability, low latency across AZs, and dedicated lines/tunnels across Regions;
- Hybrid cloud: Direct Connect/VPN to IDC and VPC.
- **Bonus points**: Have basic concepts of VPC/security groups/subnets/routing tables, and be able to move to cloud network operation and maintenance positions.

<a id="g9"></a>
## Group 9 Linux, Python and Automation

<a id="q63"></a>
### Q63. How well do you master Linux? What are the commonly used commands? How to change permissions?
**Appearance**: Nanjing Ruihai Q9 | Shenzhen CA Q7 | iSoftStone second Q8 | Cloud AiBo Q1, Q7

**Reference answer**:
- **Truthful positioning**: Attended Linux courses/Daily use Linux virtual machines and servers, **Proficient in basic commands and troubleshooting, Limited production-level operation and maintenance depth**.
- **Commonly used command categories**:
- File directory: `ls -la`, `cd`, `pwd`, `mkdir -p`, `cp -r`, `mv`, `rm -rf` (Shen), `touch`, `find`, `locate`;
- View/Filter: `cat`, `less`, `head/tail -f`, `grep -rn`, `wc`, `sort`, `uniq`, `awk`, `sed`, `cut`, `tr`;
- Disk/memory: `df -h`, `du -sh *`, `lsblk`, `fdisk -l`, `free -h`, `mount/umount`;
- Process/Performance: `ps -ef`, `top/htop`, `kill -9`, `nice`, `lsof`, `uptime`, `vmstat`, `iostat`, `sar`, `dmesg`;
- Network: `ip a/ip r`, `ifconfig`, `ping`, `traceroute/mtr`, `ss -tlnp`/`netstat`, `curl/wget`, `ssh/scp`, `telnet/nc`, `tcpdump`, `ethtool`, `arp`;
- User permissions: `useradd/usermod/passwd`, `groupadd`, `su/sudo`, `chmod/chown/chgrp`, `umask`, `id/who/w/last`;
- Services/Logs: `systemctl start/status/enable`, `journalctl -u`, `/var/log/messages|secure|dmesg`, `crontab -e`, `tar -zcvf/-zxvf`, `date/hostnamectl`, `vi/vim`.
- **Permissions**: `chmod` numbers (r=4 w=2 x=1: `755` directories/scripts, `644` ordinary files, `600` keys, `700` private directories) or symbols (`u+x,g-w,o-r`); `chown user:group file`, `chgrp`; special bits: SUID(4) execute as owner (such as passwd), SGID(2) Inherited group, Sticky (1) directory, only the owner can delete (/tmp); root's umask 022, normal 002.
- **Interview Note**: Don't just say `ls/cd`, click "View-Filter-Problem Location" to tell a link (such as checking that the disk is full: `df -h` → `du -sh /*` → `find` Large files → `lsof | grep deleted` to see if they have been deleted but not released).

<a id="q64"></a>
### Q64. What does df / free do? How can I check the disk size occupied by each folder, find large files and clean them with a shell script?
**Appearance**: Ai Bo on the Cloud Q1, Q7

**Reference answer**:
- **df -h**: View **used/available/mount points** (disk space) by file system; `df -i` See if **inode** is exhausted (there is space but the file cannot be created).
- **du -sh /path**: Statistics of **directory/file actual occupation**; `du -sh /* 2>/dev/null | sort -rh | head -20` looks for top-level large users; `du -ah /path | sort -rh | head -30` looks for large files.
- **free -h**: View physical memory, used, buff/cache, available, swap; `free -m` in MB.
- **Large file search**: `find / -xdev -type f -size +200M -exec ls -lh {} \; 2>/dev/null` (by size, `-mtime +30` by time).
- **Shell script cleaning (safe writing method: list first→confirm→then delete)**:
  ```bash
  #!/bin/bash
  LOG_DIR="/var/log"
  find "$LOG_DIR" -type f -name "*.log*" -size +100M -mtime +7 -print > /tmp/bigfiles.txt
  # 先人工确认 /tmp/bigfiles.txt，再执行删除；优先清空而不是删除正在写入的日志
  cat /tmp/bigfiles.txt | while read -r f; do : > "$f"; done
  # 或删除：xargs -r rm -f < /tmp/bigfiles.txt
  ```
You can also use `logrotate` to do regular log rotation. **Note**: Files that have been deleted but are still occupied by the process `lsof +L1` need to be restarted/reopened to free up space after being found; do not directly `rm -rf` produce files.
- **Original interview performance**: Can tell the use of df/free, but must be able to write scripts and large file sorting on the spot.

<a id="q65"></a>
### Q65. Do you know the hardware of Linux server? What hardware does the server consist of and how to check it?
**Appearance**: Ai Bo on the Cloud Q11

**Reference answer**:
- **Composition**: **CPU** (number of channels × number of cores, Intel Xeon/AMD EPYC/Kunpeng/Haiguang), **memory** (DIMM, channel, ECC), **hard disk/SSD** (SAS/SATA/NVMe, hot-swappable), **RAID card** (with cache/BBU), **network card** (1GE/10GE/25GE/100GE Electrical port/optical port, multi-port, network card aggregation), **Motherboard/PCIe**, **BMC/out-of-band management port (IPMI/iDRAC/iLO/iBMC)**, **Power supply (redundant 1+1)**, **Fan and cooling**, chassis/backplane; external SAN/NAS.
- **View Command**:
- CPU: `lscpu`, `cat /proc/cpuinfo`, `dmidecode -t processor`;
- Memory: `free -h`, `cat /proc/meminfo`, `dmidecode -t memory` (slot/capacity/rate);
- Disk: `lsblk`, `fdisk -l`, `df -h`, `lsblk -d -o NAME,SIZE,ROTA,MODEL`, `smartctl -a /dev/sda` (SMART Health), `cat /proc/mdstat`;
- RAID card: `lspci | grep -i raid`, manufacturer tool `storcli64 /c0 show` (LSI/Broadcom), `MegaCli -PDList`;
- Network card: `ip -br link`, `ethtool eth0` (speed/duplex/link), `lspci | grep -i eth`;
- Motherboard/BIOS: `dmidecode -t system/baseboard/bios`;
- Temperature/power supply/fan/sensor: `ipmitool sdr`, `ipmitool sensor`;
- Hardware error: `dmesg -T | grep -i error`, `sel`/`ipmitool sel list`.
- **Common server hardware failure phenomena**: memory ECC error (MCE), hard disk disconnection/SMART error/RAID degradation, power alarm, fan failure, network card link/packet loss, CPU temperature is too high and frequency reduction.
- **Extra points**: I said that I have installed a computer and am familiar with hardware structure and troubleshooting (memory/hard disk positioning).

<a id="q66"></a>
### Q66. How to troubleshoot when a user cannot log in to the server? What if you can't even ping? How to configure the network in Linux?
**Appearance**: Aibo on the Cloud Q10｜Senior Exchange H Q6 (Linux Distribution Network)

**Reference answer**:
- **Can ping but cannot log in (SSH failure)**:
1. Service: `systemctl status sshd`, `ss -tlnp | grep 22` Whether to monitor and whether the port has been changed;
2. Firewall/security group: `iptables -L -n`, `firewall-cmd --list-all`, cloud security group release 22;
3. Account: `id user` exists, `passwd -S` is locked/expired (`chage -l`), PAM locked (`faillock`/`pam_tally2`), shell is `/sbin/nologin`;
4. SSH configuration: `PermitRootLogin`, `AllowUsers/DenyUsers`, `PasswordAuthentication`, key permissions `~/.ssh` 700, `authorized_keys` 600, hosts.deny/allow, `MaxAuthTries`;
5. Resources: Disk full `df -h`/inode `df -i` (unable to write session), memory/number of processes exhausted `free`/`ps`, CPU 100%, `ulimit`;
6. Log: `/var/log/secure` (RHEL)/`/var/log/auth.log` (Ubuntu), `journalctl -u sshd`, `last`; capture packet `tcpdump port 22` to see if it has arrived/three-way handshake.
7. SELinux interception port, `sshd -t` configuration check.
- **Can’t even ping**:
1. This machine: `ip a` network card up/has IP, `ip r` is the default gateway correct, `ip neigh`/`arping` is the gateway MAC resolved;
2. Whether ICMP is disabled in the local firewall/security group (ping may be disabled but the business is accessible, use `nc -zv ip 22`/`telnet` to verify);
3. Link: network card light/speed, switch port, VLAN, optical module, cable; physical/virtual network mode (wrong NAT/bridging selection);
4. Intermediate network: `traceroute/mtr` Depends on which hop is broken, routing table/ACL/policy routing, NAT, and dual-exit backhaul routing are asymmetric;
5. Whether the target host is down/shutdown, network card down, IP conflict, ARP spoofing; MTU problem (small packets pass but large packets do not pass `ping -f -s 1472`); cloud VPC routing table/security group/NACL.
- **Linux Distribution Network**:
- Temporary: `ip addr add 192.168.1.10/24 dev eth0`, `ip link set eth0 up`, `ip route add default via 192.168.1.1`, `echo nameserver 8.8.8.8 >> /etc/resolv.conf` (invalid after restart).
- Permanent: RHEL/CentOS `/etc/sysconfig/network-scripts/ifcfg-eth0` (BOOTPROTO=static, IPADDR, NETMASK/PREFIX, GATEWAY, DNS1, ONBOOT=yes) or `nmcli con mod ... ipv4.addresses ...`; Ubuntu `/etc/netplan/01-netcfg.yaml` (`netplan apply`); change the host name `hostnamectl set-hostname`; /etc/hosts.
- Verification: `ip a`, `ip r`, `ping`, `ss`, `curl`; Virtual machine network mode: **NAT** (borrowing the host to access the Internet), **Bridge** (same as the second layer, direct external connection), **Host only**, internal network.

<a id="q67"></a>
### Q67. How good is your Python ability? What can you do with Python in network engineering/testing?
**Appearance**: iSoftStone side 1 Q19｜iSoftStone side 2 Q1｜SoftStone side 3 Q1｜Shenzhen CA side 1 Q6｜HSC test side 2 Q15

**Reference answer**:
- **Truthfully**: Learned Java/C++/Python (main language Java, partial development); Python has done **numpy/pandas data analysis**, can write basic syntax, functions, classes, files/exception handling, subprocess/requests; has not done a complete software project independently.
- **Network engineering/operation and maintenance/testing purposes**:
1. **Equipment automation**: `Paramiko` (SSH), `Netmiko` (multi-vendor packaging), `NAPALM`, `Scrapli` Log in to the device to issue/collect configurations in batches; `Nornir` concurrent orchestration; `Telnetlib` (old equipment).
2. **Template configuration**: `Jinja2` template + YAML/CSV data generation configuration.
3. **Echo analysis**: `TextFSM`/`Genie`/regular analysis `display` Output structured data.
4. **Modern interface**: `NETCONF/YANG` (ncclient), `RESTCONF/gRPC`, `requests` call controller/cloud API.
5. **Testing framework**: `pytest`/`unittest` Organize use cases, parameterization, assertions, `pyATS/Genie` do network device testing, connect tester API streaming.
6. **Operation and maintenance tools**: `socket`/`scapy` Structure and issue contracts, `pexpect`, `psutil` collect system indicators, `pandas` analyze test data, scheduled tasks/Flask simple platform.
- **Speech Skills**: Ability to apply "grammar skills" to the actual scenario of "login to device, batch execution + parsing + assertion"; also truthfully explain the differences between data analysis and automated test scripts (can call encapsulated interfaces to write business scripts, weak in framework design and underlying library development).

<a id="q68"></a>
### Q68. What is the relationship between the automated testing framework AW / SAW? How do you develop a script?
**Appearance**: H3C test side 2 Q7, Q8, Q16 | H3C test side 1 Q1, Q5

**Reference answer**:
- **Layering**: underlying use cases/public libraries → **AW (Atomic Work, atomic operation/keyword)**: The **minimum reusable operation unit** provided by the framework, usually one AW corresponds to a/a group of devices CLI, XML config delivery or a check action (such as "Create VLAN", "Create traffic template", "Query board status"); **SAW (Service/Service-level Atomic Work)**: Combine multiple AWs Combine and encapsulate business processes into business-level steps (such as "Create QoS rate-limiting business flow"). The use case script (Python) completes the test steps and assertions by calling SAW/AW + data driver.
- **Relationship**: AW is a building block, SAW is a prefabricated component, and Test Case is a finished product; AW is encapsulated by the framework/development team (to interface with the device). Testers give priority to calling SAW when writing scripts, and use AW for fine-grained operations; advantages: reuse, shielding device command differences, and lowering the use case threshold. Disadvantages: encapsulation changes require maintenance, and require high understanding of feature implementation (otherwise it will only be called at the upper layer).
- **Script development process (taking QoS speed limit as an example)**:
1. Read requirements/specifications (such as specification upper limit of 512 templates, speed limit bandwidth accuracy);
2. Design use cases: Pre-cleaning environment → Configure traffic template/QoS policy → Business port binding/traffic → Read device return values/alarms/board status → Traffic meter statistics (packet loss/forwarding rate/delay) → Assert expectations → Clean up residuals and restore the environment;
3. Use Python to call AW/SAW to deliver config (XML message), `assert` determine the return value/expected error code/statistical data, record logs, and retry after timeout;
4. Run access control, submit, and issue bills of lading.
- **Interview Reminder**: The original interview admitted that "I did not read the script generated by AI carefully, and the use case points may not be complete." Here you must be able to tell examples of **your own design of assertions and expectations** (such as 512/513 boundaries, General Error vs upper limit error codes).

<a id="q69"></a>
### Q69. Now that AI assists in writing scripts, why do we still need manual control? How to check AI-generated scripts? The impact of AI on network engineers?
**Occurrences**: H3C test side Q9, Q10｜Baishanyun side Q3｜Amazon side Q6

**Reference answer**:
- **Why do we need people**: ① **Environment dependencies** (networking, single boards, optical modules, versions) AI does not understand the scene; ② **Use case point coverage** AI is easy to miss/skip assertions; ③ **Quality and specifications** (access control, naming, cleaning residues, exception handling, compatibility); ④ **Responsibility**: Submission of online/bill of lading is the responsibility of people; ⑤ AI may "hallucinate" fabricated commands/interfaces.
- **Check process**: AI generation → Manual segment-by-segment review (steps, assertions, boundaries, cleanup) → Debug and run to view logs → Check test points one by one against requirements/specifications → Access control/pipeline inspection → Modify variables/naming to comply with specifications → Submit; record commonly used prompt word templates and feed framework interface documents to AI to improve efficiency.
- **Current situation (truthful)**: Almost all scripts generated by AI have to be adjusted several times by humans and reworked after passing the access control; common problems are non-compliance with specifications, missing test points, incomplete cleaning, and insufficient consideration of device command compatibility; the habit of "skipping/regenerating scripts written by AI if they cannot be adjusted" needs to be reflected on (covering up defects).
- **The impact of AI on network workers (Baishan Cloud)**:
- AI-assisted troubleshooting, configuration generation, document query, and script development improve efficiency; however, manufacturers’ internal models are mostly limited to their own devices/forms, and engineers are still needed for multi-vendor heterogeneous networks, complex fault isolation, and on-site changes/network design**;
- Future network engineers must have **troubleshooting methodology + protocol principles + automation/scripting capabilities + business understanding**, and use AI to write code/tools to turn themselves into "engineers who can use tools";
- Low-level repetitive work (simple configuration, templated scripts, basic guarding) is the easiest to replace, which in turn requires stronger problem definition and verification capabilities.

<a id="g10"></a>
## Group 10: Network Testing Project (QoS/Use Case Design/Defects)

<a id="q70"></a>
### Q70. Do you understand the basic process of testing? What exactly does a network testing position do?
**Occurrences**: iSoftStone three-side Q8 | H3C test side Q10

**Reference answer**:
- **Standard test process**: Requirements analysis → Test plan/scheme (scope, strategy, environment, schedule, risk) → **Test case design** (function, performance, reliability, specification boundaries, exceptions, compatibility, security) → Use case review → Environment construction (topology, version, single board, tester) → Test execution & defect management (submit → Track → Regression → Close) → Test report & accurate review.
- **Network equipment testing post daily**:
1. **Functional Test**: Whether the protocol features/commands/services work according to specifications (such as VLAN, LACP, QoS, multicast, OSPF);
2. **Specification/boundary test**: maximum number (VLAN, AC, template, aggregation group), maximum specification value + 1 behavior, boundary combination;
3. **Abnormal/Reliability Test**: Single board reset, active/standby switchover, power outage/restart, module insertion and removal, business traffic impact, long-term stability (aging), switching packet loss;
4. **Performance test**: throughput/latency/packet loss/back-to-back frames, flow meter (TestCenter/Spirent) traffic model, line-speed forwarding;
5. **Automated testing**: Python + framework writing scripts for repeated execution, assertions, and regressions;
6. **Defect Management**: Bill of Lading (description, steps, expected/actual, version, phenomenon, log), rating (fatal/critical/general/prompt), tracking repair, regression verification, closure;
7. **Network Reproduction/Customer Questionnaire**: Topology reproduction, packet capture and positioning, and communication with development/customers.
- **Defect elements**: clear and searchable title, environment (version/board/network), operation steps, expected results, actual results, recurrence rate, attachments (logs/captures/screenshots), severity level.
- **Original interview performance**: ISoftCom directly answered "I don't understand the standard test process" in three interviews, so I need to make up for it.

<a id="q71"></a>
### Q71. How to design functional test cases? Please talk about a complete use case execution process (delivering configuration or traffic, verification, recovery).
**Appearance**: H3C test side Q10

**Reference answer**:
- **Design method**: **Equivalence class division** (valid/invalid class), **Boundary value analysis** (upper limit, upper limit +1, 0, 1, minimum/maximum/extra long), **Scenario method** (main process/abnormal branch), **Decision table/cause and effect diagram** (multi-condition combination), **Error speculation** (illegal command, parameter out-of-bounds, no authority, broken link, restart, concurrency), orthogonal/combination testing, state migration.
- **Complete use case structure**: use case number, title, priority, preconditions/networking, test steps (including specific commands), test data, expected results, actual results, conclusion, remarks/cleanup.
- **Example (QoS rate limit template)**:
1. **Premium**: device version, board in place, port up, clear old configuration, verify that there are no residues;
2. **Delivery**: Create traffic template/policy according to specifications (legal value, boundary value 512);
3. **Verification**: Return value/configuration takes effect, `display` Check the number of objects and parameters; flow verification rate (80% speed limit input 100% traffic pass rate/packet loss/delay); out of bounds (513th) should return the correct error message; check the board status/alarms/logs for no abnormalities;
4. **Exception**: Whether the configuration is restored after single board reset/active/standby switchover, and whether the business is normal;
5. **Restore**: Delete the configuration, confirm that there are no residues, release the tester and network.
- **Assertion design (speed limit 80%, hit 100%)**: expected output rate ≈ CIR×80% (considering the tolerance such as ±5%); the excess part is discarded or slowed down (green = passed, yellow/red = discard policy); **Read the actual forwarding rate/packet loss/delay from the tester statistics port, and compare it with the expected interval**, it is not just reading the script without error; tolerance, test time (sampling after stabilization), warm-up, multiple averages; it is necessary to distinguish whether the packet loss is congestion drop or error drop.
- **Original interview performance**: It is admitted that the functional use case has not been completely executed independently, the script relies on AI, and the "anticipation-measurement-judgment-recovery" closed loop needs to be completed.

<a id="q72"></a>
### Q72. What is QoS? What features are included? What is the difference between PQ and WRR, and how to deploy it?
**Appearance**: H3C test side Q2, Q3 | H3C test side 2 Q17

**Reference answer**:
- **QoS (Quality of Service)**: Under limited bandwidth, different business traffic is treated differently according to **classification and marking, queue scheduling, speed limit shaping, congestion avoidance** and other mechanisms to ensure key services (low latency/low packet loss/guaranteed bandwidth).
- **Core Components**:
1. **Traffic classification and marking**: ACL/quintuple/DSCP/802.1p identifies services and re-marks DSCP/CoS; MQC (**traffic classifier → traffic behavior → traffic policy**; Huawei/H3C).
2. **Traffic policing/shaping**: CAR (rate limiting, excess discarding), GTS/shaping (caching excess, smooth sending); token bucket algorithm.
3. **Queue scheduling**: FIFO, **PQ (strict priority, SP)**, **WRR (weighted polling)**, **DRR**, WFQ, **SP+WRR hybrid**.
4. **Congestion avoidance**: Tail drop, RED/WRED (weighted random early detection, randomly dropping low-priority packets in advance to avoid TCP global synchronization).
5. **Resource reservation/call admission** (voice), **Load balancing/link bandwidth**, MPLS DiffServ, campus/data center QoS.
- **PQ vs WRR**:
| Dimensions | PQ (SP strict priority) | WRR (weighted round robin) |
  |---|---|---|
| Mechanism | Strictly based on priority: always schedule the high queue first when the high queue is not empty | Allocate scheduling opportunities to each queue in turn according to weight |
| Latency | High-priority services have low latency and small jitter | Each queue shares bandwidth according to weight, and there is no absolute delay guarantee |
| Disadvantages | Low-priority queues may **starve to death** | High-priority queues do not get absolute priority (but can be given higher shares according to weight) |
| Applicable | Delay-sensitive voice, signaling, etc. | Multiple services that can tolerate a certain delay are allocated proportionally |
- **Deployment**: **SP+WRR** combination - use SP for voice queues and WRR for other queues based on weight; Huawei/H3C binds `qos wrr`, `qos sp` on the interface/port group; first do trust/classification (trust DSCP/interface default), then configure the queue weight and scheduling mode (`queue 0 to 7`), and finally MQC maps the business into the queue and uses `display qos queue statistics`/ to flow for verification.
- **Original interview performance**: I only answered "speed limit, discard in congestion", but failed to answer PQ/WRR (and wrote it on my resume), which are key areas for improvement.

<a id="q73"></a>
### Q73. What is CAR/two-speed three-color barrel (trTCM)? How to determine the color of packets?
**Appearance**: H3C test side Q4 | H3C test side 2 Q21

**Reference answer**:
- **CAR (Committed Access Rate, Committed Access Rate)**: Traffic Policing, based on **Token Bucket**, the inbound/outbound direction traffic rate limit on the interface, if it exceeds (red) discard or re-mark; the difference is **Shaping (Shaping)**: excess cache is queued instead of dropped.
- **Single-speed three-color srTCM (RFC 2697)**: two buckets **C bucket (CBS)/E bucket (EBS)**, parameters CIR, CBS, EBS; the message is first judged according to C bucket → E bucket: green (≤CBS), yellow (exceeding C bucket but within E bucket), red (exceeding); corresponding actions are pass/remark/drop.
- **Double-speed three-color trTCM (RFC 2698)**: two buckets **C bucket (CBS) / P bucket (PBS)**, parameters **CIR, PIR, CBS, PBS**, **first determine the P bucket (peak value) and then determine the C bucket**:
1. The message arrives, if **P bucket token is insufficient (B < Bp)** → **red** (exceeds PIR, discarded);
2. Otherwise, the P bucket will be deducted first, and then the judgment will be made: if **C bucket is insufficient (B < Bc)** → **Yellow** (between PIR and CIR, the priority can be downgraded/remarked/discarded);
3. Otherwise (C bucket foot) → **Green** (within CIR, passed).
- Bucket update rate: P bucket is injected into PIR, C bucket is injected into CIR; if there is more in bucket C, it can overflow into bucket P (RFC versions are different, Huawei's trTCM: When bucket C is full, it overflows into bucket P - just follow the "P first, then C" formula during the interview).
- **Judgment formula**: **Two-speed three-color: first look at P (peak) and then C (commitment), not enough P bucket = red, not enough C bucket = yellow, both are enough = green**; single-speed three-color: first C and then E (excess bucket).
- **Resume reminder**: The original interview resume mentioned CAR/WRR/double-speed three-color bucket but I didn’t master it, so I was questioned on the spot; **If you write it, you must know it**, don’t write it if you are not familiar with it.

<a id="q74"></a>
### Q74. Tell us about the QoS speed limit automation project you did: how to distribute the script, how to judge whether the use case passes, and is there any flow verification?
**Appearance**: H3C test side Q1, Q5, Q6

**Reference answer**:
- **Background**: Operator OLT equipment (MA5800) testing, QoS rate limiting feature; delivering **XML/config messages** to the equipment through the automation framework (Python, encapsulating AW/SAW); creating traffic templates, policies and other objects up to the specification limit, and verifying boundaries and exceptions; responsible for script development (mostly newcomers are relatively simple use cases, difficult use cases are written by senior/Party A personnel), discovering problems, and incorporating scripts into versions for reuse if there are no problems.
- **Script structure**: Read use case data (template parameters/bandwidth) → Adjust AW/SAW to create configurations one by one → Verify the return value of each step (success/expected error code) → Rebuild after reaching the upper limit of the specification should fail and return the correct prompt → Check the board/alarm log → Clean up.
- **Whether to stream**: Use cases that do not involve streaming only verify the configuration surface (number of objects, return values, board reset, etc.); use cases involving the forwarding surface will use Python (such as calling the tester API/encapsulation) to **stream** and read tester statistics to determine packet loss/rate. **Honest**: As a newcomer, most of the scripts I wrote were simple configuration/boundary scripts, and I didn’t write the flow use cases in depth.
- **How ​​to judge whether it has passed**: In addition to "no error reported by the command", you should also look at the expected return value/error code, configuration table items, and alarm status; **On the data side, you should look at the results of the flowmeter and the expected bandwidth range, packet loss, delay, and whether it was accidentally lost**; the assertion is not just pass.
- **Reflection on Weak Points**: I once admitted that "I didn't read the AI-generated script carefully, I just submitted it after looking at the general pass" and "there were too many use case points and it was too late" → During the interview, you should be able to explain how you verified the key test points (upper limit, boundary, error code, board exception, traffic data).

<a id="q75"></a>
### Q75. From a testing perspective, what should be tested for LACP link aggregation?
**Occurrence**: H3C test side Q9｜H3C test side 2 Q5

**Reference answer**:
- **Functional class**: normal interaction of LACP messages (LACPDU), active/passive combination at both ends, normal addition of member ports to Selected, aggregation group bandwidth superposition, **load sharing** (different traffic models/hashes, observation of traffic distribution of each member link), addition and deletion of members (hot plug/configuration switching Unselected).
- **Specifications/Boundaries**: The maximum number of aggregation groups, the maximum number of members per group, and error reporting when specifications are exceeded; member speed/duplex/auto-negotiation combinations, and whether mixed insertion of different rates can be aggregated (should not be possible/negotiation behavior).
- **Exception/Reliability**: Member link is disconnected and a traffic switch is performed (convergence time, packet loss/disconnection), master/backup switchover/board reset/aggregation recovery after device restart, LACP message loss (member exits after timeout), port remains Unselected when configurations at both ends are inconsistent (VLAN/rate/MTU) and should not be forwarded incorrectly, single pass/line error.
- **Security/Compatibility**: Interoperability with peer devices from different manufacturers, manual mode vs LACP mode mixing behavior, LACP packets sent to the CPU/rate limiting (attack prevention), cross-device aggregation (M-LAG/stack) scenarios.
- **Performance**: Post-aggregation throughput/line speed, latency, ECMP/HASH effect of multiple links, long-term stability.
- **Assertion**: `display eth-trunk` Selected/Unselected status, `display lacp statistics`, packet capture LACPDU, streaming packet loss rate, switching time threshold.

<a id="q76"></a>
### Q76. What defects (problems) have you found in your work? Why does the QoS template return General Error when it reaches the upper specification limit?
**Appearance**: H3C test side 2 Q16

**Reference answer**:
- **Problem Description**: Create a QoS traffic template with an upper specification limit of **512**; the 1st to 512th ones are created successfully. When the **513rd** is created, the device returns a **General Error** (general error), and the specification definition should return a clear prompt of "**Specification upper limit reached**".
- **Analysis/Positioning**: It is not a script problem, but a software **error code processing defect** (no dedicated error code/prompt returned when exceeding specifications); it is a test point belonging to **Specification Boundary + Exception Handling**; the root cause may be that the new version/specific board does not implement the specification checking logic, or the error code mapping is missing.
- **Processing**: Submit a defect ticket (reproduction steps, version, board, return value comparison, log) → track development and repair (the repair should return the correct error code and be deleted/released normally) → regression verification 512/513 boundaries and resource release.
- **Impact and Rating**: Although it does not affect the function, it is an **unfriendly error prompt/inconsistent interface contract**, which affects automated script assertions and user troubleshooting; it is a general defect/suggestion level, but the automation dependency error code must be mentioned.
- **Answer extension**: The reason why the frequency of daily defects (about 1 per month) is low is that most of them are simple use cases + missed tests; express attitude: In the future, use case coverage and assertion quality should be improved.
- **Add an example of "difficult/hidden problems" (H3C Q12/Q13, Baishan Cloud Q2)**: such as "There is no documentation for the automation environment configuration for new employees, and it takes 3 days to check the internal website/collaborate with colleagues to configure it" "The failure of ONT online is that the traffic template is not built/the configuration is lost after the device is restarted/the residual configuration is not cleaned up"; it is necessary to explain the phenomenon clearly→troubleshooting→root cause→solve→prevent ** closed loop.

<a id="q77"></a>
### Q77. How many scripts can you develop in one day? How is efficiency affected? How does automated testing ensure coverage?
**Appearance**: H3C test side 2 Q14, Q13 | H3C test side 1 Q10

**Reference answer**:
- **Efficiency (truthful)**: 3~4 simple scripts a day in the early stage; more than a dozen steps in a script later, 1~2 a day, 5~6 a week; affected by **use case length, environmental dependencies (single/double OLT, special single board, 100G optical module, optical module/networking availability), and version bug blocking**.
- **Improvement methods**: reusing AW/SAW and common steps, parameterization/templating, AI-assisted first draft generation, parallel application for environments in advance, reasonable marking of failed use cases (cannot directly skip to cover defects), environment pooling.
- **Coverage**: Decompose test points (configuration surface, forwarding surface, exceptions, boundaries, reliability) from requirements/specifications, use case review and tracking coverage based on specification matrix; automated regression + manual exploration complement each other; use defects to infer missing use cases.

<a id="g11"></a>
## Group 11 Troubleshooting and Scenario Design

<a id="q78"></a>
### Q78. A certain computer room reported network jitter and instability. What is your troubleshooting idea?
**Appearances**: Baishan Yunyiyi Q4｜Beijing Huasan 2nd Noodle (extended)

**Reference Answer** (layered + from easy to difficult):
1. **Confirm the phenomenon and scope**: Which services/network segments/time periods? Is jitter **delay jitter, packet loss, or throughput degradation**? Single point or global? Are there any changes (recent cutover/new services/loop risks)? Use ping/mtr/long-term packet loss statistics, streaming meter/dial measurement (packet loss rate, delay jitter, packet error CRC).
2. **Physical/hardware layer**: Interface packet error (CRC/extra long/extra short/conflict), optical power (RX weak/overload), optical module/optical fiber/network cable, port negotiation (rate/duplex mismatch → half-duplex conflict), board/power supply/fan/temperature, high CPU (interruption/protocol packet impact).
3. **Layer 2**: **Loop/broadcast storm** (MAC drift, port traffic anomaly, STP topology changes/frequent TC), VLAN configuration, MAC aging anomaly, unknown unicast flooding, link aggregation member jitter/uneven hashing, MTU inconsistency.
4. **Layer 3**: routing protocol flapping (OSPF/BGP flap, neighbor reset, CPU), routing loop/suboptimal/asymmetric routing, ECMP path failure, ARP exception/gateway switching (VRRP preemption), ACL/policy mismatch, NAT session table full.
5. **Bearer and upper layer**: Bandwidth utilization/burst congestion (QoS queue packet loss, speed limit, queue starvation/buffer overflow), operator line packet loss (segmented ping/traceroute positioning hop), TCP retransmission/number of connections, server/application itself (CPU/GC, disk IO, network card queue/offload, DNS slow).
6. **Methods**: Segmented dial test (RTT/packet loss for each hop), mirror packet capture (look at retransmission/out-of-order/error packets), device logs/alarms, `display` statistical comparison before and after, interface counter growth rate, port mirroring/NetFlow; change backtracking; replacement method.
- **Original interview performance**: Only answered three questions "Hardware → Loop → MAC Drift", lacking the methodology of "first quantify the scope, segment positioning, and capture packets".

<a id="q79"></a>
### Q79. How would you troubleshoot loops? What are the common phenomena of loops?
**Appearance**: Baishan Yunyan Q9, Q10

**Reference answer**:
- **Typical phenomena**:
1. **Broadcast Storm**: The number of broadcast/unknown unicast/multicast frames skyrockets (can approach line speed), and the switch CPU surges (protocol packets are interrupted/the gateway is unreachable);
2. **MAC Flapping**: The same MAC is learned repeatedly across multiple ports, causing log alarms;
3. **Exceptionally high port traffic/utilization** (incoming > outgoing or double high), massive packet loss, and sharp increase in latency;
4. **Large area of ​​business interruption**, login device lag, SSH disconnection, ping packet loss/large delay;
5. **STP topology changes frequently** (logs with many TC packets); ARP anomaly/gateway hijacking.
- **Troubleshooting**:
1. Check the MAC drift and STP TC in the device logs/alarms;
2. `display cpu-usage`, `display interface brief`/`display interface` Look for sudden traffic increases and wrong packets;
3. `display mac-address` Find the drifting MAC and locate the port;
4. Capture packets to see the proportion of broadcast storms (ARP requests, unknown unicast);
5. **Segmented isolation method**: Shut down the suspicious port/unplug/disconnect the downlink in order to see if the storm disappears and narrow the scope (troubleshooting piece by piece);
6. Check whether **STP/RSTP/MSTP** is enabled, whether the root bridge planning is reasonable, whether the edge port (edge-port) is incorrectly connected to the device, BPDU Protect, whether the port is added to the aggregation/whether trunk is missing and released;
7. Check **Outside the Layer 2/Layer 3 loop**: Routing loops (OSPF/BGP configuration/redistribution, policy routing pointing) will cause TTL exhaustion/packet loss. See `tracert` for loops and TTL exceeded at certain hops.
- **Prevention**: STP + edge port BPDU protection, broadcast storm suppression (storm-control), loopback detection/Loopback Detection, standardized VLAN, stacking/M-LAG for redundancy; **The normal convergence of the three-layer routing protocol itself prevents loops**, and the problems mostly occur in static/redistribution/PBR/error redistribution.

<a id="q80"></a>
### Q80. In what aspects will you troubleshoot hardware problems? Why do you want to check MTU?
**Appearance**: Baishan Yunyan Q5

**Reference answer**:
- **Hardware troubleshooting list**: **Optical/electrical interfaces and cables** (optical module model/wavelength matching, RX/TX optical power, optical fiber jumpers, network cables, port indicators, CRC/error packet count, duplex/rate negotiation), **Ports/boards** (port bad, board alarm/reset, service port down), **CPU/memory** (high usage, memory leak/failure, overload packet loss), **power/fan/temperature** (alarm, overheating and frequency reduction), **device hardware error log** (`display logbuffer`/`display device`, `display alarm`, `display alarm active`, transceiver information), **dual machine/active/standby switchover** (switching causes business jitter), **optical module aging/temperature drift**.
- MTU originally belongs to the **protocol/configuration layer**, but will show intermittent blockage similar to "hardware packet loss"; because MTU inconsistency will cause "**large packets to be blocked but small packets to be connected**", protocols (OSPF card ExStart, ICMP Need Frag), and TCP to be stuck, so the jitter/service abnormality troubleshooting list must include MTU comparison (interface MTU at both ends, path MTU, ping with DF, packet capture to see large packets).
- **Recommended answer order**: Phenomenon (packet loss/packet error/optical power) → Physical layer/board → CPU/device health → MTU/protocol configuration → packet capture; avoid classifying MTU as "hardware".

<a id="q81"></a>
### Q81. The network in an old hotel is very slow. How to determine the problem and solve it?
**Appearance**: Baishan Yunyan Q14

**Reference answer**:
- **DIAGNOSIS**:
1. Speed ​​test/dial test (multiple time periods, multiple locations, wired vs wireless, distinguishing insufficient bandwidth vs high latency/packet loss);
2. Check the export bandwidth signed with the operator (old hotel multi-shared bandwidth/commercial broadband/speed limit), peak concurrency number, and whether there is anyone downloading/P2P is full;
3. Wireless: AP number and location, 2.4G interference/channel congestion, signal strength/roaming, old AP only 802.11n, terminal concurrency and air interface utilization;
4. Wired/Intranet: 100M access/Category 5 lines/Old switch bottlenecks, loops, broadcast storms, DHCP/gateway performance, Intranet P2P; `ping` Compare the gateway with the outside to determine whether the internal network or the egress is slow;
5. The server/application/DNS is slow (resolution time and resources; use `nslookup`, curl -w to measure the delay in sections).
- **Solution (layered)**: Export capacity expansion/package replacement/multi-line load; **QoS/speed limit** Allocate bandwidth by room/user, limit P2P; wireless upgrade Gigabit/AC+AP unified management, reasonable deployment, 5G frequency band and channel planning, wired backhaul (avoid wireless relay); access to Gigabit switch/Category 5e or above cabling; guide 5GHz, guest isolation, authentication optimization; optimization DNS (local cache/acceleration); monitoring and operation and maintenance alarms; overall transformation (FTTH+PON/all-optical) when necessary.
- **Answer Highlights**: Explain clearly "First quantify (measure bandwidth/delay/packet loss/jitter separately), and then distinguish the four segments of intranet, egress, wireless, and DNS applications."

<a id="q82"></a>
### Q82. How do you understand the job responsibilities of Apple’s NOC? What is the relationship between macOS and Linux? What would you do if you found an abnormality and were on duty 5 minutes before shift handover?
**Appearance**: Apple·NOC Side 2 Q1–Q4

**Reference answer**:
- **NOC Responsibilities Understanding**: 7×24 centralized monitoring (network/server/service/computer room environment), alarm reception and preliminary classification, necessary stop loss actions (according to SOP Restart/switch/isolate), **dispatch/upgrade** to second-line/manufacturer, **cross-team communication**, record work orders, follow up closed loop, shift handover, change cooperation, regular reports and reviews; require shifts (including night shifts), pressure resistance, process awareness; "**Don't let go, don't exceed authority, don't delay**".
- **macOS and Linux**: The macOS kernel is **Darwin (XNU = Mach + BSD)**, derived from **Unix (BSD)**, and passed POSIX certification; the terminal, Shell, and command line tools (ls/grep/ssh) are **highly versatile** with Linux; but the system service management (launchd vs systemd), file system, software package/driver ecology are different; Apple Silicon (M series ARM architecture) has excellent energy efficiency, and iCloud data center can run on a large scale Linux/self-developed chips (macOS is for terminals, and servers are mostly Linux). For NOC: **Linux commands are the core, macOS can operate and basic troubleshooting is enough**.
- **Abnormality is discovered 5 minutes before shift handover**: Do not pretend not to see it, do not handle it without permission → **Report first** (shift leader/second line/according to the upgrade matrix), **implement SOP immediately Preliminary judgment and stop loss** (confirm the impact area: single user/region/global); **handover the abnormality to the successor completely during handover** (phenomenon, timeline, operations done, current status, unfinished items, whether the alarm has been placed) and **continue to follow up until someone takes over**, and do not "leave when the point is reached"; delay the handover when necessary.
- **Value Statement**: Safety and compliance, customer experience, honest reporting without concealment, record keeping; English self-introduction/English-speaking challenge preparation STAR.
- **Data Compliance**: **Cloud Guizhou** is a state-owned enterprise (Guizhou Provincial State-owned Assets Supervision and Administration Commission/related parties + Cloud Guizhou Big Data Group) and is the sole operator of iCloud in China; in accordance with the requirements of the "Cybersecurity Law", "Data Security Law", "Personal Information Protection Law" and other requirements, **Chinese citizens' personal information/data is stored domestically and not exported** (iCloud China data is stored in China); understand the significance of "data localization + security compliance" for multinational technology companies.

<a id="q83"></a>
### Q83. Tell me about the most complex/successful project or experiment you have ever done (STAR ​​full expression)?
**Appearances**: Nanjing Ruihai Q2 | iSoftStone Q1 | iSoftStone third Q4, Q5 | H3C after-sales outsourcing Q1 | Baishan Cloud second Q1 | Cloud Aibo/Others |

**Reference answer (general structure + two available materials)**:
- **STAR Framework**: **S Background** (how large scale/why to do it) → **T Task Responsibilities** (Which part am I responsible for) → **A Action** (step by step: planning and design → configuration → verification → troubleshooting, talking about technical points) → **R Results** (digitization: several devices, several areas, what was connected, how long, what was learned) → Reflection.
- **Material 1: OSPF multi-area hybrid routing experiment (most commonly used)**: EVE-NG 5 routers; topology: Area 0 backbone + non-backbone + NSSA; technical points: multi-area division and ABR, virtual link connection to non-backbone, external route redistribution, ACL/route-policy/distribute-list filtering, LSA observation (1/2/3/4/5/7 class), troubleshooting (neighbors cannot get up, route filtering direction); results: routes in each area are interoperable as designed, abnormal routes are filtered, and understanding of LSDB/SPF is deepened. **Limitations**: No real machine, no production traffic.
- **Material 2: OLT automated testing at work (updated and harder)**: Background Huawei outsourced OLT testing, using the Python automation framework (AW/SAW) to issue configurations for features such as QoS speed limit/traffic templates, verify specification boundaries (512 upper limit), check return values ​​and board status; Results: The script was completed and reused, and defects (General Error) were raised; Difficulties: The new team had no reference documents, many environmental dependencies, and the AI ​​script required manual inspection.
- **Taboo**: Just say "I've done a lot of experiments" and "It went pretty smoothly"; there must be a deep dive into **specific technical details** and **troubleshooting screenshot details** (where the error/status stuck is, what has been changed).
- **Reflection material (often pursued by the interviewer)**: "If I had to do it again, I would learn more manufacturers' practices in advance, document the experiments, and not just stay in the simulator."

<a id="q84"></a>
### Q84. What is your graduation project? Technology stack, implemented functions, table structure, the most complex query, and technical difficulties?
**Appearance**: iSoftStone 2nd page Q5, Q6 | iSoftStone 3rd page Q7 | Nanjing Ruihai 2nd page Q9, Q10 | iSoftStone 3rd page Q4

**Reference answer**:
- **Project**: Student punch-in/attendance management APP. Front-end **Android (Java, Android Studio)**; back-end **Java + Spring Boot** (HTTP/JSON REST interface, running locally on the computer); database **MySQL**; the code volume is about **2000–3000 lines**, the development cycle is 2–3 weeks, and AI (Claude, etc.) is used to assist in generating part of the code.
- **Roles and functions**: divided into two identities: **teacher/student**; teacher releases tasks/checks student check-in status; student check-in supports **GPS, WiFi, Bluetooth, face recognition** four ways; statistics and query.
- **Table structure**: about 3 tables - **personnel table** (user: id, name, account, password, role teacher/student), **task table** (task: id, teacher id, task name, time/location requirements, deadline), **check-in record table** (checkin: id, student id, task id, time, check-in method, location/device information, status); foreign key association.
- **The most complex query**: Task table **JOIN punch-in table JOIN personnel table**, by task/student **GROUP BY** Count the number of punch-ins, un-check-in list, filter by time range (reduced to multi-table association + aggregation); two SQL example ideas (`SELECT t.title, COUNT(c.id) FROM task t LEFT JOIN checkin c ON c.task_id=t.id GROUP BY t.id`).
- **Difficulties**: ① Integration of four check-in methods, especially **Face recognition** directly uses **Face AI Lab open source project** to convert static face pictures into features (such as 1024 dimensions) for comparison; ② Bluetooth/WiFi positioning/check-in; ③ Front-end and back-end joint debugging, Android and HTTP interface debugging; **Difficulties don't answer "no difficulty"** (the original interview has no difficulty, it is a point loss)→ You can choose to talk about "Face recognition model integration and compatibility/network request and local service joint debugging"; honestly speaking, the proportion of AI assistance is high.
- **Java basics to know**: object-oriented, collections, exceptions, Maven/Gradle, Spring Boot annotations (@RestController/@RequestMapping), JDBC/MyBatis; Android’s four major components (Activity/Service/BroadcastReceiver/ContentProvider), Intent.
- **Reflection**: As a network position, the focus of the resume is still CCIE/network skills; the completion is used to prove the basics of programming.

<a id="q85"></a>
### Q85. What open source projects have you studied? Tell us about the technical details (Face AI Lab)?
**Appearance**: Baishan Yun Ermen Q3

**Reference answer**:
- **Project**: **Face AI Lab** (face recognition open source project/InsightFace and other ecology), used for face check-in for graduation project.
- **Principle process**: ① Detect face area (MTCNN/RetinaFace, etc.) → ② Align/crop → ③ Extract **feature vector (embedding, such as 1024/512 dimensions)** → ④ Do **similarity comparison (cosine similarity/Euclidean distance)** with the features in the library, and use the threshold to determine the same person.
- **What I did**: Deploy the model/reference library → Take pictures and collect images → Register the facial feature library → Extract features for comparison when checking in → Connect to Android and server interface; adjust the threshold (tradeoff between false recognition rate vs. rejection rate).
- **Bonus points for details**: Explain the advantages of "feature vector comparison vs direct image comparison" (lightweight, thresholdable), lack of live body detection (photos can be attacked) and improvements, model CPU/inference constraints.
- **If asked "How deep"**: Tell the truth about open source code integration and unmodified model training; just be able to explain the principles and limitations clearly.

<a id="q86"></a>
### Q86. In English, introduce the biggest challenge/solution process/review (STAR) you encountered in your work?
**Appearance**: Apple·NOC 2nd Q3｜Amazon 1st Q8 (English communication)

**Reference answer (English short version, 60–90 seconds)**:
> "The biggest challenge I faced was setting up the development environment for our Python automation project when I joined the team. It was a brand-new team, and there was little documentation. I needed to configure several internal tools, accounts, and test environments to run test scripts on OLT devices. I searched the company's internal website, asked senior colleagues for help, and tried step by step with small tests. After about three days, I completed the setup on my own and ran my first script successfully. I documented the steps so that other new team members could set it up faster. This experience taught me that when there is no guidance, I should break the problem into small parts, test each step, and share what I learn with the team."
- **Common expressions**: The biggest challenge was… / I was responsible for… / First, I… Then… / After …, I finally… / What I learned is that… / If I did it again, I would…
- **Preparation**: Memorize Self-introduction and this STAR story; prepare technical vocabulary (automation test, script, environment, configure, tool, documentation, colleague, troubleshoot, root cause); pronounce clearly and slowly; speak English truthfully, as usual, but finish speaking.

<a id="q87"></a>
### Q87. You have only done experiments on the simulator and have never touched a real machine. How do you answer? Do you know the new H3C product line?
**Appearance**: iSoftStone first side Q1, Q2 | H3C after-sales outsourcing Q1 | H3C test second side Q? | Beijing H3C second side Q2 | Shenzhen CA first side Q1 | Nanjing Ruihai second side Q11

**Reference answer**:
- **True statement**: "Currently, I am completing OSPF, BGP, multicast, VLAN and other experiments on **EVE-NG/HCL simulator**. I have no experience in operating real production equipment; but I understand the difference between simulator and real machine - real machine pays more attention to **interface module/optical module compatibility, cables, version command differences, configuration persistence and active/standby switching**; after joining the job, I can get started with real machine/laboratory equipment as soon as possible according to the documentation." + Currently studying/preparing for H3C certification or experiments.
- **Those who have already practiced it tell the truth**: Working in Huawei outsourcing, exposed to **OLT (MA5800)** test environment/equipment, Python automation, flowmeter, single board/optical module, etc. - This is real equipment practical experience (although it is not a router).
- **H3C (New H3C) product line (at least remember)**: routers (MSR series access/branch, SR6600/CR16000 high-end routing), switches (S5500/S6800/S7500/S12500, etc.), **Comware (Comware V5/V7)** operating system; wireless (AC/AP), security (F1000/F5000 Firewall, SecPath series), **HCL simulator**, **iMC network management/U-Center**, hyper-converged UIS, **SDN/AD-Campus, AD-DC, AD-WAN solutions**, carrier-grade CR/NR series, cloud simplified network (Cloudnet), etc.; the company is positioned as a "digital solution leader" for operators/government and enterprises/wireless/cloud and Encore; **H3C after-sales/second-line remote technical support** features 400 hotline/work order, remote positioning, problem recurrence, and upgrade to R&D according to SOP; it will involve **document review, packet capture, log collection, and version compatibility query**.
- **Interview Expression**: Don’t make up for areas you haven’t touched (H3C real machines), express “willingness to learn + existing transferable experience (protocol principles + testing/troubleshooting methods)”.

<a id="q88"></a>
### Q88. What should I do if I am asked about CAR, WRR, two-speed three-color barrel (or other unfamiliar technologies) on my resume?
**Appearance**: H3C test side Q4 | H3C test side 2 Q21

**Reference answer**:
- **Original on-site lessons**: The resume was modified by AI to add words such as "CAR, WRR, two-speed three-color barrel". The interviewer asked questions one by one (PQ vs WRR, two-speed three-color barrel determination, whether the CAR has been tested), and the candidate answered "Unclear/It is an AI-modified resume", which seriously lost points and exposed **false resume + integrity risk**.
- **Correct Strategy**:
1. **Immediately understand every technical term on the resume and be able to cite actual use cases** (not just memorize the definition) - self-check word by word before the interview (Doc2 of this project is the checklist); delete if you are not familiar with it, and read it through by yourself after the AI ​​correction.
2. If you have been asked, you will not: **Don’t lie, don’t shirk the blame** - "I understand the concept of this word/have written relevant scripts, but the principle level is not solid enough for me. I will say it based on my understanding...I will make it up when I go back."; Do not make up nonsense (such as saying WRR as "strict priority").
3. Talk about "what you have done" to the point where you can prove it yourself (QoS projects, LACP scripts, OSPF experiments), and use real details to win back trust.
- **One sentence**: **Every word on your resume is a question you have asked yourself. You must either explain it thoroughly or delete it. **

<a id="q89"></a>
### Q89. How to answer the interviewer’s question “Do you have any questions”/job requirements?
**Occurrences**: Multiple interviews with rhetorical questions (comprehensive)

**Reference answer**:
- Questions that can be asked regarding the development direction of technology: ① What equipment/protocols/scenarios does this position most often come into contact with on a daily basis? ② What is the team’s biggest technical challenge or how to train new people? ③ Which manufacturers' equipment and automation/SDN systems are involved? ④ Follow-up technical interviews/project practice arrangements?
- It is not appropriate to ask: salary/overtime/can you not stay on site/can you transfer to another position (avoid in the first interview); avoid "I don't have any problems".
- Job matching skills (for outsourcing/technical support/testing): Highlight "solid protocol foundation (passed the CCIE written test) + real project experience in OLT automated testing + willingness to travel/resident/shift work + quick learning", and transform "no real machine experience" into "quick learning, and have done equipment testing".

---

<a id="appendix"></a>
## Attachment: List of frequently missed points in the answers (go over it 10 minutes before the exam)

1. OSPF status: **Down→Init→2-Way→ExStart→Exchange→Loading→Full** (don’t miss Loading; 2-Way selects DR/BDR, ExStart selects master-slave).
2. OSPF stuck location: **Init=One-way/Authentication/Area/Hello Parameters**; **ExStart/Exchange=MTU or Router-ID**; **2-Way=DR/Multicast**.
3. OSPF mask = **anti-mask (wildcard)**; BGP mask = **normal mask and requires the routing table to exist accurately**.
4. **LSA**: 1 router, 2 network (DR), 3 inter-area (ABR), 4 ASBR location (ABR), 5 external (ASBR), 7 NSSA internal (ABR does 7→5); **P2P does not have Type2**; **NSSA does not filter Type3, Totally NSSA only filters**.
5. BGP: **TCP 179**, message **Open/Keepalive/Update/Notification**, **no Hello**; status Idle→Connect→Active→OpenSent→OpenConfirm→Established.
6. IBGP **Split Horizon**; RR uses **Originator-ID + Cluster-ID** to prevent loops; IBGP defaults to the next hop unchanged and requires **next-hop-self**.
7. Routing selection: **PrefVal/Weight > Local_Pref > Local origin > AS_PATH short > Origin(IGP<EGP<?) > MED small > EBGP > IBGP > to the next hop IGP cost**; **MEDs from different neighbor ASs are not compared by default**; **Equality requires consistent attributes + open multipath/as-path multipath-relax**.
8. **Unknown unicast floods in the VLAN (not ARP)**; the switch learns the source MAC on the **incoming interface**; the switch does not change the IP/MAC, only changes the VLAN tag.
9. Cross-network segment: **IP remains unchanged, MAC is rewritten hop-by-hop, TTL is -1**; **return route** must be present; the first message after clearing ARP is **ARP Request broadcast**.
10. **Single-arm routing (router sub-interface + trunk) ≠ SVI (switch VLANIF)**; Layer 3 forwarding judgment depends on "whether the destination MAC is the Layer 3 interface of this device."
11. **Trunk only has PVID untagged, and the rest are tagged; Access receives untagged/sends tags; Hybrid can be customized**; **Only the Ethernet broadcast link has DR and Type2**.
12. **Link aggregation/LACP**: LACPDU looks at the **Synchronization bit**; passive cannot be established at both ends; **Selected only if the **rate/duplex/VLAN/MTU/mode are consistent**.
13. **VRRP** Master/Backup, virtual MAC `0000-5E00-01xx`; **HSRP** Active/Standby does not preempt by default; **GLBP** AVG+multiple AVFs can load share.
14. **STP BPDU**: Configuration BPDU, TCN BPDU, RST/MST BPDU; **TC flag triggers rapid aging of MAC table**; RSTP port status Discarding/Learning/Forwarding.
15. DHCP **DORA** (Discover/Offer/Request/ACK) + NAK; the relay changes broadcast to unicast and writes **giaddr**; **Option 82**; UDP **67/68**.
16. Policy routing **PBR** (data plane, takes precedence over routing table) ≠ routing policy **Route-Policy** (control plane attribute change/filtering) ≠ static routing (table lookup based on purpose).
17. ACL: Huawei basic 2000-2999 (source IP only), advanced 3000-3999; Cisco standard 1-99, extended 100-199; Huawei defaults to permit at the end, and Cisco implicitly denies any.
18. **MTU too large** (VXLAN +50, GRE +24) → Fragmentation/packet loss/OSPF card ExStart/Exchange; `ping -f -l 1472` detection.
19. **QoS**: Classification marking, supervision CAR, queue scheduling PQ/WRR/SP+WRR, congestion avoidance WRED; **trTCM first P then C: P is not enough red, C is not enough yellow, both are green enough**.
20. **Spine-Leaf** serves **east-west** traffic, Layer 3 routing + **ECMP**, no STP blocking, and Overlay uses **VXLAN (VNI 24bit, UDP 4789) + EVPN**.
21. **RAID**: 0 stripe without redundancy; 1 mirror; 5 single parity (N-1, one failure can be recovered); 6 double parity (N-2, two failures can be recovered); 10 mirror + stripe (N/2); **RAID is not a backup**.
22. **Virtualization**: Type1 bare metal (ESXi/KVM), Type2 host type (Workstation/VirtualBox).
23. **NSSA/Stub**, **MP-BGP VPNv4 + VRF + RD + RT + double-layer label** (inner VPN label + outer LSP label).
24. **Multicast**: IGMP (Host-Router Member Management, v1/v2/v3), PIM-SM (RP, RPT (*,G) → SPT (S,G), RPF check); **ping cannot replace multicast testing** (need to simulate IGMP joining + multicast source streaming).
25. Troubleshooting tips: **Quantify the phenomenon/scope first → Layer (Physical - Layer 2 - Layer 3 - Application) → Segmented positioning → Capture packets/read logs/read counters → Trace back changes → Verify closed loop**.
26. All technologies written on your resume (CAR, WRR, two-speed three-color bucket, QoS, LACP, Python, etc.) must be able to explain the principles + your own actual use cases; delete them if you are not familiar with them. Don’t let AI change your resume and you will not read it.

> **Usage Suggestions**: This summary is used for "checking questions + memorizing answers"; the accompanying "Quick Preparation Before Interview (Intensive Lecture on Knowledge Points)" is used to systematically go through the knowledge points 1-2 hours before the exam.
