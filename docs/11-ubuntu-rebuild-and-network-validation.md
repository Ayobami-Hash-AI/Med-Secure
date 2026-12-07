# Ubuntu Rebuild and Baseline Connectivity — December 6, 2026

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

## Build and troubleshooting record

I replaced the inaccessible Ubuntu management guest with MED-UBUNTU-02 while retaining the existing pfSense firewall and zone switches. I used the existing Ubuntu desktop AMD64 ISO; its checksum was not verified. The replacement VM resource settings and disk capacity have not been independently captured, so the original VM's 4 GB / 2 vCPU / 40 GB configuration is not asserted for this replacement.

I selected default applications, left optional third-party drivers/codecs unchecked, and selected automatic installation on the new virtual disk. After the installer requested a restart, the live session displayed sr0/SQUASHFS read errors and failed to shut down. The recovery instructions were to power off the stuck live session, detach installation media and boot the installed disk; the subsequent desktop proves a usable session, while replacement DVD settings still need separate evidence.

I set and verified med-ubuntu-02 as the guest hostname. The existing terminal prompt retained the previous hostname in that shell; hostnamectl --static confirms the updated value. I then verified the DHCP route, gateway and external ICMP reachability, DNS resolution and pfSense as the configured DNS server. I changed the pfSense administrator password and confirmed I could sign in again. I downloaded the baseline configuration backup before firewall-policy work.

## Screenshot evidence

Images are RGB PNG exports without source metadata. Machine/boot identifier sections were cropped from hostname/network screenshots. Deliberate lab usernames and private lab addresses remain for context; no passwords, backup XML, personal Windows paths or Netgate device identifier are published. Redundant setup attempts and unrelated download listings are omitted. Backup screenshots precede encryption selection and do not prove an encrypted download.

### P2-27 — Install Ubuntu selected

![Install Ubuntu selected](../evidence/phase-02/05-rebuild-and-connectivity/27-install-selection.png)

### P2-28 — Default applications selected

![Default applications selected](../evidence/phase-02/05-rebuild-and-connectivity/28-default-applications.png)

### P2-29 — Optional drivers and codecs unchecked

![Optional drivers and codecs unchecked](../evidence/phase-02/05-rebuild-and-connectivity/29-optional-software.png)

### P2-30 — Automatic disk installation selected

![Automatic disk installation selected](../evidence/phase-02/05-rebuild-and-connectivity/30-disk-installation.png)

### P2-31 — Account options before entering credentials

![Account options before entering credentials](../evidence/phase-02/05-rebuild-and-connectivity/31-account-options.png)

### P2-32 — Installation in progress; not completion evidence

![Installation in progress; not completion evidence](../evidence/phase-02/05-rebuild-and-connectivity/32-installation-progress.png)

### P2-33 — Installer shutdown SQUASHFS and virtual DVD read errors

![Installer shutdown SQUASHFS and virtual DVD read errors](../evidence/phase-02/05-rebuild-and-connectivity/33-installer-shutdown-error.png)

### P2-34 — MED-UBUNTU-02 desktop

![MED-UBUNTU-02 desktop](../evidence/phase-02/05-rebuild-and-connectivity/34-med-ubuntu-02-desktop.png)

### P2-35 — Guest hostname med-ubuntu-02 verified

![Guest hostname med-ubuntu-02 verified](../evidence/phase-02/05-rebuild-and-connectivity/35-guest-hostname.png)

### P2-36 — CORP IPv4 address and DHCP default route

![CORP IPv4 address and DHCP default route](../evidence/phase-02/05-rebuild-and-connectivity/36-ip-and-route.png)

### P2-37 — pfSense login page reachable

![pfSense login page reachable](../evidence/phase-02/05-rebuild-and-connectivity/37-pfsense-login.png)

### P2-38 — pfSense local user manager

![pfSense local user manager](../evidence/phase-02/05-rebuild-and-connectivity/38-user-manager.png)

### P2-39 — Five pfSense interfaces UP and IPv4 addresses

![Five pfSense interfaces UP and IPv4 addresses](../evidence/phase-02/05-rebuild-and-connectivity/39-interfaces-up.png)

### P2-40 — Backup configuration options

![Backup configuration options](../evidence/phase-02/05-rebuild-and-connectivity/40-backup-options.png)

### P2-41 — Backup page before encryption selection

![Backup page before encryption selection](../evidence/phase-02/05-rebuild-and-connectivity/41-backup-download-page.png)

### P2-42 — Gateway and internet ICMP tests passed

![Gateway and internet ICMP tests passed](../evidence/phase-02/05-rebuild-and-connectivity/42-gateway-and-internet.png)

### P2-43 — ubuntu.com DNS resolution succeeded

![ubuntu.com DNS resolution succeeded](../evidence/phase-02/05-rebuild-and-connectivity/43-dns-query.png)

### P2-44 — DNS server 10.10.10.1 verified

![DNS server 10.10.10.1 verified](../evidence/phase-02/05-rebuild-and-connectivity/44-dns-server.png)
