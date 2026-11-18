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

- **[mpcheck](https://github.com/scintilla083/mpcheck)** — a gocheck-style
  Windows Defender signature locator for Linux. Drives the real `mpengine.dll`
  through [loadlibrary](https://github.com/taviso/loadlibrary) and bisects a
  flagged file down to the bytes that trigger a given signature. Rust.
- **[loadlibrary](https://github.com/taviso/loadlibrary)** — contributor
  ([PR #123](https://github.com/taviso/loadlibrary/pull/123), merged): fixed
  engine boot for current (2024+ signed) Defender engines so the latest
  definitions load on Linux again.
- **[Windfall-Scanner](https://github.com/scintilla083/Windfall-Scanner)** —
  unauthenticated RCE exploit chain for Windmill & Nextcloud Flow
  (CVE-2026-29059): path traversal → credential leak → PostgreSQL heap dump →
  Nextcloud AppAPI takeover.
- **[Telegram_API_Ru](https://github.com/scintilla083/Telegram_API_Ru)** —
  a full Russian-language reference for the Telegram API.
