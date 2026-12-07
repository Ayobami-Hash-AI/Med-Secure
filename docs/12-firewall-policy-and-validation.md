# Firewall Policy Review and Initial Validation

## Current stopping point — December 7, 2026

**Phase 2 remains in progress.** The logged LAN IPv4 block from CORP to `MED_OTHER_ZONE` is applied above the default allow. ICMP probes from MED-UBUNTU-02 (`10.10.10.103`) to pfSense's SOC (`10.10.20.1`), CLINICAL (`10.10.30.1`) and ATTACK (`10.10.40.1`) addresses each received no replies. Matching custom-rule logs confirm all three drops. CORP gateway and external IPv4 ICMP remain reachable, and a post-change `ubuntu.com` DNS query succeeded with Ubuntu's local cache bypassed.

**Resume here:** open `https://ubuntu.com` in Ubuntu Firefox and capture the loaded page. This web-access test was requested but not completed before stopping. Next, validate real inter-zone endpoint/service flows, review IPv6 and remaining broad egress, and preserve an updated private backup. The current evidence does not establish host-to-host isolation, general TCP/UDP enforcement, IPv6 isolation, HTTPS administration or recovery.

[Implementation details and screenshots](12-firewall-policy-and-validation.md).


**Session:** December 6, 2026 (America/Toronto). pfSense logs display December 7 around 04:44; their timestamps are retained as shown.

## Firewall policy checkpoint — December 6, 2026

I reviewed WAN, LAN, OPT1, OPT2, OPT3 and Floating rules; created the network alias **MED_OTHER_ZONE**; and applied a logged IPv4 block on LAN above the default allow rule. Four ICMP probes from **10.10.10.103** to pfSense's SOC address **10.10.20.1** received no replies, and four matching firewall-log entries attribute the drops to the custom rule. A subsequent external ICMP test to **1.1.1.1** returned 4/4 replies with 0% loss.

This verifies one blocked flow to a firewall-owned address and preserved external IPv4 ICMP. It does not yet establish endpoint-to-endpoint isolation, CLINICAL/ATTACK blocking, TCP/UDP enforcement, post-change DNS/HTTPS behaviour, IPv6 isolation or a complete least-privilege egress policy. See the [firewall policy journal and screenshots](12-firewall-policy-and-validation.md).

## Historical initial checkpoint

The December 6 checkpoint above records the first SOC test. The December 7 continuation below supersedes its pending CLINICAL/ATTACK and DNS statements.

## Objective and baseline findings

I began Phase 2 policy enforcement by reviewing the existing configuration before editing it. Interface rules inspect traffic entering pfSense from that network. An empty SOC rules tab therefore does not prove CORP-to-SOC isolation. Return traffic belonging to an allowed state is a separate consideration.

| Rule set | Screenshot finding |
|---|---|
| WAN | Automatic RFC1918/private and bogon blocks; no custom pass rules |
| LAN / CORP | Anti-lockout for LAN web administration and default IPv4/IPv6 allow-to-any rules |
| OPT1 / SOC | No interface rules |
| OPT2 / CLINICAL | No interface rules |
| OPT3 / ATTACK | No interface rules |
| Floating | No floating rules |

I retained the anti-lockout rule and existing allow rules. The result is an incremental IPv4 segmentation control, not a completed default-deny or least-privilege policy. NAT, automatic/package rules, complete live ruleset and existing states were not exhaustively audited.

## Alias design

I created a **Network(s)** alias named `MED_OTHER_ZONE`. The singular spelling is the actual saved name and is used consistently by the rule. It groups these existing routed zones without creating or merging networks:

| Member | Role |
|---|---|
| 10.10.20.0/24 | SOC |
| 10.10.30.0/24 | CLINICAL |
| 10.10.40.0/24 | ATTACK |

An alias is a reusable match list; it takes no pass/block action on its own. The alias-list screenshot shows the saved values with Apply Changes pending at that checkpoint. The later rule application and matching logged block demonstrate subsequent enforcement for the tested member.

## Applied rule

| Setting | Observed configuration |
|---|---|
| Action | Block |
| Enabled | Yes |
| Interface | LAN |
| Address family | IPv4 |
| Protocol | Any |
| Source | LAN subnets |
| Destination | MED_OTHER_ZONE |
| Invert destination match | Unchecked |
| Logging | Enabled |
| Applied description | BLOCK CORP to SOC CLINIC ATTACK |
| Rule tracker in matching log | 1796618533 |
| Order | Anti-lockout, custom IPv4 block, default IPv4 allow, default IPv6 allow |

The applied rules table confirms the source and ordering; the editor screenshots alone did not show every field together. Placing this block above the broad IPv4 allow prevents new matching traffic from reaching that later allow rule. Existing states can persist across policy edits; no state-table reset was documented. The IPv6 allow remains and this IPv4-only alias provides no IPv6 isolation guarantee.

## Validation and evidence correlation

| Test | Command / evidence | Result | Interpretation |
|---|---|---|---|
| Denied flow | `ping -c 4 -W 2 10.10.20.1` | 4 sent, 0 received; 100% loss | Expected failure, correlated below |
| Firewall attribution | LAN log: 10.10.10.103 → 10.10.20.1, ICMP, custom rule tracker 1796618533 | 4 matched entries; visible rows show block actions and custom rule | Confirms the rule caused the tested drops |
| Preserved external reachability | `ping -c 4 -W 2 1.1.1.1` | 4 sent, 4 received; 0% loss; average 31.061 ms | IPv4 ICMP egress remains usable |
| Management continuity | Applied rule page and firewall log accessed from the existing browser session | Session remains usable | Does not establish fresh login or HTTPS transport |

`-c 4` limits the probe count; Ubuntu ping's `-W 2` sets a two-second response timeout, not a two-second overall command limit. A failed ping by itself is insufficient proof of firewall enforcement. The matching source, destination, protocol and custom-rule log provide causal evidence.

The SOC target is **pfSense's own interface address**, not a host behind the SOC interface. No pre-change successful ping to that target was captured. Do not present this test as complete host-to-host segmentation validation.

## Remaining procedure

1. Completed December 7: CLINICAL/ATTACK firewall-address ICMP tests with matching custom-rule logs.
2. Completed December 7: CORP gateway and local-cache-bypassed DNS lookup. **Next: verify external HTTPS web access in Firefox.**
3. Use identified, reachable endpoint targets in other zones for controlled TCP/UDP and host-to-host tests. Record known-good target/service checks and both allowed and denied paths.
4. Review IPv6 requirements and remove unintended broad permission through a separately verified change.
5. Replace remaining broad egress with justified services and explicit exceptions as workloads are deployed.
6. Download an updated private configuration backup after validation, preserve it off-VM and test recovery separately. The earlier backup predates this rule.

For rollback, disable the new custom block and apply changes while retaining anti-lockout, or restore the private known-good configuration if necessary. A restore exercise has not been performed. Do not publish configuration XML, keys or passwords.

## Publication review

Fourteen relevant screenshots are published once below. Browser chrome containing the unrelated local account path was cropped; terminal title bars were cropped, while deliberate lab addresses and lab prompts remain. Images are RGB PNG exports without original metadata. No backup XML or credentials are included. Intermediate empty destination fields and duplicate forms are omitted. P2-51 and P2-52 explicitly represent entered values and a saved-but-not-applied alias state, not completed enforcement.

## Screenshot evidence

### P2-45 — WAN baseline: automatic private/bogon blocks, no custom pass rules

![WAN baseline: automatic private/bogon blocks, no custom pass rules](../evidence/phase-02/06-firewall-policy/45-wan-baseline.png)

### P2-46 — LAN baseline: anti-lockout and default IPv4/IPv6 allow rules

![LAN baseline: anti-lockout and default IPv4/IPv6 allow rules](../evidence/phase-02/06-firewall-policy/46-lan-baseline.png)

### P2-47 — SOC OPT1: no interface rules

![SOC OPT1: no interface rules](../evidence/phase-02/06-firewall-policy/47-soc-baseline.png)

### P2-48 — CLINICAL OPT2: no interface rules

![CLINICAL OPT2: no interface rules](../evidence/phase-02/06-firewall-policy/48-clinical-baseline.png)

### P2-49 — ATTACK OPT3: no interface rules

![ATTACK OPT3: no interface rules](../evidence/phase-02/06-firewall-policy/49-attack-baseline.png)

### P2-50 — No floating rules

![No floating rules](../evidence/phase-02/06-firewall-policy/50-floating-baseline.png)

### P2-51 — MED_OTHER_ZONE network membership entered

![MED_OTHER_ZONE network membership entered](../evidence/phase-02/06-firewall-policy/51-alias-networks.png)

### P2-52 — Alias saved with Apply Changes pending

![Alias saved with Apply Changes pending](../evidence/phase-02/06-firewall-policy/52-alias-saved-pending-apply.png)

### P2-53 — Block action, LAN interface, IPv4 family and Any protocol

![Block action, LAN interface, IPv4 family and Any protocol](../evidence/phase-02/06-firewall-policy/53-block-rule-options.png)

### P2-54 — Alias destination and logging configured

![Alias destination and logging configured](../evidence/phase-02/06-firewall-policy/54-block-rule-destination.png)

### P2-55 — Applied LAN block rule above default allow rule

![Applied LAN block rule above default allow rule](../evidence/phase-02/06-firewall-policy/55-block-rule-applied.png)

### P2-56 — Four ICMP probes to pfSense SOC address received no replies

![Four ICMP probes to pfSense SOC address received no replies](../evidence/phase-02/06-firewall-policy/56-soc-address-ping-denied.png)

### P2-57 — Matching ICMP blocks attributed to the custom rule

![Matching ICMP blocks attributed to the custom rule](../evidence/phase-02/06-firewall-policy/57-matching-firewall-log.png)

### P2-58 — External IPv4 ICMP still succeeds after rule application

![External IPv4 ICMP still succeeds after rule application](../evidence/phase-02/06-firewall-policy/58-internet-ping-preserved.png)

## Project documentation summary

I reviewed the existing firewall rules, identified broad CORP access, and created a reusable alias for SOC, CLINICAL and ATTACK. I applied a logged IPv4 block above the LAN allow rule, preserved management access, and correlated a failed SOC-address ping with the exact custom firewall rule. I then confirmed that external IPv4 ICMP still succeeded. I recorded the remaining validation boundaries so the portfolio distinguishes this initial control from complete segmentation enforcement.

## December 7 continuation — destination and service regression checks

I completed the remaining firewall-address ICMP checks, correlated the results with the applied custom rule, and verified that the CORP gateway and DNS resolution remained usable. No additional firewall changes were made during these tests.

| Test | Observed result | Evidence |
|---|---|---|
| `ping -c 4 -W 2 10.10.30.1` | 4 sent, 0 received; 100% loss | P2-59 |
| CLINICAL firewall log | 4 blocks; LAN; source 10.10.10.103; destination 10.10.30.1; ICMP; rule tracker 1796618533; displayed 05:06:54–05:06:57 | P2-60 |
| `ping -c 4 -W 2 10.10.40.1` | 4 sent, 0 received; 100% loss | P2-59 |
| ATTACK firewall log | 4 blocks; LAN; source 10.10.10.103; destination 10.10.40.1; ICMP; same custom rule tracker; displayed 05:08:16–05:08:20 | P2-61 |
| `ping -c 4 -W 2 10.10.10.1` | 4 sent, 4 received; 0% loss; average 0.650 ms | P2-62 |
| `resolvectl query --cache=no ubuntu.com` | IPv4 and IPv6 answers; DNS response in 4.4 ms; data from network | P2-63 |

The DNS command bypasses Ubuntu's local cache; it does not bypass pfSense's or upstream DNS caches. The earlier resolver-status evidence identifies 10.10.10.1 as the configured DNS server; this continuation does not independently re-display that configuration. DNSSEC authentication and encrypted DNS transport are reported as not used. Returned IPv6 records do not prove IPv6 internet connectivity.

These tests cover **pfSense-owned destination addresses**. The custom-rule matches prove these specific ICMP drops, not complete zone isolation. The broad LAN IPv4/IPv6 allow rules remain after the custom block. No completed HTTPS website test, new private configuration backup, off-VM backup copy or restore test was supplied in this continuation.

Five additional screenshot exports were reviewed. Browser tabs containing a local account path and terminal title bars were cropped where present. Lab addressing and prompts remain for reproducibility; no credentials or private backup contents are included. Logs retain their displayed December 7 timestamps.

### P2-59 — CLINICAL and ATTACK firewall-address pings: four probes each, no replies

![CLINICAL and ATTACK firewall-address pings: four probes each, no replies](../evidence/phase-02/06-firewall-policy/59-clinical-attack-ping.png)

### P2-60 — Four CLINICAL ICMP blocks matched to custom rule

![Four CLINICAL ICMP blocks matched to custom rule](../evidence/phase-02/06-firewall-policy/60-clinical-block-log.png)

### P2-61 — Four ATTACK ICMP blocks matched to custom rule

![Four ATTACK ICMP blocks matched to custom rule](../evidence/phase-02/06-firewall-policy/61-attack-block-log.png)

### P2-62 — CORP gateway remains reachable: four replies, zero loss

![CORP gateway remains reachable: four replies, zero loss](../evidence/phase-02/06-firewall-policy/62-corp-gateway-retest.png)

### P2-63 — Post-change ubuntu.com lookup succeeds with local cache bypassed

![Post-change ubuntu.com lookup succeeds with local cache bypassed](../evidence/phase-02/06-firewall-policy/63-dns-cache-bypass-retest.png)

## Current stopping point — December 7, 2026

**Phase 2 remains in progress.** The logged LAN IPv4 block from CORP to `MED_OTHER_ZONE` is applied above the default allow. ICMP probes from MED-UBUNTU-02 (`10.10.10.103`) to pfSense's SOC (`10.10.20.1`), CLINICAL (`10.10.30.1`) and ATTACK (`10.10.40.1`) addresses each received no replies. Matching custom-rule logs confirm all three drops. CORP gateway and external IPv4 ICMP remain reachable, and a post-change `ubuntu.com` DNS query succeeded with Ubuntu's local cache bypassed.

**Resume here:** open `https://ubuntu.com` in Ubuntu Firefox and capture the loaded page. This web-access test was requested but not completed before stopping. Next, validate real inter-zone endpoint/service flows, review IPv6 and remaining broad egress, and preserve an updated private backup. The current evidence does not establish host-to-host isolation, general TCP/UDP enforcement, IPv6 isolation, HTTPS administration or recovery.

[Implementation details and screenshots](12-firewall-policy-and-validation.md).

## Session summary — first person

I validated the CORP IPv4 block against all three other-zone firewall addresses and used matching firewall logs to confirm enforcement. I checked both denied and permitted paths: the restricted ICMP probes failed, while the CORP gateway and DNS lookup continued to work. I stopped before the external HTTPS web test and recorded it as the next action, with endpoint-to-endpoint, transport-protocol, IPv6 and recovery validation still pending.
