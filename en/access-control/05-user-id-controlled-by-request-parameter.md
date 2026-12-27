# Lab 05 — User ID controlled by request parameter

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../access-control/05-user-id-controlled-by-request-parameter.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | ~7 min 40 s |
| **Session note** | Spotted immediately from plaintext username in `id` |
| **Tool** | Burp Suite (Proxy / Repeater) |
| **Class** | IDOR / Broken Access Control (CWE-284, CWE-639) |

## 📌 Summary

The account page selected the user via the `id` request parameter with
no session-ownership check. Changing it from `wiener` to `carlos`
exposed the victim's API key and solved the lab.

## 🔍 Mechanism & Attack

- **Observation:** logged in as `wiener:peter`, the account request
  passed the plaintext username inside the `id` parameter.
- **Setup:** swapped `id=wiener` for `id=carlos` on the account
  endpoint and extracted the returned API key.

~~~text
# Baseline authenticated as wiener:peter
id=wiener  -> wiener profile and API key
# Tampered object reference
id=carlos  -> carlos profile and API key exposed
~~~

- **Note:** always verify whether the backend binds the requested
  identifier to the identity stored in the active session.

## 🔧 Root Cause & Fix

- **Cause:** direct object reference (`id`) served without validating
  ownership against the authenticated session.
- **Fix:** resolve the current user from server-side session state, or
  enforce explicit ownership/authorization checks on every `id`.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In multi-tenant SaaS apps, readable params like `user_id`, `email`, or
> `accountId` on profile/billing endpoints should always be swapped
> between two test accounts to catch BOLA/IDOR flaws.
