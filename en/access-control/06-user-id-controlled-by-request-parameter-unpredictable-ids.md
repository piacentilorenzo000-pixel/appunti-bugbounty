# Lab 06 — User ID controlled by request parameter, unpredictable IDs

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../access-control/06-user-id-controlled-by-request-parameter-unpredictable-ids.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (date: `2026-12-11`) |
| **Session note** | Initial thinking too linear (tried guessing ID first) |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | IDOR with Unpredictable IDs (CWE-639, CWE-200) |

## Summary

User IDs were random (UUID style), so you couldn't guess them. But the app
showed them on other public pages, and the profile didn't check permissions.

## Mechanism & Attack

- **Observation:** the ID wasn't sequential, but it showed up in plain text in other pages
  and HTTP responses of the app.
- **Setup:** I looked for where the app showed the ID in its HTTP responses and used it
  in the profile request.

~~~text
# 1. Stop trying to guess UUIDs / random strings
# 2. Find where the app itself leaks the ID in HTTP responses
# 3. Replay the target ID on the profile endpoint -> AuthZ bypass
~~~

- **Note:** I struggled at first in this lab because I was thinking in a way that was
  too linear and obvious, trying to predict or force the ID instead of
  looking for where the app itself exposes it in the HTTP responses.

## Root Cause & Fix

- **Cause:** the only protection was that the UUID was hard to guess, but the app
  showed it and the backend didn't check permissions.
- **Fix:** check the session's permissions every time a profile is opened, and don't
  show internal IDs when they aren't needed.

## B2B SaaS Takeaway

> [!IMPORTANT]
> A UUIDv4 isn't enough to stop a BOLA. First I look for where the app shows
> it: comments, mentions, share URLs, webhooks, APIs that return lists.
