# MedSecure — Segmented Enterprise & Healthcare SOC Home Lab

**Platform:** Microsoft Hyper-V · pfSense CE 2.8.1 · Ubuntu 24.04.5 LTS management workstation · planned Windows infrastructure · SOC tooling  
**Progress:** Phase 2 in progress: MED-UBUNTU-02 hostname, CORP address/route, gateway, internet ICMP, DNS through pfSense and administrative access verified. Backup download reported complete; initial logged CORP IPv4 block applied and SOC, CLINICAL and ATTACK firewall-address ICMP denials verified with matching logs; gateway, external IPv4 ICMP and post-change DNS preserved. Full segmentation and recovery tests remain pending.

## Mission
Build a realistic, isolated enterprise and simulated clinical security environment to demonstrate network architecture, segmentation, identity management, endpoint monitoring, SIEM analysis, detection engineering, incident response, vulnerability management and recovery. No real patient data or production assets are used.

## Portfolio map

![MedSecure architecture overview and planned workloads](assets/diagrams/medsecure-architecture-map.svg)

[Explore the project map and build sequence](docs/09-portfolio-map.md).

## Current architecture
| Zone | Hyper-V switch | pfSense NIC | Address / status |
|---|---|---|---|
| WAN | Default Switch | hn0 | DHCP; latest observed 172.23.0.40 |
| CORP | MED-CORP-SW | hn4 | 10.10.10.1/24 — configured |
| SOC | MED-SOC-SW | hn3 | 10.10.20.1/24 — configured |
| CLINICAL | MED-CLINICAL-SW | hn1 | 10.10.30.1/24 — configured |
| ATTACK | MED-ATTACK-SW | hn2 | 10.10.40.1/24 — configured |

The internal switches are Hyper-V **Private** switches. The active CORP management VM is **MED-UBUNTU-02**, guest hostname **med-ubuntu-02**, address **10.10.10.103/24**, gateway and DNS **10.10.10.1**. It replaces the inaccessible MED-UBUNTU-01; historical evidence is retained. Gateway/internet ICMP, DNS and pfSense administrative access are verified. HTTPS remains unverified. An initial CORP IPv4 block is applied, with logged ICMP denial to SOC, CLINICAL and ATTACK firewall addresses; full endpoint isolation remains unverified.

## Completed and verified
- Assessed GHOST host (Intel N95, 4 cores, ~32 GB RAM, NVMe storage).
- Confirmed firmware virtualization enabled and Hyper-V operation.
- Created four dedicated private switches.
- Provisioned FW01 with five adapters and deterministic MAC addresses.
- Mapped WAN hn0, CORP hn4, SOC hn3, CLINICAL hn1 and ATTACK hn2 by MAC.
- Diagnosed an ISO attachment/readability boot error and subsequently booted the Netgate installer.
- Installed pfSense Community Edition 2.8.1 on a 20 GB Hyper-V virtual disk using GPT and ZFS single-disk stripe.
- Observed successful boot, WAN DHCP address and CORP gateway 10.10.10.1/24.
- Installed Ubuntu Desktop 24.04.5 LTS on MED-UBUNTU-01; verified login and desktop boot; detached installer ISO.

## Documentation
- [Project objectives and success criteria](docs/01-objectives-and-scope.md)
- [Architecture, assets, MAC and IP plan](docs/02-architecture.md)
- [Phase 1 build journal and troubleshooting](docs/03-build-journal.md)
- [Screenshot evidence register](docs/04-evidence-register.md)
- [Implementation roadmap](docs/05-roadmap.md)
- [Troubleshooting records](docs/06-troubleshooting.md)
- [Verification matrix and boot evidence](docs/07-verification.md)
- [Phase 2 network segmentation journal](docs/08-phase-02-network-segmentation.md)
- [Ubuntu endpoint deployment journal](docs/10-ubuntu-endpoint-deployment.md)

- [Firewall policy review and validation](docs/12-firewall-policy-and-validation.md)

## Next session — exact resumption point
Open **https://ubuntu.com** in Ubuntu Firefox and capture the loaded page. Web access was requested but has not yet been verified. Gateway and DNS regression checks passed after the block rule; CLINICAL and ATTACK denials now have matching logs. Continue with endpoint-to-endpoint/service testing, IPv6 review and least-privilege egress refinement. An updated private backup and recovery validation remain pending.

[December rebuild, network validation and 18 new screenshots](docs/11-ubuntu-rebuild-and-network-validation.md).

## Evidence and publication policy
**30 sanitized Phase 1 screenshots are published**, organized into host baseline, Hyper-V networking, pfSense installation and boot verification. **63 Phase 2 screenshots are published**: 17 firewall and VM setup screenshots in the [Phase 2 journal](docs/08-phase-02-network-segmentation.md), 18 rebuild/connectivity screenshots, 19 firewall-policy screenshots, plus nine installation and boot screenshots in the [Ubuntu deployment journal](docs/10-ubuntu-endpoint-deployment.md). Browse the [evidence register](docs/04-evidence-register.md#published-screenshot-inventory). Remove emails, account names, device IDs, secrets, tokens, personal paths and unrelated private information before committing images. Never publish ISO files, VHDX disks, credentials or clinical information.

**Maintainer:** Ayobami Odulaja

## Verified milestone

![pfSense CE 2.8.1 initial boot with private identifiers redacted](evidence/phase-01/04-boot-verification/30-pfsense-initial-boot-verification.png)

The console verifies installation and initial WAN/CORP addressing. Current CORP baseline connectivity is verified in the rebuild journal; initial rule-specific enforcement is documented in the policy journal; complete segmentation and SOC tooling remain pending.
