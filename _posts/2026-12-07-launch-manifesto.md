---
layout: post
title: "The Three Great Lies of Local AI on macOS"
image: /images/2026/launch-manifesto.jpg   # full-bleed hero, 16:7
image_alt: "Heimdall-Enclave Day 01 architecture visual (The Three Great Lies of Local AI on macOS): the half-buried space-black Apple Silicon MacBook and the five etc"
takeaways:
  - "Daemon memory ceiling <= 12.7 MiB RSS (MallocLargeCache=0) vs 1.8 GiB Electron wrappers"
  - "Quarantined Worker locked in Darwin POSIX UID 502 with 0 filesystem or socket handles"
  - "Embedded Cedar policy evaluation at p99 <= 45us across 94 Lean 4 modules (1,036 theorems, 0 sorry)"
date: 2026-12-07
series: heimdall-enclave-strive
series_name: "Heimdall-Enclave: Silicon-Native Zero Trust on macOS"
episode: 1
categories: ["Security Architecture", "macOS & Apple Silicon", "Systems Engineering"]
tags: ["rust", "macos", "security", "applesilicon", "Systems Security", "Apple Silicon", "Cedar Policy", "Lean 4"]
author: w8mej
excerpt: "Heimdall-Enclave replaces 1.8 GiB unsandboxed local coding wrappers on macOS with Darwin POSIX UID 502 isolation, WASI 0.2 capabilities, Lean 4 verified Cedar policies (p99 <= 45us), and Apple SEP Touch ID ceremonies inside <= 12.7 MiB RSS."
---

Enterprise engineering teams keep repeating the same local-AI deployment mistake on developer laptops.

Every engineering leader nods sagely about "on-device AI," "local privacy," and "developer productivity." Organizations purchase pallets of $4,000 M-series Apple Silicon MacBooks—with 128 gigabytes of unified memory, hundreds of gigabytes per second of memory bandwidth, and 16-core Neural Engines—and promptly turn them into high-spec dumb terminals for cloud API endpoints.

When teams do venture into running models locally, the result is an architectural disaster:
1. Monolithic Python processes running with the engineer's full user permissions.
2. Electron shells consuming 1.8 GiB of resident memory before a single token is evaluated.
3. Un-sandboxed child processes executing shell commands via local `stdio`.
4. "Security" enforced by prompt engineering: asking an untrusted probability distribution to pinky-swear it won't read `~/.ssh/id_ed25519`.

Today, we are releasing **Heimdall-Enclave** (`v1.0-alpha`).

```text
+-----------------------------------------------------------------------+
|                         DARWIN HOST KERNEL                            |
|                                                                       |
|  +-------------------------+             +-------------------------+  |
|  |  Quarantined Worker     |             |  Executive Coordinator  |  |
|  |  (Untrusted Synthesizer)|             |  (Trusted Orchestrator) |  |
|  |  POSIX UID: 502 (Sandboxed)           |  POSIX UID: 501 (Host)  |  |
|  +------------+------------+             +------------+------------+  |
|               |                                       |               |
|               +----------> [ Mach IPC Pipe ] <--------+               |
|                                   |                                   |
|                      +------------v------------+                      |
|                      |  Cedar Policy Engine    |                      |
|                      |  (Lean 4: 94 Modules)   |                      |
|                      |  Eval: p99 <= 45us      |                      |
|                      +------------+------------+                      |
|                                   |                                   |
+-----------------------------------|-----------------------------------+
                                    |
                 +------------------v------------------+
                 |     Apple Secure Enclave (SEP)      |
                 |     Biometric Touch ID Ceremony     |
                 |     RFC 9449 DPoP Hardware Proof    |
                 +-------------------------------------+
```

## Lie 1: "Prompt Injection Can Be Mitigated at the Prompt Level"
If untrusted input (a git commit diff, an issue summary, a web page) shares a context window with tools capable of filesystem mutation or network egress, your system is already breached. No amount of RLHF, Constitutional AI, or system-prompt scolding alters the underlying reality: LLMs cannot deterministically distinguish instructions from data.

Heimdall-Enclave enforces hard privilege boundaries at the OS level:
- The **Quarantined Synthesizer** runs as an isolated POSIX UID (`502`) inside an immutable Darwin sandbox. It can ingest untrusted tokens, summarize code, and propose diffs. It has zero network access and zero filesystem handles.
- The **Executive Coordinator** inspects proposed actions against an embedded Cedar policy engine.
- Every capability is governed by unforgeable WASI 0.2 handles.

## Lie 2: "Hardware Custody Requires Datacenter HSMs"
Enterprise compliance teams often claim that zero-trust key custody can only happen inside datacenter HSMs or cloud key vaults.

Apple Silicon already contains a dedicated hardware cryptographic coprocessor: the Apple Secure Enclave Processor (SEP). Heimdall-Enclave anchors all authorization tokens in hardware-bound RFC 9449 DPoP keys. When a privileged action is requested, the system invokes `CoreAuthUI` for a hardware Touch ID ceremony. The plaintext model output is decrypted directly on the secure display layer: it never touches an unencrypted log file or standard output.

## Lie 3: "Local AI Requires a 2GB Runtime Tax"
The prevailing dogma says running AI requires Docker Desktop, virtual machines, or heavyweight Python environments.

Heimdall-Enclave is written in native Rust and MLX C++. The entire background daemon operates with a hard RSS memory ceiling of $\le 12.7\text{ MiB}$ (`MallocLargeCache=0`). It offloads security canaries to the Apple Neural Engine at 0 GPU load, achieving $P_{99} < 15\text{ms}$ inference dispatch overhead.

## Operational Trade-Offs & Where Not To Deploy This
- Hardware Scope: Heimdall-Enclave targets Apple Silicon (`arm64` M1–M5+) with SEP and Unified Memory; x86_64 Linux developer workstations require a separate TPM2/Landlock backend.
- Interactive Latency: Destructive actions intentionally block on human physical Touch ID presence (~450ms biometric roundtrip), so unattended CI pipelines must use pre-scoped non-interactive Biscuit attenuation tokens.

## Reproduce the Benchmarks & Verify Proofs Locally
We mechanized our safety invariants in Lean 4 across 94 formal modules and 1,036 theorems with zero axioms or `sorry`. Inspect the proofs and run the enclave daemon locally:

```bash
git clone https://github.com/w8mej/heimdall-enclave.git
cd heimdall-enclave && ./scripts/l1-alpha-smoke.sh
```
