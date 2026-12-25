# Data Loss Prevention Policy Design (Trellix DLP)

## Overview

This document covers planning, implementing, and validating several Data Loss Prevention (DLP) controls using Trellix DLP, managed through Trellix ePolicy Orchestrator (ePO). It progresses from basic environment setup through increasingly specific policy logic: keyword-based blocking, dictionary-based classification combined with file-type matching, pattern-based classification (testing against a known public credential format), a "request justification" workflow as an alternative to a hard block, and location-aware classification using content tracking.

DLP tooling is often underrepresented in entry-level security portfolios relative to firewalls or endpoint detection, despite being a core control in most mature security programs, so this was a deliberate area to build hands-on depth in. All hostnames, IP addresses, and credentials below are illustrative examples, not the lab's actual values.

---

## Environment Setup

Before any policy logic could be built, the DLP module itself needed enabling and licensing:

- Created a dedicated evidence file share on the ePO server (e.g. `\\epo-server\evidence$`) where DLP stores copies of files that trigger a rule, with full-control share permissions configured for the service account that writes to it
- Applied the Trellix DLP license key to ePO and validated it in the console
- Pointed DLP's **Default Evidence Storage** setting at the new share and tested the stored credentials before saving
- Created a dedicated end-user group and permission set scoped specifically to DLP administration (Policy Manager, Classifications, Incident Management, Case Management, Operational Events, and related modules) rather than granting broad administrative rights — a reasonable approach for separating DLP administration from general ePO administration in a real organization
- Deployed the DLP client package to the target endpoint through the standard Product Deployment workflow and confirmed installation both from the endpoint's own DLP console and from the ePO console

![Trellix DLP Endpoint console showing the client is running in device control and content-aware removable storage protection mode, with the assigned policy name and revision](screenshots-trellix/dlp-about.png)
*Confirming the DLP client is installed, active, and has received its assigned policy — the first thing to check before troubleshooting a rule that doesn't seem to fire.*

**Lesson learned:** Granting a narrow, DLP-specific permission set instead of reusing a general administrator role is a small design choice, but it mirrors how access should be scoped in a real environment — DLP incident data is sensitive in its own right and shouldn't be visible to every ePO administrator by default.

---

## Control 1: Keyword-Based Removable Storage Block

The first control blocks copying files containing a government identification number pattern (a Canadian Social Insurance Number, in this case) to removable storage.

**Steps:**
1. Created a new Classification Group, then a Classification within it using a **Keyword** content condition matching the relevant term
2. Created a new Rule Set, added a **Removable Storage Protection** rule referencing that classification, set severity to Major, and restricted enforcement to the Windows DLP client (the Mac client checkbox was not needed for this scope)
3. Set the Reaction to **Block**, with a custom end-user notification message and incident reporting (including storing the original file as evidence) enabled
4. Assigned the new rule set to a DLP policy, then applied it to the target system group

**The revision/pending-changes workflow:** Trellix DLP policy changes follow the same two-stage commit pattern used elsewhere in the Trellix product line — a saved change creates a new policy **revision**, but it isn't active on endpoints until the **Pending Changes** are explicitly applied. This caught out an early test: a rule that "didn't seem to work" turned out to simply not have been pushed out yet.

**Validation:** A test file containing the matching keyword was created on the endpoint and copied to an attached USB drive. The transfer was blocked, and the event appeared in both the endpoint's own DLP console and the ePO DLP Incident Manager, including the matched rule, the classification, the destination type, and a timestamp.

![DLP Incident Manager dashboard showing three removable-storage incidents, broken down by rule set, classification, and destination](screenshots-trellix/dlp-incident-manager.png)
*Centralized incident visibility — exactly what makes DLP practical at scale instead of relying on checking individual endpoints.*

---

## Control 2: Combined Dictionary + File-Type Removable Storage Block

The second control demonstrates two classification techniques working together, rather than a single keyword:

1. **Dictionary-based classification:** built a custom Dictionary containing a set of domain-relevant terms (e.g. security operations terminology such as detection, threat hunting, and tooling names), each scored so that a single match meets the detection threshold — more maintainable than a flat keyword list, since new terms can be added to the dictionary and every rule referencing it updates automatically
2. **File-type classification:** a separate classification matching PDF files by extension/file type, independent of content

Both classifications were added to a single Removable Storage Protection rule (a match on *either* triggers the block), demonstrating that a rule's trigger condition doesn't need to be a single classification — DLP rules commonly need to catch several distinct data types under one control.

**Validation:** A text file containing dictionary terms, and a PDF generated from it via "Print to PDF," were each copied to a USB drive and both were blocked, confirming both classification paths fire correctly through the same rule.

---

## Control 3: Pattern-Based Classification — Testing a Built-In Credential Pattern

Rather than building a new classification from scratch, this step validated one of Trellix DLP's **built-in** classifications: a pattern matching AWS-style access key and secret key formats (an AWS Access Key ID is a fixed-length string with a recognizable prefix; a Secret Access Key is a fixed-length string paired with it).

Using the built-in **Classification Tester**, a sample file was built using Amazon's own published example/placeholder key format (specifically documented by AWS as safe to use in examples — not a real credential) and run against the classification to confirm a match, noting which pattern matched and the resulting confidence score relative to the classification's threshold.

**Lesson learned:** Testing a classification against a deliberately well-known, publicly-documented "fake" credential format is a safe, reliable way to validate pattern-matching logic without creating or handling anything resembling an actual secret.

---

## Control 4: "Request Justification" as an Alternative to Hard Blocking

Not every DLP violation should be silently blocked — sometimes the better control is to make the user pause and justify the action, which still gets logged for later review. This control combined two built-in classifications (Personally Identifiable Information and a regulated-data category) into a single Removable Storage Protection rule, but with the **Reaction set to Request Justification** instead of Block.

This means: a file matching either classification can still be copied to removable storage, but the user is prompted to supply a business reason first, and that justification is captured in the resulting incident record — a reasonable middle ground between "block everything" (which generates support tickets) and "silently allow everything" (which creates risk with no visibility).

---

## Control 5: Location-Aware Classification via Content Tracking

The final and most advanced control restricts the keyword rule from Control 1 so that it fires **only** for files that originated from a specific network location, rather than for any file containing the matching keywords anywhere on the system.

**Steps:**
1. Built a Dictionary of the relevant keywords (separate from Control 2's dictionary, scoped to this exercise)
2. Defined a **Network Share** definition pointing at the specific share path
3. Built a **Content Tracking** rule that tags any file copied from that share with a custom tag as it moves
4. Built a classification requiring **both** the dictionary match **and** the content-tracking tag — so a file with the same keywords created somewhere else on the system does *not* match, only one that actually came from the tracked share
5. Applied the classification to a Removable Storage Protection rule set to Block

**Validation:** A file copied from the tracked share to the desktop, then to USB, was blocked. A separate file created elsewhere with identical keyword content, copied to USB, was **not** blocked by this rule — confirming the rule is genuinely scoped to file provenance rather than content alone.

**Lesson learned:** Content tracking is what separates "keyword matching" from genuinely location-aware DLP — it's the difference between flagging any file that happens to contain a term, and flagging specifically the files that came from a location you've designated as sensitive, which is a much more precise (and much less noisy) control in a real environment.

---

## Lessons Learned (Overall)

- **The revision/pending-changes model is easy to miss** across the whole Trellix product line, not just DLP — always confirm pending changes have actually been applied before assuming a rule is broken.
- **Classification design is as important as the block/allow decision.** Keyword lists, dictionaries, file-type matches, built-in patterns, and content tracking are different tools for different precision needs — using the wrong one creates either false positives (too broad) or missed detections (too narrow).
- **Block vs. Request Justification is a policy decision, not just a technical toggle** — it changes the user experience and the kind of data a security team ends up reviewing.
- **Always validate end to end.** Reviewing a rule's configuration is not the same as confirming it works — every control here was validated with an actual file transfer attempt and a check of the resulting incident record.

## Tools and Platforms Used

Trellix Data Loss Prevention, Trellix ePolicy Orchestrator (ePO), Windows endpoint client, removable USB storage media, network file share.

## Skills Demonstrated

DLP environment setup and licensing, scoped permission-set design, classification design (keyword, dictionary, file-type, built-in pattern matching, content tracking), Removable Storage Protection rule authoring, policy revision and deployment workflow, and end-to-end control validation and incident review.
