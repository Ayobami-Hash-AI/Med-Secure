# MedSecure — Portfolio Map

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

See [rebuild journal and screenshots](11-ubuntu-rebuild-and-network-validation.md).

## Historical record — superseded where noted above

![MedSecure architecture map showing verified firewall addressing and planned zone workloads](../assets/diagrams/medsecure-architecture-map.svg)

## Build sequence

| Phase | Deliverable | Current status |
|---|---|---|
| 1 — Foundation | Hyper-V switches, FW01 and pfSense installation | Verified |
| 2 — Segmentation | Interface addresses, management access, firewall policies and flow tests | In progress: addresses and MED-UBUNTU-01 installation/desktop verified; connectivity and policies pending |
| 3 — Enterprise systems | Active Directory, DNS and Windows clients | Planned |
| 4 — Monitoring | Splunk, Sysmon and endpoint security telemetry | Planned |
| 5 — Healthcare simulation | Clinical endpoints and restricted access with synthetic data | Planned |
| 6 — Security exercises | Authorized attack simulations, vulnerability checks and investigations | Planned |
| 7 — Recovery and portfolio | Recovery tests, reports and verification evidence | Planned |

The diagram is a project overview, not verification of future workloads. The four internal switches are Private. Ubuntu Desktop 24.04.5 LTS has now been installed and successfully booted to the desktop on the renamed Hyper-V VM **MED-UBUNTU-01**, attached to **MED-CORP-SW**. The installation ISO was detached. Guest hostname, IP assignment, pfSense web access, policy enforcement and recovery remain unverified. See [Ubuntu deployment journal](10-ubuntu-endpoint-deployment.md).

## Current management asset

| Item | Current state |
|---|---|
| Hyper-V VM | **MED-UBUNTU-01**; renamed from CORP-WS01 |
| OS and resources | Ubuntu Desktop 24.04.5 LTS; 4096 MB RAM, 2 vCPU, 40 GB VHDX |
| Zone | CORP through MED-CORP-SW; gateway 10.10.10.1 |
| Verified | Installation complete, ISO detached, login and desktop boot |
| Next | Guest hostname/IP/route, gateway reachability and pfSense HTTPS access |

The diagram marks Ubuntu as installed and Windows Server AD/DNS as planned. Historical setup images keep the former name; no guest hostname or VHDX rename is implied.

## Supporting documentation

- [Detailed architecture and asset plan](02-architecture.md)
- [Implementation roadmap](05-roadmap.md)
- [Phase 2 journal and screenshots](08-phase-02-network-segmentation.md)
- [Troubleshooting records](06-troubleshooting.md)
- [Verification evidence](07-verification.md)

## Project documentation summary

I mapped my verified pfSense foundation and four internal gateway addresses to the enterprise, SOC, clinical and controlled testing zones. I selected Ubuntu Desktop 24.04 LTS for the CORP management workstation, with installation and desktop login verified on MED-UBUNTU-01; network and security verification are pending. I distinguished planned workloads from completed infrastructure and documented the sequence from segmentation to monitoring, security exercises and recovery.
