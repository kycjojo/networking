# Silabus Master Cisco Networking (0 → Expert)

Daftar lengkap **semua materi yang perlu dipelajari** dari nol hingga level Expert (**CCIE / CCDE**). Gunakan checkbox `- [ ]` untuk menandai materi yang sudah kamu kuasai (teori + praktik).

---

## Fase 0: Fondasi IT & Dasar Komputer (`00-fondasi-it/`)

### 0.1 Sistem Bilangan & Data
- [ ] Konsep Bit, Byte, Kilobyte vs Kilobit (Bandwidth vs Storage)
- [ ] Konversi Desimal ↔ Biner (terutama 8-bit: 0–255)
- [ ] Konversi Desimal ↔ Heksadesimal & Biner ↔ Heksadesimal
- [ ] Operasi Logika Bitwise dasar (`AND`, `OR`) — dasar cara kerja Subnet Mask

### 0.2 Sistem Operasi & CLI Dasar
- [x] Pengenalan Windows Command Prompt & PowerShell untuk jaringan (`ipconfig`, `ping`, `tracert`, `nslookup`, `arp -a`, `netstat`, `route print`)
- [x] Dasar Linux CLI (`pwd`, `ls`, `cd`, `cat`, `grep`, `nano`/`vim`, `sudo`, file permissions)
- [x] Dasar perintah jaringan di Linux (`ip a`, `ip route`, `ss`, `ping`, `traceroute`, `dig`, `curl`)
- [x] Pengenalan SSH & Telnet (remote access menggunakan PuTTY / Windows Terminal / OpenSSH)

### 0.3 Virtualisasi & Hardware Dasar
- [ ] Cara kerja NIC (Network Interface Card), Modem, Router, Switch, Access Point
- [ ] Konsep Virtualisasi (Hypervisor Type 1 vs Type 2: VMware Workstation / VirtualBox)
- [ ] Mode jaringan VM (NAT, Bridged, Host-Only, Internal Network)

---

## Fase 1: Dasar Networking (`01-dasar-networking/`)

### 1.1 Konsep & Model Jaringan
- [ ] Jenis jaringan: LAN, WAN, MAN, CAN, SOHO, Campus, Data Center, Cloud
- [ ] Topologi fisik & logis (Star, Mesh, Partial Mesh, Spine-Leaf, Two-Tier, Three-Tier)
- [ ] **OSI Model (7 Layer):** Physical, Data Link, Network, Transport, Session, Presentation, Application
- [ ] **TCP/IP Model** & perbandingannya dengan OSI Model
- [ ] Proses **Encapsulation & Decapsulation** (Data → Segment → Packet → Frame → Bits)

### 1.2 Layer 1 (Physical) & Layer 2 (Data Link)
- [ ] Media kabel tembaga: UTP (Cat5e/Cat6/Cat6a), Straight-Through vs Crossover, Auto-MDIX, PoE (Power over Ethernet)
- [ ] Media Fiber Optic: Single-Mode (SMF) vs Multi-Mode (MMF), konektor (LC, SC), SFP/SFP+/QSFP
- [ ] Ethernet Standard & struktur **Ethernet Frame** (Preamble, Dest MAC, Src MAC, Type/Length, Payload, FCS)
- [ ] **MAC Address** (OUI, Unicast, Broadcast `FF:FF:FF:FF:FF:FF`, Multicast)
- [ ] Cara kerja Hub vs Switch (Collision Domain vs Broadcast Domain)
- [ ] Cara kerja Switch: MAC Address Learning, Forwarding, Flooding, Filtering, Aging
- [ ] **ARP (Address Resolution Protocol)** & Proxy ARP & Gratuitous ARP

### 1.3 Layer 3 (Network) — IPv4 & Subnetting
- [ ] Struktur **IPv4 Header** (TTL, Protocol, Src/Dst IP, Fragmentation, Checksum)
- [ ] IPv4 Addressing: Network ID, Host ID, Broadcast Address
- [ ] Classful (Class A, B, C, D, E) vs Classless (**CIDR**)
- [ ] Private IP (RFC 1918), Public IP, Loopback (`127.0.0.0/8`), APIPA (`169.254.0.0/16`), CGNAT (`100.64.0.0/10`)
- [ ] **Subnetting IPv4 (FLSM & VLSM)** — wajib lancar hitung cepat tanpa kalkulator
- [ ] **Route Summarization (Supernetting)**
- [ ] **ICMP** (Echo Request/Reply, Destination Unreachable, Time Exceeded — cara kerja `ping` & `traceroute`)

### 1.4 Layer 3 — IPv6 Dasar
- [ ] Alasan migrasi ke IPv6 & struktur **IPv6 Header**
- [ ] Format penulisan & aturan kompresi alamat IPv6 (`::`, leading zero)
- [ ] Jenis alamat IPv6: Global Unicast (`2000::/3`), Unique Local (`FC00::/7`), Link-Local (`FE80::/10`), Multicast (`FF00::/8`), Anycast
- [ ] **NDP (Neighbor Discovery Protocol)** (pengganti ARP di IPv6: NS, NA, RS, RA)
- [ ] **SLAAC** & EUI-64 vs DHCPv6 (Stateless & Stateful)
- [ ] Subnetting IPv6 dasar

### 1.5 Layer 4 (Transport) & Aplikasi Dasar
- [ ] **TCP:** 3-Way Handshake (SYN, SYN-ACK, ACK), Termination (FIN/RST), Sequence & Ack numbers, Flow Control (Windowing), Retransmission
- [ ] **UDP:** Connectionless, low overhead, kapan pakai UDP vs TCP
- [ ] **Port Numbers** (Well-known 0–1023, Registered, Ephemeral) & protokol populer (FTP, SSH, Telnet, SMTP, DNS, DHCP, HTTP/HTTPS, POP3/IMAP, SNMP, NTP, Syslog, TFTP)

---

## Fase 2: Associate Level — CCNA (`02-ccna-associate/`)

### 2.1 Cisco IOS Fundamentals & Device Management
- [ ] Arsitektur perangkat Cisco (ROM, Flash, NVRAM, RAM, Boot sequence)
- [ ] Mode CLI Cisco IOS (User EXEC, Privileged EXEC, Global Config, Interface/Line Config)
- [ ] Konfigurasi dasar: Hostname, Banner, Password, `enable secret`, `service password-encryption`
- [ ] Konfigurasi **SSHv2** (domain-name, crypto key RSA, local user, `transport input ssh`)
- [ ] Manajemen file konfigurasi (`running-config` vs `startup-config`, backup/restore via TFTP/FTP/SCP)
- [ ] Upgrade Cisco IOS image & Password Recovery
- [ ] Layer 2 Discovery Protocols: **CDP** & **LLDP**
- [ ] **NTP** (Network Time Protocol — Server, Client, Stratum)
- [ ] **Syslog** (Severity levels 0–7, logging ke server)
- [ ] **SNMP** (v2c vs v3, MIB, OID, Polling vs Trap)

### 2.2 Switching (Layer 2)
- [ ] **VLAN** (Access port, Data VLAN, Voice VLAN, Default VLAN, Management VLAN)
- [ ] **Trunking (IEEE 802.1Q):** Tagging, Native VLAN, Allowed VLAN list, DTP (Dynamic Trunking Protocol)
- [ ] **Inter-VLAN Routing:** Router-on-a-Stick (Subinterface) vs Layer 3 Switch (**SVI** & Routed Port `no switchport`)
- [ ] **Spanning Tree Protocol (STP 802.1D):** Root Bridge election, Root Port, Designated Port, Blocking Port, Port States, Timers
- [ ] **Rapid STP (RSTP 802.1w / Rapid PVST+):** Port Roles, Port States, Link Types
- [ ] STP Toolkit: **PortFast**, **BPDU Guard**, Root Guard, Loop Guard
- [ ] **EtherChannel (Link Aggregation):** LACP (802.3ad), PAgP, Static (`on`), Layer 2 vs Layer 3 EtherChannel, Load Balancing methods

### 2.3 Routing (Layer 3)
- [ ] Proses Forwarding Router (Routing Table lookup, **Longest Prefix Match**, Recursive Lookup)
- [ ] **Administrative Distance (AD)** & **Metric**
- [ ] **Static Routing** (IPv4 & IPv6): Network route, Host route (`/32` & `/128`), Default route (`0.0.0.0/0` & `::/0`), Floating Static Route
- [ ] Konsep Dynamic Routing: IGP vs EGP, Distance Vector vs Link-State vs Path Vector
- [ ] **OSPFv2 (Single-Area):** Router ID, Neighbor adjacency (7 states), Hello/Dead timers, DR/BDR election, Cost & Reference Bandwidth, Passive Interface, Default Route Origination
- [ ] **FHRP (First Hop Redundancy Protocol):** Konsep HSRP, VRRP, GLBP; Konfigurasi HSRP (Active/Standby, Priority, Preempt, Virtual IP/MAC)

### 2.4 IP Services
- [ ] **DHCP:** Proses DORA, Cisco IOS sebagai DHCP Server, DHCP Client, dan **DHCP Relay Agent** (`ip helper-address`)
- [ ] **DNS:** Cara kerja DNS Resolution, Record types (A, AAAA, CNAME, MX, PTR, NS)
- [ ] **NAT & PAT:** Inside Local, Inside Global, Outside Local, Outside Global; Static NAT, Dynamic NAT, PAT (Overload)
- [ ] **QoS Dasar:** Konsep Classification, Marking (DSCP/CoS), Congestion Management (Queuing), Policing vs Shaping

### 2.5 Security Fundamentals
- [ ] **ACL (Access Control List):** Standard ACL, Extended ACL, Numbered vs Named ACL, Wildcard Mask, penempatan ACL yang tepat
- [ ] Layer 2 Security: **Port Security** (Static, Dynamic, Sticky, Violation modes: Protect/Restrict/Shutdown)
- [ ] **DHCP Snooping** (Trusted vs Untrusted port, Binding table)
- [ ] **DAI (Dynamic ARP Inspection)**
- [ ] Konsep **AAA** (Authentication, Authorization, Accounting), **RADIUS vs TACACS+**
- [ ] Konsep **VPN** (Site-to-Site IPsec VPN, Remote Access VPN)
- [ ] Konsep Firewall, IPS/IDS, dan ancaman jaringan umum (MITM, Spoofing, DoS/DDoS, Phishing, Social Engineering)

### 2.6 Wireless LAN (WLAN)
- [ ] Konsep RF (2.4 GHz vs 5 GHz vs 6 GHz, Channels, Non-overlapping channels, SSID, BSS, ESS)
- [ ] Arsitektur Wireless Cisco: Autonomous AP, Split-MAC dengan **WLC** (Wireless LAN Controller), **CAPWAP** tunnel, FlexConnect
- [ ] Mode AP (Local, FlexConnect, Monitor, Sniffer, Rogue Detector)
- [ ] Keamanan Wireless: WPA2-Personal (PSK), WPA2-Enterprise (802.1X/RADIUS), WPA3
- [ ] Konfigurasi dasar WLC (GUI): VLAN, Interface, WLAN, Security

### 2.7 Pengenalan Automation & Programmability
- [ ] Traditional Networking vs **SDN** (Control Plane, Data Plane, Management Plane)
- [ ] Controller-based Networking: **Cisco Catalyst Center (DNA Center)** & SDA/SD-WAN overview
- [ ] Format data: **JSON**, **XML**, **YAML**
- [ ] Konsep **REST API** (HTTP Methods: GET, POST, PUT, PATCH, DELETE; Status Codes; Authentication)
- [ ] Pengenalan Configuration Management Tools (Ansible, Puppet, Chef, Terraform)

---

## Fase 3: Real-World Lab Engineering & Linux (`03-lab-engineering-linux/`)

### 3.1 Lab Emulation (Pindah dari Packet Tracer ke Real OS)
- [ ] Instalasi & konfigurasi **EVE-NG** / **Cisco Modeling Labs (CML)** / **GNS3**
- [ ] Manajemen image perangkat (IOSv, IOSvL2, IOS-XE CSR1000v / Cat8000v, NX-OS, Linux host)
- [ ] Menghubungkan lab virtual ke jaringan lokal/internet (Cloud/Management interface)

### 3.2 Packet Analysis (Wireshark)
- [ ] Capture filter vs Display filter di Wireshark
- [ ] Analisis paket: ARP, ICMP, DHCP DORA, DNS, TCP 3-Way Handshake & Retransmission
- [ ] Analisis paket protokol routing & switching: STP BPDU, 802.1Q VLAN tag, OSPF Hello/DBD/LSR/LSU, BGP Open/Update
- [ ] Menggunakan `tcpdump` di Linux untuk capture dari CLI

### 3.3 Linux & Tools Operasional Network Engineer
- [ ] Linux sebagai Router/Host lab (`netplan` / `nmcli`, IP forwarding, `iptables`/`nftables` dasar)
- [ ] Bandwidth & latency testing: `iperf3`, `mtr`, `fping`
- [ ] **Git & GitHub:** Version control untuk menyimpan konfigurasi & script (`init`, `add`, `commit`, `branch`, `merge`, `push`)
- [ ] **Dokumentasi & IPAM:** Membuat topologi profesional (Draw.io) & pengenalan **NetBox** (Source of Truth)
- [ ] **Monitoring & Logging:** Setup dasar SNMP/Syslog/Grafana/Zabbix atau LibreNMS

---

## Fase 4: Professional Level — CCNP Enterprise Core / ENCOR (`04-ccnp-enterprise-core/`)

### 4.1 Enterprise Network Architecture
- [ ] Desain Campus: 2-Tier (Collapsed Core) vs 3-Tier (Access, Distribution, Core), Layer 2 vs Layer 3 Access
- [ ] High Availability: **NSF/SSO**, **StackWise / StackWise Virtual**, **VSS**, Redundant Supervisors
- [ ] Arsitektur Switching: **CEF (Cisco Express Forwarding)** — RIB vs FIB vs Adjacency Table, TCAM
- [ ] Desain WAN: MPLS, Internet VPN, Broadband, Hybrid WAN
- [ ] Arsitektur **Cisco SD-Access** (Underlay, Overlay: LISP + VXLAN, Control/Border/Edge Nodes, Fabric-in-a-Box, Cisco ISE & Catalyst Center)
- [ ] Arsitektur **Cisco SD-WAN** (vManage, vSmart, vBond, vEdge/cEdge, OMP, TLOC, Color)

### 4.2 Virtualization
- [ ] **VRF-Lite** (Virtual Routing and Forwarding — isolasi routing table dalam 1 router)
- [ ] **GRE Tunnel** & GRE over IPsec
- [ ] **IPsec Site-to-Site VPN** (IKEv1 vs IKEv2, Phase 1 & Phase 2, Crypto Map vs **VTI / Virtual Tunnel Interface**)
- [ ] Konsep Overlay Tunneling: **LISP** & **VXLAN**

### 4.3 Infrastructure (Switching & Routing Lanjutan)
- [ ] **MSTP (Multiple Spanning Tree Protocol 802.1s)** & integrasi dengan PVST+
- [ ] **EIGRP Lanjutan:** DUAL algorithm (FD, RD/AD, Successor, Feasible Successor), Unequal-Cost Load Balancing (`variance`), Classic vs Named Mode, Summarization, Stub
- [ ] **OSPF Multi-Area:** Area 0 (Backbone), ABR, ASBR, **LSA Types (1, 2, 3, 4, 5, 7)**
- [ ] **OSPF Special Area Types:** Stub, Totally Stubby, NSSA, Totally NSSA
- [ ] **OSPF Network Types:** Broadcast, Non-Broadcast, Point-to-Point, Point-to-Multipoint
- [ ] **OSPFv3** (IPv6 & Address Families)
- [ ] **eBGP Dasar:** Autonomous System (Public vs Private), BGP Neighbor States, TCP 179, `network` command, `next-hop-self`, Best Path Selection dasar

### 4.4 Multicast, QoS & Network Assurance
- [ ] **IP Multicast:** Alamat Multicast (`224.0.0.0/4`), IGMPv2/v3, IGMP Snooping, **PIM Dense Mode vs PIM Sparse Mode**, Rendezvous Point (Static RP, Auto-RP, BSR)
- [ ] **QoS Mendalam:** Trust boundaries, PHB (EF, AF, CS), Classification & Marking (NBAR2, MQC), **CBWFQ**, **LLQ**, **WRED**, Policing vs Shaping
- [ ] **Network Assurance & Telemetry:** **NetFlow** & Flexible NetFlow, **SPAN / RSPAN / ERSPAN**, **IP SLA** + Object Tracking, **EEM (Embedded Event Manager)**

### 4.5 Enterprise Security
- [ ] **CoPP (Control Plane Policing)** untuk melindungi CPU router
- [ ] **uRPF (Unicast Reverse Path Forwarding)** (Strict vs Loose mode)
- [ ] **802.1X / MAB**, Cisco **TrustSec (SGT)**, **MACsec**
- [ ] Konfigurasi AAA (TACACS+ / RADIUS) & Role-Based CLI Access (RBAC)
- [ ] Wireless Enterprise: Roaming (Layer 2 & Layer 3), RRM (Radio Resource Management), Location Services, Wireless Security lanjutan

---

## Fase 5: Professional Level — Advanced Routing & Troubleshooting / ENARSI (`05-ccnp-advanced-routing-enarsi/`)

### 5.1 Advanced IGP (EIGRP & OSPF)
- [ ] **Route Filtering:** Distribute-list, **Prefix-list**, **Route-map**, Offset-list, AD manipulation
- [ ] **Policy-Based Routing (PBR)**
- [ ] **Route Redistribution:** Redistribusi 1 titik vs multi-titik (Mutual Redistribution), mencegah Routing Loop & Suboptimal Routing menggunakan **Route Tagging** dan Administrative Distance
- [ ] OSPF Virtual Links, Authentication (MD5/SHA), Route Filtering di ABR (`area filter-list`) & ASBR
- [ ] **BFD (Bidirectional Forwarding Detection)** untuk deteksi link putus dalam milidetik

### 5.2 BGP Lanjutan (Wajib Expert)
- [ ] **iBGP vs eBGP:** Split Horizon rule, Full Mesh requirement, **Route Reflector (RR)**, **Confederation**
- [ ] **BGP Path Attributes & Best Path Selection (urutan lengkap):** Weight, Local Preference, Locally Originated, AS-Path, Origin, MED, eBGP over iBGP, IGP Metric, Oldest/Router-ID
- [ ] Manipulasi trafik masuk (Inbound) & keluar (Outbound) dengan AS-Path Prepending, Local Pref, MED, dan **BGP Communities** (Standard, Well-Known: `no-export`, `no-advertise`, `local-as`)
- [ ] BGP Filtering: Prefix-list, Distribute-list, **AS-Path Access-list (Regex)**, Route-map
- [ ] **BGP Peer Groups / Peer Templates**, Soft Reconfiguration vs Route Refresh, Route Dampening, Maximum-Prefix
- [ ] **MP-BGP (Multiprotocol BGP):** Address Families (IPv4 Unicast, IPv6 Unicast, VPNv4, VPNv6)

### 5.3 WAN, VPN & MPLS
- [ ] **DMVPN (Dynamic Multipoint VPN):** mGRE, NHRP, IPsec; perbedaan **Phase 1, Phase 2, dan Phase 3** (`ip nhrp shortcut` & `ip nhrp redirect`); menjalankan EIGRP/OSPF/BGP di atas DMVPN
- [ ] **MPLS Fundamentals:** Label format, LSR, LER (PE/P/CE), **LDP (Label Distribution Protocol)**, LIB, LFIB, PHP (Penultimate Hop Popping)
- [ ] **MPLS Layer 3 VPN:** VRF di PE, **RD (Route Distinguisher)**, **RT (Route Target)**, **MP-BGP (VPNv4)** antar PE, PE-CE Routing (Static, OSPF Sham-link, EIGRP SoO, eBGP `as-override` / `allowas-in`)

### 5.4 Troubleshooting Sistematis
- [ ] Metodologi Troubleshooting (Top-Down, Bottom-Up, Divide & Conquer, Follow the Path)
- [ ] Troubleshooting masalah kompleks: MTU/MSS mismatch, Asymmetric Routing, BGP Blackholing, OSPF Stuck in EXSTART/INIT, Redistribution Loop, MPLS Label Break

---

## Fase 6: Network Automation & Cloud Networking (`06-network-automation-cloud/`)

### 6.1 Python untuk Network Engineer
- [ ] Python Core: Tipe data, List, Dictionary, Loops, Functions, File Handling (CSV, JSON, YAML), Error Handling (`try/except`), Regex
- [ ] **Netmiko:** Otomasi SSH, kirim perintah `show` & `config` ke banyak perangkat sekaligus, parsing output dengan **TextFSM / NTC-Templates**
- [ ] **NAPALM:** Multi-vendor automation (`get_facts`, `get_interfaces`, `compare_config`, `commit_config`, `rollback`)
- [ ] **Nornir:** Parallel/multi-threaded automation framework di Python
- [ ] **pyATS & Genie:** Automated network testing, snapshot state sebelum & sesudah perubahan (pre-check / post-check)

### 6.2 API, Model-Driven Programmability & IaC
- [ ] **YANG Data Models** (OpenConfig vs Native Cisco YANG)
- [ ] **NETCONF** (XML over SSH port 830) menggunakan `ncclient`
- [ ] **RESTCONF** (JSON/XML over HTTPS) menggunakan `requests` / Postman
- [ ] **gNMI & Model-Driven Telemetry (MDT):** Streaming telemetry modern pengganti SNMP
- [ ] **Ansible untuk Networking:** Inventory, Playbooks, Roles, **Jinja2 Templates** untuk generate konfigurasi otomatis, Cisco IOS/NX-OS/IOS-XE collections
- [ ] **Terraform:** Infrastructure as Code untuk Cloud & perangkat jaringan (Cisco ACI / Catalyst Center / Meraki / Cloud)
- [ ] **NetDevOps & CI/CD:** GitLab CI / GitHub Actions + Batfish (pre-deployment network validation)

### 6.3 Cloud Networking (Hybrid & Multi-Cloud)
- [ ] Konsep Cloud Networking (AWS VPC / Azure VNet / GCP VPC): Subnets, Route Tables, Internet Gateway, NAT Gateway, Security Groups / NSG
- [ ] Interkoneksi Cloud: VPC Peering, **Transit Gateway / Virtual WAN**, Site-to-Site VPN ke On-Premises, **AWS Direct Connect / Azure ExpressRoute**
- [ ] Deploy virtual router Cisco (Catalyst 8000V) di Cloud & integrasi Cisco SD-WAN Cloud OnRamp

---

## Fase 7: Expert Level — CCIE (`07-ccie-expert/`)

*Fokus utama di bawah ini mengacu pada **CCIE Enterprise Infrastructure** (plus cabang opsional di akhir).*

### 7.1 Deep Dive Protokol & RFC Mastery
- [ ] Membaca & memahami RFC inti: RFC 2328 (OSPFv2), RFC 4271 (BGP-4), RFC 4364 (MPLS L3VPN), RFC 7348 (VXLAN)
- [ ] Fast Convergence & High Availability: **OSPF/IS-IS Fast Reroute (LFA / TI-LFA)**, **BGP PIC (Prefix Independent Convergence)**, Graceful Restart, BFD tuning
- [ ] **IS-IS Protocol:** Level 1 / Level 2, NET address, LSP, DIS, perbandingan mendalam IS-IS vs OSPF (dipakai di Underlay SD-Access & Service Provider)
- [ ] **BGP-EVPN & VXLAN:** Control plane EVPN (Route Types 2, 3, 5), Anycast Gateway, Spine-Leaf Fabric

### 7.2 Cisco SD-Access & SD-WAN Tingkat Expert
- [ ] **SD-WAN Deep Dive:**
  - Control Policy (Topology: Hub-and-Spoke, Mesh, Custom; Service Chaining Firewall)
  - Data Policy (Traffic Engineering, **Application-Aware Routing / AAR**, Direct Internet Access / DIA)
  - Localized Policy (QoS, ACL, Route Policies)
  - Multi-Region & TLOC Extensions, Integrasi BGP/OSPF di Service VPN
- [ ] **SD-Access Deep Dive:**
  - LAN Automation, Multi-Site Fabric (SD-Access Transit vs IP Transit)
  - Integrasi penuh **Cisco ISE** untuk Dynamic Segmentation (VN & SGT), Policy Extended Nodes, Layer 2 Flooding & Multicast di Fabric

### 7.3 Advanced MPLS, Multicast & IPv6
- [ ] **Inter-AS MPLS VPN** (Option A, B, C) & Carrier Supporting Carrier (CsC)
- [ ] **Multicast Lanjutan:** Anycast RP dengan **MSDP**, Bi-Directional PIM, SSM (Source-Specific Multicast), Multicast VPN (mVPN)
- [ ] **IPv6 Transition & Advanced Routing:** NAT64, 6PE/6VPE, IPv6 Multicast, IPv6 First-Hop Security (RA Guard, DHCPv6 Guard)

### 7.4 CCIE Lab Exam Readiness (Design + Deploy/Operate/Optimize)
- [ ] Latihan **Module 1 (Design — 3 jam):** Analisis dokumen email/topologi klien, memilih desain optimal dengan mempertimbangkan skalabilitas, resiliensi, dan batasan perangkat
- [ ] Latihan **Module 2 (DOO — 5 jam):** Konfigurasi end-to-end topologi besar (20–40+ node), troubleshooting berlapis di bawah tekanan waktu, penggunaan Python/Ansible di dalam lab untuk mempercepat konfigurasi & verifikasi

### 7.5 Cabang Spesialisasi Expert Lainnya (Opsional Sesuai Karir)
- [ ] **Jalur Security (CCIE Security):** Cisco Secure Firewall (FTD/FMC), Cisco ISE mendalam, VPN (FlexVPN, GETVPN, AnyConnect), Email/Web Security, Stealthwatch/SNA
- [ ] **Jalur Data Center (CCIE Data Center):** Nexus NX-OS, **vPC (Virtual Port Channel)**, **VXLAN BGP EVPN**, **Cisco ACI** (APIC, Tenants, EPG, Contracts, Multi-Pod/Multi-Site), Storage Networking (FCoE/FC)
- [ ] **Jalur Service Provider (CCIE SP):** IOS-XR, IS-IS skala besar, **Segment Routing (SR-MPLS & SRv6)**, MPLS-TE, Carrier-Grade NAT, EVPN-VPWS/ELAN, RPKI/BGP Security

---

## Fase 8: Principal Architect & Multi-Vendor (`08-ccde-architect-multivendor/`)

### 8.1 Network Architecture & CCDE (Cisco Certified Design Expert)
- [ ] **Business-Driven Design:** Menerjemahkan kebutuhan bisnis (SLA, RTO/RPO, CAPEX/OPEX, compliance, timeline merger/akuisisi) menjadi arsitektur teknis
- [ ] Analisis Trade-off Arsitektur: Complexity vs Resiliency, Modularity, Scalability, Failure Domain Isolation
- [ ] Perencanaan Migrasi **Zero-Downtime** (cutover strategy, rollback plan, parallel build)
- [ ] Penulisan Dokumen Arsitektur Profesional: **HLD (High-Level Design)**, **LLD (Low-Level Design)**, **NIP/MOP (Method of Procedure)**, BoM (Bill of Materials)

### 8.2 Multi-Vendor Mastery (Standar Principal Engineer)
- [ ] **Arista (EOS):** Spine-Leaf Data Center, MLAG, EVPN-VXLAN, CloudVision
- [ ] **Juniper (Junos):** Candidate config (`commit check`, `commit confirmed`), Routing Policy, SRX/MX/QFX
- [ ] **Next-Gen Firewall:** Palo Alto Networks (PAN-OS) & Fortinet (FortiGate) — Security Policies, App-ID, HA, SD-WAN
- [ ] **Load Balancing & Application Delivery:** F5 BIG-IP / HAProxy / NGINX (L4/L7 Load Balancing, SSL Offloading, GSLB)
- [ ] **Security Architecture:** Zero Trust Network Access (ZTNA), SASE, Micro-segmentation
