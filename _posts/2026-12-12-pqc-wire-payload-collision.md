---
layout: post
title: "Why PQC's 34x-72x Payload Expansion Breaks 1,500 B MTUs and Strands Silicon"
image: /images/2026/pqc-wire-payload-collision.jpg   # full-bleed hero, 16:7
image_alt: "Asymmetric Compute vs. Immutable Silicon Episode 3: Why PQC's 34x-72x Payload Expansion Breaks 1,500 B MTUs and Strands Silicon"
takeaways:
  - "ML-KEM-768 (1,184 B pubkey / 1,088 B CT) and ML-DSA-65 (1,952 B / 3,309 B sig) vs Ed25519 (32 B / 64 B) = 34x-72x expansion"
  - "255 B smartcard/Titan short-APDU ceiling and 64 KB extended-APDU firmware bottlenecks break legacy hardware tokens"
  - "U.S. national Minimum Viable Protection floor: $1.09B-$2.94B across critical sectors, 75-85% integration & testing labor"
date: 2026-12-12
series: asymmetric-compute-pivot
series_name: "Asymmetric Compute vs. Immutable Silicon"
episode: 3
categories: ["Infrastructure", "Embedded Systems", "Capital Allocation"]
tags: ["mtu", "apdu", "scada", "cnsa-2-0", "stranded-silicon"]
author: w8mej
excerpt: "ML-KEM and ML-DSA expand wire artifacts 34x-72x (1,184 B to 4,627 B), colliding with 1,500 B Ethernet MTUs, 255 B smartcard short-APDUs, DO-178C avionics, and 36-60 month EHV transformer backlogs. That drives a $1.09B-$2.94B U.S. MVP CapEx"
---

*Episode 3 of 4 in the [Asymmetric Compute vs. Immutable Silicon](https://www.securesql.info/tech_posts/2026/12/09/asymmetric-compute-vs-immutable-silicon/) series.*

Cloud engineers treat cipher upgrades as a package bump. On physical networks, avionics, smartcards, and industrial OT, Post-Quantum Cryptography collides directly with hardcoded byte ceilings.

![Exhibit 7: Why PQC Collides with Embedded Silicon — Key & Signature Sizes vs. Fixed Hardware Buffers](/images/2026/PQC_Hardware_Buffer_Collision.png)

## 34x to 72x Expansion Meets Immutable Buffers

Look at the wire math. `Ed25519` fits inside 32-byte public keys and 64-byte signatures, whereas `ML-DSA-65` jumps to 1,952 bytes and 3,309 bytes and `SLH-DSA` reaches 49,856 bytes. Hardware buffers do not stretch.

That jump breaks physical assumptions across the stack. Legacy middleboxes silently drop fragmented handshakes above the 1,500-byte Ethernet MTU. Smartcards and hardware tokens run straight into 255-byte short-APDU limits and 64 KB extended-APDU firmware ceilings. Meanwhile `DO-178C` avionics, tactical radios, and SCADA controllers turn over on 5-to-25-year hardware clocks, compounded by 36-to-60-month EHV transformer backlogs. Target's $100M POS fleet replacement showed what happens when hardcoded crypto turns physical assets into stranded CapEx.

```text
+-----------------------------------------------------------------------+
|  34x-72x PQC WIRE EXPANSION vs. FIXED HARDWARE BUFFER CEILINGS        |
|                                                                       |
|  Ed25519:   32 B key /    64 B sig   --> Fits 255 B short-APDU        |
|  ML-DSA-65: 1,952 B  / 3,309 B sig   --> Exceeds 1,500 B Ethernet MTU |
|  SLH-DSA:   up to 49,856 B sig       --> Exceeds 64 KB smartcard RAM  |
|  Result:    75-85% of $1.09B-$2.94B MVP floor = integration labor     |
+-----------------------------------------------------------------------+
```

## The $1.09B to $2.94B MVP Floor Is 75% to 85% Integration Labor

Across U.S. critical infrastructure, Minimum Viable Protection (MVP) carries a $1.09B to $2.94B capital floor. Roughly 75% to 85% of that spend is integration, regression testing, and bump-in-the-wire `FIPS 140-3` proxy deployment paired with local Stratum-1 GNSS/Rubidium timing, not hardware BOM.

*Read the full 12-exhibit briefing at [https://www.securesql.info/tech_posts/2026/12/09/asymmetric-compute-vs-immutable-silicon/](https://www.securesql.info/tech_posts/2026/12/09/asymmetric-compute-vs-immutable-silicon/).*
