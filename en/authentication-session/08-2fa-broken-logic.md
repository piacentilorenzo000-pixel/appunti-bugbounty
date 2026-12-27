# Lab 08 — 2FA broken logic

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

[Italiano](../../authentication-session/08-2fa-broken-logic.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **11 min** |
| **Session note** | Spotted `verify=wiener` cookie right away; solved solo |
| **Tool** | Burp Suite (Repeater) + **Turbo Intruder** (Jython 2.7) |
| **Class** | Broken 2FA Logic / Auth Bypass (CWE-287, CWE-307) |

## 📌 Summary

The backend trusted the client-side `verify` cookie to pick which user
was completing 2FA. Swapping `verify=wiener` for `verify=carlos`
triggered a fresh victim code, which **Turbo Intruder** brute-forced
with no attempt throttling.

## 🔍 Mechanism & Attack

- **Observation:** after Step 1 as `wiener:peter`, Step 2 relied on
  `Cookie: verify=wiener` without binding it to the session.
- **Setup:** requested `GET /login2` with `verify=carlos` to generate
  the code, then brute-forced `0000`–`9999` on `POST /login2` using
  **Turbo Intruder**.

~~~text
# 1. Login Step 1 with wiener:peter
# 2. GET /login2 with Cookie: verify=carlos -> generates carlos 2FA code
# 3. POST /login2 (Cookie: verify=carlos) body mfa-code=%s (0000-9999)
#    -> no attempt limit -> access to carlos account
~~~

- **Note:** client-controlled identity plus missing rate limiting turns
  a 4-digit MFA code into direct account takeover.

## 🔧 Root Cause & Fix

- **Cause:** trusting the client-modifiable `verify` cookie in Step 2
  with zero brute-force protection on the 4-digit code.
- **Fix:** bind pending MFA verification to server-side state created
  in Step 1, expire/lock codes after few failures, and raise entropy.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In multi-step flows (2FA, password reset, email/phone verification),
> passing user identity to Step 2 via cookies or client parameters lets
> attackers skip the password and attack the token directly.
