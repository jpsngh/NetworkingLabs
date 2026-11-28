# Troubleshooting Journal

Only record faults actually encountered and tested.

## Incident template
- **Incident ID / Date:**
- **Impact and symptoms:**
- **Topology / relevant ports:**
- **Initial hypothesis:**
- **Read-only commands and evidence:**
- **Root cause (confirmed, not guessed):**
- **Change / recovery:**
- **Retest:**
- **Preventive control:**
- **Lessons learned:**

## Earlier exploratory observations (not yet verified as current state)
A Windows client previously showed a 169.254.x.x self-assigned IPv4 address while the Mac gateway and switch connectivity were under investigation. This is consistent with DHCP address acquisition failure, but the specific root cause was **not established**. Treat as historical background, not a resolved incident.

Before making changes, check DHCP service availability, VLAN membership, negotiated link, Ethernet interface address, gateway role, and client lease renewal.
