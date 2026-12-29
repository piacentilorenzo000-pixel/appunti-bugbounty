# Lab 08 — 2FA broken logic

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../../assets/badges/Category-authentication-session.svg)
![Difficulty: Practitioner](../../assets/badges/Difficulty-Practitioner.svg)

[Italiano](../../authentication-session/08-2fa-broken-logic.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **11 min** |
| **Session note** | Spotted `verify=wiener` cookie right away; solved solo |
| **Tool** | Burp Suite (Repeater) + **Turbo Intruder** (Jython 2.7) |
| **Class** | Broken 2FA Logic / Auth Bypass (CWE-287, CWE-307) |

## Summary

In the second step of the 2FA the server looked at the `verify` cookie to
know who I was. I changed `verify=wiener` to `verify=carlos`, got a code
generated for him and found it with **Turbo Intruder**, because there was no
limit on attempts.

## Mechanism & Attack

- **Observation:** after Step 1 with `wiener:peter`, Step 2 read `Cookie: verify=wiener` and
  didn't check the session.
- **Setup:** `GET /login2` with `verify=carlos` to generate the code, then brute-force
  from `0000` to `9999` on `POST /login2` with **Turbo Intruder**.

~~~text
# 1. Login Step 1 with wiener:peter
# 2. GET /login2 with Cookie: verify=carlos -> generates carlos 2FA code
# 3. POST /login2 (Cookie: verify=carlos) body mfa-code=%s (0000-9999)
#    -> no attempt limit -> access to carlos account
~~~

- **Note:** a 4-digit code with no limit on attempts is quick to find. If I can also
  pick the user from the cookie, the account is taken.

## Root Cause & Fix

- **Cause:** the server trusted the `verify` cookie, which I could change, and didn't
  limit attempts on the 4-digit code.
- **Fix:** save on the server who did Step 1, block the code after a few errors and
  use a longer one.

## B2B SaaS Takeaway

> [!IMPORTANT]
> When a flow has several steps (2FA, password reset, email or phone
> verification) I look at how the user is passed to the second one. If it's
> in a cookie or a parameter, I try changing it.
