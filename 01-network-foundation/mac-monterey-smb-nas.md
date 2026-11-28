# Lab 01.04 — Deploy macOS Monterey SMB NAS without disrupting Internet Sharing

**Status:** Planning / preflight. No NAS service or client test has been performed yet.  
**Mac hardware:** Intel, 32 GB or more RAM, 1 TB storage, macOS **12.7.6 Monterey** (user-reported 2026-11-28).  
**Objective:** Build an authenticated SMB file server accessible to Windows clients on the Cisco-switch LAN while preserving the Mac's existing Wi-Fi-to-Ethernet gateway.

## Business scenario
Northstar Technologies (fictional) needs shared company documents, a restricted IT share, and an auditably managed file server. The Mac has two roles: gateway and file server. Changes to its routing/DHCP/firewall are out of scope for this lab.

## Target architecture
```mermaid
flowchart TD
  WAN((Internet)) --> R[Home Wi-Fi router]
  R -. Wi-Fi upstream .-> M[Mac Monterey 12.7.6]
  M -- Ethernet, port pending re-verification --> SW[Cisco Catalyst 3560]
  SW --> W1[Windows ThinkPad]
  SW --> W2[Windows Surface]
  M --- NAS[SMB share: CompanyShared / IT / HR]
```
SMB file requests remain on the private Ethernet LAN and terminate at the Mac. Remote/internet SMB exposure is **not required**. Avoid changing Internet Sharing, Ethernet addresses, DHCP settings, NAT or Wi-Fi configuration in this phase.

## Step A — Read-only preflight (do this before enabling anything)
1. Keep existing Internet Sharing and network settings unchanged; note whether both clients still have connectivity.
2. In **Apple menu → System Preferences → Sharing**, note whether **Internet Sharing** is checked, the source interface (should be Wi-Fi) and destination interface (should be Ethernet). Do **not** toggle or reconfigure it.
3. On the Mac, run:
   ```bash
   sw_vers
   networksetup -listallhardwareports
   ifconfig
   netstat -rn -f inet
   df -h /
   ```
   Capture only sanitized relevant interface names, private IPv4/subnets, gateway and available disk space; never share real MAC/serial identifiers in public.
4. On Cisco, run read-only:
   ```text
   show interfaces status
   show vlan brief
   show mac address-table
   ```
5. On Windows (connected to Cisco switch), run `ipconfig /all` and check private IPv4, gateway, DNS. Confirm you can ping the Mac's **Ethernet** IPv4 address. Do not guess an IP. Note: a 169.254.x.x address suggests DHCP did not successfully supply a lease; repair connectivity before SMB tests.
6. Mac security preflight: verify the switch LAN is trusted, that the Mac firewall is not blocking intended file sharing, and that no port-forwarding exposes TCP 445/139 to the internet. Do not disable the firewall globally.

**Stop condition:** If the Mac gateway or client connectivity is currently broken, troubleshoot that first rather than enabling SMB or changing switch VLANs.

## Step B — Create a small dedicated share
Only after preflight passes:
1. In Finder, create `/Users/Shared/Northstar/CompanyShared` (or another directory with enough free space). Keep the initial data nonsensitive test files.
2. In **System Preferences → Users & Groups**, create a dedicated **standard** local user for SMB (e.g. `nas_employee`). Use a unique strong password; do not publish it. Add a second standard lab user for negative permission tests later.
3. Open **System Preferences → Sharing → File Sharing**. Click **+** under Shared Folders and add `CompanyShared`.
4. In the Users/permissions column, explicitly grant the intended account **Read & Write** and set unintended users to **No Access**, where supported. Inspect inherited permissions and any default `Everyone` access; do not assume restrictions.
5. Click **Options…** and check **Share files and folders using SMB**. Under Windows File Sharing, enable only the dedicated SMB user(s), supplying their passwords as prompted. Apple's documentation cautions that Windows-sharing passwords may be stored less securely; use dedicated accounts, limit access and disable sharing for accounts when not needed.
6. Record the SMB server's **Ethernet IPv4** address; do not use the upstream Wi-Fi address for clients behind the Cisco switch.
7. Don't enable AFP, guest login, anonymous shares, remote administration, or port forwarding for this exercise.

## Step C — Windows validation
On Windows File Explorer address bar type `\\<MAC_ETHERNET_IP>\CompanyShared` (replace placeholder with discovered Mac Ethernet IPv4).
- Log in with the dedicated **Mac** local SMB username and password if prompted.
- Confirm authorized user can read and create a small text file.
- Sign out/disconnect mapped credentials before testing a separate account; confirm unauthorized user cannot browse/read/write as intended.
- Optional: map the verified path as a network drive.
- Record actual outcomes, timestamps and sanitized screenshots.

On Windows PowerShell, an optional basic reachability check:
```powershell
Test-NetConnection <MAC_ETHERNET_IP> -Port 445
```
This tests TCP 445 reachability, **not** the correctness of permissions or SMB authentication.

## Step D — Preserve the gateway and verify changes
After enabling SMB:
- From a Windows client: verify default gateway, ping the Mac Ethernet address, resolve a domain using normal DNS, browse an internet website, and access the NAS.
- From the Mac: verify normal Wi-Fi access still works.
- Check Cisco interfaces and MAC learning without making switch changes.
- Record any failure as an incident, not a success.

## Rollback
1. In **System Preferences → Sharing → File Sharing**, uncheck **File Sharing** (or remove only the new test share).
2. Remove only the newly created test user and test folders if no longer needed; preserve data until explicitly backed up.
3. Confirm internet sharing and client connectivity remain as before.
4. Do not toggle Internet Sharing, reset networking, or erase any real data as a rollback strategy.

## Performance and backup
- Your switch's FastEthernet ports top out at 100 Mbps: theoretical 12.5 MB/s before Ethernet/TCP/SMB overhead.
- A single 1 TB Mac disk does **not** provide redundant storage or reliable backup. Schedule a separate external/offline backup and test restoration in a future lab.
- macOS 12 is an older release; isolate SMB to a trusted LAN and keep remote exposure blocked.

## Evidence and portfolio
- Screenshot: macOS Sharing with sensitive identities redacted.
- Sanitized `show interfaces status` and selected Windows IP info.
- Real authorized upload/download test and unauthorized denial.
- Measured transfer timing and discussion of FastEthernet limits.
- Before-and-after gateway connectivity evidence.

## Learning outcomes
CCNA: IP addressing, gateway vs endpoint, DHCP, Ethernet, ARP, TCP/445, local switching, ICMP and troubleshooting.  
Systems administration: SMB service, least-privilege user accounts, file permissions and backup planning.

## References
- Apple: https://support.apple.com/guide/mac-help/share-mac-files-with-windows-users-mchlp1657/mac
- Apple: https://support.apple.com/guide/mac-help/set-up-file-sharing-on-mac-mh17131/mac

**Next checkpoint:** Complete only Step A and share sanitized observations before starting Step B.
