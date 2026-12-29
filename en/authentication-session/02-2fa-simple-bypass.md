# Lab 02 — 2FA simple bypass

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../../assets/badges/Category-authentication-session.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../authentication-session/02-2fa-simple-bypass.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | Skipped `/login2` by requesting `/my-account` directly |
| **Tool** | Burp Suite (Proxy / Repeater) / Browser |
| **Class** | 2FA Simple Bypass (CWE-287, CWE-288) |

## Summary

After the first step (`POST /login`) I was already in. The server didn't
check that I had entered the code on `/login2`, so `GET
/my-account?id=carlos` skipped the 2FA.

## Mechanism & Attack

- **Observation:** after the first login the site sent me to `/login2`, but it was only a
  redirect: the other pages opened anyway.
- **Setup:** I did the first step (`POST /login`) and then opened
  `/my-account?id=carlos` directly, without going through `/login2`.

~~~text
# 1. Complete step 1 (POST /login) -> session already authenticated
# 2. Skip /login2 and request directly:
GET /my-account?id=carlos  -> access granted without 2FA
~~~

- **Note:** when a login has several steps, after the first one I try opening the
  protected pages before saying the 2FA works.

## Root Cause & Fix

- **Cause:** the session was already valid before the 2FA code, and the internal pages
  didn't check if it had been entered.
- **Fix:** only give the full session (or the `mfa_verified` flag) after the code,
  and check it on every protected page.

## B2B SaaS Takeaway

> [!IMPORTANT]
> One API or old page that doesn't check `mfa_verified` is enough to make
> the 2FA useless. That's why you have to try them one by one.
