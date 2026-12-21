# Lab 06 — Broken brute-force protection, IP block

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-0969da?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-f59e0b?style=flat-square)

| Field | Detail |
| --- | --- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Effective time** | **10 min** (2 min logic + 8 min slow Burp Intruder) |
| **Session note** | Extra time spent in parallel setting up local AI (Ollama `tutor` + `bizlogic`) |
| **Tool** | Burp Suite Intruder (**Pitchfork**) |
| **Class** | Broken Brute-Force Protection / Counter Reset Logic Flaw (CWE-307) |

---

## Summary
The IP-based brute-force lockout was cleared by interleaving valid logins with failed attempts. Once the flawed invariant was spotted (**2 min**), a Burp Intruder **Pitchfork** attack (**8 min** due to Community Edition throttling) recovered `carlos`'s password.

## Root Cause & Fix
* **Root cause:** a successful login on an arbitrary account (`wiener`) resets a lockout counter shared with attempts targeting other users (`carlos`).
* **Remediation:** track failed attempts per `(account, IP)` pair, avoid global cross-account resets, enforce independent rate limiting/backoff, and require MFA.

## B2B SaaS Takeaway
On real-world targets, look for shared IP- or tenant-level anti-abuse counters that get reset or relaxed by valid actions performed on an attacker-controlled account within the same network or organization.

> **Session note:** 10 minutes net on the lab (2 min reasoning + 8 min waiting on slow Intruder). Total session lasted longer only due to parallel local AI setup.
