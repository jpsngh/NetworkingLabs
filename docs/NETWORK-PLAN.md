# Network and Addressing Plan

## Project 01: initial flat LAN
The initial lab should be stabilized as a **single, isolated local IPv4 subnet**, with the Mac sharing Wi-Fi internet to Ethernet if supported by its macOS setup.

The precise subnet, gateway, DHCP scope and actual port assignments are **pending discovery**. We will not copy example addresses into working devices until we know their existing values.

| Role | Link | IPv4 | Status |
|---|---|---|---|
| Home Wi-Fi router | Internet/upstream | TBD | Existing |
| Mac Wi-Fi | Upstream | TBD | To verify |
| Mac Ethernet | Switch Fa0/48 (previous session) | TBD | To verify |
| Cisco switch management SVI | LAN | TBD | Not yet configured/verified |
| ThinkPad | Console; Ethernet port TBD | TBD | To verify |
| Surface | Switch port TBD | TBD | To verify |

## Future enterprise segmentation (design only)

| VLAN | Department | Proposed subnet |
|---|---|---|
| 10 | IT | 10.10.10.0/24 |
| 20 | HR | 10.10.20.0/24 |
| 30 | Finance | 10.10.30.0/24 |
| 40 | Sales | 10.10.40.0/24 |
| 50 | Management | 10.10.50.0/24 |
| 60 | Servers | 10.10.60.0/24 |
| 70 | Guest wireless | 10.10.70.0/24 |
| 80 | Security experiments | 10.10.80.0/24 |
| 90 | Network management | 10.10.90.0/24 |
| 100 | DMZ | 10.10.100.0/24 |
| 999 | Unused/native | No user subnet |

**Important:** The Mac's native Internet Sharing does not automatically provide NAT, DHCP or routing for multiple downstream VLAN subnets. A future dedicated router/firewall or supported virtual solution will handle that.

## Traffic path (target)
Workstation → Cisco access port → switch → Mac Ethernet → Mac NAT → Mac Wi-Fi → home router → Internet.

SMB storage requests terminate at the Mac on the lab LAN; they do not require internet access.
