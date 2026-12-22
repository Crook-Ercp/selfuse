# Quick preparation manual before interview (network engineer/network testing/technical support direction)

> **Compilation date**: 2026-12-20
> **Applicable scenarios**: Quickly review the interview 1-2 hours before the interview; also suitable for review in front of first interview/second interview/HR.
> **Material source**: `D:\面试` Knowledge points that appeared repeatedly in all 20 interviews (network operation and maintenance, network engineer, equipment testing, technical support, after-sales, NOC) + technical tips from 2 exchanges with industry seniors.
> **Importance Mark**: ★★★ = Frequently memorized (asked almost every time) | ★★ = Frequently asked (asked many times) | ★ = Occasionally (just know it)
> **Supporting Document**: "Summary of Interview Questions_2026-12-20.md" - Answers are given according to the questions; this manual is systematically explained based on **knowledge points**, which is suitable for establishing a framework and sprinting for the exam.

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

| Time | What to do | Corresponding chapter |
|---|---|---|
| 0–15 min | Go through the "high-frequency formula + error-prone list" and correct confusing concepts (such as single-arm routing ≠ SVI, BGP without Hello) | Appendix A, "One sentence memory" for each module |
| 15–45 min | Intensive reading ★★★ Module: Forwarding process → OSPF → BGP → Linux → Test/QoS (according to the delivery position) | Modules one to four, nine, and eleven |
| 45–65 min | Scan ★★ Modules: Switching High Availability, DHCP/Multicast/OLT, Security Policy, Data Center/Cloud | Modules 5-8 |
| 65–80 min | Prepare "Project Words + Rhetorical Questions + English STAR" and self-examine your resume word by word (must know how to write it) | Module 12, Appendix C |
| 80–90 min | See only Appendix A Quick Fact Card + Appendix B Command Quick Check, repeat with eyes closed | Appendix A, B |

**One minute positioning (focus according to position)**
- **Network operation and maintenance/after-sales/technical support**: Modules one to seven + module twelve (troubleshooting) + equipment deployment/authentication login/VRRP/optical module.
- **Network equipment testing (Huawei/New H3C testing, automation)**: Module 11 (QoS, use case design, defects) + Module 10 (AW/SAW, AI script) + Module 1/3/4 (the principles are questioned).
- **Data center/cloud/CDN (Baishan Cloud, IDC type)**: Module eight (Spine-Leaf, VXLAN, MPLS, site selection and monitoring) + module one/twelve (troubleshooting ideas).
- **Foreign companies/NOC (Apple, Amazon)**: Module 9 Linux + Module 12 (NOC duty, English STAR, compliance awareness) + Operation and maintenance process (ITIL).

---

<a id="m1"></a>
## Module 1 Network Basics and Forwarding Principles ★★★

<a id="s1"></a>
### 1.1 Layered model: aligning OSI and TCP/IP in one sentence

- **OSI seven layers (bottom-up)**: Physical layer → Data link layer → Network layer → Transport layer → Session layer → Presentation layer → Application layer.
- **TCP/IP four layers**: Network interface layer (physical + link) → Internet layer (IP) → Transport layer (TCP/UDP) → Application layer (session + presentation + application); **Five layers** (physical, link, network, transmission, application) are commonly used in teaching.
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

<a id="s2"></a>
### 1.2 IP address: private network, special address, mask

- **Private addresses (RFC1918, not routable on the public network)**: `10.0.0.0/8`, `172.16.0.0/12` (**172.16–172.31**), `192.168.0.0/16`.
- **Special Addresses**: `127.0.0.0/8` loopback; `169.254.0.0/16` link local (auto-assigned on DHCP failure); `0.0.0.0/8` this network/default route; `224.0.0.0/4` multicast; `240.0.0.0/4` reserved (`255.255.255.255` restricted broadcast); `100.64.0.0/10` carrier CGNAT.
- **Trap**: `172.0.1.1` is a public network address (only 172.16–172.31 is a private network).
- **Mask/Unmask**: Subnet mask 1 means network bit, 0 means host bit; **Unmask (wildcard)** On the contrary, 0 means must match, 255 means ignore; `/24 = 255.255.255.0 = 0.0.0.255`.
- **CIDR/VLSM**: Classless inter-domain routing (route aggregation, such as `192.168.0.0/24 + 192.168.1.0/24 → 192.168.0.0/23`); variable-length subnet mask (different masks for different network segments, saving addresses); number of available hosts = 2^host bits − 2 (network address, broadcast address not available); `/30` = 2 available (commonly used for point-to-point interconnection), `/31` can be used for point-to-point (RFC 3021), `/32` = Host routing/Loopback.

<a id="s3"></a>
### 1.3 Layer 2 forwarding: What exactly does the switch do?

- **Three key tables**: **MAC address table** (MAC + VLAN + outgoing interface + type + aging time), **VLAN table**, **ACL/port security and other policy tables**; the switch also has an **ARP table** (layer 3 switch, used for SVI).
- **Forwarding process (received a frame)**:
1. Verify FCS and discard errors;
2. **Source MAC learning**: Write "source MAC + belonging VLAN + incoming interface" into the MAC table on the **incoming interface** (default aging is 300 s; if the same MAC appears on other interfaces → the update is called **MAC drift**);
3. **Check table**: Press "Destination MAC + VLAN" to check the table;
4. **Forwarding**: hit unicast → forward from the outgoing interface (discard if the outgoing interface = incoming interface); **missed (unknown unicast) → flood within the same VLAN**; **broadcast → flood in the same VLAN**; **multicast → flood in the same VLAN (or forward according to the IGMP Snooping table)**;
5. Remove/strip the 802.1Q **VLAN Tag** (4 bytes, 12-bit VID supports 4094 available VLANs) on the trunk link, and recalculate the FCS. **The switch does not change the IP or MAC. **
- **Whose business is ARP**: "Sending ARP if the MAC cannot be found" is the behavior of the **host or layer 3 interface**, not the switch's handling of unknown unicasts. Host process: determine the same network segment? Direct ARP destination IP in the same network segment; ARP gateway IP in different network segments → encapsulated after MAC.
- **VLAN port type** (Huawei/H3C/Cisco common idea):
| Type | Frame receiving processing | Frame sending processing | Purpose |
  |---|---|---|---|
| **Access** | Tag the frame without tag with PVID tag | Strip the tag and send without tag | Connect to terminal/server |
| **Trunk** | tagged frames are received by tag (within the allow list); untagged frames are PVID tagged | Only **PVID VLAN strips tags (untagged)**, and other VLANs are tagged | Switch interconnection |
| **Hybrid (Huawei/H3C)** | Same as Trunk | Each VLAN can be customized to send tags or untagged | Multiple untagged VLAN scenarios (such as IP phone + PC common port) |
| **QinQ** | Add another layer of carrier VLAN tag (802.1ad) to the outer layer | Peel off the outer layer | Carrier Layer 2 VPN extension |
- **One sentence memory**: **The source MAC is inbound and the destination MAC is inbound; known unicasts are sent according to the table, and unknown unicasts are panned with VLAN; the switch does not move IP and MAC, only VLAN tags. **

<a id="s4"></a>
### 1.4 Layer 3 forwarding: The complete seven steps of PC1 pinging PC2

**Scenario**: PC1 (192.168.1.10/24, gateway 192.168.1.1) accesses PC2 (192.168.2.20/24, gateway 192.168.2.1). The two gateways are on layer 3 switches/routers. **All ARP and MAC caches have been cleared**.

1. **PC1 determines the network segment**: `192.168.1.10/24` and `192.168.2.20` are different network segments → hand it over to the gateway.
2. **ARP Gateway**: ARP cache has no gateway MAC → PC1 sends **ARP Request broadcast** (Who is 192.168.1.1?) → Gateway replies **ARP Reply** → PC1 records the gateway MAC.
- **So the first message after clearing the cache is an ARP request (broadcast), not ICMP. **
3. **PC1 encapsulation and sending**: source IP=PC1, destination IP=PC2, source MAC=PC1, destination MAC=**gateway MAC**; the switch/access device forwards to the gateway according to Layer 2 (SVI/VLANIF interface of Layer 3 switch).
4. **Gateway decapsulation table lookup**: Check that the destination IP is not your own → Check the **routing table** and do the **longest match** → Find the route to 192.168.2.0/24 (direct connection/static/OSPF/BGP) → **TTL minus 1, recalculate the header checksum** → Determine the outgoing interface and next hop (if it is directly connected to PC2, ARP PC2's MAC first; if there is a next hop, ARP next hop).
5. **Re-encapsulation (rewriting the Layer 2 header)**: Source MAC=**Outbound interface MAC**, Destination MAC=**Next hop/PC2 MAC**; **IP remains unchanged (without NAT)**.
6. **Repeat steps 4 and 5 hop by hop**: Each layer 3 device is "unlocking layer 2 → check routing → TTL-1 → rewrite layer 2 header"; the layer 2 switch only checks the MAC table for forwarding and does not move IP/TTL/MAC.
7. **PC2 Return Packet (ICMP Echo Reply)**: PC2 also depends on the gateway (or routing), **return route must be present**: If there is only an outbound route and no return route, it is the classic reason of "the outbound packet can be received, but the return packet is lost → ping fails".

**Memory**: **IP remains unchanged end-to-end; MAC is rewritten hop-by-hop; TTL is reduced by 1 hop-by-hop; the backhaul is symmetrical. ** If there is NAT in the middle: the source/destination IP and port are rewritten on the NAT device and a session table is created, and the return packet is reversely converted according to the session table.

<a id="s5"></a>
### 1.5 Cross-VLAN communication: single-arm routing vs SVI (two concepts that are easy to confuse)

- **Why cross-VLAN routing**: Different VLANs = different broadcast domains, layer 2 isolation, and intercommunication must go through layer 3 forwarding (gateway).
- **Single-arm routing**: A **router** uses **one physical port** to connect to the **switch Trunk**, draw **sub-interfaces** on the router's physical port, and each sub-interface `dot1Q termination vid X` (Cisco: `encapsulation dot1Q X`) + be assigned the VLAN gateway IP + turn on ARP broadcast (`arp broadcast enable`). Data: Host VLAN10 → Trunk with tag 10 → Router sub-interface strips tag → Routing → Re-tags 20 from sub-interface → Switch transfers to VLAN20 host.
- **SVI / VLANIF (layer 3 switch)**: Build a layer 3 interface (Huawei `interface Vlanif 10` + IP; Cisco `interface Vlan 10` + IP; H3C `interface Vlan-interface 10`) directly on the **switch** for each VLAN, and the host gateway points to the respective interface; **direct routing within the switch** completes forwarding between VLANs, and the data does not leave the device.
- **Comparison**: Single-arm routing saves switch layer three capability costs, but single-link bandwidth bottleneck + single point, scattered configuration; SVI wire-speed hardware forwarding, gateway and switching integration, high scalability, is the mainstream of campus/data centers. **Huawei Layer 3 physical port** available `undo portswitch` → Directly configure IP as routing port.
- **Interview Technique**: First explain clearly "Three layers must be used to cross VLAN", then talk about the two implementations, and finally compare bandwidth/performance/scenarios.

<a id="s6"></a>
### 1.6 MTU and Sharding ★★

- **MTU**: The maximum IP packet length that the interface can carry at one time, **Ethernet default is 1500 bytes** (IP layer, excluding 14-byte Ethernet header); the common Layer 2 MTU of the interface is 1518/1522 (including header/label); Jumbo frame Jumbo can reach 9000.
- **What to do if the limit is exceeded**: IPv4 if **DF=1** → Directly discard and return **ICMP requires fragmentation (Type 3, Code 4)** (actually blocked by ACL/firewall is more common); **DF=0** → Router fragmentation (increases delay/amplifies fragmentation loss).
- **Sensitive points of the protocol to MTU**: **OSPF's DD packets are not fragmented** → If the MTU at both ends is inconsistent, it will get stuck in **ExStart/Exchange**; GRE tunnel requires an additional +24 bytes, **VXLAN requires an additional +50 bytes** (outer IP+UDP+VXLAN header), and the overlay network MTU is not enough and "small packets will pass, and large packets will hang"; TCP uses **MSS** negotiation (usually = MTU−40), a small MTU in the middle will cause packet loss/PMTUD black hole.
- **Troubleshooting method**: `display interface X` / `show interface` Check the interface MTU; `ping -f -l 1472 对端` (**-f does not fragment**, 1472+28=1500; if it can be connected, the path MTU ≥1500); `ping -f -l 1473` It should not be connected; change the packet length hop by hop/capture the packet to see the length; OSPF can be used `ospf mtu-enable` to verify the DD MTU or `ignore mtu-check` (Huawei/Cisco corresponding command); Check the requirements after overlay network and encapsulation.

<a id="s7"></a>
### 1.7 Physical layer and optical module/fiber ★★

- **Optical module package**: SFP (1G/622M), SFP+ (10G), SFP28 (25G), QSFP+ (40G), QSFP28 (100G), QSFP-DD (400G); **Dual fiber (one core each for TX/RX)** vs **Single fiber bidirectional BiDi (one core, two different wavelengths, such as 1310/1550 Pairing)**;**Single-mode modules must be equipped with single-mode jumpers, and multi-mode modules must be equipped with multi-mode jumpers**.
- **Single mode vs multimode**:
| Item | Single Mode (SMF) | Multimode (MMF) |
  |---|---|---|
| Core | 9/125 μm | 50/125 or 62.5/125 μm |
| Sheath color | **yellow** | OM1/OM2 orange, OM3/OM4 aqua blue (OM4 also has purple), OM5 green |
| Light source/wavelength | 1310 nm / 1550 nm (DFB/EML) | 850 nm (VCSEL) multi-mode laser |
| Distance | 10 km–80 km+ | OM3 10G 300 m, OM4 10G 400 m, 100G about 100 m |
| Typical scenarios | Park backbone/metropolitan areas/operators | Short-distance interconnection in the computer room |
- **Troubleshooting sequence if the interface cannot come up**: ① `display interface` Check whether the physical up/down, speed/duplex are consistent at both ends, and whether it is shutdown; ② Read **optical power** (`display transceiver verbose` / `show interfaces transceiver`, whether RX is within the sensitivity ~ overload range, RX is weak = attenuation/dirty/bent/distance exceeds the limit, RX is too strong = light attenuation is required); ③ Check **TX/RX Whether the connection is reversed (double fibers need to be crossed), and whether the BiDi wavelengths are paired; ④ The module type/rate/wavelength at both ends matches, and whether it is compatible with the original factory; ⑤ Clean the end face, replace the jumper, and loopback test (`loopback internal`) to distinguish the module/port/link; ⑥ Check the STP blocking/VLAN release/aggregation member status after the optical port is up.
- **Server hardware perspective** (Aibo on the cloud): CPU (channel × core), memory (ECC/channel), hard disk (SATA/SAS/NVMe hot-swappable), RAID card (with cache/BBU), network card (electrical port/optical port 1G/10G/25G/100G, Bond), motherboard PCIe, **BMC/out-of-band management port (iBMC/iDRAC/iLO/IPMI)**, redundant power supply (1+1), fan; see module nine for Linux.

<a id="s8"></a>
### 1.8 IPv4 vs IPv6 ★

- Address 32 bits (dotted decimal) vs **128 bits** (colon hexadecimal, supports `::` zero compression, IPv4 mapping `::ffff:a.b.c.d`).
- IPv6 header is fixed at 40 bytes, **no header checksum, no fragmentation field (fragmentation by the source, using extension header)**, option moved to extension header → router forwarding is simpler.
- IPv6 **No broadcast**, only unicast, multicast (`FF00::/8`), anycast; `2000::/3` global unicast, `FE80::/10` link local, `::1` loopback.
- **SLAAC** (Stateless Address Autoconfiguration): The host sends RS (Route Request), the router returns RA (Route Advertisement, including prefix) → the host generates its own interface ID (EUI-64 or privacy extension) to complete the configuration; **NDP (Neighbor Discovery)** uses NS/NA instead of ARP, and RS/RA instead of route discovery; DHCPv6 can still be used for stateful allocation/DNS.
- Transition: dual stack, tunnel (6to4/ISATAP/GRE), translation (NAT64/DNS64).
- Interview answer: "Length/Header/Address Type/Configuration Method (NDP/SLAAC)/Transition" is enough for each of the five points.

---

<a id="m2"></a>
## Module 2: Overview of Routing Protocols and Static Routing ★★

<a id="s9"></a>
### 2.1 Routing table and routing source

- **Routing table entry elements**: destination network/mask, protocol source, priority (Preference)/administrative distance (AD), metric (Metric), next hop, and outbound interface.
- **Source**: Directly connected (Connected), Static (Static), Dynamic (IGP/EGP); **Longest match first** (/32 host route is the most accurate), compared with the same prefix, the one with the smaller priority is preferred**, compared with the same protocol, the one with the smaller metric value is preferred**, and if the price is equal, load sharing (ECMP).
- **Default priority (Preference / administrative distance AD, the smaller the better)**: Huawei VRP - direct connection 0, OSPF 10 (outside ASE 150), IS-IS 15, static 60, RIP 100, BGP (EBGP/IBGP) 255; Cisco IOS - direct connection 0, static 1, EBGP 20, OSPF 110, IS-IS 115, RIP 120. IBGP 200. When answering the question, state the principle of "direct connection has the highest priority → static/IGP → BGP. Finally, the same prefix should be compared with the priority, and the same protocol should be compared with the measurement." The most common numbers are Cisco caliber.

<a id="s10"></a>
### 2.2 Three types of routing protocols (must memorize and compare)

| Type | Algorithm | What to Know | Representation | Loop Prevention | Features |
|---|---|---|---|---|---|
| **Distance Vector** | Bellman-Ford, informing neighbors "I am distance N from network segment
| **Link status** | Flooding LSA construction **LSDB** → **SPF (Dijkstra)** | Whole network topology | OSPF, IS-IS | Calculate the tree by yourself, naturally loop-free | Fast convergence, divided into regions, consume CPU/memory, suitable for single domain IGP |
| **Path vector** | Carrying **AS_PATH** path list, determined based on policy | Passed AS sequence + attributes | BGP | AS_PATH containing the AS will be discarded; IBGP split horizon | For inter-AS, million routes, super policy, TCP 179 |

- **EIGRP**: Cisco proprietary (partially opened in 2013), **DUAL algorithm**, **Feasible Successor FS** (anti-loop core), composite metrics (bandwidth + delay by default, load/reliability optional), no zone concept but with AS, support for non-equivalent loads; only available for Cisco equipment, not used for multi-vendor networks.
- **IS-IS**: link status, runs directly on Layer 2 (CLNP), has good TLV expansion, is commonly used in operator backbone/very large networks, and is layered (Level-1/Level-2).
- **Multicast Routing (PIM)** does not belong to the unicast routing protocol classification, don’t forget to distinguish it.

<a id="s11"></a>
### 2.3 Selection: Why "Who is better, EIGRP/OSPF/BGP" is a trap question

- Not absolutely easy to use: **EIGRP** is simple and fast but private; **OSPF** is open and mainstream in enterprise networks/DCI Underlay/campus, but LSDB is large and SPF is frequent when the scale is large; **BGP** is slow to converge and configure heavy policies, but is irreplaceable across domains/multi-lines/very large scales; **IS-IS** is the backbone of operators; **Multicast** is a supplementary distribution method.
- **OSPF vs BGP (must memorize three points)**: ① Scale and bearing (LSDB full synchronization + SPF vs incremental update + TCP); ② **Policy capabilities** (BGP attributes Local_Pref/MED/Community/AS_PATH fine scheduling of traffic); ③ **Inter-domain/AS boundary** (OSPF is only within the domain, BGP does inter-AS loop prevention and business relationships).
- **Realistic division of labor**: **IGP opens up the underlying reachability (Loopback interworking), and BGP carries business routing/cross-domain** - the data center uses OSPF/IS-IS/eBGP for the underlay, BGP EVPN for the overlay/service entrance; the operator uses IS-IS + BGP/LDP.

<a id="s12"></a>
### 2.4 Static routing, default routing, return routing

- **Configuration**: Huawei `ip route-static 目的 掩码 下一跳 [preference 值]`; Cisco `ip route 目的 掩码 下一跳 [管理距离]`; Default route `0.0.0.0 0.0.0.0`.
- **There must be a return trip**: The prerequisite for A to be able to ping B is that both routes A→B and B→A exist; "Only the outbound route" is the most common mistake for novices.
- **Floating static route**: Configure a high priority value (low priority) as backup, which will take effect when the main dynamic route fails.
- **How ​​to interconnect three routers/layer 3 switches (high-frequency interview)**: Interface IPs are in the same network segment up → Static write bidirectional routing or OSPF announcement → Verify `display ip routing-table`/`tracert`/ping; **VLAN + VLANIF gateway** needs to be built for the series connection of layer 3 switches, the interconnection port is designated as a VLAN/layer 3 port, and there must be routes on both sides of the network segment of the intermediate device.
- **Troubleshooting**: Check `display ip routing-table 目的IP` hop by hop to check the longest match, whether the next hop is reachable (recursive routing), whether the outbound interface is up, and whether ARP has been learned; when pinging, check where `tracert` is broken.

---

<a id="m3"></a>
## Module 3 OSPF ★★★

<a id="s13"></a>
### 3.1 Basic terminology (must be memorized at the beginning of the interview)

- **Link State Protocol**: Each router floods the LSA describing "who am I connected to and how much is the interface cost". After receiving it, it forms the same **LSDB** and runs **SPF** with itself as the root to calculate the optimal path tree.
- **IP protocol number 89**; multicast **224.0.0.5** (all OSPF routers), **224.0.0.6** (DR/BDR); headers are divided into 5 categories: Hello, DD(DBD), LSR, LSU, LSAck.
- **Router-ID**: Unique identification, manual `router-id x.x.x.x` is preferred, otherwise the largest Loopback address will be automatically taken, and then the largest physical interface address will be taken; conflicts will cause neighbor/SPF exceptions.
- **Area 0 backbone area**; **ABR** (connecting backbone and non-backbone), **ASBR** (introducing external routes), **DR/BDR** (broadcast/NBMA selection, reducing the number of adjacencies, DR has 224.0.0.6 listening rights; the one with the higher priority takes precedence, all are equal. The one with the larger Router-ID wins, **non-preemption**), **DRother**.
- **Cost**: `10^8 / 接口带宽` (the reference bandwidth can be adjusted `bandwidth-reference 10000`); the default is 1 for gigabit and above. Please note that high links are treated equally.
- **hello 10s / dead 40s** (broadcast, P2P), NBMA 30/120; **Neighbor ≠ Adjacency**: Hello interworking is a neighbor; LSDB synchronization to Full is an adjacency (DRother only stops at 2-Way).
- **Network type**: Broadcast, P2P, NBMA, P2MP; Loopback notification /32; can be manually `ospf network-type p2p`.
- **Message verification**: Authentication (plain text/MD5/HMAC-SHA, enabled under area or interface), BFD linkage, `silent-interface` (only send but not receive/do not receive or send).

<a id="s14"></a>
### 3.2 Working process and configuration

**Four stages**: ① Hello neighbor establishment; ② Elect DR/BDR (broadcast network); ③ Flooding LSA and synchronizing LSDB (DD/LSR/LSU/LSAck); ④ SPF calculation → Generate route.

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
**Verify command**
| Purpose | Huawei | Cisco |
|---|---|---|
| Neighbors/Status | `display ospf peer brief` / `display ospf peer verbose` | `show ip ospf neighbor` |
| Interface parameters (Cost/DR/MTU/Timer) | `display ospf interface` | `show ip ospf interface` |
| LSDB | `display ospf lsdb` / `display ospf lsdb router 1.1.1.1` | `show ip ospf database` |
| Routing | `display ospf routing`, `display ip routing-table protocol ospf` | `show ip route ospf` |
| Error Statistics | `display ospf error` | `show ip ospf statistics` |
| Configuration Summary | `display ospf brief` | `show ip ospf` |

**Mask writing method**: OSPF uses **anti-mask** (`network 10.0.0.0 0.0.0.255`, `0.0.0.0` exact match); **BGP uses normal mask and requires accurate routes to exist in the routing table**.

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

- **Type 2 usage conditions**: Only **Broadcast/NBMA** links with DR are sent; **P2P/P2MP links and Loopback are not sent Type 2** (described by Type 1).
- **When is Type 4 needed**: When Type 5 exists and the ASBR is in another area; if it is a router in the area where the ASBR is located (or the ABR itself), use the ASBR bit of Type 1.

<a id="s17"></a>
### 3.5 Special Area: From Stub to Totally NSSA

| Area | Deny LSA | Allow external import | Default route | Configuration points |
|---|---|---|---|---|
| Normal | — | Allowed (Type5) | — | — |
| Stub | 4, 5 | No | ABR automatically delivers Type3 Default `0.0.0.0/0` | All devices in the area are configured with `stub` |
| Totally Stub | 4, 5, **3 (except default)** | No | Same as above | Only ABR with `stub no-summary` |
| NSSA | 4, 5 (**Type7** allowed) | Yes, Type7 in the area | Requires ABR with `nssa default-route-advertise` | All devices with `nssa` |
| Totally NSSA | 4, 5, 3 (except default) | Yes (Type7) | Same as above | ABR with `nssa no-summary` |

- **Type7 → Type5 conversion**: Only Type7 with **P-bit set to 1** is converted by ABR; the conversion is completed by the **Translator** role (default ABR with a larger Router-ID, or configured `translator-always`); FA is retained after conversion; loop prevention relies on DN-bit and the route tag of Type7→Type5.
- **Purpose**: Reduce the pressure on LSDB and SPF, shield external route jitter, and save edge device resources; **NSSA solves the problem of "Stub cannot introduce external routes"**.
- **Common Misunderstanding**: NSSA does not filter Type3; only Totally NSSA filters Type3 (except the default).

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

<a id="s19"></a>
### 3.7 Experiment/Project Talk (OSPF Multi-Area)

- **Material**: EVE-NG 5 Cisco routers; Area 0 + non-backbone area + NSSA; ABR; **virtual-link** traverses non-backbone area 0; ASBR imports external routes (`redistribute`); uses `distribute-list`/`route-map`/ACL to control route publishing and filtering; observe Type 1/2/3/4/5/7 LSA.
- **Highlights and details**: Both ends of the virtual link must be in the same traversal area and be ABR; virtual link cost = internal cost of the traversal area; convert Category 7 to Category 5 in NSSA; filtering must clarify the **direction (in/out) and which device** it falls on; troubleshooting includes "changing the MTU of neighbor card ExStart" and "reversing the filtering direction" and other real pitfalls.
- **Reflection**: The simulator understands the principles, but lacks experience in troubleshooting production of real machines/large networks → Use the words "Honesty + Migration Ability" in Module 12 to make up for it.

<a id="m4"></a>
## Module 4 BGP ★★★

<a id="s20"></a>
### 4.1 Basic concepts

- **AS (Autonomous System)**: Networks in the same administrative domain and unified routing policy; AS number 2 bytes (1–65535, private 64512–65534) or 4 bytes (RFC 6793, private 4200000000–4294967294).
- **EBGP / IBGP**: different AS / same AS. **BGP is a path vector protocol and a policy routing protocol**. It uses **TCP 179** to establish a session and only transmits incremental updates.
- **Four types of messages**: **Open** (version, My AS, Hold Time, BGP Identifier/Router-ID, capability negotiation MP-BGP/Route-Refresh), **Keepalive** (Hold/3, default 60s, Hold 180s), **Update** (Withdrawn Routes + NLRI + Path Attributes), **Notification** (disconnect after error notification); extension: **Route-Refresh**.
- **Six-state machine**: Idle → Connect → Active → OpenSent → OpenConfirm → Established.
- **Stuck in Active**: TCP 179 unreachable (route unreachable/ACL/firewall/not listening); **Stuck OpenSent/OpenConfirm**: AS number mismatch, Router-ID conflict, authentication/BFD problem; **Flash after Established**: routing policy/MTU/session timeout/hardware.
- **FIB/Adj-RIB**: The BGP table contains `*` (valid selection), `>` (optimal); after selection, it is put into the IP routing table/forwarding table.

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

**Verification command**: `display bgp peer [verbose]` (status, AS, Up time, number of prefixes, number of packets sent and received), `display bgp routing-table`, `display bgp routing-table 8.8.8.0`, `display bgp routing-table peer x received-routes` (requires `peer x enable`)/`advertised-routes`, `display bgp routing-table flap-info`; Cisco `show bgp summary`, `show ip bgp 8.8.8.0`, `show ip bgp neighbor x received-routes`.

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
- **RR two anti-loop attributes**: **Originator-ID** (Router-ID of the original originator, receiving a drop containing its own Originator-ID) + **Cluster-ID / Cluster-List** (preventing loops between multiple RR clusters); client (Client) and non-client (Non-Client) rules: Client routes are reflected to all (Client+Non-Client); Non-Client routes are only reflected to Client.
- **Alliance**: The large AS is split into multiple sub-ASs (EBGP style between member ASs, and IBGP internally); what is seen externally is confed-ID; AS_CONFED_SEQUENCE/SET in AS_PATH is only visible within the alliance.
- **Why IBGP default next hop remains unchanged**: To avoid destroying the EBGP boundary next hop; but if the next hop is unreachable by the peer IGP, the route will be invalid, so **next-hop-self** or run IGP to let Loopback interoperate (common: **IGP + loopback to build IBGP**).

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

**Equal-cost routing question (Beijing H3C)**: AS100 receives 8.8.8.0/24 from both AS200 and AS300 → **Equal-cost will not be formed by default** (finally go to IGP cost/Router-ID and other rules to choose one); **To form equivalence**:
- The front attributes are consistent: Local_Pref is manually set to the same, AS_PATH length is 1, Origin is consistent, and MED is not compared across ASs by default (no processing required);
- Adjust IGP Cost to be consistent, or configure to ignore IGP cost comparison;
- Enable multipath: Huawei `maximum load-balancing ebgp` (or `maximum load-balancing`), Cisco `maximum-paths` + **`bgp bestpath as-path multipath-relax`** (allow EBGP multipath with different AS_PATH);
- Confirm that all routes are received (no import filtering).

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

- **BGP filtering direction**: `peer x ip-prefix PPP import` (inbound, only receives specified routes) / `export` (outbound, only sends specified routes); `peer x route-policy RP import`; `peer x as-path-filter AP import`; `peer x community-filter CF export`.
- **Typical question (only permit 10 out of 100)**: Write `ip-prefix ONLY10` (10 permits + implicit rejection at the end), and use neighbor **inbound** `ip-prefix ONLY10 import`; or use `route-policy PASS permit node 10 if-match ip-prefix ONLY10` + neighbor `route-policy PASS import`; use route-policy when attributes/labeling need to be modified. Verification: `display bgp routing-table peer x received-routes` Only saw these 10 items.

<a id="s25"></a>
### 4.6 Traffic scheduling: Local_Pref / MED / AS_PATH / Community / PBR

- **Local_Pref**: **propagated within the AS, with larger values ​​given priority**; set the **inbound** route on the border router → determine which company all devices in the AS go out of the AS → often used for "active operator A, standby B".
- **MED (Metric)**: passed to the **neighboring EBGP** peer AS, with smaller values ​​given priority → **neighbor selection entry**; by default, only comparisons are made between routes from the same neighboring AS; when two different operators send the same prefix, MED does not participate in the comparison (unless always-compare-med).
- **AS_PATH prepend**: Repeat your AS 2-4 times before sending to a neighbor → the peer sees that the path becomes longer → not optimal (control the incoming direction of the peer).
- **Community**: Marking (such as `65001:100`) cooperates with route-policy to implement a unified policy for the entire AS (local preference/blacklist/notify upstream); well-known attributes: `no-export` (not transmitted out of the federation), `no-advertise`, `internet`.
- **PrefVal/Weight**: Only valid locally, the larger one is better, quickly specify the local export.
- **PBR**: The internal network port matches the source/destination and forces the next hop (does not rely on BGP policy and requires track/NQA for failover).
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

**Troubleshooting methods**: `display bgp peer verbose` (State, Last Down reason), `display bgp error`, `ping/telnet 179`, capture packets to see TCP/Open/Notification error codes, `display tcp status`, check ACL/security group, `display logbuffer`.

<a id="s27"></a>
### 4.8 MPLS L3VPN key points (asked twice in the H3C test, ★★)

- Roles: **CE** (customer edge), **PE** (operator edge, customer-facing), **P** (backbone internal transfer only by label).
- **VRF**: Create a virtual routing forwarding table (independent routing table) for each customer on the PE; **RD** (Route Distinguisher) adds a 64-bit prefix to the prefix to form a unique VPNv4 prefix; **RT** (Route Target) controls the **publishing (export)/receiving (import)** of the VPN route to achieve interconnection, Hub-Spoke, and Extranet.
- **MP-BGP**: Address family **VPNv4 (AFI=1 SAFI=128)** transmits VPN routes + private network labels between PEs; runs iBGP (normal RR) between PEs.
- **Label stack**: Inner layer **Private/VPN label** (MP-BGP distribution, identifies VRF on outbound PE), outer layer **Public network label** (LDP/RSVP-TE/SR distribution, PE to PE).
- **Forwarding**: CE sends IP packets → enters PE and checks VRF table → presses VPN label + public network label → P switch forwards according to outer label → outgoing PE pops outer layer and checks VRF according to VPN label → forwards to CE.
- **CE-PE routing**: Static/OSPF (anti-loop: Domain-ID, DN-bit, Sham-link)/EBGP/RIP, redistributed into VRF.
- Troubleshooting: `display bgp vpnv4 all peer`, `display ip routing-table vpn-instance X`, `display mpls lsp`, capture packets and check the two-layer tags.

---

<a id="m5"></a>
## Module 5: Switching, Layer 2 features and high availability ★★

<a id="s28"></a>
### 5.1 Switch deployment configuration list (asked many times)

1. Basics: host name, management VLAN + management IP (VLANIF), default gateway, Console/SSH authentication (AAA local or RADIUS), user level, remote ACL source restriction, and turning off Telnet;
2. Time/log: NTP, time zone, log server, `info-center`/Syslog, log cache;
3. Layer 2: VLAN construction, Access/Trunk division, PVID, edge port/STP root bridge planning, loop protection, and link aggregation;
4. Layer 3: VLANIF gateway, interconnection routing port/OSPF/BGP/static/default routing, backhaul routing, routing policy;
5. High availability: VRRP/HSRP, stacking/M-LAG, dual uplinks, BFD linkage;
6. Security: close idle ports, port security/DAI/DHCP Snooping, SSHv2, disable plain text management, minimize account permissions, and ACL restrict the management plane;
7. Finishing: save (`save`/`write memory`), backup configuration, and baseline check.

<a id="s29"></a>
### 5.2 Link aggregation and LACP

- **Function**: Bandwidth overlay, load sharing (hash: combination of source/destination MAC, IP, port, VLAN, etc.), link redundancy, alternative STP blocking (cross-device aggregation M-LAG/stacking).
- **Mode**: **Manual mode** (no negotiation, forwarding when both ends are up, easy single pass/mismatch); **LACP dynamic mode** (negotiated through LACPDU, **static LACP** Huawei `mode lacp-static`, H3C `link-aggregation mode dynamic`; Cisco `channel-group 1 mode active/passive`).
- **Configuration** (Huawei VRP):
  ```
  interface Eth-Trunk 1
   mode lacp-static
   trunkport Gig0/0/1 to Gig0/0/2
   port link-type trunk / port trunk allow-pass vlan ...
  ```
Cisco: `interface range Gi0/1-2` → `channel-group 1 mode active`; `interface Port-channel 1` allocate services. H3C: `interface Bridge-Aggregation 1` → `link-aggregation mode dynamic`; member mouth `port link-aggregation group 1`.
- **LACP Negotiation Details**:
- **LACPDU**: slow 30 s / fast 1 s; both ends exchange the System ID (priority + MAC), Key, Port ID/Priority, and Port State of **Actor (local)** and **Partner (opposite)**;
- **Port State bit**: Activity (active), Timeout, Aggregation, **Synchronization (synchronization)**, Collecting (receiving), Distributing (sending), Expired, Defaulted;
- **Select the master**: The one with the smaller System ID/priority determines the active party; members select **Selected** according to port priority/port number, and the others **Unselected** (backup);
- **Aggregation success conditions**: The modes of both ends are consistent (cannot both be passive), the rate/duplex is consistent, VLAN/MTU/flow control and other parameters are consistent, and the same pair of devices;
- **Inconsistency**: **Synchronization bit in LACPDU is not set/Partner information does not match** → Port Unselected is not forwarded; `display eth-trunk`/`display lacp statistics`/`show lacp neighbor` is visible Selected/Unselected; **Both ends are passive and negotiation never succeeds**.
- **Test angle**: Functions (Selected/Unselected, bandwidth overlay, even hash sharing), boundaries (maximum number of groups/members, out-of-specification prompts), exceptions (disruption of one member, convergence/packet loss, single pass, LACP packet loss timeout, parameter inconsistency at both ends), reliability (main control/board reset, recovery after device restart, long-term stability), performance (throughput/latency/packet loss).

<a id="s30"></a>
### 5.3 VRRP / HSRP / GLBP

| Item | VRRP | HSRP (Cisco) | GLBP (Cisco) |
|---|---|---|---|
| Roles | Master/Backup (Virtual Router) | Active/Standby | AVG (Gateway) + up to 4 AVFs |
| Standards/Protocols | RFC 3768/5798, IP Protocol 112, Multicast 224.0.0.18 | Private, UDP 1985, 224.0.0.2 | Private, UDP 3222, 224.0.0.102 |
| Virtual MAC | `0000-5E00-01xx` (xx=VRID, hexadecimal) | v1 `0000.0C07.ACxx`; v2 `0000.0C9F.Fxxx` | `0007.B400.xxyy` |
| Default priority | 100 (IP owner 255) | 100 | 100 |
| Preemption | Default preemption (can be turned off) | **Do not preempt by default** (`preempt` enabled) | Default preemption |
| Load sharing | Default active and standby; multiple groups available | Active and standby | **Supported**: round-robin/weighted/host-dependent |
| Timing | Announcement 1 s; Master_Down = 3 × Announcement + skew | Hello 3 s, Hold 10 s | Hello 3 s |
- **Huawei configuration**: `interface Vlanif10` → `vrrp vrid 1 virtual-ip 192.168.10.254` → `vrrp vrid 1 priority 120` → `vrrp vrid 1 preempt-mode timer delay 20` (anti-shock) → `vrrp vrid 1 track interface Gig0/0/1 reduced 30` (uplink interruption downgrades priority); also `vrrp vrid 1 track bfd-session`. Cisco: `vrrp 1 ip ... / hsrp 1 ip ... / glbp 1 ip ...` + `priority / preempt / track`.
- **Key points**: The host gateway fills in the virtual IP; the active and standby forward through the virtual MAC; the uplink failure requires **track** to lower the priority to trigger the switch; VRRP has **authentication** (v2 plaintext/MD5); the active and standby switchover will cause packet loss for a short time, and **BFD linkage** can be used to accelerate detection.

<a id="s31"></a>
### 5.4 STP / RSTP / MSTP and BPDU ★★

- **STP (802.1D)**: Select the root bridge (Bridge ID is small: priority + MAC) → select the root port for each non-root → select the designated port for each link → block the remaining anti-loop; port status Disabled/Blocking/Listening/Learning/Forwarding; timing Hello 2s, Max Age 20s, Forward Delay 15s (convergence 30–50 s).
- **RSTP (802.1w)**: Port role Root/Designated/Alternate/Backup; status only **Discarding/Learning/Forwarding**; **P/A (Proposal/Agreement) mechanism** millisecond to second level convergence; **edge port (edge)** forwarded immediately by the terminal; **RST BPDU** (version 3).
- **MSTP (802.1s)**: Multiple spanning tree instances, VLANs are mapped to instances for load sharing; the region configuration is consistent (domain name, revision number, VLAN mapping).
- **BPDU type three**:
1. **Configuration BPDU (802.1D)**: Sent by the root bridge every 2 seconds; fields include Root ID, Root Path Cost, Bridge ID, Port ID, Message Age, Max Age, Hello, Forward Delay, Flags (including TC/TCA bit).
2. **TCN BPDU (802.1D, type 0x80)**: sent to the root bridge step by step when the status of the non-root bridge port changes; the root bridge returns the configuration BPDU with the **TCA** bit set to confirm; the root bridge then sends the configuration BPDU with the **TC bit** to all ports for Max Age+Forward Delay (35 s), allowing the switch to change the MAC table aging time to Forward Delay (15 s) for rapid refresh.
3. **RST/MST BPDU**: Unified structure, using the **TC bit** in the Flags field to notify topology changes; the switch that receives the TC ** immediately clears (rapidly ages) all MAC table entries** except for the BPDU and edge port received.
- **Protection**: PortFast/edge port (connected to terminal, does not participate in spanning tree), **BPDU protection** (edge ​​port receives BPDU i.e. shutdown/error-down, prevents private connection), **Root Guard** (prevents sub-optimal root grabbing), **Loop Guard (Loop Guard)**, **TCN protection/TC-BPDU speed limit**.
- **Loop phenomenon**: broadcast storm (frame number/CPU surge), MAC drift, abnormal port utilization, packet loss delay, large-scale network outage; processing: check log MAC drift/TC, `display interface` find abnormal traffic port, shut down isolation segment, `display mac-address` locate drift, check STP/edge port/BPDU protection, check error trunk, routing loop troubleshooting `tracert`.
- **Layer 3 routing itself has no loop** (SPF tree), loops mostly come from **Layer 2** or **static/redistribution/PBR mismatch**.

<a id="s32"></a>
### 5.5 Stacking and Virtualization ★

- **Stacking/Virtualization**: Multiple physical devices are logically combined into one (Huawei iStack/CSS, H3C IRF, Cisco StackWise/StackWise Virtual/StackWise; VSS is two); unified management, cross-device link aggregation (M-LAG/cross-chassis Eth-Trunk), device-level redundancy, elimination of STP, and port expansion.
- **M-LAG/Multi-Active**: The control planes of the two devices are independent and the forwarding plane cooperates. One device (virtual MAC/dual-active gateway) is presented to the downstream. It is better isolated than the stack control plane and can be upgraded to a single machine; peer-link/heartbeat and dual-active detection are required.
- **Risk**: Stack split (split brain) → MAD multi-live detection is required; upgrade and restart will affect the entire machine; stack cable/distance restrictions; master control failover.
- **Data center comparison**: In the past ten years, it has evolved from "stacked/STP three-layer architecture" to **Spine-Leaf (three-layer ECMP + VXLAN/EVPN)**.

---

<a id="m6"></a>
## Module 6 Access and Application Protocol ★★

<a id="s33"></a>
### 6.1 DHCP (required)

- **Function**: Automatically assign IP/mask/gateway/DNS/lease (dynamic, automatic, static binding).
- **Four core messages (DORA)**: **Discover** (client broadcast, 0.0.0.0:68 → 255.255.255.255:67) → **Offer** (server response) → **Request** (client broadcast to confirm selection) → **ACK** (confirmation). Others: NAK, Release, Decline, Inform.
- **Lease period**: T1 = 50% (Renew lease renewal unicast), T2 = 87.5% (Rebind broadcast renewal), expired Expired; the last step of the client will do **Free ARP** to detect address conflicts.
- **8 states**: Init → Selecting → Requesting → Bound → Renewing → Rebinding; the terminal may directly Request (known address) after restarting.
- **Relay**:
- Reason: DHCP Discover is broadcast, and the router isolates the broadcast domain → It is unrealistic to require a server for each network segment.
- Principle: The relay interface (gateway/layer 3 port) is configured with `dhcp select relay` + `dhcp relay server-ip x.x.x.x` (Cisco `ip helper-address`); change the broadcast to **unicast** and send it to the server, and write the relay interface IP in **giaddr** (for server selection); the server returns the packet to giaddr, and the relay then restores and forwards it to the client; **Option 82** carries the client access information (VLAN/Circuit ID), can prevent counterfeiting/locate.
- Check "the terminal cannot get the IP": ① Capture packets on PC to see if Discover is sent; ② Whether the access switch (VLAN/Trunk, port up, **DHCP Snooping trusted port**, port security) discards Offer/ACK (Snooping untrusted port loses Offer); ③ Relay device: relay configuration, address pool binding, routing to server/ACL/security group UDP 67/68, giaddr Whether it matches the address pool; ④ Server packet capture: whether Discover is received, whether Offer is returned, whether the pool is exhausted/mask gateway mismatch; ⑤ return route/return packet path; ⑥ segment-by-section packet capture for comparison and positioning.
- **DHCP Snooping**: Layer 2 security feature, distinguishes between trusted ports (server/uplink) and untrusted ports, intercepts DHCP Offer/ACK sent from untrusted ports (anti-private DHCP), and establishes **DHCP Snooping binding table** (MAC/IP/lease/VLAN/port) for use by DAI (Dynamic ARP Detection)/IPSG (IP Source Guard); Option 82 insertion/transparent transmission.
- **Interview points**: Don’t say Discover as Hello; remember the four message sequences and UDP 67/68, giaddr, and trust port.

<a id="s34"></a>
### 6.2 3A and remote login (AAA / RADIUS / TACACS+ / SSH)

- **3A**: **Authentication** (who is authenticated), **Authorization** (what authorization can do/command level), **Accounting** (billing/auditing).
- **RADIUS**: UDP **1812** (authentication/authorization, old 1645) + **1813** (accounting, old 1646); only encrypts password fields; NAS and servers; supports a large number of devices (switches/wireless/BRAS).
- **TACACS+**: TCP **49**, whole packet encryption; authentication/authorization/accounting separation, more suitable for **device management** (detailed command authorization).
- **Huawei configuration skeleton**: `aaa` → `local-user admin privilege level 15 password irreversible-cipher xxx`, `local-user admin service-type ssh terminal`; `authentication-scheme` / `radius-server template`; `stelnet server enable` (SSH); `user-interface vty 0 4` → `authentication-mode aaa`, `protocol inbound ssh`; RADIUS template attached to the interface/domain.
- **Cisco**: `aaa new-model`; `radius-server host 10.0.0.100 key xxx`; `aaa authentication login default group radius local`; `line vty 0 4` → `login authentication default`, `transport input ssh`; `username admin privilege 15 secret xxx`.
- **SSH**: TCP 22; establishment process: TCP three-way handshake → version negotiation → key exchange (DH/DH-ECDH generates session key) → server public key (client verifies known_hosts) → user authentication (password or public key: client signs with private key, server signs with public key) → encrypted channel; **SSHv2 replaces Telnet (clear text) and SSHv1 (unsafe)**.
- **Security hardening**: VTY uses ACL to limit sources, disable Telnet, set password for Console, minimum account permissions, password complexity/aging, login failure lock, `aaa accounting`, SSH port change/disable root (Linux perspective).

<a id="s35"></a>
### 6.3 PoE ★

- **PoE**: The right side of the network cable transmits data while supplying power; **PSE** (power supply equipment: PoE switch/power supply), **PD** (power receiving equipment: IP phone, AP, camera, access control, sensor).
- Standard: **802.3af** (PoE: PSE 15.4W / PD 12.95W), **802.3at** (PoE+: PSE 30W / PD 25.5W), **802.3bt** (PoE++: Type3 60W / Type4 90W, PD up to 71W); and non-standard 24V passive PoE.
- Process: Port detects legitimate PD (signature resistor) → Classification (Class 0–4/8) → Power supply (voltage 44–57V) → Monitor overcurrent/disconnection.
- Configuration: `poe enable`, `poe max-power 30000`, `poe priority critical` (power off according to priority when overloaded), `display poe power`; Fault: PD is not up to standard/overpower/line voltage drop is large and cannot be started.

<a id="s36"></a>
### 6.4 Multicast: IGMP / PIM / Multicast Forwarding ★★

- **Multicast address**: IPv4 `224.0.0.0/4` (Class D); local link control segment 224.0.0.x (OSPF 224.0.0.5/6, PIM 224.0.0.13, IGMP 224.0.0.1/2, VRRP 224.0.0.18); SSM default `232.0.0.0/8`; common services `239.0.0.0/8` private. IPv4 multicast maps to Layer 2 MAC `01-00-5E` + the lower 23 bits of the group address.
- **IGMP**: Host-local router "I want to receive this group" protocol (IP protocol number 2):
- v1: The host sends Report, the router sends Query, no Leave (quiet for 180s);
- v2: Join **Leave Group** + specific group query (Last Member Query, fast pruning);
- v3: Support **source filtering** (INCLUDE/EXCLUDE) + SSM;
- Message: Membership Query (General/Group-Specific/Group-and-Source-Specific), Report, Leave.
- **IGMP Snooping**: Layer 2 snooping Query/Report creates a "Multicast MAC→Port" table and forwards only to member ports to avoid flooding within the VLAN; unknown multicast can be configured to drop/flood; Proxy/Querier.
- **PIM two modes**:
- **PIM-DM (dense)**: push model; flood multicast first → send to the fork without members **Prune** pruning → **Graft** graft recovery when needed; **Assert** election (only one multicast stream of the same multipath path is left); suitable for small networks/dense members.
- **PIM-SM (sparse)**: pull model; core **RP**; the receiving end DR sends a Join to the RP to build a shared tree RPT `(*,G)`**; the source end DR unicasts the traffic **Register** to the RP, and the RP joins the source to build the source tree; the traffic is delivered along the RPT, and the receiving end DR collects the flow and sends a Join to the source to cut **SPT `(S,G)`**, and then Prune drops the RPT. Branch; **RP discovery**: static, BSR (C-RP sends Candidate, BSR floods RP-Set), Anycast RP (MSDP); suitable for large networks/sparse members (Internet mainstream).
- **Multicast forwarding process (on-demand program)**: Host IGMP Report joins G → Last hop (DR) creates `(*,G)` entry (member port) → If the source is unknown, send PIM Join to RP → RP has `(*,G)` and receives the source Register/registration traffic → Send along RPT → DR triggers after receiving **SPT switching** Send `(S,G)` Join to the source → Establish source tree → Copy and forward along the optimal path; **RPF check**: The multicast arrival interface must be the optimal route outgoing interface to the source (S) or RP (*), otherwise it will be discarded (anti-loop/anti-duplication).
- **Multicast test (high frequency)**: **ping does not work** - ICMP has no multicast member joining semantics, the host will not send IGMP Report, the device has no `(*,G)` entry, multicast is unreliable/does not return ICMP Echo; Correct: **Receiver** (VLC/iperf/self-written script) sends IGMP Report to join the group + **Source** continues to play UDP multicast stream (`iperf -u -B 239.x.x.x`, VLC Stream, tester), **Tester** can simulate multi-member/multi-group concurrency/join and leave; verify `display igmp group`, `display pim routing-table`, packet capture (IGMP Report/Query, PIM Join/Register), receiver packet loss/delay/out of order; boundary: multi-group concurrency, upper limit of group members, leave/timeout pruning, source switching (SSM), multicast → unicast offload.
- **Application scenarios**: IPTV/live broadcast, video conferencing, market push (financial multicast), cluster distribution/mirror, stock quotes, software distribution, games/horse racing, etc. one-to-many.

<a id="s37"></a>
### 6.5 OLT / ONU / PON (Access Network) ★

- **OLT**: Central office equipment in the operator's computer room (Huawei **MA5800/EA5800**, ZTE C series, etc.), uplink GE/10GE/25GE/100GE (IP/MPLS/Metro), downlink PON port; functions: user access aggregation, authentication (SN/MAC/LOID), service provisioning (VLAN, service virtual port, traffic template), speed limit QoS, multicast, management ONT, protection.
- **ONU/ONT**: user-side "optical modem" (ONU is a device, ONT is a terminal form); **ONU uplink OLT**; home gateway/enterprise type.
- **PON**: Passive optical network (ODN: single-mode fiber + passive splitter 1:32/1:64/1:128); **GPON** (2.5G lower/1.25G upper, GEM, T-CONT, DBA), **EPON** (1.25G symmetric, Ethernet), **XG-PON/XGS-PON** (10G), **50G PON**; downlink broadcast + TDM (GEM Port differentiation), uplink TDMA (DBA dynamic bandwidth allocation).
- **Business concept**: PON port, uplink port, ONT Profile (line/service/traffic template), T-CONT, GEM Port, **service virtual port (service-port)**, **VLAN mapping**, DBA, IGMP multicast VLAN, QoS traffic template.
- **Corresponding position**: OLT equipment automated testing (QoS speed limit, LACP/ETH line, traffic template, service activation) - smooth the "ONU optical modem → OLT aggregation → uplink" and be able to relate it to the router/layer 3 switching concept.

<a id="m7"></a>
## Module 7 Network Security and Policy Control ★★

<a id="s38"></a>
### 7.1 ACL (Access Control List)

- **Function**: List of conditions for matching packets (or route prefixes), permit/deny; used for **interface filtering, NAT matching, PBR matching, route filtering, QoS classification, and management plane source limitation**.
- **Huawei VRP number**:
- **Basic ACL 2000–2999**: only look at **source IP**;
- **Advanced ACL 3000–3999**: source/destination IP, protocol, source/destination port, TCP flags, DSCP, fragmentation, etc.;
- **Layer 2 ACL 4000–4999**: source/destination MAC, Ethertype, 802.1p, time;
- **User ACL 6000–6999**, **User-defined 5000–5999**.
- **Cisco IOS**: **Standard 1–99, 1300–1999** (source IP only); **Extended 100–199, 2000–2699** (source and destination IP, protocol, port).
- **Matching Rules**:
- Huawei matches ** rule numbers from small to large ** (default step size is 5; `rule 5 permit ...`), and the end of ** defaults to permit any** (all are allowed if you do not write a deny rule!); you can use `acl 3000 auto` to change to depth priority/configuration order sorting; 0 in the anti-mask must be matched, 255 is ignored; `rule 5 permit source 10.0.0.0 0.0.0.255`, `rule 10 permit tcp source 10.0.0.0 0.0.0.255 destination 172.16.1.1 0 destination-port eq 80`.
- ** at the end of Cisco implies deny any** (remember to configure permit); Huawei defaults to permit, write `traffic-filter inbound acl 3000` (or `traffic-filter acl 3000 inbound`) to apply.
- **Placement location**: **Standard ACL close to the destination**, **Extended ACL close to the source** (discard it as early as possible to save bandwidth);
- **Only source IP** → Basic/Standard ACL; **Restrict port/protocol** → Advanced/Extended;
- **Verification**: `display acl 3000` (see rule hit counting), `display traffic-filter applied-record`.
- **Extension**: ACL is not a firewall - stateless, does not prevent IP spoofing (requires uRPF), does not track sessions; large ACLs that affect performance require detection/aggregation.

<a id="s39"></a>
### 7.2 ACL vs Route-Policy/Route-Map

- **ACL**: can only **match** (permit/deny), attributes cannot be changed; used to filter packets/routing prefix conditions;
- **route-map (Cisco)/route-policy (Huawei/H3C)**: **match (if-match) + action (set/apply)**, nodes (nodes) are matched in order, permit means that the match is successful and the action continues to be executed, deny means that the match is matched and the subsequent nodes will no longer be looked at; implicit deny at the end;
- **settable**: Local_Pref, MED, Community, AS_PATH (additive/prepend), Next-Hop, Metric, Cost, Origin, Preference, Route-Tag, Expensive, etc. (commonly used for BGP/OSPF redistribution);
- **Usage scenarios**: Route redistribution introduction (change attributes/filtering when redistribute ospf → bgp), BGP neighbor inbound and outbound policy (`peer x route-policy X import/export`), OSPF area/redistribution, PBR (`if-match acl` → `apply ip-address next-hop`), QoS policy.
- **Compatibility**: `if-match ip-prefix/ip-prefix` (prefix), `if-match acl`, `if-match community-filter`, `if-match as-path-filter` in route-policy; set `local-preference`, `community`, `as-path`, etc.
- **Typical question**: ACL is mainly used for **interface traffic filtering/source limiting/NAT/PBR/QoS**; route-map is used for **route filtering and attribute modification (control plane)**.

<a id="s40"></a>
### 7.3 Static routing vs policy routing (PBR) vs routing policy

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

<a id="s41"></a>
### 7.4 Firewall and security system

- **Firewall**: **Security zone** (Trust intranet, Untrust external network, DMZ external service area, Local device itself); **Security policy** based on source/destination area + address + service (port/protocol) + application + user + time; default rejection, sequential matching; **Session table** (status detection: first package to create a session, subsequent hit sessions are forwarded directly), UDP/ICMP pseudo session.
- **NAT**: Source NAT (outbound, private network → public network address pool/port reuse PAT), destination NAT (public network → intranet service, port mapping available), two-way NAT, NAT Server; Huawei USG equipped with `nat-policy`/`nat server`; Cisco ASA `object network` + `nat (inside,outside) dynamic`/`static`.
- **High availability**: dual-machine hot standby (active/standby/load sharing, HRP/ASA failover + VRRP linkage), heartbeat line, configuration synchronization, session synchronization (switching services will not be interrupted).
- **Safety Equipment Panorama**:
- Boundary: firewall, IPS (intrusion prevention, serial blocking), IDS (intrusion detection, bypass mirror alarm), WAF (web application firewall), anti-DDoS/traffic cleaning, VPN gateway (IPsec/SSL VPN), Internet behavior management;
- Intranet: bastion machine (operation and maintenance audit/unified entrance/audio and video recording), log audit (retention ≥ 6 months), database audit, terminal access (NAC/802.1X), vulnerability scanning, network anti-virus, sandbox (APT), situational awareness/honeypot;
- Class Protection 2.0 (level protection): classification - filing - construction rectification - level assessment - supervision and inspection; Level 3 requires "one center (security management center), triple protection (secure communication network/security area boundary/security computing environment)"; common technical points: identity authentication, access control, security audit, intrusion prevention, malicious code prevention, data integrity and confidentiality, backup and recovery, residual information protection, centralized management and control.
- Industry compliance: **Financial/Securities Futures** (network security level protection + China Securities Regulatory Commission compliance + disaster recovery), **Power Monitoring System** (security partition, network dedicated, horizontal isolation, vertical authentication).
- **Computer room security procurement and networking** (Shenzhen CA):
- Procurement: egress router/multi-line load & link load, firewall HA, IPS/IDS/WAF, anti-DDoS, VPN, Internet behavior, bastion host, log audit, database audit, access, load balancing (link + server), NMS network management, core/aggregation/access switch, AP/AC, server/storage/virtualization, UPS/diesel generator/cabinet/PDU/air conditioner/dynamic ring/fire protection/integrated wiring;
- Networking: `外网 → 出口路由 → 防火墙(HA) → 核心(双机/堆叠) → 汇聚 → 接入 → 终端`; DMZ independent security zone with firewall; VLAN isolation + ACL between server area and office area; dual uplinks/dual power supplies/cross-device aggregation; independent out-of-band management in the management area.
- Principles: high availability (no single point), partition isolation, defense in depth, least privilege, redundant scalability, and auditability.

<a id="s42"></a>
### 7.5 Server security detection (how to perform security check on a server)

- **Account and Authentication**: Check for redundant accounts/empty passwords/Uid 0 users in `/etc/passwd`, `/etc/shadow`; root remote login restrictions (sshd_config `PermitRootLogin no`), change the default port, key-only login; password policy (PAM pwquality/login.defs), `faillock` login failure lock; sudo permissions are minimized.
- **Services and ports**: `ss -tlnp`/`netstat -tulnp`, `nmap 127.0.0.1` Check redundant ports; close unnecessary services (`systemctl disable --now postfix/rpc/cups...`); `chkconfig`/`systemctl list-unit-files`; firewall `firewall-cmd --list-all` / `iptables -L -n` minimum release; SELinux/AppArmor is enabled.
- **Patch and Baseline**: `uname -r`, `cat /etc/os-release`, `yum/apt list --upgradable`/`rpm -q kernel` patch level; checked against CIS baseline; kernel parameters (sysctl: ip_forward, SYN cookie, ICMP redirect).
- **Vulnerability Scanning**: **Nessus / OpenVAS / NSFOCUS RSAS / Qualys** scans system and service vulnerabilities; Web application AWVS/AppScan checks for SQL injection, XSS, directory traversal, weak passwords, and unauthorized access; provides hierarchical reports and reinforcement suggestions.
- **Backdoors and traces of intrusion**: `ps -ef`/`top` Abnormal process; `ss -antp`/`lsof -i` Abnormal outreach; `crontab -l`, `/etc/cron.*`, `/etc/rc.local`, systemd service, boot startup; `last`/`lastlog`/`/var/log/secure`/`journalctl`; `history`; `find / -mtime -3 -type f -perm -4000` (recent SUID file); rootkit Detection (rkhunter/chkrootkit); file integrity (AIDE/tripwire, rpm -Va, md5sum comparison).
- **Log/Audit**: rsyslog outgoing, auditd rules, login/command audit; log retention; NTP time synchronization.
- **Output**: Asset list + baseline checklist + vulnerability report + reinforcement plan (first backup/snapshot → batch rectification → retest/rescan → report closed loop).

---

<a id="m8"></a>
## Module 8 Data Center, Cloud, Virtualization and WAN ★★

<a id="s43"></a>
### 8.1 Spine-Leaf (leaf spine architecture)

- **Structure**: Spine layer (core) and Leaf layer (access/server); **Each Leaf is fully connected to all Spine**; **Leaf are not interconnected**; Server/Firewall/Border is connected to Leaf.
- **Forwarding principle**: full three-layer routing (Leaf↔Spine establishes eBGP/OSPF neighbor) + **ECMP** hash distribution to all Spine paths; no STP blocking, **all links are fully utilized**; fixed hop number "Leaf-Spine-Leaf", predictable delay; expansion by adding Spine (increasing bandwidth) or adding Leaf (increasing ports).
- **convergence ratio**: uplink and downlink bandwidth ratio (1:1 without blocking, common 3:1/4:1 depending on the service).
- **Why it is suitable for east-west direction**: Virtualization/distributed storage/microservices/big data/AI training are all server-server any-to-any large traffic; the traditional three-layer architecture "access → aggregation → core" north-south design, cross-cabinet traffic bypass, STP blocks half of the links, and VLAN 4096 restrictions.
- **Overlay**: Underlay is a physical Leaf-Spine routing network; Overlay is commonly used **VXLAN + BGP EVPN** (VTEP is in Leaf/NVE, tenant VNI is isolated, and control plane BGP EVPN delivers MAC/IP).
- **Comparison table** (answer according to four points): loop prevention (STP vs three-layer ECMP), traffic model (north-south vs east-west), expansion (uplink convergence vs horizontal linear), virtualization support (VLAN vs VXLAN).

<a id="s44"></a>
### 8.2 VXLAN / EVPN / SDN / SD-Access / SD-WAN

- **SDN**: separation of control plane and forwarding plane; three layers: application layer (service/orchestration) - control layer (controller, northbound REST API; southbound **OpenFlow/NETCONF/OVSDB/BGP-LS/PCEP**) - infrastructure layer (switching/routing/vSwitch).
- **VXLAN**: MAC-in-UDP/IP encapsulation; **24-bit VNI** (about 16 million); **Default UDP destination port 4789** (can be configured with 8472); **VTEP (NVE)** is responsible for encapsulation and decapsulation; BGP EVPN as the control plane (Type2 MAC/IP, Type3 VTEP discovery, Type5 routing), supports VM Cross-layer migration/tenant isolation/anycast gateway; MTU requires +50 bytes.
- **SD-Access (Cisco DNA Center)**: Underlay = IS-IS routing Fabric; Overlay = **VXLAN**; Control plane = **LISP** (Map-Resolver/Map-Server, border Leaf as PxTR); Role: **Edge node** (connected to terminal/AP), **Border node** (external/outbound network), **Control-Plane node** (LISP mapping + Pub/Sub Host tracking), **Intermediate node** (Underlay forwarding); identity = **ISE (802.1X/Profiling)**; policy = **SGT security group label + SGACL**; can be unified across campus wired/wireless.
- **SD-WAN**: Enterprise WAN SDN; controller orchestration (vManage/vSmart/vBond) + cPE/vEdge; core capabilities: **Multi-link hybrid (MPLS/Internet/4G/5G) + application recognition + policy routing + automatic failover + IPsec Overlay full interconnection + ZTP zero-touch deployment + centralized visibility/SLA**; replaces/complements traditional static MPLS.
- **Answer level**: Let's talk about "control and forwarding separation" first, and then go to the specific architecture (Underlay routing, Overlay VXLAN, controller, policy).

<a id="s45"></a>
### 8.3 Virtualization

- **Type 1 (bare metal)**: Hypervisor is installed directly on hardware: **VMware ESXi, KVM (built-in Linux kernel), Xen, Hyper-V**; enterprise/cloud data center, high performance, supports vMotion/HA/DRS.
- **Type 2 (host type)**: installed on OS: **VMware Workstation, VirtualBox, Parallels**; personal desktop development and testing, performance loss, host dependence.
- **Virtualization Basics**: CPU virtualization requires BIOS to be turned on **VT-x/AMD-V**; full virtualization/paravirtualization (virtio); memory virtualization (EPT/NPT); **virtual switch** (vSwitch/Linux bridge/OVS) and **port group**, VLAN/Trunk; virtual disk (vmdk/qcow2, thin provisioning/thick provisioning); snapshot/clone/template; **online migration vMotion** (shared storage + network is the same as the second layer/or vMotion network); **HA** (automatically restarts the VM when the host is down), **DRS** (load balancing).
- **Deployment (to be honest, I have never done production ESXi)**: Install ESXi → Configure management IP/DCUI → vCenter Add host/cluster → Configure vSwitch/port group/storage (iSCSI/NFS/local) → Upload ISO to build VM → Install VMware Tools → Configure HA/DRS; KVM uses `virt-install/virsh/libvirt`, bridge/ovs.
- **Virtual machine network mode**: NAT (VM shares the host to access the Internet), Bridge (VM and the host are on the same layer and can be accessed by the LAN), Host-Only (only communicates with the host), internal network; first look at the mode and virtual switch/VLAN configuration for troubleshooting.

<a id="s46"></a>
### 8.4 Storage and RAID

- **DAS/NAS/SAN/Distributed/Object**: direct connection, file level (NFS/SMB), block level (FC/iSCSI, multi-path MPIO), distributed (Ceph/three copies/EC erasure coding), object (S3/MinIO).
- **RAID table** (see answer to Q55): 0 stripe N (no redundancy), 1 mirror N/2 (capacity 1), 4 dedicated parity N-1 (capacity 1, eliminated), 5 distributed parity N-1 (capacity 1, write penalty 2 reads 2 writes), 6 double parity N-2 (capacity 2, greater write penalty, reconstruction safety), 10 mirror + stripe N/2 (capacity per group 1. Good performance but high cost).
- **Key concepts**: striping, parity, **hot spare disk (global/local)**, rebuild (slow for large capacity, high risk of damage during the period), write cache + BBU, hard RAID vs soft RAID (mdadm), **RAID ≠ backup**; commonly used RAID10/RAID6 for database/virtualization; RAID6/RAID10 or distributed EC is recommended for 4TB+ disks.
- **Cloud/distributed storage**: three copies (strong consistency, cost 3x), erasure code EC (save space, recovery consumes IO); HDFS/object storage.

<a id="s47"></a>
### 8.5 Database High Availability (only if you can explain the solution)

- **MySQL**: Master-slave replication (binlog → relay log; asynchronous/semi-synchronous) → read-write separation (ProxySQL/MyCat/ShardingSphere/application layer); **MHA** (automatic failover + VIP drift); **MGR (group replication)** (Paxos majority, single master/multi-master, MySQL Shell InnoDB Cluster + Router automatic master selection); **InnoDB Cluster**; dual master + Keepalived/VRRP; backup (mysqldump/XtraBackup full backup + additional backup), monitoring replication delay/master-slave consistency.
- **PostgreSQL**: Streaming replication (WAL) + synchronous/asynchronous; Patroni + etcd/Consul automatically selects the master; **Highly available connection pool**.
- **openGauss**: active and standby/one active and multiple standbys + DCF (distributed consistency) automatic active selection; cm cluster management.
- **Oracle**: Data Guard primary and secondary (physical/logical), RAC (shared storage Active-Active), GoldenGate.
- **Common means**: multiple copies/multiple availability zones, automatic master selection + VIP/DNS drift, read-write separation, connection pool/load balancing, backup and recovery drills, sub-databases and tables, fan-out/caching (Redis).

<a id="s48"></a>
### 8.6 CDN / IDC site selection / global multi-machine room architecture and monitoring ★★

- **CDN point selection dimensions**:
① **Close to users** (densely populated cities, ISP aggregation/access layer, large customers/download/video hotspot areas); ② **Network resources** (multi-line access, local IXP, operator interconnection, international exit/submarine cable landing station, low hop count to the backbone network); ③ **Back-to-origin link** (dedicated line and bandwidth to the origin station/center/object storage, return-to-origin rate/controllable return-to-origin delay); ④ **Cost** (bandwidth unit price, cabinet rental, electricity price, manpower, tax); ⑤ **Compliance/License** (IDC/ISP license, data compliance, content compliance); ⑥ **Computer room quality** (Tier level/power redundancy/network redundancy/air conditioning/firefighting/security/altitude typhoon, flood and earthquake); ⑦ **Operation and maintenance** (remote operation and maintenance/local presence/supplier SLA/capacity expansion margin).
- Get exit/trunk information: local operator/ISP, IXP/PeeringDB, public data (Cloudflare Radar, RIPE Atlas, APNIC/BGP routing table, Telegeography), partners, measured traceroute/dial test.
- **IDC's new overseas (Thailand, etc.) dimensions**: network (number of operators, IXP, submarine cable), electricity (dual-way mains power/electricity price/stability/UPS/diesel generation), disasters (floods/typhoons/earthquakes/sea level/geology), policies and regulations (foreign investment/licenses/data localization/land/construction approvals/taxes/customs clearance), costs, talent markets, transportation and logistics/airports, customers and ecology (cloud on-ramp, large customers), scalability, security/fire protection, climate impact on cooling/PUE.
- **European Transnational Stability Architecture** (Answer Framework):
1. **Core Hub POP**: Frankfurt (DE-CIX), Amsterdam (AMS-IX), London (LINX), Paris, Dublin, etc.;
2. **Redundancy**: At least 2 core POPs are mutually backup, and edge nodes are dual uplinked to the core (dedicated line/IPLC/MPLS/SD-WAN); each POP ≥2 different operators, different physical routes; multi-line BGP + BFD/probe automatic switching; OVERLAY (IPsec) backup;
3. **Compliance**: GDPR, data classification, cross-border transmission SCC, log retention;
4. **Cloud/Back to Origin**: Hybrid Cloud/Direct Connect/IX Peering;
5. **Operation and Maintenance**: 7×24 centralized NOC + local on-site support, monitoring and testing, SOP, drills, and spare parts.
- European operators: Vodafone (UK/Germany/Italy/Spain/Portugal/Ireland, etc.), DT (Deutsche Telekom/T-Mobile), Orange, Telefónica/O2, TIM, Proximus, KPN, Swisscom; fixed network Openreach in various countries; MVNO network rental model; good urban coverage, weak in remote mountainous areas; multinational licenses/local cooperation are required.
- **Global multi-machine room monitoring and operation system**:
- **Collection**: SNMP/Telemetry (gRPC), NetFlow/sFlow, Syslog, **Active dial test** (global probe ICMP/TCP/HTTP/DNS/multicast synthetic monitoring), switch/temperature and humidity/power dynamic loop, cloud monitoring API;
- **Platform**: Prometheus+Grafana+Alertmanager, Zabbix, ELK, NMS/CMDB/configuration backup, springboard;
- **Centralization + Classification**: Headquarters NOC 7×24 duty, regional/local duty, alarm classification (P0–P4), escalation matrix, SOP/runbook, work order/review (Postmortem), change management (ITIL), drill;
- **Indicators**: Device online rate/CPU/memory/temperature/optical power/power fan/port up-down/error packet loss; link bandwidth utilization/latency RTT/jitter/packet loss/availability rate; BGP/OSPF neighbor, number of routes/flapping; service HTTP status code/success rate/latency/first screen/TPS/QPS/DNS resolution delay/TCP connection establishment; CDN Hit rate/return rate; capacity trend/expansion forecast; SLA availability 99.9/99.99%, MTTR/MTTA.
- **Alarm management**: static threshold + dynamic baseline, homologous aggregation/dependency suppression/silent window, root cause correlation, noise reduction.

<a id="s49"></a>
### 8.7 Cloud Network (AWS)★

- **AWS**: **EC2** (VM/Instance Type/AMI/Security Group/Elastic IP), **VPC** (Subnet public/private, Route Table, **IGW**, **NAT Gateway**, VPC Peering/Transit Gateway, VPC Endpoint, VPN/Direct Connect), **Security Group (Stateful, Default Deny, Allow Rules Only, Instance Level)** vs **NACL (Stateless, Subnet Level, Allow+Deny)**, **ELB/ALB/NLB**, **Route 53** (Managed DNS/Health Check/Route Policy), **CloudFront (CDN)**, **S3**, **RDS/Aurora**, **IAM**, **CloudWatch/Flow Logs**.
- **Cloud network troubleshooting**: VPC Flow Logs → Security Group/NACL → Routing Table/IGW/NAT → Port/Service; multi-AZ high availability; hybrid cloud dedicated line (Direct Connect) + VPN backup.
- **Answer truthfully**: Used DigitalOcean VPS (Droplet) + firewall/SSH/public IP; no in-depth use of AWS production; transferable knowledge (TCP/IP, Linux, VPC routing/security group ideas).

---

<a id="m9"></a>
## Module 9 Linux Operation and Maintenance Basics ★★★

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

<a id="s51"></a>
### 9.2 Permissions

- **Numeric method**: r=4, w=2, x=1; `755` (directory, script: rwxr-xr-x), `644` (file: rw-r--r--), `600` (private key: rw-------), `700` (.ssh directory), `750`; `chmod u+x,g-w,o-r file` Symbol method.
- **chown/chgrp**: `chown -R user:group /path`; **umask**: Default 022 → Create new file 644, directory 755 (root); ordinary user 002.
- **Special bits**: **SUID (4)** Execute as the file owner (`/usr/bin/passwd`, ls displays `rws`); **SGID (2)** Inherit the group (new files in the directory inherit the group); **Sticky (1)** Only the owner/root can be deleted (`/tmp`, `rwxrwxrwt`).
- **sudo**: `visudo` edit `/etc/sudoers` or `/etc/sudoers.d/`, `%wheel ALL=(ALL) ALL`; minimum permissions.
- **File attributes** (extended): `lsattr/chattr +i` Anti-tampering; ACL `setfacl -m u:user:rw file`, `getfacl`.

<a id="s52"></a>
### 9.3 Disk/Memory/CPU/Hardware Troubleshooting

- **Disk full**: `df -h` (space)/`df -i` (inode) → `du -sh /* | sort -rh` Find a large directory → `find / -xdev -type f -size +500M -exec ls -lh {} \;` Find a large file → `lsof | grep deleted` or `lsof +L1` See the handles that have been deleted and still occupied (restart/truncate release) → Log cleanup (clear `: > file` first and then check logrotate); `/var/log`, /tmp, Docker/overlay, MySQL binlog is common.
- **Write shell cleanup script (safety steps)**: `find LOG_DIR -type f -name "*.log*" -size +100M -mtime +7 -print > /tmp/bigfiles.txt` (list first/manually confirm) → then use `while read` `: > "$f"` or `xargs -r rm -f`; don’t use `rm -rf` to blindly delete; give priority to truncating the log being written.
- **Memory**: `free -h` See used/available/buff-cache; `top` Sort by M to find the process; OOM see `dmesg | grep -i killed`; `/proc/meminfo`, `ps aux --sort=-%mem | head`.
- **CPU high**: `top` Look at us/sy/wa/si ratio (us user program, sy kernel/soft interrupt, wa IO waiting, si network soft interrupt attack/traffic, id idle); `top -Hp PID` Find threads, `pidstat`, `perf top`, `cat /proc/interrupts`; multi-core use `mpstat -P ALL 1`.
- **Disk IO**: `iostat -x 1` See %util, await, svctm, r/s w/s; `iotop` Find the process.
- **Hardware View**: `lscpu`/`cat /proc/cpuinfo`; `dmidecode -t memory`; `lsblk`/`fdisk -l`/`smartctl -a /dev/sda`; `lspci | grep -iE 'raid|eth'`; RAID card tool `storcli64 /c0 show` (MegaCli -PDList); network card `ethtool eth0` (Speed/Duplex/Link detected/wrong packet), `ip -s link`; power supply/fan/temperature `ipmitool sdr`, `ipmitool sensor`, `sel list`; `dmesg -T` Check the hardware error (MCE, SATA timeout, link down).

<a id="s53"></a>
### 9.4 Linux network configuration

- **Temporary**: `ip addr add 192.168.1.10/24 dev eth0`, `ip link set eth0 up`, `ip route add default via 192.168.1.1`, `echo "nameserver 8.8.8.8" > /etc/resolv.conf`, `ip addr del ...`.
- **permanent**:
- RHEL/CentOS/Rocky: `/etc/sysconfig/network-scripts/ifcfg-eth0` (`BOOTPROTO=static`, `ONBOOT=yes`, `IPADDR/NETMASK/GATEWAY/DNS1`) or **nmcli**: `nmcli con mod eth0 ipv4.addresses 192.168.1.10/24 ipv4.gateway 192.168.1.1 ipv4.dns 8.8.8.8 ipv4.method manual` → `nmcli con up eth0`;
- Ubuntu: `/etc/netplan/01-netcfg.yaml` (`addresses: [192.168.1.10/24]`, `routes: - to: default via: 192.168.1.1`, `nameservers`) → `netplan apply`;
- Debian old version `/etc/network/interfaces`; host name `hostnamectl set-hostname`; `/etc/hosts` static resolution.
- **Verification**: `ip a`, `ip r`, `cat /etc/resolv.conf`, `ping 网关`, `ping 8.8.8.8`, `nslookup/dig`, `ss -tlnp`, `curl -v`, `traceroute`; **`ping IP 通但域名不通`** = DNS issue; **`ping 8.8.8.8 通但 ping 域名慢`** = DNS/Resolution.
- **Virtual machine network mode**: NAT, bridging, Host-Only, internal network; bridging requires selecting the right physical network card (host WLAN often does not support bridging), NAT mode port forwarding/VirtualBox port forwarding.

<a id="s54"></a>
### 9.5 SSH/server cannot log in & ping fails troubleshooting tree (high frequency)

**A. Can ping but cannot log in (22/SSH)**:
1. **Service**: `systemctl status sshd`, `ss -tlnp | grep ssh` (Port monitoring? Change port?); Service crashes and restarts.
2. **Firewall/Security Group**: local `iptables -L -n -v` / `firewall-cmd --list-all` / `ufw status`; cloud security group/network ACL; host side `tcp_wrappers` `/etc/hosts.deny|allow`.
3. **Packet capture confirmation**: The client `tcpdump -i any port 22` or the server captures the packet to see if the SYN arrives and whether there is RST/timeout (SYN arrives but no response = lost in the firewall/rules; no SYN = routing/network).
4. **Account**: `id user` (exists?), `passwd -S user` (locked/expired), `chage -l user`, `/etc/pam.d/system-auth`, `faillock`/`pam_tally2` (locked after multiple failures); shell `/sbin/nologin`; home directory permissions (`chmod 700` owner is correct, `authorized_keys` 600, .ssh 700).
5. **sshd_config**: `PermitRootLogin`, `PasswordAuthentication`, `AllowUsers`, `MaxAuthTries`, `UsePAM`; reload after changing `sshd -t`; SELinux port (`semanage port`)/`setenforce 0` verification.
6. **System resources**: `df -h`/`df -i` full (cannot write PAM session/temp file), `free`/`ps` process full (fork upper limit), `cat /proc/sys/kernel/...`, CPU high; `dmesg` OOM.
7. **Log**: `/var/log/secure`/`auth.log`, `last`, `lastb`, `journalctl -u sshd`.
8. Others: Time is not synchronized (affecting Kerberos/certificate), DNS decryption is slow, key format is wrong, connection limit (`MaxStartups`), Fail2ban blocks IP.

**B. Can’t even ping**:
1. **This machine**: `ip a` (IP/mask/network card up), `ip r` (default gateway), `ip neigh`/`arping 网关` (whether ARP is parsed, the second layer is unreachable); `ip link` See LOWER_UP.
2. **Firewall/Security Group**: ICMP is disabled → Use `nc -zv ip 22`/`telnet` to test the port; Cloud Security Group/VPC Routing/NACL.
3. **Link layer**: network card light/speed/duplex (`ethtool`), network cable/optical module/switch port VLAN, virtual machine network mode (no external active access during NAT), aggregation/Bond.
4. **Network layer**: `traceroute`/`mtr` Check which hop is disconnected; intermediate routing/ACL/policy routing/asymmetric backhaul; wrong cross-segment gateway/mask; MTU (small packets are passed but large packets are blocked, `ping -f -s 1472`).
5. **Peer end**: The target host is down/shutdown/network card down, IP conflict/ARP spoofing, ping is disabled but the port is open (normal phenomenon).
6. **DNS**: Pinging domain name fails but pinging IP works → DNS.

**Remember one sentence**: **"Look at the third layer (IP/routing) for communication, check the application (sshd/PAM/firewall/resources) when logging in, and check the second layer (link/ARP/MTU) for packet loss"**.

<a id="m10"></a>
## Module 10 Python, automated testing and AI ★★☆

<a id="s55"></a>
### 10.1 Python’s capability map in network engineering/testing

| Directions | Commonly used libraries/tools | What can be done |
|---|---|---|
| SSH login device | `Paramiko` (SSH2 protocol), `Netmiko` (multi-vendor encapsulation), `Scrapli`, `pexpect` | Batch login to deliver configuration, collect `display` echo, save configuration |
| Orchestration and scheduling | `Nornir`, `Ansible` (Python bottom layer), `Fabric` | Concurrency/grouping/pipeline execution |
| Configuration template | `Jinja2` + YAML/CSV/Excel data | Generate standard configuration based on variables |
| Echo analysis | `TextFSM`, `Genie`, `ntc-templates`, regular | Turn echo into a structured dictionary |
| Modern interface | `ncclient` (NETCONF/YANG), `RESTCONF`, `gRPC`, `requests` | Interconnecting controller/cloud API |
| Testing framework | **`pytest`**, `unittest`, `pyATS/Genie`, `RoboFramework` | Parameterized use cases, assertions, fixtures/pre-cleaning, reporting (JUnit/Allure) |
| Streaming/capturing | Tester API (Spirent/Renesas), `scapy`, `socket` | Constructing messages, sending packets, verifying/dataplane |
| Data/System | `pandas`/`numpy`, `psutil`, `subprocess`, `logging`, `paramiko` | Analyze test data, collect system indicators, and adjust external commands |
| Web/Platform | `Flask`/`FastAPI` | Make a simple testing platform/interface |

**Answer ideas**: First, "I know basic grammar + pandas/numpy and have done data analysis", and then "I use Paramiko/Netmiko to log in to the device in the network direction, pytest organizes use cases, Jinja2 generates configurations, and requests adjusts the API"; **To be honest** I have never independently developed a complete software.

<a id="s56"></a>
### 10.2 Automated testing framework layering: AW / SAW / use cases

- **AW (Atomic Work, atomic operation)**: The smallest reusable action unit provided by the framework/development, generally encapsulating **one/a group of device operations** (issuing a command or a piece of XML config, querying a status); **has nothing to do with specific test cases and can be reused**.
- **SAW (Service Atomic Work, business atomic operation/service step)**: Combine **multiple AWs** into one business-level step according to business processes (such as "Create a traffic template and bind it to a VLAN" and "Establish a LACP aggregation group");
- **Test Case (use case script)**: Python script calls **SAW/AW** according to the test steps, using data-driven parameterization + **Assertion** Expected results → Logging → Cleaning and recovery; get the device connection through the framework interface/fixture.
- **Relationship**: **AW (Building Block) → SAW (Component) → Test Case (Finished Product)**; Benefits of layering: Shielding device command differences, reusability, maintainability, and lowering the threshold for writing use cases; Disadvantages: **Encapsulation is opaque**, script writers are prone to just call features without understanding them, and it is difficult to locate problems.
- **Script execution flow (QoS speed limit use case)**:
1. Read use case data/specifications (such as 512 template upper limit, CIR 80%);
2. Environment preparation/cleaning up residues (returning to initial state);
3. Adjust AW/SAW to gradually deliver the configuration (deliver XML config/CLI), and check the return value at each step;
4. Check the configuration interface (`display` number of objects, parameters) + alarm/board status;
5. Data plane (if needed): adjust the tester and flow → read statistics → compare with expectations (rate/packet loss/delay);
6. Exception/boundary: The 513th object → should return the upper limit error instead of General Error; recover after single board reset/active/standby switchover;
7. Clean and restore the environment; log/report archiving; problematic bills of lading (version, board, step, expected/actual, return value, log).
- **AI-assisted script writing**: AI generates first draft → Manual Review (whether test points are covered, asserted, bounded, cleaned, and standardized) → Debugging → Access Control → Modification → Submit; Frequently Asked Questions: Missing test points/skipped assertions, naming and format inconsistent access control, residual not cleaned, commands/interfaces out of date/illusion, environment differences; **"Skip/regenerate if it cannot be adjusted" is a bad habit** - it will cover up defects; Artificial value: **Define expectations and assertions, understand features, environment coordination, quality control**.

<a id="s57"></a>
### 10.3 The impact of the AI ​​era on network engineers (opinion question)

- Objective: AI can assist configuration generation/script writing/log analysis/document query/knowledge Q&A, and manufacturers have internal dedicated models; however, multi-vendor heterogeneity, on-site environments, complex fault isolation, solution weighing, and responsibility attribution still require engineers.
- Response: **principles + troubleshooting methodologies + automation capabilities + using AI to improve efficiency + business understanding**; treat AI as an "exoskeleton" rather than a "stand-in"; basic repetitive work will be compressed, and people who can define problems/verify results are more valuable.
- English questions and answers can be prepared according to Module 12.

<a id="s58"></a>
### 10.4 Preparation for actual testing of Python/Linux/AI tools (frequently asked in interviews)

- Prepare 2 small examples that can be explained: ① Use Paramiko/Netmiko to execute `display version` in batches and save the results in files; ② Use `find`/`awk` to count the number of errors in the log; be able to talk about **exception handling, timeout, and concurrency**.
- Ability to use tools (truthfully): I usually use AI programming assistants (Claude Code/Codex, etc.) to write scripts/check bugs; during the interview, I emphasized "I will understand it first before submitting it".
- **Don’t include it in your resume if you don’t know how to do it**: Words such as "CAR/WRR/two-speed three-color barrel" on the resume were overturned by questioning one by one (see module 12).

---

<a id="m11"></a>
## Module 11 Special Network Testing Project ★★★ (Core Testing Post)

<a id="s59"></a>
### 11.1 Testing process and defect management

- **Process**: Requirements analysis → Test plan/test plan → Use case design → Use case review → Environment construction → Smoke/execution → **Defect submission and tracking** → Regression testing → Test report/Qualification review → Online verification; Agile: Requirements → Use cases → Continuous integration (access control/automation).
- **Test categories**: Functional testing, specification/boundary testing, exception testing, reliability (stability/switching/reset), performance testing (throughput/latency/packet loss/back-to-back), compatibility (version/board/vendor interoperability), security testing, upgrade/relocation testing.
- **Defect single element**: title (version + board + phenomenon), priority/severity level (fatal/critical/general/prompt), environment (version, network, TOP+port, License), **steps**, **expected results**, **actual results**, recurrence rate, attachments (logs, packet captures, screenshots, configurations), responsible person, status flow (new → confirm → repair → verify → close/reject/delay).
- **Defect rating reference**: fatal (device restart/complete business interruption/data disorder), serious (functional failure/active/standby switchover failure/exceeding packet loss), general (non-core function abnormality/error prompt), prompt (ease of use/documentation).
- Defect management tools: Jira, Bugzilla, ZenTao, internal platform (DTS).
- **Test case design method**:
- **Equivalence Class**: valid/invalid equivalence class (reduce use cases);
- **Boundary values**: minimum value, minimum value -1, maximum value, maximum value +1, 0, empty, overlong (specification test core: 512/513, maximum number of VLANs, maximum aggregation group);
- **Scenario method**: normal main process + abnormal process + interruption recovery;
- **Decision table/Cause and effect diagram**: multiple condition combinations (such as VLAN+Trunk+aggregation);
- **Error speculation method**: illegal parameters, unauthorized commands, repeated configurations, disconnection, restart, concurrency, interleaved upper and lower limits;
- **State Migration**: Protocol state machine (OSPF/LACP/VRRP state switching);
- **Orthogonal experiment/combination test**: parameter combination coverage;
- **Performance/Pressure**: Concurrency, long-term stability, full specification, line-speed traffic model.
- **Use case structure**: use case number, title, priority, preset conditions/networking, test steps (data + operations), expected results, actual results, conclusion/cleanup; **executable, repeatable, with clear expectations**.
- **Complete execution (taking QoS rate limiting as an example)**: Deliver configuration (create traffic template/policy) → Bind port/VLAN → Set up traffic (line speed/overspeed/80% model) → Read tester statistics (forwarding rate/packet loss/delay/jitter) and device statistics (`display qos ... statistics`) → **Compare with expectations (range/tolerance)** → Check alarms/logs/board status → Restore the environment (delete configuration, confirm residual clearing) → record the results.

<a id="s60"></a>
### 11.2 QoS full solution (PQ/WRR/CAR/double-speed three-color bucket-the hardest-hit area where resumes are questioned)

**① What is QoS**: When bandwidth is limited/congested, different services are differentiated according to policies - ensuring low latency and low packet loss for voice/critical services, and limiting low-priority services. Four big pieces:

1. **Stream classification and marking (Classification & Marking)**
- Identification: ACL (five-tuple), VLAN, ingress interface, DSCP (IP header), 802.1p/CoS (VLAN priority), MQC (**traffic classifier / traffic behavior / traffic policy**, Huawei/H3C; Cisco: class-map / policy-map / service-policy).
- Marking/remarking: DSCP, 802.1p; trust boundary (access layer trusts terminal or remarking).
- Common DSCPs: EF(46) voice, AF41(34) video, AF21(18) data, CS6/CS7 routing protocol, BE(0).
2. **Traffic Policing/CAR & Shaping**
- **CAR (Committed Access Rate)**: Traffic policing (in/out direction) based on **Token Bucket**, excess **drop or re-mark** (may be downgraded to AF/BE); simple implementation, no caching, packet loss at the ingress; Huawei `car cir 8000 cbs ... pir ...` (under interface/policy behavior).
- **GTS/Shaping**: Excessive **cache queue** (delayed sending, peak clipping), reduces packet loss but increases delay/memory; usually used in the outbound direction.
- Common commands/concepts: CIR (Committed Information Rate), CBS (Committed Burst Size), PIR (Peak Information Rate), PBS (Peak Burst Size), EBS (Excess Burst Size).
3. **Queueing & Scheduling**
- **FIFO**: First in, first out, simple and without isolation.
- **PQ (Priority Queue, Strict Priority SP)**: If there are packets in the high-priority queue, they will be scheduled first. Low-priority queues may be hungry** (starve to death); suitable for **voice/signaling** and other delay-sensitive packets.
- **WRR (Weighted Round Robin)**: Each queue is scheduled in turn according to weight (the weight represents the share). **Each queue can obtain bandwidth without strict delay guarantee**; suitable for services that can be shared in proportion.
- **DRR** (defect polling, quota deduction based on packet size, more fair), **WFQ**, **CBQ**, **HQ**; **SP+WRR**: use SP for voice queue, and WRR for others (mainstream deployment); **WRED** congestion avoidance (random early detection, low priority dropped first, avoid TCP global synchronization).
- Huawei/H3C configuration: `qos wrr | qos sp` under the interface specifies the queue scheduling method, `qos queue 0 wrr weight 10`, `qos wrr be-weight / af-weight` (specifically based on the device); MQC: classifier → behavior (`queue 0 sp` or `gts` or `gts`/`car`/`remark dscp`) → policy binds the interface `traffic-policy X inbound`; verify `display qos queue statistics interface X`, capture packets and see DSCP/VLAN pri.
4. **Resources/Others**: Bandwidth reservation (LLQ), MPLS QoS (EXP), data center ECN/PFC/ETS, congestion marking.

**② CAR / token bucket / three-color mark (must be able to draw pictures and explain clearly) **
- **Token Bucket Model**: Bucket capacity B (bytes); tokens are injected at a rate CIR; tokens need to be taken from the bucket when the packet arrives for processing = packet length:
- Enough in the bucket → **Green** (within commitment, passed);
- Not enough in the bucket → exceeded (red/yellow, discard/remark/lower priority according to policy).
- **Single-speed three-color srTCM (RFC 2697)**: two barrels (C barrel CBS, E barrel EBS), rate CIR:
- The message first takes bucket C: enough → **green**;
- If there is not enough, take the E bucket: enough → **yellow**;
- Not enough → **Red**.
- **Double-speed three-color trTCM (RFC 2698)**: two buckets (**C bucket CBS** is injected into CIR, **P bucket PBS** is injected into PIR), **P bucket (peak value) is determined first and then C bucket**:
1. Message length > Available tokens in P bucket → **Red** (exceeds PIR, directly exceeds standard);
2. Otherwise, deduct the P bucket and then look at the C bucket: If there are not enough tokens in the C bucket → **Yellow** (between CIR and PIR, the priority can be lowered/discarded);
3. C bucket is enough → **Green** (≤ CIR, released).
- Formula: **"P first, then C; P is not red enough, C is not yellow enough, both are green enough"** (two-speed three-color);
- Note: Huawei's implementation, when the C bucket is full, excess tokens can flow to the P bucket (add a peak bucket, implement it according to the RFC version/vendor, the interview said "P bucket is injected according to PIR, C bucket is injected according to CIR, first P and then C").
- **Color representation**: Green = passed within the commitment; yellow = exceeded the standard but did not exceed the peak value (downgraded, allowed to pass); red = seriously exceeded the standard (discarded/remarked).
- **Examination-style question**: "Speed limit 80% (CIR), inject 100% traffic, what is the result?" → Theoretically **about 80% forwarded (green)**, **about 20% judged yellow/red**: If the policy yellow=discard/red=discard, then about 20% is lost, and the forwarding rate ≈ 80%×line speed; in actuality, bucket burst CBS leads to short-term >80% (burst), and long-term average convergence to 80%; **Assert to set a tolerance** (such as ±5%) and indicate the test duration/stability period/traffic model (constant rate vs. burst).

**③ QoS speed limit test design (speed limit 80% and hit 100%)**
- **Expected**: CIR = 80% of the interface line speed (such as 1G interface speed limit 800 Mbps), input 1000 Mbps UDP constant flow → forwarding ≤ 800 Mbps + tolerance, packet loss ≈ 200 Mbps; if there are multiple flows/multiple queues, verify that the scheduling weight of each queue is consistent with the high priority (high-optimal delay/packet loss under PQ) 0, low-quality ones are squeezed out).
- **Verification method**: Tester statistics: forwarding rate, packet loss number, delay (min/max/avg/jitter), out-of-order; device: `display qos ... statistics` forwarding/dropping count, queue statistics; packet capture to see if the DSCP/priority mark has been changed (remark).
- **Step**: Clean the environment → Configure classification (match flow) → Behavior (car/speed limit 80%) → Bind interface/inbound direction → Beat the flow (first ramp-up for a short period of time to stabilize → Sampling 60–120 s) → Read statistics → Compare (including tolerance) → Boundary (100% to 80%, 90%, 100%+, 150% overload; burst CBS size) → Recovery.
- **Common exception assertions**: No packet loss (configuration does not take effect), packet loss > 20% (rate limit is too strict/mismatching), transfer rate fluctuates greatly (queue/burst), yellow/red policy is inconsistent, low-quality services are completely starved (PQ design is like this but must meet specification expectations).

**④ Test dimension (LACP example, other features can be applied)**
- Functions: basic configuration, protocol interaction, state machine, combined scenarios; specifications: maximum instance/group/member/over-specification error; exception: mismatch/parameter inconsistency/broken link/single pass/bit error; reliability: active/standby switchover/board reset/restart/long-term stability; performance: throughput/latency/ECMP sharing uniformity; interoperability: multi-vendor/different versions.

**⑤ Defect case (should be able to tell a complete story)**
- **QoS template upper limit 512 returns General Error**: Phenomenon: Creating the 513th QoS template returns a General Error (general error) instead of explicitly "specification reaches the upper limit"; Positioning: non-script problem, compare specifications/return code table to confirm that it is a software error handling defect; processing: report defects (reproduction steps, version, 512th success/513th error comparison, log) → develop and correct error codes → return to 512/513 Rebuild after deletion; Reflection: Boundary value testing should cover upper limit, upper limit +1, error code contract, and resource release**.
- **Another "problem" material**: A new employee configures an automated environment with no documents/no acquaintances. It took 3 days to check the internal website/ask colleagues to group the verification successfully → write all documents for newcomers to reuse; reflect active learning/precipitation.

<a id="s61"></a>
### 11.3 Common questions in test job interviews (answers)

- **"How many scripts do you write in a day? Why so few?"**: Tell the truth 1-2 (long use cases, environmental dependencies: single/double OLT, single board/optical module, version bug blocking); improvements: reuse of SAW, parameterization, and parallel application environment in advance.
- **"How to ensure coverage?"**: Specification dismantling test point (configuration surface/forwarding surface/anomaly/boundary/reliability) matrix one by one; review + defect inference and use cases; automated regression + manual exploration.
- **"How does the debugging script determine the environment/device/script problem?"**: Look at the return code/error message → Check the device log (logbuffer/alarm) → Compare the expectations (device not supported/version difference/wrong command) → Minimum recurrence (manual execution of a single command) → Dichotomous isolation steps → Environmental problems (boards/optical modules/connections/topology) vs device bugs vs script parameters; record to documents.
- **"What questions have you asked/Are there any hidden bugs?"**: Don't answer "no" - use the error code flaw of 512/513 + another example (the ONT failed to go online because the traffic template was not built; the configuration is lost after restarting and needs to be reset/cleaned up) to show sensitivity.

---

<a id="m12"></a>
## Module 12: Scenario troubleshooting and comprehensive expression ★★☆

<a id="s62"></a>
### 12.1 Troubleshooting methodology (the universal skeleton for all "how to troubleshoot" questions)

**Five steps**:
1. **Delimitation and Quantification**: What business/network segment/time period/influence area? Packet loss rate, delay, jitter, throughput, error packet count (**Quantify first before starting**); whether there have been any recent changes/cutovers/new services;
2. **Layering**: Physical (Optical/Electrical/Module/Port) → Layer 2 (VLAN/MAC/STP/Loop/Aggregation) → Layer 3 (ARP/Routing/Neighbor/Policy) → Bearer/Bandwidth/QoS → Host/Application/DNS;
3. **Segmentation**: ping/mtr/traceroute hop by hop from source to destination, packet capture or mirroring segment by segment - "**Which hop starts to lose/begins to be blocked**";
4. **Forensic**: `display interface` (packet error/utilization), MAC table/ARP table/routing table, OSPF/BGP neighbor and LSDB, ACL count, CPU/memory/alarm, log, packet capture (tcpdump/Wireshark/device port-mirror);
5. **Closed loop**: Locate root cause → Stop loss/change → Verify recovery → Review and prevention (change review, monitoring alarm, documentation).

**Key points of common scenarios**:
- **Jitter/Instability** (see Q78): layering + hardware/optical power/packet errors + loop/MAC drift + routing flap + congestion/QoS packet loss + line packet loss (segmented mtr) + asymmetric routing + application/server; packet capture to see TCP retransmission/out of order.
- **Loop** (see Q79): Broadcast storm + MAC drift + CPU high + port traffic abnormality; `display mac-address`, log TC/MAC drift, shutdown isolation dichotomy; STP/edge port/BPDU protection/storm-control.
- **Hardware troubleshooting** (see Q80): Optical module/optical fiber/optical power/RX/TX, duplex/rate, packet error (CRC/giant/runts), port/board/power supply/fan/temperature, single board reset/active/standby switchover, BMC/SEL; MTU belongs to the protocol layer and is not hardware, but it will be disguised as hardware packet loss.
- **Old hotel/park network is slow** (see Q81): speed test (wired/wireless, busy/idle), bandwidth/concurrency/speed limit/P2P, wireless interference/channel/AP old/coverage, access to 100M/network cable, loop, DNS/application; countermeasures include "capacity expansion/speed limit/QoS/AP upgrade + 5G frequency band/wired backhaul/authentication/optimized DNS".
- **DHCP relay cannot get address** (see 6.1): PC/Access/Relay/Server segment packet capture.
- **Optical port cannot come up** (see 1.7): Status → Optical power → Transceiver → Module matching → Loopback.
- **Unable to log in/Unable to ping** (see 9.5).
- **OSPF/BGP neighbors cannot get up** (see 3.6/4.7).

<a id="s63"></a>
### 12.2 Project and experience expression (STAR ​​+ three material cards)

- **Structure**: Background (one sentence) → Objectives/My Responsibilities → What was done (technical details 2–3 points) → Results (numbers/validation) → Reflections/Reapions.
- **Material A: OSPF multi-area experiment** (EVE-NG, 5 routers, Area0 + NSSA + virtual link + redistribution + distribute-list/route-map filtering + LSA observation + troubleshooting) → reflects protocol understanding; shortcomings: simulator, needs to be supplemented truthfully.
- **Material B: OLT automated testing (work project)** (Huawei MA5800 OLT, Python + AW/SAW framework, QoS speed limit/traffic template/ETH line/LACP feature script, specification boundary 512, return code assertion, single board reset/active/standby switchover check, defect raising General Error, AI-assisted script + manual control) → embodies real projects + test thinking + scripting capabilities.
- **Material C: Graduation project check-in APP** (Android/Java + Spring Boot + MySQL + Face AI Lab facial recognition/GPS/WiFi/Bluetooth) → Reflects programming basics and full-stack understanding; to be honest, AI assistance, the difficulty lies in face model integration/front-end and back-end joint debugging.
- **Principles**: Don’t exaggerate, don’t feel like you’re copying the manuscript; when asked, you can expand on the details in two layers (“Why do you do this?” “What pitfalls did you encounter?” “How to verify”); if you don’t know, just say that you are not familiar with it and share the adjacent knowledge.

<a id="s64"></a>
### 12.3 Non-technical but technology-related high-frequency questions and answers

- **"Why choose network/testing" "Career planning" "Are you able to accept business trips/residence/shifts" "Why did you leave your last employer"**: concise and positive, do not complain about the previous employer; emphasize growth demands (exposure to multi-vendor equipment/learn IE, want to do technical in-depth development/delivery/testing); outsourcing/Party A's experience is truthful.
- **Reasons for resignation**: Objective expressions such as seeking development/salary/wanting to be exposed to a larger network/commuting, etc., without belittling; sensitive details will be left out in one stroke.
- **"Do you have any more questions?"** (Rhetorical question): Team equipment and business scenarios? Newcomer training/mentor mechanism? What is the subsequent growth path for the position? What is the biggest challenge in this position so far? Avoid asking about salary/overtime right away.
- **English**: Prepare a 1-minute self-introduction, 1 STAR challenge story (automation environment construction/troubleshooting/project), common technical words (protocol, route, switch, packet loss, latency, configuration, troubleshooting, automation, test case, defect, root cause); speak slowly, keep sentences short, and dare to speak.
- **Resume Authenticity**: Resumes modified by AI tools must be checked item by item; **Every noun written on the resume (CAR, WRR, two-speed three-color bucket, QoS, LACP, Python, OSPF experiment) must be able to explain 3 layers** (what/why/how to measure or how to match); delete those you are not familiar with; admit it frankly and express your understanding when asked, do not make it up.
- **NOC/Duty Scenario** (Apple): Report first, stop losses initially according to SOP, record and leave traces, handover clearly, do not conceal and do not exceed authority; 7×24 shift acceptable; compliance awareness (data does not leave the country, cloud is state-owned in Guizhou and iCloud China operation).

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

---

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
| IBGP Loopback | `peer 2.2.2.2 connect-interface LoopBack0` | `neighbor 2.2.2.2 update-source LoopBack0` |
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

---

<a id="appc"></a>
## Appendix C: Self-examination form (for ticking)

**Technical self-examination (you will only pass if you can speak clearly with your eyes closed)**
- [ ] OSI/TCP-IP layers and protocols (especially which layers OSPF/BGP/DHCP are on)
- [ ] Private network address/special address/mask and anti-mask
- [ ] Layer 2 forwarding 5 steps + MAC table fields + unknown unicast processing
- [ ] Layer 3 forwarding 7 steps (clearing the first message of ARP, return routing, MAC/TTL changes)
- [ ] Differences and configurations of single-arm routing vs SVI
- [ ] Access/Trunk/Hybrid + 802.1Q + QinQ
- [ ] MTU/Fragmentation/PMTUD and VXLAN/GRE overhead
- [ ] Optical module/single-mode multi-mode/optical power troubleshooting
- [ ] IPv4 vs IPv6 (NDP/SLAAC/no broadcast)
- [ ] Comparison of three major categories of routing protocols + EIGRP/IS-IS/OSPF/BGP selection
- [ ] OSPF configuration template + 7 states + 5 types of messages + troubleshooting matrix
- [ ] LSA 1/2/3/4/5/6/7 + Type2 condition + Type4 effect
- [ ] Stub/Totally Stub/NSSA/Totally NSSA + 7→5
- [ ] OSPF multi-area experiment (virtual link, redistribution, filtering) vocabulary
- [ ] BGP four messages/six states/configuration template/neighbor table fields
- [ ] EBGP/IBGP six-point difference + RR/alliance/anti-ring attributes
- [ ] Select 9 routes + equal-cost route conditions + only allow 10 routes for filtering
- [ ] Local_Pref/MED/prepend/Community/PBR scene
- [ ] Link Aggregation Configuration + LACP Field/Selected/Consistency Conditions + Test Points
- [ ] VRRP/HSRP/GLBP comparison + configuration + track
- [ ] STP/RSTP BPDU type + TC + loop phenomenon and troubleshooting
- [ ] Stacking/M-LAG Purpose and Risks
- [ ] DHCP DORA + relay/giaddr/Option82 + Snooping + troubleshooting when the address cannot be obtained
- [ ] 3A/RADIUS/TACACS+/SSH configuration framework
- [ ] PoE standards and power
- [ ] IGMP v1/v2/v3 + PIM-DM/SM + (*,G)/(S,G)/RPF + multicast test method
- [ ] OLT/ONU/PON/GPON + business concept
- [ ] ACL number/rule/placement + route-map difference + PBR/routing policy/static
- [ ] Firewall security domain/policy/session/NAT/HA + security device list + equal protection
- [ ] Complete steps for server security detection
- [ ] Spine-Leaf + East-West/North-South + Traditional three-layer comparison
- [ ] VXLAN/EVPN/SDN/SD-Access/SD-WAN + MPLS L3VPN
- [ ] Virtualization Type1/2 + vMotion/HA/DRS + Network Mode
- [ ] RAID Number + Hot Spare/Rebuild/RAID≠Backup
- [ ] Database high availability solution (MHA/MGR/Patroni)
- [ ] CDN/IDC site selection + European architecture + global monitoring indicators
- [ ] Linux command map + permissions + disk full/inode/deleted but not released
- [ ] Linux hardware view + network configuration (nmcli/netplan)
- [ ] Can’t log in if ping works / Can’t log in if ping works Two troubleshooting chains
- [ ] Python network library + AW/SAW + AI script focuses on + AI’s impact on network workers
- [ ] Testing process/defect elements/use case design method
- [ ] QoS composition + PQ/WRR/SP+WRR + WRED + CAR/GTS
- [ ] srTCM/trTCM judgment + 80% speed limit and 100% expectation and assertion
- [ ] Defect Story (512/513 General Error) + Hard Case (Environment/ONT/Residual)
- [ ] Jitter/Loop/Hardware/Hotel Network Troubleshooting Framework
- [ ] 2 STAR projects + English challenge stories + rhetorical questions

**Expression and Materials**
- [ ] Self-examination of resume word by word, all technical words can say "what/why/what I have done"
- [ ] Prepare 2–3 rhetorical questions
- [ ] Prepare a 1-minute self-introduction and a 1-minute self-introduction in English
- [ ] Understand the target company’s business and position direction (outsourcing customers/vendors/cloud factories/testing teams)
- [ ] Mentality: If you don't know how, you can honestly say "I don't understand this very well. My understanding is..." and share the adjacent knowledge.

> **Good luck with the interview. ** Remember: What the interviewer assesses is not how much you have memorized, but whether you really understand it + whether it can be transferred to the scene**; honesty + structured expression + a well-explained project are more convincing than a pile of concepts.