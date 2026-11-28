# Hardware and Software Inventory

## Verified from Cisco `show version` (28 Nov 2026)

| Item | Observed |
|---|---|
| Switch model | Cisco WS-C3560-48TS |
| Software image family | C3560-IPBASE-M |
| IOS | 12.2(25)SEB4 |
| Bootloader | C3560-HBOOT-M 12.2(25r)SEC |
| CPU | PowerPC405 |
| Ethernet | 48 × FastEthernet |
| Uplinks | 4 × GigabitEthernet (SFP) |
| Device name | JPSwitch |
| Uptime at capture | ~1 day |
| Password recovery | Enabled |

Sensitive identifiers (including device serial numbers) deliberately omitted.

### Limitations and verification notes
- This 2005-era IOS is obsolete; keep administrative access isolated.
- IP Base and specific image version constrain Layer 3 and security features. Verify command support before relying on a feature.
- The 48 copper access ports are 10/100 Mbps. Gigabit uplinks require appropriate SFP media.
- Not a PoE model.
- **Do not assume OSPF, BGP, SSH, IPv6 routing or LLDP is supported** without image/feature verification.
- Mac confirmed by user: **Intel processor, 32 GB or more RAM, macOS Monterey 12.7.6**, with 1 TB storage. Exact Mac model, network interfaces, gateway configuration, SMB permissions, and available storage space remain unverified.
- A Windows laptop has 32+ GB RAM; specific host/edition must be documented before planning virtualization and Active Directory clients.

## Other equipment (user inventory)
- Mac: Intel, 32 GB+ RAM, 1 TB storage, macOS 12.7.6; intended Wi-Fi gateway and NAS.
- Lenovo ThinkPad running Windows 11; used for console access.
- Microsoft Surface running Windows 11; lab workstation.
- Home Wi-Fi internet.
- Console and Ethernet cables.

## Next evidence to collect
```text
Cisco:
show interfaces status
show vlan brief
show ip interface brief
show mac address-table
show running-config (sanitize before publishing)

macOS:
networksetup -listallhardwareports
ifconfig

Windows:
ipconfig /all
```
Never commit raw personal network identifiers, secrets, or unsanitized configs.
