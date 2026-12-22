# Quick preparation manual before interview (network engineer/network test/technical support direction)·M4 polished version

> **Compilation date**: 2026-12-20
> **Applicable scenarios**: Quickly review the interview 1-2 hours before the interview; also suitable for review in front of first interview/second interview/HR.
> **Material source**: `D:\面试` Knowledge points that appeared repeatedly in all 20 interviews (network operation and maintenance, network engineer, equipment testing, technical support, after-sales, NOC) + technical tips from 2 exchanges with industry seniors.
> **Importance Mark**: ★★★ = Frequently memorized (asked almost every time) | ★★ = Frequently asked (asked many times) | ★ = Occasionally (just know it)
> **Supporting Document**: "Summary of Interview Questions_2026-12-20.md" - Answers are given according to the questions; this manual is systematically explained based on **knowledge points**, which is suitable for establishing a framework and sprinting for the exam.

**How ​​to read this manual (read these 3 lines first)**

- Each knowledge point in the manual is written in two layers: "**Human Intuition → Professional Expression**": first, take a look at the vernacular and image it in your mind; then back up the following terms and numbers, and speak directly during the interview.
- Little notes like `> 💡 直觉：` / `> 🎯 一句话回答：` will help you save time: say this first when you are stuck, and you will never get the answer wrong.
- What the interviewer really wants to hear is not noun stacking, but "Why is it designed this way" and "How will things go wrong on site?" So at the end of each section, there is "stepping into pits/asking questions".

---

- [Zero, how to use this manual 90 minutes before the exam](#guide)
- [Module 1 Network Basics and Forwarding Principles ★★★](#m1)
- [1.1 Layered Model: Matching OSI and TCP/IP in one sentence ](#s1)
- [1.2 IP address: private network, special address, mask](#s2)
- [1.3 Layer 2 forwarding: What exactly does the switch do](#s3)
- [1.4 Layer 3 forwarding: PC1 ping PC2 complete seven steps](#s4)
- [1.5 Cross-VLAN communication: single-arm routing vs SVI (two concepts that are easy to confuse)](#s5)
- [1.6 MTU with Sharding ★★](#s6)
- [1.7 Physical layer and optical module/fiber ★★](#s7)
  - [1.8 IPv4 vs IPv6 ★](#s8)
- [Module 2: Overview of routing protocols and static routing ★★](#m2)
- [2.1 Routing table and routing source](#s9)
- [2.2 Three types of routing protocols (must memorize comparison)](#s10)
- [2.3 Selection: Why "Which one is better, EIGRP/OSPF/BGP" is a trap question](#s11)
- [2.4 Static routing, default routing, backhaul routing](#s12)
- [Module 3 OSPF ★★★](#m3)
- [3.1 Basic terminology (must memorize at the beginning of the interview)](#s13)
- [3.2 Working process and configuration](#s14)
- [3.3 Neighbor state machine (7 states + message correspondence)](#s15)
- [3.4 Full list of LSA types (high frequency)](#s16)
- [3.5 Special Area: From Stub to Totally NSSA](#s17)
- [3.6 Check matrix for neighbors who can’t get up (memorizing this table by status is enough)](#s18)
- [3.7 Experiment/Project Talk (OSPF Multi-Area)](#s19)
- [Module 4] BGP ★★★](#m4)
- [4.1 Basic concepts](#s20)
- [4.2 Simplest configuration template](#s21)
- [4.3 EBGP/IBGP difference and anti-ring three-piece set](#s22)
- [4.4 Principles of route selection (required order of memorization)](#s23)
- [4.5 Panorama of route filtering tools](#s24)
- [4.6 Traffic Scheduling: Local_Pref / MED / AS_PATH / Community / PBR](#s25)
- [4.7 Troubleshooting neighbor establishment failure](#s26)
- [4.8 MPLS L3VPN key points (asked twice in H3C test, ★★)](#s27)
- [Module 5: Switching, Layer 2 Features and High Availability ★★](#m5)
- [5.1 Switch deployment configuration list (asked many times)](#s28)
- [5.2 Link Aggregation and LACP](#s29)
  - [5.3 VRRP / HSRP / GLBP](#s30)
- [5.4 STP / RSTP / MSTP with BPDU ★★](#s31)
- [5.5 Stacking and Virtualization ★](#s32)
- [Module 6 Access and Application Protocol ★★](#m6)
- [6.1 DHCP (required)](#s33)
- [6.2 3A with remote login (AAA/RADIUS/TACACS+/SSH)](#s34)
  - [6.3 PoE ★](#s35)
- [6.4 Multicast: IGMP / PIM / Multicast Forwarding ★★](#s36)
- [6.5 OLT / ONU / PON (Access Network) ★](#s37)
- [Module 7 Network Security and Policy Control ★★](#m7)
- [7.1 ACL (Access Control List)](#s38)
  - [7.2 ACL vs Route-Policy/Route-Map](#s39)
- [7.3 Static routing vs policy routing (PBR) vs routing policy](#s40)
- [7.4 Firewall and Security System](#s41)
- [7.5 Server Security Detection (How to perform security checks on a server)](#s42)
- [Module 8 Data Center, Cloud, Virtualization and WAN ★★](#m8)
- [8.1 Spine-Leaf (leaf spine architecture)](#s43)
  - [8.2 VXLAN / EVPN / SDN / SD-Access / SD-WAN](#s44)
- [8.3 Virtualization](#s45)
- [8.4 Storage and RAID](#s46)
- [8.5 Database High Availability (Just know the solution)](#s47)
- [8.6 CDN / IDC site selection / global multi-machine room architecture and monitoring ★★](#s48)
- [8.7 Cloud Network (AWS)★](#s49)
- [Module 9 Linux Operation and Maintenance Basics ★★★](#m9)
- [9.1 Command map (memorized by scene, not by letter)](#s50)
- [9.2 Permission](#s51)
- [9.3 Disk/Memory/CPU/Hardware Troubleshooting](#s52)
- [9.4 Linux Network Configuration](#s53)
- [9.5 SSH/server cannot log in & ping fails troubleshooting tree (high frequency)](#s54)
- [Module 10 Python, automated testing and AI ★★☆](#m10)
- [10.1 Python Capability Map in Network Engineering/Testing](#s55)
- [10.2 Automated testing framework layering: AW / SAW / use case](#s56)
- [10.3 The impact of the AI ​​era on network engineers (opinion question) ](#s57)
- [10.4 Python/Linux/AI tool testing preparation (frequently asked questions in interviews)](#s58)
- [Module 11 Special Network Testing Project ★★★ (Testing Post Core) ](#m11)
- [11.1 Testing Process and Defect Management](#s59)
- [11.2 QoS full solution (PQ/WRR/CAR/two-speed three-color bucket-the hardest hit area when resumes are questioned)](#s60)
- [11.3 Common questions (answers) in test job interviews](#s61)
- [Module 12: Scenario Troubleshooting and Comprehensive Expression ★★☆](#m12)
- [12.1 Troubleshooting methodology (the universal skeleton for all "how to troubleshoot" questions)](#s62)
- [12.2 Project and experience expression (STAR ​​+ three material cards)](#s63)
- [12.3 Non-technical but technology-related high-frequency Q&A](#s64)
- [12.4 15-minute self-check list before interview](#s65)
- [Appendix A: 15-minute flashcards before the exam (rhythms + numbers)](#appa)
- [Appendix B Huawei VRP/Cisco IOS Command Quick Reference](#appb)
- [Appendix C: Pre-examination self-examination form (for ticking)](#appc)

---

<a id="guide"></a>
## Zero, how to use this manual 90 minutes before the exam

> 💡 **Intuition**: These 90 minutes are not for "learning", but for **arranging the things you already know in order** to ensure that the first sentence you say during the interview is correct. Don't read from the beginning, just follow the schedule below.

| Time | What to do | Corresponding chapter |
|---|---|---|
| 0–15 min | Go through the "high-frequency formula + error-prone list" and correct confusing concepts (such as single-arm routing ≠ SVI, BGP without Hello) | Appendix A, "One sentence memory" for each module |
| 15–45 min | Intensive reading ★★★ Module: Forwarding process → OSPF → BGP → Linux → Test/QoS (according to the delivery position) | Modules one to four, nine, and eleven |
| 45–65 min | Scan ★★ Modules: Switching High Availability, DHCP/Multicast/OLT, Security Policy, Data Center/Cloud | Modules 5-8 |
| 65–80 min | Prepare "Project Words + Rhetorical Questions + English STAR" and self-examine your resume word by word (must know how to write it) | Module 12, Appendix C |
| 80–90 min | See only Appendix A Quick Fact Card + Appendix B Command Quick Check, repeat with eyes closed | Appendix A, B |

**One minute positioning (focus according to position)**
- **Network operation and maintenance/after-sales/technical support**: Modules one to seven + module twelve (troubleshooting) + equipment deployment/authentication login/VRRP/optical module.
- Interviews for this type of position often start with "Tell me about a fault you have dealt with", so you must be able to write down the troubleshooting skeleton in module 12**.
- **Network equipment testing (Huawei/New H3C testing, automation)**: Module 11 (QoS, use case design, defects) + Module 10 (AW/SAW, AI script) + Module 1/3/4 (the principles are questioned).
- Testing posts are most likely to be asked "How do you prove it is right?", so the protocol principles (modules 1/3/4) cannot be just configured but not explained.
- **Data center/cloud/CDN (Baishan Cloud, IDC type)**: Module eight (Spine-Leaf, VXLAN, MPLS, site selection and monitoring) + module one/twelve (troubleshooting ideas).
- **Foreign companies/NOC (Apple, Amazon)**: Module 9 Linux + Module 12 (NOC duty, English STAR, compliance awareness) + Operation and maintenance process (ITIL).

> ⚠️ **Reminder**: If there are only 30 minutes left, jump directly to **Appendix A Quick Fact Card + Module 12** for the highest profit. Points will be deducted if you fail to answer all the principle questions, but if you fail to answer the formulas and troubleshooting skeletons, you will directly reveal that you have "never done it".

---

<a id="m1"></a>
## Module 1 Network Basics and Forwarding Principles ★★★

> 🎯 **Answer in one sentence (say this first)**: The essence of network layering is **"Each layer only cares about one thing, and the failure of the upper layer will not affect the lower layer"**; and a complete forwarding is **"The second layer is responsible for sending the frame to the next hop on the same link, and the third layer is responsible for deciding who the next hop is"**. This module is the base for all inquiries - OSPF can't start, ping can't work, VLAN can't work, and finally we have to return to this forwarding flow chart.

<a id="s1"></a>
### 1.1 Layered model: aligning OSI and TCP/IP in one sentence

> 💡 **Intuition**: Layering is the **division of labor in express delivery** - the express company only cares about "delivering the package from point A to point B" (network layer), and does not care whether it contains documents or clothes (application layer), nor does it care what bag you use to pack it (presentation layer). In this way, when changing transportation tools (changing network cards, changing optical fibers), the people above do not need to change at all.

- **OSI seven layers (bottom-up)**: Physical layer → Data link layer → Network layer → Transport layer → Session layer → Presentation layer → Application layer.
- **TCP/IP four layers**: Network interface layer (physical + link) → Internet layer (IP) → Transport layer (TCP/UDP) → Application layer (session + presentation + application); **Five layers** (physical, link, network, transmission, application) are commonly used in teaching.
- **Why TCP/IP only has four layers**: Because it is derived from the **actual protocol stack**, the session layer and the presentation layer have no independent protocols to correspond to in the real protocol (TLS/encoding are stuffed into the application layer). OSI determines the model first and then determines the protocol, so there are many layers and it is not "implemented". I was asked in the interview "Why not use OSI", so I answered like this.
- **What do each layer do/represent the agreement (memorizing this column is enough to answer the question)**:
| Layers | Core Responsibilities | Represent Protocols/Technologies |
  |---|---|---|
| Physical layer | Bit stream, electrical/mechanical/media, encoding | Ethernet physical layer, optical fiber/twisted pair, optical module, RJ45 |
| Data link layer | Framing, MAC addressing, error detection, media access | Ethernet, 802.1Q (VLAN), STP, PPP, HDLC, LACP, ARP (between layer 2 and layer 3) |
| Network layer | Logical addressing, routing and forwarding, fragmentation | **IP, ICMP, OSPF(IP 89), IS-IS, BGP(TCP 179), IGMP(IP 2), PIM(IP 103), VRRP(IP 112), IPsec, GRE** |
| Transport layer | End-to-end, port multiplexing, reliable/unreliable | **TCP, UDP** |
| Session layer | Session establishment/management/termination | RPC, NetBIOS, TLS handshake part |
| Presentation layer | Encoding, compression, encryption | JPEG, ASCII, SSL/TLS encryption |
| Application layer | Provide services to users | HTTP/HTTPS(80/443), DNS(53), FTP(20/21), SSH(22), Telnet(23), SMTP(25), DHCP(67/68), SNMP(161/162), NTP(123) |
- **Must memorize analysis**: OSPF is not a transport layer! OSPF runs directly on IP (protocol number 89); BGP runs on TCP 179; RIP runs on UDP 520; DHCP is the application layer (UDP 67/68); ARP is "layer two and a half", parsing IP into MAC.
- **Why OSPF runs directly on IP**: Because it has to **control its own reliability** (LSA flooding relies on LSACK confirmation, DD relies on sequence numbers), and does not need TCP's set of retransmission and congestion control, which adds a layer of overhead and causes TCP failure to establish a connection.
- **Why BGP must run on TCP**: BGP needs to transmit **millions of routes** and **incremental reliable updates**, and TCP's reliable and ordered flow saves trouble. The price is - **BGP does not have Hello messages** and relies on TCP's Keepalive to stay alive, which is also a high-frequency error-prone point.

> 🎯 **One sentence to remember**: **OSPF runs naked IP 89, BGP rides TCP 179, RIP uses UDP 520, DHCP is application layer 67/68, and ARP is stuck between the second and third layers. **

<a id="s2"></a>
### 1.2 IP address: private network, special address, mask

> 💡 **Intuition**: The private network address is **"your own house number inside the park"** - it is not recognized nationwide (public network), but can be used casually in the park; when you exit the gate, it will be changed to the public network house number by NAT. The mask is **"The first few digits of the house number are the street name, and the last few digits are the building number."**

- **Private addresses (RFC1918, not routable on the public network)**: `10.0.0.0/8`, `172.16.0.0/12` (**172.16–172.31**), `192.168.0.0/16`.
- **Special Addresses**: `127.0.0.0/8` loopback; `169.254.0.0/16` link local (auto-assigned on DHCP failure); `0.0.0.0/8` this network/default route; `224.0.0.0/4` multicast; `240.0.0.0/4` reserved (`255.255.255.255` restricted broadcast); `100.64.0.0/10` carrier CGNAT.
- **See the practical meaning of `169.254.x.x`**: The client **did not get the DHCP address**. When troubleshooting on-site, the first time you see 169.254, you should check the "DHCP link/relay/address pool" instead of checking the route.
- **Trap**: `172.0.1.1` is a public network address (only 172.16–172.31 is a private network).
- **Memory Tips**: `172.16` to `172.31`, the 16 Class B network segments in the middle are private networks; `172.0` ~ `172.15` and `172.32` are all public networks.
- **Mask/Unmask**: Subnet mask 1 means network bit, 0 means host bit; **Unmask (wildcard)** On the contrary, 0 means must match, 255 means ignore; `/24 = 255.255.255.0 = 0.0.0.255`.
- **Why OSPF/ACL uses anti-mask**: Because "0 = must match strictly, 255 = does not care about the semantics of "closer to "matching rules", when writing ACL and writing network declaration, a continuous address can be accurately delineated. Most of Huawei's OSPF now uses masking, but ACL still uses anti-masking.
- **CIDR/VLSM**: Classless inter-domain routing (route aggregation, such as `192.168.0.0/24 + 192.168.1.0/24 → 192.168.0.0/23`); variable-length subnet mask (different masks for different network segments, saving addresses); number of available hosts = 2^host bits − 2 (network address, broadcast address not available); `/30` = 2 available (commonly used for point-to-point interconnection), `/31` can be used for point-to-point (RFC 3021), `/32` = Host routing/Loopback.
- **Why are point-to-point now using `/31`**: `/30` is a waste of two addresses, `/31` uses these two addresses at both ends, relying on the premise that "there is no broadcast requirement at both ends of the link". The operator has a huge number of links, `/31` can save a lot of addresses in a year.
- **What will happen on site**: `/31` If the two ends are configured incorrectly (written as `/30`), **the interface protocol will not be up or the routing will be blocked**, and `display ip interface brief` seems to have IPs, so it is easiest to check for a long time. Remember `/31` must be matched with `/31` at both ends.

> 🎯 **Memory in one sentence**: **Three major segments of the private network: 10 / 172.16–31 / 192.168; seeing 169.254 means DHCP is down; mask 1 is the network bit, and anti-mask 0 matches; `/30` two are available, `/31` point-to-point, `/32` host routing. **

<a id="s3"></a>
### 1.3 Layer 2 forwarding: What exactly does the switch do?

> 💡 **Intuition**: The switch is a **"reception desk with a good memory"** - who has come in from which door, it is recorded in the book (MAC table); next time someone comes to find this person, it will direct the way; if there is no book in the book, it will stand in the hall and shout (flooding) to see who answers the door.

- **Three key tables**: **MAC address table** (MAC + VLAN + outgoing interface + type + aging time), **VLAN table**, **ACL/port security and other policy tables**; the switch also has an **ARP table** (layer 3 switch, used for SVI).
- **Forwarding process (received a frame)**:
1. Verify FCS and discard errors;
2. **Source MAC learning**: Write "source MAC + belonging VLAN + incoming interface" into the MAC table on the **incoming interface** (default aging is 300 s; if the same MAC appears on other interfaces → the update is called **MAC drift**);
- **Why learn the source MAC first and then check the destination MAC**: Because "learning" is done ** casually** - the source MAC is naturally carried in the frame, and if you don't learn it, you won't learn it; learning it first and then checking it can make the "first communication" immediately become a known unicast when the packet is returned.
- **MAC drift is a golden clue for troubleshooting**: The same MAC jumps repeatedly between two ports, usually a **loop** (two switches are connected incorrectly) or **two servers/virtual machines grabbing the same IP**. If you see a MAC flapping alarm, check the topology loop first.
3. **Check table**: Press "Destination MAC + VLAN" to check the table;
- **Why check with VLAN**: Because different VLANs may have the same MAC (virtualization, container scenarios), the MAC table must be isolated by VLAN, otherwise traffic will flow.
4. **Forwarding**: hit unicast → forward from the outgoing interface (discard if the outgoing interface = incoming interface); **missed (unknown unicast) → flood within the same VLAN**; **broadcast → flood in the same VLAN**; **multicast → flood in the same VLAN (or forward according to the IGMP Snooping table)**;
- **"Discard if outbound interface = inbound interface" is for loop prevention**: The switch will never spit out a frame through the port it came in from. This is the most basic anti-loop logic of Layer 2.
- **The cost of unknown unicast flooding**: If there are a large number of unknown unicasts in the network, it will **occupy all port bandwidth** - this is why IGMP Snooping (multicast) and port isolation are required.
5. Remove/strip the 802.1Q **VLAN Tag** (4 bytes, 12-bit VID supports 4094 available VLANs) on the trunk link, and recalculate the FCS. **The switch does not change the IP or MAC. **
- **Why 4094 and not 4096**: There are 4096 total values ​​for 12-bit VID, **0 and 4095 are reserved** (0 means priority tag/no VLAN, 4095 is reserved), so 1–4094 is available.
- **Whose business is ARP**: "Sending ARP if the MAC cannot be found" is the behavior of the **host or layer 3 interface**, not the switch's handling of unknown unicasts. Host process: determine the same network segment? Direct ARP destination IP in the same network segment; ARP gateway IP in different network segments → encapsulated after MAC.
- **This is the most frequent "wrong answer"**: Many people will say "the switch sends ARP if it cannot find the MAC". The switch doesn't send ARP at all, it just floods. ARP is a behavior only available for devices with IP (host/router/layer 3 switch SVI).
- **VLAN port type** (Huawei/H3C/Cisco common idea):
| Type | Frame receiving processing | Frame sending processing | Purpose |
  |---|---|---|---|
| **Access** | Tag the frame without tag with PVID tag | Strip the tag and send without tag | Connect to terminal/server |
| **Trunk** | tagged frames are received by tag (within the allow list); untagged frames are PVID tagged | Only **PVID VLAN strips tags (untagged)**, and other VLANs are tagged | Switch interconnection |
| **Hybrid (Huawei/H3C)** | Same as Trunk | Each VLAN can be customized to send tags or untagged | Multiple untagged VLAN scenarios (such as IP phone + PC common port) |
| **QinQ** | Add another layer of carrier VLAN tag (802.1ad) to the outer layer | Peel off the outer layer | Carrier Layer 2 VPN extension |
- **The PVID (native VLAN) of the Trunk is error-prone**: On the Trunk, **only the PVID of that VLAN has no tag in the outbound direction**, so the PVID of the Trunk at both ends must be consistent, otherwise "VLAN misalignment" will occur - VLAN 10 is obviously allowed, but the actual traffic goes to other VLANs.
- **Why Hybrid is unique to Huawei/H3C**: It completely hands over the control of "which VLANs are tagged and which are not" to the user. One port can carry multiple untagged VLANs at the same time, which is especially useful in scenarios where IP phones + PCs share a port, or a server has multiple VLAN access.
- **One sentence memory**: **The source MAC is inbound and the destination MAC is inbound; known unicasts are sent according to the table, and unknown unicasts are panned with VLAN; the switch does not move IP and MAC, only VLAN tags. **

<a id="s4"></a>
### 1.4 Layer 3 forwarding: The complete seven steps of PC1 pinging PC2

> 🎯 **Answer in one sentence (say this first)**: IP address ** remains unchanged** (unless there is NAT), **MAC address is rewritten for each hop**, **TTL is reduced by 1** for each layer 3 device passed through; only the outbound and return routes exist, the ping can be successful.
> 💡 **Intuition**: Think of the IP as the **recipient address** (unchanged from Beijing to Shanghai), and the MAC as the **handover person** at this station (Beijing courier → transfer station → Shanghai courier, changing people at each station). TTL is "the maximum number of transfer stations for this package. If it exceeds the maximum number of transfer stations, it will be immediately invalidated." This prevents the package from endlessly looping in the loop.

**Scenario**: PC1 (192.168.1.10/24, gateway 192.168.1.1) accesses PC2 (192.168.2.20/24, gateway 192.168.2.1). The two gateways are on layer 3 switches/routers. **All ARP and MAC caches have been cleared**.

1. **PC1 determines the network segment**: `192.168.1.10/24` and `192.168.2.20` are different network segments → hand it over to the gateway.
- The host uses its own mask to perform an AND operation, comparing the **network segment** instead of "whether it is the same switch". Mismatching of the mask (`/8` becomes `/24`) will cause the host to treat the local network segment as the external network, or the external network as the local network segment - **This is a common reason for "can ping the gateway but cannot ping the same network segment"**.
2. **ARP Gateway**: ARP cache has no gateway MAC → PC1 sends **ARP Request broadcast** (Who is 192.168.1.1?) → Gateway replies **ARP Reply** → PC1 records the gateway MAC.
- **So the first message after clearing the cache is an ARP request (broadcast), not ICMP. **
- **Interview question "What is the first packet captured?"**: Answer ARP Request. This is the question that can best distinguish between "really captured the package" and "memorized the book".
3. **PC1 encapsulation and sending**: source IP=PC1, destination IP=PC2, source MAC=PC1, destination MAC=**gateway MAC**; the switch/access device forwards to the gateway according to Layer 2 (SVI/VLANIF interface of Layer 3 switch).
- **Note that the purpose MAC here is the gateway's, not PC2's** - many beginners will write it as PC2's MAC, which means they don't understand "different network segments must go through the gateway" at all.
4. **Gateway decapsulation table lookup**: Check that the destination IP is not your own → Check the **routing table** and do the **longest match** → Find the route to 192.168.2.0/24 (direct connection/static/OSPF/BGP) → **TTL minus 1, recalculate the header checksum** → Determine the outgoing interface and next hop (if it is directly connected to PC2, ARP PC2's MAC first; if there is a next hop, ARP next hop).
- **What does "longest match" mean**: There may be `192.168.0.0/16` and `192.168.2.0/24` in the routing table at the same time, and the destination IP of the packet falls within the two ranges. **Select the one with a longer (more accurate) mask**. This is why the `/32` host route always takes precedence.
- **TTL minus 1 Why the checksum needs to be recalculated**: Because the TTL field itself is part of the IP header, if it is changed, the header will change, and the checksum must be recalculated accordingly (the IPv4 header checksum only covers the header, not the data).
5. **Re-encapsulation (rewriting the Layer 2 header)**: Source MAC=**Outbound interface MAC**, Destination MAC=**Next hop/PC2 MAC**; **IP remains unchanged (without NAT)**.
6. **Repeat steps 4 and 5 hop by hop**: Each layer 3 device is "unlocking layer 2 → check routing → TTL-1 → rewrite layer 2 header"; the layer 2 switch only checks the MAC table for forwarding and does not move IP/TTL/MAC.
- **Distinguish between layer 2 and layer 3 devices in one sentence**: **Those that move MAC are rewritten by layer 3 devices, those that move IP are only NAT, and those that move TTL are only layer 3 devices. ** The layer 2 switch does not move any of the three.
7. **PC2 Return Packet (ICMP Echo Reply)**: PC2 also depends on the gateway (or routing), **return route must be present**: If there is only an outbound route and no return route, it is the classic reason of "the outbound packet can be received, but the return packet is lost → ping fails".
- **Troubleshooting signal**: If `tracert` can go all the way to the last hop, but the ping fails, **first suspect the return route or the peer firewall**, and don't struggle on the outbound journey.

**Memory**: **IP remains unchanged end-to-end; MAC is rewritten hop-by-hop; TTL is reduced by 1 hop-by-hop; the backhaul is symmetrical. ** If there is NAT in the middle: the source/destination IP and port are rewritten on the NAT device and a session table is created, and the return packet is reversely converted according to the session table.

> ⚠️ **Additional**: `tracert` (Cisco/Huawei `tracert`, Linux `traceroute`) relies on **gradually increasing the TTL** and allowing the devices along the way to respond to ICMP timeout (Type 11, Code 0). So **if there is a device on the path that blocks ICMP, tracert will display a bunch of `* * *`**. This does not mean that the hop is unreachable, it just means that it does not answer. During the interview, I was asked "What do the asterisks in the tracert mean?", so I answered like this.

<a id="s5"></a>
### 1.5 Cross-VLAN communication: single-arm routing vs SVI (two concepts that are easy to confuse)

> 💡 **Intuition**: VLAN is **dividing a large office into several compartments**, and the compartments are separated by walls (broadcasting is blocked). In order for people in compartment A to find people in compartment B, they must find someone who can climb over the wall (gateway). Single-arm routing = **Hire a doorman to stand in the corridor and use only one corridor to work**; SVI = **Just install an intercom phone in each cubicle, and the telephone switchboard is the switch itself**.
> 🎯 **Answer in one sentence (let’s talk about this first)**: Different VLANs are different broadcast domains and cannot communicate at layer 2. They must go through the layer 3 gateway**; the implementation methods include **single-arm routing** (router sub-interface, using Trunk) and **SVI/VLANIF** (direct routing within the layer 3 switch). Now the mainstream in campuses and data centers is SVI.

- **Why cross-VLAN routing**: Different VLANs = different broadcast domains, layer 2 isolation, and intercommunication must go through layer 3 forwarding (gateway).
- **Single-arm routing**: A **router** uses **one physical port** to connect to the **switch Trunk**, draw **sub-interfaces** on the router's physical port, and each sub-interface `dot1Q termination vid X` (Cisco: `encapsulation dot1Q X`) + be assigned the VLAN gateway IP + turn on ARP broadcast (`arp broadcast enable`). Data: Host VLAN10 → Trunk with tag 10 → Router sub-interface strips tag → Routing → Re-tags 20 from sub-interface → Switch transfers to VLAN20 host.
- **Why must it be turned on `arp broadcast enable`**: Huawei sub-interfaces **do not respond/do not send ARP broadcasts** by default (for performance). If it is not turned on, the hosts in the VLAN **cannot find the gateway**, and the performance is "the gateway cannot ping, and the VLAN cannot be pinged". This is the most frequent pitfall point for single-arm routing.
- **Why is it called "single-arm"**: All inter-VLAN traffic must **circulate in and out of the same physical port**. This link is the upper limit of the entire bandwidth, and once this port is connected, all inter-VLAN communications in the entire network will be interrupted - a single point of failure.
- **SVI / VLANIF (layer 3 switch)**: Build a layer 3 interface (Huawei `interface Vlanif 10` + IP; Cisco `interface Vlan 10` + IP; H3C `interface Vlan-interface 10`) directly on the **switch** for each VLAN, and the host gateway points to the respective interface; **direct routing within the switch** completes forwarding between VLANs, and the data does not leave the device.
- **Why SVI is faster**: It uses **hardware ASIC line-speed forwarding**, so there is no need to actually send the packet out of the device and then loop it back; single-arm routing needs to be processed by the router CPU/interface, which suffers from bandwidth and delay.
- **Comparison**: Single-arm routing saves switch layer three capability costs, but single-link bandwidth bottleneck + single point, scattered configuration; SVI wire-speed hardware forwarding, gateway and switching integration, high scalability, is the mainstream of campus/data centers. **Huawei Layer 3 physical port** available `undo portswitch` → Directly configure IP as routing port.
- **Note that SVI also has pitfalls**: the up/down of the Vlanif interface **depends on whether any member ports in the VLAN are in the up state**. If there is no active port in VLAN 10, `Vlanif 10` will go down and the route will disappear - manifested as "the remote ping cannot reach the gateway of this network segment". Therefore, when doing SVI, always leave at least one active port in `vlan 10`, or use Loopback/management VLAN to keep it alive.
- **Interview Technique**: First explain clearly "Three layers must be used to cross VLAN", then talk about the two implementations, and finally compare bandwidth/performance/scenarios.

<a id="s6"></a>
### 1.6 MTU and Sharding ★★

> 💡 **Intuition**: MTU is the **maximum size of the truck bed**. If the cargo is larger than the carriage, it will either be split into several trucks (fragmentation), or the driver will directly reject it and tell you "the car is too small" (ICMP requires fragmentation). The most troublesome thing is that a tunnel in the middle is covered with a layer of packaging boxes (GRE/VXLAN). A section of the carriage is occupied, and if you load the goods according to the original size, it will get stuck.
> 🎯 **Answer in one sentence (say this first)**: The default MTU of Ethernet is 1500 (excluding layer 2 header). When the limit is exceeded, IPv4 relies on the DF bit to decide whether to **discard and return ICMP fragment notification** or **fragment by the router**; tunnel encapsulation will consume additional MTU, so the overlay network must increase the MTU or decrease the TCP MSS.

- **MTU**: The maximum IP packet length that the interface can carry at one time, **Ethernet default is 1500 bytes** (IP layer, excluding 14-byte Ethernet header); the common Layer 2 MTU of the interface is 1518/1522 (including header/label); Jumbo frame Jumbo can reach 9000.
- The origin of **1518 / 1522**: `14 字节以太网头 + 1500 IP 载荷 + 4 字节 FCS = 1518`; with 802.1Q tag, there are 4 more bytes → **1522**. During the interview, I was asked "Why ping -l 1472", and the answer was `1500 − 20(IP 头) − 8(ICMP 头) = 1472`.
- **What to do if the limit is exceeded**: IPv4 if **DF=1** → Directly discard and return **ICMP requires fragmentation (Type 3, Code 4)** (actually blocked by ACL/firewall is more common); **DF=0** → Router fragmentation (increases delay/amplifies fragmentation loss).
- **What does "fragment loss amplification" mean**: A message is split into 5 pieces. **If any piece is lost, the entire message will be discarded**, and the upper layer must retransmit the entire data. Therefore, the more fragments there are, the actual probability of packet loss is magnified several times - this is why applications try to rely on MSS negotiation to avoid fragmentation.
- **DF=1 + firewall blocks ICMP = PMTUD black hole**: The source does not receive the "fragmentation required" notification and thinks it can pass, so **all large packets are lost and small packets are normal**. The classic phenomenon is "I can log in and open web pages, but it freezes when transferring large files/remote desktop." This is the most hidden type of problem in troubleshooting.
- **Sensitive points of the protocol to MTU**: **OSPF's DD packets are not fragmented** → If the MTU at both ends is inconsistent, it will get stuck in **ExStart/Exchange**; GRE tunnel requires an additional +24 bytes, **VXLAN requires an additional +50 bytes** (outer IP+UDP+VXLAN header), and the overlay network MTU is not enough and "small packets will pass, and large packets will hang"; TCP uses **MSS** negotiation (usually = MTU−40), a small MTU in the middle will cause packet loss/PMTUD black hole.
- **Why OSPF is stuck at ExStart/Exchange instead of Down**: Because OSPF neighbors are built by **Hello**, Hello is very small and not affected by MTU, so the neighbor can reach ExStart; when reaching ExStart, it needs to negotiate master-slave and exchange **DD (Database Description) messages**, DD contains the interface MTU field, **if the MTU at both ends is inconsistent, it will get stuck and will not go down**. So the phenomenon is "the neighbor keeps stopping at ExStart".
- **Source of GRE +24 / VXLAN +50**: GRE = `20 字节外层 IP 头 + 4 字节 GRE 头 = 24`; VXLAN = `20 外层 IP + 8 UDP + 8 VXLAN 头 + 14 内层以太头 ≈ 50`. Therefore, the Underlay MTU should generally be set to **1550 / 1600 or above**.
- **Troubleshooting method**: `display interface X` / `show interface` Check the interface MTU; `ping -f -l 1472 对端` (**-f does not fragment**, 1472+28=1500; if it can be connected, the path MTU ≥1500); `ping -f -l 1473` It should not be connected; change the packet length hop by hop/capture the packet to see the length; OSPF can be used `ospf mtu-enable` to verify the DD MTU or `ignore mtu-check` (Huawei/Cisco corresponding command); Check the requirements after overlay network and encapsulation.
- **"Dichotomous method to find PMTU" technique**: `ping -f -l` Gradually decrease from 1472 downwards (such as 1400, 1300), and the maximum value that can be passed is close to the path MTU. This is the most practical method on site.
- **`ospf mtu-enable` Trade-off**: If MTU inconsistency between the two ends is enabled, the neighbor will be blocked directly (which is safer and can expose problems in advance); if it is disabled/ignored, the neighbor will be able to function, but hidden faults such as incomplete database synchronization and LSA loss may occur. It is recommended for production.

> 🎯 **One sentence memory**: **1500 is about the IP layer, 1518/1522 includes layer 2; DF=1 drops packets back to ICMP Type 3 Code 4, DF=0 router fragmentation; OSPF's DD does not fragment, MTU inconsistent card ExStart; GRE +24, VXLAN +50. **

<a id="s7"></a>
### 1.7 Physical layer and optical module/fiber ★★

> 💡 **Intuition**: Optical fiber is **"a network cable that uses light instead of electricity"**. Single-mode is like a laser pointer - the beam is thin and travels far but requires alignment; multi-mode is like a thick water pipe - the light bounces around in it and can only run short distances but is cheap. Modules and jumpers must be "matched in thickness". Mismatching is like connecting a thin straw to a thick water pipe, and light will leak out.
> 🎯 **Answer in one sentence (say this first)**: Optical link troubleshooting is based on the six steps of "Physical status → Optical power → Wiring/wavelength → Module matching → End face/loopback → Upper layer protocol"; among them, ** single-mode yellow fiber 1310/1550 runs long distances, and multi-mode orange/aqua blue 850 runs in the computer room**. The module and jumper must be of the same type.

- **Optical module package**: SFP (1G/622M), SFP+ (10G), SFP28 (25G), QSFP+ (40G), QSFP28 (100G), QSFP-DD (400G); **Dual fiber (one core each for TX/RX)** vs **Single fiber bidirectional BiDi (one core, two different wavelengths, such as 1310/1550 Pairing)**;**Single-mode modules must be equipped with single-mode jumpers, and multi-mode modules must be equipped with multi-mode jumpers**.
- **Package naming rules**: `SFP` = Small Form-factor Pluggable, the number after the rate directly corresponds to the number of channels and the single channel rate** - `QSFP` is 4 channels (Quad), `SFP28` is 25G single channel, `QSFP28` is 4×25G = 100G, `QSFP-DD` is double density 8 channels → 400G. Memorizing this rule is easier than memorizing a list.
- **Key constraints of BiDi**: The modules at both ends must have wavelength pairs** (one end transmits 1310 and receives 1550, and the other end vice versa), and must be paired with the same manufacturer and model, and cannot be from factory A on one end and factory B on the other. Most of the "single fiber failure" at the site is due to the wavelengths not being paired or the models at both ends being mixed.
- **Single mode vs multimode**:
| Item | Single Mode (SMF) | Multimode (MMF) |
  |---|---|---|
| Core | 9/125 μm | 50/125 or 62.5/125 μm |
| Sheath color | **yellow** | OM1/OM2 orange, OM3/OM4 aqua blue (OM4 also has purple), OM5 green |
| Light source/wavelength | 1310 nm / 1550 nm (DFB/EML) | 850 nm (VCSEL) multi-mode laser |
| Distance | 10 km–80 km+ | OM3 10G 300 m, OM4 10G 400 m, 100G about 100 m |
| Typical scenarios | Park backbone/metropolitan areas/operators | Short-distance interconnection in the computer room |
- **What does "9/125" mean**: The front is **core diameter** (9 μm), and the back is **cladding diameter** (125 μm). The thinner the fiber core, the light can only travel in one mode (single mode) with small dispersion and can travel far; the thicker the fiber core, the more multi-mode the light will be, with large dispersion and cannot travel far. In the interview, I was asked "Why does single mode travel far", and the answer was from the chain of thin fiber core → fewer modes → small dispersion.
- **Color is the fastest way to identify on site**: **yellow = single mode**, **orange/aqua = multi-mode**. Seeing "yellow optical fiber plugged into multi-mode module" can basically determine the mismatch.
- **Troubleshooting sequence if the interface cannot come up**: ① `display interface` Check whether the physical up/down, speed/duplex are consistent at both ends, and whether it is shutdown; ② Read **optical power** (`display transceiver verbose` / `show interfaces transceiver`, whether RX is within the sensitivity ~ overload range, RX is weak = attenuation/dirty/bent/distance exceeds the limit, RX is too strong = light attenuation is required); ③ Check **TX/RX Whether the connection is reversed (double fibers need to be crossed), and whether the BiDi wavelengths are paired; ④ The module type/rate/wavelength at both ends matches, and whether it is compatible with the original factory; ⑤ Clean the end face, replace the jumper, and loopback test (`loopback internal`) to distinguish the module/port/link; ⑥ Check the STP blocking/VLAN release/aggregation member status after the optical port is up.
- **RX weak vs RX strong are two completely different diseases**: **RX weak** means "not enough light" - dirty, bent (the optical fiber cannot be less than the minimum bending radius), the distance exceeds the limit, and the jumper is bad; **RX strong** means "too much light" - short-distance direct connection to long-distance modules will be **overloaded** (exceeding the receiver overload point), and **light attenuation** needs to be added. Many people only know how to check "weak light" and are confused when they encounter "excessive light".
- **Why step ⑥ depends on STP/VLAN**: Because "physically up but business is blocked" is often an upper-layer problem - the port is blocked by STP, the VLAN is not released, and the aggregation member is not selected. **Physical communication ≠ Business communication**, this step can avoid checking all the way on the optical path.
- **How ​​to use the loopback test**: `loopback internal` (internal loopback) verifies whether the **module and local port** are normal; `loopback external` requires an external short-circuited optical fiber to verify the **optical link**. Using "the inner loop is connected and the outer loop is blocked" can locate the problem of the **link/peer** instead of the local module.
- **Server hardware perspective** (Aibo on the cloud): CPU (channel × core), memory (ECC/channel), hard disk (SATA/SAS/NVMe hot-swappable), RAID card (with cache/BBU), network card (electrical port/optical port 1G/10G/25G/100G, Bond), motherboard PCIe, **BMC/out-of-band management port (iBMC/iDRAC/iLO/IPMI)**, redundant power supply (1+1), fan; see module nine for Linux.
- **The out-of-band management port (BMC) is a life-saving channel**: When the business network port is all down and the OS cannot be started, the **BMC/out-of-band port can still be accessed**, and you can remotely view hardware logs, remotely power on and off, and reinstall the system. The interview asked "How to save the server if it cannot be accessed", and out-of-band management is the standard answer.
- **Why emphasize "redundant power supply 1+1" and Bond**: These two are the minimum configurations for **single-machine high availability** - dual-channel power supply + network card as Bond (active/standby or load sharing), and the business will continue if any channel fails.

> 🎯 **One sentence memory**: **Yellow fiber single-mode 1310/1550 runs far, orange/aqua multi-mode 850 runs close; RX weakly detects the bending distance of dirt, RX imposes light attenuation; first physical, then optical power, then wiring wavelength, then module matching, then end-face loopback, and finally STP/VLAN. **

<a id="s8"></a>
### 1.8 IPv4 vs IPv6 ★

> 💡 **Intuition**: IPv4 is like an old city with only 4.3 billion house numbers. If it is not enough, it can only use "shared housing" (NAT); IPv6 directly expands the house numbers to "one number for every grain of sand", so **NAT** and **broadcasting** are no longer needed (changed to "shout only among those who need it"), and the router has to do less work.
> 🎯 **Answer in one sentence (say this first)**: IPv6 uses **128-bit address**, **fixed 40-byte header**, **no broadcast** (only unicast/multicast/anycast), **no router fragmentation**, **use NDP to replace ARP**, **support SLAAC stateless auto-configuration**; the transition relies on dual stack, tunnel, and NAT64.

- Address 32 bits (dotted decimal) vs **128 bits** (colon hexadecimal, supports `::` zero compression, IPv4 mapping `::ffff:a.b.c.d`).
- **Why IPv6 does not require NAT**: The 128-bit address space is enough to assign a globally unique address to **every device (including the Internet of Things)** and restore end-to-end reachability - this is also the reason why "CGNAT disappears and P2P applications become simpler in the IPv6 environment".
- IPv6 header is fixed at 40 bytes, **no header checksum, no fragmentation field (fragmentation by the source, using extension header)**, option moved to extension header → router forwarding is simpler.
- **Why dare to remove the header checksum**: Because IPv6 assumes that the lower layer (Ethernet FCS) and the upper layer (TCP/UDP checksum) have been checked once each, and the link layer is reliable. Checking again in the middle is a **pure waste**. **Removing the checksum prevents the router from recalculating every hop**, directly benefiting the forwarding performance.
- **Why fragmentation is given to the source**: The router does not fragment, which means that **there will be no fragmentation on the path**, which avoids the IPv4 problem of "losing the entire packet in one piece"; the source relies on PMTUD to calculate the appropriate packet length in advance.
- IPv6 **No broadcast**, only unicast, multicast (`FF00::/8`), anycast; `2000::/3` global unicast, `FE80::/10` link local, `::1` loopback.
- **No broadcast, what to do with ARP**: Switch to **multicast NDP** (NS/NA), which only sends to the "link local multicast address" instead of shouting to the whole network like ARP - **This is the key design of IPv6 to reduce broadcast storms**.
- **`FE80::/10` Link local required**: Each IPv6 network card **automatically generates a FE80 address** (often configured with EUI-64), which is used for neighbor discovery and routing protocol neighbor establishment. When troubleshooting, "the peer's global address cannot be pinged but the FE80 can be reached" often indicates a **route/prefix advertisement** problem rather than a link problem.
- **SLAAC** (Stateless Address Autoconfiguration): The host sends RS (Route Request), the router returns RA (Route Advertisement, including prefix) → the host generates its own interface ID (EUI-64 or privacy extension) to complete the configuration; **NDP (Neighbor Discovery)** uses NS/NA instead of ARP, and RS/RA instead of route discovery; DHCPv6 can still be used for stateful allocation/DNS.
- **What does "stateless" mean**: The DHCP server** does not need to record "which MAC took which address"** - the router only broadcasts the prefix, and the host spells it out on its own. Without the state table, there are fewer failure points, but the price is that DNS cannot be obtained by default (RDNSS options in RA have different support), so DHCPv6 (stateful) is often used to send DNS.
- Transition: dual stack, tunnel (6to4/ISATAP/GRE), translation (NAT64/DNS64).
- **Dual stack**: The same device runs IPv4 and IPv6 at the same time. It is **the simplest but requires all links of the network to be upgraded**, so it is commonly used during the transition period. **NAT64/DNS64** allows pure IPv6 clients to access IPv4 resources and rely on DNS64 to synthesize the `64:ff9b::` prefix address.
- Interview answer: "Length/Header/Address Type/Configuration Method (NDP/SLAAC)/Transition" is enough for each of the five points.
- **Question and prediction**: "What are the advantages of IPv6" - answer** address space, simplified header (fast forwarding), no broadcast (reduce storms), end-to-end reachability (free of NAT), source-end fragmentation (reduce fragmentation)**; "Why has it not been popularized yet" - answer** There are too many existing IPv4s, NAT covers up the lack of addresses, the transition plan is complex, and the operation and maintenance and security systems (such as ACL/logs) need to be rebuilt**.

> 🎯 **One sentence memory**: **128-bit, 40-byte fixed-length header, no checksum, no fragmentation, no broadcast, multicast FF00::/8, link-local FE80::/10, ::1 loopback, NDP instead of ARP, SLAAC auto-configuration; transition to dual stack/tunnel/NAT64. **

---

<a id="m2"></a>
## Module 2: Overview of Routing Protocols and Static Routing ★★

> 🎯 **Answer in one sentence (say this first)**: The routing table is a **map of "where to find whom"**; there are three types of routing sources: direct connection, static, and dynamic; **Compare the mask length first (the longest match), the same prefix and then the priority (the smaller the better), the same protocol then compare the metric (the smaller the better), all the same it is ECMP load balancing**.

<a id="s9"></a>
### 2.1 Routing table and routing source

> 💡 **Intuition**: Routing tables are **navigation software**. There may be several roads (several routes) to the same destination. Navigation should choose one according to the rules: **pick the "most accurate road name" first (the longest match)**, then pick the "more reliable road" (the source with higher priority) if the road name is the same, and the source is the same only if it is shorter than the "distance" (smaller metric value).

- **Routing table entry elements**: destination network/mask, protocol source, priority (Preference)/administrative distance (AD), metric (Metric), next hop, and outbound interface.
- **Source**: Directly connected (Connected), Static (Static), Dynamic (IGP/EGP); **Longest match first** (/32 host route is the most accurate), compared with the same prefix, the one with the smaller priority is preferred**, compared with the same protocol, the one with the smaller metric value is preferred**, and if the price is equal, load sharing (ECMP).
- **Why is the order like this**: The mask length determines "whether this route is talking about the same thing." Only **with the same prefix** can we compare the source reliability; only the same source (same protocol) is qualified to compare the path cost. This is the fixed logic of three-level comparison.
- **ECMP must be "equal"**: only if the **priority and metric are the same** will the load be shared. **Non-equivalent loads** are only supported by EIGRP (by variance), not OSPF - this is a common question.
- **Default priority (Preference / administrative distance AD, the smaller the better)**: Huawei VRP - direct connection 0, OSPF 10 (outside ASE 150), IS-IS 15, static 60, RIP 100, BGP (EBGP/IBGP) 255; Cisco IOS - direct connection 0, static 1, EBGP 20, OSPF 110, IS-IS 115, RIP 120. IBGP 200. When answering the question, state the principle of "direct connection has the highest priority → static/IGP → BGP. Finally, the same prefix should be compared with the priority, and the same protocol should be compared with the measurement." The most common numbers are Cisco caliber.
- **The biggest difference between Huawei and Cisco**: **The location of BGP**. In Huawei VRP, the **BGP priority is 255 (the lowest, usually not involved in the optimization)**, because Huawei's design is that "BGP routing depends on policy selection, not priority and IGP competition"; in Cisco, **EBGP 20 is extremely high, and IBGP 200 is very low**. **So in cross-vendor interviews, you must first ask "Which manufacturer's caliber do you use?"**, otherwise the numbers will be wrong.
- **The significance of OSPF external ASE 150**: The priority of external routes introduced to OSPF is only 150 (Huawei), which is much worse than internal OSPF (10) - **This is to prevent external routes from "polluting" the internal routing table** and ensure that accurate routes within this domain are always given priority.
- **Why the direct connection is 0**: The direct connection route is the **interface up, which automatically generates the ** and most reliable fact. There is no possibility of being "cheated", so it has the highest priority.

> 🎯 **One sentence to remember**: **Mask first (longest match) → then priority (smaller is better) → then measure (smaller is better) → If they are all the same, ECMP; direct connection 0 is the highest, Cisco static 1 / OSPF 110 / RIP 120 / EBGP 20 / IBGP 200, Huawei OSPF 10 / static 60 / RIP 100 / BGP 255. **

<a id="s10"></a>
### 2.2 Three types of routing protocols (must memorize and compare)

> 💡 **Intuition**: The three types of protocols are **three ways of knowing the way**. **Distance vector** = "Just ask passerby A, he said to go east 3 miles, so go east 3 miles" (only know the distance and direction); **Link status** = "Get the map of the whole city, calculate the shortest path yourself" (whole network topology); **Path vector** = "Look at which provinces this train passes through, pick one according to the policy" (passed AS sequence + policy).
> 🎯 **Answer in one sentence (say this first)**: Distance vector** only knows distance and direction** (RIP/EIGRP, relies on split horizon to prevent loops, slow convergence); link status** floods LSA, builds LSDB and then runs SPF** (OSPF/IS-IS, calculates the tree by itself, naturally loop-free, fast convergence); path vector** with AS_PATH relies on policy routing** (BGP, for inter-AS, TCP 179, million routes).

| Type | Algorithm | What to Know | Representation | Loop Prevention | Features |
|---|---|---|---|---|---|
| **Distance Vector** | Bellman-Ford, informing neighbors "I am distance N from network segment
| **Link status** | Flooding LSA construction **LSDB** → **SPF (Dijkstra)** | Whole network topology | OSPF, IS-IS | Calculate the tree by yourself, naturally loop-free | Fast convergence, divided into regions, consume CPU/memory, suitable for single domain IGP |
| **Path vector** | Carrying **AS_PATH** path list, determined based on policy | Passed AS sequence + attributes | BGP | AS_PATH containing the AS will be discarded; IBGP split horizon | For inter-AS, million routes, super policy, TCP 179 |

- **EIGRP**: Cisco proprietary (partially opened in 2013), **DUAL algorithm**, **Feasible Successor FS** (anti-loop core), composite metrics (bandwidth + delay by default, load/reliability optional), no zone concept but with AS, support for non-equivalent loads; only available for Cisco equipment, not used for multi-vendor networks.
- **Why is it called "hybrid"**: It **notifies neighbors** like a distance vector (only the results are notified), but **internally uses a link state topology table + DUAL algorithm** to ensure no loops and fast convergence. Therefore, it "learns quickly and converges quickly", but it is still a communication method that "only knows the direction".
- **"Feasible successor FS" is the loop prevention core**: FS satisfies FC (feasibility condition) - **neighbor's RD < local FD**, there is no loop on this link, so you can **prepare a backup path** in advance, if the main path is broken** switch immediately without recalculation**. This is why EIGRP converges extremely quickly.
- **IS-IS**: link status, runs directly on Layer 2 (CLNP), has good TLV expansion, is commonly used in operator backbone/very large networks, and is layered (Level-1/Level-2).
- **Why operators prefer IS-IS**: ① **runs directly on the second layer**, does not rely on IP, the protocol itself is stable, and IP protocol stack changes do not affect it; ② **TLV expansion is extremely flexible**, and later MPLS TE, IPv6, and SR were smoothly added by TLV; ③ **Level-1/Level-2** naturally fits the backbone/regional two-level architecture. The disadvantage is that **domestic corporate websites are rare**, and interviews are often used as "extra points" rather than required questions.
- **Multicast Routing (PIM)** does not belong to the unicast routing protocol classification, don’t forget to distinguish it.
- **Why should I emphasize it**: When asked in the interview "What are the routing protocols?", after answering RIP/OSPF/IS-IS/BGP/EIGRP, add "Multicast relies on PIM, which is a supplement to the **distribution method** and does not participate in unicast route optimization", which can immediately reflect the clear boundary of knowledge.

> 🎯 **One sentence to remember**: **Distance vector only knows the direction (anti-loop relies on horizontal splitting, slow convergence); link status is built by LSDB and runs SPF (calculates the tree by itself, naturally loop-free, fast convergence); path vector with AS_PATH relies on strategy (anti-loop relies on AS_PATH + IBGP horizontal splitting). RIP 16 hop is unreachable, and EIGRP relies on DUAL/FS and IS-IS to run the second layer. **

<a id="s11"></a>
### 2.3 Selection: Why "Who is better, EIGRP/OSPF/BGP" is a trap question

> 🎯 **One sentence answer (say this first)**: **No protocol is "better", only "which layer is more appropriate"** - IGP (OSPF/IS-IS) is responsible for **opening up the underlying reachability**, and BGP is responsible for **carrying business routing and cross-domain policies**. The selection depends on the four dimensions of size, manufacturer, whether a refined strategy is needed, and whether it spans AS**.
> 💡 **Intuition**: This is like asking "Which is better, trucks or airplanes" - **To transport goods to the next city, use trucks, but to cross the ocean, you must use airplanes**. The interviewer asks "who is better?" What he really wants to hear is **do you know their respective positions**?

- Not absolutely easy to use: **EIGRP** is simple and fast but private; **OSPF** is open and mainstream in enterprise networks/DCI Underlay/campus, but LSDB is large and SPF is frequent when the scale is large; **BGP** is slow to converge and configure heavy policies, but is irreplaceable across domains/multi-lines/very large scales; **IS-IS** is the backbone of operators; **Multicast** is a supplementary distribution method.
- **What does "LSDB is large and SPF is frequent when OSPF scale is large" specifically**: All routers in each area must **store a complete LSDB**. When the topology changes, SPF must be rerun in the entire area** (CPU/memory pressure). Therefore, OSPF must be divided into areas - areas are "circling the explosion radius calculated by SPF".
- **OSPF vs BGP (must memorize three points)**: ① Scale and bearing (LSDB full synchronization + SPF vs incremental update + TCP); ② **Policy capabilities** (BGP attributes Local_Pref/MED/Community/AS_PATH fine scheduling of traffic); ③ **Inter-domain/AS boundary** (OSPF is only within the domain, BGP does inter-AS loop prevention and business relationships).
- **Why BGP can do "policy" but OSPF can't**: OSPF's routing is based on **cost (Cost)**, which is "calculated" and automatic; BGP's routing is based on a long list of manually set attributes (Local_Pref, MED, AS_PATH, Community), so it can manually schedule traffic based on business relationships, delays, and line costs - this is the fundamental requirement of operators and multi-line access.
- **Why BGP "slow convergence" is still used**: Because BGP pursues **correct and stable policies**, rather than second-level convergence; if the jitter of business routes propagates too quickly, it will **cause the entire network to oscillate**. Therefore, the design is deliberately conservative (route suppression, MinRouteAdvertisementInterval).
- **Realistic division of labor**: **IGP opens up the underlying reachability (Loopback interworking), and BGP carries business routing/cross-domain** - the data center uses OSPF/IS-IS/eBGP for the underlay, BGP EVPN for the overlay/service entrance; the operator uses IS-IS + BGP/LDP.
- **Why should IGP only be responsible for Loopback intercommunication**: Make the IGP's LSDB/routing table **as small as possible** (only infrastructure network segments), **all business network segments are given to BGP** - in this way, the addition/revocation of routes by the business will not trigger IGP's SPF recalculation, and **convergence and stability are good**. This is the design idea of ​​"Underlay is stable, Overlay is flexible".
- **Why data centers use eBGP for underlay**: eBGP naturally** has one neighbor per link, AS_PATH is naturally anti-loop, and does not require full interconnection iBGP**. It has templated configuration and good fault isolation - this is the classic approach of the Facebook/Arista school.

> 🎯 **One sentence to remember**: **Don't compare "who is better", compare "who puts it on which layer" - IGP manages reachability (OSPF enterprise/campus, IS-IS operator backbone), BGP manages business and cross-domain (policy, millions of routes, AS boundaries); data center Underlay uses OSPF/IS-IS/eBGP, Overlay uses BGP EVPN. **

<a id="s12"></a>
### 2.4 Static routing, default routing, return routing

> 💡 **Intuition**: Static routing is **"the fixed route that you hand-write into the navigation"** - it will not change and will not take its own detours. The advantage is that it is completely controllable and has zero protocol overhead. The disadvantage is that it does not know if the path is broken. The default route is **"Wherever there is no place on the map, go in this direction"** (exit gateway). The return route is **"There must be a way back"** - many people only build the outbound route and think it is OK.
> 🎯 **Answer in one sentence (let’s talk about this first)**: Static routing relies on **manual writing, controllable priority, and will not automatically converge**; the default route `0.0.0.0 0.0.0.0` is the "back-up exit"; **there must be routes in both directions to be able to ping**, only outbound and no return is the most common mistake for novices; use **floating static routing** for backup (increase the priority value).

- **Configuration**: Huawei `ip route-static 目的 掩码 下一跳 [preference 值]`; Cisco `ip route 目的 掩码 下一跳 [管理距离]`; Default route `0.0.0.0 0.0.0.0`.
  ```bash
  # 华为 VRP：去往 192.168.2.0/24，下一跳交给 10.0.0.2
  ip route-static 192.168.2.0 255.255.255.0 10.0.0.2
  # 华为：默认路由（兜底出口），下一跳 10.0.0.1
  ip route-static 0.0.0.0 0.0.0.0 10.0.0.1
  # 华为：浮动静态路由作备份，preference 配大（默认 60），主路由失效才生效
  ip route-static 192.168.2.0 255.255.255.0 10.0.0.6 preference 80
  ```
- **How ​​to choose next hop vs outgoing interface**: Writing **next hop** will trigger **recursive search** (to ensure that the next hop itself is reachable). Writing **outgoing interface** on a broadcast network will **treat the peer as directly reachable**, which is prone to **ARP proxy/ARP storm** (especially on Ethernet with `/30` write interface). **The next hop is written first in Ethernet environment**, and the interface can be written out for point-to-point links (PPP).
- **There must be a return trip**: The prerequisite for A to be able to ping B is that both routes A→B and B→A exist; "Only the outbound route" is the most common mistake for novices.
- **How ​​to quickly determine whether it is a return problem**: When **pinging** the source, if the **destination can receive the packet but cannot come back**, the source will see **timed out (Request timed out)**; if **interrupted**, `tracert` will stop at the breakpoint. So "ping fails + tracert can go to the last hop" ≈ backhaul/peer end problem.
- **Floating static route**: Configure a high priority value (low priority) as backup, which will take effect when the main dynamic route fails.
- **Its principle**: The main route has a higher priority (such as OSPF 10), and the floating static configuration is 80; **When the main route is in the table, the floating one does not enter the routing table at all**, so it does not affect normal forwarding; when the main route disappears (the link is down or the neighbor is disconnected), the floating one emerges. **Note: Floating static routes will not "fail back" to the primary route unless the primary route is restored and re-preferred** - this is its inherent behavior, not a bug.
- **How ​​to interconnect three routers/layer 3 switches (high-frequency interview)**: Interface IPs are in the same network segment up → Static write bidirectional routing or OSPF announcement → Verify `display ip routing-table`/`tracert`/ping; **VLAN + VLANIF gateway** needs to be built for the series connection of layer 3 switches, the interconnection port is designated as a VLAN/layer 3 port, and there must be routes on both sides of the network segment of the intermediate device.
- **Standard skeleton to answer this question**: **① Interface layer** (IP/mask, protocol up, shutdown or not, whether it is in the same network segment) → **② Link layer** (whether VLAN is allowed, Trunk allow, whether the port is blocked by STP) → **③ Routing layer** (whether there are two-way routes, whether the longest match is correct) → **④ Verification** (`display ip routing-table` Check whether the route exists, `tracert` Check where the connection is, and ping large packets to rule out the MTU). If you talk in this order, the interviewer will think that you have clear ideas.
- **The most common step to miss in Layer 3 switches**: After setting up a VLAN but **forgetting to add the interconnection port into the VLAN**, or **forgetting to create a VLANIF and configure an IP** - the phenomenon is "the interface is up and pinging on the same network segment fails".
- **Troubleshooting**: Check `display ip routing-table 目的IP` hop by hop to check the longest match, whether the next hop is reachable (recursive routing), whether the outbound interface is up, and whether ARP has been learned; when pinging, check where `tracert` is broken.
- **`display ip routing-table 目的IP` This usage is critical**: it will **only display the optimal route** that matches the destination IP, and give the **matching process and next-hop recursive results** - much faster than looking at the entire table and then finding it yourself. It is the most commonly used trick for Huawei to troubleshoot.
- **"Whether the next hop is reachable (recursive routing)" is a hidden pit**: the static route writes the next hop 10.0.0.2, but the network segment 10.0.0.0/30 is broken**, and the static route still **remains in the table** (because many manufacturers do not check the next hop reachability). The result is that **the route is present, but all forwarding is lost**. Therefore, when checking static routes, you must wait until the next hop itself is reachable.

> 🎯 **Memory in one sentence**: **Huawei `ip route-static 目的 掩码 下一跳 [preference]`, Cisco `ip route 目的 掩码 下一跳 [AD]`; default route `0.0.0.0 0.0.0.0`; ping must be on both the outbound and return journeys; use floating static for backup (increase the priority); Ethernet writes the next hop and the write interface is prone to ARP storms. **

<a id="m3"></a>
## Module 3 OSPF ★★★

<a id="s13"></a>
### 3.1 Basic terminology (must be memorized at the beginning of the interview)

> **Answer in one sentence (say this first)**: OSPF is a link state protocol. Each router writes its own "who it is connected to and how expensive the link is" as an announcement (LSA) and floods it out. The entire network converges to the same map (LSDB), and then each uses itself as the root to run SPF to calculate the optimal path tree. It runs on IP protocol number 89 and communicates using multicast 224.0.0.5 / 224.0.0.6.

- **Link State Protocol**: Each router floods the LSA describing "who am I connected to and how much is the interface cost". After receiving it, it forms the same **LSDB** and runs **SPF** with itself as the root to calculate the optimal path tree.
- **Intuition**: Like "Everyone reports the road conditions around them to the whole city. Finally, everyone has a map of the city and plans the shortest route according to the map." Therefore, the convergence speed of OSPF depends on "how fast the map is updated" rather than "how many hops the neighbor's message is transmitted".
- **The difference between **and distance vector**: RIP is "I only tell you how many hops I have to go to get to a certain place". Information will be distorted and prone to loops after multiple hops; OSPF is "I give you the original map". The path calculated by each device is based on the same data, so it is loop-free and converges quickly.

- **IP protocol number 89**; multicast **224.0.0.5** (all OSPF routers), **224.0.0.6** (DR/BDR); headers are divided into 5 categories: Hello, DD(DBD), LSR, LSU, LSAck.
- **Memory**: 5 types of messages correspond to 5 actions - say hello (Hello), report menu (DD), order food (LSR), serve food (LSU), and confirm receipt (LSAck).
- **224.0.0.6 only has DR/BDR monitoring**, so there is no need for synchronization between DRothers. This is the meaning of DR.

- **Router-ID**: Unique identification, manual `router-id x.x.x.x` is preferred, otherwise the largest Loopback address will be automatically taken, and then the largest physical interface address will be taken; conflicts will cause neighbor/SPF exceptions.
- **Why is it important**: Router-ID is the "signature" of the LSA and is also the decisive condition for DR election and master-slave election. If the two devices have the same Router-ID, the neighbor will be stuck at ExStart, and the SPF may be calculated incorrectly.
- **Onsite pitfall**: The Router-ID automatically selected after the device is restarted may change (an interface with a larger address is added), causing LSAs to be re-flooded across the entire network. It is recommended to fix it manually during production.

- **Area 0 backbone area**; **ABR** (connecting backbone and non-backbone), **ASBR** (introducing external routes), **DR/BDR** (broadcast/NBMA selection, reducing the number of adjacencies, DR has 224.0.0.6 listening rights; the one with the higher priority takes precedence, all are equal. The one with the larger Router-ID wins, **non-preemption**), **DRother**.
- **Intuition**: Area is a "zonal map" - the map within an area is detailed, and only a summary is given across areas (Type 3). In this way, the devices in the area do not need to save the details of the entire network, and the scale can be expanded.
- **ABR (Area Border Router)**: One foot is in Area 0 and the other is in the non-backbone. It is responsible for "translating" area routes into Type 3 and transmitting them out. **All non-backbone areas must be connected to Area 0**, otherwise virtual-link must be used to make up a logical backbone connection.
- **ASBR (AS Boundary Router, Autonomous System Border Router)**: The device that redistributes external routes (static/other protocols) into OSPF.
- **DR/BDR (Designated/Backup Designated Router, designated/backup designated router)**: n devices in the broadcast network need n(n−1)/2 relationships to establish adjacency. After selecting the DR, only n−1 relationships are needed. **Priority defaults to 1, if set to 0, it will not be selected**; **Non-preemption** - DR hangs on top of BDR. Even if the original DR is restored, the role will not be regained. If you want to change the role, you can only change the priority and restart the process or wait for the DR to fail.

- **Cost**: `10^8 / 接口带宽` (the reference bandwidth can be adjusted `bandwidth-reference 10000`); the default is 1 for gigabit and above. Please note that high links are treated equally.
- **Intuition**: Cost is the "toll for taking this road", and the default reference bandwidth is 100 Mbps.
- **Onsite Pitfall**: The cost of 10 Gigabit port and 100 Gigabit port is both counted as 1, and SPF will randomly select a slow link. The solution is to uniformly adjust the reference bandwidth to more than 10 Gbps (`bandwidth-reference`) for the entire network, and the devices must be consistent across the entire network, otherwise each will count individually and the path will be unpredictable.

- **hello 10s / dead 40s** (broadcast, P2P), NBMA 30/120; **Neighbor ≠ Adjacency**: Hello interworking is a neighbor; LSDB synchronization to Full is an adjacency (DRother only stops at 2-Way).
- **This is a favorite distinction point asked in interviews**: Neighbors only require "seeing each other"; adjacency requires "the map is completely aligned".
- **Dead Rule**: The default dead time is 4 times that of hello. **Neighbors cannot get up if the two ends are inconsistent** (Hello contains these timers, and if the parameters do not match, the packet will be lost).

- **Network type**: Broadcast, P2P, NBMA, P2MP; Loopback notification /32; can be manually `ospf network-type p2p`.
- **The network type must be the same at both ends**, otherwise if you select DR on one side and not on the other, you will get stuck in Init or 2-Way.
- **Loopback port uses /32 host route advertisement by default** (regardless of whether you configure /24 or /32). If you need a mask other than `/32`, you must change the interface network type or mask advertisement method.

- **Message verification**: Authentication (plain text/MD5/HMAC-SHA, enabled under area or interface), BFD linkage, `silent-interface` (only send but not receive/do not receive or send).
- **Authentication** must be **completely consistent** at both ends and in the same area (or on the same interface), including authentication type, key, and encryption algorithm. Interface authentication takes precedence over zone authentication.
- **BFD linkage**: Reduces OSPF failure detection from dead 40s to millisecond level, and is used in scenarios sensitive to convergence time.
- **silent-interface**: Set an interface to "silent", the route of this network segment will still be advertised, but it will no longer establish neighbors with the devices on this network segment - it is often used for interfaces connected to terminals/servers to reduce useless adjacencies and security risks.

<a id="s14"></a>
### 3.2 Working process and configuration

**Four stages**: ① Hello neighbor establishment; ② Elect DR/BDR (broadcast network); ③ Flooding LSA and synchronizing LSDB (DD/LSR/LSU/LSAck); ④ SPF calculation → Generate route.

> **Answer in one sentence (say this first)**: First use Hello to see each other, then select DR/BDR on the broadcast network, then exchange DD digests, request missing LSAs, synchronize the LSDB, and finally run SPF to generate routing tables.

- **① Hello to establish neighbors**: Send Hello periodically to confirm "I see you and you see me" (the other party's Hello contains my Router-ID) → Enter 2-Way.
- **② Elect DR/BDR**: Only done on Broadcast/NBMA network segment. The election is completed within a 40s wait time, and is maintained by Hello thereafter.
- **③ Synchronize LSDB**: First select the master and slave, negotiate the DD sequence number (ExStart), and then send the DD digest (Exchange) to each other. For the missing LSA, use LSR → LSU → LSAck (Loading). After all alignment, enter Full.
- **④ SPF calculation**: If the LSDB changes, recalculate it, calculate the shortest path tree, and write it into the routing table. **This is a large consumer of CPU**, so the large network must be divided into regions and special regions must be used to suppress the small LSDB.

**Huawei VRP configuration (the interface declaration method is the most commonly used)**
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

**Configuration Interpretation**:
- `router-id` It is recommended to write it in manually and not let it be selected automatically.
- `network` Use wildcard mask: `0` means "this bit must match", `1` means "this bit is optional". So `0.0.0.255` = matches the first 24 digits.
- `network` means "pull the matched interface into this area", **not declare the network segment** - this is the most common misunderstanding among novices. After the interface is pulled in, OSPF will generate routes based on the actual IP and mask of the interface.
- The two writing methods (`network` / `ospf enable` under the interface) have the same effect. Under the interface, it is more accurate and is not afraid of mismatching. It is more recommended for production.

**Verify command**
| Purpose | Huawei | Cisco |
|---|---|---|
| Neighbors/Status | `display ospf peer brief` / `display ospf peer verbose` | `show ip ospf neighbor` |
| Interface parameters (Cost/DR/MTU/Timer) | `display ospf interface` | `show ip ospf interface` |
| LSDB | `display ospf lsdb` / `display ospf lsdb router 1.1.1.1` | `show ip ospf database` |
| Routing | `display ospf routing`, `display ip routing-table protocol ospf` | `show ip route ospf` |
| Error Statistics | `display ospf error` | `show ip ospf statistics` |
| Configuration Summary | `display ospf brief` | `show ip ospf` |

> **The first step in troubleshooting is always `display ospf peer brief`**: first check whether the neighbor is there and what state the problem is stuck in, and then decide where to check.

**Mask writing method**: OSPF uses **anti-mask** (`network 10.0.0.0 0.0.0.255`, `0.0.0.0` exact match); **BGP uses normal mask and requires accurate routes to exist in the routing table**.
- **Why it's different**: OSPF's `network` is matching the "local interface address", and the anti-mask is convenient for writing the range; BGP's `network` is really announcing "this prefix", and it must be exactly the same as the **prefix + mask length** of the route in the routing table before it can be sent out.
- **BGP on-site pitfall**: The routing table is `10.1.1.0/24` but if you write `network 10.1.1.0 255.255.255.128`, BGP will not send a single message - because there is no exact match.

<a id="s15"></a>
### 3.3 Neighbor state machine (7 states + message correspondence)

| # | Status | What happened | Message |
|---|---|---|---|
| 0 | Down | Initial, no Hello received | — |
| 1 | Init | Hello received, but there is no Router-ID of its own (one-way discovery) | Hello (receive) |
| 2 | 2-Way | Hello is visible in both directions; **Broadcast network elects DR/BDR**; DRother stays in this state | Hello |
| 3 | ExStart | **Select master and slave** (the one with the larger Router-ID is Master), negotiate the DD sequence number | Empty DD message |
| 4 | Exchange | Send **DD (summary)** to each other, compare what is missing from LSDB | DD |
| 5 | Loading | Request/update/acknowledge for missing LSA | LSR → LSU → LSAck |
| 6 | Full | LSDB fully synchronized, adjacency established | — |
| — | Attempt (NBMA proprietary) | Manually configure the neighbor but actively send Hello when no Hello is received and try to establish | Hello |

**Memory**: **"Down (Init) Two (2-Way) (ExStart) Exchange (Exchange) Loading (Full)"**.

**Why there is a master-slave (ExStart)**: DD messages rely on sequence numbers for reliable transmission. If both parties determine the sequence numbers at the same time, it will cause chaos, so first determine who is the Master based on the Router-ID - **Master determines the sequence number, and Slave follows suit**. Master-slave only affects the DD exchange process and does not affect who is ultimately the DR.

**Which state is stuck = What is the most likely problem (quick check)**:
- **Card Down** → Not even Hello received: the interface is not up, not declared to OSPF, the IP/network segment is incorrect, silent-interface, ACL blocks protocol 89 or multicast.
- **Card Init** → Single pass or parameter mismatch: inconsistent authentication, inconsistent Area ID, inconsistent area type (stub flag), inconsistent Hello/Dead/network type.
- **Card 2-Way** → **Not necessarily a malfunction** (this is where the DRother should stop). If the entire network is stuck in 2-Way, it means that the DR election failed: all priorities are 0, multicast is unavailable, and the network type is inconsistent.
- **Card ExStart** → **The number one suspect is MTU inconsistency** (DD packets are not fragmented, and the end that exceeds the small MTU is directly lost), followed by Router-ID conflict.
- **Exchange card** → Same as MTU problem, or link packet loss causes DD to retransmit repeatedly.
- **Card Loading** → LSA cannot be transmitted completely: poor link quality, ACL blocking LSU, LSDB abnormality.
- **Full but no route** → The neighbor is good, the problem is at the routing layer: area type/filtering policy/ABR or virtual link/Cost routing.

> **Interview Technique**: If the neighbor cannot get up, first `display ospf peer brief` locate the status, and then infer the reason according to the status - **Card ExStart to check MTU first, and Card Init to check authentication and regional parameters**, these two can cover 80% of on-site problems. See 3.6 for detailed matrix.

<a id="s16"></a>
### 3.4 Full list of LSA types (high frequency)

| Type | Name | Producer | Flood Scope | Content/Function |
|---|---|---|---|---|
| 1 | Router LSA | Each Router | This Area | Interface/Link (Stub/Transit/P2P/virtual), Cost, Neighbor Router-ID |
| 2 | Network LSA | **DR** | Local Area | Broadcast/NBMA Segment Mask + List of Connected Routers |
| 3 | Network-Summary LSA | **ABR** | Other areas | Inter-area routing (advertising routes in this area to other areas) |
| 4 | ASBR-Summary LSA | **ABR** | Except for the area where ASBR is located | The location of ASBR (Router-ID) and the cost to ASBR for external route calculation |
| 5 | AS-External LSA | **ASBR** | Entire AS (except special areas) | External imported route, Metric, Type1/2, Forwarding Address, Route Tag |
| 7 | NSSA-External LSA | NSSA internal ASBR | **NSSA only** | NSSA internal and external routing, P-bit controls whether to convert from ABR to Category 5 |
| (6) | Group Membership LSA | — | — | MOSPF multicast extension, basically not used |
| 8/9/10/11 | Opaque LSA | — | — | Vendor extensions (TE, GR, router info, etc.) |

**Human version: Who sent each type of LSA / Who sent it / What to pretend **
- **Type 1 (Router LSA)** - "**My own connection list**". **Who sent it**: Each router sends it to itself. **To Whom**: Floods only within **this area**, not ABR. **What to install**: All OSPF-enabled interfaces on my device, link type (Stub/Transit/P2P/virtual), cost of each link, and neighbor’s Router-ID. **Intuition**: It is "a one-page self-introduction of each device in the area", and the complete map of the area is spelled out from it.
- **Type 2 (Network LSA)** - "**Who is on this broadcast network segment**". **Who sent it**: Only **DR**. **To whom**: Within this area. **What to install**: The **mask** of the broadcast/NBMA network segment + the Router-ID list of all routers hanging on it. **Intuition**: Type 1 describes "I am connected to a certain network segment", Type 2 describes "what does this network segment look like and who is there", and only the combination of the two can calculate the network segment routing.
- **Type 3 (Network-Summary LSA)** - "**Routing summary** for other areas". **Who posted it**: **ABR**. **To whom**: Other areas (do not enter this area). **What to install**: Inter-domain routing prefix + ABR to the cost of this network segment. **Intuition**: The original map is not transmitted across regions, only "How much does it cost to go to a certain network segment from here", so that the LSDB in the region can be slimmed down. **Default routes are also delivered using Type 3 in special areas**.
- **Type 4 (ASBR-Summary LSA)** - "**Where is ASBR**". **Who posted it**: **ABR**. **To whom**: Other areas except the area where ASBR is located. **What to install**: Router-ID (location) of ASBR + Cost to ASBR. **Intuition**: Type 5 only says "how to route externally", but does not say "from which device to go out". Type 4 just makes up for this "exit coordinates".
- **Type 5 (AS-External LSA)** - "**Routing to the external world**". **Who posted it**: **ASBR**. **To whom**: The entire AS (special areas such as Stub / Totally Stub / NSSA are not accepted). **What to install**: Externally introduced prefixes, Metrics, **Type 1 / Type 2** (E1/E2), **Forwarding Address**, **Route Tag**. **Intuition**: This is a "route imported from other protocols". The entire network must know it, so the flooding range is the largest.
- **Type 7 (NSSA-External LSA)** - "**External route in **Stub area**". **Who issued it**: **ASBR** within the NSSA region. **To whom**: **Within this NSSA area only**. **What to install**: External route introduced in NSSA; **P-bit** determines whether ABR converts it to Type 5 and transmits it out. **Intuition**: Stub originally did not allow the introduction of external routes. NSSA wanted to "have a small LSDB and introduce external routes", so they invented Type 7, an "external route that is only valid within the area". When leaving the area, it was changed from ABR to Type 5.
- **Type 6** is a MOSPF multicast extension, **Type 8/9/10/11 is an Opaque LSA** (manufacturer extension, TE/GR/router-info, etc.). In the interview, you can tell that "it is for extension and basically does not need to be manually configured."

**Key Conditions of Use**
- **Type 2 usage conditions**: Only **Broadcast/NBMA** links with DR are sent; **P2P/P2MP links and Loopback are not sent Type 2** (described by Type 1).
- **Why**: Without DR, there is no "person speaking on behalf of this network segment". It is enough to directly write the network segment information into Type 1 of the devices at both ends.
- **When is Type 4 needed**: When Type 5 exists and the ASBR is in another area; if it is a router in the area where the ASBR is located (or the ABR itself), use the ASBR bit of Type 1.
- **Intuition**: Devices in this area can see "This is an ASBR" from Type 1 and do not need additional directions; across regions, Type 4 must be used to tell others "Please come here to ASBR."
- **The difference between **E1 and E2** (Type 5/7 internal): **E2 (default)** only looks at the external Metric, **does not superimpose** the internal Cost to ASBR; **E1** adds the external Metric **to** the internal Cost of ASBR. **E1 takes precedence over E2 for the same prefix**. In multi-exit scenarios, E1 can better reflect the true distance.

<a id="s17"></a>
### 3.5 Special Area: From Stub to Totally NSSA

| Area | Deny LSA | Allow external import | Default route | Configuration points |
|---|---|---|---|---|
| Normal | — | Allowed (Type5) | — | — |
| Stub | 4, 5 | No | ABR automatically delivers Type3 Default `0.0.0.0/0` | All devices in the area are configured with `stub` |
| Totally Stub | 4, 5, **3 (except default)** | No | Same as above | Only ABR with `stub no-summary` |
| NSSA | 4, 5 (**Type7** allowed) | Yes, Type7 in the area | Requires ABR with `nssa default-route-advertise` | All devices with `nssa` |
| Totally NSSA | 4, 5, 3 (except default) | Yes (Type7) | Same as above | ABR with `nssa no-summary` |

**Intuition**: The special area is to "reduce the burden on the edge area" - where the equipment performance is poor and there are few routes, there is no need to store the entire network details.
- **Stub** = "I don't need to know the outside world, just go to ABR by default" → Reject Type 4/5.
- **Totally Stub** = "I don't even need the details of other areas" → Reject Type 3 again, **leave only one default**. LSDB is minimal.
- **NSSA** = "I want to introduce external routes myself, but I don't want to be polluted by external routes on the entire network" → Use Type 7 instead of Type 5 in the area.
- **Totally NSSA** = NSSA + Type 3 (except default), LSDB is also very small.

**Memory Tips**: **"Stub rejects 4 and 5; Totally rejects 3 again (leaving the default); NSSA replaces 7; Totally NSSA rejects all and leaves the default."**

- **Type7 → Type5 conversion**: Only Type7 with **P-bit set to 1** is converted by ABR; the conversion is completed by the **Translator** role (default ABR with a larger Router-ID, or configured `translator-always`); FA is retained after conversion; loop prevention relies on DN-bit and the route tag of Type7→Type5.
- **Why P-bit is needed**: The ASBR in NSSA can select "I only want this external route to be used within the area", set the P-bit to 0, and the ABR will not forward it externally.
- **Why keep FA (Forwarding Address)**: Tell others "Go to this external network segment and directly send the packet to FA, which is closer to this address" to avoid detours; only by retaining FA during conversion can the optimal path not be destroyed.
- **Purpose**: Reduce the pressure on LSDB and SPF, shield external route jitter, and save edge device resources; **NSSA solves the problem of "Stub cannot introduce external routes"**.
- **Common Misunderstanding**: NSSA does not filter Type3; only Totally NSSA filters Type3 (except the default).
- **Supporting pit**: **All devices in the area must be equipped with the same area type** (`stub` / `nssa`), because Hello contains the stub flag (Stub area is E-bit, NSSA is N/P-bit), **one end is configured and the other is not configured, and the neighbor is directly stuck in Init**.
- **Differences in default routing**: Stub / Totally Stub are **automatically delivered** by ABR by default; **NSSA requires ABR to configure additional `nssa default-route-advertise`** before it is delivered - this is the most easily missed step in NSSA.

<a id="s18"></a>
### 3.6 Neighbors can’t get up and check the matrix (memorizing this table by status is enough)

| Stuck | Possible reasons | Key checks |
|---|---|---|
| **Down** | Interface down/protocol down, IPs on both ends are in different network segments, unannounced/disabled area, silent-interface, ACL/firewall blocking IP 89, multicast 224.0.0.5 blocked, Router-ID conflict | `display ospf interface`, `display ip interface brief`, `display acl`, `display ospf error` |
| **Init** | **Single pass** (cannot be received at one end), authentication failure/inconsistency, inconsistent Area ID, inconsistent area type/stub flag, inconsistent Hello/Dead/network type (Hello is discarded), extreme MTU abnormality | `display ospf peer verbose`, packet capture and comparison of Hello parameters, check configuration item by item |
| **2-Way** | Normal (between DRothers); all cards 2-Way → **DR election failed**: priority all 0, multicast 224.0.0.5/6 unreachable, network types at both ends are inconsistent, frame relay | `display ospf interface` Check DR/BDR, capture packets, check network type |
| **ExStart** | **MTU inconsistency** (DD is not fragmented and is lost), Router-ID conflict, receiving the same Hello repeatedly (link problem) | `display interface` Ignore verification for MTU, `display ospf error`, change MTU/enable |
| **Exchange** | Same as above (MTU/link quality/large packet loss), DD retransmission is serious | Capture packets to see DD, ping large packets |
| **Loading** | LSA transmission cannot be completed: link packet loss, MTU, ACL, LSDB exception | `display ospf lsdb`, packet capture, log |
| **Full but no route** | Area type/filtering (distribute-list/route-policy), ABR/virtual link, Cost/route preference, silent | `display ospf routing`, `display ip routing-table protocol ospf`, `display ospf lsdb` |

**General action**: `display ospf peer verbose` + `display ospf interface` + `display ospf error` + `display logbuffer` + Capture packet; **First locate which state the card is in, and then compare the parameters for that state**.

**Troubleshooting ideas (the interview is told in this order, which seems to be methodological)**:
1. **Check the neighbor status first** (`display ospf peer brief`) - distinguish between "not connected" or "connected but no route".
2. **Down/Init checks the three-piece set**: whether the interface is up, whether it is declared to be in OSPF, and whether the parameters on both sides are consistent (Area ID, authentication, Hello/Dead, network type, area type).
3. **ExStart/Exchange directly suspects MTU**: MTU inconsistency at both ends is the most classic pitfall, because DD packets are **not fragmented**, large packets are silently discarded at the small MTU end, and the status always stops at ExStart. For emergencies, you can temporarily change the MTU, or enable Ignore MTU verification on the interface.
4. Check the DR election only after **2-Way all cards** (priorities are all 0/multicast is unavailable/network types are inconsistent). It is normal for a single device to stop in 2-Way.
5. **Full but no routing** means that there is no problem with the control plane neighbor. You need to check at the routing layer: whether the filtering policy, area type, ABR are correct, and whether the Cost is "flattened" by high links (refer to the fact that the bandwidth has not been adjusted).

> **Extra points for details**: Say "I will first confirm whether the interface MTU is consistent, because OSPF's DD packets are not fragmented, which is the number one reason why ExStart is stuck" - the interviewer will think that you have really stepped on a trap.

<a id="s19"></a>
### 3.7 Experiment/Project Talk (OSPF Multi-Area)

- **Material**: EVE-NG 5 Cisco routers; Area 0 + non-backbone area + NSSA; ABR; **virtual-link** traverses non-backbone area 0; ASBR imports external routes (`redistribute`); uses `distribute-list`/`route-map`/ACL to control route publishing and filtering; observe Type 1/2/3/4/5/7 LSA.
- **How ​​to talk about the interview**: First describe the topology in one sentence ("5 Ciscos, Area 0 backbone + an ordinary non-backbone area + an NSSA, using a virtual link in the middle to connect the disconnected Area 0"), and then talk about which device each type of LSA appears on `show ip ospf database`.
- **Highlights and details**: Both ends of the virtual link must be in the same traversal area and be ABR; virtual link cost = internal cost of the traversal area; convert Category 7 to Category 5 in NSSA; filtering must clarify the **direction (in/out) and which device** it falls on; troubleshooting includes "changing the MTU of neighbor card ExStart" and "reversing the filtering direction" and other real pitfalls.
- **Virtual link key points**: Virtual-link is **logically pulled over Area 0**, and both ends must be ABRs of the **same traversing area**; it itself belongs to Area 0, and Cost takes the actual path cost in the traversing area. **Virtual links can only be used for temporary repair, and the production design should ensure that non-backbone areas are directly connected to Area 0**.
- **Filtering direction**: in/out is relative to **this device** - `distribute-list in` filters "what I receive", `out` filters "what I send". Writing the opposite direction will result in "it is obviously configured but it does not take effect" or "the route that should not be deleted is deleted", which is the most common failure point in the experiment.
- **Reflection**: The simulator understands the principles, but lacks experience in troubleshooting production of real machines/large networks → Use the words "Honesty + Migration Ability" in Module 12 to make up for it.
- **Safe statement**: "I did it on EVE-NG. The principles and troubleshooting methods are the same as those on real machines. I have not been exposed to a large network in the production environment, but the troubleshooting ideas (first determine the status, then compare parameters, and finally capture packets) are universal, and you will get started quickly."

<a id="m4"></a>
## Module 4 BGP ★★★

<a id="s20"></a>
### 4.1 Basic concepts

> **Answer in one sentence (let’s talk about this first)**: BGP is a **path vector + policy routing protocol**, which works between ASs, relies on TCP 179 to establish sessions, and only sends incremental updates; its core is not "calculating the shortest path", but "deciding which path to take and who to send it to according to the policy." EBGP is between different ASs, and IBGP is within the same AS.

- **AS (Autonomous System)**: Networks in the same administrative domain and unified routing policy; AS number 2 bytes (1–65535, private 64512–65534) or 4 bytes (RFC 6793, private 4200000000–4294967294).
- **Intuition**: AS is "a circle that has the final say" - the network of the same company/operator/institution uses IGP (OSPF/IS-IS) internally and BGP externally to exchange routes.
- **Private AS**: 64512–65534 is commonly used in intranet experiments; the private AS number will be stripped off when interconnecting with the public network.
- **EBGP / IBGP**: different AS / same AS. **BGP is a path vector protocol and a policy routing protocol**. It uses **TCP 179** to establish a session and only transmits incremental updates.
- **Why use TCP**: BGP transmits the entire network route, which is of great importance in large quantities. TCP is directly used to ensure reliability and orderliness.
- **Why "path vector"**: RIP only transmits distance (number of hops), while BGP transmits **the entire AS path + a bunch of attributes**, so it is called path vector - it does not do topology calculations, it only does "compare candidate paths and select one according to policy".
- **Why "Policy Routing"**: Most of BGP's routing rules are based on **human-controllable attributes** (Local_Pref, MED, AS_PATH, Community). The essence is to give operation and maintenance a starting point to "go where you want the traffic to go."
- **Four types of messages**: **Open** (version, My AS, Hold Time, BGP Identifier/Router-ID, capability negotiation MP-BGP/Route-Refresh), **Keepalive** (Hold/3, default 60s, Hold 180s), **Update** (Withdrawn Routes + NLRI + Path Attributes), **Notification** (disconnect after error notification); extension: **Route-Refresh**.
- **Intuition**: Open = handshake to discuss conditions; Keepalive = regular "I'm still here"; Update = business (revoking route + new route + path attribute); Notification = if something goes wrong, just disconnect.
- **Hold Time defaults to 180s, Keepalive 60s**, and the **smaller value at both ends** is used during negotiation. If no BGP messages are received during the Hold period, the session will be terminated.
- **Route-Refresh** capability allows neighbors to request "resend your current route to me", and there is no need to hard clear the session after changing the policy (hard clearing `reset` will cause the route to be temporarily disconnected).
- **Six-state machine**: Idle → Connect → Active → OpenSent → OpenConfirm → Established.
- **Stuck in Active**: TCP 179 unreachable (route unreachable/ACL/firewall/not listening); **Stuck OpenSent/OpenConfirm**: AS number mismatch, Router-ID conflict, authentication/BFD problem; **Flash after Established**: routing policy/MTU/session timeout/hardware.
- **Intuition**: Idle = Not started yet; Connect = TCP is being built; Active = TCP cannot be built, retrying repeatedly (**this is the most common stuck point**); OpenSent = TCP is passed, Open is sent; OpenConfirm = Open verification is passed, etc. Keepalive; Established = normal.
- **Quick judgment**: **Card Active = network layer problem (unreachable/blocked); Card OpenSent = configuration problem (AS number/Router-ID/authentication)**.
- **FIB/Adj-RIB**: The BGP table contains `*` (valid selection), `>` (optimal); after selection, it is put into the IP routing table/forwarding table.
- **A route in the BGP table has multiple sources** (the same prefix is ​​received from different neighbors), `display bgp routing-table` will list all candidates, `*` means valid (the next hop is reachable and not rejected by the policy), `>` means the current optimal one. Only the one `>` will enter the IP routing table and FIB (forwarding table).

<a id="s21"></a>
### 4.2 Simplest configuration template

**Huawei VRP (EBGP + announced network segment)**
```
bgp 65001
 router-id 1.1.1.1
 peer 10.0.0.2 as-number 65002
 network 10.1.1.0 255.255.255.0      # 必须有精确匹配的本地路由
```
**IBGP (neighbor building using Loopback)**
```
bgp 65001
 peer 2.2.2.2 as-number 65001
 peer 2.2.2.2 connect-interface LoopBack0
 peer 10.0.0.2 next-hop-self           # 向 IBGP/EBGP 邻居发布时把下一跳改为自己
```
**Indirect EBGP**: `peer x ebgp-max-hop 2` (Huawei; Cisco `neighbor x ebgp-multihop 2`).
**Route Reflector**: `peer x reflect-client` (on RR); `reflector cluster-id x.x.x.x`.
**Cisco**: `router bgp 65001` → `bgp router-id 1.1.1.1` → `neighbor 10.0.0.2 remote-as 65002` → `network 10.1.1.0 mask 255.255.255.0`.

**Configuration Interpretation**:
- `peer ... as-number` Determine whether this neighbor is EBGP or IBGP - **If the AS numbers at both ends are different, it is EBGP, and if they are the same, it is IBGP**. AS number mismatch is the most typical "card OpenSent".
- `network` announces the exact route that already exists in the routing table (the prefix + mask length is exactly the same). OSPF can rely on IGP to automatically generate routes, but BGP cannot - there is no local route, and BGP does not send any.
- `connect-interface LoopBack0` = Use the loopback address as the TCP source address to establish a neighbor. **Benefits**: If the physical link is broken, as long as there are other paths to Loopback, the session will not be broken (cooperate with IGP to ensure Loopback interoperability). This is standard practice for **IBGP + Loopback**.
- `next-hop-self` = Change the next hop to yourself when sending routes. **IBGP does not change the next hop by default**. If the peer's IGP cannot reach the original next hop, the route will be "invalid" (it is in the table but not in the routing table), so this is almost always required in IBGP or to ensure that the IGP is reachable across the entire network.
- `ebgp-max-hop 2` = Allow TTL between EBGP neighbors to exceed 1 (indirect connection). **Default EBGP TTL=1**, direct connection can be established; cross-device (non-direct EBGP) must be enabled.
- `reflect-client` is installed on the **route reflector** and marks the neighbor as a client; `cluster-id` is used to prevent loops between multiple RR clusters.

**Verification command**: `display bgp peer [verbose]` (status, AS, Up time, number of prefixes, number of packets sent and received), `display bgp routing-table`, `display bgp routing-table 8.8.8.0`, `display bgp routing-table peer x received-routes` (requires `peer x enable`)/`advertised-routes`, `display bgp routing-table flap-info`; Cisco `show bgp summary`, `show ip bgp 8.8.8.0`, `show ip bgp neighbor x received-routes`.
- **`display bgp peer`** is the first stop for troubleshooting: check whether the State is Established, how long the Up time lasts (a short time indicates oscillation), and whether the number of sending and receiving prefixes is reasonable.
- **`received-routes` / `advertised-routes`** is a powerful tool to verify whether the filtering policy is effective - "What exactly did I receive" and "What did I send out" are much more reliable than looking at the configuration.
- **`flap-info`** Look at the route flapping history and locate the problem of "the route is not available for a while".

<a id="s22"></a>
### 4.3 EBGP / IBGP difference and anti-ring three-piece set

| Dimensions | EBGP | IBGP |
|---|---|---|
| Default TTL | 1 | 255 |
| AS_PATH | **Append this AS** when sending (discard this AS when receiving) | Do not append |
| Next hop | Default to change self interface | Default ** unchanged ** (needs next-hop-self or IGP reachable) |
| Local_Pref | Not added (propagable) | Default 100 |
| Anti-ring | AS_PATH contains this AS and will be lost | **IBGP split horizon** (what you learn from IBGP is only given to EBGP, not other IBGP) |

- **IBGP full interconnection problem**: n stations require n(n−1)/2 sessions → **Route Reflector RR** or **Confederation**.
- **Intuition**: Split horizon requires that "routes learned from IBGP cannot be passed to other IBGPs." Therefore, in order for all ASs to obtain routes, they can only establish neighbors in pairs. 5 units require 10 items, 10 units require 45 items, and 100 units require 4950 items - **The number of sessions and the amount of configurations explode at a square level**, which is overwhelming for operation and maintenance. RR is to "designate a few stations as transfer stations" and turn the square level into linear.
- **RR two anti-loop attributes**: **Originator-ID** (Router-ID of the original originator, receiving a drop containing its own Originator-ID) + **Cluster-ID / Cluster-List** (preventing loops between multiple RR clusters); client (Client) and non-client (Non-Client) rules: Client routes are reflected to all (Client+Non-Client); Non-Client routes are only reflected to Client.
- **Intuition**: RR has relaxed the horizontal split, so you must supplement the defense ring in the attributes. **Originator-ID records "who originally sent this route"** (to prevent reflection back to the originator), **Cluster-List records "which RRs passed through"** (to prevent switching back and forth between multiple RRs).
- **Reflection rule formula**: **Everyone has a share of client routes, non-client routes are only given to clients**; routes originated by RR are handled as clients.
- **Why is it divided into Client / Non-Client**: This design is to make the burden of RR controllable. The client is a device that "uses reflection as the default behavior", and non-clients are still fully interconnected.
- **Alliance**: The large AS is split into multiple sub-ASs (EBGP style between member ASs, and IBGP internally); what is seen externally is confed-ID; AS_CONFED_SEQUENCE/SET in AS_PATH is only visible within the alliance.
- **The trade-off between RR and RR**: RR has simple configuration and good scalability, and is mainstream; the alliance requires major changes (each device needs to change the configuration related to the AS number), and the sub-AS needs to be hidden from the outside. It is suitable for scenarios where "the original AS structure must be retained and fragmented".
- **Why IBGP default next hop remains unchanged**: To avoid destroying the EBGP boundary next hop; but if the next hop is unreachable by the peer IGP, the route will be invalid, so **next-hop-self** or run IGP to let Loopback interoperate (common: **IGP + loopback to build IBGP**).
- **Speaking human language**: When EBGP transmits the route to the neighbor, it changes the next hop to "my interface address" (because the peer AS does not know my internal route); when IBGP transmits the route, it retains the original next hop (such as "the border router that was originally learned from AS 200"), so that the path is the shortest and will not go far. The price is - **All devices within this AS must be able to reach the next hop via IGP**, otherwise this BGP route will be invalid.
- **So the standard approach is**: run IGP (OSPF/IS-IS) within the AS to ensure full Loopback interoperability, use IBGP to establish neighbors with Loopback, and configure `next-hop-self` when necessary.

<a id="s23"></a>
### 4.4 Principles of route selection (must memorize the order)

**Huawei Manual Sequence (Follow this after taking the exam)**:
1. The larger **Preferred-Value** (private, locally valid) is superior (Cisco corresponds to **Weight**);
2. The larger **Local_Preference** is better;
3. **Local origin** takes priority (network/aggregate/import-route);
4. The shorter **AS_PATH** is the better;
5. **Origin**: IGP (i) < EGP (e) < Incomplete (?);
6. The smaller **MED** is better (only routes from the **same adjacent AS** are compared, and can be forced to `always-compare-med`);
7. **EBGP routing is better than IBGP**;
8. The one with the smallest **IGP overhead (Cost) to the next hop is preferred;
9. All the same as above → **Load Balancing** (provided that maximum load-balancing is turned on and the attributes are consistent).

(Cisco details: Then compare the oldest route, smaller Router-ID, smaller peer address, shorter Cluster-List, etc.)

**Why are they arranged like this (intuition)**: The order is designed according to "**controllability from strong to weak, and scope of effect from local machine to the whole network**".
- **Articles 1 and 2 are "I make the decision on my site"**: PrefVal is only valid on this machine and is the most flexible; Local_Pref is valid in the entire AS and affects the outbound direction of the entire AS. So they are ranked first - if operation and maintenance wants to specify the exit, use these two first.
- **Article 3 "Local origination priority"**: Of course I trust my own route the most.
- **Items 4 and 5 are "Is the path itself good?"**: AS_PATH is short = there are fewer ASs passed through; Origin reflects the credibility of the source (IGP originated > EGP originated > redistributed). This is BGP's only comparison like "distance".
- **Article 6 MED is "Advice to Neighbors"**: Only routes sent from the same neighboring AS can compare with MED, because the semantics of MED is "please take this entrance when entering my AS" - cross-AS comparison is meaningless, so the default is not to compare.
- **Items 7 and 8 are "Realistic Reachability"**: EBGP is better than IBGP (from the outside is usually more direct); the one with the smaller IGP cost is better (it is closer to the next hop).
- **Article 9 is "If you can't tell the difference, just leave"**: This is the source of load sharing.

**Memory Tips**: **"PrefVal, Local_Pref, Local Origin, AS_PATH, Origin, MED, EBGP are better than IBGP, IGP Cost, Load Sharing"** - Memorize this string of numbers, and the examiner will be able to figure it out when he asks "What is the number?"

**Equal-cost routing question (Beijing H3C)**: AS100 receives 8.8.8.0/24 from both AS200 and AS300 → **Equal-cost will not be formed by default** (finally go to IGP cost/Router-ID and other rules to choose one); **To form equivalence**:
- The front attributes are consistent: Local_Pref is manually set to the same, AS_PATH length is 1, Origin is consistent, and MED is not compared across ASs by default (no processing required);
- Adjust IGP Cost to be consistent, or configure to ignore IGP cost comparison;
- Enable multipath: Huawei `maximum load-balancing ebgp` (or `maximum load-balancing`), Cisco `maximum-paths` + **`bgp bestpath as-path multipath-relax`** (allow EBGP multipath with different AS_PATH);
- Confirm that all routes are received (no import filtering).

> **Why is equivalence not formed by default**: The two routes come from different ASs and have different AS_PATHs (or MED does not participate in the comparison). The comparison will go all the way to the 8th IGP Cost or the last Router-ID, and one must be selected. **To be equivalent, you must "align" or "ignore" all the previous attributes** - this is the logic of the above four steps.

<a id="s24"></a>
### 4.5 Panorama of route filtering tools

| Tools | Match Objects | Typical Usage |
|---|---|---|
| **ACL** | IP prefix (standard/extended) | Simple prefix filtering, combined with other policies |
| **ip-prefix / prefix-list** | Prefix + mask length + `greater-equal/less-equal` (range) | Precise filtering, default "reject if not matched" |
| **route-policy / route-map** | ip-prefix/ACL/AS_PATH/Community/interface, etc. + **set attribute** | Filter + change Local_Pref/MED/Community/next hop/AS_PATH |
| **AS_Path filter** | AS_PATH sequence (regular) | Prevent receiving routes from certain ASs, based on AS marking |
| **Community filter** | COMMUNITY attribute | Filter by tag/unify policy (no-export, no-advertise, internet, private 65001:100) |
| **distribute-list/filter-policy** | Address prefix (distribution list) | OSPF/BGP publish/receive filtering |

**How ​​to choose (may be asked during the interview)**:
- **Only want to allow/reject a few prefixes** → `ip-prefix`, the most direct and best verification.
- **It is necessary to both filter and change attributes** (for example, increase Local_Pref while releasing) → `route-policy / route-map`, because it has `set` action.
- **Control by AS dimension** ("Don't use routes from AS 300") → AS_Path filter, one regular expression can be used, which is more efficient than listing dozens of prefixes.
- **Cross-AS unified policy** (upstream/downstream agreed tags) → Community filter, tags follow routes, and policies can be applied uniformly on other devices.
- **Note the implicit rejection of `ip-prefix`**: There is an invisible "deny all" at the end, so just writing the permit entry is equivalent to "whitelisting".

- **BGP filtering direction**: `peer x ip-prefix PPP import` (inbound, only receives specified routes) / `export` (outbound, only sends specified routes); `peer x route-policy RP import`; `peer x as-path-filter AP import`; `peer x community-filter CF export`.
- **import/export is relative to the local machine**: `import` = Filter when I **receive** from this neighbor; `export` = Filter when I **send** to this neighbor.
- **Consequences of mismatching direction**: I want to control "what I send to my neighbor" but configure it as import. As a result, the received route is filtered out, and the route that the neighbor should have is still available - this is very common in the field.
- **Typical question (only permit 10 out of 100)**: Write `ip-prefix ONLY10` (10 permits + implicit rejection at the end), and use neighbor **inbound** `ip-prefix ONLY10 import`; or use `route-policy PASS permit node 10 if-match ip-prefix ONLY10` + neighbor `route-policy PASS import`; use route-policy when attributes/labeling need to be modified. Verification: `display bgp routing-table peer x received-routes` Only saw these 10 items.
- **Why do you need to configure "inbound" when releasing 10 routes?**: The topic is "I only want these 10 routes". Filtering at the entrance saves resources - unwanted routes are not accepted directly, do not occupy table entries, and do not participate in route selection.
- **Verification Points**: Don’t just look at the configuration, be sure to use `received-routes` / `advertised-routes` to confirm the actual effect; `received-routes` also needs `peer x enable`.

<a id="s25"></a>
### 4.6 Traffic scheduling: Local_Pref / MED / AS_PATH / Community / PBR

- **Local_Pref**: **propagated within the AS, with larger values ​​given priority**; set the **inbound** route on the border router → determine which company all devices in the AS go out of the AS → often used for "active operator A, standby B".
- **Intuition**: This is the "unified opinion of the entire company" - set Local_Pref at the AS entrance (when receiving the EBGP route), and all internal devices will follow it, **there is no need to configure it for each device**.
- **Configuration location is critical**: **Inbound direction** (set local-preference in the import policy of the EBGP neighbor), because what is affected is "how to select the egress within my AS".
- **MED (Metric)**: passed to the **neighboring EBGP** peer AS, with smaller values ​​given priority → **neighbor selection entry**; by default, only comparisons are made between routes from the same neighboring AS; when two different operators send the same prefix, MED does not participate in the comparison (unless always-compare-med).
- **Intuition**: MED is "I politely suggest which door you come in from", but **people may not listen** - it is just one of many attributes, and by default it is only compared within the same neighbor AS. **So MED is a "suggestion", not a "command"**.
- **AS_PATH prepend**: Repeat your AS 2-4 times before sending to a neighbor → the peer sees that the path becomes longer → not optimal (control the incoming direction of the peer).
- **Intuition**: Writing down your AS number several times is equivalent to "I took a long detour this way." **Note that prepend is only valid for peers that are sensitive to AS_PATH length** (if the peer uses Local_Pref or other attributes first, it will be overwritten), and it is not omnipotent.
- **Community**: Marking (such as `65001:100`) cooperates with route-policy to implement a unified policy for the entire AS (local preference/blacklist/notify upstream); well-known attributes: `no-export` (not transmitted out of the federation), `no-advertise`, `internet`.
- **Intuition**: Community is a "label attached to the route". **Mark once, use anywhere** - Different devices can apply the same set of policies based on the same label, significantly reducing operation and maintenance costs.
- **Well-known Community**: `no-export` = Do not spread information outside this AS (can be spread within the alliance); `no-advertise` = Do not even tell other neighbors in this AS; `internet` = Default behavior, can be spread across the entire network.
- **PrefVal/Weight**: Only valid locally, the larger one is better, quickly specify the local export.
- **The difference between **and Local_Pref**: PrefVal/Weight **only takes effect on the configured device and is not passed to anyone**, which is suitable for scenarios where "this one device requires special treatment"; Local_Pref will be spread throughout the entire AS.
- **PBR**: The internal network port matches the source/destination and forces the next hop (does not rely on BGP policy and requires track/NQA for failover).
- **Positioning of PBR**: BGP policy is "scheduling according to route attributes", and PBR is "scheduling according to packet characteristics" - it can be achieved that "the source is network segment A and goes to operator 1, and the source is network segment B and goes to operator 2".
- **pit**: PBR statically specifies the next hop. **If the next hop fails, it will be a black hole**. It must cooperate with track/NQA for linkage detection.
- **One sentence**: **Local_Pref manages "my internal outflow"; MED manages "my inflow to my neighbors"; prepend manages "whether others choose me or not"; Community manages "unified marking strategy"; PrefVal is only local. **

<a id="s26"></a>
### 4.7 Troubleshooting neighbor establishment failure

| Phenomenon | Cause |
|---|---|
| Card Idle/Active | Neighbor IP is unreachable, TCP 179 is intercepted by ACL/firewall/security group, the neighbor is not configured on the peer end, `update-source` address does not match, Loopback route is missing |
| Card OpenSent | Mismatched AS numbers at both ends, Router-ID conflict, Open message parameters are inconsistent |
| Card OpenConfirm | Authentication (MD5/HMAC) key is inconsistent, Hold Time is extremely small, and BGP messages are filtered |
| Established and then disconnected | Timeout (the intermediate stateful firewall session is aging and needs to be reinforced/adjusted), MTU inconsistency, large update loss (TCP MSS/PMTU), route flapping, high CPU |
| The neighbor is up but there is no route | The peer has no route to publish (the network does not match exactly), inbound/outbound filtering, next-hop unreachable, AS ring dropped, route reflection/synchronization issues |

**The idea of ​​​​positioning by status (the interview will be discussed in this order)**:
1. **Idle / Active** = TCP cannot be established. **First prove that the network is reachable**: `ping` neighbor address, `telnet 邻居IP 179`, and then check the ACL/firewall/security group; when using Loopback to establish a neighbor, confirm that `connect-interface` / `update-source` are paired and the Loopbacks are reachable to each other.
2. **OpenSent** = TCP is passed but Open is rejected, **it is a configuration problem**: first check the AS number (the most common), and then check whether the Router-ID conflicts and whether both parties are configured with each other.
3. **OpenConfirm** = Open is passed but Keepalive does not come. **Check the authentication and Hold Time**, and whether only one direction is allowed.
4. **Established and then disconnected** = There is no problem with the session itself, **Check stability**: Intermediate firewall session aging, MTU inconsistency leading to large Update loss (TCP non-fragmented application layer packets will be silently discarded), routing flapping, and CPU full.
5. **up but no route** = There is no problem with the neighbor, **Check the routing layer**: whether the peer `network` is an exact match, filtering strategies on both sides, whether the next hop is reachable, whether it is dropped because AS_PATH contains this AS, and whether RR reflection is fully configured.

**Troubleshooting methods**: `display bgp peer verbose` (State, Last Down reason), `display bgp error`, `ping/telnet 179`, capture packets to see TCP/Open/Notification error codes, `display tcp status`, check ACL/security group, `display logbuffer`.
- **The most useful one**: The **Last Down reason** and error code in `display bgp peer verbose` directly tell you "how it broke last time", which is much faster than guessing.
- **Notification error code** (visible in packet capture) can accurately identify the cause, such as AS number mismatch, Router-ID conflict, authentication failure - **Capture packet to see Notification is a killer tool for BGP troubleshooting**.

<a id="s27"></a>
### 4.8 MPLS L3VPN key points (asked twice in the H3C test, ★★)

> **Answer in one sentence (say this first)**: MPLS L3VPN uses **VRF** to give each customer an independent routing table on the PE, uses **RD** to turn the private network prefix into a globally unique VPNv4 prefix, uses **RT** to control which PEs these routes are sent and received between, and then uses **MP-BGP** to transmit VPN routes and private network labels between PEs. When forwarding, two layers of labels are pressed - find the inner private network label. VRF, the outer public network label runs in the backbone.

- **Roles**: **CE** (customer edge), **PE** (operator edge, customer-facing), **P** (only transferred within the backbone according to labels).
- **Intuition**: CE is the customer's own equipment (does not understand MPLS); PE is the operator's facade (**only PE knows the VRF and VPN labels**); P is the porter in the middle, **only looks at the outer labels and does not care who the customer is** - so the backbone equipment does not need to save any customer routes, and the scalability is good.
- **VRF**: Create a virtual routing forwarding table (independent routing table) for each customer on the PE; **RD** (Route Distinguisher) adds a 64-bit prefix to the prefix to form a unique VPNv4 prefix; **RT** (Route Target) controls the **publishing (export)/receiving (import)** of the VPN route to achieve interconnection, Hub-Spoke, and Extranet.
- **The difference between RD and RT** (high-frequency questioning):
- **RD solves "duplicate name"**: Different customers use `10.1.1.0/24`, and adding different RDs will result in different VPNv4 prefixes, so there will be no confusion when transmitting between PEs.
- **RT solves "to whom"**: RT is the Community attribute, `export RT` means "I put this label when I send it out", `import RT` means "I receive the route with this label". **RT determines the topology** (Full Internet/Hub-Spoke/Extranet), RD does not determine the topology.
- **One sentence**: **RD allows routing to "uniquely identify", RT allows routing to "find the right person"**.
- **MP-BGP**: Address family **VPNv4 (AFI=1 SAFI=128)** transmits VPN routes + private network labels between PEs; runs iBGP (normal RR) between PEs.
- **Intuition**: Ordinary BGP transmits IPv4 routes, and MP-BGP is expanded to transmit "labeled VPN routes". An Update contains VPNv4 prefix, next hop and **private network label** at the same time.
- **Label stack**: Inner layer **Private/VPN label** (MP-BGP distribution, identifies VRF on outbound PE), outer layer **Public network label** (LDP/RSVP-TE/SR distribution, PE to PE).
- **Why two layers**: The outer label is responsible for "sending the packet to the right PE in the operator's backbone" (the backbone does not need to know the customer); the inner label is responsible for "which VRF to put it in after arriving at the PE". **Two layers of separation = backbone stateless + customer isolation**, this is why MPLS VPN can scale.
- **Forwarding**: CE sends IP packets → enters PE and checks VRF table → presses VPN label + public network label → P switch forwards according to outer label → outgoing PE pops outer layer and checks VRF according to VPN label → forwards to CE.
- **Function**: **"Put in the PE and press two layers, P only looks at the outer layer, take out the PE bomb and check the VRF on the outer layer."**
- **CE-PE routing**: Static/OSPF (anti-loop: Domain-ID, DN-bit, Sham-link)/EBGP/RIP, redistributed into VRF.
- **Why CE-PE needs special loop prevention when running OSPF**: PE redistributes customer OSPF routes into MP-BGP. The customer's OSPF domain will see "these routes come from L3VPN." This must prevent OSPF routes from being poured back to form a loop. **DN-bit** marks "this route comes from the VPN, do not send it back"; **Domain-ID** ensures consistent OSPF domain identification in multi-PE scenarios; **Sham-link** is used to directly establish OSPF adjacencies between different sites of the same customer (otherwise the traffic will bypass the backup path of the CE).
- Troubleshooting: `display bgp vpnv4 all peer`, `display ip routing-table vpn-instance X`, `display mpls lsp`, capture packets and check the two-layer tags.
- **Troubleshooting sequence**: First check whether the **MP-BGP neighbor is Established** (`display bgp vpnv4 all peer`)→ Then check whether the **VRF routing table has been learned** (`display ip routing-table vpn-instance X`)→ Then check whether the **public network LSP is complete** (`display mpls lsp`)→ Finally, capture the packet to confirm whether the **number of label layers** is correct (a missing layer of labels usually indicates a problem with the public network LSP or PHP).

<a id="m5"></a>
## Module 5: Switching, Layer 2 features and high availability ★★

<a id="s28"></a>
### 5.1 Switch deployment configuration list (asked many times)

> **Answer in one sentence (say this first)**: I got a new switch and followed seven steps - manageable basics, checkable time, accessible to layer 2, reachable to layer 3, highly available and switchable, secure and controllable, and finally save the backup to check the baseline. The core logic is "First be able to log in → then be able to view logs → then be able to communicate with the business → then talk about redundancy and security."

Why these seven steps: During on-site troubleshooting, 90% of "network failures" ultimately fall into three types of problems - **Management IP/gateway not paired** (cannot log in), **VLAN/Trunk not allowed** (layer 2 blocked), **return route missing** (layer 3 one-way). Therefore, the starting list is to fill in these three types of pits in advance.

1. Basics: host name, management VLAN + management IP (VLANIF), default gateway, Console/SSH authentication (AAA local or RADIUS), user level, remote ACL source restriction, and turning off Telnet;
- Intuition: First, let this device "have a name, be found, and only people who should log in can log in." The management VLAN is divided separately to keep the management channel alive when the business VLAN is flapping/attacked.
2. Time/log: NTP, time zone, log server, `info-center`/Syslog, log cache;
- Intuition: The timestamp on the log is inaccurate, which means there is no log. The device restarts, neighbor flaps, and loop times are inconsistent, and there is no way to align with the fault timeline, so **NTP is the first thing to do during the start** and is not optional.
3. Layer 2: VLAN construction, Access/Trunk division, PVID, edge port/STP root bridge planning, loop protection, and link aggregation;
- Intuition: First determine "who is in the same broadcast domain with whom", and then decide who will be the root bridge. If the root bridge is not planned, a random topology will appear where "the switch closest to the core is automatically selected."
4. Layer 3: VLANIF gateway, interconnection routing port/OSPF/BGP/static/default routing, backhaul routing, routing policy;
- Intuition: Only the outbound trip and not the return trip are available, which is "half the ping". The most common mistake when troubleshooting: Layer 3 is connected but the PC cannot access the server because the backhaul route on the server side points to somewhere else.
5. High availability: VRRP/HSRP, stacking/M-LAG, dual uplinks, BFD linkage;
- Intuition: This layer determines "whether the business can survive if one line is broken." Dual uplinks + cross-device aggregation + gateway redundancy are the lowest combination that prevents a single point from appearing at the access layer.
6. Security: close idle ports, port security/DAI/DHCP Snooping, SSHv2, disable plain text management, minimize account permissions, and ACL restrict the management plane;
- Intuition: If the idle port is not closed, it means leaving a network cable for anyone. `shutdown` One port is much cheaper than checking a private DHCP connection afterwards.
7. Finishing: save (`save`/`write memory`), backup configuration, and baseline check.
- Intuitive: Do not save after configuration, the device will return to the factory as soon as it is restarted. Baseline check (recording the normal port status, number of routes, and CPU/memory) is "the only reference that can be compared in the event of an accident."

<a id="s29"></a>
### 5.2 Link aggregation and LACP

> **Answer in one sentence (say this first)**: Link aggregation = bundling multiple physical links into one logical link, bandwidth superposition + mutual backup; LACP is a protocol that allows both ends to automatically negotiate "which links to bundle and who is the master". It is safer than manual mode because when the parameters of both ends do not match, the port will be automatically set to not forward.

**Intuition**: Think of it as "eight lanes in each direction instead of two single lanes." For the upper layer, there is only one logical link (one Eth-Trunk/Port-channel), so there is no need for STP to block; if a certain member is disconnected, the traffic is hashed to the remaining members, and the business is not interrupted.

- **Function**: Bandwidth overlay, load sharing (hash: combination of source/destination MAC, IP, port, VLAN, etc.), link redundancy, alternative STP blocking (cross-device aggregation M-LAG/stacking).
- Key point: Load sharing is **stream-by-stream** (one quintuple is fixed to one member port), so a single TCP connection cannot see bandwidth superposition, and multiple streams can be full. This is also the reason why "a single stream cannot meet the aggregate bandwidth" during testing, and it is not a bug.
- **Mode**: **Manual mode** (no negotiation, forwarding when both ends are up, easy single pass/mismatch); **LACP dynamic mode** (negotiated through LACPDU, **static LACP** Huawei `mode lacp-static`, H3C `link-aggregation mode dynamic`; Cisco `channel-group 1 mode active/passive`).
- Intuition: Manual mode is like "Both people think the door is open and just leave." Mismatching on either side (for example, 1-2 ports are bundled at one end and 1-3 ports are bundled at the other end) may lead to **single pass or loop**, and the device will not report an error. LACP is like "check the code before entering the door". If you can't get it right, you won't let me pass.
- **Configuration** (Huawei VRP):
  ```
  interface Eth-Trunk 1
   mode lacp-static
   trunkport Gig0/0/1 to Gig0/0/2
   port link-type trunk / port trunk allow-pass vlan ...
  ```
Cisco: `interface range Gi0/1-2` → `channel-group 1 mode active`; `interface Port-channel 1` allocate services. H3C: `interface Bridge-Aggregation 1` → `link-aggregation mode dynamic`; member mouth `port link-aggregation group 1`.
- Implementation reminder: The service configuration (VLAN, MTU, QoS) must be configured on the **aggregation port**. Configuration on the member port will not take effect or will be overwritten by the member port; the member port itself can only be configured to "join which group".
- **LACP Negotiation Details**:
- **LACPDU**: slow 30 s / fast 1 s; both ends exchange the System ID (priority + MAC), Key, Port ID/Priority, and Port State of **Actor (local)** and **Partner (opposite)**;
- Intuition: Actor = "Who I am", Partner = "I see who the other party is". When both ends see that each other's System ID and Key are consistent, they think "we are discussing the same aggregate link."
- **Port State bit**: Activity (active), Timeout, Aggregation, **Synchronization (synchronization)**, Collecting (receiving), Distributing (sending), Expired, Defaulted;
- Troubleshooting tips: **Synchronization bit is not set** = The peer thinks it is not synchronized with me yet and does not accept my traffic; **Collecting/Distributing** determines whether to really receive/send.
- **Select the master**: The one with the smaller System ID/priority determines the active party; members select **Selected** according to port priority/port number, and the others **Unselected** (backup);
- Intuition: Ports with high priority (small value) are grouped first, so "which link should be the main link" can be designed - lower the priority of the port with longer/more unstable fiber optics, so that it can only be used as a backup.
- **Aggregation success conditions**: The modes of both ends are consistent (cannot both be passive), the rate/duplex is consistent, VLAN/MTU/flow control and other parameters are consistent, and the same pair of devices;
- **Inconsistency**: **Synchronization bit in LACPDU is not set/Partner information does not match** → Port Unselected is not forwarded; `display eth-trunk`/`display lacp statistics`/`show lacp neighbor` is visible Selected/Unselected; **Both ends are passive and negotiation never succeeds**.
- Memory tip: **At least one end is active**. active = I take the initiative to send LACPDU; passive = I only respond and do not take the initiative. If neither takes the initiative, no one will ever speak, and the link will be blocked.
- **Test angle**: Functions (Selected/Unselected, bandwidth overlay, even hash sharing), boundaries (maximum number of groups/members, out-of-specification prompts), exceptions (disruption of one member, convergence/packet loss, single pass, LACP packet loss timeout, parameter inconsistency at both ends), reliability (main control/board reset, recovery after device restart, long-term stability), performance (throughput/latency/packet loss).
- The interview asked "How do you test aggregation": First, "Check whether the table items are Selected", then "Check whether the single-stream/multi-stream throughput meets expectations", then "Disconnect a member to see the convergence time and packet loss", and finally add "The parameters at both ends are deliberately configured inconsistently to see if they are correct Unselected and not forwarded" - these four layers correspond to functions/performance/abnormalities/boundaries.

<a id="s30"></a>
### 5.3 VRRP / HSRP / GLBP

> **Answer in one sentence (say this first)**: Gateway redundancy protocol - multiple devices share a **virtual IP + virtual MAC** to act as a gateway for the host, one of them acts as the master (forwarding), and the rest are backups; if the master fails, the backup takes over. VRRP is a standard (RFC), HSRP/GLBP is Cisco's proprietary, and GLBP additionally supports multiple simultaneous forwarding to achieve load sharing.

**Intuition**: The host only recognizes one gateway IP. If the gateway device goes down, the host will have to change the configuration - impossible. Therefore, let the two devices "share the same identity": the same virtual IP and the same virtual MAC externally, and internally decide who will do the work. The host is completely unaware.

| Item | VRRP | HSRP (Cisco) | GLBP (Cisco) |
|---|---|---|---|
| Roles | Master/Backup (Virtual Router) | Active/Standby | AVG (Gateway) + up to 4 AVFs |
| Standards/Protocols | RFC 3768/5798, IP Protocol 112, Multicast 224.0.0.18 | Private, UDP 1985, 224.0.0.2 | Private, UDP 3222, 224.0.0.102 |
| Virtual MAC | `0000-5E00-01xx` (xx=VRID, hexadecimal) | v1 `0000.0C07.ACxx`; v2 `0000.0C9F.Fxxx` | `0007.B400.xxyy` |
| Default priority | 100 (IP owner 255) | 100 | 100 |
| Preemption | Default preemption (can be turned off) | **Do not preempt by default** (`preempt` enabled) | Default preemption |
| Load sharing | Default active and standby; multiple groups available | Active and standby | **Supported**: round-robin/weighted/host-dependent |
| Timing | Announcement 1 s; Master_Down = 3 × Announcement + skew | Hello 3 s, Hold 10 s | Hello 3 s |

- How to read this table (three high-frequency questions):
- **"What is the difference between VRRP and HSRP"** → Standard vs private, IP protocol 112 vs UDP 1985, **The default behavior of preemption is opposite** (VRRP preempts by default, HSRP does not preempt by default). The third point is the easiest to be questioned. If you answer it incorrectly, it will appear that you have not practiced it.
- **"How to achieve dual-active/load balancing"** → VRRP/HSRP uses **multiple groups** (VLAN10 uses VRID1 as the master in A, VLAN20 uses VRID2 as the master in B), GLBP can be shared by multiple AVFs in one group.
- **"What should I do if the main device is not broken but the uplink is down?"** → VRRP alone cannot detect it, and **track** must be configured to link the uplink interface/BFD to reduce the priority. Otherwise, the main device is still sending notifications and the traffic is black hole.
- **Huawei configuration**: `interface Vlanif10` → `vrrp vrid 1 virtual-ip 192.168.10.254` → `vrrp vrid 1 priority 120` → `vrrp vrid 1 preempt-mode timer delay 20` (anti-shock) → `vrrp vrid 1 track interface Gig0/0/1 reduced 30` (uplink interruption downgrades priority); also `vrrp vrid 1 track bfd-session`. Cisco: `vrrp 1 ip ... / hsrp 1 ip ... / glbp 1 ip ...` + `priority / preempt / track`.
- Read line by line: `virtual-ip` = gateway address for the host; `priority 120` > Default 100, determines who will be the Master; `preempt-mode timer delay 20` = Wait 20 s after the master device recovers before grabbing it back, to avoid switching back and forth due to link up/down jitter; `track ... reduced 30` = Uplink interface is disconnected, priority 120→90, proactively give way.
- **Key points**: The host gateway fills in the virtual IP; the active and standby forward through the virtual MAC; the uplink failure requires **track** to lower the priority to trigger the switch; VRRP has **authentication** (v2 plaintext/MD5); the active and standby switchover will cause packet loss for a short time, and **BFD linkage** can be used to accelerate detection.
- Why it is necessary to track: VRRP only monitors the "local VRRP process and interface". If the uplink is disconnected, it will still send notifications and take over. The traffic is completely black hole. This is the most common pitfall in interviews and on-site.

<a id="s31"></a>
### 5.4 STP / RSTP / MSTP and BPDU ★★

> **Answer in one sentence (say this first)**: STP solves Layer 2 loops - first select a root bridge, then calculate the "port closest to the root" as the root port, select a designated port for each network segment, and block the rest, using the method of "leaving one path and blocking the rest" to break the loop. RSTP accelerates it (port role reconfiguration + P/A handshake), and MSTP divides multiple instances according to VLAN, allowing different VLANs to take different paths to achieve load sharing.

**Intuition**: There is no TTL on the second layer. Once a frame forms a loop, it will loop endlessly and become a broadcast storm, filling up the CPU and bandwidth within a few seconds. The idea of ​​STP is very simple: **Deliberately block redundant links**, and then release them when needed. It relies on exchanging BPDUs to "compare the size" to decide who should stay and who should be blocked.

- **STP (802.1D)**: Select the root bridge (Bridge ID is small: priority + MAC) → select the root port for each non-root → select the designated port for each link → block the remaining anti-loop; port status Disabled/Blocking/Listening/Learning/Forwarding; timing Hello 2s, Max Age 20s, Forward Delay 15s (convergence 30–50 s).
- Intuition of four characters: root bridge = "capital"; root port = "the out-city road closest to the capital from each city"; designated port = "the end of each road closer to the capital is responsible for sending BPDU"; the remaining roads are blocked.
- Why it takes 30–50 s: Listening + Learning each wait for a Forward Delay (15 s) to wait for the BPDU of the entire network to converge and let the MAC table learn first to prevent loops as soon as it is opened. So **STP is slow by design, not a bug**.
- **RSTP (802.1w)**: Port role Root/Designated/Alternate/Backup; status only **Discarding/Learning/Forwarding**; **P/A (Proposal/Agreement) mechanism** millisecond to second level convergence; **edge port (edge)** forwarded immediately by the terminal; **RST BPDU** (version 3).
- Intuition: The acceleration of RSTP comes from the "hop-by-hop handshake" - the upstream lobby says "I want to forward (Proposal)", and the downstream confirms "I have no loop and agree (Agreement)", so both parties release the packet almost at the same time, without having to wait 15 s + 15 s. Alternate = "another backup path to the root", Backup = "an alternate path to the same network segment on the same device".
- **Edge port** is the most commonly used optimization in the field: the port connected to the PC/printer/server is marked as edge, skips the spanning tree and is forwarded directly, and is equipped with BPDU to protect against private connections.
- **MSTP (802.1s)**: Multiple spanning tree instances, VLANs are mapped to instances for load sharing; the region configuration is consistent (domain name, revision number, VLAN mapping).
- Intuition: STP/RSTP treats all VLANs as a tree, which is equivalent to blocking half of the links in vain. MSTP says "VLAN10 goes through the tree on the left, and VLAN20 goes through the tree on the right." The same physical topology is shared between two logical trees, which prevents loops and uses full bandwidth.
- On-site pitfall: As long as there is an inconsistency in the domain name/revision number/VLAN mapping of two devices, they are not in the same MST domain, and will degrade into RSTP behavior (calculated as CIST), and the load sharing plan will directly fail.
- **BPDU type three**:
1. **Configuration BPDU (802.1D)**: Sent by the root bridge every 2 seconds; fields include Root ID, Root Path Cost, Bridge ID, Port ID, Message Age, Max Age, Hello, Forward Delay, Flags (including TC/TCA bit).
- Intuition: This is "Root Bridge's broadcast script", which says "Who am I (Root ID), how far have I traveled (Root Path Cost), who sent this script (Bridge ID) and which port (Port ID)". After the downstream receives it and compares it, they will know which way to go.
2. **TCN BPDU (802.1D, type 0x80)**: sent to the root bridge step by step when the status of the non-root bridge port changes; the root bridge returns the configuration BPDU with the **TCA** bit set to confirm; the root bridge then sends the configuration BPDU with the **TC bit** to all ports for Max Age+Forward Delay (35 s), allowing the switch to change the MAC table aging time to Forward Delay (15 s) for rapid refresh.
- Intuition: As soon as the link changes, the original MAC table becomes expired (frames may have changed paths). TCN is a "level-by-level reporting" mechanism: the downstream shouts "My topology has changed", which is transmitted all the way to the root, and the root then broadcasts "Everyone, please refresh the MAC table" down to the entire network, using 15 s aging instead of the default 300 s.
3. **RST/MST BPDU**: Unified structure, using the **TC bit** in the Flags field to notify topology changes; the switch that receives the TC ** immediately clears (rapidly ages) all MAC table entries** except for the BPDU and edge port received.
- Comparative memory: **802.1D relies on the root bridge to forward TCs; RSTP/MSTP uses the changing device to send TCs by itself and does not rely on the root**, so convergence is faster.
- **Protection**: PortFast/edge port (connected to terminal, does not participate in spanning tree), **BPDU protection** (edge ​​port receives BPDU i.e. shutdown/error-down, prevents private connection), **Root Guard** (prevents sub-optimal root grabbing), **Loop Guard (Loop Guard)**, **TCN protection/TC-BPDU speed limit**.
- The division of labor among the three Guards (easy to confuse): **BPDU Protection** manages "BPDUs that shouldn't come to the edge port"; **Root Guard** manages "someone wants to grab the root"; **Loop Guard** manages "the one-way failure of the upstream link causes BPDUs not to be received, and this port changes from blocking to forwarding, thus forming a loop."
- **Loop phenomenon**: broadcast storm (frame number/CPU surge), MAC drift, abnormal port utilization, packet loss delay, large-scale network outage; processing: check log MAC drift/TC, `display interface` find abnormal traffic port, shut down isolation segment, `display mac-address` locate drift, check STP/edge port/BPDU protection, check error trunk, routing loop troubleshooting `tracert`.
- The first action on site: **Shutdown** in stages**, narrow the storm circle to a few devices, and then slowly investigate the root cause. Paralyzing the entire network while checking is the worst approach.
- **Layer 3 routing itself has no loop** (SPF tree), loops mostly come from **Layer 2** or **static/redistribution/PBR mismatch**.
- Why: OSPF/IS-IS calculates the shortest path tree, and the algorithm itself guarantees no loops; so when you see a loop, suspect the second layer first. Routing loops generally only appear in manually configured parts (static, redistribute, PBR).

<a id="s32"></a>
### 5.5 Stacking and Virtualization ★

> **Answer in one sentence (let’s talk about this first)**: Stacking is the "fusion" of multiple physical switches into one logical device (unified management, cross-device link aggregation, elimination of STP); M-LAG means that two devices maintain independent control planes and only cooperate on the forwarding plane. They can be operated on a standalone basis during upgrades. They are more flexible than stacking but have more complex configurations.

- **Stacking/Virtualization**: Multiple physical devices are logically combined into one (Huawei iStack/CSS, H3C IRF, Cisco StackWise/StackWise Virtual/StackWise; VSS is two); unified management, cross-device link aggregation (M-LAG/cross-chassis Eth-Trunk), device-level redundancy, elimination of STP, and port expansion.
- Intuition: For operation and maintenance, "three switches = one 144-port switch", one configuration is delivered to all members; for the access layer, the server can perform cross-device aggregation, and only one member will be lost if a line is disconnected.
- **M-LAG/Multi-Active**: The control planes of the two devices are independent and the forwarding plane cooperates. One device (virtual MAC/dual-active gateway) is presented to the downstream. It is better isolated than the stack control plane and can be upgraded to a single machine; peer-link/heartbeat and dual-active detection are required.
- Key differences: Stack = one brain + multiple bodies; M-LAG = two brains + coordinated bodies. If the stack master controller fails, the entire stack will be switched. If one M-LAG fails, the other one will continue to work as usual.
- **Risk**: Stack split (split brain) → MAD multi-live detection is required; upgrade and restart will affect the entire machine; stack cable/distance restrictions; master control failover.
- Split-brain intuition: The stacking line is disconnected. Both devices think "I am the master" and each distributes the same gateway IP/MAC. ARP is chaotic and traffic flows randomly. MAD is to let them discover "there is another me" to each other, and then take the initiative to take one party offline.
- **Data center comparison**: In the past ten years, it has evolved from "stacked/STP three-layer architecture" to **Spine-Leaf (three-layer ECMP + VXLAN/EVPN)**.
- Answer connection: Why did it change? Due to the surge in east-west traffic + the migration of virtual machines across cabinets, STP blocking and the upper limit of VLAN 4094 have become bottlenecks.

---

<a id="m6"></a>
## Module 6 Access and Application Protocol ★★

<a id="s33"></a>
### 6.1 DHCP (required)

> **Answer in one sentence (let’s talk about this first)**: DHCP is "automatically sending addresses". The client uses four messages DORA to get the address (Discover→Offer→Request→ACK), and the whole process is UDP 67 (server)/68 (client); across network segments, relays are required to change broadcast to unicast, and write the relay interface IP in giaddr to let the server know which pool to get the address from.

- **Function**: Automatically assign IP/mask/gateway/DNS/lease (dynamic, automatic, static binding).
- **Four core messages (DORA)**: **Discover** (client broadcast, 0.0.0.0:68 → 255.255.255.255:67) → **Offer** (server response) → **Request** (client broadcast to confirm selection) → **ACK** (confirmation). Others: NAK, Release, Decline, Inform.
- Intuition: DORA = "Has anyone sent the address?" → "I have 10.1.1.5 here, do you want it?" → "I want 10.1.1.5 (by the way, tell other servers that I don't want yours)" → "Okay, it's yours."
- Why is Request still broadcasting: It is not only to confirm to the selected server, but also to notify other servers that "I did not select you, you can take this address back to the pool"**. This is the most commonly asked question in interviews.
- The meaning of Decline/NAK: Decline = The client finds an address conflict (free ARP detection) and actively rejects it; NAK = The server says "This address cannot be given to you/your lease is invalid."
- **Lease period**: T1 = 50% (Renew lease renewal unicast), T2 = 87.5% (Rebind broadcast renewal), expired Expired; the last step of the client will do **Free ARP** to detect address conflicts.
- Memory formula: **Half continuation, 785 broadcast**. T1 still finds the original server (unicast); at T2, the original server may have been down and can only broadcast to any server.
- **8 states**: Init → Selecting → Requesting → Bound → Renewing → Rebinding; the terminal may directly Request (known address) after restarting.
- Intuition: After restarting, the client remembers the last address, skips Discover/Offer and directly requests, saving an RTT - this is also the reason why the address can be obtained even though "Discover is not seen" when capturing packets.
- **Relay**:
- Reason: DHCP Discover is broadcast, and the router isolates the broadcast domain → It is unrealistic to require a server for each network segment.
- Principle: The relay interface (gateway/layer 3 port) is configured with `dhcp select relay` + `dhcp relay server-ip x.x.x.x` (Cisco `ip helper-address`); change the broadcast to **unicast** and send it to the server, and write the relay interface IP in **giaddr** (for server selection); the server returns the packet to giaddr, and the relay then restores and forwards it to the client; **Option 82** carries the client access information (VLAN/Circuit ID), can prevent counterfeiting/locate.
- Break down the three key actions step by step: ① broadcast → unicast (reachable across network segments); ② **giaddr fills in the relay interface IP** (the server relies on it to decide "which address pool to give", without this field, it cannot distinguish the network segment); ③ The return packet first goes to giaddr, and then the relay** is restored to broadcast** to the client (because the client does not have an IP at this time).
- The value of Option 82: The relay inserts "Which VLAN/which port this request comes from" into the message. The server can allocate address pools based on location, and can also prevent "someone from forging DHCP requests."
- Check "the terminal cannot get the IP": ① Capture packets on PC to see if Discover is sent; ② Whether the access switch (VLAN/Trunk, port up, **DHCP Snooping trusted port**, port security) discards Offer/ACK (Snooping untrusted port loses Offer); ③ Relay device: relay configuration, address pool binding, routing to server/ACL/security group UDP 67/68, giaddr Whether it matches the address pool; ④ Server packet capture: whether Discover is received, whether Offer is returned, whether the pool is exhausted/mask gateway mismatch; ⑤ return route/return packet path; ⑥ segment-by-section packet capture for comparison and positioning.
- A word of troubleshooting idea: **Look for "which station is stuck" segment by segment along the message path** - whether the Discover has been sent, whether the Offer has been returned, who lost the Offer, and whether the server has responded. Capturing packets in segments is the most time-saving method.
- **DHCP Snooping**: Layer 2 security feature, distinguishes between trusted ports (server/uplink) and untrusted ports, intercepts DHCP Offer/ACK sent from untrusted ports (anti-private DHCP), and establishes **DHCP Snooping binding table** (MAC/IP/lease/VLAN/port) for use by DAI (Dynamic ARP Detection)/IPSG (IP Source Guard); Option 82 insertion/transparent transmission.
- Intuition: What it does is "let only the official DHCP server talk". Offers coming from untrusted ports will be discarded - so if you forget to set the uplink port to a trusted port, "PC sends Discover but never gets the address" will appear. This is a high-frequency on-site failure.
- The associated value of the binding table: Only with the MAC-IP-port correspondence can DAI (prevent ARP spoofing) and IPSG (prevent source IP forgery) be performed.
- **Interview points**: Don’t say Discover as Hello; remember the four message sequences and UDP 67/68, giaddr, and trust port.

<a id="s34"></a>
### 6.2 3A and remote login (AAA / RADIUS / TACACS+ / SSH)

> **Answer in one sentence (say this first)**: 3A = Authentication (who are you) + Authorization (what can you do) + Accounting audit (what have you done). RADIUS uses UDP 1812/1813 and only encrypts the password field, which is suitable for a large number of terminals to access; TACACS+ uses TCP 49, whole packet encryption, authentication and authorization separation, and can achieve command-level authorization, so TACACS+ is preferred for device management. Always use SSHv2 instead of plaintext Telnet for remote login.

- **3A**: **Authentication** (who is authenticated), **Authorization** (what authorization can do/command level), **Accounting** (billing/auditing).
- Intuition: Three questions for access control - "Who are you?" "Which rooms can you enter?" "What time did you enter which room?" Without Accounting, no one can be found if a security incident occurs.
- **RADIUS**: UDP **1812** (authentication/authorization, old 1645) + **1813** (accounting, old 1646); only encrypts password fields; NAS and servers; supports a large number of devices (switches/wireless/BRAS).
- **TACACS+**: TCP **49**, whole packet encryption; authentication/authorization/accounting separation, more suitable for **device management** (detailed command authorization).
- Dimension of judgment (often asked in interviews "Why is TACACS+ used for device management"): ① **Full packet encryption** vs only encrypted passwords (RADIUS usernames and attributes are in plain text); ② **Authorization independence**, which can achieve command-level control such as "Zhang San can enter config mode but cannot execute `shutdown`", which RADIUS cannot do; ③ TCP transmission is more reliable.
- **Huawei configuration skeleton**: `aaa` → `local-user admin privilege level 15 password irreversible-cipher xxx`, `local-user admin service-type ssh terminal`; `authentication-scheme` / `radius-server template`; `stelnet server enable` (SSH); `user-interface vty 0 4` → `authentication-mode aaa`, `protocol inbound ssh`; RADIUS template attached to the interface/domain.
- Read paragraph by paragraph: First create a **local account** (`local-user`, level 15 = highest authority, `service-type ssh terminal` = only allow SSH/Console login); then enable the SSH service (`stelnet server enable`); finally change the login method to AAA in the VTY view and **only allow SSH** (`protocol inbound ssh`). After completing these three steps, Telnet will be completely closed.
- On-site pitfall: Only the account is configured but `protocol inbound ssh` is not configured. VTY also allows Telnet by default, which means that security reinforcement does not take effect.
- **Cisco**: `aaa new-model`; `radius-server host 10.0.0.100 key xxx`; `aaa authentication login default group radius local`; `line vty 0 4` → `login authentication default`, `transport input ssh`; `username admin privilege 15 secret xxx`.
- Key point: `group radius local` means "Ask RADIUS first, use local account when RADIUS is unreachable" - **This tip is extremely important**, otherwise no one will be able to log in to the device once the server is down, and they can only plug in the Console.
- **SSH**: TCP 22; establishment process: TCP three-way handshake → version negotiation → key exchange (DH/DH-ECDH generates session key) → server public key (client verifies known_hosts) → user authentication (password or public key: client signs with private key, server signs with public key) → encrypted channel; **SSHv2 replaces Telnet (clear text) and SSHv1 (unsafe)**.
- Intuition: The sequence is "Establish a connection first → Verify the password (version/key exchange) → Recognize the server (anti-man-in-the-middle) → Recognize the user → Start the encrypted call". **Check the server identity first, then verify the user identity**. This order determines that the known_hosts pop-up window appears before the password box.
- Why public key authentication is more secure: The private key does not leave the machine, only the signature is transmitted on the network, and the server uses the public key to verify the signature. **No password can be sniffed or violently guessed**.
- **Security hardening**: VTY uses ACL to limit sources, disable Telnet, set password for Console, minimum account permissions, password complexity/aging, login failure lock, `aaa accounting`, SSH port change/disable root (Linux perspective).

<a id="s35"></a>
### 6.3 PoE ★

> **Answer in one sentence (say this first)**: PoE allows the network cable to transmit data and electricity (44–57V) at the same time. PSE is the power supply party (switch/power supply), and PD is the power receiver (AP/camera/phone); the standard is from 802.3af (15.4W) → at (30W) → bt (60/90W). The higher the power, the more devices it can carry, but it depends on the switch PoE Budget and port priority.

- **PoE**: The right side of the network cable transmits data while supplying power; **PSE** (power supply equipment: PoE switch/power supply), **PD** (power receiving equipment: IP phone, AP, camera, access control, sensor).
- Intuitive: Save the socket and power adapter next to each AP/camera. There is no need to pull strong electricity to install the camera, and the construction cost and failure points are reduced by half.
- Standard: **802.3af** (PoE: PSE 15.4W / PD 12.95W), **802.3at** (PoE+: PSE 30W / PD 25.5W), **802.3bt** (PoE++: Type3 60W / Type4 90W, PD up to 71W); and non-standard 24V passive PoE.
- Why PSE has higher power than PD: There is loss on the line (line resistance voltage drop), so margin must be left on the PSE side. If you answer "PSE > PD because of line loss" in the interview, you will appear to understand the principle.
- On-site pitfall: **Non-standard 24V passive PoE is not detected and negotiated**. When plugged into a standard PoE switch, it may not supply power or even damage the device; conversely, standard PD may not start up when plugged into a passive power supply.
- Process: Port detects legitimate PD (signature resistor) → Classification (Class 0–4/8) → Power supply (voltage 44–57V) → Monitor overcurrent/disconnection.
- Why it is necessary to test first: PSE first adds a low voltage to test whether there is a legal signature resistor, confirm that it is a PD and not an ordinary network cable/human body, **avoid randomly powering up non-PD equipment**. Classification is to allocate power as needed and leave budget for other ports.
- Configuration: `poe enable`, `poe max-power 30000`, `poe priority critical` (power off according to priority when overloaded), `display poe power`; Fault: PD is not up to standard/overpower/line voltage drop is large and cannot be started.
- Implementation reminder: The total PoE power of the whole machine has a limited budget. If the port is turned on at full power, it will be **overloaded**. Therefore, key equipment (access control, core AP) must be equipped with `poe priority critical`, so that it will eventually be powered off when the budget is insufficient.
- Troubleshooting sequence: first check whether `display poe power` has enough budget → then check whether the port is up/classed → then measure the length and diameter of the network cable (**If it exceeds 100 m or uses low-quality thin wires, the PD will not start if the voltage drop is too large**).

<a id="s36"></a>
### 6.4 Multicast: IGMP / PIM / Multicast Forwarding ★★

> **One sentence answer (say this first)**: Multicast is a one-to-many efficient distribution - the source only sends one copy, and the router copies it at the fork. **IGMP** is the host telling the local router "which group I want to receive"; **PIM** is the forwarding tree "from source to receiver" established between routers; **RPF check** is done when forwarding (multicast must come in from the interface of "the optimal route to the source", otherwise it is discarded) to ensure no loops and no duplication.

- **Multicast address**: IPv4 `224.0.0.0/4` (Class D); local link control segment 224.0.0.x (OSPF 224.0.0.5/6, PIM 224.0.0.13, IGMP 224.0.0.1/2, VRRP 224.0.0.18); SSM default `232.0.0.0/8`; common services `239.0.0.0/8` private. IPv4 multicast maps to Layer 2 MAC `01-00-5E` + the lower 23 bits of the group address.
- Memory tip: **224.0.0.x is a reserved segment that is "protocol-specific and not forwarded across network segments"** (OSPF 5/6, PIM 13, IGMP 1/2, VRRP 18, HSRP 2), and 239.x.x.x is used for business multicast.
- Pitfalls of Layer 2 mapping: Multicast IP only takes the lower 23 bits to map to MAC, so **32 different multicast IPs may be mapped to the same Layer 2 MAC**, and the switch may flood irrelevant multicast traffic to other group ports - this is a common reason for "there is traffic even though it is not joined".
- **IGMP**: Host-local router "I want to receive this group" protocol (IP protocol number 2):
- v1: The host sends Report, the router sends Query, no Leave (quiet for 180s);
- v2: Join **Leave Group** + specific group query (Last Member Query, fast pruning);
- v3: Support **source filtering** (INCLUDE/EXCLUDE) + SSM;
- Message: Membership Query (General/Group-Specific/Group-and-Source-Specific), Report, Leave.
- A word about the evolution of the third generation: **v1 can only rely on timeout pruning (slow) → v2 plus Leave active pruning (fast) → v3 can specify "only a certain source" (with SSM, no RP required)**.
- Intuition: IGMP is a "last mile" protocol - it only controls the connection between the host and the router it is directly connected to, and cannot control the intermediate network. How to divert the flow in the middle is PIM's business.
- **IGMP Snooping**: Layer 2 snooping Query/Report creates a "Multicast MAC→Port" table and forwards only to member ports to avoid flooding within the VLAN; unknown multicast can be configured to drop/flood; Proxy/Querier.
- Intuition: Without Snooping, the switch can only see the multicast MAC as broadcast flooding of all VLANs, which means that multicast degenerates into broadcast. **Snooping is the ability of Layer 2 switches to "understand IGMP"** and send traffic only to the ports that are actually added.
- Asking "What will happen if there is no querier on the second layer": IGMP Snooping relies on IGMP Query to refresh table entries; if there is no router in the VLAN to send Query, you need to configure **Querier** (let the switch send the query by itself), otherwise the member table will age and become invalid.
- **PIM two modes**:
- **PIM-DM (dense)**: push model; flood multicast first → send to the fork without members **Prune** pruning → **Graft** graft recovery when needed; **Assert** election (only one multicast stream of the same multipath path is left); suitable for small networks/dense members.
- Intuition: "First cast the net, and then cut off the branches that no one wants." The idea is simple, but the initial flooding wastes bandwidth in a large network with sparse members.
- The role of Assert: There are multiple routers in the same network segment that all send the same multicast stream, which will cause duplication and preemption. Assert allows them to compare priority/routing overhead, leaving only one sending**.
- **PIM-SM (sparse)**: pull model; core **RP**; the receiving end DR sends a Join to the RP to build a shared tree RPT `(*,G)`**; the source end DR unicasts the traffic **Register** to the RP, and the RP joins the source to build the source tree; the traffic is delivered along the RPT, and the receiving end DR collects the flow and sends a Join to the source to cut **SPT `(S,G)`**, and then Prune drops the RPT. Branch; **RP discovery**: static, BSR (C-RP sends Candidate, BSR floods RP-Set), Anycast RP (MSDP); suitable for large networks/sparse members (Internet mainstream).
- Intuition: RP is the "rendezvous point of the group". The receiving end only knows "I want G" and does not know where the source is, so it first looks for the RP (`*` represents any source); the source end only knows "I am sending G" and does not know who is receiving it, so it forwards the stream unicast Register to the RP. After the receiving end receives the stream with its own eyes and knows who the source is, it will directly build the optimal path to the source and get rid of the RP relay.
- Reading of three table entries: `(*,G)` = Shared tree (through RP, no matter who the source is); `(S,G)` = Source tree (directly to the specific source, optimal path); `Register` = Transition method for the source DR to "package unicast" the stream to the RP.
- **Multicast forwarding process (on-demand program)**: Host IGMP Report joins G → Last hop (DR) creates `(*,G)` entry (member port) → If the source is unknown, send PIM Join to RP → RP has `(*,G)` and receives the source Register/registration traffic → Send along RPT → DR triggers after receiving **SPT switching** Send `(S,G)` Join to the source → Establish source tree → Copy and forward along the optimal path; **RPF check**: The multicast arrival interface must be the optimal route outgoing interface to the source (S) or RP (*), otherwise it will be discarded (anti-loop/anti-duplication).
- **Step-by-step description of "who is doing what"** (this is the most clear way to explain it in the interview):
1. **Receiver host**: Run the player and watch the channel → Send **IGMP Report** stating "I want to join group G".
2. **Last hop router (receiving end DR)**: After receiving the Report, create `(*,G)` in its own table, and note down the **member interfaces** (only forward to these ports). At this point it doesn't know where the source is.
3. **Receiver DR → RP**: Send **PIM Join** to RP, and build the shared tree RPT `(*,G)` hop by hop along the "optimal path to RP".
4. **Source host + source DR**: The source starts to send multicast streams; the source DR looks up the table and finds that "no one knows this group and there is no RP tree", so it encapsulates the multicast packet into a unicast Register** and sends it to the RP.
5. **RP**: After receiving the Register, it peels off the encapsulation to get the original multicast stream; at the same time, it knows the source address, and sends a Join** to the source to build a source tree of RP→source, and the subsequent source-end streams can directly reach the RP along this tree (Register encapsulation is no longer required).
6. **RP → Receiver**: Send the stream to the receiver DR along the established RPT, and the DR then copies it to the member interface.
7. **Receiver DR (SPT switching)**: After receiving the stream, get the source address, judge that "it is closer to build a tree directly to the source than bypass the RP", and then send `(S,G)` Join to the source to build the source tree.
8. **After the source tree is built**: DR receives the same stream from two paths, retains the optimal `(S,G)`, and then **sends a Prune to RP** to cut off the RPT branch to avoid receiving the same stream twice.
9. **Each hop router** along the way: do **RPF check** before forwarding - the interface from which the multicast packet comes in must be equal to the "optimal outgoing interface of the unicast to the source/RP", otherwise it will be **discarded** directly.
- Why RPF can prevent loops: It uses the unicast routing table as a "referee". Unicast routing is loop-free. Multicast is only allowed to enter from the direction that unicast considers to be the correct direction. The flow from the reverse direction must be repeated or looped and will be discarded directly.
- **Multicast test (high frequency)**: **ping does not work** - ICMP has no multicast member joining semantics, the host will not send IGMP Report, the device has no `(*,G)` entry, multicast is unreliable/does not return ICMP Echo; Correct: **Receiver** (VLC/iperf/self-written script) sends IGMP Report to join the group + **Source** continues to play UDP multicast stream (`iperf -u -B 239.x.x.x`, VLC Stream, tester), **Tester** can simulate multi-member/multi-group concurrency/join and leave; verify `display igmp group`, `display pim routing-table`, packet capture (IGMP Report/Query, PIM Join/Register), receiver packet loss/delay/out of order; boundary: multi-group concurrency, upper limit of group members, leave/timeout pruning, source switching (SSM), multicast → unicast offload.
- Must-memorize correction: **"Can multicast be pinged?" is a trap question**. The correct answer is "No, and multicast itself is not guaranteed to be reliable. Verification relies on the actual flow collection + table entries + packet capture at the receiving end."
- Verify three levels: `display igmp group` (who has joined), `display pim routing-table` (whether the tree is established, whether there is `(S,G)`), and the actual traffic statistics of the receiving end (whether it is really connected). All three points must be matched to pass.
- **Application scenarios**: IPTV/live broadcast, video conferencing, market push (financial multicast), cluster distribution/mirror, stock quotes, software distribution, games/horse racing, etc. one-to-many.
- Why multicast is often used for financial quotations: A quotation source sends the same data to thousands of seats at the same time. Unicast sends a thousand copies, while multicast only sends one copy and is replicated by switches. The difference between bandwidth and source load is several orders of magnitude.

<a id="s37"></a>
### 6.5 OLT / ONU / PON (Access Network) ★

> **Answer in one sentence (say this first)**: PON is an optical access network with "a backbone fiber + passive optical splitter" with a string of users - the central office **OLT** (operator computer room, uplink metropolitan area/IP network), the user side **ONU/ONT** (optical cat); the middle ODN is all passive components, so it saves power and maintenance. The downlink is broadcast (services are distinguished by GEM Port), and the uplink is TDMA + DBA to dynamically allocate bandwidth.

- **OLT**: Central office equipment in the operator's computer room (Huawei **MA5800/EA5800**, ZTE C series, etc.), uplink GE/10GE/25GE/100GE (IP/MPLS/Metro), downlink PON port; functions: user access aggregation, authentication (SN/MAC/LOID), service provisioning (VLAN, service virtual port, traffic template), speed limit QoS, multicast, management ONT, protection.
- Intuition: OLT is "aggregation switch of optical access layer + service distribution center". It not only aggregates and sends the traffic of dozens of PON ports and hundreds of optical modems, but is also responsible for opening accounts, limiting speed, and assigning VLANs to each optical modem.
- **ONU/ONT**: user-side "optical modem" (ONU is a device, ONT is a terminal form); **ONU uplink OLT**; home gateway/enterprise type.
- Terminology distinction: OUN/ONT are often used interchangeably. Strictly speaking, **ONU generally refers to an optical network unit (which can be a multi-port device in the corridor), and ONT specifically refers to a single-port terminal in a user's home**. Just make this clear during the interview.
- **PON**: Passive optical network (ODN: single-mode fiber + passive splitter 1:32/1:64/1:128); **GPON** (2.5G lower/1.25G upper, GEM, T-CONT, DBA), **EPON** (1.25G symmetric, Ethernet), **XG-PON/XGS-PON** (10G), **50G PON**; downlink broadcast + TDM (GEM Port differentiation), uplink TDMA (DBA dynamic bandwidth allocation).
- Intuition: The optical splitter is like "a water pipe branching out into 64 faucets". There is no need for electricity in the middle, so it is called **passive** - this is the core reason why PON has low cost and few failures.
- The reason for the uplink and downlink asymmetry: the downlink OLT broadcasts to all ONUs, and the ONUs each pick their own GEM Port to take away (similar to TV broadcasting); uplink everyone shares the same optical fiber and cannot transmit at the same time. It can only use **TDMA time division**, and the **DBA** of the OLT dynamically allocates time slots to each ONU - so when measuring the uplink bandwidth, you need to look at the DBA strategy and T-CONT type.
- The formula for expansion: EPON/GPON → XG-PON/XGS-PON → 50G PON, which is to **increase the rate of a single PON port**; to bring more users, **increase the splitting ratio or add PON ports**.
- **Business concept**: PON port, uplink port, ONT Profile (line/service/traffic template), T-CONT, GEM Port, **service virtual port (service-port)**, **VLAN mapping**, DBA, IGMP multicast VLAN, QoS traffic template.
- The pronunciation of an open link: **ONT online authentication → Set line-profile (line parameters) → Set service-profile (service parameters) → Build service-port (service virtual port, bind the ONT's GEM Port and VLAN) → Set traffic-profile (speed-limiting QoS)**. If this link goes smoothly, the OLT automated testing post will be easy to talk to.
- Easy confusion: **T-CONT is the upstream bandwidth container** (DBA allocates time slots according to it), **GEM Port is the service channel** (separates different services), and the two are the division of "bandwidth" and "service".
- **Corresponding position**: OLT equipment automated testing (QoS speed limit, LACP/ETH line, traffic template, service activation) - smooth the "ONU optical modem → OLT aggregation → uplink" and be able to relate it to the router/layer 3 switching concept.
- Interview connection skills: Take the initiative to map the PON concept to the familiar Ethernet concept - **service-port ≈ VLAN port mapping, GEM Port ≈ sub-interface/VC, T-CONT ≈ queue bandwidth, OLT uplink port ≈ switch uplink trunk**. This way the interviewer will think you are quick to learn.

<a id="m7"></a>
## Module 7 Network Security and Policy Control ★★

<a id="s38"></a>
### 7.1 ACL (Access Control List)

> **Answer in one sentence (say this first)**: ACL is a "condition list", which only does **matching** (permit/deny) and does not modify the message; it matches items one by one in the order of the rules and stops when there is a hit. Huawei basic ACL 2000–2999 only looks at source IP, advanced 3000–3999 can look at quintuple, Cisco standard 1–99/extended 100–199. Placement principles: **Standard/Basic close to the purpose, Extended/Advanced close to the source**.

- **Function**: List of conditions for matching packets (or route prefixes), permit/deny; used for **interface filtering, NAT matching, PBR matching, route filtering, QoS classification, and management plane source limitation**.
- Intuition: ACL itself does not do anything, it is just a "sieve". It must be **applied** to a certain place (interface, NAT, PBR, routing policy) to take effect - this is what novices most often overlook: if the ACL is configured but not attached to the interface, it means it is not configured.
- **Huawei VRP number**:
- **Basic ACL 2000–2999**: only look at **source IP**;
- **Advanced ACL 3000–3999**: source/destination IP, protocol, source/destination port, TCP flags, DSCP, fragmentation, etc.;
- **Layer 2 ACL 4000–4999**: source/destination MAC, Ethertype, 802.1p, time;
- **User ACL 6000–6999**, **User-defined 5000–5999**.
- Memory tips: **Look at the source at the beginning of 2, the quintuple at the beginning of 3, and the second layer at the beginning of 4**. The numbered section itself is the test point.
- **Cisco IOS**: **Standard 1–99, 1300–1999** (source IP only); **Extended 100–199, 2000–2699** (source and destination IP, protocol, port).
- Digital contrast memory: Cisco **Standard 1–99/1300–1999**, **Extended 100–199/2000–2699**; Huawei **Basic 2000–2999**, **Advanced 3000–3999**. The two sets of numbers are easy to string together, so read each one before the exam.
- **Matching Rules**:
- Huawei matches ** rule numbers from small to large ** (default step size is 5; `rule 5 permit ...`), and the end of ** defaults to permit any** (all are allowed if you do not write a deny rule!); you can use `acl 3000 auto` to change to depth priority/configuration order sorting; 0 in the anti-mask must be matched, 255 is ignored; `rule 5 permit source 10.0.0.0 0.0.0.255`, `rule 10 permit tcp source 10.0.0.0 0.0.0.255 destination 172.16.1.1 0 destination-port eq 80`.
- Anti-mask reading: `0.0.0.255` = the first 24 bits must be consistent, the last 8 bits are arbitrary, **0 = must match, 255 = ignore**, exactly the opposite of the subnet mask.
- **Huawei's default permit any is a big pitfall**: If you want to "permit only a certain network segment", you must explicitly write a `deny any` cover, otherwise all unmatched traffic will be allowed. Cisco does the opposite (implicitly denying any), so "all-pass with ACL configured" and "all-disabled with ACL configured" are two typical faults, corresponding to the two default behaviors respectively.
- The meaning of step size 5: Reserve space for insertion - if you want to insert one between two rules, just write `rule 7` and you can insert it without rearranging.
- ** at the end of Cisco implies deny any** (remember to configure permit); Huawei defaults to permit, write `traffic-filter inbound acl 3000` (or `traffic-filter acl 3000 inbound`) to apply.
- **Placement location**: **Standard ACL close to the destination**, **Extended ACL close to the source** (discard it as early as possible to save bandwidth);
- Why: The standard ACL only looks at the source IP. If it is placed close to the source, it will kill all traffic "from this source to any destination", accidentally damaging other legitimate services; the extended ACL can be accurate to the destination port, and if it is placed close to the source, the traffic will be discarded when it first enters the network, saving bandwidth along the way.
- **Only source IP** → Basic/Standard ACL; **Restrict port/protocol** → Advanced/Extended;
- **Verification**: `display acl 3000` (see rule hit counting), `display traffic-filter applied-record`.
- Troubleshooting method: The **hit count** in `display acl` is the best evidence - if the deny rule count is always 0, it means that the traffic has not reached this rule at all. It may be that the direction is reversed, the ACL is not applied, or there is a permit in front of it to let it go.
- **Extension**: ACL is not a firewall - stateless, does not prevent IP spoofing (requires uRPF), does not track sessions; large ACLs that affect performance require detection/aggregation.
- Why emphasize "not a firewall": ACL is judged independently on a packet-by-package basis, and we don't remember "whether this connection was legally established before". The attacker only needs to forge a source IP to bypass it (requires uRPF cooperation), and cannot distinguish between "I actively access the external network" and "the external network returns my packet". The firewall relies on session tables to solve these two points.

<a id="s39"></a>
### 7.2 ACL vs Route-Policy/Route-Map

> **Answer in one sentence (let’s talk about this first)**: **ACL only does matching, not changes**; **route-policy/route-map is a combination of "matching + action"**, which can change routing attributes (Local_Pref, MED, Community, AS_PATH, Metric...), match in node order, and implicitly deny at the end. ACL manages the data plane/conditions, and route-policy manages the control plane (how to send, receive, and modify routes).

- **ACL**: can only **match** (permit/deny), attributes cannot be changed; used to filter packets/routing prefix conditions;
- **route-map (Cisco)/route-policy (Huawei/H3C)**: **match (if-match) + action (set/apply)**, nodes (nodes) are matched in order, permit means that the match is successful and the action continues to be executed, deny means that the match is matched and the subsequent nodes will no longer be looked at; implicit deny at the end;
- Intuition: ACL is like a "security gate" - release or block; route-policy is like "security + labeling" - not only determines the pass, but also rewrites the label (priority, cost, community attribute) for the route that passes.
- Three rules for node order execution (easy to confuse): ① According to node number from small to large; ② **stop when hit**, subsequent nodes will no longer be processed; ③ **implicit deny** at the end - when all nodes do not match, the route is discarded. So "the route is gone after adding route-policy" usually means that you forget to write the full permit.
- Huawei/Cisco terminology comparison: `if-match` ↔ `match`; `apply` ↔ `set`; `route-policy` ↔ `route-map`.
- **Can be set**: Local_Pref, MED, Community, AS_PATH (additive/prepend), Next-Hop, Metric, Cost, Origin, Preference, Route-Tag, Expensive, etc. (commonly used for BGP/OSPF redistribution);
- **Usage scenarios**: Route redistribution introduction (change attributes/filtering when redistribute ospf → bgp), BGP neighbor inbound and outbound policy (`peer x route-policy X import/export`), OSPF area/redistribution, PBR (`if-match acl` → `apply ip-address next-hop`), QoS policy.
- Examples of typical uses: When redistributing between two OSPF processes, use route-policy to tag some routes to prevent routes from being redistributed twice to form a loop; changing BGP inbound Local_Pref affects the direction of outbound traffic, and changing outbound MED/AS_PATH affects the direction of inbound traffic.
- **Compatibility**: `if-match ip-prefix/ip-prefix` (prefix), `if-match acl`, `if-match community-filter`, `if-match as-path-filter` in route-policy; set `local-preference`, `community`, `as-path`, etc.
- Division of labor intuition: **ip-prefix manages "which network segments", community-filter manages "which labels", and as-path-filter manages "which ASs come from"**. These three are the three most commonly used matching dimensions.
- **Typical question**: ACL is mainly used for **interface traffic filtering/source limiting/NAT/PBR/QoS**; route-map is used for **route filtering and attribute modification (control plane)**.

<a id="s40"></a>
### 7.3 Static routing vs policy routing (PBR) vs routing policy

> **Answer in one sentence (say this first)**: The watershed between the three is **"Who does it apply to"** - Static routes are written into the **routing table** (route selection based on destination address); PBR acts on **data packets** (directly specifying the next hop by source/destination/protocol/port, **priority to the routing table**); routing policy acts on the **route itself** (control plane, only filters or changes attributes, **does not guide data**). In a word: **Static routing depends on the purpose, PBR depends on the policy, and routing policy changes the route. **

**First establish three judgment dimensions** (Answer the interview according to these three dimensions, so there will be no confusion):

1. **Action objects**: routing table entries/data packets/route itself (control plane).
2. **Whether to decide to forward**: Depends on the routing table / **Directly forcibly specify the next hop** / **Does not participate in forwarding at all**.
3. **Who takes priority**: obey the routing table selection / **override the routing table** / only affect the generation and propagation of routes.

| Dimension | Static routing | Policy routing PBR | Routing policy Route-Policy |
|---|---|---|---|
| Work objects | Routing table (by **destination** address) | **Data packets** by source/destination/protocol/port/length and other policies | **Routing** (control plane) |
| Whether to change the forwarding path | Valid through the routing table | **Directly specify the next hop/outbound interface/priority/DSCP** | Does not forward itself, only filters/changes attributes |
| Priority | Subject to routing table selection (Preference/metric) | **Priority to routing table** | Acts on route publishing/receiving/redistribution |
| Scenario | Small network, default route, backup floating static | Dual egress diversion by source network segment/service, traffic diversion, escape | Redistribution filtering, BGP policy, OSPF filtering |
| Configuration (Huawei) | `ip route-static 0.0.0.0 0.0.0.0 1.1.1.1` | `acl 3000 ...` → `policy-based-route P1 permit node 10 if-match acl 3000 apply ip-address next-hop x` → Interface `ip policy-based-route P1 ` | `route-policy RP permit 10 if-match acl 3000 set metric 10` |
| Configuration (Cisco) | `ip route` | `route-map PBR permit 10 match ... set ip next-hop ...` → interface `ip policy route-map PBR` | `route-map` for redistribute/neighbor |

- **Typical test points**: PBR priority is higher than routing table; routing policy does not directly guide data; OSPF filtering `distribute-list/filter-policy` is also considered by routing policy.
- **Note**: PBR may cause **return routing asymmetry**, and the opposite end must also have a backhaul/or add "default next-hop" to escape.
- Why is it asymmetric: PBR only forcibly selects routes based on the source address on the local end. The peer device does not know this strategy, and the return packet will take a normal path according to its own routing table. At worst, different round-trip paths may cause packet loss from the stateful device/firewall, or at worst, the remote end will be blocked without a backhaul route.
- Remedy ideas: ① The opposite end is also equipped with a corresponding backhaul static/policy; ② Add `default next-hop` to the PBR for protection (when the policy does not match or the next hop is unreachable, the route will be routed by the table); ③ Try to make the round-trip path consistent for key services.
- **How ​​to answer three high-frequency questions**:
- "Static routing and PBR both specify next hops, what's the difference?" → Static routing is selected based on **destination** and applies to the entire routing table; PBR is selected based on **source/protocol/port** and acts on packets on the interface, and has a **priority higher than the routing table**.
- "PBR and route-policy are both policies, what's the difference?" → The names are similar but completely different: **PBR guides packets (data plane)**, **route-policy filters/modifies routes (control plane)**.
- "How to configure floating static routes?" → Configure two static routes for the same destination, with different **Preference/management distances**. The backup will automatically appear after the main link fails (faster with BFD detection).

<a id="s41"></a>
### 7.4 Firewall and security system

> **Answer in one sentence (say this first)**: Firewall = **Security zone + Security policy + Session table**. First, the interface is classified into the Trust/Untrust/DMZ/Local zone, and the policy is matched one by one according to "source zone → destination zone + address + service + application + user + time", and is rejected by default; the first packet creates a session, and subsequent packets hit the session and are forwarded directly - this is the essential difference between it and ACL (stateful). It is equipped with NAT, dual-machine hot backup, and then stacks IPS/WAF/anti-DDoS/bastion host/log audit to form a defense in depth.

- **Firewall**: **Security zone** (Trust intranet, Untrust external network, DMZ external service area, Local device itself); **Security policy** based on source/destination area + address + service (port/protocol) + application + user + time; default rejection, sequential matching; **Session table** (status detection: first package to create a session, subsequent hit sessions are forwarded directly), UDP/ICMP pseudo session.
- Intuition: Zones are grouped by "trust level", and the policy is written as "what is allowed from which zone to which zone", which is much more intuitive than writing IP network segments.
- **Local area is most likely to leak**: The firewall's own interface belongs to Local. The administrator's ping/SSH firewall from the external network, or the firewall's active packet sending (update, syslog, NTP) are all controlled by the policy. If this policy is missed, it means "can ping others but cannot ping the firewall".
- The value of status inspection: ACL can only be judged packet by packet. The firewall knows that "this is the return packet of the connection that was actively sent out by the intranet just now", so it **allows the return packet to come in** - this is why only the outbound policy is allowed, and the return traffic can also pass.
- UDP/ICMP pseudo session: There is no handshake between these two types, and the firewall can only judge whether the session exists by timeout, so UDP/ICMP session table entries have a short lifespan and low reliability.
- **NAT**: Source NAT (outbound, private network → public network address pool/port reuse PAT), destination NAT (public network → intranet service, port mapping available), two-way NAT, NAT Server; Huawei USG equipped with `nat-policy`/`nat server`; Cisco ASA `object network` + `nat (inside,outside) dynamic`/`static`.
- Three types of NAT intuition: **source NAT** = change the public network identity (provincial public network address) when going out of the internal network; **destination NAT** = access the internal network server from the external network, and the public network address is mapped to the private network (`nat server`); **bidirectional NAT** = change both the source and the destination, which is common in internal and external networks using the same domain name to access the server.
- Why does PAT (port reuse) save addresses: Multiple private network hosts share a public network IP and are distinguished by the source port number, so Internet access is not affected when the export public network IP is limited.
- **High availability**: dual-machine hot standby (active/standby/load sharing, HRP/ASA failover + VRRP linkage), heartbeat line, configuration synchronization, session synchronization (switching services will not be interrupted).
- Key point: **Session synchronization** is the prerequisite for "switching to continue services" - if the main wall is hung up, the secondary wall must have the same session table, otherwise all TCP connections will have to be rebuilt, and what the user will see is "all disconnected and reconnected at the moment of switching".
- **Safety Equipment Panorama**:
- Boundary: firewall, IPS (intrusion prevention, serial blocking), IDS (intrusion detection, bypass mirror alarm), WAF (web application firewall), anti-DDoS/traffic cleaning, VPN gateway (IPsec/SSL VPN), Internet behavior management;
- **The must-memorize differences between IPS vs IDS**: IDS bypass mirroring, only alarms but not blocking (does not affect business, suitable for observation first); IPS is connected in series on the path, and is directly discarded when an attack is found (strong blocking, but misconfiguration may accidentally kill services). It is enough to answer the two points of "series connection/bypass + blocking/alarm" in the interview.
- Intranet: bastion machine (operation and maintenance audit/unified entrance/audio and video recording), log audit (retention ≥ 6 months), database audit, terminal access (NAC/802.1X), vulnerability scanning, network anti-virus, sandbox (APT), situational awareness/honeypot;
- Class Protection 2.0 (level protection): classification - filing - construction rectification - level assessment - supervision and inspection; Level 3 requires "one center (security management center), triple protection (secure communication network/security area boundary/security computing environment)"; common technical points: identity authentication, access control, security audit, intrusion prevention, malicious code prevention, data integrity and confidentiality, backup and recovery, residual information protection, centralized management and control.
- Five-step formula: **Grading → Filing → Construction and Rectification → Grade Assessment → Supervision and Inspection**, don’t mess up the order.
- "One center triple protection" is the most commonly asked structure of three levels: center = security management center; triple = secure communication network, security area boundary, and secure computing environment.
- Industry compliance: **Financial/Securities Futures** (network security level protection + China Securities Regulatory Commission compliance + disaster recovery), **Power Monitoring System** (security partition, network dedicated, horizontal isolation, vertical authentication).
- Sixteen-character mantra for electric power: **Secure partition, dedicated network, horizontal isolation, vertical authentication** - This is a fixed expression of the power monitoring system. Memorize it and use it directly.
- **Computer room security procurement and networking** (Shenzhen CA):
- Procurement: egress router/multi-line load & link load, firewall HA, IPS/IDS/WAF, anti-DDoS, VPN, Internet behavior, bastion host, log audit, database audit, access, load balancing (link + server), NMS network management, core/aggregation/access switch, AP/AC, server/storage/virtualization, UPS/diesel generator/cabinet/PDU/air conditioner/dynamic ring/fire protection/integrated wiring;
- Networking: `外网 → 出口路由 → 防火墙(HA) → 核心(双机/堆叠) → 汇聚 → 接入 → 终端`; DMZ independent security zone with firewall; VLAN isolation + ACL between server area and office area; dual uplinks/dual power supplies/cross-device aggregation; independent out-of-band management in the management area.
- Let’s talk about three key points of this link: ① **DMZ is hung separately on the firewall** (external services cannot be placed on the intranet); ② **VLAN isolation + ACL** between the server area and the office area** (poisoning of the office network does not affect the server); ③ **Independent out-of-band management** (if the business network is paralyzed, you can still log in to the equipment through the management network to put out a fire, which is a point ignored by many computer rooms).
- Principles: high availability (no single point), partition isolation, defense in depth, least privilege, redundant scalability, and auditability.

<a id="s42"></a>
### 7.5 Server security detection (how to perform security check on a server)

> **Answer in one sentence (say this first)**: I will go through the six steps of "Account → Port Service → Patch Baseline → Vulnerability Scan → Backdoor Traces → Log Audit", and finally output "Asset List + Baseline Checklist + Vulnerability Report + Reinforcement Plan"; all changes will be backed up/snapshoted first, rectified in batches and then rescanned and retested to form a closed loop.

- **Account and Authentication**: Check for redundant accounts/empty passwords/Uid 0 users in `/etc/passwd`, `/etc/shadow`; root remote login restrictions (sshd_config `PermitRootLogin no`), change the default port, key-only login; password policy (PAM pwquality/login.defs), `faillock` login failure lock; sudo permissions are minimized.
- Three must-check points: **Except for root, is there an account with Uid 0** (privilege escalation backdoor), **Is there an account with a blank password**, **Is there `ALL=(ALL) NOPASSWD: ALL`** in sudo (equal to giving away root for free).
- **Services and ports**: `ss -tlnp`/`netstat -tulnp`, `nmap 127.0.0.1` Check redundant ports; close unnecessary services (`systemctl disable --now postfix/rpc/cups...`); `chkconfig`/`systemctl list-unit-files`; firewall `firewall-cmd --list-all` / `iptables -L -n` minimum release; SELinux/AppArmor is enabled.
- Intuition: The fewer ports exposed to the outside world, the smaller the attack surface. For every additional monitoring service, there is an additional risk of "this service has CVE".
- Troubleshooting method: `ss -tlnp` contains **process name**, `nmap` sees the **external perspective** - compare the two to find the mismatch "listening at 0.0.0.0 but the local firewall is not turned on".
- **Patch and Baseline**: `uname -r`, `cat /etc/os-release`, `yum/apt list --upgradable`/`rpm -q kernel` patch level; checked against CIS baseline; kernel parameters (sysctl: ip_forward, SYN cookie, ICMP redirect).
- Why are the three kernel parameters often checked: `ip_forward` being on indicates that it may be acting as a router/springboard; **SYN cookie** prevents SYN flood; **ICMP redirect** should be turned off, otherwise it may be induced to change routes.
- **Vulnerability Scanning**: **Nessus / OpenVAS / NSFOCUS RSAS / Qualys** scans system and service vulnerabilities; Web application AWVS/AppScan checks for SQL injection, XSS, directory traversal, weak passwords, and unauthorized access; provides hierarchical reports and reinforcement suggestions.
- Bonus points for the interview: Explain that **scanning should be divided into two types of tools: "system vulnerabilities" and "web vulnerabilities"**, and the report should be **based on risk classification + give repair suggestions**, rather than throwing a raw scan result to the customer.
- **Backdoors and traces of intrusion**: `ps -ef`/`top` Abnormal process; `ss -antp`/`lsof -i` Abnormal outreach; `crontab -l`, `/etc/cron.*`, `/etc/rc.local`, systemd service, boot startup; `last`/`lastlog`/`/var/log/secure`/`journalctl`; `history`; `find / -mtime -3 -type f -perm -4000` (recent SUID file); rootkit Detection (rkhunter/chkrootkit); file integrity (AIDE/tripwire, rpm -Va, md5sum comparison).
- The four most commonly used locations for intruders to leave backdoors (check by priority): ** Scheduled tasks (cron) → Auto-start at boot (rc.local/systemd) → SUID privilege escalation files → Abnormal external processes**. These four categories can basically cover 80% of persistence methods.
- **Log/Audit**: rsyslog outgoing, auditd rules, login/command audit; log retention; NTP time synchronization.
- Why emphasize outsourcing + NTP: the logs remain on the local machine, and intruders can delete them directly after getting root; **Outsourcing to the log server + time synchronization** can make the logs impossible to delete and keep the timeline consistent.
- **Output**: Asset list + baseline checklist + vulnerability report + reinforcement plan (first backup/snapshot → batch rectification → retest/rescan → report closed loop).

---

<a id="m8"></a>
## Module 8 Data Center, Cloud, Virtualization and WAN ★★

<a id="s43"></a>
### 8.1 Spine-Leaf (leaf spine architecture)

> **Answer in one sentence (say this first)**: Spine-Leaf is a full three-layer Clos architecture in which "each Leaf is fully connected to all Spine, and there is no interconnection between Leaf". **ECMP** is used to distribute traffic to all Spine paths. **There is no STP blocking, and the hop count is fixed to Leaf-Spine-Leaf**. It is naturally suitable for east-west traffic from server to server. When expanding, add Leaf to add ports and Spine to add bandwidth.

- **Structure**: Spine layer (core) and Leaf layer (access/server); **Each Leaf is fully connected to all Spine**; **Leaf are not interconnected**; Server/Firewall/Border is connected to Leaf.
- Intuition: Like the subway's "Transfer Station (Spine) + Station (Leaf)" - there is a maximum of one transfer between any two stations, the number of hops is constant at 2**, and the delay is predictable.
- Why leaves are not interconnected: Interconnection will introduce lateral detours and topological irregularities, destroy the simple model of "fixed two hops + ECMP equivalent", and also impose constraints on capacity expansion.
- **Forwarding principle**: full three-layer routing (Leaf↔Spine establishes eBGP/OSPF neighbor) + **ECMP** hash distribution to all Spine paths; no STP blocking, **all links are fully utilized**; fixed hop number "Leaf-Spine-Leaf", predictable delay; expansion by adding Spine (increasing bandwidth) or adding Leaf (increasing ports).
- Why it can be fully utilized: The third layer uses **ECMP** instead of the second layer STP - multiple equal-cost paths are forwarded at the same time, instead of "leaving one and blocking the others". This is the fundamental reason why its bandwidth utilization is far higher than that of traditional three layers.
- Expansion tips: **Add Leaf = add server port; add Spine = add row bandwidth**. Each direction is responsible for one thing, and capacity planning is very clear.
- **convergence ratio**: uplink and downlink bandwidth ratio (1:1 without blocking, common 3:1/4:1 depending on the service).
- Reading method: Total downstream bandwidth of Leaf (connected to the server) ÷ Total upstream bandwidth (connected to Spine). 1:1 means that each server port can be fully used, at the expense of a lot of spine ports and cables; 3:1 means over-provisioning, which is low-cost but may cause congestion.
- **Why it is suitable for east-west direction**: Virtualization/distributed storage/microservices/big data/AI training are all server-server any-to-any large traffic; the traditional three-layer architecture "access → aggregation → core" north-south design, cross-cabinet traffic bypass, STP blocks half of the links, and VLAN 4096 restrictions.
- Three pain points correspond to three advantages: ① The traditional cross-cabinet architecture requires "access → aggregation → core → aggregation → access" to take a long route, and Spine-Leaf has a fixed two hops; ② STP blocks half of the links, and ECMP is fully used; ③ There are only 4094 VLANs, and VXLAN has about 16 million 24-bit VNIs.
- **Overlay**: Underlay is a physical Leaf-Spine routing network; Overlay is commonly used **VXLAN + BGP EVPN** (VTEP is in Leaf/NVE, tenant VNI is isolated, and control plane BGP EVPN delivers MAC/IP).
- Underlay / Overlay is distinguished in one sentence: **Underlay is a real physical network (IP routing), which is only responsible for sending packets to the right Leaf; Overlay is a tenant network (VXLAN) virtualized on it, making the server feel like it is on the same layer 2**.
- **Comparison table** (answer according to four points): loop prevention (STP vs three-layer ECMP), traffic model (north-south vs east-west), expansion (uplink convergence vs horizontal linear), virtualization support (VLAN vs VXLAN).
- It is recommended that these four dimensions be regarded as a fixed answering framework: any question "Why do data centers use Spine-Leaf" can fall within these four points.

<a id="s44"></a>
### 8.2 VXLAN / EVPN / SDN / SD-Access / SD-WAN

> **Answer in one sentence (say this first)**: The core of SDN is the separation of control plane and forwarding plane; VXLAN is an overlay technology that encapsulates Layer 2 frames into UDP** (24-bit VNI breaks through the VLAN 4094 limit, defaults to UDP 4789, and VTEP is responsible for encapsulation and decapsulation). When used with **BGP EVPN** as the control plane, cross-layer migration, tenant isolation and multi-active gateways can be achieved; SD-WAN It is to move the SDN idea to the enterprise wide area network - multi-link mixing + application identification + policy routing + automatic switching.

- **SDN**: separation of control plane and forwarding plane; three layers: application layer (service/orchestration) - control layer (controller, northbound REST API; southbound **OpenFlow/NETCONF/OVSDB/BGP-LS/PCEP**) - infrastructure layer (switching/routing/vSwitch).
- Intuition: Traditional equipment is "each device makes its own decision" (each running a routing protocol), while SDN is "the commander makes centralized decisions and the soldiers only forward." The advantage is that the policy is issued once and takes effect on the entire network, and the operation and maintenance is programmable.
- Don’t reverse the northbound/southbound direction: **Northbound** is the controller to the upper-layer application (REST API, orchestration); **Southbound** is the controller to the device (OpenFlow/NETCONF/OVSDB/BGP-LS/PCEP, delivers the forwarding table/configuration).
- **VXLAN**: MAC-in-UDP/IP encapsulation; **24-bit VNI** (about 16 million); **Default UDP destination port 4789** (can be configured with 8472); **VTEP (NVE)** is responsible for encapsulation and decapsulation; BGP EVPN as the control plane (Type2 MAC/IP, Type3 VTEP discovery, Type5 routing), supports VM Cross-layer migration/tenant isolation/anycast gateway; MTU requires +50 bytes.
- Dismantle one by one:
- **MAC-in-UDP** = The entire original Layer 2 frame is stuffed into the UDP payload and relies on IP routing to traverse the Layer 3 network - this is the implementation of "Layer 2 across Layer 3".
- **24-bit VNI** = ~16 million tenant segments, far more than VLAN’s 4094, which is the raison d’être of VXLAN in the first place.
- **VTEP (NVE)** = Encapsulation/decapsulation boundary point, usually Leaf or virtual switch; VTEP is responsible for re-advertising the MAC to the new location when VM is migrated.
- **BGP EVPN three commonly used routing types**: Type2 (MAC/IP, relied on for VM migration), Type3 (VTEP discovery, used for tunnel construction), Type5 (network segment routing, cross-network segment three-layer interworking).
- **MTU +50 bytes**: With the outer MAC/IP/UDP/VXLAN header added, if the underlying link MTU is not enough, packets will be fragmented and lost - **The first thing to do when deploying VXLAN is to confirm the MTU**, which is the most common failure point.
- **SD-Access (Cisco DNA Center)**: Underlay = IS-IS routing Fabric; Overlay = **VXLAN**; Control plane = **LISP** (Map-Resolver/Map-Server, border Leaf as PxTR); Role: **Edge node** (connected to terminal/AP), **Border node** (external/outbound network), **Control-Plane node** (LISP mapping + Pub/Sub Host tracking), **Intermediate node** (Underlay forwarding); identity = **ISE (802.1X/Profiling)**; policy = **SGT security group label + SGACL**; can be unified across campus wired/wireless.
- Intuition: SD-Access decouples three things: "who (identity) - where (location) - what can be accessed (policy)". IP is only used as a location identifier. The identity is determined by ISE and the policy is issued according to the SGT label. Therefore, the policy follows wherever people go (the same for wired and wireless).
- Four node notations: **Edge connects to the terminal, Border goes out of the campus, Control-Plane manages mapping, and Intermediate only forwards**. The Control-Plane node is the only role that requires additional planning capabilities.
- **SD-WAN**: Enterprise WAN SDN; controller orchestration (vManage/vSmart/vBond) + cPE/vEdge; core capabilities: **Multi-link hybrid (MPLS/Internet/4G/5G) + application recognition + policy routing + automatic failover + IPsec Overlay full interconnection + ZTP zero-touch deployment + centralized visibility/SLA**; replaces/complements traditional static MPLS.
- Intuition: In the past, enterprise dedicated lines were expensive, and one MPLS was used all over the world. If it was disconnected, it would be disconnected. SD-WAN says that "Internet, 4G, and MPLS can all be used, and routes are selected according to the importance of the application - video uses broadband, ERP uses MPLS, and it automatically switches when there is a break." It saves money and provides redundancy.
- Division of work among three components: **vBond** is responsible for device online authentication/boot (the first stop of ZTP); **vSmart** is responsible for issuing policies/routes (control plane); **vManage** is the operation and maintenance interface (visualization/configuration). cPE/vEdge are forwarding devices.
- **Answer level**: Let's talk about "control and forwarding separation" first, and then go to the specific architecture (Underlay routing, Overlay VXLAN, controller, policy).
- This three-stage answer is suitable for any SDN question: **Concept (separation) → Technology (Underlay/Overlay/Control plane) → Operation and maintenance value (centralized orchestration, consistent strategy)**.

<a id="s45"></a>
### 8.3 Virtualization

> **Answer in one sentence (say this first)**: Virtualization = one physical server running multiple VMs. **Type 1 (bare metal)** Hypervisor is directly installed on hardware (ESXi/KVM/Hyper-V), with high performance and is mainstream in enterprises; **Type 2 (host type)** is installed on the operating system (Workstation/VirtualBox), suitable for personal development and testing. Key supporting points: VT-x/AMD-V needs to be turned on for the CPU, vSwitch/port group needs to be used for the network, and shared storage + same layer 2 needs to be used for migration.

- **Type 1 (bare metal)**: Hypervisor is installed directly on hardware: **VMware ESXi, KVM (built-in Linux kernel), Xen, Hyper-V**; enterprise/cloud data center, high performance, supports vMotion/HA/DRS.
- **Type 2 (host type)**: installed on OS: **VMware Workstation, VirtualBox, Parallels**; personal desktop development and testing, performance loss, host dependence.
- One sentence judgment: **Type 1 does not have an operating system (the hypervisor itself is the operating system)**, so there is one less layer of overhead and good performance; Type 2 has an extra host OS in the middle, and the performance loss is obvious.
- **Virtualization Basics**: CPU virtualization requires BIOS to be turned on **VT-x/AMD-V**; full virtualization/paravirtualization (virtio); memory virtualization (EPT/NPT); **virtual switch** (vSwitch/Linux bridge/OVS) and **port group**, VLAN/Trunk; virtual disk (vmdk/qcow2, thin provisioning/thick provisioning); snapshot/clone/template; **online migration vMotion** (shared storage + network is the same as the second layer/or vMotion network); **HA** (automatically restarts the VM when the host is down), **DRS** (load balancing).
-Three high-frequency questions:
- "ESXi is installed but the VM cannot start/the performance is extremely poor" → First check if VT-x/AMD-V is not enabled in the BIOS**. This is the most classic entry pit.
- "What are the requirements for vMotion" → **Shared storage (VM files can be seen on both sides) + Source and destination network reachability (same layer 2 or dedicated vMotion network)**, and compatible with the CPU model (otherwise EVC mask is required).
- "What is the difference between HA and DRS" → HA is **life-saving** (the host automatically restarts the VM elsewhere without interruption); DRS is **optimization** (the VM is moved to an idle host according to the load, and the business is not interrupted).
- Thin vs. thick provisioning: Thin provisioning saves space but has the risk of performance jitters and space exhaustion caused by later allocation; thick provisioning is full at one time and has stable performance. Production-critical businesses tend to be heavily stocked.
- **Deployment (to be honest, I have never done production ESXi)**: Install ESXi → Configure management IP/DCUI → vCenter Add host/cluster → Configure vSwitch/port group/storage (iSCSI/NFS/local) → Upload ISO to build VM → Install VMware Tools → Configure HA/DRS; KVM uses `virt-install/virsh/libvirt`, bridge/ovs.
- Interview suggestion: **Tell the truth that you have never done production**, but explain the process clearly in order, and emphasize that "only after installing VMware Tools can you get graceful shutdown/time synchronization/performance" - this detail can prove that you have really installed it.
- **Virtual machine network mode**: NAT (VM shares the host to access the Internet), Bridge (VM and the host are on the same layer and can be accessed by the LAN), Host-Only (only communicates with the host), internal network; first look at the mode and virtual switch/VLAN configuration for troubleshooting.
- Three modes can be distinguished in one sentence: **NAT = can access the Internet but cannot get in from the outside (except for port mapping); Bridge = VM is a machine in the LAN; Host-Only = only communicates with the host machine, completely isolated**.
- Troubleshooting tips: If the VM is connected but cannot be accessed from the outside, first check whether it is NAT; if the VM cannot get the IP, first check the vSwitch port group VLAN and DHCP; if there is no communication between VMs, check whether they are in different port groups.

<a id="s46"></a>
### 8.4 Storage and RAID

> **Answer in one sentence (say this first)**: According to the connection method, it is divided into DAS (direct connection)/NAS (file-level NFS, SMB)/SAN (block-level FC, iSCSI)/distributed (Ceph)/object (S3); RAID combines multiple disks into logical disks to obtain **capacity, performance or redundancy**, but **RAID ≠ backup** - RAID prevents disk damage, and backup prevents accidental deletion, viruses and computer room-level failures.

- **DAS/NAS/SAN/Distributed/Object**: direct connection, file level (NFS/SMB), block level (FC/iSCSI, multi-path MPIO), distributed (Ceph/three copies/EC erasure coding), object (S3/MinIO).
- Dimension of judgment (according to this answer for the interview): **Access Granularity** - DAS/SAN gives "blocks" (the operating system sees a bare disk and formats it by itself); NAS gives "files/directories" (you can use it by mounting it directly); object storage gives "objects/URL" (accessed through HTTP API). Distributed storage forms a pool of disks from multiple servers and relies on copies or erasure codes to ensure reliability.
- **RAID table** (see answer to Q55): 0 stripe N (no redundancy), 1 mirror N/2 (capacity 1), 4 dedicated parity N-1 (capacity 1, eliminated), 5 distributed parity N-1 (capacity 1, write penalty 2 reads 2 writes), 6 double parity N-2 (capacity 2, greater write penalty, reconstruction safety), 10 mirror + stripe N/2 (capacity per group 1. Good performance but high cost).
- **Applicable scenarios for each level** (completed on the basis of the original data, when answering the question, it was said that "the selection depends on three things: capacity, performance, and redundancy"):
- **RAID 0** (stripe, N, no redundancy): As long as performance, **data loss does not matter** scenarios - cache disk, temporary data, rebuildable intermediate files. If any disk is damaged, throw it away and do not use the production data.
- **RAID 1** (mirror, N/2, capacity 1): few disks (2 blocks), high reliability and good read performance - system disk, database log disk, small critical services. Cost is 50% capacity.
- **RAID 4** (dedicated parity, N-1, capacity 1, obsolete): obsolete because the parity disk is a **single point bottleneck** and all writes must be written to it.
- **RAID 5** (distributed parity, N-1, capacity 1, write penalty 2 read 2 write): high capacity utilization, only one disk capacity - general business and file server with **more reads and less writes**. If a large-capacity disk becomes damaged during reconstruction, it will be completely lost, so 4TB+ disks are not recommended.
- **RAID 6** (double parity, N-2, capacity 2, greater write penalty, safe reconstruction): Scenarios with large capacity disks (4TB+), long reconstruction time, and reliability priority** - backup warehouses, archives, and virtualized storage pools. The ability to tolerate two disk failures at the same time is the core reason why it is safer than RAID 5.
- **RAID 10** (mirror + stripe, N/2, capacity 1 per group, good performance but high cost): **Database, virtualization, IO-intensive business** - best random write performance, fast reconstruction (only rebuild the copy in the mirror group), at the cost of only half the capacity.
- Remember two mantras for RAID selection: **"Choose 5 for more reading and less writing, 6 for reliability, 10 for database virtualization, and 0 for temporary data"**; **"write penalty" = how many physical disk operations are required for one write** (RAID 5 is 2 reads and 2 writes for a total of 4 times, so random write performance is poor).
- **Key concepts**: striping, parity, **hot spare disk (global/local)**, rebuild (slow for large capacity, high risk of damage during the period), write cache + BBU, hard RAID vs soft RAID (mdadm), **RAID ≠ backup**; commonly used RAID10/RAID6 for database/virtualization; RAID6/RAID10 or distributed EC is recommended for 4TB+ disks.
- Two must-memorize corrections:
- **RAID ≠ Backup**: RAID can prevent hardware failure, but **accidental deletion, logical damage, viruses, computer room fires** RAID cannot prevent anything - errors in RAID will also be "perfectly" synchronized to all disks.
- **The most dangerous period is during reconstruction**: Reconstruction requires reading all disks for verification calculations. Large-capacity disks may take dozens of hours. During this period, as long as one more disk is damaged (RAID 5 will collapse directly), hot spare disks and RAID 6 are needed.
- The role of BBU (Battery Backup Unit): After the write cache is accelerated, the data in the cache will be lost once the power is cut off. The BBU allows you to flush the cache back to the disk when the power is lost - **If you configure the write cache, you must confirm the BBU status**.
- **Cloud/distributed storage**: three copies (strong consistency, cost 3x), erasure code EC (save space, recovery consumes IO); HDFS/object storage.
- The trade-off between three copies vs EC: **Three copies have fast recovery and good reading performance, but the space cost is 3 times; EC saves space (low cost), but reconstruction and recovery require reading multiple shards and high IO overhead**. Therefore, three copies are commonly used for hot data, and EC is commonly used for cold data/archives.

<a id="s47"></a>
### 8.5 Database High Availability (only if you can explain the solution)

> **One sentence answer (say this first)**: The common routine for database high availability is "**Multiple copies + automatic master selection + VIP/DNS drift + read-write separation**", and then add backup and recovery drills. MySQL has master-slave/MHA/MGR, PostgreSQL has streaming replication + Patroni, Oracle has Data Guard/RAC, and openGauss has master-slave + DCF.

- **MySQL**: Master-slave replication (binlog → relay log; asynchronous/semi-synchronous) → read-write separation (ProxySQL/MyCat/ShardingSphere/application layer); **MHA** (automatic failover + VIP drift); **MGR (group replication)** (Paxos majority, single master/multi-master, MySQL Shell InnoDB Cluster + Router automatic master selection); **InnoDB Cluster**; dual master + Keepalived/VRRP; backup (mysqldump/XtraBackup full backup + additional backup), monitoring replication delay/master-slave consistency.
- Evolutionary context (this is the best line to talk about in interviews): **Master-slave replication (manual switching) → MHA (automatic switching + VIP drift) → MGR (majority selects the master, does not rely on external components) → InnoDB Cluster (+ Router automatically selects the master, out-of-the-box)**. Each generation solves the previous generation's problems of "who will choose the master and whether data will be lost when switching?"
- Asynchronous vs semi-synchronous: Asynchronous = the main library returns as soon as it is written (**the last unsynchronized data may be lost**); semi-synchronous = the main library waits for at least one slave library to confirm receipt of the binlog before returning (**safer but increases the write delay**). This is the essence of the "RPO" difference.
- **PostgreSQL**: Streaming replication (WAL) + synchronous/asynchronous; Patroni + etcd/Consul automatically selects the master; **Highly available connection pool**.
- Key point: Patroni uses etcd/Consul to implement distributed consistent master selection (the same idea as MGR's Paxos, but external), so the application connection must be configured with a high-availability connection pool/VIP to automatically connect to the new master after the master switch.
- **openGauss**: active and standby/one active and multiple standbys + DCF (distributed consistency) automatic active selection; cm cluster management.
- **Oracle**: Data Guard primary and secondary (physical/logical), RAC (shared storage Active-Active), GoldenGate.
- The difference between RAC vs Data Guard: **RAC is the simultaneous service of multiple instances of the same data (shared storage, Active-Active, solving single instance failure and expansion)**; **Data Guard is two copies of primary and backup data (off-site disaster recovery, physical/logical standby database)**. One is "dual active in the same city" and the other is "remote disaster recovery". The two are usually superimposed.
- **Common means**: multiple copies/multiple availability zones, automatic master selection + VIP/DNS drift, read-write separation, connection pool/load balancing, backup and recovery drills, sub-databases and tables, fan-out/caching (Redis).
- The most easily questioned point: **"Why do you still need VIP/DNS drift when there is a master and slave?"** - Because the application is configured with the master database address, the master database IP changes after the master switch; without VIP or DNS switching, the application will always connect to the old address, and database high availability is in vain.
- Another must-answer question: **"Have you done a recovery drill for backup?"** - A backup that has not been verified means that there is no backup, because it is only when something happens that the backup file is discovered to be damaged or the recovery process is blocked.

<a id="s48"></a>
### 8.6 CDN / IDC site selection / global multi-machine room architecture and monitoring ★★

> **Answer in one sentence (say this first)**: There are seven things to consider when choosing a CDN - **Proximity to users, network resources, back-to-origin links, costs, compliance licenses, computer room quality, operability and maintainability**; the multinational multi-computer room architecture is based on "core hub POP + dual-core mutual backup + multi-operator multi-routing + compliance + hybrid cloud back-to-origin + 7×24 Hierarchical operation and maintenance" is implemented; monitoring relies on a five-layer closed loop of "collection (SNMP/Telemetry/NetFlow/Syslog/active dialing and testing) → platform → centralized + hierarchical duty → indicators → alarm management".

- **CDN point selection dimensions**:
① **Close to users** (densely populated cities, ISP aggregation/access layer, large customers/download/video hotspot areas); ② **Network resources** (multi-line access, local IXP, operator interconnection, international exit/submarine cable landing station, low hop count to the backbone network); ③ **Back-to-origin link** (dedicated line and bandwidth to the origin station/center/object storage, return-to-origin rate/controllable return-to-origin delay); ④ **Cost** (bandwidth unit price, cabinet rental, electricity price, manpower, tax); ⑤ **Compliance/License** (IDC/ISP license, data compliance, content compliance); ⑥ **Computer room quality** (Tier level/power redundancy/network redundancy/air conditioning/firefighting/security/altitude typhoon, flood and earthquake); ⑦ **Operation and maintenance** (remote operation and maintenance/local presence/supplier SLA/capacity expansion margin).
- Answering skills: Don’t memorize the seven dimensions in order, follow the link "User Side → Network Side → Origin Side → Money → Compliance → Computer Room → Operation and Maintenance"**, the logic will be smooth and not easy to miss.
- The easiest questions to ask are ② and ③: **Having IXP means that you can directly peer with local operators (Peering), bypassing long-distance links**; the back-to-origin link determines "how slow it is when the cache misses", and is also the real reason for the poor quality of many CDNs.
- Get exit/trunk information: local operator/ISP, IXP/PeeringDB, public data (Cloudflare Radar, RIPE Atlas, APNIC/BGP routing table, Telegeography), partners, measured traceroute/dial test.
- Add a sentence about methodology: **Public data looks at "theoretical network quality", actual dial-up tests look at "real user paths"**, both are needed, if one is missing, you will choose the wrong point.
- **IDC's new overseas (Thailand, etc.) dimensions**: network (number of operators, IXP, submarine cable), electricity (dual-way mains power/electricity price/stability/UPS/diesel generation), disasters (floods/typhoons/earthquakes/sea level/geology), policies and regulations (foreign investment/licenses/data localization/land/construction approvals/taxes/customs clearance), costs, talent markets, transportation and logistics/airports, customers and ecology (cloud on-ramp, large customers), scalability, security/fire protection, climate impact on cooling/PUE.
- The main line of memory: **Network → Electricity → Disaster → Policy → Money → People → Ecology → Expansion → Security → Climate**, which is exactly the sequence of the three stages of "whether it can be built, whether it can be stable, and whether it can last."
- Climate is often overlooked but critical: **Perennial high temperatures will significantly increase cooling costs and PUE**, directly affecting the long-term operating costs of the computer room.
- **European Transnational Stability Architecture** (Answer Framework):
1. **Core Hub POP**: Frankfurt (DE-CIX), Amsterdam (AMS-IX), London (LINX), Paris, Dublin, etc.;
2. **Redundancy**: At least 2 core POPs are mutually backup, and edge nodes are dual uplinked to the core (dedicated line/IPLC/MPLS/SD-WAN); each POP ≥2 different operators, different physical routes; multi-line BGP + BFD/probe automatic switching; OVERLAY (IPsec) backup;
3. **Compliance**: GDPR, data classification, cross-border transmission SCC, log retention;
4. **Cloud/Back to Origin**: Hybrid Cloud/Direct Connect/IX Peering;
5. **Operation and Maintenance**: 7×24 centralized NOC + local on-site support, monitoring and testing, SOP, drills, and spare parts.
- The two most critical engineering principles: **"≥2 different operators + different physical routes"** (two lines of the same operator may be in the same pipe, one is disconnected); **"Dual-core POPs are mutually prepared"** (to prevent a single POP from becoming a global single point).
- How to verify "different physical routes": Ask the operator for **optical cable routing map/pipeline information**, or use multi-path detection to cross-verify. Don't just listen to the salesperson saying "dual routing".
- European operators: Vodafone (UK/Germany/Italy/Spain/Portugal/Ireland, etc.), DT (Deutsche Telekom/T-Mobile), Orange, Telefónica/O2, TIM, Proximus, KPN, Swisscom; fixed network Openreach in various countries; MVNO network rental model; good urban coverage, weak in remote mountainous areas; multinational licenses/local cooperation are required.
- **Global multi-machine room monitoring and operation system**:
- **Collection**: SNMP/Telemetry (gRPC), NetFlow/sFlow, Syslog, **Active dial test** (global probe ICMP/TCP/HTTP/DNS/multicast synthetic monitoring), switch/temperature and humidity/power dynamic loop, cloud monitoring API;
- Why emphasize active dialing and testing: SNMP/Telemetry can only tell you "the device itself says it is good". **Whether the user can actually access it depends on dialing and testing** (the scenario where the device does not alarm but the link has been bypassed is very common).
- **Platform**: Prometheus+Grafana+Alertmanager, Zabbix, ELK, NMS/CMDB/configuration backup, springboard;
- Intuitive division of labor: **Indicator monitoring (Prometheus/Zabbix) → Alert (Alertmanager) → Log (ELK) → Assets and configuration (CMDB/configuration backup) → Operation and maintenance portal (springboard)**, each layer is responsible for one thing.
- **Centralization + Classification**: Headquarters NOC 7×24 duty, regional/local duty, alarm classification (P0–P4), escalation matrix, SOP/runbook, work order/review (Postmortem), change management (ITIL), drill;
- Why classification is necessary: ​​**If all alarms are of the same level, the on-duty personnel can only rely on "whoever rings first", and will inevitably miss the real major fault**. For P0 (global network disconnection), you need to call and upgrade immediately. For P4 (single port packet error), you can enter a work order.
- The meaning of postmortem: the goal is not to hold people responsible, but to find out why the problem was not discovered early and why recovery was slow, and to solidify the conclusion into SOP/alarm rules.
- **Indicators**: Device online rate/CPU/memory/temperature/optical power/power fan/port up-down/error packet loss; link bandwidth utilization/latency RTT/jitter/packet loss/availability rate; BGP/OSPF neighbor, number of routes/flapping; service HTTP status code/success rate/latency/first screen/TPS/QPS/DNS resolution delay/TCP connection establishment; CDN Hit rate/return rate; capacity trend/expansion forecast; SLA availability 99.9/99.99%, MTTR/MTTA.
- Divided into four layers: **Device layer (CPU/optical power/packet error) → Link layer (utilization/delay/packet loss) → Routing layer (neighbors/number of routes/flapping) → Business layer (HTTP success rate/first screen/DNS resolution)**. The first two layers are "infrastructure health", and the last two layers are "how are the users really?"
- Optical power and routing flapping are the two indicators that are most easily missed but can provide early warning.
- **Alarm management**: static threshold + dynamic baseline, homologous aggregation/dependency suppression/silent window, root cause correlation, noise reduction.
- Why governance is needed: A core switch outage will trigger hundreds or thousands of alarms (all downstream devices will lose contact). If not suppressed, the on-duty personnel will be overwhelmed and the root cause will not be seen. **Dependent suppression = Automatically suppress the alarm of the upstream device when the downstream device loses contact**, leaving only the topmost one.

<a id="s49"></a>
### 8.7 Cloud Network (AWS)★

> **Answer in one sentence (say this first)**: The network skeleton of AWS is **VPC** (subnet + routing table + IGW/NAT), and security relies on two layers: **security group (stateful, instance level, only allowed)** and **NACL (stateless, subnet level, allow + deny)**; externally linked ELB/ALB/NLB does load balancing, Route 53 does DNS, CloudFront does CDN, S3 Do object storage; hybrid cloud uses Direct Connect + VPN backup.

- **AWS**: **EC2** (VM/Instance Type/AMI/Security Group/Elastic IP), **VPC** (Subnet public/private, Route Table, **IGW**, **NAT Gateway**, VPC Peering/Transit Gateway, VPC Endpoint, VPN/Direct Connect), **Security Group (Stateful, Default Deny, Allow Rules Only, Instance Level)** vs **NACL (Stateless, Subnet Level, Allow+Deny)**, **ELB/ALB/NLB**, **Route 53** (Managed DNS/Health Check/Route Policy), **CloudFront (CDN)**, **S3**, **RDS/Aurora**, **IAM**, **CloudWatch/Flow Logs**.
- Security group vs NACL (must memorize comparison, four sentences):
1. **Status**: The security group has status (outgoing packets and return packets are automatically released); NACL is stateless (return packets must be written separately).
2. **Granularity**: Security group is **instance level**; NACL is **subnet level**.
3. **Action**: The security group **only allows** (default is denied); NACL **allow + deny can be written** (so it is the only one that can explicitly block an IP).
4. **Sequence**: NACL has rule numbers to match in sequence, and the security group is the union of all rules.
- The difference between public/private subnets: the routing table of the public subnet has **IGW** (can directly go out to the public network); the private subnet does not have an IGW, and needs to rely on **NAT Gateway** (placed in the public subnet) to go out of the public network.
- Three types of load balancing notation: **NLB** (four layers, extremely high performance, static IP), **ALB** (seven layers, routing by path/domain name, suitable for the Web), **ELB** (general name/classic type).
- The value of VPC Endpoint: allowing instances in the VPC to access services such as S3 without leaving the public network or going through NAT, which saves traffic fees and is more secure.
- **Cloud network troubleshooting**: VPC Flow Logs → Security Group/NACL → Routing Table/IGW/NAT → Port/Service; multi-AZ high availability; hybrid cloud dedicated line (Direct Connect) + VPN backup.
- Why is the troubleshooting sequence like this: **First check whether the traffic has arrived (Flow Logs confirms the incoming and outgoing packets and accept/reject) → Then look at who blocked it (security group/NACL) → Then look at where to go (routing table/IGW/NAT) → Finally check the service itself (port/process)**. It is the same idea as "capturing packets segment by segment" on physical networks.
- Common conclusion: Flow Logs shows `REJECT` → It is basically the security group or NACL; it shows `ACCEPT` but it doesn’t work → It is probably the routing table/NAT or the service is not listening.
- **Answer truthfully**: Used DigitalOcean VPS (Droplet) + firewall/SSH/public IP; no in-depth use of AWS production; transferable knowledge (TCP/IP, Linux, VPC routing/security group ideas).
- Interview suggestion: Frankly, I have never done production, but I have actively matched the concept of cloud with traditional networks (security group ≈ instance-level stateful ACL, subnet routing table ≈ VRF/segment routing, IGW/NAT ≈ egress NAT device, Flow Logs ≈ traffic logs), which shows that the cost of getting started is very low.

<a id="m9"></a>
## Module 9 Linux Operation and Maintenance Basics ★★★

> **How ​​to use this module**: Don't memorize commands by alphabet, memorize by **scenario** - the interviewer asked "What should I do if the disk is full", not "What is df". Each of the following commands is followed by "what is being checked" and "what is normal to see", which gives a sense of picture.

<a id="s50"></a>
### 9.1 Command map (memorized by scene, not by letter)

| Scene | Command |
|---|---|
| File/Directory | `ls -lha`, `cd`, `pwd`, `mkdir -p`, `cp -r`, `mv`, `rm -rf` (Shen), `touch`, `ln -s`, `stat`, `file` |
| View/Filter | `cat`, `less`, `head`, `tail -f`, `grep -rn`, `wc -l`, `sort -rh`, `uniq -c`, `cut`, `awk`, `sed` |
| Search | `find /path -name "*.log" -size +100M -mtime +7 -exec ls -lh {} \;`, `which/whereis`, `locate` |
| Disk | `df -h`, `df -i`, `du -sh /*`, `du -ah /x` combined with `sort -rh` and `head`, `lsblk`, `fdisk -l`, `mount`, `umount`, `lsof +L1` (deleted but not released) |
| Memory/CPU/Process | `free -h`, `top`/`htop`, `ps -ef`/`ps aux`, `uptime`, `vmstat 1`, `iostat -x 1`, `sar`, `pidstat`, `kill -9`, `nice/renice` |
| Network | `ip a`, `ip r`, `ip neigh`, `ifconfig`, `ping`, `traceroute`/`mtr`, `ss -tlnp`/`netstat -tulnp`, `curl -I`/`wget`, `ssh/scp`, `telnet host port`/`nc -zv`, `tcpdump -i eth0 port 22 -nn`, `ethtool eth0`, `arping`, `dig/nslookup` |
| Users/Permissions | `useradd/usermod/userdel`, `passwd`, `groupadd`, `id`, `who/w/last/lastlog`, `su -`, `visudo`, `chmod`, `chown`, `umask` |
| Service/Log | `systemctl status/start/stop/restart/enable/disable xxx`, `journalctl -u sshd -f`, `/var/log/messages`, `/var/log/secure` (`auth.log` for Ubuntu), `dmesg -T` |
| Software/Compression | `yum/dnf/apt install`, `rpm -qa`, `tar -zcvf/-zxvf`, `zip/unzip`, `gzip` |
| Scheduled tasks/time | `crontab -l/-e`, `/etc/crontab`, `date`, `timedatectl`, `ntpdate/chronyc` |
| System information | `uname -a`, `cat /etc/os-release`, `hostnamectl`, `lscpu`, `lsblk`, `dmidecode`, `ipmitool sdr` |

**A few of the most frequently named combinations, please explain clearly "what you are looking for"**:

- **`tail -f` + `grep -rn`**: `tail -f` is "staring at the tail of the log". When reproducing the problem on site, turn it on, and the error reported at that moment will scroll out on the screen; `grep -rn` is "returning old accounts with the line number", `-r` is the recursive directory, `-n` is given the line number, and relies on it to trace the evidence afterwards.
- **`sort -rh` + `head`**: `-h` recognizes the human-readable unit `1K/10M/2G`, `-r` the big one first - this is the standard posture of "finding who occupies the most space", `du -sh /* | sort -rh | head` can locate a large directory with just one.
- **`ss -tlnp` / `netstat -tulnp`**: See **which doors are opened on this machine** (`-t` TCP, `-u` UDP, `-l` monitoring, `-n` does not do DNS decryption so it is fast, `-p` shows which process accounts for it). Normal situation: all the service ports you started are listening; abnormal situation: the port you want to connect to does not appear at all = the service is not up or not listening on that address.
- **`tcpdump -i eth0 port 22 -nn`**: `-nn` means **don't** translate IP and port into names (otherwise it will get stuck in DNS decryption and look even more messy). Its value is to answer "whether the package has reached this machine" - this is the watershed that distinguishes "network problems" and "local problems".
- **`ethtool eth0`**: Check the network card negotiation result (Speed/Duplex/Link detected). Normally it is `Speed: 1000Mb/s`, `Duplex: Full`, `Link detected: yes`; if you see `Half` or `100Mb/s` and you think it is Gigabit, it means there is a problem with the network cable/module/peer negotiation.
- **`lsof +L1`**: Specifically looking for the occupier of "**The file has been deleted, but the process still holds the handle**". This is the classic answer to "df is full but du cannot be calculated".

<a id="s51"></a>
### 9.2 Permissions

**Answer in one sentence (let’s talk about this first)**: Linux permissions are three things: "**Who can read, who can write, and who can execute**", divided into three categories of people: owner (u), group (g), and others (o)**; when expressed in numbers, r=4, w=2, x=1 add up, and the three most commonly used combinations are `755` (directory/script), `644` (ordinary file), `600` (private key).

- **Numeric method**: r=4, w=2, x=1; `755` (directory, script: rwxr-xr-x), `644` (file: rw-r--r--), `600` (private key: rw-------), `700` (.ssh directory), `750`; `chmod u+x,g-w,o-r file` Symbol method.
- **Why does the directory need to be 755 instead of 644**: The `x` of the directory is not "execution", but "**can it be entered**". Without the directory `x`, you can’t even do `ls` the things in it.
- **Why the private key must be 600**: The SSH client will check the permissions by itself. If it is too wide, it will directly refuse to use it and report `UNPROTECTED PRIVATE KEY FILE` - ​​This is what interviewers like to ask "Why do you have to enter the password when you have a key?"
- **chown/chgrp**: `chown -R user:group /path`; **umask**: Default 022 → Create new file 644, directory 755 (root); ordinary user 002.
- **Intuition**: umask is "**what to deduct from the default permissions**". The default value for files is 666, and the default value for directories is 777. After deducting 022, it becomes 644/755. So umask remembers "bits to be masked", not "bits to be given".
- **Special bits**: **SUID (4)** Execute as the file owner (`/usr/bin/passwd`, ls displays `rws`); **SGID (2)** Inherit the group (new files in the directory inherit the group); **Sticky (1)** Only the owner/root can be deleted (`/tmp`, `rwxrwxrwt`).
- **Why is there SUID**: Ordinary users need to write `/etc/shadow` to change their password, but only root can write that file. SUID allows the "Change Password" program to temporarily work as root - so the owner of `passwd` is `rws`.
- **Sticky's intuition**: `/tmp` is a public directory writable by everyone. Sticky (the last digit is `t`) guarantees that "**only whoever puts things can delete**", otherwise anyone can delete other people's temporary files.
- **sudo**: `visudo` edit `/etc/sudoers` or `/etc/sudoers.d/`, `%wheel ALL=(ALL) ALL`; minimum permissions.
- **Why you must use `visudo`**: It will do syntax checking. If you write a wrong character directly `vi /etc/sudoers`, sudo will be disabled as a whole, and **even root may not be able to use sudo** - this is an easy pitfall.
- **File attributes** (extended): `lsattr/chattr +i` Anti-tampering; ACL `setfacl -m u:user:rw file`, `getfacl`.
- `chattr +i` is "**cruciated**": even root cannot be changed or deleted (you must first `-i`). Classic uses: prevent accidental deletion of key files and prevent logs from being cleared.

<a id="s52"></a>
### 9.3 Disk/Memory/CPU/Hardware Troubleshooting

**Answer in one sentence (say this first)**: When the disk is full, I first distinguish whether it is **space full** or **inode full** (`df -h` vs `df -i`), then look for large directories and large files from top to bottom, and finally don’t forget the **deleted but not released** handles; if the memory/CPU is high, "**look at the proportional positioning type first, and then drill down to the process/thread**".

- **Disk full**: `df -h` (space)/`df -i` (inode) → `du -sh /* | sort -rh` Find a large directory → `find / -xdev -type f -size +500M -exec ls -lh {} \;` Find a large file → `lsof | grep deleted` or `lsof +L1` See the handles that have been deleted and still occupied (restart/truncate release) → Log cleanup (clear `: > file` first and then check logrotate); `/var/log`, /tmp, Docker/overlay, MySQL binlog is common.
- **Why `df` first and then `du`**: `df` is asking "how much is left" in the file system, `du` is "adding up each file one by one". When the two do not match, it means that a file has been deleted but not released, or a mount point has blocked the lower directory-**This difference itself is a clue**.
- **Why does inode also need to be looked at**: Each file occupies an inode regardless of size. Half of the disk space is left but it reports `No space left on device`. It means that there are too many small files and the inodes are used up. `df -i`’s Use% to 100% is this scenario.
- **Why use `: > file` instead of `rm`**: The log is being written by the process. If the file name is deleted, the process is still writing to the old handle, and the space is not released at all. `>` Truncation means clearing the file in place, and the process continues to write the same file, which will take effect immediately**.
- **Write shell cleanup script (safety steps)**: `find LOG_DIR -type f -name "*.log*" -size +100M -mtime +7 -print > /tmp/bigfiles.txt` (list first/manually confirm) → then use `while read` `: > "$f"` or `xargs -r rm -f`; don’t use `rm -rf` to blindly delete; give priority to truncating the log being written.
- **The interviewer will ask "Do you dare to run directly?"**: The answer is no. First `-print` make the list, go through it with human eyes, and then execute the list - **rollable and auditable** are the core values ​​of this script.
- **Memory**: `free -h` See used/available/buff-cache; `top` Sort by M to find the process; OOM see `dmesg | grep -i killed`; `/proc/meminfo`, `ps aux --sort=-%mem | head`.
- **Don't be scared by buff/cache**: Linux will use free memory as page cache. This is "use it for fun and return it anytime." What you really want to look at is **available**, not used. used high but available = healthy.
- **OOM characteristics**: `dmesg` contains `Out of memory: Killed process xxx` - the kernel kills a process (usually the one that takes up the most memory) when there is not enough memory. The performance is often "the service restarts inexplicably".
- **CPU high**: `top` Look at us/sy/wa/si ratio (us user program, sy kernel/soft interrupt, wa IO waiting, si network soft interrupt attack/traffic, id idle); `top -Hp PID` Find threads, `pidstat`, `perf top`, `cat /proc/interrupts`; multi-core use `mpstat -P ALL 1`.
- **The ratio is the direction**: `us` High = The application is doing its own calculations (infinite loop, encryption, compression); `sy` High = The kernel is busy (a large number of system calls, soft interrupts); `wa` High = **In fact, the CPU is waiting for the disk**, don’t optimize the code, look at IO first; `si` Sudden growth often corresponds to **small packet flooding** (network attacks or loops).
- **Why `top -Hp`**: `-H` Expand the thread. For multi-threaded applications like Java, the process level is "400% one process". You have to go down to the thread to find the thread that is really stuck.
- **Disk IO**: `iostat -x 1` See %util, await, svctm, r/s w/s; `iotop` Find the process.
- **What does %util to 100% mean**: This disk (or disk array) has always had IO during the sampling interval and is close to saturation. However, NVMe/SSD will be concurrent, and 100% does not mean running at full bandwidth, so it must be combined with `await` (average waiting time) - `await` The obvious increase is really slow.
- **Hardware View**: `lscpu`/`cat /proc/cpuinfo`; `dmidecode -t memory`; `lsblk`/`fdisk -l`/`smartctl -a /dev/sda`; `lspci | grep -iE 'raid|eth'`; RAID card tool `storcli64 /c0 show` (MegaCli -PDList); network card `ethtool eth0` (Speed/Duplex/Link detected/wrong packet), `ip -s link`; power supply/fan/temperature `ipmitool sdr`, `ipmitool sensor`, `sel list`; `dmesg -T` Check the hardware error (MCE, SATA timeout, link down).
- **The value of out-of-band management**: `ipmitool` Go to BMC, **you can check even if the operating system is dead**. When the machine fails to ping, the BMC can still see the power status, fan speed, temperature and SEL event log - this is the key to determining whether it is "crash or disconnected".

<a id="s53"></a>
### 9.4 Linux network configuration

**Answer in one sentence (say this first)**: There are two sets of IP changes: **temporary** (`ip` command, it will disappear after restarting) and **permanent** (write configuration file or `nmcli`/`netplan`); after the change, you must verify it in the order of "**Network Card → IP → Routing → DNS → Port → Application**".

- **Temporary**: `ip addr add 192.168.1.10/24 dev eth0`, `ip link set eth0 up`, `ip route add default via 192.168.1.1`, `echo "nameserver 8.8.8.8" > /etc/resolv.conf`, `ip addr del ...`.
- **Intuition**: The temporary configuration is to "insert rules into the running kernel" and does not drop to disk. The advantage is that trial and error is risk-free, but the disadvantage is that everything is lost as soon as you restart. For on-site troubleshooting, use it to quickly try it out before deciding whether to write it permanently.
- **permanent**:
- RHEL/CentOS/Rocky: `/etc/sysconfig/network-scripts/ifcfg-eth0` (`BOOTPROTO=static`, `ONBOOT=yes`, `IPADDR/NETMASK/GATEWAY/DNS1`) or **nmcli**: `nmcli con mod eth0 ipv4.addresses 192.168.1.10/24 ipv4.gateway 192.168.1.1 ipv4.dns 8.8.8.8 ipv4.method manual` → `nmcli con up eth0`;
- Note `ONBOOT=yes`: If you do not write it, the network card will not automatically pull up after restarting, and the performance will be "IP is assigned but ping fails after restarting".
- Ubuntu: `/etc/netplan/01-netcfg.yaml` (`addresses: [192.168.1.10/24]`, `routes: - to: default via: 192.168.1.1`, `nameservers`) → `netplan apply`;
- **YAML Pitfalls**: Indentation sensitivity, there must be a space after the colon. If a writing error occurs, an error will not be reported immediately. Instead, `netplan apply` will cause an overall failure or silent failure.
- Debian old version `/etc/network/interfaces`; host name `hostnamectl set-hostname`; `/etc/hosts` static resolution.
- **Verification**: `ip a`, `ip r`, `cat /etc/resolv.conf`, `ping 网关`, `ping 8.8.8.8`, `nslookup/dig`, `ss -tlnp`, `curl -v`, `traceroute`; **`ping IP 通但域名不通`** = DNS issue; **`ping 8.8.8.8 通但 ping 域名慢`** = DNS/Resolution.
- **The verification sequence cannot be messed up**: First `ip a` (is the address present or not) → `ip r` (is there a default route) → `ping 网关` (this network segment is not accessible) → `ping 8.8.8.8` (outgoing network is not accessible) → `dig` (name resolution). **Every failed step will point directly to the next level, no need to guess**.
- The value of `curl -v`: ping only indicates three-layer communication, `curl -v` only goes to the application layer, and can see the HTTP status code, TLS handshake, and redirection, which is closer to "whether the user can use it" than `ping`.
- **Virtual machine network mode**: NAT, bridging, Host-Only, internal network; bridging requires selecting the right physical network card (host WLAN often does not support bridging), NAT mode port forwarding/VirtualBox port forwarding.
- **One sentence distinction**: NAT = the virtual machine can go out behind the host, but cannot come in from the outside; Bridge = the virtual machine and the host are connected to the same network, and the outside can directly access it; Host-Only = can only talk to the host. If you want to SSH the virtual machine from the outside, choose bridge or configure NAT port forwarding.

<a id="s54"></a>
### 9.5 SSH/server cannot log in & ping fails troubleshooting tree (high frequency)

> **How ​​to use this tree**: The question is about "phenomenon", what you have to do is **cut down by layer**. Each level below clearly states "Why check it first" - say this during the interview, and the examiner will know that you are not memorizing orders.

**A. Can ping but cannot log in (22/SSH)**:

**Why check the service first instead of the account**: If the ping is successful, it means that the IP layer, routing, and firewall are all open to ICMP, and the third layer has passed; the remaining problems can only arise from **this machine itself** - whether the door is open (service), whether the guard is there (firewall), whether the key is correct (account), and whether there is a place to stand behind the door (resources).

1. **Service**: `systemctl status sshd`, `ss -tlnp | grep ssh` (Port monitoring? Change port?); Service crashes and restarts.
- What to look for: `ss -tlnp` contains `0.0.0.0:22` (or `*:22`) to be considered normal. Only seeing `127.0.0.1:22` means that it only monitors the local machine and can never be connected to the outside world; the machine whose port has been changed must be checked according to the actual port.
2. **Firewall/Security Group**: local `iptables -L -n -v` / `firewall-cmd --list-all` / `ufw status`; cloud security group/network ACL; host side `tcp_wrappers` `/etc/hosts.deny|allow`.
- Note: ICMP and TCP 22 are two different rules. **pinging does not mean 22 is released**, this is the easiest point to misjudge.
3. **Packet capture confirmation**: The client `tcpdump -i any port 22` or the server captures the packet to see if the SYN arrives and whether there is RST/timeout (SYN arrives but no response = lost in the firewall/rules; no SYN = routing/network).
- **This step is a watershed**: The server cannot catch SYN → The problem lies in the network/peer firewall, don’t bother with sshd; SYN is caught but no SYN-ACK is returned → The local firewall or sshd is not listening; RST is returned → The port is clearly closed.
4. **Account**: `id user` (exists?), `passwd -S user` (locked/expired), `chage -l user`, `/etc/pam.d/system-auth`, `faillock`/`pam_tally2` (locked after multiple failures); shell `/sbin/nologin`; home directory permissions (`chmod 700` owner is correct, `authorized_keys` 600, .ssh 700).
- **Three numbers for key login**: `.ssh` Directory 700, `authorized_keys` 600, the owner must be me. If any of these three errors occur, sshd will **silently ignore** your public key and only write a line `Authentication refused: bad ownership or modes` in the log.
5. **sshd_config**: `PermitRootLogin`, `PasswordAuthentication`, `AllowUsers`, `MaxAuthTries`, `UsePAM`; reload after changing `sshd -t`; SELinux port (`semanage port`)/`setenforce 0` verification.
- `sshd -t` is the **configuration syntax check**, which can only be reloaded after running. Without this step, a spelling mistake can prevent sshd from starting, and you are currently connected via SSH - effectively locking yourself out.
6. **System resources**: `df -h`/`df -i` full (cannot write PAM session/temp file), `free`/`ps` process full (fork upper limit), `cat /proc/sys/kernel/...`, CPU high; `dmesg` OOM.
- **Why does the disk full cause login failure**: Logging in requires establishing a PAM session, writing logs, and placing temporary files. When the disk is full, all of these fail. The symptoms are exactly the same as password errors.
7. **Log**: `/var/log/secure`/`auth.log`, `last`, `lastb`, `journalctl -u sshd`.
- `last` See who has successfully logged in, `lastb` See who is guessing the password - this place will be very lively when it is bombed.
8. Others: Time is not synchronized (affecting Kerberos/certificate), DNS decryption is slow, key format is wrong, connection limit (`MaxStartups`), Fail2ban blocks IP.
- Typical symptoms of **Slow DNS resolution**: The connection takes 20-30 seconds before a password prompt appears. By default, sshd will reversely check the domain name of the visiting IP. Just change it to `UseDNS no` or fix the reverse resolution.

**B. Can’t even ping**:

**Why check from the local machine**: The cause of ping failure may be anywhere in the **source, intermediate, or sink**, but only the **source host** is completely controllable by you and you can definitely get evidence. First rule out the lowest and most common possibility of "I made the wrong match", and then look outside.

1. **This machine**: `ip a` (IP/mask/network card up), `ip r` (default gateway), `ip neigh`/`arping 网关` (whether ARP is parsed, the second layer is unreachable); `ip link` See LOWER_UP.
- What to look for: Wrong mask will lead to "the host in this network segment can be connected, but all the cross-network segments are disabled"; if there is no default route, it can only be connected to this network segment; the gateway in `ip neigh` is `FAILED`/`INCOMPLETE`, which means **there is no communication on the second layer**, and it is useless to continue to check the route.
- `LOWER_UP` means **physical link is in place**. Without it, it’s a problem with the network cable/module/peer port, don’t look at the IP.
2. **Firewall/Security Group**: ICMP is disabled → Use `nc -zv ip 22`/`telnet` to test the port; Cloud Security Group/VPC Routing/NACL.
- Many production environments intentionally disable ping. Therefore, "ping failure" cannot be directly determined as a network failure. TCP port detection and cross-validation must be used.
3. **Link layer**: network card light/speed/duplex (`ethtool`), network cable/optical module/switch port VLAN, virtual machine network mode (no external active access during NAT), aggregation/Bond.
- Switch port VLAN mismatch is a classic reason for "physically normal, IP normal, but no communication": the frame enters the wrong VLAN, which means it goes to another broadcast domain.
4. **Network layer**: `traceroute`/`mtr` Check which hop is disconnected; intermediate routing/ACL/policy routing/asymmetric backhaul; wrong cross-segment gateway/mask; MTU (small packets are passed but large packets are blocked, `ping -f -s 1472`).
- **Asymmetric backhaul**: The outbound journey takes path A, and the return journey takes path B. There is an ACL on B or the stateful firewall does not allow it to pass. The performance is "the connection can be established but the transmission cannot", and one-way packets can be seen in the packet capture.
- **MTU symptoms**: Small packets are passed, `ping -f -s 1472` is blocked (large packets are lost), common in tunnel/VPN/PPPoE scenarios without fragmentation or MSS adjustment.
5. **Peer end**: The target host is down/shutdown/network card down, IP conflict/ARP spoofing, ping is disabled but the port is open (normal phenomenon).
6. **DNS**: Pinging domain name fails but pinging IP works → DNS.

**Remember one sentence**: **"Look at the third layer (IP/routing) for communication, check the application (sshd/PAM/firewall/resources) when logging in, and check the second layer (link/ARP/MTU) for packet loss"**.

<a id="m10"></a>
## Module 10 Python, automated testing and AI ★★☆

<a id="s55"></a>
### 10.1 Python’s capability map in network engineering/testing

| Directions | Commonly used libraries/tools | What can be done |
|---|---|
| SSH login device | `Paramiko` (SSH2 protocol), `Netmiko` (multi-vendor encapsulation), `Scrapli`, `pexpect` | Batch login to deliver configuration, collect `display` echo, save configuration |
| Orchestration and scheduling | `Nornir`, `Ansible` (Python bottom layer), `Fabric` | Concurrency/grouping/pipeline execution |
| Configuration template | `Jinja2` + YAML/CSV/Excel data | Generate standard configuration based on variables |
| Echo analysis | `TextFSM`, `Genie`, `ntc-templates`, regular | Turn echo into a structured dictionary |
| Modern interface | `ncclient` (NETCONF/YANG), `RESTCONF`, `gRPC`, `requests` | Interconnecting controller/cloud API |
| Testing framework | **`pytest`**, `unittest`, `pyATS/Genie`, `RoboFramework` | Parameterized use cases, assertions, fixtures/pre-cleaning, reporting (JUnit/Allure) |
| Streaming/capturing | Tester API (Spirent/Renesas), `scapy`, `socket` | Constructing messages, sending packets, verifying/dataplane |
| Data/System | `pandas`/`numpy`, `psutil`, `subprocess`, `logging`, `paramiko` | Analyze test data, collect system indicators, and adjust external commands |
| Web/Platform | `Flask`/`FastAPI` | Make a simple testing platform/interface |

**How ​​to tell this table into a line (what the interviewer wants to hear most)**:

1. **The bottom layer is "can connect to the device"**: Paramiko is a pure SSH protocol library, you have to write everything yourself; Netmiko encapsulates the prompts, paging, and privileged modes of each manufacturer on it - so **when using Netmiko in a multi-vendor environment**, you only need to change one `device_type`.
2. **After connecting, you must "be able to read the echo"**: The device echo is text that is read to people, `TextFSM`/`Genie` turn it into a dictionary, and then `assert`. This step is the dividing line between "automation" and "script screen recording".
3. **Further up is "batch and orchestration"**: Nornir/Ansible is responsible for concurrency, grouping, and failure retry.
4. **The last step is "verification"**: use `display` assertion on the configuration side, and use tester flow + read statistics assertion on the data side.

**Answer ideas**: First, "I know basic grammar + pandas/numpy and have done data analysis", and then "I use Paramiko/Netmiko to log in to the device in the network direction, pytest organizes use cases, Jinja2 generates configurations, and requests adjusts the API"; **To be honest** I have never independently developed a complete software.

> ⚠️ Supplement: Interviewers often ask "Why not use Ansible". The reasonable answer is - when the device models/commands are very different, and accurate assertions and error codes are required, Python scripts are more controllable; simply batch-delivering similar configurations, Ansible can get started faster.

<a id="s56"></a>
### 10.2 Automated testing framework layering: AW / SAW / use cases

**Answer in one sentence (say this first)**: We divide the script into three layers - **AW is the smallest action building block** (issue a command), **SAW combines multiple AWs into one business step** (build a template and bind it), **The use case script calls SAW step by step and makes assertions**; the advantage is reuse and shielding device differences, at the cost of encapsulation becoming a black box and positioning becoming difficult.

- **AW (Atomic Work, atomic operation)**: The smallest reusable action unit provided by the framework/development, generally encapsulating **one/a group of device operations** (issuing a command or a piece of XML config, querying a status); **has nothing to do with specific test cases and can be reused**.
- Judgment criteria: If it can still be used in another use case, then it is "atomic" enough.
- **SAW (Service Atomic Work, business atomic operation/service step)**: Combine **multiple AWs** into one business-level step according to business processes (such as "Create a traffic template and bind it to a VLAN" and "Establish a LACP aggregation group");
- Its value is that "**How ​​to do this business step**" is decided once by people who understand the features, and people who write use cases don't have to fight every time.
- **Test Case (use case script)**: Python script calls **SAW/AW** according to the test steps, using data-driven parameterization + **Assertion** Expected results → Logging → Cleaning and recovery; get the device connection through the framework interface/fixture.
- **Relationship**: **AW (Building Block) → SAW (Component) → Test Case (Finished Product)**; Benefits of layering: Shielding device command differences, reusability, maintainability, and lowering the threshold for writing use cases; Disadvantages: **Encapsulation is opaque**, script writers are prone to just call features without understanding them, and it is difficult to locate problems.
- **Analogy**: AW is like a screwdriver, SAW is like "an assembled door", use cases are like "an entire house". He only teaches people how to decorate a house but not how to use a screwdriver. If there is a problem with the house, he will just replace the entire door.
- **Script execution flow (QoS speed limit use case)**:
1. Read use case data/specifications (such as 512 template upper limit, CIR 80%);
2. Environment preparation/cleaning up residues (returning to initial state);
- **Why step 2 cannot be omitted**: The configuration that failed in the previous round and was not cleared will cause this round to "pass/fail inexplicably". This is the most common source of false positives in automation.
3. Adjust AW/SAW to gradually deliver the configuration (deliver XML config/CLI), and check the return value at each step;
4. Check the configuration interface (`display` number of objects, parameters) + alarm/board status;
5. Data plane (if needed): adjust the tester and flow → read statistics → compare with expectations (rate/packet loss/delay);
6. Exception/boundary: The 513th object → should return the upper limit error instead of General Error; recover after single board reset/active/standby switchover;
7. Clean and restore the environment; log/report archiving; problematic bills of lading (version, board, step, expected/actual, return value, log).
- **AI-assisted script writing**: AI generates first draft → Manual Review (whether test points are covered, asserted, bounded, cleaned, and standardized) → Debugging → Access Control → Modification → Submit; Frequently Asked Questions: Missing test points/skipped assertions, naming and format inconsistent access control, residual not cleaned, commands/interfaces out of date/illusion, environment differences; **"Skip/regenerate if it cannot be adjusted" is a bad habit** - it will cover up defects; Artificial value: **Define expectations and assertions, understand features, environment coordination, quality control**.
- **What the interviewer wants to hear the most**: Just because the code generated by AI **runs through, it does not mean that it is tested correctly**. Assertions are expressions of "I think it's true," and "I think it's true" can only come from an understanding of characteristics—and this is where people cannot be replaced.

<a id="s57"></a>
### 10.3 The impact of the AI ​​era on network engineers (opinion question)

**Answer in one sentence (say this first)**: AI is now my efficiency tool. It can help me generate configuration templates, write first drafts of scripts, and summarize logs. However, it does not understand the real constraints of the site, and it cannot assume judgment and responsibility for me; so my positioning is "**Use it to improve efficiency, and spend the saved time on principles and troubleshooting**".

- Objective: AI can assist configuration generation/script writing/log analysis/document query/knowledge Q&A, and manufacturers have internal dedicated models; however, multi-vendor heterogeneity, on-site environments, complex fault isolation, solution weighing, and responsibility attribution still require engineers.
- **"Attribution of responsibility" is the toughest reason**: someone needs to sign when something goes wrong. AI cannot bear accidents, and engineers cannot understand.
- Response: **principles + troubleshooting methodologies + automation capabilities + using AI to improve efficiency + business understanding**; treat AI as an "exoskeleton" rather than a "stand-in"; basic repetitive work will be compressed, and people who can define problems/verify results are more valuable.
- **Exoskeleton vs Stand-in**: The exoskeleton amplifies your strength, but you have to exert your own strength and judge the direction by yourself; the stand-in wants to stand there for you - then you are not needed.
- English questions and answers can be prepared according to Module 12.

<a id="s58"></a>
### 10.4 Preparation for actual testing of Python/Linux/AI tools (frequently asked in interviews)

- Prepare 2 small examples that can be explained: ① Use Paramiko/Netmiko to execute `display version` in batches and save the results in files; ② Use `find`/`awk` to count the number of errors in the log; be able to talk about **exception handling, timeout, and concurrency**.
- **Example ① needs three points that can be expanded**: `try/except` Cover each device (**one hang-up cannot bring down the entire batch**); `settimeout` + retry (the device will not wait infinitely when it is busy); use `concurrent.futures` concurrency instead of serial (100 devices will be pressed from 10 minutes to 20 seconds). Answering these three points is a level better than saying "I know Paramiko".
- **Example ②'s `find` + `awk` combination**: `find /var/log -name "*.log" -mtime -1` delimit the range, `awk '/error/{c++} END{print FILENAME, c}'` count file by file - one sentence can tell "which logs reported the most errors yesterday".
- Ability to use tools (truthfully): I usually use AI programming assistants (Claude Code/Codex, etc.) to write scripts/check bugs; during the interview, I emphasized "I will understand it first before submitting it".
- **The sentence "Read first and then submit" is a bonus**: It directly answers the interviewer's concerns about AI dependence - you use it to save typing time, not use it to think for you.
- **Don’t include it in your resume if you don’t know how to do it**: Words such as "CAR/WRR/two-speed three-color barrel" on the resume were overturned by questioning one by one (see module 12).

---

<a id="m11"></a>
## Module 11 Special Network Testing Project ★★★ (Core Testing Post)

<a id="s59"></a>
### 11.1 Testing process and defect management

- **Process**: Requirements analysis → Test plan/test plan → Use case design → Use case review → Environment construction → Smoke/execution → **Defect submission and tracking** → Regression testing → Test report/Qualification review → Online verification; Agile: Requirements → Use cases → Continuous integration (access control/automation).
- **Why is there a "use case review" in the middle**: Review is the last step to **block defects before execution**. Requirement understanding deviations and test point omissions are discovered at this step, and the cost is to change a few lines; they are not discovered until after execution, and the cost is to rerun a round.
- **What is "smoke"**: Before officially running, run the core main process to confirm that the environment is good. **Run away if the environment is blocked, and all you get is invalid data**.
- **Test categories**: Functional testing, specification/boundary testing, exception testing, reliability (stability/switching/reset), performance testing (throughput/latency/packet loss/back-to-back), compatibility (version/board/vendor interoperability), security testing, upgrade/relocation testing.
- **Notation**: First ask "**is the function correct**" (function) → "**where is the limit**" (specification/boundary) → "**what happens if something goes wrong**" (abnormality) → "**how long can it last**" (reliability) → "**how fast does it run**" (performance) → "**is it okay to change the environment**" (compatibility).
- **Defect single element**: title (version + board + phenomenon), priority/severity level (fatal/critical/general/prompt), environment (version, network, TOP+port, License), **steps**, **expected results**, **actual results**, recurrence rate, attachments (logs, packet captures, screenshots, configurations), responsible person, status flow (new → confirm → repair → verify → close/reject/delay).
- **Why you must write "expected result"**: This is the only basis to distinguish "**This is a defect**" from "**This is by design**". There is no expectation, you just reported a phenomenon.
- **Recurrence rate** determines the priority: 100% recurrence must be checked, 5% recurrence must be labeled as "occasional" and have as many logs as possible.
- **Defect rating reference**: fatal (device restart/complete business interruption/data disorder), serious (functional failure/active/standby switchover failure/exceeding packet loss), general (non-core function abnormality/error prompt), prompt (ease of use/documentation).
- **Judgment tips**: Look at the **influence area** and **whether there is a way around it**. The business is completely interrupted and cannot be avoided = fatal; the function is gone but there are alternatives = serious; it is just not easy to use = prompt.
- Defect management tools: Jira, Bugzilla, ZenTao, internal platform (DTS).
- **Test case design method**:
- **Equivalence Class**: valid/invalid equivalence class (reduce use cases);
- Intuition: If the same type of input behaves consistently, just take one representative. It is not necessary to measure every value from 1–100.
- **Boundary values**: minimum value, minimum value -1, maximum value, maximum value +1, 0, empty, overlong (specification test core: 512/513, maximum number of VLANs, maximum aggregation group);
- **Why is the boundary a defect-intensive area**: Whether the programmer writes `if (count < 512)` or `<= 512` will be exposed only if it happens to be on the boundary.
- **Scenario method**: normal main process + abnormal process + interruption recovery;
- **Decision Table/Causation Diagram**: Multiple condition combination (such as VLAN+Trunk+aggregation);
- The value of the judgment table: **Multiple condition combinations will definitely be missed by patting your head**, only by listing them in a table can you exhaust the list.
- **Error speculation method**: illegal parameters, unauthorized commands, repeated configurations, disconnection, restart, concurrency, interleaved upper and lower limits;
- The basis is "**pitfalls that others have stepped on**" and "**the most easily overlooked path in development**", which is an experience-driven supplementary method.
- **State Migration**: Protocol state machine (OSPF/LACP/VRRP state switching);
- The protocol is stateful, and **interrupting it at the moment of state switching** (such as breaking the link during ExStart) is most likely to expose incomplete processing.
- **Orthogonal experiment/combination test**: parameter combination coverage;
- **Performance/Pressure**: Concurrency, long-term stability, full specification, line-speed traffic model.
- **Use case structure**: use case number, title, priority, preset conditions/networking, test steps (data + operations), expected results, actual results, conclusion/cleanup; **executable, repeatable, with clear expectations**.
- **"Repeatable" is the easiest thing to ignore**: The same use case must be run by another person or device, and the same conclusion must be reached. Otherwise it's not a use case, just a record.
- **Complete execution (taking QoS rate limiting as an example)**: Deliver configuration (create traffic template/policy) → Bind port/VLAN → Set up traffic (line speed/overspeed/80% model) → Read tester statistics (forwarding rate/packet loss/delay/jitter) and device statistics (`display qos ... statistics`) → **Compare with expectations (range/tolerance)** → Check alarms/logs/board status → Restore the environment (delete configuration, confirm residual clearing) → record the results.
- **Why read both sides of "Tester + Device"**: The tester is an **independent third-party perspective**, and the device statistics is an **internal perspective**. If the two sides do not match up, it is a clue to the defect (for example, the counter is not cleared, the statistics are missing).

<a id="s60"></a>
### 11.2 QoS full solution (PQ/WRR/CAR/double-speed three-color bucket-the hardest-hit area where resumes are questioned)

> **Answering strategy for this question**: First talk about **business intuition** (why there are categories, why there is a queue, why there is a speed limit), and then use terminology to describe the mechanism accurately. People who only memorize terminology will get stuck once they are asked "Why is it designed like this?" - that is what the interviewer wants to test.

**① What is QoS**: When bandwidth is limited/congested, different services are differentiated according to policies - ensuring low latency and low packet loss for voice/critical services, and limiting low-priority services. Four big pieces:

> **Intuition**: Think of the network as a **one-lane highway**. QoS does three things - **Look at the license plate first to determine who you are** (classification marking), **Limit traffic according to the number of vehicles at the entrance** (supervision/shaping), **Determine who passes first at the intersection** (queue scheduling). The four pieces of content are centered around these three things plus "resource reservation".

1. **Stream classification and marking (Classification & Marking)**
- Identification: ACL (five-tuple), VLAN, ingress interface, DSCP (IP header), 802.1p/CoS (VLAN priority), MQC (**traffic classifier / traffic behavior / traffic policy**, Huawei/H3C; Cisco: class-map / policy-map / service-policy).
- Marking/remarking: DSCP, 802.1p; trust boundary (access layer trusts terminal or remarking).
- Common DSCPs: EF(46) voice, AF41(34) video, AF21(18) data, CS6/CS7 routing protocol, BE(0).
- **Why classify first**: All subsequent queues and speed limits are based on "knowing who this is". **Without classification, QoS is impossible to talk about**.
- **Why there is a "trust boundary"**: Mobile phones and PCs can completely mark DSCP as EF to deceive high priority. Therefore, it is necessary to re-mark it at the **access layer** (the device closest to the terminal) - this is called "untrusting the terminal" and is a standard practice in campus networks.
- **Memory Tips**: **EF is for voice, AF is for business, CS is for network protocol, and BE is the default**; the larger the number, the higher the priority (EF=46, AF41=34, AF21=18).
- **MQC three-piece set**: classifier (who to pick out) → behavior (what to do with them) → policy (tie the first two together); `traffic-policy` only takes effect when tied to the interface. Cisco's class-map / policy-map / service-policy has a one-to-one correspondence.

2. **Traffic Policing/CAR & Shaping**
- **CAR (Committed Access Rate)**: Traffic policing (in/out direction) based on **Token Bucket**, excess **drop or re-mark** (may be downgraded to AF/BE); simple implementation, no caching, packet loss at the ingress; Huawei `car cir 8000 cbs ... pir ...` (under interface/policy behavior).
- **GTS/Shaping**: Excessive **cache queue** (delayed sending, peak clipping), reduces packet loss but increases delay/memory; usually used in the outbound direction.
- Common commands/concepts: CIR (Committed Information Rate), CBS (Committed Burst Size), PIR (Peak Information Rate), PBS (Peak Burst Size), EBS (Excess Burst Size).
- **CAR vs plastic surgery, explain it in one sentence**: **CAR means "throw it away if it exceeds the limit", and plastic surgery means "queue first if it exceeds the limit"**. Therefore, CAR loses a lot of packets but does not introduce delay, which is suitable for card traffic in the incoming direction; shaping does not lose packets but adds delay, and is suitable for peak clipping in the outgoing direction. As long as you say "one loss, one delay" during the interview, half the victory will be won.

3. **Queueing & Scheduling**
- **FIFO**: First in, first out, simple and without isolation.
- The shortcomings are straightforward: **Everyone queues up**, voice and downloads are crowded together, and voice is delayed.
- **PQ (Priority Queue, Strict Priority SP)**: If there are packets in the high-priority queue, they will be scheduled first. Low-priority queues may be hungry** (starve to death); suitable for **voice/signaling** and other delay-sensitive packets.
- **Why dare to use the "starvation" design**: Because voice traffic is usually very small and does not occupy much bandwidth, and the cost of "giving way" is extremely low; but if **the high priority queue is full** (for example, someone marks large traffic as EF), the low priority will be completely cut off - this is a real risk of PQ.
- **WRR (Weighted Round Robin)**: Each queue is scheduled in turn according to weight (the weight represents the share). **Each queue can obtain bandwidth without strict delay guarantee**; suitable for services that can be shared in proportion.
- **Intuition**: Like dividing a cake, the weight 4:2:1 means 4 parts, 2 parts, and 1 part. **Everyone has a share**, but everyone has to wait before it's their turn - so there is no delay guarantee.
- **DRR** (defect polling, quota deduction based on packet size, more fair), **WFQ**, **CBQ**, **HQ**; **SP+WRR**: use SP for voice queue, and WRR for others (mainstream deployment); **WRED** congestion avoidance (random early detection, low priority dropped first, avoid TCP global synchronization).
- **Why WRR is not enough, DRR is introduced**: WRR sends packets according to "rounds", and it is unfair if the packet size is different; DRR deducts the quota according to the number of bytes, and whoever sends more packets will be deducted according to the bandwidth ratio.
- **What WRED solves**: TCP will all slow down when encountering packet loss. If all flows are dropped as soon as congestion occurs, everyone will be slow and fast at the same time (global synchronization), and the link utilization will be very poor. When the queue is not full, WRED randomly drops a bit and drops low priority first, so that each flow can be slowed down in a staggered manner.
- Huawei/H3C configuration: `qos wrr | qos sp` under the interface specifies the queue scheduling method, `qos queue 0 wrr weight 10`, `qos wrr be-weight / af-weight` (specifically based on the device); MQC: classifier → behavior (`queue 0 sp` or `gts` or `gts`/`car`/`remark dscp`) → policy binds the interface `traffic-policy X inbound`; verify `display qos queue statistics interface X`, capture packets and see DSCP/VLAN pri.

4. **Resources/Others**: Bandwidth reservation (LLQ), MPLS QoS (EXP), data center ECN/PFC/ETS, congestion marking.
- **LLQ** can be understood as "**leaving a dedicated channel for voice**": the bandwidth is guaranteed even when there is congestion, which is equivalent to adding upper limit protection to PQ to prevent high priority from starving others to death.

**② CAR / token bucket / three-color mark (must be able to draw pictures and explain clearly) **

- **Token Bucket Model**: Bucket capacity B (bytes); tokens are injected at a rate CIR; tokens need to be taken from the bucket when the packet arrives for processing = packet length:
- Enough in the bucket → **Green** (within commitment, passed);
- Not enough in the bucket → exceeded (red/yellow, discard/remark/lower priority according to policy).
- **Life analogy**: The token bucket is like the ticket machine at the entrance of the scenic spot** - it spits out a fixed number of tickets every minute, and the tickets are stored in the ticket box (the box has an upper limit). Come and collect a ticket. If you have enough tickets, you can enter (green); if you don't have enough tickets, hang "Today's limited capacity" (red/yellow) on the door. **The capacity of the bucket is "how many tickets can be saved"**, which determines how many sudden passenger flows can be accommodated at one time.
- **Single-speed three-color srTCM (RFC 2697)**: two barrels (C barrel CBS, E barrel EBS), rate CIR:
- The message first takes bucket C: enough → **green**;
- If there is not enough, take the E bucket: enough → **yellow**;
- Not enough → **Red**.
- **Note**: The two buckets of srTCM **share a rate** (CIR), but have different capacities (E bucket is larger), so the **peak burst it can release = CBS + EBS**.
- **Double-speed three-color trTCM (RFC 2698)**: two buckets (**C bucket CBS** is injected into CIR, **P bucket PBS** is injected into PIR), **P bucket (peak value) is determined first and then C bucket**:
1. Message length > Available tokens in P bucket → **Red** (exceeds PIR, directly exceeds standard);
2. Otherwise, deduct the P bucket and then look at the C bucket: If there are not enough tokens in the C bucket → **Yellow** (between CIR and PIR, the priority can be lowered/discarded);
3. C bucket is enough → **Green** (≤ CIR, released).
- Formula: **"P first, then C; P is not red enough, C is not yellow enough, both are green enough"** (two-speed three-color);
- Note: Huawei's implementation, when the C bucket is full, excess tokens can flow to the P bucket (add a peak bucket, implement it according to the RFC version/vendor, the interview said "P bucket is injected according to PIR, C bucket is injected according to CIR, first P and then C").
- **Why double speed needs to "judge P first"**: Because the P bucket represents a **hard upper limit**. Let’s look at the upper limit first. If it exceeds the limit, it will go red without even touching the C barrel. This way, logically, "red = must exceed the peak value", which is the cleanest definition.
- **Single speed vs double speed, differentiate in one sentence**: Single speed is "**one rate, two buckets (one with a larger capacity)**", double speed is "**two rates (CIR/PIR), two independently injected buckets**". Therefore, double speed has an additional "peak" dimension, which can express "how fast I allow you to burst".
- **Color representation**: Green = passed within the commitment; yellow = exceeded the standard but did not exceed the peak value (downgraded, allowed to pass); red = seriously exceeded the standard (discarded/remarked).
- **Examination-style question**: "Speed limit 80% (CIR), inject 100% traffic, what is the result?" → Theoretically **about 80% forwarded (green)**, **about 20% judged yellow/red**: If the policy yellow=discard/red=discard, then about 20% is lost, and the forwarding rate ≈ 80%×line speed; in actuality, bucket burst CBS leads to short-term >80% (burst), and long-term average convergence to 80%; **Assert to set a tolerance** (such as ±5%) and indicate the test duration/stability period/traffic model (constant rate vs. burst).
- **This paragraph is a bonus**: Being able to proactively say "**CBS will make the short-term rate exceed 80%**" shows that you really understand token buckets instead of memorizing conclusions. The interviewer asked "Why didn't the packets get lost when streaming first?" and the answer was that the bucket was full of tokens.

**③ QoS speed limit test design (speed limit 80% and hit 100%)**

- **Expected**: CIR = 80% of the interface line speed (such as 1G interface speed limit 800 Mbps), input 1000 Mbps UDP constant flow → forwarding ≤ 800 Mbps + tolerance, packet loss ≈ 200 Mbps; if there are multiple flows/multiple queues, verify that the scheduling weight of each queue is consistent with the high priority (high-optimal delay/packet loss under PQ) 0, low-quality ones are squeezed out).
- **Verification method**: Tester statistics: forwarding rate, packet loss number, delay (min/max/avg/jitter), out-of-order; device: `display qos ... statistics` forwarding/dropping count, queue statistics; packet capture to see if the DSCP/priority mark has been changed (remark).
- **Step**: Clean the environment → Configure classification (match flow) → Behavior (car/speed limit 80%) → Bind interface/inbound direction → Beat the flow (first ramp-up for a short period of time to stabilize → Sampling 60–120 s) → Read statistics → Compare (including tolerance) → Boundary (100% to 80%, 90%, 100%+, 150% overload; burst CBS size) → Recovery.
- **Why ramp-up and 60–120 s sampling are needed**: If the bucket is full in the first few seconds, the rate will be artificially high; if the sampling is too short, the jitter of the statistical counter itself will overwhelm the conclusion. **Stability period + long enough sampling window** are the basic skills of this type of testing.
- **Why use UDP constant flow**: TCP will slow down on its own due to packet loss. The rate you measure is the result of TCP negotiation and not the result of the speed limiter. "Speed ​​limit 80%" will be misjudged as "speed limit does not take effect".
- **Common exception assertions**: No packet loss (configuration does not take effect), packet loss > 20% (rate limit is too strict/mismatching), transfer rate fluctuates greatly (queue/burst), yellow/red policy is inconsistent, low-quality services are completely starved (PQ design is like this but must meet specification expectations).
- **"No packet loss" should be treated as an abnormality**: If the speed limit is 80% and 100% is applied, there is still no packet loss. It is almost certainly because the **policy is not bound to the interface or the classification is not matched** (all traffic goes to the default queue). This is the easiest false pass to miss.

**④ Test dimension (LACP example, other features can be applied)**

- Functions: basic configuration, protocol interaction, state machine, combined scenarios; specifications: maximum instance/group/member/over-specification error; exception: mismatch/parameter inconsistency/broken link/single pass/bit error; reliability: active/standby switchover/board reset/restart/long-term stability; performance: throughput/latency/ECMP sharing uniformity; interoperability: multi-vendor/different versions.
- **Apply method**: When you get any feature, click "**Function → Specifications → Exceptions → Reliability → Performance → Interoperability**" to go through the six drawers, and you will not miss any dimensions. Say these six words during the interview, and the order will come naturally.

**⑤ Defect case (should be able to tell a complete story)**

- **QoS template upper limit 512 returns General Error**: Phenomenon: Creating the 513th QoS template returns a General Error (general error) instead of explicitly "specification reaches the upper limit"; Positioning: non-script problem, compare specifications/return code table to confirm that it is a software error handling defect; processing: report defects (reproduction steps, version, 512th success/513th error comparison, log) → develop and correct error codes → return to 512/513 Rebuild after deletion; Reflection: Boundary value testing should cover upper limit, upper limit +1, error code contract, and resource release**.
- **Why this story is valuable**: It proves three things - you **can distinguish between script problems and product problems**, you **understand that error codes are interface contracts**, and you **can do regression closed loops**. Many candidates can only say "I mentioned a bug" but cannot say "why this is a bug and not a design".
- **Don't miss out on "Resource Release"**: After deleting 512, can it be rebuilt to 512? In many implementations, the counter is not cleared and cannot be restored after deletion - this is a complete regression.
- **Another "problem" material**: A new employee configures an automated environment with no documents/no acquaintances. It took 3 days to check the internal website/ask colleagues to group the verification successfully → write all documents for newcomers to reuse; reflect active learning/precipitation.
- **The point** of telling this story is not "I solved it", but "**I turned the solution into something that others can use**" - this is a signal of seniority.

<a id="s61"></a>
### 11.3 Common questions in test job interviews (answers)

- **"How many scripts do you write in a day? Why so few?"**: Tell the truth 1-2 (long use cases, environmental dependencies: single/double OLT, single board/optical module, version bug blocking); improvements: reuse of SAW, parameterization, and parallel application environment in advance.
- **Don't say "less" as "slow"**: Take the initiative to give **reason classification** (the use case itself is long, the environment cannot afford to wait, and is stuck by version bugs) and **your improvement actions**. Admitting that production capacity is low but clarifying the choke points is more credible than reporting a beautiful number.
- **"How to ensure coverage?"**: Specification dismantling test point (configuration surface/forwarding surface/anomaly/boundary/reliability) matrix one by one; review + defect inference and use cases; automated regression + manual exploration.
- **"Defect backtracking and supplementing use cases" is the highlight**: every time a defect occurs, a use case that can catch it is added - this allows the coverage to **automatically grow over time** instead of relying on one review.
- **"How does the debugging script determine the environment/device/script problem?"**: Look at the return code/error message → Check the device log (logbuffer/alarm) → Compare the expectations (device not supported/version difference/wrong command) → Minimum recurrence (manual execution of a single command) → Dichotomous isolation steps → Environmental problems (boards/optical modules/connections/topology) vs device bugs vs script parameters; record to documents.
- **A word on methodology**: **Narrow the scope first, then make changes**. Minimum recurrence (typing the same command manually) is the fastest action to eliminate "script suspicion"; then use the dichotomy method to cut dozens of use cases in half and locate the specific step.
- **"What questions have you asked/Are there any hidden bugs?"**: Don't answer "no" - use the error code flaw of 512/513 + another example (the ONT failed to go online because the traffic template was not built; the configuration is lost after restarting and needs to be reset/cleaned up) to show sensitivity.
- **Common characteristics of "hidden bugs"**: Functionality that appears normal** but is exposed when boundaries, abnormal paths, or environmental changes occur. The interviewer asks this question because he wants to see if you have the habit of "not being satisfied with getting through".

---

<a id="m12"></a>
## Module 12: Scenario troubleshooting and comprehensive expression ★★☆

<a id="s62"></a>
### 12.1 Troubleshooting methodology (the universal skeleton for all "how to troubleshoot" questions)

**Five steps**:

1. **Delimitation and Quantification**: What business/network segment/time period/influence area? Packet loss rate, delay, jitter, throughput, error packet count (**Quantify first before starting**); whether there have been any recent changes/cutovers/new services;
- **Why the first step is "quantification"**: Because "the network is very stuck" is not a problem description. Packet loss of 0.1% and 5% correspond to completely different investigation directions; and **without a baseline, it is impossible to judge whether to recover**.
- **"Have there been any recent changes?" should be asked separately**: Experience shows that most failures are caused by changes. Whatever has been changed, roll it back first.
2. **Layering**: Physical (Optical/Electrical/Module/Port) → Layer 2 (VLAN/MAC/STP/Loop/Aggregation) → Layer 3 (ARP/Routing/Neighbor/Policy) → Bearer/Bandwidth/QoS → Host/Application/DNS;
- **Why from bottom to top**: The lower level is blocked, and the upper level phenomena are all false. **Checking routes when the port is not up is a waste of time**.
3. **Segmentation**: ping/mtr/traceroute hop by hop from source to destination, packet capture or mirroring segment by segment - "**Which hop starts to lose/begins to be blocked**";
- **The value of segmentation**: It changes "There is a problem from end to end" to "There is a problem after the third hop**", and the scope of troubleshooting is reduced by 90%.
4. **Forensic**: `display interface` (packet error/utilization), MAC table/ARP table/routing table, OSPF/BGP neighbor and LSDB, ACL count, CPU/memory/alarm, log, packet capture (tcpdump/Wireshark/device port-mirror);
- **Leave traces for evidence collection**: Both commands and output are saved. Reviewing, writing reports, and aligning with development all depend on it.
5. **Closed loop**: Locate root cause → Stop loss/change → Verify recovery → Review and prevention (change review, monitoring alarm, documentation).
- **"Stop loss takes precedence over positioning"**: When the business is still bleeding, first cut off the traffic/roll back the changes, and then slowly investigate the root cause. Saying this in the interview reflects production awareness.

**Key points of common scenarios**:

- **Jitter/Instability** (see Q78): layering + hardware/optical power/packet errors + loop/MAC drift + routing flap + congestion/QoS packet loss + line packet loss (segmented mtr) + asymmetric routing + application/server; packet capture to see TCP retransmission/out of order.
- **The difference between "jitter" and "blockage"**: Blockage is a qualitative problem, while jitter is an **intermittent** problem - so it relies more on **continuous observation** (mtr long-distance running, interface error packet count trend), and one-time packet capture often cannot be caught.
- **Loop** (see Q79): Broadcast storm + MAC drift + CPU high + port traffic abnormality; `display mac-address`, log TC/MAC drift, shutdown isolation dichotomy; STP/edge port/BPDU protection/storm-control.
- **Four symptoms appearing together are basically a loop**: broadcast storm (abnormal traffic) + MAC drift + high CPU + abnormal port traffic. **MAC drift is the strongest fingerprint** - the same MAC jumps repeatedly between two ports, only loops do this.
- **"shutdown isolation two points"**: Unplug/turn off ports one by one. Turn off one port at a time to see if the CPU and traffic drop. Turning off half of the ports at a time saves time.
- **Hardware troubleshooting** (see Q80): Optical module/optical fiber/optical power/RX/TX, duplex/rate, packet error (CRC/giant/runts), port/board/power supply/fan/temperature, single board reset/active/standby switchover, BMC/SEL; MTU belongs to the protocol layer and is not hardware, but it will be disguised as hardware packet loss.
- **Be sure to say "It will be disguised as hardware packet loss"**: Small packets are passed but large packets are not, or only specific protocols are lost. The symptoms seem like a bad module, but it is actually an MTU/MSS problem. This sentence can directly widen the gap between you and the person who memorized the answer.
- **Old hotel/park network is slow** (see Q81): speed test (wired/wireless, busy/idle), bandwidth/concurrency/speed limit/P2P, wireless interference/channel/AP old/coverage, access to 100M/network cable, loop, DNS/application; countermeasures include "capacity expansion/speed limit/QoS/AP upgrade + 5G frequency band/wired backhaul/authentication/optimized DNS".
- **"Busy and idle comparison" is the first step**: Slow during busy times and fast during idle times = capacity/concurrency issues; slow both busy and idle times = structural bottlenecks (100M access, DNS, egress). This one cut can cut off half of the assumptions.
- **DHCP relay cannot get address** (see 6.1): PC/Access/Relay/Server segment packet capture.
- The core is to **see which segment DHCP Discover stops at** - capture the packet in four segments, the packet will be broken wherever it goes, and the answer will be there.
- **Optical port cannot come up** (see 1.7): Status → Optical power → Transceiver → Module matching → Loopback.
- **Unable to log in/Unable to ping** (see 9.5).
- **OSPF/BGP neighbors cannot get up** (see 3.6/4.7).

<a id="s63"></a>
### 12.2 Project and experience expression (STAR ​​+ three material cards)

- **Structure**: Background (one sentence) → Objectives/My Responsibilities → What was done (technical details 2–3 points) → Results (numbers/validation) → Reflections/Reapions.
- **"Reflection/Harvest" is something that many people miss**. It is also the part that is easiest to be questioned and best reflects growth. Prepare a sentence, such as "This project made me realize that boundary value and error code contracts must be designed in advance."

- **Material A: OSPF multi-area experiment** (EVE-NG, 5 routers, Area0 + NSSA + virtual link + redistribution + distribute-list/route-map filtering + LSA observation + troubleshooting) → reflects protocol understanding; shortcomings: simulator, needs to be supplemented truthfully.
- **Two layers that can be expanded**: ① Why should this area be set to NSSA (to reduce Type-5 flooding); ② Why add route-map filtering during redistribution (to prevent suboptimal paths and loops). When asked "What is the difference between the experiment and the live network?" To be honest, "the simulator does not have real performance and hardware failures" and is more credible.

- **Material B: OLT automated testing (work project)** (Huawei MA5800 OLT, Python + AW/SAW framework, QoS speed limit/traffic template/ETH line/LACP feature script, specification boundary 512, return code assertion, single board reset/active/standby switchover check, defect raising General Error, AI-assisted script + manual control) → embodies real projects + test thinking + scripting capabilities.
- **This is your main material, prepare to speak for 60–90 seconds**. Suggested order: One sentence background (OLT automated testing) → My role (write feature scripts, run use cases, report defects) → 2 technical details (512/513 boundaries and error code assertions; resume inspection after board reset) → Results (defects fixed, regression passed) → Reflection (boundaries and error code contracts must be designed in advance).

- **Material C: Graduation project check-in APP** (Android/Java + Spring Boot + MySQL + Face AI Lab facial recognition/GPS/WiFi/Bluetooth) → Reflects programming basics and full-stack understanding; to be honest, AI assistance, the difficulty lies in face model integration/front-end and back-end joint debugging.
- **Honesty is a strategy, not a sign of weakness**: It is much better to take the initiative to say "AI assisted part of the code, and my core job is model integration and joint debugging" than to be vague and then be questioned and overturned.

- **Principles**: Don’t exaggerate, don’t feel like you’re copying the manuscript; when asked, you can expand on the details in two layers (“Why do you do this?” “What pitfalls did you encounter?” “How to verify”); if you don’t know, just say that you are not familiar with it and share the adjacent knowledge.
- **"Speaking of adjacent knowledge" is an underestimated skill**: If you don't know WRR, just say that you are familiar with PQ and token buckets, and know that WRR is polling by weight - this shows that you can establish connections, not a blank.

<a id="s64"></a>
### 12.3 Non-technical but technology-related high-frequency questions and answers

- **"Why choose network/testing" "Career planning" "Are you able to accept business trips/residence/shifts" "Why did you leave your last employer"**: concise and positive, do not complain about the previous employer; emphasize growth demands (exposure to multi-vendor equipment/learn IE, want to do technical in-depth development/delivery/testing); outsourcing/Party A's experience is truthful.
- **Speakable Speech Skeleton**: * "I chose the testing direction because I like to find out whether something is correct or not - successful configuration delivery does not mean correct function. Verifying this gives me a sense of accomplishment. In terms of career planning, I hope to have a solid test of device characteristics and be able to independently take charge of a module within 1-2 years, while at the same time deepening my automation capabilities."*
- **Reasons for resignation**: Objective expressions such as seeking development/salary/wanting to be exposed to a larger network/commuting, etc., without belittling; sensitive details will be left out in one stroke.
- **Formula**: **affirm the past + objective reasons + face the future**. For example, "In my previous company, I was fully responsible for OLT feature testing. I want to be exposed to more complex networks and more manufacturers' equipment, so I'm looking for this position."
- **"Do you have any more questions?"** (Rhetorical question): Team equipment and business scenarios? Newcomer training/mentor mechanism? What is the subsequent growth path for the position? What is the biggest challenge in this position so far? Avoid asking about salary/overtime right away.
- **"The biggest challenge for this position right now" is the best question**: It not only shows that you are carefully evaluating the fit, but also often reveals the interviewer's true expectations for the position.
- **English**: Prepare a 1-minute self-introduction, 1 STAR challenge story (automation environment construction/troubleshooting/project), common technical words (protocol, route, switch, packet loss, latency, configuration, troubleshooting, automation, test case, defect, root cause); speak slowly, keep sentences short, and dare to speak.
- **Speakable skeleton**: *"I work on network testing. My main project was automating OLT feature tests with Python. I wrote test scripts, checked the results, and reported defects. One challenge was that the environment was not documented, so I built it step by step and wrote a guide for the next person."* After saying this paragraph, it is basically enough.
- **Resume Authenticity**: Resumes modified by AI tools must be checked item by item; **Every noun written on the resume (CAR, WRR, two-speed three-color bucket, QoS, LACP, Python, OSPF experiment) must be able to explain 3 layers** (what/why/how to measure or how to match); delete those you are not familiar with; admit it frankly and express your understanding when asked, do not make it up.
- **"Talking about 3 layers" self-test**: What is it (one sentence definition) → why (what problem is solved) → how to implement it (how to configure/how to test/how to detect faults). If the three questions and answers are not answered, this word should be deleted from the resume.
- **NOC/Duty Scenario** (Apple): Report first, stop losses initially according to SOP, record and leave traces, handover clearly, do not conceal and do not exceed authority; 7×24 shift acceptable; compliance awareness (data does not leave the country, cloud is state-owned in Guizhou and iCloud China operation).
- The **grading point** for on-duty questions is not about technology, but about **process awareness**: reporting, leaving traces, handing over, and not exceeding authority. No matter how strong your technology is, if you don't report it or leave no trace, it means you are unqualified in the on-duty scenario.

<a id="s65"></a>
### 12.4 15-minute self-check list before interview

- [ ] Can draw the "PC1 → Gateway → Routing → PC2" process in 30 seconds, and say that the first message is ARP Request.
- [ ] Can memorize OSPF 7 state sequence + reason for each state to get stuck (Init Single Pass/Authentication; ExStart MTU/Router-ID).
- [ ] Can memorize the origin and function of LSA 1/2/3/4/5/7, NSSA does not filter Type3.
- [ ] Can talk about BGP four messages, six states, IBGP split horizon and RR anti-loop attributes, and the first 8 routing principles.
- [ ] Can distinguish single-arm routing/SVI, PBR/routing policy, ACL/route-map, Access/Trunk/Hybrid.
- [ ] Can support LACP key fields Synchronization, aggregation success conditions, and passive failure on both ends.
- [ ] Can support DHCP DORA + relay giaddr/Option82 + Snooping trusted port.
- [ ] Can talk about QoS composition, PQ vs WRR, trTCM first P then C (P is not enough for red, C is not enough for yellow, both are green enough), 80% speed limit and 100% expected and allowed difference.
- [ ] Can you talk about the capacity and fault tolerance of RAID 0/1/5/6/10; why Spine-Leaf is suitable for east-west and VXLAN VNI 24-bit/UDP 4789.
- [ ] It can be said that the Linux disk is full/inode/deleted and not released, the permissions are 755/644/600, and the login cannot go up the troubleshooting chain.
- [ ] Able to tell 2 STAR projects (OSPF experiment, OLT automated testing) + English challenge stories.
- [ ] Complete word-by-word self-examination of resume: all technical terms can be spoken; those that cannot be deleted or accurately positioned.

> **Only do one thing in the last 3 minutes**: Read the technical terms on your resume one by one, and ask yourself "what is it, why, and how to measure it". It's better to cross out the questions you can't answer now than to be asked questions at the interview site.

<a id="appa"></a>
## Appendix A: 15-minute flashcards before the exam (rhymes + numbers)

| Topic | One sentence that must be memorized |
|---|---|
| Layering | OSI Layer 7/TCP-IP Layer 4; OSPF=IP 89, BGP=TCP 179, RIP=UDP 520, DHCP=UDP 67/68, IGMP=IP 2, VRRP=IP 112, LACP=LACPDU/802.3ad |
| Layer 2 | Source MAC incoming and destination MAC table lookup; unknown unicast flooding in the same VLAN; switch does not change IP/MAC; switch small table ages for 300s |
| Layer 3 | IP unchanged, MAC rewritten hop-by-hop, TTL hop-by-hop -1, longest match, must have a backhaul route, clear the cache of the first message = ARP Request |
| Cross-VLAN | Single-arm routing (router sub-interface + trunk) ≠ SVI/VLANIF (switch layer 3 port) |
| VLAN port | Access receives and sends tags; Trunk only PVID untagged and other tags; Hybrid can be customized |
| MTU | 1500; DF=1 packet loss back to ICMP requires fragmentation; `ping -f -l 1472`; VXLAN +50, GRE +24; OSPF DD does not fragment → MTU inconsistent card ExStart |
| Optical module | Single-mode yellow 9/125, 1310/1550, 10km+; multi-mode orange/aqua/green 50/125, 850nm, 300~400m; troubleshooting: status → optical power → transceiver → matching → loopback |
| OSI network layer protocols | IP, ICMP, OSPF, IS-IS, BGP, IGMP, PIM, VRRP, IPsec, GRE (TCP/UDP is the transport layer!) |
| Routing protocol classification | Distance vector (RIP/EIGRP), link status (OSPF/IS-IS), path vector (BGP); EIGRP=DUAL/private |
| OSPF status | Down→Init→2-Way→ExStart→Exchange→Loading→Full; 2-Way selects DR/BDR, ExStart master-slave, Loading LSR/LSU/LSAck |
| OSPF Troubleshooting | Init=Single Pass/Authentication/Area/Hello Parameters; 2-Way Full Card=DR/Multicast; ExStart/Exchange=MTU/Router-ID; Loading=Packet Loss/LSDB |
| OSPF LSA | 1 router (local area), 2 network (DR, broadcast/NBMA), 3 inter-domain (ABR), 4 ASBR location (ABR), 5 external (ASBR), 7 within NSSA |
| Special area | Stub rejects 4/5; Totally Stub rejects 3 more (except default); NSSA allows Type7; Totally NSSA rejects 3 more; 7→5 See P-bit |
| OSPF mask | anti-mask/wildcard (0 matches 255 ignored); BGP normal mask and requires accurate routing table existence |
| BGP message/status | Open/Keepalive/Update/Notification (no Hello); Idle→Connect→Active→OpenSent→OpenConfirm→Established |
| IBGP | Split horizon; Loopback+update-source/connect-interface; next-hop-self; RR anti-loop=Originator-ID+Cluster-ID |
| BGP routing | PrefVal/Weight > Local_Pref > Local origin > AS_PATH short > Origin(IGP<EGP<?) > MED small > EBGP>IBGP > IGP cost |
| BGP equivalence | Same preorder attributes + same IGP cost + open multipath (maximum load-balancing / maximum-paths + multipath-relax); default is not equivalent (choose one) |
| BGP filtering | ip-prefix + import/export (only 10 entries are accepted from the inbound direction); route-policy attribute change; as-path-filter/community-filter |
| BGP scheduling | Local_Pref controls own outbound direction; MED controls neighbor entrance (only compared with neighbor AS); prepend tells the peer not to choose me; Community marking; PrefVal local |
| Link aggregation | The mode/rate/duplex/VLAN/MTU at both ends are consistent; LACP LACPDU looks at Synchronization; Selected is selected otherwise Unselected; both are passive and unsuccessful |
| VRRP family | VRRP active/standby 224.0.0.18 Virtual MAC 0000-5E00-01xx defaults to preemption; HSRP Active/Standby 224.0.0.2 defaults to no preemption; GLBP AVG+4AVF can load |
| STP | 802.1D configuration BPDU/TCN/TCA/TC (TC triggers MAC rapid aging); RSTP P/A mechanism, Discarding/Learning/Forwarding; edge port + BPDU protection |
| DHCP | Discover/Offer/Request/ACK; UDP 67/68; Relay unicast + giaddr + Option82; Snooping untrusted port loss Offer/ACK |
| Multicast | IGMP (Host-Local Routing, v1/v2/v3, Report/Query/Leave); PIM-SM: RP, (*,G) RPT → (S,G) SPT, RPF check; ping cannot test multicast |
| OLT/PON | OLT central office MA5800; ONU/ONT optical modem; PON=GPON 2.5G/1.25G, XGS-PON 10G; T-CONT/DBA/GEM/service virtual port/VLAN mapping |
| ACL | Huawei basic 2000–2999 source IP only, advanced 3000–3999; Cisco standard 1–99, extended 100–199; Huawei defaults to permit at the end, Cisco implicitly deny any |
| Policy | PBR (data plane routing based on policy, taking precedence over routing table) ≠ Routing policy Route-Policy (control plane filtering/changing attributes) ≠ Static routing (table lookup based on purpose) |
| Security | Security domain Trust/Untrust/DMZ/Local, stateful inspection session table, source/destination NAT, HA/HRP; security device: FW/IPS/IDS/WAF/anti-DDoS/bastion host/log audit/database audit/admission/WAF |
| Spine-Leaf | Leaf fully connected Spine and Leaf are not connected to each other; Layer 3 routing + ECMP; suitable for east-west direction; no STP; VXLAN 24-bit VNI, UDP 4789, EVPN |
| SDN | Control and forwarding separation; three layers of application/control/infrastructure; southbound OpenFlow/NETCONF; SD-Access=LISP+VXLAN+ISE+SGT; SD-WAN multi-link routing+IPsec Overlay |
| MPLS L3VPN | CE/PE/P; VRF, RD, RT (export/import), MP-BGP VPNv4, inner private network label + outer public network label |
| Virtualization | Type1 Bare Metal ESXi/KVM; Type2 Host Workstation/VirtualBox; vSwitch/vMotion/HA/DRS; Network Mode NAT/Bridge/Host-Only |
| RAID | 0=N no redundancy; 1=N/2 capacity 1; 5=N-1 capacity 1; 6=N-2 capacity 2; 10=N/2 good performance; RAID≠ backup |
| Database HA | Master-slave replication/semi-synchronization/read-write separation/MHA/MGR/Paxos/Patroni+etcd/VIP drift |
| Linux commands | df -h / df -i / du -sh / free -h / top / iostat / ss -tlnp / ip a/r / tcpdump / find -size +100M / lsof +L1 |
| Permissions | 755 directory scripts, 644 files, 600 keys, 700 .ssh; chmod/chown/umask 022; SUID/SGID/Sticky |
| Login/Network Troubleshooting | Unable to log in through ping: sshd monitoring→Firewall/Security Group→PAM/Account Lock→sshd_config→Disk Full/inode/Process→Log/Capture; Unable to ping: ip a/r→Gateway ARP→Link/VLAN→tracert→Peer→MTU/DNS |
| Testing | Process (requirements → plan → use case → review → environment → execution → defects → regression → report); method (equivalence class/boundary/scenario/determination table/error speculation/state migration); defect elements (environment/step/expected/actual/log) |
| QoS | Classification Marking (ACL/DSCP/MQC) + Policing CAR/Shaping GTS + Queue PQ (Strict/Starved, Voice)/WRR (Weighted Polling)/SP+WRR + WRED |
| Three-color barrel | srTCM single-speed two-barrel (C/E); trTCM two-speed two-barrel (C/P), first P and then C: P is not red enough, C is not yellow enough, and both are green enough |
| Speed ​​limit assertion | Speed ​​limit 80%, hit 100%: forwarding ≈ 80% ± tolerance, packet loss ≈ 20%; check the tester's forwarding/packet loss/delay/jitter, and device statistics; if there is a CBS burst, stable period sampling is required |
| Project vocabulary | STAR; OSPF experiment + OLT automated testing (AW/SAW, 512/513 General Error defects) + check-in APP; every word in the resume must be able to speak |

> **How ​​to use this card**: First cover the right column with your hand, look only at the topic name in the left column, and dictate it yourself; the stuck row is the last hole to be filled before the exam. Don't read from beginning to end - reading is the "sense of familiarity", silence is the "sense of mastery".

**Why numbers are important (last glance before exam)**

- **Protocol number/port number (89/179/520/67,68/2/112)**: Firewall release strategy and packet capture and filtering all depend on it. If a number is omitted from the ACL, the neighbor will never be able to get up; if the packet capture filter conditions are written incorrectly, "the device did not send the packet" will be misjudged as "the peer did not reply". When asked in an interview, "Can OSPF neighbors be built?", he first asked, "Are there any security devices in the middle that can ignore IP protocol 89?" It immediately seemed like he had on-site experience.
- **MAC Aging 300s**: This is the meaning of the TC (Topology Change) message - to let the switch clear the MAC table in advance, otherwise it will take 300s for services to recover after the topology changes. RSTP uses P/A to suppress convergence to the second level, which is essentially "unequal aging".
- **MTU 1500 with `ping -f -l 1472`**: 1472 = 1500 − 20 (IP headers) − 8 (ICMP headers). This is the fastest ruler for on-site judgment of "whether it is an MTU problem": `-f` Set the DF bit, if it fails and ICMP fragmentation Needed is returned, it means that the MTU of the intermediate link is small.
- **VXLAN +50 / GRE +24**: Tunnel encapsulation will explode the inner 1500. Therefore, "after adding a tunnel, large packet ping fails, but small packet ping works normally" is almost certainly the MTU - this is the pitfall that interviewers love to pursue.
- **OSPF DD is not fragmented**: DD packets are not fragmented, so if the MTU of the interfaces at both ends is inconsistent, it will get stuck in ExStart/Exchange and always stop before Full. Remember this causal chain: MTU inconsistency → ExStart → neighbor cannot get up.
- **Optical modules 9/125 and 50/125, 1310/1550 and 850nm, 10km+ and 300~400m**: Fiber diameter and color are the first line of defense for "whether it can be plugged in correctly"; 850nm attenuates quickly in multi-mode, so it can only run a few hundred meters, while 1310/1550 single-mode can run more than 10km. The checking sequence "Status→Optical Power→Transmitting and Receiving→Matching→Loopback" is the standard answer for interviews.
- **BGP only accepts 10 entries in the inbound direction**: The prefix list is matched one by one by increasing the index. After writing the entries to be released, you must explicitly deny them at the end. Otherwise, it is easy to cause "the things that should be put are not put, and the things that should not be put are leaked in".
- **VRRP 224.0.0.18 + virtual MAC 0000-5E00-01xx; HSRP 224.0.0.2**: The multicast address determines which address is used to determine the primary and secondary addresses when capturing packets, and the virtual MAC determines who is stored in the host ARP table. The difference between default preemption/default non-preemption is the basis for judging "who will come back after the active/standby switchover".
- **LACP Synchronization bit**: If both ends are passive, they will not actively send LACPDU, and the aggregation will never succeed - this is the number one reason why "the configuration looks the same but the aggregation fails".
- **VXLAN 24-bit VNI / UDP 4789**: VNI ​​24-bit is to break the upper limit of VLAN 12-bit (4094); 4789 is a fixed port in the packet capture and release policy.
- **RAID 0/1/5/6/10 = N / N÷2 / N−1 / N−2 / N÷2**: Memorizing numbers is not as good as memorizing "how many disks you can drop and you can still survive": 0 will lose one disk, 5 will lose 1 disk, 6 will lose 2 disks, and 10 will take into account both performance and fault tolerance. **RAID≠Backup** is a must-have correction - RAID protects against hardware failure, but cannot protect against accidental deletion and blackmail.
- **Permissions 755 / 644 / 600 / 700**: `umask 022` decides to create a new file with default 644 and directory with default 755; 600 is only readable and writable by the owner and is used exclusively for private keys; `.ssh` The directory must be 700, otherwise ssh will reject it directly.
- **Speed ​​limit 80%, hit 100% → forwarding ≈ 80%, packet loss ≈ 20%**: An assertion question that must be asked in the test post to test whether you can translate "speed limit" into measurable forwarding/packet loss/delay/jitter numbers.
- **trTCM first P then C (P is not red enough, C is not yellow enough, and both are green enough)**: The judgment order of double speed is a high-frequency trap - not looking at the C barrel first.

---

<a id="appb"></a>
## Appendix B Huawei VRP / Cisco IOS command quick reference comparison

| Features | Huawei VRP | Cisco IOS |
|---|---|---|
| Interface IP | `interface Gi0/0/0` → `ip address 10.0.0.1 255.255.255.252` | `interface Gi0/0` → `ip address 10.0.0.1 255.255.255.252` |
| View interface | `display ip interface brief`, `display interface Gi0/0/0` | `show ip interface brief`, `show interfaces Gi0/0` |
| VLAN | `vlan 10`, `port link-type access/trunk`, `port default vlan 10`, `port trunk allow-pass vlan 10 20` | `vlan 10`, `switchport mode access/trunk`, `switchport access vlan 10`, `switchport trunk allowed vlan 10,20` |
| SVI | `interface Vlanif10` → `ip address ...` | `interface Vlan10` → `ip address ...` |
| Three-layer entrance | `interface Gi0/0/1` → `undo portswitch` → `ip address` | `interface Gi0/0` → `no switchport` → `ip address` |
| Static/default route | `ip route-static 0.0.0.0 0.0.0.0 1.1.1.1` | `ip route 0.0.0.0 0.0.0.0 1.1.1.1` |
| Routing table | `display ip routing-table [protocol ospf]` | `show ip route [ospf]` |
| OSPF | `ospf 1 router-id 1.1.1.1` → `area 0` → `network 10.0.0.0 0.0.0.255` | `router ospf 1` → `router-id 1.1.1.1` → `network 10.0.0.0 0.0.0.255 area 0` |
| OSPF View | `display ospf peer brief/verbose`, `display ospf interface`, `display ospf lsdb`, `display ospf error` | `show ip ospf neighbor`, `show ip ospf interface`, `show ip ospf database` |
| OSPF Special Area | `area 1` → `stub` / `stub no-summary` / `nssa` / `nssa no-summary` | `area 1 stub [no-summary]` / `area 1 nssa [no-summary]` |
| BGP | `bgp 65001` → `peer 10.0.0.2 as-number 65002` → `network 10.1.1.0 24` | `router bgp 65001` → `neighbor 10.0.0.2 remote-as 65002` → `network 10.1.1.0 mask 255.255.255.0` |
| IBGP Loopback | `peer 2.2.2.2 connect-interface LoopBack0` | `neighbor 2.2.2.2 update-source Loopback0` |
| next-hop-self | `peer x next-hop-self` | `neighbor x next-hop-self` |
| Route filtering | `ip ip-prefix P index 10 permit 10.1.0.0 24`, `peer x ip-prefix P import` | `ip prefix-list P permit 10.1.0.0/24`, `neighbor x prefix-list P in` |
| Routing policy | `route-policy RP permit node 10` → `if-match ip-prefix P` → `apply local-preference 200` | `route-map RP permit 10` → `match ip address prefix-list P` → `set local-preference 200` |
| Link Aggregation | `interface Eth-Trunk 1` → `mode lacp-static` → Member `eth-trunk 1` | `interface range Gi0/1-2` → `channel-group 1 mode active` → `interface Port-channel 1` |
| VRRP | `vrrp vrid 1 virtual-ip 192.168.1.254`, `vrrp vrid 1 priority 120` | `vrrp 1 ip 192.168.1.254`, `vrrp 1 priority 120` |
| HSRP/GLBP | Not supported (Huawei's private replacement is VRRP) | `standby 1 ip / priority / preempt`, `glbp 1 ip / priority` |
| STP | `stp mode rstp/mstp`, `stp edged-port enable`, `stp root primary` | `spanning-tree mode rapid-pvst/mst`, `spanning-tree portfast`, `spanning-tree vlan 1 root primary` |
| DHCP Server/Relay | `dhcp enable`, `ip pool P` → `network 192.168.1.0 mask 24` → `gateway-list ...`; Interface `dhcp select global/relay`, `dhcp relay server-ip x` | `ip dhcp pool P` → `network ...` → `default-router ...`; Interface `ip helper-address x` |
| ACL | `acl 3000` → `rule 5 permit ip source 10.0.0.0 0.0.0.255 destination 10.1.1.1 0`；Interface `traffic-filter inbound acl 3000` | `access-list 100 permit ip 10.0.0.0 0.0.0.255 host 10.1.1.1`；Interface `ip access-group 100 in` |
| NAT (outbound) | `acl 2000 rule permit source 192.168.1.0 0.0.0.255` → Outbound interface `nat outbound 2000` | Interface `ip nat inside/outside`, `ip nat inside source list 1 interface Gi0/1 overload` |
| Authentication login | `aaa` → `local-user admin privilege level 15 password irreversible-cipher xxx`; `user-interface vty 0 4` → `authentication-mode aaa`, `protocol inbound ssh`; `stelnet server enable` | `username admin privilege 15 secret xxx`; `line vty 0 4` → `login local`, `transport input ssh`; `aaa new-model` + RADIUS |
| Save configuration | `save` | `write memory` / `copy run start` |
| View configuration | `display current-configuration` / `display saved-configuration` | `show running-config` / `show startup-config` |
| Log/Alarm | `display logbuffer`, `display alarm active`, `display device` | `show logging`, `show facility-alarm status`, `show module` |
| Packet capture/mirror | `port-mirroring` / `mirror to observe-port` | `monitor session 1 source/destination` |
| Optical module | `display transceiver verbose`, `display transceiver diagnosis interface X` | `show interfaces transceiver` / `show interfaces X transceiver detail` |
| Session/Connection | `display tcp status`, `display nat session all` | `show tcp brief`, `show ip nat translations` |
| Clear count | `reset counters interface` | `clear counters` |

**One-sentence shorthand for command usage (grouped by function)**

**Basic and second floor**
- `display ip interface brief` / `show ip interface brief`: The first step in troubleshooting is to see the interface up/down and address clearly on one screen; for the `interface` version, check the wrong packet, negotiate speed and duplex.
- `port link-type` / `switchport mode`: Determine whether the port is access or trunk. If the role is wrong, it means "the port is connected but the VLAN is wrong".
- `port trunk allow-pass` / `switchport trunk allowed`: Release list on trunk. If this item is omitted, only VLAN 1 is placed by default - the most common reason for cross-VLAN communication failure.
- `interface Vlanif10` / `interface Vlan10`: Assign a gateway (SVI) to the VLAN, which is the entrance to Layer 3 switching.
- `undo portswitch` / `no switchport`: Change the layer 2 port to the layer 3 port before assigning an IP. Forget this, an error will be reported directly when assigning IP.
- `mode lacp-static` / `channel-group ... mode active`: Both ends actively send LACPDU to be stable; if one side is on, LACP will be Unselected for a long time.
- `stp edged-port enable` / `portfast`: The port connected to the terminal skips learning and forwards directly to avoid booting for 30 seconds; `root primary` manually sets the root to prevent root bridge drift.
- `display transceiver diagnosis` / `show interfaces X transceiver detail`: Directly read the luminous power of the transmitter and the receiver, and rely on it to determine whether the light is attenuated or the module is defective.
- `port-mirroring` / `monitor session`: Copy the traffic to the observation port and capture the packets without moving the business.
- `reset counters` / `clear counters`: Clear the historical count first, and then look at the increment to know whether it is a "continuous error packet" or "previously left".

**Layer 3 Routing**
- `ip route-static 0.0.0.0 0.0.0.0` / `ip route 0.0.0.0 0.0.0.0`: The default route points to the egress; the lack of a return route is the number one reason for "one-way traffic but no reverse traffic".
- `display ip routing-table [protocol ospf]` / `show ip route [ospf]`: Look at which protocol the route was learned from and its priority, and determine "why it didn't go the way I thought it would."
- `network 10.0.0.0 0.0.0.255`: Note that it is **matching interface** (the interface will be announced if it falls on this network segment), not "declaring a network segment", and it uses anti-mask.
- `display ospf peer brief/verbose`: See which step the neighbor status is stuck at; `display ospf error` directly gives the reason for the negotiation failure (MTU/Authentication/Region/Hello parameters), which is a troubleshooting tool.
- `stub` / `stub no-summary` / `nssa` / `nssa no-summary`: `stub` rejects category 5, `no-summary` also rejects category 3 (leaving only the default), `nssa` replaces category 5 with category 7.
- `peer ... as-number` + `network 10.1.1.0 24`: `network` The announced prefix must exist **exactly** in the routing table, otherwise it will not be announced - this is the most common pitfall of BGP.
- `connect-interface LoopBack0` / `update-source Loopback0`: Using Loopback to establish IBGP neighbors is more stable (it will not be affected if the physical port is down), but the source interface must be specified, otherwise the peer cannot receive or return.
- `next-hop-self`: IBGP does not change the next hop by default. If the border router is not equipped with this option, the next hop of the route received by the peer will be unreachable and will not be preferred.
- `ip ip-prefix` + `import/export` / `prefix-list` + `in/out`: **Control "whether to accept or not"**; `route-policy` / `route-map` **Control "how to change the attributes after accepting"**. This set of differences is almost inevitable.
- `vrrp vrid 1 virtual-ip` + `priority 120`: Configure a virtual gateway and specify the priority. The larger one is the master; HSRP/GLBP is Cisco proprietary, and Huawei can only use VRRP.

**Access, security and operation and maintenance**
- `dhcp enable` + `ip pool` + `dhcp select global/relay`: `global` means using the local address pool, `relay` means broadcasting unicast to the server; Cisco corresponds to `ip helper-address`.
- `acl 3000` + `rule 5 permit ...` + `traffic-filter inbound`: Huawei rules can be inserted with serial numbers, and Cisco rules are matched in writing order; **The default behavior at the end is different (Huawei permit, Cisco implicitly deny any)**, which is the easiest difference to overturn.
- `nat outbound 2000` / `ip nat inside source list 1 interface ... overload`: Match the source address according to ACL and perform conversion on the outgoing interface; Cisco needs to mark the inside/outside direction first.
- `local-user` + `user-interface vty 0 4` + `stelnet server enable`: Three-piece set. `stelnet server enable` is missing, the SSH service is not up, and only telnet can connect.
- `save` / `write memory`: Save the running configuration to disk. If you fail to save after making changes, the device will be lost once you restart it - the worst accident on site.
- `display current-configuration` / `display saved-configuration`: The former is "running" and the latter is "saved". If the two are inconsistent, it means there are changes that have not been saved.
- `display logbuffer` / `display alarm active` / `display device`: Look at historical logs, current alarms, board status, and locate hardware problems based on the third item.
- `display tcp status` / `display nat session all`: The former looks at the TCP connection status (half-open, established), and the latter looks at the NAT translation table to determine whether the session was not established or was lost after it was established.

---

<a id="appc"></a>
## Appendix C: Self-examination form (for ticking)

> **Tick Standard (Third Level)**
> - **[Dictation]**: You must be able to recite the number, status, sequence, and numbers verbatim. If you write one wrong word, it means you don't know how to write it, because the interviewer will ask for details on the spot.
> - **[Explanation]**: You must be able to explain clearly "why it is designed this way" and "what is the difference between the two". If you can memorize nouns but cannot tell cause and effect, you can only get basic points.
> - **[Example]**: It must be able to be linked to your own projects, experiments or troubleshooting sites. What really adds points to the interview is this level.
>
> Usage: For each item, first ask yourself which bracket you belong to, and then use the standards of that bracket to test yourself. Only tick after all three levels have been passed.

**Technical self-examination (you will only pass if you can speak clearly with your eyes closed)**
- [ ] [Default] OSI/TCP-IP layers and protocols (especially which layers OSPF/BGP/DHCP are at)
- [ ] [Default] Private network address/special address/mask and anti-mask
- [ ] [Default] Layer 2 forwarding 5 steps + MAC table fields + unknown unicast processing
- [ ] [Default] Layer 3 forwarding 7 steps (clearing the first message of ARP, return routing, MAC/TTL changes)
- [ ] [Explanation + Example] Difference and configuration of single-arm routing vs SVI
- [ ] [Dictation + Explanation] Access/Trunk/Hybrid + 802.1Q + QinQ
- [ ] [Explanation] MTU/Fragmentation/PMTUD and VXLAN/GRE overhead
- [ ] [Example] Optical module/single-mode multi-mode/optical power troubleshooting
- [ ] [Explanation] IPv4 vs IPv6 (NDP/SLAAC/no broadcast)
- [ ] [Explanation] Comparison of three major categories of routing protocols + EIGRP/IS-IS/OSPF/BGP selection
- [ ] [Default] OSPF configuration template + 7 states + 5 types of packets + troubleshooting matrix
- [ ] [Simplified] LSA 1/2/3/4/5/6/7 + Type2 condition + Type4 function
- [ ] [dictation + explanation] Stub/Totally Stub/NSSA/Totally NSSA + 7→5
- [ ] [Example] OSPF multi-area experiment (virtual link, redistribution, filtering) vocabulary
- [ ] [Default] BGP four messages/six states/configuration template/neighbor table fields
- [ ] [Explanation] EBGP/IBGP six-point difference + RR/alliance/anti-ring attribute
- [ ] [Default] Select 9 routes + equal-cost routing conditions + only allow 10 routes to filter
- [ ] [Example] Local_Pref/MED/prepend/Community/PBR scenario
- [ ] [Default + Example] Link aggregation configuration + LACP field/Selected/consistency condition + test point
- [ ] [Explanation] VRRP/HSRP/GLBP comparison + configuration + track
- [ ] [Explanation + Example] STP/RSTP BPDU type + TC + loop phenomenon and troubleshooting
- [ ] [Explanation] Stacking/M-LAG Purpose and Risks
- [ ] [Diagram + example] DHCP DORA + relay/giaddr/Option82 + Snooping + troubleshooting when the address cannot be obtained
- [ ] [Example] 3A/RADIUS/TACACS+/SSH configuration framework
- [ ] [Deep writing] PoE standard and power
- [ ] [Explanation] IGMP v1/v2/v3 + PIM-DM/SM + (*,G)/(S,G)/RPF + multicast test method
- [ ] [Explanation] OLT/ONU/PON/GPON + business concept
- [ ] [Default writing + explanation] ACL number/rule/placement + route-map difference + PBR/routing policy/static
- [ ] [Explanation] Firewall security domain/policy/session/NAT/HA + security device list + equal protection
- [ ] [Example] Complete steps for server security detection
- [ ] [Explanation] Spine-Leaf + East-West/North-South + Traditional three-layer comparison
- [ ] [Explanation] VXLAN/EVPN/SDN/SD-Access/SD-WAN + MPLS L3VPN
- [ ] [Explanation] Virtualization Type1/2 + vMotion/HA/DRS + network mode
- [ ] [Default] RAID number + hot backup/rebuild/RAID≠backup
- [ ] [Explanation] Database high availability solution (MHA/MGR/Patroni)
- [ ] [Example] CDN/IDC site selection + European architecture + global monitoring indicators
- [ ] [Default writing + example] Linux command map + permissions + disk full/inode/deleted but not released
- [ ] [Example] Linux hardware view + network configuration (nmcli/netplan)
- [ ] [Default] Can’t log in after pinging / Can’t log in through ping Two troubleshooting chains
- [ ] [Example] Python network library + AW/SAW + AI script focuses on the impact of AI on network workers
- [ ] [Standard] Testing process/defect elements/use case design method
- [ ] [Explanation] QoS composition + PQ/WRR/SP+WRR + WRED + CAR/GTS
- [ ] [Dictation + explanation] srTCM/trTCM judgment + 80% speed limit and 100% expectation and assertion
- [ ] [Example] Defect story (512/513 General Error) + difficult case (environment/ONT/residual)
- [ ] [Example] Jitter/loop/hardware/hotel network troubleshooting framework
- [ ] [Example] 2 STAR projects + English challenge story + rhetorical questions

**Expression and Materials**
- [ ] [Must do] Self-check your resume word by word, all technical words can say "what/why/what I have done"
- [ ] [Must Do] Prepare 2–3 rhetorical questions
- [ ] [Must Do] Prepare a 1-minute self-introduction and a 1-minute self-introduction in English
- [ ] [Must do] Understand the target company’s business and position direction (outsourcing customers/manufacturers/cloud factories/testing teams)
- [ ] [Expression] Mentality: If you don’t know how, you can honestly say “I don’t understand this very well. My understanding is...” and tell the adjacent knowledge.
