# Trellix Endpoint Security: Deployment, Active Directory Integration, and Custom Detection Rules

## Overview

This document covers an end-to-end deployment of Trellix Endpoint Security, managed through Trellix ePolicy Orchestrator (ePO), across a small lab environment. It spans four stages that build on each other:

1. ePO server installation and base configuration
2. Active Directory integration and automated agent deployment
3. Common policy management and tamper-resistance (self-protection) validation
4. On-Access/On-Demand scanning, Access Protection, and custom Exploit Prevention rule authoring

All server names, IP addresses, and domain details below are generic examples. Where the original environment used a training/placeholder password or account, that detail has been omitted rather than reproduced.

---

## Part 1: ePO Server Installation and Base Configuration

The ePO server was built as a single all-in-one installation (SQL Server Express, then ePO itself on top), which Trellix recommends only for a limited number of managed endpoints — a useful distinction to know when scoping a design for a larger environment versus a lab/proof-of-concept.

Key steps:
- Installed Microsoft SQL Server Express as the backing database
- Installed Trellix ePO itself, then applied the latest service pack/update bundle
- Disabled "Auto Close" on the ePO and Events databases in SQL Server Management Studio — leaving this enabled can cause the database to unload between queries, which shows up as intermittent console slowness or failed report generation
- Removed an incompatible legacy extension before updating, since Trellix's updater will refuse to proceed if an installed extension isn't compatible with the target version
- Checked in the updated Trellix Agent package afterward and confirmed it showed as "up to date" in the Software Catalog

**Lesson learned:** Database connection settings (like Auto Close) are easy to overlook during an all-in-one install, but they directly affect console reliability later. Checking them early saved troubleshooting time down the line.

## Part 2: Trellix Agent Deployment

With the server built, the next step was pushing the Trellix Agent to a Windows 10 endpoint:

1. Added the endpoint to the System Tree under a dedicated subgroup for non-domain-joined systems
2. Disabled the Windows Firewall temporarily on the endpoint to rule out a common cause of failed agent push (this is a lab-only step — in a production rollout, the correct approach is a firewall rule permitting ePO's required ports, not disabling the firewall)
3. Created a new Product Deployment task targeting the endpoint, set to run immediately
4. Issued an Agent Wake-Up Call from the System Tree and confirmed success in the Server Task Log
5. When the wake-up call initially failed, reordered the Agent Contact Method under Server Settings to prioritize IP address over NetBIOS name — this is a common fix when agent communication fails in a lab network without reliable name resolution

Once the deployment completed, the endpoint showed a new system tray icon for Trellix Endpoint Security, and the Product Deployment task in ePO reported 100% complete.

**Lesson learned:** When an agent wake-up call fails, the Agent Contact Method priority order is one of the first things worth checking — environments without clean DNS/NetBIOS resolution benefit from trying IP address first.

## Part 3: Active Directory Integration

To scale beyond manual endpoint management, the environment was integrated with Active Directory so that ePO could sync systems automatically:

- Created a dedicated security group for ePO administrators, added it to Domain Admins, and granted it local administrator rights on target workstations via a Group Policy Object — since pushing the agent remotely requires both domain-level and local administrative rights on the target
- Configured a Group Policy–delivered firewall rule permitting the subnet ePO's agent-push traffic needed, alongside the remote file share and ICMP access the agent installer requires
- Set `LocalAccountTokenFilterPolicy` to `1` via a registry key delivered through Group Policy — without this, Windows' remote UAC token filtering blocks the local administrator token from working remotely, which silently breaks agent push even when the account technically has the right permissions
- Registered the domain controller as an LDAP server in ePO, then synced a specific Organizational Unit into the ePO System Tree as a matching subgroup
- Confirmed the Trellix Agent was pushed automatically to newly synced systems, and that endpoints transitioned from an unmanaged to a managed state once the agent checked in

**Lesson learned:** `LocalAccountTokenFilterPolicy` is a small, easy-to-miss registry setting, but it's a common root cause when remote administrative deployment tools work from the console's perspective (showing success) but fail silently on the target.

## Part 4: Common Policy Management and Self-Protection Testing

The Endpoint Security Common Policy controls baseline client behavior — including whether the software can be tampered with locally. To understand this control in practice, a duplicate policy was created and deliberately hardened, then tested against local tampering attempts:

**Policy changes made:**
- Required a password to uninstall the client locally
- Enabled Self Protection for files/folders, registry, and running processes, with a block-and-report action
- Enabled debug-level event logging reported back to ePO

**Validation performed on the endpoint, once the policy applied:**
1. Attempted to uninstall Trellix Endpoint Security Platform through Programs and Features — the uninstaller correctly prompted for a password before proceeding (request cancelled rather than entering it, to avoid an unplanned reboot)
2. Opened Task Manager and attempted to end Trellix-related processes — Self Protection blocked the attempts
3. Reviewed the resulting Threat Event Log entries in ePO, which recorded the blocked actions under the "Self Protection" threat category, including the exact process and rule that triggered

![Password prompt blocking a local uninstall attempt of Trellix Endpoint Security](screenshots-trellix/uninstall-password-prompt.png)
*Self Protection enforcing a password requirement before the client can be uninstalled locally.*

![ePO Threat Events log showing a blocked Self Protection violation](screenshots-trellix/epo-threat-events-self-protection.png)
*An Access Protection rule violation under the "Self Protection" category, logged centrally in ePO after a local tampering attempt.*

**Lesson learned:** Self Protection isn't just a checkbox — testing it hands-on (attempting the uninstall, trying to kill the process) is the only way to confirm the policy actually behaves as configured, and the centralized event log is what makes this auditable at scale rather than something you'd have to check endpoint-by-endpoint.

## Part 5: On-Access and On-Demand Scanning

A custom On-Access Scan policy was built and validated using the EICAR test file (an industry-standard, harmless string recognized by antivirus engines specifically for safe testing purposes):

- Enabled all relevant scan options except suspicious email attachment detection (not applicable to this test scenario)
- Set the GTI (threat intelligence) sensitivity level to High
- Customized the end-user notification message
- Placed an EICAR test file on the endpoint desktop and confirmed On-Access Scan detected and deleted it immediately, before any user interaction was even required

![On-Access Scan detecting and deleting the EICAR test file the moment it's placed on the desktop](screenshots-trellix/on-access-scan-detect.png)
*On-Access Scan intercepting and removing the EICAR test file in real time.*

A follow-up exercise explored creating a scan exclusion for the same file/folder, to understand how exclusions behave — useful for scenarios like excluding a known-safe application directory that otherwise triggers false positives.

On-Demand Scan configuration was also reviewed, including right-click scan behavior on a file that had been excluded from On-Access scanning:

![File Explorer and the On-Access Scan event log showing repeated EICAR detections across multiple test runs](screenshots-trellix/on-access-scan-deleted.png)
*On-Access Scan's event history, showing consistent detection and deletion across repeated tests.*

Recommended scan scheduling (based on Trellix's published best practices) was implemented as a combination of a daily memory/process scan, a daily quick scan, and a weekly full scan — balancing endpoint performance against detection coverage, since scanning "everything, constantly" isn't practical on real hardware.

**Lesson learned:** On-demand scans can silently fail or report "Failed" in the event log if the task's time-limit setting is too short, or if the "scan anytime" / CPU throttle options aren't configured to allow the scan to run on a busy system — worth checking first before assuming a scan configuration itself is broken.

## Part 6: Access Protection and Exploit Prevention

With baseline protection and AD integration in place, the final stage focused on writing and testing custom detection logic.

### Access Protection

A custom Access Protection rule was created to block and report on execution of the Windows Calculator application — a safe, observable stand-in for demonstrating how application-blocking rules work end to end (rule creation → endpoint enforcement → central logging), without needing a genuinely risky binary to prove the concept.

### Exploit Prevention and Custom Expert Rules

Two custom Expert Rules were authored against the Exploit Prevention engine:

1. **PowerShell spawned by a Living-off-the-Land binary (LOLBin):** detects PowerShell being launched by a parent process not normally expected to spawn it — a common technique in fileless and living-off-the-land attacks, since LOLBins are legitimate, signed system binaries being abused rather than malware being dropped
2. **PowerShell dropping an executable to disk:** detects a PowerShell process writing an executable file — a common early-stage indicator of a malicious payload being staged on disk

Both rules were initially run in Report-only mode, which is standard practice for a new custom rule — observing what it would have blocked, in a live environment, before switching it to active enforcement, to avoid false-positive-driven outages.

A further validation exercise confirmed detection of **PowerShell invoked with a hidden window flag** — a classic signal of an attacker (or malicious script) attempting to run PowerShell without the user noticing, and a built-in signature worth knowing how to test and confirm is actually enabled, rather than assuming it works by default.

![ePO Server Task Log and the Trellix Endpoint Security status panel showing a clean threat summary](screenshots-trellix/server-task-log-status.png)
*ePO's Server Task Log alongside the endpoint's own threat status panel — the two views used together to confirm agent health and policy application.*

**Lesson learned:** Running a new custom detection rule in report-only mode first is a small habit that prevents a poorly-tuned rule from blocking legitimate activity in a live environment — tune on real traffic, then flip to enforcement.

---

## Skills Demonstrated

ePO server installation and database configuration, Trellix Agent deployment and troubleshooting, Active Directory and Group Policy integration for security tooling, endpoint tamper-protection (self-protection) validation, On-Access/On-Demand antivirus scan configuration and testing, custom Access Protection rule authoring, and custom Exploit Prevention Expert Rule authoring (including LOLBin detection and fileless-attack indicators).

## Tools and Platforms Used

Trellix ePolicy Orchestrator (ePO), Trellix Agent, Trellix Endpoint Security (Threat Prevention), Microsoft SQL Server Express, Active Directory, Group Policy Management.
