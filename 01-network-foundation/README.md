# Project 01 — Small Business Network and Centralized NAS

**State:** In progress (planning and hardware identification).  
**Business:** Northstar Technologies (fictional).

## Business requirement
Connect two Windows workstations to a managed Cisco switch, share internet through a Mac if technically feasible, and deploy the Mac's storage as an SMB NAS with departmental access controls.

## Existing lab hardware
- Cisco Catalyst WS-C3560-48TS, IOS 12.2(25)SEB4 IP Base
- Intel Mac, 32 GB+ RAM, 1 TB storage, macOS Monterey 12.7.6 (gateway/NAS target)
- Lenovo ThinkPad and Microsoft Surface running Windows 11
- Wi-Fi upstream; Ethernet connections and console access

## Target architecture
```mermaid
flowchart TD
   WAN((Internet)) --> R[Existing Wi-Fi router]
   R -. Wi-Fi .-> M[Mac: gateway / SMB NAS]
   M -- Ethernet, Fa0/48 previously observed --> SW[Cisco Catalyst 3560]
   SW --> L[ThinkPad: admin]
   SW --> S[Surface: client]
```

This is **not a verified as-built topology**. Port assignments and IP subnets need confirmation.

## Practical phases
1. **Inventory:** `show version`, `show interfaces status`, `show vlan brief`, `show ip interface brief`, `show mac address-table`.
2. **Gateway:** Verify Mac's Wi-Fi upstream and Ethernet DHCP/NAT using macOS Internet Sharing; test workstation addresses and internet.
3. **Traffic:** Observe MAC learning, ARP, ICMP, DHCP and DNS in Cisco CLI/Wireshark.
4. **NAS:** Enable macOS File Sharing/SMB; create dedicated user accounts; mount mapped drives on Windows; test writes and denials.
5. **Management:** Configure a simple access VLAN and optional SVI only after baseline verification.
6. **Security:** Restrict file permissions, harden management/unused ports, sanitize logs.
7. **Troubleshooting:** Induce controlled failures, capture symptoms and fixes; benchmark NAS transfer rates.
8. **Publish:** Update evidence and video script, then post only verified demonstrations.

## Success criteria
- Both Windows clients have correct addresses and can ping the lab gateway.
- Required clients can reach the internet through the intended path.
- SMB share works from Windows with authenticated users.
- Restricted share denies an unauthorized account.
- Switch MAC-learning and interface status are observable.
- Document actual measured performance and at least one solved fault.

## Technical caveats
- Mac gateway setup and internet sharing behavior may vary with macOS version and hardware.
- Cisco FastEthernet access ports top out at 100 Mbps nominal (12.5 MB/s line-rate ceiling before overhead).
- A single 1 TB storage device is **not** a redundant backup system.
- Windows 11 Home cannot join traditional Active Directory; later labs may use suitable client VMs.
- The legacy IOS is unsuitable for internet-exposed management.
- Do not assume the switch supports all advanced routing/security protocols.

## Documentation
- [Monterey SMB NAS deployment lab](mac-monterey-smb-nas.md)
- [Verification checklist](verification.md)
- [Troubleshooting journal](troubleshooting.md)
- [LinkedIn video script](linkedin-video-script.md)
- [Hardware details](../docs/HARDWARE.md)
- [Addressing plan](../docs/NETWORK-PLAN.md)
