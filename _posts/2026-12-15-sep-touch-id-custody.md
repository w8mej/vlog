---
layout: post
title: "Zero Plaintext on Disk: Decrypting LLM Output on the Secure Display"
image: /images/2026/sep-touch-id-custody.jpg   # full-bleed hero, 16:7
image_alt: "Heimdall-Enclave Day 09 architecture visual (Zero Plaintext on Disk: Decrypting LLM Output on the Secure Display): the sapphire Touch ID biometric ring and"
takeaways:
  - "Non-exportable NIST P-256 keys provisioned in sepOS (kSecAttrTokenIDSecureEnclave, biometryCurrentSet)"
  - "RFC 9449 DPoP signatures bind SHA256(canonical_ast || monotonic_ctr) to block TOCTOU payload swaps"
  - "Sensitive patches sealed under ephemeral X9.63 SHA-256 AES-GCM in mlock() RAM (0 bytes on disk)"
date: 2026-12-15
series: heimdall-enclave-strive
series_name: "Heimdall-Enclave: Silicon-Native Zero Trust on macOS"
episode: 9
categories: ["Cryptography", "macOS & Apple Silicon", "Security Architecture"]
tags: ["cryptography", "applesilicon", "security", "macos", "Apple Silicon", "Systems Security", "Secure Enclave", "Cedar Policy"]
author: w8mej
excerpt: "Software [y/N] confirmation dialogs are trivially spoofed in 2ms via PTY or Accessibility injection; Heimdall binds destructive capabilities and ECIES AES-GCM output unsealing to physical Touch ID verification inside the isolated Apple Secure Enclave (sepOS)."
---

When an autonomous agent proposes a production Terraform plan, rotates an API secret, or pushes commits to `main`, clicking "Allow" in an Electron window proves only that a mouse event occurred in user space—not that a human operator inspected and authorized that exact payload.

```text
+----------------------- APPLICATION PROCESSOR (XNU) -----------------------+
| [UID 502 Proposal] -> [Canonical AST SHA-256] -> [LAContext + CoreAuthUI] |
+------------------------------------|--------------------------------------+
                                     | Hardware Mailbox Bus (UID-isolated)
+------------------------------------v--------------------------------------+
|                   APPLE SECURE ENCLAVE PROCESSOR (sepOS)                  |
|  1. Verify physical Touch ID sensor match                                 |
|  2. Sign SHA256(AST || nonce) / Unseal ECIES AES-GCM session key          |
|  (Private P-256 scalar NEVER leaves hardware enclave silicon)             |
+---------------------------------------------------------------------------+
```

## Why Software Approval Prompts Fail
1. PTY & Accessibility Injection: Any co-resident user process can inject keystrokes or synthetic UI clicks.
2. TOCTOU Payload Swapping: Without binding a signature to the canonical action digest, a compromised wrapper can display a benign `git status` while executing `git push --force`.
3. Plaintext Log Leakage: Standard agents stream secret-bearing outputs straight into `.zsh_history`, `/tmp`, or Electron IndexedDB.

## Ephemeral ECIES Sealing + `biometryCurrentSet`
Heimdall provisions non-exportable NIST P-256 keys inside SEP (`kSecAttrTokenIDSecureEnclave`, `kSecAccessControlBiometryCurrentSet`):
- Zero Disk Persistence: Sensitive patches and credentials stay sealed under ephemeral ECIES (`X9.63 SHA-256 AES-GCM`) buffers in `mlock()`'d RAM.
- Action-Bound RFC 9449 DPoP: The SEP signature covers the exact WASI capability tuple (`action`, `path_hash`, `timestamp`), preventing replay even within the same millisecond.

## Limitations & Ergonomic Design
- Clamshell Workstations: Closed-lid MacBooks require an external Magic Keyboard with Touch ID; headless Mac mini / Mac Studio build servers use YubiKey PIV hardware touch policies instead.
- Alert Fatigue Prevention: Read-only and workspace-scoped test runs execute silently via Cedar rules (`<=45us`), reserving Touch ID strictly for irreversible or egress operations.

## Inspect the SEP Key Enclave Crate
```bash
git clone https://github.com/w8mej/heimdall-enclave.git
cd heimdall-enclave && cargo test -p heimdall-sep --release
```
