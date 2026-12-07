# Verification Evidence

## Current stopping point — December 7, 2026

**Phase 2 remains in progress.** The logged LAN IPv4 block from CORP to `MED_OTHER_ZONE` is applied above the default allow. ICMP probes from MED-UBUNTU-02 (`10.10.10.103`) to pfSense's SOC (`10.10.20.1`), CLINICAL (`10.10.30.1`) and ATTACK (`10.10.40.1`) addresses each received no replies. Matching custom-rule logs confirm all three drops. CORP gateway and external IPv4 ICMP remain reachable, and a post-change `ubuntu.com` DNS query succeeded with Ubuntu's local cache bypassed.

**Resume here:** open `https://ubuntu.com` in Ubuntu Firefox and capture the loaded page. This web-access test was requested but not completed before stopping. Next, validate real inter-zone endpoint/service flows, review IPv6 and remaining broad egress, and preserve an updated private backup. The current evidence does not establish host-to-host isolation, general TCP/UDP enforcement, IPv6 isolation, HTTPS administration or recovery.

[Implementation details and screenshots](12-firewall-policy-and-validation.md).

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
