# Enterprise Networking & IT Infrastructure Home Lab

![Project Status](https://img.shields.io/badge/status-in%20progress-blue)
![CCNA](https://img.shields.io/badge/focus-CCNA%20%26%20Infrastructure-0876c9)
![Environment](https://img.shields.io/badge/environment-physical%20%2B%20virtual-2e8b57)

Hands-on, publicly documented learning journey toward practical network and systems administration. The lab combines a **Cisco Catalyst 3560**, two Windows laptops, and a **Mac** planned to provide internet gateway and SMB NAS services.

> **Progress transparency:** This is a learning environment. Planned configurations are not represented as installed, verified, or professional employment experience.

## Why this project?

The goal is to design, configure, troubleshoot, secure, monitor, and automate a realistic small enterprise environment—not just memorize certification questions. Each lab will include a business scenario, commands and explanations, real verification evidence, troubleshooting notes, and lessons learned.

## Hardware inventory

| Equipment | Known details | Planned / current role |
|---|---|---|
| Cisco Catalyst 3560 | **WS-C3560-48TS**, 48 FastEthernet + 4 Gigabit SFP ports | Managed switch; Layer 3 experiments |
| Cisco IOS | **12.2(25)SEB4**, **IP Base** | Legacy IOS learning environment |
| Mac | 1 TB storage; macOS version not yet recorded | Wi-Fi-to-Ethernet internet gateway, SMB NAS |
| Lenovo ThinkPad | Windows 11; at least one Windows laptop has 32+ GB RAM | Console administration, lab client/virtualization |
| Microsoft Surface | Windows 11 | Lab client, SMB testing |
| Home Wi-Fi | Upstream internet access | External network |

No serial numbers, MAC addresses, real public IPs, or personal secrets are published.

## Project 01: Small Business Network + Centralized NAS

### Business requirement
Provide basic managed switching, connectivity for two employees, shared company files hosted on a Mac, restricted access to sensitive folders, and repeatable troubleshooting and evidence collection.

### Target topology (not yet fully verified)

```mermaid
flowchart TD
  Internet((Internet)) --> Home[Home Wi-Fi Router]
  Home -. Wi-Fi .-> Mac[Mac: Gateway + SMB NAS]
  Mac -- Ethernet / Fa0/48 --> Cisco[Cisco Catalyst 3560]
  Cisco --> ThinkPad[ThinkPad: IT Admin]
  Cisco --> Surface[Surface: Employee]
```

**Known from an earlier console session:** Fa0/48 connected to the Mac; another switch port connected to the Surface. All physical port assignments will be reverified. The Mac's gateway, DHCP/NAT and NAS functionality are implementation goals, not confirmed services.

### Planned milestones

- [x] Identify Cisco hardware and IOS release from `show version`
- [ ] Capture switch port and VLAN baseline
- [ ] Verify Mac gateway and client IP connectivity
- [ ] Inspect ARP, MAC learning, DHCP and DNS behavior
- [ ] Configure and test SMB file sharing on the Mac
- [ ] Test user-level file permissions and network drives
- [ ] Document access VLAN and management interface
- [ ] Capture performance, troubleshooting and security evidence
- [ ] Publish a short technical demonstration video

Start with [Project 01 documentation](01-network-foundation/README.md).

## Learning roadmap

| Phase | Topic | Status |
|---|---|---|
| 01 | Network foundation, switching and Mac NAS | In progress |
| 02 | VLANs, 802.1Q trunking and inter-VLAN routing | Planned |
| 03 | Spanning Tree, EtherChannel and redundancy | Planned |
| 04 | Static routing, OSPF and advanced routing labs | Planned |
| 05 | DNS, DHCP, NAT, SSH, NTP and network services | Planned |
| 06 | Virtualization and virtual networks | Planned |
| 07 | Windows Server and Active Directory | Planned |
| 08 | Linux and NAS administration | Planned |
| 09 | Enterprise wireless networking | Planned |
| 10 | ACLs, firewalls and VPNs | Planned |
| 11 | Defensive security and incident response | Planned |
| 12 | SNMP, Syslog and NOC monitoring | Planned |
| 13 | Python, Ansible and network automation | Planned |
| 14 | Integrated enterprise infrastructure capstone | Planned |

See [the detailed roadmap](docs/ROADMAP.md) and [progress tracker](docs/PROGRESS.md).

## Skills being developed

**Networking:** Cisco IOS, Ethernet, VLANs, IPv4/IPv6, ARP, STP, static routing, OSPF, ACLs, DHCP, DNS and NAT.

**Infrastructure:** SMB/NAS, Windows Server, Active Directory, Linux, virtualization and backups.

**Operations:** troubleshooting, Wireshark, network monitoring, documentation, Python and Ansible.

Some advanced skills require virtual labs because of the aging switch IOS feature set.

## Evidence and documentation standards

Every lab will document:
1. Business requirement and topology
2. Hardware/software and addressing assumptions
3. Configuration and command explanations
4. Actual verification output or screenshots
5. Fault scenarios and how they were diagnosed
6. Security impact and rollback plan
7. Lessons learned and next steps

**Public safety:** Never commit credentials, private keys, personal data, serial numbers, sensitive logs or unsanitized configuration backups. The 2005-era IOS switch should remain on an isolated trusted lab network; do not expose its management services to the internet.

## Portfolio and videos

Each substantial verified project will have a recruiter-friendly README, a concise demonstration, and an accompanying LinkedIn post that describes the work accurately. Scripts are drafts until the features are built and tested.

## Repository navigation

- [Project 01 — Network Foundation & NAS](01-network-foundation/README.md)
- [Roadmap](docs/ROADMAP.md)
- [Lab progress](docs/PROGRESS.md)
- [Hardware and IOS baseline](docs/HARDWARE.md)
- [Network addressing plan](docs/NETWORK-PLAN.md)
- [Project 01 video script](01-network-foundation/linkedin-video-script.md)
- [Documentation template](docs/LAB-TEMPLATE.md)

---
*Personal hands-on learning portfolio; simulated enterprise infrastructure, not a claim of paid professional deployment.*
