# Lab 03 — Password reset broken logic

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../../assets/badges/Category-authentication-session.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../authentication-session/03-password-reset-broken-logic.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | Token unbound to user; overwrote `username` in POST body |
| **Tool** | Burp Suite (Proxy / Repeater) |
| **Class** | Password Reset Broken Logic (CWE-640, CWE-287) |

## 📌 Summary

On `POST /forgot-password`, the reset token
(`temp-forgot-password-token`) was not bound to its owner on the
server. Reusing my own valid token while setting `username=carlos` in
the request body reset the victim's password.

## 🔍 Mechanism & Attack

- **Observation:** the reset confirmation request accepted both the
  token and a plaintext `username` field in the `POST` body.
- **Setup:** obtained a legitimate token for my account, then replayed
  `POST /forgot-password` in Repeater swapping only `username` to
  `carlos`.

~~~text
POST /forgot-password
temp-forgot-password-token=<TOKEN>&username=carlos&new-password-1=peter&new-password-2=peter
~~~

- **Note:** always check whether temporary tokens (reset, invite, email
  change) actually bind the target identity server-side.

## 🔧 Root Cause & Fix

- **Cause:** `temp-forgot-password-token` was not tied to an account
  owner; the backend applied the new password to the client-supplied
  `username`.
- **Fix:** derive the target user exclusively from the server-side
  token record (random, single-use, short TTL) and ignore client user
  identifiers.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> On B2B password-reset, email-change, or workspace-invite endpoints,
> accepting `user_id`/`email`/`org_id` alongside a token leads straight
> to account takeover and cross-tenant abuse.
