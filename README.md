<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud Networking & Connectivity - Zero-Trust Mesh VPN, SASE, SD-WAN, Multi-Cloud NaaS & eBPF Routing" width="100%" />
</p>

# 🌐 Awesome Cloud Networking & Connectivity

## 🚀 Top Cloud Networking, Zero-Trust Mesh VPN, SASE, SD-WAN & Multi-Cloud Connectivity Ecosystem

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Networking-Connectivity/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Networking-Connectivity?style=flat-square&color=gold" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Networking-Connectivity/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Networking-Connectivity?style=flat-square&color=blue" alt="Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Networking-Connectivity/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-Networking-Connectivity?style=flat-square&color=orange" alt="Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Networking-Connectivity/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-Networking-Connectivity?style=flat-square&color=green" alt="License"/></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>



---



# 🚀 Awesome Cloud Networking & Connectivity



> 🌟 A curated directory of leading Cloud Networking & Connectivity platforms, Zero-Trust Mesh VPN & SASE/SD-WAN clouds, Multi-Cloud Transit & Network-as-a-Service (NaaS) backbones, and open-source WireGuard mesh (`Headscale`, `NetBird`, `Firezone`, `Netmaker`), cloud routers/SDN (`FRRouting`, `OpenWrt`, `OPNsense`, `Cilium`, `VyOS`), and overlay tunnel (`Nebula`, `ZeroTier`, `Cloudflare Tunnel`) repositories.



---



## 📌 Overview



Modern **Cloud Networking & Connectivity** replaces rigid hardware MPLS circuits and perimeter castle-and-moat VPNs with **software-defined multi-cloud transit**, **Zero-Trust WireGuard mesh overlays**, **SASE/SSE edge security**, and **on-demand BGP Network-as-a-Service (NaaS)** interconnects linking AWS, Azure, GCP, OCI, and branch offices globally.



This repository tracks the modern Cloud Networking & Connectivity landscape across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Enterprise cloud networking, SASE/SSE, Zero-Trust mesh VPNs, cloud-managed SD-WAN, and multi-cloud NaaS interconnects (e.g., Oracle Cloud Networking, Cisco Meraki, HPE Aruba Central, Cloudflare One / Magic WAN, Zscaler Zero Trust Exchange, Cato Networks, Tailscale, Aviatrix, Megaport, Alkira).

- 🛠️ **Open-Source GitHub Projects**: Self-hosted WireGuard mesh control planes (`Headscale`, `NetBird`, `Firezone`, `Netmaker`, `wg-easy`), P2P overlay networks (`Nebula`, `ZeroTier`), cloud-native eBPF & BGP routing engines (`Cilium`, `FRRouting`, `BIRD`, `VyOS`, `Open vSwitch`), edge firewall/SD-WAN OS (`OPNsense`, `OpenWrt`), and encrypted reverse tunnels (`frp`, `rathole`, `BoringTun`).



---



## 📑 Table of Contents



- [💡 Core Cloud Networking & Connectivity Concepts](#-core-cloud-networking--connectivity-concepts)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 Core Cloud Networking & Connectivity Concepts



| Concept / Layer | Full Form / Protocol | Primary Focus |

|:---|:---|:---|

| **Zero-Trust Mesh Overlay** | `WireGuard` (`ChaCha20-Poly1305`) + `ICE / STUN / TURN` NAT Traversal | 🔐 Establishing encrypted peer-to-peer tunnels across cloud VPCs, laptops, and containers without opening inbound firewall ports. |

| **SASE, SD-WAN & Cloud NaaS** | Secure Access Service Edge, Software-Defined WAN & `BGP` Interconnects | 🌐 Unifying global private backbone routing, cloud-managed branch Wi-Fi/switches, and private AWS/Azure/GCP/OCI peering. |

| **eBPF & Software-Defined Cloud Routing** | Extended Berkeley Packet Filter (`Cilium`) & Dynamic `BGP / EVPN / VXLAN` | ⚡ Replacing legacy iptables and proprietary transit gateways with programmable kernel-level packet forwarding and L3–L7 policies. |



---



## 📊 Sector Overview & Market Dynamics



> The global Cloud Networking, SASE, and Network-as-a-Service (NaaS) market exceeds **$46 billion+** in 2026 and is projected to surpass **$112 billion by 2033** (**13.5%+ CAGR**), driven by multi-cloud AI cluster interconnects, WireGuard Zero-Trust adoption, and legacy MPLS-to-SASE migrations. The sector is **moderately fragmented** across hyperscaler interconnects, SASE/SD-WAN incumbents, and specialized Zero-Trust mesh/NaaS challengers rather than a single winner-take-all monopoly: enterprise leaders (**Cisco Meraki**, **Cloudflare**, **Oracle Networking**, **HPE Aruba Central**, **Zscaler**, **Cato Networks**, **Tailscale**, **Aviatrix**, **Megaport**, **Alkira**) lead commercial deployments, while open-source platforms (**Headscale**, **NetBird**, **Cilium**, **FRRouting**, **OPNsense**, **Nebula**, **ZeroTier**) give network engineers full sovereignty over their connectivity fabric.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial Cloud Networking, Zero-Trust Connectivity, SASE/SD-WAN, and Multi-Cloud NaaS platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Connectivity Protocols & Cloud Support | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Oracle Cloud Infrastructure (OCI) Networking](https://oracle.com)** | **~$400B+ Parent Market Cap** (NYSE: ORCL) | 🏛️ High-throughput, non-oversubscribed Virtual Cloud Networks (VCN), FastConnect dedicated circuits, Zero-Trust Packet Routing, and multi-cloud interconnects. | VCN, FastConnect (1/10/100/400 Gbps), Site-to-Site VPN, BGP, Azure/GCP/AWS Interconnect | **FastConnect from $0.2125/hr** (1 Gbps port; outbound data **$0.0085/GB** after first 10 TB/mo) | **Permanent Free Tier**: VCN, 2 Load Balancers, Site-to-Site VPN & **10 TB/month outbound data transfer free forever** |

| **[Cisco Meraki](https://cisco.com)** | **~$220B+ Parent Market Cap** (NASDAQ: CSCO; $1.2B acquisition) | 🟢 Cloud-managed networking platform uniting SD-WAN appliances (MX), switches, Wi-Fi 7 access points, and vMX virtual cloud gateways. | Auto VPN (IPsec), SD-WAN, vMX (AWS, Azure, GCP, OCI, Alibaba), BGP, SASE integration | **From ~$150/device/year** (MR/MS Enterprise cloud licenses; MX SD-WAN licenses from **~$250/yr** + hardware) | **Free Trial Only**: **14-day to 30-day** free hardware/cloud evaluation for qualified IT organizations |

| **[Cloudflare (Cloudflare One & Magic WAN)](https://cloudflare.com)** | **~$35B–$45B+ Public Market Cap** (NYSE: NET) | ☁️ Global Anycast network-as-a-service combining Zero-Trust Network Access (ZTNA), Magic WAN/Transit, and Cloudflare Tunnel across 330+ cities. | WireGuard (WARP), Anycast BGP, GRE/IPsec, Cloudflare Tunnel, AWS/Azure/GCP/OCI Direct Connect | **$7/user/month** (Zero Trust Standard; Magic WAN starts at **$2,000+/month** for enterprise) | **Permanent Free Tier**: **Cloudflare Zero Trust Free** covers up to **50 users** + unlimited Cloudflare Tunnels forever |

| **[HPE Aruba Central](https://arubanetworks.com)** | **~$25B+ Parent Market Cap** (NYSE: HPE) | 🟠 AI-powered cloud-native network management and SD-Branch platform orchestrating campus, branch, data center, and cloud EdgeConnect SD-WAN. | EdgeConnect SD-WAN, IPsec/BGP, AWS/Azure/GCP virtual gateways, AIOps, Zero-Trust NAC | **From ~$90/device/year** (Foundation cloud management license; Advanced from **~$150/device/yr**) | **Free Trial Only**: **90-day free trial** of HPE Aruba Central cloud management (up to 10 devices) |

| **[Zscaler Zero Trust Exchange](https://zscaler.com)** | **~$25B–$35B+ Public Market Cap** (NASDAQ: ZS) | 🔵 Cloud-native Zero-Trust Security Service Edge (SSE) replacing legacy VPNs and MPLS with direct-to-cloud workload and user connectivity (**ZPA / ZIA**). | Zscaler Private Access (ZPA), Cloud Connector (AWS/Azure/GCP), TLS/mTLS micro-tunnels | **From ~$15–$20/user/month** (ZIA/ZPA Business annual enterprise subscription) | **Free Trial Only**: **30-day** guided Zero-Trust cloud test-drive and architecture assessment |

| **[Cato Networks](https://catonetworks.com)** | **$3B+ Valuation** ($773M+ raised, private unicorn) | 🟩 Single-vendor SASE Cloud Platform converging global private SLA-backed backbone, SD-WAN edges, ZTNA, FWaaS, and cloud vSockets. | Cato Global Private Backbone, vSocket (AWS, Azure, GCP), IPsec, BGP, SDP Zero-Trust client | **From ~$100/site/month** (10 Mbps–25 Mbps site bandwidth tier) + **~$15/user/month** ZTNA | **Free Trial Only**: **14-day to 30-day** guided SASE cloud test-drive and proof-of-value trial |

| **[Tailscale](https://tailscale.com)** | **$1.5B+ Valuation** ($115M+ raised, Series B/C unicorn) | ⚪ Zero-config mesh VPN built on **WireGuard** enabling instant peer-to-peer connectivity across cloud VPCs, Kubernetes pods, and developer devices. | WireGuard, DERP relays, Subnet Routers, Exit Nodes, MagicDNS, Tailscale SSH, OIDC/SAML SSO | **$6/user/month** (Starter plan; **$18/user/month** Premium) | **Permanent Free Tier**: Personal plan free forever for **3 users and 100 devices** |

---

## 🛠️ Open-Source GitHub Projects

### ⭐ Top Open-Source Repositories (Ranked by Stars)

Curated open-source **WireGuard mesh VPNs**, **eBPF/CNI cloud networking**, **reverse tunnels**, **cloud routers/SDN**, and **edge firewall/SD-WAN** projects, **sorted by GitHub_Stars (descending)**:

| Repository | GitHub_Stars | Category | Core Capabilities |
|:---|:---|:---|:---|
| 🚀 **[fatedier/frp](https://github.com/fatedier/frp)** | <a href="https://github.com/fatedier/frp/stargazers"><img src="https://img.shields.io/github/stars/fatedier/frp?style=social&color=white" alt="GitHub_Stars"/></a> | 🚇 Reverse Tunnel / NAT Traversal | Fast reverse proxy to expose local servers behind NAT or firewalls to the public internet over TCP, UDP, HTTP, and HTTPS. |
| 🔐 **[juanfont/headscale](https://github.com/juanfont/headscale)** | <a href="https://github.com/juanfont/headscale/stargazers"><img src="https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white" alt="GitHub_Stars"/></a> | 🕸️ WireGuard Mesh Control Plane | Open-source, self-hosted implementation of the Tailscale control server for full sovereignty over your WireGuard mesh. |
| ⚡ **[cilium/cilium](https://github.com/cilium/cilium)** | <a href="https://github.com/cilium/cilium/stargazers"><img src="https://img.shields.io/github/stars/cilium/cilium?style=social&color=white" alt="GitHub_Stars"/></a> | 🐝 eBPF Cloud-Native Networking | eBPF-based networking, observability, and security for Kubernetes and multi-cloud clusters (replaces kube-proxy & iptables). |
| 📡 **[openwrt/openwrt](https://github.com/openwrt/openwrt)** | <a href="https://github.com/openwrt/openwrt/stargazers"><img src="https://img.shields.io/github/stars/openwrt/openwrt?style=social&color=white" alt="GitHub_Stars"/></a> | 📶 Embedded Router & Edge OS | Linux-based extensible operating system for embedded routers, edge gateways, WireGuard appliances, and SD-WAN CPEs. |
| 🐦 **[netbirdio/netbird](https://github.com/netbirdio/netbird)** | <a href="https://github.com/netbirdio/netbird/stargazers"><img src="https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white" alt="GitHub_Stars"/></a> | 🔐 Zero-Trust WireGuard Mesh | Combines WireGuard-based overlay networking with Zero-Trust access controls, SSO/MFA, and automated NAT traversal. |
| 🌌 **[slackhq/nebula](https://github.com/slackhq/nebula)** | <a href="https://github.com/slackhq/nebula/stargazers"><img src="https://img.shields.io/github/stars/slackhq/nebula?style=social&color=white" alt="GitHub_Stars"/></a> | 🌐 Scalable P2P Overlay Network | Mutual-TLS authenticated, certificate-based peer-to-peer overlay network built for tens of thousands of cloud and edge hosts. |
| 🌍 **[zerotier/ZeroTierOne](https://github.com/zerotier/ZeroTierOne)** | <a href="https://github.com/zerotier/ZeroTierOne/stargazers"><img src="https://img.shields.io/github/stars/zerotier/ZeroTierOne?style=social&color=white" alt="GitHub_Stars"/></a> | 🔗 Virtual Ethernet & P2P SDN | Global virtual Ethernet switch combining SDN, P2P encrypted tunnels, and multipath WAN bonding across clouds and devices. |
| 🐳 **[wg-easy/wg-easy](https://github.com/wg-easy/wg-easy)** | <a href="https://github.com/wg-easy/wg-easy/stargazers"><img src="https://img.shields.io/github/stars/wg-easy/wg-easy?style=social&color=white" alt="GitHub_Stars"/></a> | 🛠️ Self-Hosted WireGuard UI | All-in-one Dockerized WireGuard VPN server with a clean web admin UI for rapid peer provisioning and QR code configs. |
| 🦀 **[rapiz1/rathole](https://github.com/rapiz1/rathole)** | <a href="https://github.com/rapiz1/rathole/stargazers"><img src="https://img.shields.io/github/stars/rapiz1/rathole?style=social&color=white" alt="GitHub_Stars"/></a> | 🚇 High-Performance Reverse Proxy | Lightweight, high-throughput Rust reverse tunnel for exposing services behind NAT with minimal memory footprint. |
| 🔥 **[firezone/firezone](https://github.com/firezone/firezone)** | <a href="https://github.com/firezone/firezone/stargazers"><img src="https://img.shields.io/github/stars/firezone/firezone?style=social&color=white" alt="GitHub_Stars"/></a> | 🛡️ Zero-Trust Access & WireGuard | Open-source Zero-Trust Network Access (ZTNA) platform built on WireGuard with granular policy enforcement and SSO. |
| 🧩 **[gravitl/netmaker](https://github.com/gravitl/netmaker/stargazers"><img src="https://img.shields.io/github/stars/gravitl/netmaker?style=social&color=white" alt="GitHub_Stars"/></a> | <a href="https://github.com/gravitl/netmaker/stargazers"><img src="https://img.shields.io/github/stars/gravitl/netmaker?style=social&color=white" alt="GitHub_Stars"/></a> | 🕸️ Kernel WireGuard Mesh | Automates fast kernel-space WireGuard mesh networks across multi-cloud VPCs, Kubernetes clusters, and edge sites. |
| 🛡️ **[opnsense/core](https://github.com/opnsense/core)** | <a href="https://github.com/opnsense/core/stargazers"><img src="https://img.shields.io/github/stars/opnsense/core?style=social&color=white" alt="GitHub_Stars"/></a> | 🧱 Open-Source Firewall & SD-WAN | FreeBSD-based enterprise firewall, routing, WireGuard/IPsec VPN, and traffic-shaping platform with web GUI. |
| 🚦 **[FRRouting/frr](https://github.com/FRRouting/frr)** | <a href="https://github.com/FRRouting/frr/stargazers"><img src="https://img.shields.io/github/stars/FRRouting/frr?style=social&color=white" alt="GitHub_Stars"/></a> | 🧭 Cloud BGP / OSPF / EVPN Suite | Full-featured IP routing protocol suite (BGP, OSPF, IS-IS, EVPN, VXLAN) powering cloud data centers and virtual routers. |
| 🦀 **[cloudflare/boringtun](https://github.com/cloudflare/boringtun)** | <a href="https://github.com/cloudflare/boringtun/stargazers"><img src="https://img.shields.io/github/stars/cloudflare/boringtun?style=social&color=white" alt="GitHub_Stars"/></a> | ⚡ Userspace WireGuard in Rust | High-performance, memory-safe userspace implementation of the WireGuard protocol written in Rust by Cloudflare. |
| 🛣️ **[vyos/vyos-1x](https://github.com/vyos/vyos-1x)** | <a href="https://github.com/vyos/vyos-1x/stargazers"><img src="https://img.shields.io/github/stars/vyos/vyos-1x?style=social&color=white" alt="GitHub_Stars"/></a> | ☁️ Virtual Cloud Router OS | Open-source Debian-based network OS for cloud BGP routing, WireGuard/IPsec VPNs, and software-defined WANs. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Networking-Connectivity&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Networking-Connectivity&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud Networking & Connectivity**! 🙌

If you find this directory helpful, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and **sharing** it with your network and DevOps/NetOps teams
- ☕ **Buying me a coffee / Sponsoring** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add new Cloud Networking, SASE, SD-WAN, or Zero-Trust Mesh platforms or open-source repositories.

## ⚖️ Disclaimer

Pricing, valuations, and Stars_Counts are tracked for informational comparison and may change over time. Always verify current enterprise quotes and licensing terms directly with each vendor.
