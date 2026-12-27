# Lab 03 — Inconsistent security controls

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Business%20Logic-0d9488?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../business-logic/03-inconsistent-security-controls.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | **1 min 20 s** (80 s) |
| **Session note** | Missing email re-verification on profile update vs registration |
| **Tool** | Browser (no HTTP tampering needed) |
| **Class** | Inconsistent Security Controls / Privilege Escalation (CWE-840, CWE-863) |

## 📌 Summary

Admin panel access relied solely on the user's email domain suffix, a
shared requirement exposed by the site. While signup enforced email
verification, updating the email inside account settings skipped it:
swapping the domain suffix granted immediate access to the admin panel.

## 🔍 Mechanism & Attack

- **Observation:** the site disclosed the shared domain value gating
  the admin panel, and the account email update flow did not re-verify
  ownership of the new address.
- **Setup:** registered normally with a personal email, logged in,
  opened account settings, and replaced only the email domain suffix
  with the privileged value.

~~~text
# 1. Register account with personal email (verification completed)
# 2. Log in -> My account
# 3. Update email (no re-verification enforced):
#      user@<personal-domain>  -->  user@<admin-domain>
# 4. Immediate access to the unlocked admin panel
~~~

- **Note:** solved in **80 s** via the `t0 -> t1` and trust-boundary
  lenses: two endpoints mutating the same attribute (`email`) under
  inconsistent security checks.

## 🔧 Root Cause & Fix

- **Cause:** inconsistent verification between signup (verified email)
  and profile update (unverified email), paired with authorization
  derived from a user-modifiable email suffix instead of server-side
  roles.
- **Fix:** decouple authorization from email domains using server-side
  RBAC; enforce identical re-verification on every write path affecting
  trust-bearing attributes and hold privileges until confirmed.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In SaaS apps with domain-based auto-join or email-gated roles
> (`@company.com`), inspect every secondary write path (profile update,
> SSO fallback, invites, `PATCH /users/me`): a single unverified route
> opens tenant takeover or privilege escalation.
