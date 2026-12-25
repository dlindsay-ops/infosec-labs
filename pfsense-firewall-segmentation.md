# Firewall Rule Design and Network Segmentation with pfSense

## Overview

This document covers firewall rule design across a multi-zone pfSense environment: interface-based rule methodology, redundant firewall configuration, zone segmentation between a general LAN, a restricted operational network, and an isolated OT (Operational Technology) segment, and — the most distinctive part of this work — validating the resulting rule set with an automated test harness rather than manual spot-checks.

All IP addresses, hostnames, and domains below are illustrative examples rather than the lab's actual values, and course-specific identifiers have been removed throughout.

---

## Network Topology

The environment modeled a small organization with several distinct network zones behind a pair of redundant pfSense firewalls:

| Zone | Purpose |
|---|---|
| WAN | Internet-facing uplink |
| LAN | General internal office network (domain services, monitoring, general workstations) |
| YARD | A semi-trusted operational zone with its own monitoring and dispatch services |
| CTC | A tightly scoped operational zone with minimal required services |
| OT | An isolated operational-technology segment with no business need for general network access |

Two firewalls were configured for redundancy using CARP (Common Address Redundancy Protocol) for first-hop gateway failover, meaning rules had to be applied consistently to both devices since configuration wasn't automatically synchronized between them — a deliberate exercise in the kind of manual consistency discipline that matters before introducing config-sync tooling in a real deployment.

### Interface Assignment (Initial Setup)

Each firewall's physical/virtual interfaces were mapped to their network roles through the pfSense console setup wizard before any GUI configuration began:

![pfSense console showing interface assignment — WAN, LAN, and two additional OPT interfaces mapped to their network roles and IP addresses](screenshots-pfsense/pfsense-console-interface-assignment.png)
*Initial interface assignment via the console setup wizard — the starting point before any firewall rules exist.*

---

## Rule Design Methodology

Across every zone, the same consistent pattern was applied:

1. **Group related rules with separators and color-coded sections** (e.g. "LAN Services," "Web Services," "NTP Services," "ICMP Rules") — this makes a rule set that's readable months later, not just at the moment it was written.
2. **Use aliases instead of raw IP addresses** wherever a rule needs to reference a set of hosts, a port, or a service — `YARD subnets`, `DNS_SERVER`, `HTTP_PORT`, `INTERNAL_<org>` (an alias grouping all internal address space) are referenced throughout rather than hard-coded addresses, which keeps rules readable and makes a later network change a single alias edit instead of a hunt through every rule.
3. **Permit narrowly, deny broadly, and always finish with an explicit default-deny rule** at the bottom of each interface's rule set — pfSense (like most stateful firewalls) evaluates rules top-down and applies the first match, so rule order and an explicit final deny are both deliberate design choices, not an afterthought.

### LAN Rules

The LAN rule set permits specific, named services (DNS to a domain controller, monitoring traffic, HTTP/HTTPS/SSH to a specific operational zone) while explicitly denying the same protocols toward other internal zones — the same protocol can be fine toward one destination and a policy violation toward another, so rules are written per-destination rather than as blanket protocol allowances.

![pfSense LAN rule set showing grouped sections for LAN services, web services, NTP, and a final default-deny rule](screenshots-pfsense/pfsense-lan-rules.png)
*LAN interface rules — permitted services grouped by purpose, explicit deny rules toward other internal zones, default deny at the bottom.*

### YARD Rules (Operational Zone)

The YARD zone follows the same structure but with a narrower service set appropriate to a semi-trusted operational network: monitoring access to a dedicated host, outbound HTTP/SSH restricted to *external* destinations only (explicitly excluding other internal zones via a negated internal-address alias), DNS to a specific server, and ICMP permitted only to the zone's own gateway.

![pfSense YARD rule set, including a rule denying ICMP from YARD to any other destination](screenshots-pfsense/pfsense-yard-rules.png)
*YARD zone rules — note the explicit deny rule blocking ICMP from YARD to anywhere outside its own gateway, layered underneath the broader permit rules above it.*

A supporting ruleset view shows the NTP and ICMP sections in more detail, including the "deny ICMP from YARD to any" rule and the standard LAN default-allow rules for comparison:

![Closer view of NTP and ICMP rule sections, including a deny rule for ICMP originating from the YARD subnet](screenshots-pfsense/pfsense-ntp-icmp-rules.png)

### OT Rules (Operational Technology — Isolated Segment)

The OT segment follows a materially different, much stricter philosophy appropriate to operational technology networks: **no general network access of any kind.** The only permitted traffic is ICMP ping from OT hosts to their own default gateway (for basic reachability monitoring), with every other ICMP type explicitly denied, followed by a catch-all deny rule blocking all other traffic from the OT subnet outright.

![pfSense OT rule set — ICMP ping to the firewall permitted, all other ICMP denied, and a final catch-all deny for all other OT traffic](screenshots-pfsense/pfsense-ot-rules.png)
*The OT segment: the narrowest possible rule set, reflecting the "no business need for general connectivity" posture appropriate to isolated operational-technology networks.*

This mirrors a real and increasingly important security pattern: OT/ICS networks (industrial control systems, building automation, rail signaling equipment, and similar) are generally built on the assumption that *nothing* should reach them except what is explicitly required for monitoring — the opposite default posture from a general-purpose LAN.

---

## Automated Policy Validation

Rather than validating the resulting rule set by manually testing a handful of connections, the environment included a purpose-built test harness — a small web application (and matching CLI tool) that runs a defined battery of connectivity tests against the firewall policy and reports pass/fail for each one: expected-reachable destinations that should work, and expected-blocked destinations that should be refused.

![Automated firewall policy validation tool showing 14 of 14 connectivity tests passing — pings, DNS resolution, and TCP connection tests against both permitted and explicitly blocked destinations](screenshots-pfsense/pfsense-trackwalker-validation.png)
*An automated test suite validating the firewall policy end to end — gateway reachability, DNS resolution behavior, explicitly blocked destinations confirmed as blocked, and permitted external services confirmed as reachable, all in a single run.*

The test battery covered:
- Default gateway reachability
- Correct DNS server assignment and resolution of both internal and external names
- A direct DNS query to an external resolver, confirmed as blocked (forcing all DNS through the approved internal resolver)
- TCP connectivity to permitted external services on expected ports
- TCP connectivity to destinations that should be explicitly blocked, confirmed as timed out/dropped rather than merely slow
- NTP synchronization to the approved time source

**Lesson learned:** Manually testing "does this one thing work" after a rule change doesn't scale, and it's easy to accidentally fix one rule while breaking something that used to work. Having a repeatable, scripted validation suite — one that checks both the things that *should* work and the things that *shouldn't* — is the difference between "I think this rule set is correct" and "I can prove this rule set is correct," and it's a habit worth carrying into any environment with firewall rules that change over time.

---

## Lessons Learned (Overall)

- **Rule order and an explicit default-deny are not optional details** — in a first-match, top-down evaluation model, where a rule sits in the list changes its meaning entirely.
- **Aliases are a readability and maintainability investment, not just a convenience** — a rule set built entirely from named aliases is something a colleague (or your future self) can actually audit at a glance.
- **Different network zones warrant genuinely different default postures.** A general LAN, a semi-trusted operational zone, and an isolated OT segment aren't the same problem with different IP ranges — they call for materially different rule philosophies (narrow-permit vs. deny-everything-but-monitoring).
- **Redundant firewalls without configuration sync demand discipline.** Every rule had to be applied twice, by hand, to keep both firewalls consistent — a good illustration of why configuration-sync tooling exists in production HA firewall pairs.
- **Automated validation catches what manual testing misses.** Building (or in this case, using) a scripted test suite against the firewall policy turned "I'm fairly confident this works" into a reproducible, re-runnable proof.

## Tools and Platforms Used

pfSense (Community Edition), CARP (first-hop redundancy), firewall aliases and rule separators, an automated connectivity/policy validation test tool.

## Skills Demonstrated

Interface-based firewall rule design, multi-zone network segmentation, redundant firewall configuration and the operational discipline it requires, alias-based rule maintainability practices, OT/ICS-appropriate security posture design, and automated policy validation methodology.
