---
layout: post
title: "Q1 2027 PQC Execution: Three-Horizon Pivot and Zero-CapEx AREDN Edge Hardening"
image: /images/2026/three-horizon-pivot-and-aredn.jpg   # full-bleed hero, 16:7
image_alt: "Asymmetric Compute vs. Immutable Silicon Episode 4: Q1 2027 PQC Execution: Three-Horizon Pivot and Zero-CapEx AREDN Edge Hardening"
takeaways:
  - "Jan 1, 2027 mandatory DoD/NSS CNSA 2.0 new-acquisition gate (ML-KEM-1024, ML-DSA-87, LMS/XMSS)"
  - "Three-Horizon Roadmap: H1 (90-day auth/KEX pivot) -> H2 (2027-2028 P-384/ML-DSA & OT proxies) -> H3 (2029-2031 ASIC retirement)"
  - "Appendix A AREDN field architecture: colocation supernode + Noise_IKpsk2 / RFC 8784 PPK at zero hardware CapEx"
date: 2026-12-13
series: asymmetric-compute-pivot
series_name: "Asymmetric Compute vs. Immutable Silicon"
episode: 4
categories: ["Operations", "Defense & OT", "Network Architecture"]
tags: ["cnsa-2-0", "noise-ikpsk2", "rfc-8784", "aredn", "board-governance"]
author: w8mej
excerpt: "Leadership must enforce a zero-waiver Jan 1, 2027 CNSA 2.0 acquisition gate, execute a 3-horizon roadmap (2027-2031), and harden constrained edge/OT links with zero hardware CapEx via Noise_IKpsk2 + RFC 8784 symmetric PSK wrapping (as demon"
---

*Episode 4 of 4 in the [Asymmetric Compute vs. Immutable Silicon](https://www.securesql.info/tech_posts/2026/12/09/asymmetric-compute-vs-immutable-silicon/) series.*

On January 1, 2027, DoD and National Security Systems enforce the mandatory `CNSA 2.0` new-acquisition gate (`ML-KEM-1024`, `ML-DSA-87`, `LMS`/`XMSS`). Boards can pass the 2029 Accountability Test. It takes three moves in parallel.

During Horizon 1 (the first 90 days of Q1 2027), leadership freezes non-crypto-agile hardware CapEx, turns on `RFC 10024` hybrid KEX, and rotates active 256-bit authentication surfaces (`ECDSA P-256`/`Ed25519` certs, `ES256` JWTs, SSH host keys). Across Horizon 2 (2027 to 2028), teams move internal PKI and `ALTS` onto `P-384` bridges toward `ML-DSA`, while wrapping unpatchable OT behind bump-in-the-wire `FIPS 140-3` proxies and local Stratum-1 timing. Horizon 3 (2029 to 2031) retires legacy ASICs on normal refresh cycles under a binding Board Resolution.

## Appendix A: Zero-CapEx Edge Hardening (`AREDN`)

Edge networks cannot wait for 2030 silicon. Constrained hub-and-spoke RF and OT fleets do not need new hardware to survive 256-bit ECC erosion. Pairing a colocation supernode with `Noise_IKpsk2` (WireGuard pre-shared keys) and `RFC 8784` PPK wraps existing links in 256-bit symmetric entropy inside standard 1,500-byte MTUs at $0 hardware CapEx.

```text
+-----------------------------------------------------------------------+
|  APPENDIX A: ZERO-CAPEX CONSTRAINED-EDGE HARDENING (AREDN)            |
|                                                                       |
|  [Constrained CPE] --(Noise_IKpsk2 / RFC 8784 PPK)--> [Colo Supernode]|
|   1,500 B MTU intact     Symmetric 256-bit PSK wrap    PQC north/south|
|   $0 Hardware CapEx      Immune to 256-bit ECC decay   RFC 10024 edge |
+-----------------------------------------------------------------------+
```

*Read the full 12-exhibit briefing and all 35 MECE skeptic rebuttals at [https://www.securesql.info/tech_posts/2026/12/09/asymmetric-compute-vs-immutable-silicon/](https://www.securesql.info/tech_posts/2026/12/09/asymmetric-compute-vs-immutable-silicon/).*
