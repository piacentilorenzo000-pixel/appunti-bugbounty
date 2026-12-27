# Lab 06 — Broken brute-force protection, IP block

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

[Italiano](../../authentication-session/06-broken-brute-force-ip-block.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **10 min** (2 min logic + 8 min slow Intruder) |
| **Session note** | Parallel local AI setup (Ollama `tutor` + `bizlogic`) |
| **Tool** | Burp Suite (Intruder — Pitchfork) |
| **Class** | Broken Brute-Force Protection / Counter Reset (CWE-307) |

## 📌 Summary

The IP-based brute-force lockout reset whenever a valid login occurred.
Once the flaw was clear (**2 min**), a **Pitchfork** attack in Intruder
(**8 min** due to Community Edition throttling) recovered `carlos`'s
password.

## 🔍 Mechanism & Attack

- **Observation:** alternating valid credentials (`wiener:peter`) with
  failed guesses kept the lockout off because the successful login
  cleared the shared IP counter.
- **Setup:** sequential `Pitchfork` run sending `wiener:peter` every
  two `carlos:<password>` attempts from the wordlist.

~~~text
# Sequential pattern (Pitchfork: set 1 = username, set 2 = password)
1. wiener : peter        # counter reset
2. carlos : <pwd_1>
3. carlos : <pwd_2>
4. wiener : peter        # counter reset
5. carlos : <pwd_3>
6. carlos : <pwd_4>
~~~

- **Note:** 10 min net lab time; total session wall-clock time was
  extended by setting up local AI in parallel.

## 🔧 Root Cause & Fix

- **Cause:** a valid login on an arbitrary account (`wiener`) cleared a
  shared counter governing attempts against other users (`carlos`).
- **Fix:** track failures per `(account, IP)`, disallow cross-account
  resets, enforce independent rate limiting/backoff, and require MFA.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> On real targets, probe shared per-IP or per-tenant anti-abuse counters
> where a legitimate request on your own account resets or weakens limits
> for actions targeting another user or resource.
