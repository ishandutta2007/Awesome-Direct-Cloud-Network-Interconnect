<div align="center">

![Awesome Direct Cloud Network Interconnect](./assets/banner.svg)

<p>
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Direct-Cloud-Network-Interconnect/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Direct-Cloud-Network-Interconnect?style=flat-square" alt="GitHub Stars"/></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

# 🚀 Awesome Direct Cloud Network Interconnect

## 🌐 Top Direct Cloud Network Interconnect Ecosystem (Private Peering, NaaS, BGP & Multi-Cloud Transit)

**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects**  
*Focused on Private Cloud Peering, Network-as-a-Service (NaaS), BGP Routing Daemons, Multi-Cloud Transit Routers, eBPF/DPDK Data Planes & Encrypted WireGuard/IPsec Fabrics*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Direct Cloud Network Interconnects**. These solutions establish deterministic, high-bandwidth, low-latency private connectivity between on-premises datacenters, colocation facilities, edge PoPs, and multi-cloud VPCs—bypassing the congested public internet via dedicated Layer 1/Layer 2 circuits, software-defined interconnection fabrics, BGP/BFD dynamic routing, and high-throughput encrypted transit overlays.

**Examples** include AWS Direct Connect, Microsoft Azure ExpressRoute, Google Cloud Interconnect, Cloudflare Network Interconnect, Equinix Fabric, Megaport, PacketFabric, Console Connect, Alkira, and Aviatrix.

**Open-source emphasis**: This section features major active projects for self-hosting, carrier-grade BGP/OSPF routing daemons, DPDK/VPP/eBPF virtual transit routers, open white-box switch NOS, and multi-cloud encrypted overlay fabrics — ideal for network engineers, cloud architects, SREs, and Peering/NOC teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 🌐 Sector Overview & Market Dynamics

The global **Network-as-a-Service (NaaS)** market is valued at **$34.58B–$39.96B in 2026** (growing at ~21%–27% CAGR), while the **Cloud & Data Center Interconnect (DCI)** segment stands at **$16.48B–$18.62B in 2026** driven by AI data center builds and multi-cloud architectures. The sector is **moderately concentrated at the top**—with hyperscalers (AWS, Microsoft, Google), colocation giants (Equinix), and Tier-1 carriers controlling core physical on-ramps—while remaining **moderately fragmented underneath** across specialized NaaS fabrics, SD-WAN vendors, and multi-cloud transit platforms.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Company Size (Valuation / Revenue) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Azure ExpressRoute](https://microsoft.com)** | Private connectivity service linking on-premises networks into Microsoft Azure and Microsoft 365 over dedicated, redundant Layer 3 BGP circuits. | ~$3T+ market cap / ~$250B+ annual revenue | $0/mo base port fee for ExpressRoute Local (metered egress ~$0.025–$0.05+/GB); ~$55–$300+/mo for Standard circuit | No permanent free tier; new Azure accounts can apply standard $200 / 30-day Azure free trial credits toward ExpressRoute charges |
| **[AWS Direct Connect](https://amazon.com)** | Dedicated private fiber connectivity establishing direct BGP peering from on-premises routers or colocation cages into AWS Direct Connect Gateways, Transit Gateways, and VPCs. | ~$2T+ market cap / ~$600B+ annual revenue | ~$0.03/hr for 50 Mbps Hosted Connection; $0.30/hr (~$219/mo) for 1 Gbps Dedicated Port | No AWS Free Tier; port-hour billing starts upon provisioning (or 90 days after request) |
| **[Google Cloud Interconnect (Dedicated & Partner)](https://google.com)** | Enterprise private connectivity extending on-premises networks directly into Google's global network edge via 10 Gbps or 100 Gbps Dedicated Interconnects or Partner Interconnects. | ~$2T+ market cap / ~$350B+ annual revenue | $0.10/hr (~$72–$73/mo) for a 50 Mbps–10 Gbps VLAN attachment | No free tier for Interconnect ports or VLAN attachments; Cloud Router BGP management is free & first 3 Network Connectivity Center spokes have $0 spoke-hour fee |
| **[Cloudflare Network Interconnect (CNI)](https://cloudflare.com)** | Direct physical or virtual partner interconnection linking on-premises networks directly to Cloudflare's global Anycast edge across 300+ cities for lower latency, private peering, and inline DDoS protection. | ~$125B market cap / ~$2.7B–$2.8B TTM revenue | $0/mo port fee (requires Cloudflare Enterprise plan) | No self-serve free tier; CNI ports are $0 for Enterprise customers (third-party cross-connect/partner fees still apply) |
| **[Equinix Fabric](https://equinix.com)** | Software-defined interconnection platform connecting physical colocation infrastructure, network edge virtual devices, and cloud on-ramps globally via API or portal. | ~$97B market cap / ~$10.06B TTM revenue | ~$500–$1,000+/mo for a 1G/10G physical port (12-mo min); VCs from ~$50–$150/mo (50 Mbps–1 Gbps) | No permanent free tier for physical ports; 3-month promotional trials available on select add-ons (e.g., Internet Access over Fabric) and lab/trial tiers for Fabric Cloud Router |
| **[Aviatrix](https://aviatrix.com)** | Cloud networking and security platform providing an encrypted, high-throughput multi-cloud transit architecture with centralized BGP control, visibility, and deterministic routing. | ~$2B peak private valuation / ~$65M–$85M+ est. ARR | ~$0.01/hr per Aviatrix Base Unit (ABU); ~$0.14–$0.70/hr for gateway/tunnel components on AWS Marketplace | 30-day free trial license on AWS Marketplace for up to 10 Aviatrix Gateways (underlying AWS EC2/networking costs still apply) |
| **[PacketFabric](https://packetfabric.com)** | Cloud-scale Network-as-a-Service (NaaS) backbone offering instant provisioning of dedicated point-to-point circuits, hybrid cloud interconnects, and multi-cloud routing. | ~$1.9B implied private valuation / ~$25M–$35M est. ARR | ~$325–$400/mo for a 1 Gbps port (month-to-month; ~$178.75/mo on 36-mo term) | Free portal registration, pricing/bandwidth calculators, and API/Terraform sandbox (no free live circuits) |
| **[Megaport](https://megaport.com)** | On-demand Network-as-a-Service (NaaS) platform enabling software-defined Layer 2/Layer 3 interconnections and Megaport Cloud Routers (MCR) between colocation datacenters and major cloud providers. | ~$1B+ market cap (ASX: MP1) / ~$210M USD FY26 revenue | ~$500–$615/mo for a 1 Gbps Port (month-to-month) | Portal account & pricing calculator are free; occasional 30-day promotional trials for Port/MCR via partners/AWS Marketplace (no permanent free tier) |
| **[Alkira](https://alkira.com)** | Network Infrastructure-as-a-Service (NIaaS) platform delivering a unified multi-cloud network backbone with integrated routing, segmentation, firewalling, and Direct Connect/ExpressRoute on-ramps. | Acquired by Lumen for $475M (May 2026) / ~$30M est. pre-acquisition revenue | Pay-as-you-go consumption pricing (billed per CXP, connector, and bandwidth; no long-term commit required) | No self-service free trial; evaluations offered via guided technical demos and custom Proof of Concept (PoC) sandboxes |
| **[Console Connect (PCCW Global)](https://consoleconnect.com)** | Automated software-defined interconnection platform built on a global Tier 1 IP network providing direct Layer 2/Layer 3 links to cloud providers, IXPs, and enterprise datacenters. | Subsidiary of PCCW/HKT (standalone revenue not broken out) | Pay-as-you-go (daily/weekly/monthly) via portal calculator; requires Access Port | Free portal account, live pricing calculator, and guided platform demos (no free tier for live network ports) |

---

## 🛠️ Open-Source GitHub Projects

- **[Tailscale](https://github.com/tailscale/tailscale)** [![GitHub stars](https://img.shields.io/github/stars/tailscale/tailscale?style=social&color=white)](https://github.com/tailscale/tailscale/stargazers)  
  Zero-config WireGuard-based mesh VPN and subnet router enabling encrypted, direct peer-to-peer connectivity across on-premises networks and multi-cloud VPCs.

- **[Cilium](https://github.com/cilium/cilium)** [![GitHub stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  eBPF-based networking, observability, and security platform for Kubernetes with native BGP control plane, ClusterMesh, and high-performance cloud-native routing.

- **[NetBox](https://github.com/netbox-community/netbox)** [![GitHub stars](https://img.shields.io/github/stars/netbox-community/netbox?style=social&color=white)](https://github.com/netbox-community/netbox/stargazers)  
  Leading open-source IPAM and DCIM source of truth for documenting cross-connects, fiber patch panels, ASNs, and cloud interconnect VLANs.

- **[SoftEther VPN](https://github.com/SoftEtherVPN/SoftEtherVPN)** [![GitHub stars](https://img.shields.io/github/stars/SoftEtherVPN/SoftEtherVPN?style=social&color=white)](https://github.com/SoftEtherVPN/SoftEtherVPN/stargazers)  
  Multi-protocol open-source VPN and virtual Layer 2 Ethernet bridging software capable of extending Layer 2 segments into cloud environments.

- **[iperf3](https://github.com/esnet/iperf)** [![GitHub stars](https://img.shields.io/github/stars/esnet/iperf?style=social&color=white)](https://github.com/esnet/iperf/stargazers)  
  Industry-standard open-source network throughput, jitter, and packet-loss benchmarking tool for certifying dedicated cloud interconnect circuits.

- **[Katran](https://github.com/facebookincubator/katran)** [![GitHub stars](https://img.shields.io/github/stars/facebookincubator/katran?style=social&color=white)](https://github.com/facebookincubator/katran/stargazers)  
  High-performance, XDP/eBPF-powered Layer 4 load balancer and packet forwarder built by Meta for scalable edge and interconnect topologies.

- **[OPNsense](https://github.com/opnsense/core)** [![GitHub stars](https://img.shields.io/github/stars/opnsense/core?style=social&color=white)](https://github.com/opnsense/core/stargazers)  
  Open-source FreeBSD-based firewall and edge routing platform supporting FRRouting (BGP/OSPF/BFD), WireGuard, IPsec, and CARP high availability for hybrid cloud gateways.

- **[DPDK (Data Plane Development Kit)](https://github.com/DPDK/dpdk)** [![GitHub stars](https://img.shields.io/github/stars/DPDK/dpdk?style=social&color=white)](https://github.com/DPDK/dpdk/stargazers)  
  Linux Foundation open-source libraries and NIC drivers enabling kernel-bypass packet processing for deterministic, line-rate cloud interconnect routers.

- **[FRRouting (FRR)](https://github.com/FRRouting/frr)** [![GitHub stars](https://img.shields.io/github/stars/FRRouting/frr?style=social&color=white)](https://github.com/FRRouting/frr/stargazers)  
  Flagship open-source IP routing protocol suite for Linux and Unix implementing BGP, OSPF, IS-IS, BFD, EVPN, and VRF—widely used as the core BGP peering engine for cloud interconnect gateways.

- **[GoBGP](https://github.com/osrg/gobgp)** [![GitHub stars](https://img.shields.io/github/stars/osrg/gobgp?style=social&color=white)](https://github.com/osrg/gobgp/stargazers)  
  Modern open-source BGP implementation written in Go featuring native gRPC/REST APIs for programmatic prefix advertisement, traffic engineering, and automated failover.

- **[Open vSwitch (OVS)](https://github.com/openvswitch/ovs)** [![GitHub stars](https://img.shields.io/github/stars/openvswitch/ovs?style=social&color=white)](https://github.com/openvswitch/ovs/stargazers)  
  Production-grade open-source multilayer virtual switch and network virtualization control plane supporting VXLAN, Geneve, GRE tunnels, and software-defined cloud backbones.

- **[strongSwan](https://github.com/strongswan/strongswan)** [![GitHub stars](https://img.shields.io/github/stars/strongswan/strongswan?style=social&color=white)](https://github.com/strongswan/strongswan/stargazers)  
  Enterprise-grade open-source IPsec-based VPN solution widely used for encrypted site-to-site cloud interconnects and BGP-over-IPsec tunnels.

- **[SONiC (Software for Open Networking in the Cloud)](https://github.com/sonic-net/SONiC)** [![GitHub stars](https://img.shields.io/github/stars/sonic-net/SONiC?style=social&color=white)](https://github.com/sonic-net/SONiC/stargazers)  
  Linux-based open-source network operating system initiated by Microsoft for bare-metal datacenter switches and cloud interconnect border routers.

- **[Submariner](https://github.com/submariner-io/submariner)** [![GitHub stars](https://img.shields.io/github/stars/submariner-io/submariner?style=social&color=white)](https://github.com/submariner-io/submariner/stargazers)  
  CNCF open-source tool enabling direct, encrypted Layer 3 networking and cross-cluster service discovery between Kubernetes clusters across different cloud providers and datacenters.

- **[ExaBGP](https://github.com/Exa-Networks/exabgp)** [![GitHub stars](https://img.shields.io/github/stars/Exa-Networks/exabgp?style=social&color=white)](https://github.com/Exa-Networks/exabgp/stargazers)  
  Programmable Python BGP engine allowing network automation controllers and health-check scripts to dynamically inject or withdraw interconnect routes in real time.

- **[WireGuard](https://github.com/WireGuard/wireguard-linux)** [![GitHub stars](https://img.shields.io/github/stars/WireGuard/wireguard-linux?style=social&color=white)](https://github.com/WireGuard/wireguard-linux/stargazers)  
  Fast, modern, and lean kernel-space encrypted VPN tunnel ideal for low-overhead point-to-point cloud interconnect overlays.

- **[FD.io VPP (Vector Packet Processing)](https://github.com/FDio/vpp)** [![GitHub stars](https://img.shields.io/github/stars/FDio/vpp?style=social&color=white)](https://github.com/FDio/vpp/stargazers)  
  Ultra-high-speed user-space packet forwarding and virtual router stack built on DPDK capable of routing tens of millions of packets per second for multi-cloud transit gateways.

- **[Routinator (NLnet Labs RPKI)](https://github.com/NLnetLabs/routinator)** [![GitHub stars](https://img.shields.io/github/stars/NLnetLabs/routinator?style=social&color=white)](https://github.com/NLnetLabs/routinator/stargazers)  
  Fast, memory-safe open-source RPKI Relying Party software written in Rust for cryptographically validating BGP route origins on external cloud and IXP peering sessions.

- **[Peering Manager](https://github.com/peering-manager/peering-manager)** [![GitHub stars](https://img.shields.io/github/stars/peering-manager/peering-manager?style=social&color=white)](https://github.com/peering-manager/peering-manager/stargazers)  
  Open-source BGP session and peering management web platform automating router configurations via PeeringDB and NAPALM.

- **[VyOS](https://github.com/vyos/vyos-1x)** [![GitHub stars](https://img.shields.io/github/stars/vyos/vyos-1x?style=social&color=white)](https://github.com/vyos/vyos-1x/stargazers)  
  Open-source Linux-based network operating system providing enterprise BGP routing (FRR), IPsec/WireGuard site-to-site VPNs, VRF isolation, and policy-based routing via a JunOS-style CLI.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Direct-Cloud-Network-Interconnect&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Direct-Cloud-Network-Interconnect&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Direct Cloud Network Interconnect**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your network engineering, cloud, and SRE teams

☕ **Support my work:** [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
