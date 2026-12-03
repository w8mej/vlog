---
layout: post
title: "Why System Prompts Are Not Security Boundaries"
image: /images/2026/prompt-injection-darwin-uids.jpg   # full-bleed hero, 16:7
image_alt: "Heimdall-Enclave Day 02 architecture visual (Why System Prompts Are Not Security Boundaries): the oxidized steel containment vault half-sunken in volcanic"
takeaways:
  - "Quarantined Worker drops to Darwin POSIX UID 502 (no-network, no-file-read*, no-process-exec)"
  - "Typed Cap'n-style Mach port IPC replaces raw /bin/zsh string execution (+38us serialization)"
  - "Combined Mach IPC + Lean 4 Cedar policy evaluation completes in 83us p99 vs 180ms LLM classifiers"
date: 2026-12-08
series: heimdall-enclave-strive
series_name: "Heimdall-Enclave: Silicon-Native Zero Trust on macOS"
episode: 2
categories: ["Security Architecture", "Systems Engineering", "macOS & Apple Silicon"]
tags: ["security", "rust", "darwin", "appsec", "Systems Security", "Cedar Policy", "Prompt Injection"]
author: w8mej
excerpt: "System prompts and regex classifiers cannot enforce access control inside a flat token stream; isolating untrusted synthesis inside Darwin POSIX UID 502 with sandbox_init deny-all and typed Mach IPC eliminates ambient authority at 83us end-to-end p99."
---

Every week, another developer tool ships a patch for an indirect prompt injection CVE by appending uppercase warnings to its system prompt or bolting a regex filter in front of `child_process.spawn`.

From a systems security standpoint, both mitigations are equivalent to placing a comment in C source code asking `strcpy` not to overflow the stack.

```text
BROKEN: Single-Context / Ambient Authority (UID 501)
+---------------------------------------------------------------+
| [Poisoned README.md] + [System Prompt] -> [LLM] -> /bin/zsh   |
|  Has full ambient access to ~/.ssh, ~/.aws, Keychain, LAN     |
+---------------------------------------------------------------+

HEIMDALL: Dual-Model Kernel Separation (UID 502 <-> UID 501)
+-----------------------------+     Mach IPC    +---------------+
| Quarantined Worker (UID 502)| --------------> | Coordinator   |
| 0 FS handles | 0 Net sockets|  Typed Proposal | Cedar <= 45us |
+-----------------------------+                 +-------+-------+
                                                        |
                                                [SEP Touch ID]
```

## The Confused Deputy Inside Your Terminal
An LLM token stream is a single flat sequence of embeddings. Once untrusted bytes from a `git diff`, stack trace, or fetched documentation page enter that context window, every downstream tool invocation becomes a textbook **Confused Deputy**.

Regex filters and secondary "judge" LLMs fail for two structural reasons:
1. Completeness Failure: Attackers encode instructions across line breaks, hex literals, commit metadata, or base64 test fixtures that the coding model decodes in-context after the input filter runs.
2. Latency & Utility Tax: Secondary LLM classifiers add `150ms–400ms` per turn while falsely flagging legitimate security patches or SQL migration scripts.

## Kernel-Enforced Dual-Model Privilege Separation
Heimdall-Enclave removes ambient authority from the model ingesting untrusted data:
- Isolated Darwin UID (`502`): The Quarantined Synthesizer drops privileges immediately at spawn and enters an immutable Darwin sandbox (`no-network`, `no-file-read*`, `no-process-exec`). Even arbitrary native code execution inside the worker yields zero host credentials.
- Typed Mach Port IPC: Communication back to the Executive Coordinator (`UID 501`) accepts strictly bounded Cap'n-style typed capability requests—never free-form bash pipelines.
- Deterministic Cedar Evaluation: Every proposed action is checked against machine-verified Cedar invariants (`p99 <= 45us`) before issuing a scoped WASI 0.2 handle or triggering a Touch ID SEP sheet.

## Limitations & Trade-Offs
- Explicit Capability Wiring: Tools can no longer rely on ambient `$PATH` or `~/.config` files; workflows require explicit directory/host capability grants.
- IPC Serialization Cost: Crossing the Mach IPC + Cedar boundary adds `~83us` `p99` overhead per tool call (negligible next to token generation, but measurable in tight >10k/sec micro-loops).

## Verify Locally
```bash
git clone https://github.com/w8mej/heimdall-enclave.git
cd heimdall-enclave && cargo test -p heimdall-ipc --release
```
