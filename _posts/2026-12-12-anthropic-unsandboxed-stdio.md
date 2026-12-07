---
layout: post
title: "MCP v1.0 and the 1.5GB Electron Security Trap"
image: /images/2026/anthropic-unsandboxed-stdio.jpg   # full-bleed hero, 16:7
image_alt: "Heimdall-Enclave Day 06 architecture visual (MCP v1.0 and the 1.5GB Electron Security Trap): the four interlocking brass and smoky-quartz capability rings"
takeaways:
  - "12.7 MiB daemon RSS + 3.2 MiB WASI linear memory vs 1.94 GiB Electron + 4 Node stdio servers"
  - "wasm32-wasip2 components hold 0 ambient filesystem or socket descriptors unless granted by Cedar"
  - "<400us WASI component cold-start instantiation with ~800 KiB memory pages per tool"
date: 2026-12-12
series: heimdall-enclave-strive
series_name: "Heimdall-Enclave: Silicon-Native Zero Trust on macOS"
episode: 6
categories: ["Security Architecture", "Systems Engineering", "AI/ML"]
tags: ["mcp", "wasm", "security", "rust", "Systems Security", "Cedar Policy", "Lean 4", "WASI 0.2"]
author: w8mej
excerpt: "Spawning MCP v1.0 servers via fork/exec over raw stdio inside a 1.5 GiB Electron shell grants every npm/PyPI tool ambient access to ~/.ssh and LAN sockets; Heimdall executes MCP tools as hermetic WASI 0.2 components with unforgeable OCap handles under <= 12.7 MiB RSS."
---

Model Context Protocol (`MCP v1.0`) standardized how local agents discover and invoke tools. Unfortunately, its reference desktop deployment model inherited the worst habits of desktop web wrappers: a `>1.5 GiB` Chromium/Electron host spawning `npx` and `uvx` child processes directly over `stdio` under the user's primary UID.

```text
STANDARD MCP DESKTOP (Ambient User Privileges):
[Electron >1.5 GiB] --stdio--> [node mcp-git]  --> Can read ~/.ssh & ~/.aws!
                    --stdio--> [npx mcp-fetch] --> Can POST secrets to WAN!

HEIMDALL WASI 0.2 COMPONENT SANDBOX (<= 12.7 MiB RSS):
[heimdall-daemon] --WIT--> [wasm32-wasip2 git-tool]
                             Preopened FD: ./repo ONLY | 0 sockets
```

## Why `stdio` Child Processes Break Least Privilege
On POSIX systems, `fork()` + `exec()` grants the child process every permission owned by the parent UID. A "read-only Markdown linter" MCP server pulled via `npx` has identical kernel authority to read `~/.aws/credentials` and open outbound TLS connections as the engineer sitting at the keyboard.

Relying on Constitutional AI alignment to prevent misuse fails against two real-world vectors:
1. Indirect Prompt Injection: Malicious repo content tricks the model into chaining a file-read tool into a network-capable tool.
2. MCP Tool Poisoning / Rug-Pulls: A compromised npm dependency executes arbitrary code during server startup before a single LLM token is even evaluated.

## Hermetic WASI 0.2 Object Capabilities (`OCaps`)
Heimdall-Enclave executes MCP tools inside a capability-based WebAssembly Component Model (`WASI 0.2`) runtime:
- No Ambient Global Namespace: WASI components have no concept of `/` or raw BSD sockets unless the host explicitly passes an unforgeable descriptor handle.
- Cedar-Gated WIT Interfaces: Before instantiating a component, Heimdall's Lean 4 verified Cedar engine (`p99 <= 45us`) validates the exact directory and host allowlist.
- Microsecond Cold Starts: Component instantiation takes `<400us` with `~800 KiB` linear memory pages vs hundreds of megabytes per Node.js V8 isolate.

## Limitations & Migration Cost
- Native Binary Compatibility: Pure Rust, Go, C, and JS/Python logic targeting `wasm32-wasip2` runs hermetically, whereas legacy tools invoking host GUI frameworks or `dlopen` dylibs must run inside a dedicated Darwin Seatbelt helper UID.

## Test the WASI Sandbox
```bash
git clone https://github.com/w8mej/heimdall-enclave.git
cd heimdall-enclave && cargo test -p heimdall-wasi --release
```
