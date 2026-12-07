# Evidence Register

This register maps the screenshots shared during the lab build to their intended documentation sections. **Publication update: all 30 retrieved Phase 1 screenshots are now committed under `evidence/phase-01/`.** The original E01–E10 categories are retained below; S01–S30 identify individual images.

| Evidence ID | Description | Document |
|---|---|---|
| E01 | Host hardware and virtualization discovery | 02-architecture |
| E02 | Hyper-V feature/cmdlet and initial switch inspection | 03-build-journal |
| E03 | Four private virtual switches | 02-architecture |
| E04 | FW01 Generation 2 VM settings and five network adapters | 03-build-journal |
| E05 | PowerShell verification of static MAC mapping | 02-architecture |
| E06 | ISO attachment failure and troubleshooting | 03-build-journal |
| E07 | Netgate installer boot and WAN/LAN assignment | 03-build-journal |
| E08 | CORP LAN IP/DHCP installer setup | 03-build-journal |
| E09 | CE edition, ZFS/GPT/stripe and 20 GB disk selection | 03-build-journal |
| E10 | Final pfSense 2.8.1 console boot and WAN/LAN address verification | 03-build-journal |

Recommended image naming: `e01-host-baseline.png`, `e05-static-mac-verification.png`, `e10-pfsense-boot-validation.png`. Store under `evidence/phase-01/` and embed beside corresponding documentation. Do not publish raw screenshots containing personal identifiers or machine-specific license IDs.

## Published screenshot inventory

| ID | Screenshot | Implementation group |
|---|---|---|
| S01 | [host hardware baseline](../evidence/phase-01/01-host-baseline/01-host-hardware-baseline.png) | 01-host-baseline |
| S02 | [host storage capacity](../evidence/phase-01/01-host-baseline/02-host-storage-capacity.png) | 01-host-baseline |
| S03 | [firmware virtualization enabled](../evidence/phase-01/01-host-baseline/03-firmware-virtualization-enabled.png) | 01-host-baseline |
| S04 | [host system information](../evidence/phase-01/01-host-baseline/04-host-system-information.png) | 01-host-baseline |
| S05 | [host network inventory redacted](../evidence/phase-01/01-host-baseline/05-host-network-inventory-redacted.png) | 01-host-baseline |
| S06 | [virtual adapter and vbs state](../evidence/phase-01/01-host-baseline/06-virtual-adapter-and-vbs-state.png) | 01-host-baseline |
| S07 | [hypervisor security state](../evidence/phase-01/01-host-baseline/07-hypervisor-security-state.png) | 01-host-baseline |
| S08 | [hyper v feature diagnostic](../evidence/phase-01/02-hyper-v-networking/08-hyper-v-feature-diagnostic.png) | 02-hyper-v-networking |
| S09 | [hyper v initial switch](../evidence/phase-01/02-hyper-v-networking/09-hyper-v-initial-switch.png) | 02-hyper-v-networking |
| S10 | [private zone switches](../evidence/phase-01/02-hyper-v-networking/10-private-zone-switches.png) | 02-hyper-v-networking |
| S11 | [reference topology not implemented](../evidence/phase-01/02-hyper-v-networking/11-reference-topology-not-implemented.png) | 02-hyper-v-networking |
| S12 | [netgate installer media selection](../evidence/phase-01/02-hyper-v-networking/12-netgate-installer-media-selection.png) | 02-hyper-v-networking |
| S13 | [fw01 secure boot settings](../evidence/phase-01/02-hyper-v-networking/13-fw01-secure-boot-settings.png) | 02-hyper-v-networking |
| S14 | [fw01 five network adapters](../evidence/phase-01/02-hyper-v-networking/14-fw01-five-network-adapters.png) | 02-hyper-v-networking |
| S15 | [initial adapter mac state](../evidence/phase-01/02-hyper-v-networking/15-initial-adapter-mac-state.png) | 02-hyper-v-networking |
| S16 | [static mac zone verification](../evidence/phase-01/02-hyper-v-networking/16-static-mac-zone-verification.png) | 02-hyper-v-networking |
| S17 | [iso attachment error redacted](../evidence/phase-01/03-pfsense-installation/17-iso-attachment-error-redacted.png) | 03-pfsense-installation |
| S18 | [netgate installer start](../evidence/phase-01/03-pfsense-installation/18-netgate-installer-start.png) | 03-pfsense-installation |
| S19 | [wan interface selection](../evidence/phase-01/03-pfsense-installation/19-wan-interface-selection.png) | 03-pfsense-installation |
| S20 | [wan dhcp mode](../evidence/phase-01/03-pfsense-installation/20-wan-dhcp-mode.png) | 03-pfsense-installation |
| S21 | [lan interface selection](../evidence/phase-01/03-pfsense-installation/21-lan-interface-selection.png) | 03-pfsense-installation |
| S22 | [lan default settings before change](../evidence/phase-01/03-pfsense-installation/22-lan-default-settings-before-change.png) | 03-pfsense-installation |
| S23 | [wan lan assignment confirmation](../evidence/phase-01/03-pfsense-installation/23-wan-lan-assignment-confirmation.png) | 03-pfsense-installation |
| S24 | [community edition selection](../evidence/phase-01/03-pfsense-installation/24-community-edition-selection.png) | 03-pfsense-installation |
| S25 | [zfs gpt installation options](../evidence/phase-01/03-pfsense-installation/25-zfs-gpt-installation-options.png) | 03-pfsense-installation |
| S26 | [zfs stripe no redundancy](../evidence/phase-01/03-pfsense-installation/26-zfs-stripe-no-redundancy.png) | 03-pfsense-installation |
| S27 | [virtual disk selection](../evidence/phase-01/03-pfsense-installation/27-virtual-disk-selection.png) | 03-pfsense-installation |
| S28 | [virtual disk overwrite confirmation](../evidence/phase-01/03-pfsense-installation/28-virtual-disk-overwrite-confirmation.png) | 03-pfsense-installation |
| S29 | [pfsense version selection](../evidence/phase-01/03-pfsense-installation/29-pfsense-version-selection.png) | 03-pfsense-installation |
| S30 | [pfsense initial boot verification](../evidence/phase-01/04-boot-verification/30-pfsense-initial-boot-verification.png) | 04-boot-verification |

## Privacy review
Opaque masks remove the sign-in identity/email, personal user path, controller instance identifier, Netgate device identifier, actual host labels and unrelated home-network addressing. Images are flattened RGB PNGs without original metadata. Deliberately assigned synthetic lab MAC addresses and lab IP ranges remain to support reproducibility. Originals were not committed.

The planning-reference image is explicitly labelled; installer defaults are distinguished from the final configuration. No Phase 2–7 completion is inferred from these images.

## Phase 2 evidence

See the [Phase 2 journal](08-phase-02-network-segmentation.md) for P2-01 checkpoint inventory, P2-02 startup verification, P2-03 interface inventory, P2-04 proposed assignment summary P2-05 applied-assignment verification P2-06 IP-configuration interface selection P2-07 SOC IPv4 entry/IPv6 prompt P2-08 SOC saved-address confirmation P2-09 CLINICAL saved-address confirmation P2-10 ATTACK saved-address confirmation and P2-11 consolidated five-interface address verification. All eleven screenshots were reviewed for privacy. The console verifies the five NIC assignments; SOC addressing is saved at 10.10.20.1/24. CLINICAL addressing is saved at 10.10.30.1/24. ATTACK addressing is saved at 10.10.40.1/24. The consolidated console verifies all five mappings and addresses. Client connectivity and segmentation tests remain pending.

## Ubuntu deployment — October 11, 2026

Nine additional screenshots are published under `evidence/phase-02/04-ubuntu-deployment/` and embedded in the [Ubuntu deployment journal](10-ubuntu-endpoint-deployment.md). Existing P2-12–P2-17 VM setup evidence is retained without duplication.

| ID | Evidence |
|---|---|
| P2-18 | [Installer network selection (connectivity not yet verified)](../evidence/phase-02/04-ubuntu-deployment/18-ubuntu-network-selection.png) |
| P2-19 | [Default application selection](../evidence/phase-02/04-ubuntu-deployment/19-ubuntu-default-applications.png) |
| P2-20 | [Optional third-party software left unchecked](../evidence/phase-02/04-ubuntu-deployment/20-ubuntu-optional-software.png) |
| P2-21 | [Automatic installation on the VM virtual disk](../evidence/phase-02/04-ubuntu-deployment/21-ubuntu-virtual-disk-installation.png) |
| P2-22 | [Account options before account details were entered](../evidence/phase-02/04-ubuntu-deployment/22-ubuntu-account-options.png) |
| P2-23 | [Ubuntu 24.04.5 LTS installation complete](../evidence/phase-02/04-ubuntu-deployment/23-ubuntu-installation-complete.png) |
| P2-24 | [Installation ISO detached: DVD drive set to None](../evidence/phase-02/04-ubuntu-deployment/24-ubuntu-iso-detached.png) |
| P2-25 | [MED-UBUNTU-01 login screen](../evidence/phase-02/04-ubuntu-deployment/25-med-ubuntu-01-login.png) |
| P2-26 | [MED-UBUNTU-01 Ubuntu desktop](../evidence/phase-02/04-ubuntu-deployment/26-med-ubuntu-01-desktop.png) |

Images were visually reviewed and exported as RGB PNGs without original metadata. No passwords are visible; the account-options screenshot contains empty fields. Network selection is an installer state, not proof of connectivity. Guest hostname, IP, routing and pfSense access remain pending.

## December 6 rebuild and network validation — P2-27–P2-44

18 additional screenshots; 44 Phase 2 and 30 Phase 1 images in total. October images describe the original VM. Current evidence is embedded in the [rebuild journal](11-ubuntu-rebuild-and-network-validation.md).

| ID | Evidence |
|---|---|
| P2-27 | [Install Ubuntu selected](../evidence/phase-02/05-rebuild-and-connectivity/27-install-selection.png) |
| P2-28 | [Default applications selected](../evidence/phase-02/05-rebuild-and-connectivity/28-default-applications.png) |
| P2-29 | [Optional drivers and codecs unchecked](../evidence/phase-02/05-rebuild-and-connectivity/29-optional-software.png) |
| P2-30 | [Automatic disk installation selected](../evidence/phase-02/05-rebuild-and-connectivity/30-disk-installation.png) |
| P2-31 | [Account options before entering credentials](../evidence/phase-02/05-rebuild-and-connectivity/31-account-options.png) |
| P2-32 | [Installation in progress; not completion evidence](../evidence/phase-02/05-rebuild-and-connectivity/32-installation-progress.png) |
| P2-33 | [Installer shutdown SQUASHFS and virtual DVD read errors](../evidence/phase-02/05-rebuild-and-connectivity/33-installer-shutdown-error.png) |
| P2-34 | [MED-UBUNTU-02 desktop](../evidence/phase-02/05-rebuild-and-connectivity/34-med-ubuntu-02-desktop.png) |
| P2-35 | [Guest hostname med-ubuntu-02 verified](../evidence/phase-02/05-rebuild-and-connectivity/35-guest-hostname.png) |
| P2-36 | [CORP IPv4 address and DHCP default route](../evidence/phase-02/05-rebuild-and-connectivity/36-ip-and-route.png) |
| P2-37 | [pfSense login page reachable](../evidence/phase-02/05-rebuild-and-connectivity/37-pfsense-login.png) |
| P2-38 | [pfSense local user manager](../evidence/phase-02/05-rebuild-and-connectivity/38-user-manager.png) |
| P2-39 | [Five pfSense interfaces UP and IPv4 addresses](../evidence/phase-02/05-rebuild-and-connectivity/39-interfaces-up.png) |
| P2-40 | [Backup configuration options](../evidence/phase-02/05-rebuild-and-connectivity/40-backup-options.png) |
| P2-41 | [Backup page before encryption selection](../evidence/phase-02/05-rebuild-and-connectivity/41-backup-download-page.png) |
| P2-42 | [Gateway and internet ICMP tests passed](../evidence/phase-02/05-rebuild-and-connectivity/42-gateway-and-internet.png) |
| P2-43 | [ubuntu.com DNS resolution succeeded](../evidence/phase-02/05-rebuild-and-connectivity/43-dns-query.png) |
| P2-44 | [DNS server 10.10.10.1 verified](../evidence/phase-02/05-rebuild-and-connectivity/44-dns-server.png) |

## Firewall review and initial policy validation — P2-45–P2-58

14 screenshots; total **58 Phase 2** and **30 Phase 1** screenshots. See the [policy journal](12-firewall-policy-and-validation.md) for interpretation and limits.

| ID | Evidence |
|---|---|
| P2-45 | [WAN baseline: automatic private/bogon blocks, no custom pass rules](../evidence/phase-02/06-firewall-policy/45-wan-baseline.png) |
| P2-46 | [LAN baseline: anti-lockout and default IPv4/IPv6 allow rules](../evidence/phase-02/06-firewall-policy/46-lan-baseline.png) |
| P2-47 | [SOC OPT1: no interface rules](../evidence/phase-02/06-firewall-policy/47-soc-baseline.png) |
| P2-48 | [CLINICAL OPT2: no interface rules](../evidence/phase-02/06-firewall-policy/48-clinical-baseline.png) |
| P2-49 | [ATTACK OPT3: no interface rules](../evidence/phase-02/06-firewall-policy/49-attack-baseline.png) |
| P2-50 | [No floating rules](../evidence/phase-02/06-firewall-policy/50-floating-baseline.png) |
| P2-51 | [MED_OTHER_ZONE network membership entered](../evidence/phase-02/06-firewall-policy/51-alias-networks.png) |
| P2-52 | [Alias saved with Apply Changes pending](../evidence/phase-02/06-firewall-policy/52-alias-saved-pending-apply.png) |
| P2-53 | [Block action, LAN interface, IPv4 family and Any protocol](../evidence/phase-02/06-firewall-policy/53-block-rule-options.png) |
| P2-54 | [Alias destination and logging configured](../evidence/phase-02/06-firewall-policy/54-block-rule-destination.png) |
| P2-55 | [Applied LAN block rule above default allow rule](../evidence/phase-02/06-firewall-policy/55-block-rule-applied.png) |
| P2-56 | [Four ICMP probes to pfSense SOC address received no replies](../evidence/phase-02/06-firewall-policy/56-soc-address-ping-denied.png) |
| P2-57 | [Matching ICMP blocks attributed to the custom rule](../evidence/phase-02/06-firewall-policy/57-matching-firewall-log.png) |
| P2-58 | [External IPv4 ICMP still succeeds after rule application](../evidence/phase-02/06-firewall-policy/58-internet-ping-preserved.png) |

## December 7 regression checks — P2-59–P2-63

Five additional screenshots; totals: **63 Phase 2**, **30 Phase 1**, **93 overall**. The [policy journal](12-firewall-policy-and-validation.md#december-7-continuation--destination-and-service-regression-checks) explains the results and limits.

| ID | Evidence |
|---|---|
| P2-59 | [CLINICAL and ATTACK firewall-address pings: four probes each, no replies](../evidence/phase-02/06-firewall-policy/59-clinical-attack-ping.png) |
| P2-60 | [Four CLINICAL ICMP blocks matched to custom rule](../evidence/phase-02/06-firewall-policy/60-clinical-block-log.png) |
| P2-61 | [Four ATTACK ICMP blocks matched to custom rule](../evidence/phase-02/06-firewall-policy/61-attack-block-log.png) |
| P2-62 | [CORP gateway remains reachable: four replies, zero loss](../evidence/phase-02/06-firewall-policy/62-corp-gateway-retest.png) |
| P2-63 | [Post-change ubuntu.com lookup succeeds with local cache bypassed](../evidence/phase-02/06-firewall-policy/63-dns-cache-bypass-retest.png) |
