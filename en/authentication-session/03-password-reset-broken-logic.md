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

## Summary

In `POST /forgot-password` the token (`temp-forgot-password-token`) wasn't
tied to the user who had asked for it. I used a token of mine, wrote
`username=carlos` and changed his password.

## Mechanism & Attack

- **Observation:** the final reset request sent both the token and the `username` in the
  body.
- **Setup:** I asked for a reset on my own account, sent `POST /forgot-password` to
  Repeater and only changed `username` to `carlos`.

~~~text
POST /forgot-password
temp-forgot-password-token=<TOKEN>&username=carlos&new-password-1=peter&new-password-2=peter
~~~

- **Note:** with temporary tokens (reset, invites, email confirmation) always check if
  they are really tied to a user.

## Root Cause & Fix

- **Cause:** the server didn't look at whose `temp-forgot-password-token` it was and
  changed the password of the `username` in the request.
- **Fix:** get the user from the token saved on the server (random, single use, short
  expiry) and ignore the username coming from the client.

## B2B SaaS Takeaway

> [!IMPORTANT]
> If a reset, an email change or an invite sends `user_id`, `email` or
> `org_id` together with the token, I try changing them: it can be an
> account takeover, even across tenants.
