# Master Project Progress

**Last update:** 2026-11-28

Legend: Not started → Learning → Configuring → Troubleshooting → Verified → Documented → Published → Mastered.

| Lab | Objective | State | Evidence / next action |
|---|---|---|---|
| 01.01 | Inventory Cisco hardware and software | Learning | `show version` supplied; hardware identified; baseline incomplete |
| 01.02 | Verify physical links, addressing, gateway | Not started | Await `show interfaces status`, `show ip interface brief` |
| 01.03 | MAC table, ARP, ICMP, packet captures | Not started | Real captures needed |
| 01.04 | Mac SMB/NAS and Windows client access | Learning | macOS Monterey 12.7.6, Intel, 32 GB+ confirmed by user; [NAS deployment guide](../01-network-foundation/mac-monterey-smb-nas.md) drafted; preflight and implementation pending |
| 01.05 | VLAN basics and switch management | Not started | Verify feature/config compatibility |
| 01.06 | NAS permissions and switch security | Not started | Users and ACL plan |
| 01.07 | Fault diagnosis and performance tests | Not started | Capture objective evidence |
| 01.08 | GitHub README and LinkedIn demonstration | Not started | Initial documentation exists; final video pending |

GitHub repository scaffolding and project plan are documentation activity, **not proof of functional lab deployment**.

## Evidence policy
Link the exact sanitized config, screenshot or text output after each verified task. Do not publish actual credentials, private keys, internal identifiers, or sensitive packet captures.

## Next action
Run read-only switch inventory commands and identify Mac Wi-Fi/Ethernet interfaces before making configuration changes.
