# Roadmap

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

[Current evidence](11-ubuntu-rebuild-and-network-validation.md).


### Completed
- Verified all five interface assignments and four internal gateway addresses.
- Created the CORP management VM on MED-CORP-SW: Generation 2, 4096 MB RAM, 2 vCPU and a dynamically expanding 40 GB VHDX.
- Installed Ubuntu Desktop 24.04.5 LTS, renamed the Hyper-V VM from CORP-WS01 to **MED-UBUNTU-01**, detached the Ubuntu ISO and verified login and desktop boot.
- Published 26 Phase 2 screenshots across the [segmentation journal](08-phase-02-network-segmentation.md) and [Ubuntu deployment journal](10-ubuntu-endpoint-deployment.md).

### Historical October next steps (superseded by current checkpoint)
1. Inspect MED-UBUNTU-01 with `hostnamectl`, `ip -br a` and `ip route`. The Hyper-V display-name change does not verify the Linux guest hostname.
2. Test the CORP gateway at 10.10.10.1 and pfSense HTTPS management access.
3. Verify DHCP, DNS and approved egress; apply Ubuntu updates when connectivity is established.
4. Implement and test least-privilege inter-zone and egress policies.
5. Export a pfSense configuration backup, record rollback steps and validate recovery. Confirm FW01 installation-media detachment separately.

## Phase 3 — Enterprise identity
Windows Server AD DS, DNS, Windows workstation join, GPO and identity logging.

## Phase 4 — SOC telemetry
SIEM, Windows event forwarding/Sysmon, firewall logs, endpoint detection and dashboards.

## Phase 5 — Clinical simulation
Synthetic clinical assets, application/service flows, protected data pathways and access control.

## Phase 6 — Security validation
Isolated Kali simulation, rule validation, detections, incident reports and MITRE ATT&CK mapping.

## Phase 7 — Hardening and recovery
Vulnerability assessment, remediation, configuration backup, disaster-recovery drill and final portfolio walkthrough.
