# Lab 02 — 2FA simple bypass

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../authentication-session/02-2fa-simple-bypass.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | Skipped `/login2` by requesting `/my-account` directly |
| **Tool** | Burp Suite (Proxy / Repeater) / Browser |
| **Class** | 2FA Simple Bypass (CWE-287, CWE-288) |

## 📌 Summary

The server issued a valid authenticated session right after step 1
(`POST /login`) without verifying completion of `/login2`. Requesting
`GET /my-account?id=carlos` directly bypassed 2FA completely.

## 🔍 Mechanism & Attack

- **Observation:** after submitting credentials, the redirect to `/login2`
  only guided the UI flow rather than gating protected endpoints.
- **Setup:** completed step 1 (`POST /login`), then requested
  `GET /my-account?id=carlos` directly without going through `/login2`.

~~~text
# 1. Complete step 1 (POST /login) -> session already authenticated
# 2. Skip /login2 and request directly:
GET /my-account?id=carlos  -> access granted without 2FA
~~~

- **Note:** on multi-step login flows, always probe protected routes
  immediately after step 1 before trusting MFA enforcement.

## 🔧 Root Cause & Fix

- **Cause:** session was marked fully authenticated before completing
  2FA, and protected endpoints did not verify an MFA-completed state.
- **Fix:** issue full session privileges (or set `mfa_verified=true`)
  only after 2FA passes, and enforce that check on every protected route.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In SaaS apps with MFA or step-up auth for sensitive actions, a single
> API endpoint or legacy route missing the `mfa_verified` check turns
> into a complete second-factor bypass.
