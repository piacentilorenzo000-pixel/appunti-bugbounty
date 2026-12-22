# Lab 09 — 2FA broken logic

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-0969da?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

> 🇮🇹 **[Versione Italiana](../../authentication-session/09-2fa-broken-logic.md)** · 📖 **[Cheatsheet](../cheatsheets/authentication-session.md)** · 🏠 **[Index](../../README.en.md)**

| Field | Detail |
| :--- | :--- |
| **Status** | Completed |
| **Level** | Practitioner |
| **Actual time** | **11 min** |
| **Session notes** | Spotted `verify=wiener` immediately and solved independently |
| **Tool** | Burp Suite Repeater + **Turbo Intruder** (Jython 2.7) |
| **Class** | Broken 2FA Logic / Auth Bypass (CWE-287, CWE-307) |

---

## Summary

The backend blindly trusted the client-supplied `verify` cookie to determine which account was completing 2FA. Swapping `verify=wiener` to `verify=carlos` triggered a fresh 2FA code for the victim, which was then brute-forced with **Turbo Intruder** since there was no attempt limit.

## Mechanism & Attack

- **Observation:** after Step 1 with `wiener:peter`, Step 2 relied on `verify=wiener` to identify the account without validating the server-side session.
- **Setup:** swap the cookie to `verify=carlos` on `GET /login2` to generate the code, then brute-force all 4 digits (`0000`–`9999`) on `POST /login2` using **Turbo Intruder**.

```text
# 1. Step 1 login with wiener:peter
# 2. GET /login2 with Cookie: verify=carlos -> generates 2FA code for carlos
# 3. POST /login2 with Cookie: verify=carlos&mfa-code=%s (0000-9999)
#    -> no attempt limit -> access to carlos account
```

## Root Cause & Fix

- **Cause:** blind trust in a client-controlled identifier (`verify`) at Step 2 and no brute-force protection on the 4-digit code.
- **Fix:** bind the pending 2FA user strictly to server-side state created at Step 1 (never a client cookie), enforce rate limiting / code invalidation after a few failures, and use stronger codes.

## B2B SaaS Relevance

In multi-step flows (2FA, password reset, email/phone verification), passing the user identity in Step 2 via cookies or client parameters lets attackers skip the password check and target the verification token directly.
