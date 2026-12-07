# Verification Evidence

## Firewall policy checkpoint — December 6, 2026

I reviewed WAN, LAN, OPT1, OPT2, OPT3 and Floating rules; created the network alias **MED_OTHER_ZONE**; and applied a logged IPv4 block on LAN above the default allow rule. Four ICMP probes from **10.10.10.103** to pfSense's SOC address **10.10.20.1** received no replies, and four matching firewall-log entries attribute the drops to the custom rule. A subsequent external ICMP test to **1.1.1.1** returned 4/4 replies with 0% loss.

This verifies one blocked flow to a firewall-owned address and preserved external IPv4 ICMP. It does not yet establish endpoint-to-endpoint isolation, CLINICAL/ATTACK blocking, TCP/UDP enforcement, post-change DNS/HTTPS behaviour, IPv6 isolation or a complete least-privilege egress policy. See the [firewall policy journal and screenshots](12-firewall-policy-and-validation.md).


## Current milestone — December 6, 2026

The active management VM is **MED-UBUNTU-02**, with Linux hostname **med-ubuntu-02**, replacing MED-UBUNTU-01 after loss of its login password. The original VM was retained and renamed MED-UBUNTU-01-OLD according to the operator. Historical October screenshots remain unchanged.

| Check | Observed result |
|---|---|
| OS | Ubuntu Desktop 24.04.5 LTS on Hyper-V |
| CORP interface | eth0 UP; 10.10.10.103/24 |
| Default route | 10.10.10.1 via eth0; proto dhcp |
| Gateway ICMP | 4 sent, 4 received; 0% loss |
| Internet ICMP to 1.1.1.1 | 4 sent, 4 received; 0% loss; average 27.509 ms |
| DNS query ubuntu.com | IPv4 and IPv6 answers returned |
| Current DNS server | 10.10.10.1; local suffix home.arpa |
| pfSense administration | Login page and authenticated user manager/dashboard reached; password change and subsequent login reported successful |
| pfSense interfaces | WAN 172.23.0.40; LAN 10.10.10.1; OPT1 10.10.20.1; OPT2 10.10.30.1; OPT3 10.10.40.1; all UP |
| Backup | Configuration downloaded, operator-confirmed; encryption was instructed but final selection/file contents were not independently verified |

DNSSEC validation and encrypted DNS transport were not used for the displayed lookup. IPv6 answers do not establish IPv6 connectivity. Browser screenshots show “Not Secure”; HTTPS management has not been verified. A DHCP route is observed, but the server lease table and complete pool remain unverified. Link-UP states do not prove inter-zone isolation.

Next: inspect **Firewall → Rules → LAN**, document the existing rules, implement the approved least-privilege policy, and capture allowed/blocked flow tests. Recovery validation, an off-VM backup copy, Ubuntu updates and hardening remain pending. The private configuration backup and passwords are excluded from this repository.

## Pending security validation

| Control | Status |
|---|---|
| Rule review and initial IPv4 block | Verified for the documented rule; complete least-privilege policy pending |
| Allowed/blocked inter-zone test matrix | Pending |
| HTTPS management verification | Pending |
| Backup encryption and off-VM copy | Not independently verified |
| Restore test | Pending |
| SOC telemetry and endpoint hardening | Planned |

See [current screenshots](11-ubuntu-rebuild-and-network-validation.md) and [historical evidence register](04-evidence-register.md). The original Ubuntu ISO-detachment screenshot applies to MED-UBUNTU-01, not MED-UBUNTU-02 or FW01.
