# Lab 06 — Broken brute-force protection, IP block

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../../assets/badges/Category-authentication-session.svg)
![Difficulty: Practitioner](../../assets/badges/Difficulty-Practitioner.svg)

[Italiano](../../authentication-session/06-broken-brute-force-ip-block.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **10 min** (2 min logic + 8 min slow Intruder) |
| **Session note** | Parallel local AI setup (Ollama `tutor` + `bizlogic`) |
| **Tool** | Burp Suite (Intruder — Pitchfork) |
| **Class** | Broken Brute-Force Protection / Counter Reset (CWE-307) |

## Summary

The IP block was reset every time I did a valid login. Once I got that (**2
min**), I used **Pitchfork** in Intruder (**8 min**, Community Edition is
slow) and found `carlos`'s password.

## Mechanism & Attack

- **Observation:** alternating the right login (`wiener:peter`) with the wrong ones, the
  block never started, because the valid login resets the counter tied to
  the IP.
- **Setup:** `Pitchfork` in sequence, with `wiener:peter` every two `carlos:<password>`
  attempts from the wordlist.

~~~text
# Sequential pattern (Pitchfork: set 1 = username, set 2 = password)
1. wiener : peter        # counter reset
2. carlos : <pwd_1>
3. carlos : <pwd_2>
4. wiener : peter        # counter reset
5. carlos : <pwd_3>
6. carlos : <pwd_4>
~~~

- **Note:** 10 minutes of actual lab (2 min of analysis + 8 min waiting for Intruder).
  The whole session took longer because I was setting up local AI at the
  same time.

## Root Cause & Fix

- **Cause:** logging in with my account (`wiener`) also reset the count of attempts
  made on other users.
- **Fix:** count errors per `(account, IP)` pair, don't reset them when another
  account logs in, and add MFA.

## B2B SaaS Takeaway

> [!IMPORTANT]
> On real targets I look for limits shared by IP or tenant: if a valid
> request from my account resets them, I can keep trying on another user.
