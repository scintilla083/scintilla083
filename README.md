<h1 align="center">scintilla</h1>

<p align="center">
  Penetration testing · security tooling · reverse engineering · on-chain forensics
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-000000?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-000000?style=flat-square&logo=linux&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-000000?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Kali%20Linux-000000?style=flat-square&logo=kalilinux&logoColor=white" />
</p>

---

I build small, sharp tools — things that detect, trace, and automate. Mostly Rust
and Python, usually on Linux. I like problems where the answer is a concrete
artifact: the exact bytes that trip a signature, the exact hop a transfer took.

### Selected work

- **[masquerader](https://github.com/scintilla083/masquerader)** — a WalletConnect
  v2 wallet simulator for drainer research and dapp debugging. Connects to a site
  as any address, logs and decodes every request, and can answer with a fake
  signature to see what the site asks for next. Holds no keys. Built-in MCP server
  for AI agents. Rust.
- **[tron-vanity](https://github.com/scintilla083/tron-vanity)** — a TRON vanity
  address generator with a CUDA backend: 335M keys/s on a laptop RTX 2050. Every
  hit is re-derived from its private key before it is printed. Rust.
- **[mpcheck](https://github.com/scintilla083/mpcheck)** — a gocheck-style
  Windows Defender signature locator for Linux. Drives the real `mpengine.dll`
  through [loadlibrary](https://github.com/taviso/loadlibrary) and bisects a
  flagged file down to the bytes that trigger a given signature. Rust.
- **[loadlibrary](https://github.com/taviso/loadlibrary)** — contributor
  ([PR #123](https://github.com/taviso/loadlibrary/pull/123), merged): fixed
  engine boot for current (2024+ signed) Defender engines so the latest
  definitions load on Linux again.
