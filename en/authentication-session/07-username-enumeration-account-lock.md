# Lab 07 — Username enumeration via account lock

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

[Italiano](../../authentication-session/07-username-enumeration-account-lock.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **10–15 min** (logic) + setup fatigue |
| **Session note** | Burp/Ollama setup beforehand; initial `504` and half wordlist trimmed |
| **Tool** | Burp Suite + **Turbo Intruder** (Jython 2.7) |
| **Class** | Username Enumeration via Account Lock (CWE-204, CWE-307) |

---

## 📌 Summary

Account lockout triggered after a few failures only for existing users. Even while locked, the right password returned a distinct `200 OK`. Sequential **Turbo Intruder** runs (`table.add(req)`) isolated the valid user and revealed `666666`.

## 🔍 Mechanism & Attack

- **Observation:** all `Status 200`, but `Words`, `Length`, and `Anomaly` split into 3 clear groups (`TTFB` unreliable).
- **Setup:** `concurrentConnections=1`, `requestsPerConnection=100`, `pipeline=False`, `table.add(req)`. First 5 attempts per username, then `%s` on `password`.

```text
# Phase 1: username=%s (5 consecutive attempts per user)
# Phase 2: password=%s on valid user (Status 200)
0-2   123456, password, 12345678 -> 3389 B | 1862 words (error, Anomaly 12,314)
3-14  qwerty ... monkey          -> 3441 B | 1875 words (locked, Anomaly 543)
18    666666                     -> 3310 B | 1825 words (valid, Anomaly 52,650)
```

- **Note:** check `Retries: 0`, full wordlist, and `Words`/`Length` deltas.

## 🔧 Root Cause & Fix

- **Cause:** lockout only on existing accounts and password checks still active during lockout.
- **Fix:** identical responses and lockout for real and fake users, rate limit per `(account, IP)`, stop credential checks while locked, MFA.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> On multi-tenant logins, asymmetric lockout responses let attackers enumerate corporate emails and spot weak passwords without `302` redirects. Keep heavy tool setup separate from lab sessions.
