# Lab 03 — Inconsistent security controls

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Business Logic](../../assets/badges/Category-business-logic.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../business-logic/03-inconsistent-security-controls.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | **1 min 20 s** (80 s) |
| **Session note** | Missing email re-verification on profile update vs registration |
| **Tool** | Browser (no HTTP tampering needed) |
| **Class** | Inconsistent Security Controls / Privilege Escalation (CWE-840, CWE-863) |

## Summary

To get into the admin panel you only needed an email with the company's
domain, which the site showed. At registration the email had to be
confirmed, but not when changing it from the account. I put in the admin
domain and the panel unlocked.

## Mechanism & Attack

- **Observation:** the site said which email domain you needed for the admin panel, and when
  you changed your email from the profile it didn't ask you to confirm it.
- **Setup:** normal registration with my email, login, account page and changed only
  the last part of the address to the admin domain.

~~~text
# 1. Register account with personal email (verification completed)
# 2. Log in -> My account
# 3. Update email (no re-verification enforced):
#      user@<personal-domain>  -->  user@<admin-domain>
# 4. Immediate access to the unlocked admin panel
~~~

- **Note:** solved in **80 s** by looking at two things, `t0 -> t1` and *trust
  boundary*: two endpoints write the same `email`, but only one checks it.

## Root Cause & Fix

- **Cause:** the email was verified at registration but not when you changed it, and
  the admin permissions depended on that email.
- **Fix:** give permissions with roles on the server (RBAC), not with the email
  domain. If the email changes it has to be confirmed again, and until then
  the permissions should be removed.

## B2B SaaS Takeaway

> [!IMPORTANT]
> If a SaaS app automatically lets in anyone with the company email
> (`@company.com`), I try every place where it can be changed: profile, SSO,
> invites, APIs like `PATCH /users/me`. One without confirmation is enough.
