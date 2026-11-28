# Project 01 — LinkedIn Video Plan

**Working title:** Building a Small Business Network with Cisco Switching and Mac NAS  
**Target length:** ~90–120 seconds  
**State:** Draft. Record after real verification; remove any sentence that tests cannot support.

## Shot list
| Time | Visual evidence | Narration focus |
|---|---|---|
| 0:00–0:10 | Actual physical lab | Business problem and personal learning goal |
| 0:10–0:25 | As-built architecture | Cisco switch, Wi-Fi gateway, SMB NAS, Windows clients |
| 0:25–0:45 | Cisco command output | `show interfaces status`, `show mac address-table` |
| 0:45–1:00 | Ping, `ipconfig`, Wireshark | IPv4, ARP, DHCP and traffic validation |
| 1:00–1:25 | Real network drive + transfer | Mac SMB file service |
| 1:25–1:45 | Real permission-denied test | Access control and security |
| 1:45–2:00 | GitHub documentation | Testing evidence, challenges and next project |

## Conditional narration draft

> I'm building a practical enterprise IT home lab to develop networking and infrastructure administration skills. For this first project, I used a Cisco Catalyst 3560, two Windows workstations and a Mac designed to provide internet gateway and NAS services.
>
> I started by inspecting the switch hardware and IOS software, then documented the network topology. My implementation work explores how Ethernet switching, IP addressing, ARP, DHCP, DNS and NAT provide connectivity.
>
> [Only after verified:] I configured SMB shares on the Mac, connected both Windows workstations and tested departmental file permissions. I also inspected Cisco MAC address learning and captured real packets to understand traffic flow.
>
> I documented the configurations, tests, troubleshooting and lessons learned in this GitHub repository. Next, I'll expand the lab with VLANs and network segmentation.

## LinkedIn post outline
- Problem: a small business needs managed network access and shared storage.
- Equipment: list exact models and deployed services.
- Evidence: actual connectivity, NAS and access-control verification.
- Learning: one specific error and how it was diagnosed.
- Link: this GitHub project.
- Next: VLAN segmentation and inter-VLAN routing.

Do not disclose personal IPs, MACs, serial numbers, passwords or real identities from packet captures.
