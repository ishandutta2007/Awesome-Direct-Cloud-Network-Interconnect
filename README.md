# Awesome-Direct-Cloud-Network-Interconnect

## Top Direct Cloud Network Interconnect Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Private Cloud Peering, Network-as-a-Service (NaaS), BGP Routing Daemons, Multi-Cloud Transit Routers & Encrypted WireGuard/IPsec Fabrics*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Direct Cloud Network Interconnects**. These solutions establish deterministic, high-bandwidth, low-latency private connectivity between on-premises datacenters, colocation facilities, edge PoPs, and multi-cloud VPCs—bypassing the congested public internet via dedicated Layer 1/Layer 2 circuits, software-defined interconnection fabrics, BGP/BFD dynamic routing, and high-throughput encrypted transit overlays.



**Examples** include Cloudflare Network Interconnect, Megaport, Equinix Fabric, PacketFabric, Console Connect, AWS Direct Connect, Google Cloud Interconnect, Azure ExpressRoute, Alkira, and Aviatrix (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, carrier-grade BGP/OSPF routing daemons, DPDK/VPP virtual transit routers, open white-box switch NOS, and multi-cloud encrypted overlay fabrics — ideal for network engineers, cloud architects, SREs, and Peering/NOC teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Cloudflare Network Interconnect (CNI)](https://cloudflare.com)** | Direct physical or virtual partner interconnection linking on-premises networks directly to Cloudflare's global Anycast edge across 300+ cities for lower latency, private peering, and inline DDoS protection. | $0/mo port fee (requires Cloudflare Enterprise plan) | No self-serve free tier; CNI ports are $0 for Enterprise customers (third-party cross-connect/partner fees still apply) |
| **[Megaport](https://megaport.com)** | On-demand Network-as-a-Service (NaaS) platform enabling software-defined Layer 2/Layer 3 interconnections and Megaport Cloud Routers (MCR) between colocation datacenters and major cloud providers. | ~$500–$615/mo for a 1 Gbps Port (month-to-month) | Portal account & pricing calculator are free; occasional 30-day promotional trials for Port/MCR via partners/AWS Marketplace (no permanent free tier) |
| **[Equinix Fabric](https://equinix.com)** | Software-defined interconnection platform connecting physical colocation infrastructure, network edge virtual devices, and cloud on-ramps globally via API or portal. | ~$500–$1,000+/mo for a 1G/10G physical port (12-mo min); VCs from ~$50–$150/mo (50 Mbps–1 Gbps) | No permanent free tier for physical ports; 3-month promotional trials available on select add-ons (e.g., Internet Access over Fabric) and lab/trial tiers for Fabric Cloud Router |
| **[PacketFabric](https://packetfabric.com)** | Cloud-scale Network-as-a-Service (NaaS) backbone offering instant provisioning of dedicated point-to-point circuits, hybrid cloud interconnects, and multi-cloud routing. | ~$325–$400/mo for a 1 Gbps port (month-to-month; ~$178.75/mo on 36-mo term) | Free portal registration, pricing/bandwidth calculators, and API/Terraform sandbox (no free live circuits) |
| **[Console Connect (PCCW Global)](https://consoleconnect.com)** | Automated software-defined interconnection platform built on a global Tier 1 IP network providing direct Layer 2/Layer 3 links to cloud providers, IXPs, and enterprise datacenters. | Pay-as-you-go (daily/weekly/monthly) via portal calculator; requires Access Port | Free portal account, live pricing calculator, and guided platform demos (no free tier for live network ports) |
| **[AWS Direct Connect](https://amazon.com)** | Dedicated private fiber connectivity establishing direct BGP peering from on-premises routers or colocation cages into AWS Direct Connect Gateways, Transit Gateways, and VPCs. | ~$0.03/hr for 50 Mbps Hosted Connection; $0.30/hr (~$219/mo) for 1 Gbps Dedicated Port | No AWS Free Tier; port-hour billing starts upon provisioning (or 90 days after request) |
| **[Google Cloud Interconnect (Dedicated & Partner)](https://google.com)** | Enterprise private connectivity extending on-premises networks directly into Google's global network edge via 10 Gbps or 100 Gbps Dedicated Interconnects or Partner Interconnects. | $0.10/hr (~$72–$73/mo) for a 50 Mbps–10 Gbps VLAN attachment | No free tier for Interconnect ports or VLAN attachments; Cloud Router BGP management is free & first 3 Network Connectivity Center spokes have $0 spoke-hour fee |
| **[Microsoft Azure ExpressRoute](https://microsoft.com)** | Private connectivity service linking on-premises networks into Microsoft Azure and Microsoft 365 over dedicated, redundant Layer 3 BGP circuits. | $0/mo base port fee for ExpressRoute Local (metered egress ~$0.025–$0.05+/GB); ~$55–$300+/mo for Standard circuit | No permanent free tier; new Azure accounts can apply standard $200 / 30-day Azure free trial credits toward ExpressRoute charges |
| **[Alkira](https://alkira.com)** | Network Infrastructure-as-a-Service (NIaaS) platform delivering a unified multi-cloud network backbone with integrated routing, segmentation, firewalling, and Direct Connect/ExpressRoute on-ramps. | Pay-as-you-go consumption pricing (billed per CXP, connector, and bandwidth; no long-term commit required) | No self-service free trial; evaluations offered via guided technical demos and custom Proof of Concept (PoC) sandboxes |
| **[Aviatrix](https://aviatrix.com)** | Cloud networking and security platform providing an encrypted, high-throughput multi-cloud transit architecture with centralized BGP control, visibility, and deterministic routing. | ~$0.01/hr per Aviatrix Base Unit (ABU); ~$0.14–$0.70/hr for gateway/tunnel components on AWS Marketplace | 30-day free trial license on AWS Marketplace for up to 10 Aviatrix Gateways (underlying AWS EC2/networking costs still apply) |



## Open-Source GitHub Projects



- **[FRRouting (FRR)](https://github.com)**  

  Flagship open-source IP routing protocol suite for Linux and Unix implementing BGP, OSPF, IS-IS, BFD, EVPN, and VRF—widely used as the core BGP peering engine for cloud interconnect gateways.



- **[BIRD Internet Routing Daemon](https://github.com)**  

  High-performance, lightweight open-source routing daemon supporting BGP, OSPF, BFD, and RPKI route origin validation, trusted across Internet Exchange Points (IXPs) and private peering routers.



- **[VyOS](https://github.com)**  

  Open-source Linux-based network operating system providing enterprise BGP routing (FRR), IPsec/WireGuard site-to-site VPNs, VRF isolation, and policy-based routing via a JunOS-style CLI.



- **[FD.io VPP (Vector Packet Processing)](https://github.com)**  

  Ultra-high-speed user-space packet forwarding and virtual router stack built on DPDK capable of routing tens of millions of packets per second for multi-cloud transit gateways.



- **[DPDK (Data Plane Development Kit)](https://github.com)**  

  Linux Foundation open-source libraries and NIC drivers enabling kernel-bypass packet processing for deterministic, line-rate cloud interconnect routers.



- **[SONiC (Software for Open Networking in the Cloud)](https://github.com)**  

  Linux-based open-source network operating system initiated by Microsoft for bare-metal datacenter switches and cloud interconnect border routers.



- **[GoBGP](https://github.com)**  

  Modern open-source BGP implementation written in Go featuring native gRPC/REST APIs for programmatic prefix advertisement, traffic engineering, and automated failover.



- **[ExaBGP](https://github.com)**  

  Programmable Python BGP engine allowing network automation controllers and health-check scripts to dynamically inject or withdraw interconnect routes in real time.



- **[WireGuard](https://github.com)**  

  High-speed, minimal-overhead in-kernel VPN protocol used to build encrypted point-to-point Layer 3 tunnels over private cloud interconnects and multi-cloud VPC backbones.



- **[strongSwan](https://github.com)**  

  Enterprise-grade open-source IKEv1/IKEv2 IPsec daemon supporting route-based VTI/XFRM tunnels and dynamic BGP failover for redundant cloud interconnect encryption.



- **[LibreSwan](https://github.com)**  

  Battle-tested open-source IPsec implementation for Linux offering FIPS-compliant cryptography, hardware offload, and resilient site-to-site cloud VPN gateways.



- **[Netmaker](https://github.com)**  

  Cloud-native open-source virtual networking and mesh SD-WAN controller built on kernel WireGuard for automating fast, encrypted multi-cloud and datacenter-to-cloud transit fabrics.



- **[Nebula (Defined Networking / Slack)](https://github.com)**  

  Scalable open-source overlay network originally created at Slack featuring mutual cryptographic host certificates, NAT traversal, and direct peer-to-peer multi-cloud routing.



- **[NetBird](https://github.com)**  

  Open-source zero-trust networking and WireGuard mesh platform combining SSO identity, automated peer discovery, and private VPC routing gateways.



- **[Headscale](https://github.com)**  

  Self-hosted, open-source implementation of the Tailscale control plane enabling private WireGuard mesh connectivity and subnet routing across multi-cloud environments.



- **[Cilium (Cluster Mesh & BGP Control Plane)](https://github.com)**  

  CNCF eBPF-based networking and security platform enabling native BGP peering with Direct Connect/FastConnect routers and encrypted multi-cloud Kubernetes pod routing.



- **[Submariner](https://github.com)**  

  CNCF open-source tool enabling direct, encrypted Layer 3 networking and cross-cluster service discovery between Kubernetes clusters across different cloud providers and datacenters.



- **[OPNsense](https://github.com)**  

  Open-source FreeBSD-based firewall and edge routing platform supporting FRRouting (BGP/OSPF/BFD), WireGuard, IPsec, and CARP high availability for hybrid cloud gateways.



- **[Open vSwitch (OVS) & OVN](https://github.com)**  

  Production-grade open-source multilayer virtual switch and network virtualization control plane supporting VXLAN, Geneve, GRE tunnels, and software-defined cloud backbones.



- **[Routinator (NLnet Labs RPKI)](https://github.com)**  

  Fast, memory-safe open-source RPKI Relying Party software written in Rust for cryptographically validating BGP route origins on external cloud and IXP peering sessions.



### Additional Strong Open-Source Options



- **[Peering Manager](https://github.com)** — Open-source BGP session and peering management web platform automating router configurations via PeeringDB and NAPALM.

- **[NetBox](https://github.com)** — Leading open-source IPAM and DCIM source of truth for documenting cross-connects, fiber patch panels, ASNs, and cloud interconnect VLANs.

- **[SoftEther VPN](https://github.com)** — Multi-protocol open-source VPN and virtual Layer 2 Ethernet bridging software capable of extending Layer 2 segments into cloud environments.

- **[iperf3](https://github.com)** — Industry-standard open-source network throughput, jitter, and packet-loss benchmarking tool for certifying dedicated cloud interconnect circuits.
