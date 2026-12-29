# Lab 05 — User ID controlled by request parameter

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../access-control/05-user-id-controlled-by-request-parameter.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | ~7 min 40 s |
| **Session note** | Spotted immediately from plaintext username in `id` |
| **Tool** | Burp Suite (Proxy / Repeater) |
| **Class** | IDOR / Broken Access Control (CWE-284, CWE-639) |

## Summary

The account page picked the user from the `id` parameter, without checking
whose session it was. I changed `wiener` to `carlos`, read his API key and
solved the lab.

## Mechanism & Attack

- **Observation:** I got it when I kept seeing that the name was enough in `id`: I tried
  changing it to `carlos` and saw straight away that the backend answered
  without blocking me.
- **Setup:** logged in with `wiener:peter`, changed `id=wiener` to `id=carlos` in the
  account request and took the API key from the response.

~~~text
# Baseline authenticated as wiener:peter
id=wiener  -> wiener profile and API key
# Tampered object reference
id=carlos  -> carlos profile and API key exposed
~~~

- **Note:** the server has to check that the logged-in user really has the right to
  access the resource they ask for.

## Root Cause & Fix

- **Cause:** the server used `id` to pick the account and didn't check it belonged to
  the person who had logged in.
- **Fix:** take the user from the session, or check permissions every time an `id`
  comes in.

## B2B SaaS Takeaway

> [!IMPORTANT]
> When I see readable parameters like `user_id`, `email` or `accountId` on
> profile or billing, I try them with two accounts of mine: if one sees the
> other's data, it's BOLA/IDOR.
