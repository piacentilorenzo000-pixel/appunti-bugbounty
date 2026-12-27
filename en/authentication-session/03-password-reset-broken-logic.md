# Lab 03 — Password reset broken logic

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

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
