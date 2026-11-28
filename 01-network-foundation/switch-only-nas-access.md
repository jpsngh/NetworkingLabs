# Lab 01.05 — Restrict SMB to the Cisco Switch LAN

**Status:** Discovery only — no firewall changes applied or verified.

## Security objective
Allow authenticated SMB file sharing to the Mac only from clients on the private downstream Ethernet LAN behind the Cisco Catalyst 3560. Deny SMB access from upstream home Wi-Fi clients.

The switch alone does not enforce this policy: the Mac has an upstream Wi-Fi interface and downstream Ethernet/Internet Sharing interface. A local SMB share can otherwise be reachable through multiple Mac interfaces.

## Critical safety constraint
**Preserve macOS Internet Sharing, NAT, DHCP and current routing.** macOS Internet Sharing uses PF anchors, so never blindly run `pfctl -F all`, disable PF, replace `/etc/pf.conf`, or turn off Internet Sharing.

### Discovery (read-only)
On the Mac:
```bash
networksetup -listallhardwareports
ifconfig
sudo pfctl -s info
sudo pfctl -a com.apple -s rules
```
Record the Wi-Fi interface, downstream Ethernet or bridge interface (often `bridge100`), interface IP/subnet, and PF status. Do not publish unredacted MAC addresses. Inspect actual Mac routes/NAT and existing rules before selecting an anchor.

### Policy (planned)
1. Restrict incoming SMB TCP 445 (and legacy TCP 139 if enabled) to the verified downstream switch interface/subnet.
2. Block SMB initiation from the upstream Wi-Fi interface and other untrusted networks.
3. Use a narrowly scoped custom PF anchor and test rule syntax and rule ordering; do not replace Apple's NAT rules.
4. Preserve normal client forwarding/DHCP/DNS.
5. Require dedicated SMB users; disable guest and anonymous access.
6. Verify access succeeds from the Surface/ThinkPad **over switch Ethernet**, and fails from a device connected **only to upstream Wi-Fi**.
7. Recheck internet connectivity and NAS sharing after every change.
8. Document rollback removing only the custom PF rule and repeat the tests.

### Verification matrix
| Test | Expected | Actual |
|---|---|---|
| Surface via Cisco switch to Mac Ethernet IP TCP/445 | Reachable | Pending |
| Authorized Surface SMB file read/write | Success | Pending |
| Home Wi-Fi-only host to Mac Wi-Fi IP TCP/445 | Blocked | Pending |
| Home Wi-Fi-only host to any routable Mac LAN IP TCP/445 | Blocked | Pending |
| Workstations through Mac to internet | Unchanged | Pending |
| Unauthorized SMB login on switch LAN | Denied | Pending |

**Do not assume the policy works until the actual negative Wi-Fi test and positive Ethernet test succeed.**

### Technical background
- Apple Application Firewall provides app/service permissions, not granular source network policy.
- macOS PF is a packet-level firewall and can match network interfaces, subnets and TCP ports.
- Internet Sharing dynamically manages networking/PF state. Safe custom rules must be compatible with the existing rules and be reversible.
- SMB usually uses TCP 445; check if legacy port 139 is listening as well.

## Next checkpoint
Share redacted interface mappings, Ethernet/bridge subnet and PF status before applying any custom filter. Never paste public IP addresses, hardware MACs or secrets.
