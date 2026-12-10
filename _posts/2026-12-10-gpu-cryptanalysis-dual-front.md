---
layout: post
title: "Why RFC 10024 Hybrid KEX Leaves Active 256-Bit Authentication Exposed"
image: /images/2026/gpu-cryptanalysis-dual-front.jpg   # full-bleed hero, 16:7
image_alt: "Asymmetric Compute vs. Immutable Silicon Episode 1: Why RFC 10024 Hybrid KEX Leaves Active 256-Bit Authentication Exposed"
takeaways:
  - "Aug 2026 Claude run: ~60 subagents, 2,400 shell commands, ~31M tokens ($500-$2,000) lifted zeta simple-zero bound from 41.67% to 67.25%"
  - "Oct 6 openai/math: 722 manuscripts, 162 Lean 4-verified theorems; Nov 20 Alpoge: ~17M-line Lean 4 RH/GRH archive"
  - "Dec 2 NSA PP-26-4956 + 9-firm pact; Dec 5 Anthropic & OpenAI pulled internal PQC cutovers forward to H1 2027"
date: 2026-12-10
series: asymmetric-compute-pivot
series_name: "Asymmetric Compute vs. Immutable Silicon"
episode: 1
categories: ["Cryptography", "Security Architecture", "Post-Quantum"]
tags: ["pqc", "rfc-10024", "cnsa-2-0", "lean4", "secp256k1", "Lean 4"]
author: w8mej
excerpt: "Q3-Q4 2026 Lean 4 verifier loops compressed 256-bit ECC risk from 2035 quantum timelines to an 18-to-36-month GPU-capital curve. RFC 10024 hybrid KEX stops passive HNDL, but leaves ECDSA P-256 and Ed25519 CertificateVerify open to live TLS"
---

*Episode 1 of 4 in the [Asymmetric Compute vs. Immutable Silicon](https://www.securesql.info/tech_posts/2026/12/09/asymmetric-compute-vs-immutable-silicon/) series.*

For ten years, boards and blockchain teams anchored cryptographic migration plans to 2030 and 2035. Everyone assumed 256-bit curves would hold until fault-tolerant quantum computers existed.

Four months of deterministic formal-proof runs broke that assumption.

In August 2026, an unreleased Claude build ran roughly 60 subagents across 2,400 shell commands and 31M output tokens ($500 to $2,000 in inference compute). Nudged past 650 failed attempts with plain-English persistence ("keep going"), it lifted the unconditional Riemann zeta simple-zero bound from 41.67% to 67.25% inside Lean 4. On October 6, OpenAI's `openai/math` shipped 722 manuscripts with 162 Lean 4-verified theorems. On November 20, Levent Alpoge compiled a ~17M-line Lean 4 proof archive claiming RH and GRH.

Two weeks later, on December 2, NSA issued `PP-26-4956`, nine hyperscale and AI firms co-signed a global PQC mandate, and Anthropic and OpenAI confirmed red-teaming had uncovered preexisting weaknesses in classical internet cryptography. Both labs moved their own internal PQC cutovers to H1 2027.

Within 48 hours, crypto derivatives absorbed $2.0B to $2.56B in 24-hour liquidations. Bitcoin dropped 59.3% from its $124,752.50 record close because Layer-1 consensus hardcodes `secp256k1`, `Ed25519`, `BLS12-381`, and `BN254`.

## The Blind Spot Inside Hybrid Key Exchange

Most engineering teams assume turning on TLS 1.3 + `RFC 10024` (`X25519MLKEM768`) buys them five years. It buys confidentiality, not identity.

`RFC 10024`'s HKDF combiner protects passive session traffic against Harvest Now, Decrypt Later (HNDL) even if `X25519` fails. It does nothing for `CertificateVerify`. If your TLS leaf certificates, `ES256` OIDC tokens, east-west `ALTS`/mTLS meshes, or SSH host keys remain on 256-bit ECC, an attacker who recovers that signing key executes a live TLS 1.3 Man-in-the-Middle and supplies their own `ML-KEM-768` share.

```text
+-----------------------------------------------------------------------+
|  DUAL-FRONT CRYPTOGRAPHIC BIFURCATION (POST-NSA PP-26-4956)           |
|                                                                       |
|  Front 1: Passive Confidentiality      Front 2: Active Auth & Signing |
|  [X25519 / ECDHE P-256 HNDL]           [ECDSA P-256 / Ed25519 / JWT]  |
|           |                                      |                    |
|           v                                      v                    |
|  SOLVED BY RFC 10024 (X25519MLKEM768)  ZERO PROTECTION FROM HYBRID KEX|
|  HKDF combiner holds via ML-KEM-768    Attacker runs live TLS 1.3 MITM|
+-----------------------------------------------------------------------+
```

## The 90-Day Move

Freeze non-crypto-agile hardware CapEx before the January 1, 2027 `CNSA 2.0` acquisition gate. Deploy `RFC 10024` hybrid KEX, rotate active authentication onto `P-384` or `RSA-3072` interim bridges toward `ML-DSA`, and wrap static-DH VPNs with `Noise_IKpsk2` or `RFC 8784` PPK.

*Read the full 12-exhibit briefing and 35-objection MECE compendium at [https://www.securesql.info/tech_posts/2026/12/09/asymmetric-compute-vs-immutable-silicon/](https://www.securesql.info/tech_posts/2026/12/09/asymmetric-compute-vs-immutable-silicon/).*
