# Network Forensics with Wireshark: Case Studies in Traffic Analysis

## Overview

This document covers packet-level investigation and protocol analysis using Wireshark across several distinct scenarios: a public digital-forensics training case (identifying a harassment suspect from network evidence), general TCP/IP diagnostic techniques applied to a captured network trace, and protocol-specific analysis of two well-known, publicly distributed sample captures. Together these demonstrate filter construction, stream reconstruction, and evidence-based reasoning from raw traffic.

---

## Case 1: Nitroba State University — Identifying a Harassment Suspect

This is a well-known, publicly available digital forensics training scenario (the "Nitroba" case, widely used in forensics courses) rather than a real incident: a fictional university reports a harassing, anonymous email sent to a faculty member, and the task is to identify the sender from a network capture taken on the campus wireless network.

### Investigative Approach

1. Filtered the capture to HTTP POST requests (`http.request.method == "POST"`), since the harassment was reportedly sent through a web-based "send anonymous email" service rather than a traditional mail client
2. Located the POST request to the anonymous email service and expanded the HTML form data submitted in the request body
3. Recovered the full submitted form — sender email, destination, subject line, and message body — directly from the packet, along with a session cookie tying the submission to a specific HTTP session

![Wireshark packet detail showing a POST request to an anonymous email service, with the full submitted form fields (sender address, subject, and message body) visible in the HTTP form data](assets/wireshark-case-studies/wireshark-nitroba-post-evidence.png)
*The POST request body, decoded by Wireshark as HTML form data — this is the core piece of evidence tying a specific network session to the harassing message.*

### Key Technique: Following the Full Conversation

Rather than relying on a single packet, the surrounding request/response chain (visible via Wireshark's `[Response in frame: ...]` and `[Next request in frame: ...]` links) was used to confirm the message was successfully submitted and to establish a timeline, rather than assuming a single captured POST request told the whole story.

### Attribution Reasoning

With the session identified, the investigation then needed to tie that specific HTTP session back to a specific device/user on the network — the kind of correlation step (matching a session cookie or source host back to other activity by the same host elsewhere in the capture) that separates "I found a suspicious packet" from "I can support who sent it."

---

## Case 2: General TCP/IP Diagnostic Techniques

A separate network security capture was used to practice several diagnostic filters that come up constantly in real troubleshooting and monitoring work, independent of any specific "incident."

### Identifying Out-of-Order TCP Segments

Using the `tcp.analysis.out_of_order` filter, Wireshark's own TCP analysis engine flags segments that arrived in a different order than their sequence numbers indicate — usually a sign of network path asymmetry, congestion, or packet reordering upstream rather than an application-level problem. Confirming this with the sequence/acknowledgment numbers in the detail pane (rather than just trusting the color-coded flag) is the difference between citing a tool's conclusion and verifying it.

![Wireshark packet list filtered on tcp.analysis.out_of_order, with the packet detail pane showing relative and raw sequence/acknowledgment numbers for a flagged segment](assets/wireshark-case-studies/wireshark-tcp-out-of-order.png)
*Out-of-order TCP segments identified via Wireshark's built-in analysis, with the underlying sequence numbers inspected directly rather than taking the flag at face value.*

### Recognizing a Traceroute-Style Probing Pattern

A capture filtered down to traffic between two specific hosts showed a distinctive pattern: a burst of UDP packets to steadily increasing destination ports, interleaved with ICMP "Time-to-live exceeded in transit" responses from a sequence of different intermediate addresses. This is the signature of a traceroute-style tool — each probe is sent with an incrementing TTL specifically so that it expires at the next hop in the path, and the resulting ICMP error reveals that hop's address, one at a time.

![Wireshark packet list showing a pattern of UDP packets to incrementing destination ports interleaved with ICMP Time-to-live-exceeded responses, characteristic of a traceroute-style tool](assets/wireshark-case-studies/wireshark-ttl-exceeded-pattern.png)
*A classic traceroute fingerprint: UDP probes with climbing destination ports, each answered by an ICMP TTL-exceeded message from a different intermediate hop.*

**Lesson learned:** Recognizing this pattern by its *shape* (incrementing ports, TTL-exceeded responses from different sources) is far more useful than memorizing "traceroute uses UDP" as a fact — real captures rarely announce the tool that generated them, so pattern recognition is what actually transfers to an unfamiliar capture.

### Confirming a Clean TCP Connection Teardown

Isolating a single TCP conversation with `tcp.stream == <n>` and scrolling to its end showed a textbook graceful close: a `FIN, ACK` from one side, a `FIN, ACK` back from the other, and a final `ACK` completing the exchange — confirming the connection ended cleanly rather than being reset or timing out, which matters when ruling out a dropped-connection theory during troubleshooting.

![Wireshark packet list showing a single isolated TCP stream, filtered with tcp.stream, ending in a standard FIN/ACK, FIN/ACK, ACK connection teardown sequence](assets/wireshark-case-studies/wireshark-fin-ack-teardown.png)
*Isolating one TCP stream end-to-end makes the connection's full lifecycle — including a clean shutdown — easy to verify at a glance.*

---

## Case 3: Protocol Analysis Using Public Sample Captures

Two additional exercises used long-standing, publicly distributed Wireshark sample captures (the kind commonly used in training material and widely available online) to practice protocol-specific analysis rather than general TCP diagnostics.

### Reconstructing an HTTP Conversation

Using **Follow → HTTP Stream** on a capture of search-autocomplete traffic reconstructed the full back-and-forth conversation as readable text — every request header, every JSON autocomplete response, and the session cookie — in one view, instead of reading request and response as separate, disconnected packets.

![Wireshark's Follow HTTP Stream view showing a reconstructed back-and-forth HTTP conversation, including request headers, cookies, and JSON autocomplete responses](assets/wireshark-case-studies/wireshark-http-follow-stream.png)
*Follow HTTP Stream turns a scattered sequence of packets into a single readable transcript of the conversation — the fastest way to understand what an HTTP exchange actually contained.*

### Identifying and Reading a Legacy Chat Protocol

A separate sample capture containing MSN Messenger (MSNMS) protocol traffic was analyzed using a text-pattern search across the capture, which surfaced protocol commands, contact handles, and message payloads embedded in the older, largely plaintext protocol — a useful reminder that not every protocol wraps its content in a format Wireshark has a dedicated dissector for, and raw string searching across a capture is still a legitimate and sometimes necessary technique.

![Wireshark packet list showing MSNMS protocol traffic with visible protocol commands, contact handles, and message content, located via a text-pattern search across the capture](assets/wireshark-case-studies/wireshark-msnms-protocol.png)
*Older, lighter-weight protocols are often readable as near-plaintext — searching the capture directly surfaced usable evidence without needing a protocol-specific stream reassembly feature.*

---

## Lessons Learned (Overall)

- **A single suspicious packet is a lead, not a conclusion.** The Nitroba case, like real investigations, required following the surrounding request/response chain and correlating a session back to a host — not just finding one incriminating packet.
- **Learn to recognize traffic patterns, not just protocol names.** The traceroute fingerprint (incrementing ports + TTL-exceeded responses) is far more transferable knowledge than "that tool uses UDP," since real-world captures don't label themselves.
- **Built-in analysis flags (like out-of-order detection) are a starting point for verification, not a final answer** — checking the underlying sequence numbers confirms what the color-coding is claiming.
- **Not every protocol needs a dissector to be readable.** Plaintext or lightly-encoded protocols can often be investigated with a straightforward string search across the capture when a purpose-built analysis feature isn't available.

## Tools and Platforms Used

Wireshark (display filters, Follow HTTP Stream, TCP analysis flags, string search across a capture).

## Skills Demonstrated

Packet-level evidence analysis, display filter construction, HTTP/TCP stream reconstruction, protocol-agnostic pattern recognition (traceroute fingerprinting), TCP connection lifecycle verification, and investigative correlation across multiple packets rather than single-packet inspection.
