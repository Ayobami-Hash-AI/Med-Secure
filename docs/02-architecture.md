# Architecture and Asset Inventory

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

## Host baseline
- Host label: GHOST
- Operating system: Windows 10 Pro (64-bit; build observed as 10.0.26200)
- Processor: Intel N95; 4 cores / 4 logical processors
- RAM: ~32 GB
- Storage: NVMe SSD, ~560 GB free on C: at initial assessment
- Firmware virtualization: Enabled in Task Manager
- Windows virtualization-based security: Running
- Hyper-V chosen as project hypervisor; VirtualBox also installed on host

## Host baseline evidence

### S01 — Host hardware baseline

Captured implementation evidence: host hardware baseline.

![S01: host hardware baseline](../evidence/phase-01/01-host-baseline/01-host-hardware-baseline.png)

### S02 — Host storage capacity

Captured implementation evidence: host storage capacity.

![S02: host storage capacity](../evidence/phase-01/01-host-baseline/02-host-storage-capacity.png)

### S03 — Firmware virtualization enabled

Captured implementation evidence: firmware virtualization enabled.

![S03: firmware virtualization enabled](../evidence/phase-01/01-host-baseline/03-firmware-virtualization-enabled.png)

### S04 — Host system information

Captured implementation evidence: host system information.

![S04: host system information](../evidence/phase-01/01-host-baseline/04-host-system-information.png)

### S05 — Host network inventory redacted

Captured implementation evidence: host network inventory redacted.

![S05: host network inventory redacted](../evidence/phase-01/01-host-baseline/05-host-network-inventory-redacted.png)

### S06 — Virtual adapter and vbs state

Captured implementation evidence: virtual adapter and vbs state.

![S06: virtual adapter and vbs state](../evidence/phase-01/01-host-baseline/06-virtual-adapter-and-vbs-state.png)

### S07 — Hypervisor security state

Captured implementation evidence: hypervisor security state.

![S07: hypervisor security state](../evidence/phase-01/01-host-baseline/07-hypervisor-security-state.png)

## FW01 virtual firewall
- Hypervisor: Hyper-V
- Guest: pfSense CE 2.8.1 (FreeBSD amd64)
- Generation: 2; Secure Boot disabled for installation
- Provisioned resources observed: 2 vCPU, 2 GB RAM, 20 GB VHDX
- Disk: GPT, ZFS single-disk stripe (no redundancy)
- ISO installation media should be detached after successful installation.

## Network interface map (verified via PowerShell and installer)
| Purpose | Hyper-V switch | Guest NIC | Static MAC |
|---|---|---|---|
| WAN | Default Switch | hn0 | 00:15:5d:01:00:01 |
| CORP | MED-CORP-SW | hn4 | 00:15:5d:01:00:02 |
| SOC | MED-SOC-SW | hn3 | 00:15:5d:01:00:03 |
| CLINICAL | MED-CLINICAL-SW | hn1 | 00:15:5d:01:00:04 |
| ATTACK | MED-ATTACK-SW | hn2 | 00:15:5d:01:00:05 |

**Important:** Guest interface numbering did not match intended zone order. MAC correlation is authoritative.

## Network mapping evidence

### S10 — Private zone switches

Captured implementation evidence: private zone switches.

![S10: private zone switches](../evidence/phase-01/02-hyper-v-networking/10-private-zone-switches.png)

### S16 — Static mac zone verification

Captured implementation evidence: static mac zone verification.

![S16: static mac zone verification](../evidence/phase-01/02-hyper-v-networking/16-static-mac-zone-verification.png)

## IP plan
- WAN: DHCP on Hyper-V Default Switch; observed 172.21.139.31/20 (lease may change).
- CORP: 10.10.10.0/24, gateway 10.10.10.1; installer DHCP range intended 10.10.10.100–10.10.10.199 (verify after boot).
- SOC: 10.10.20.0/24, configured gateway 10.10.20.1.
- CLINICAL: 10.10.30.0/24, configured gateway 10.10.30.1.
- ATTACK: 10.10.40.0/24, configured gateway 10.10.40.1.

## Isolation and management considerations
The CORP/SOC/CLINICAL/ATTACK virtual switches are **Private**. The Windows host cannot directly communicate with guests on these switches without an additional host-facing network path or management VM. Do not expose the pfSense management GUI to WAN. MED-UBUNTU-01 is now installed on CORP as the management VM; verify its guest network configuration and pfSense HTTPS access before considering the management path operational.

## Planned firewall policy
- ATTACK to other internal zones: block by default.
- CORP and CLINICAL: permit only justified application and identity flows.
- SOC management access: narrowly scoped and logged.
- All outbound access: explicit egress policy, logging, and test cases.

All four internal gateway addresses are console-verified; firewall policies and inter-zone connectivity remain untested.

## Planning reference

### S11 — Reference topology not implemented

Reference diagram shared during planning. Its DMZ/management subnets are not the implemented MedSecure architecture; source provenance was not supplied.

![S11: reference topology not implemented](../evidence/phase-01/02-hyper-v-networking/11-reference-topology-not-implemented.png)

## CORP management workstation — Ubuntu installed and desktop boot verified

| Asset | Operating system | Network | Status |
|---|---|---|---|
| MED-UBUNTU-01 (renamed from CORP-WS01) | Ubuntu Desktop 24.04.5 LTS (AMD64) | MED-CORP-SW; CORP 10.10.10.0/24 | Installation complete; login and desktop verified; 4096 MB RAM, 2 vCPU, 40 GB dynamically expanding VHDX; guest hostname/IP not yet checked |

Ubuntu replaces the Windows management client in the architecture map to provide a free desktop for pfSense administration and Linux practice. Installation ISO detached from virtual DVD drive (None selected). Browser access to the CORP pfSense gateway at 10.10.10.1 remains unverified. See [Ubuntu deployment journal](10-ubuntu-endpoint-deployment.md). Windows Server AD/DNS and Windows endpoints remain future enterprise workloads; this decision applies to the management workstation.

### Naming and storage continuity

The current Hyper-V display name is **MED-UBUNTU-01**. Earlier screenshots show CORP-WS01 and the disk filename CORP-WS01.vhdx. A VM display-name change does not establish a renamed VHDX or Linux guest hostname; both retain their last observed state until independently verified.
