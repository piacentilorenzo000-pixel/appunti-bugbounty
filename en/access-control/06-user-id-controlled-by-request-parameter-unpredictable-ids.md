# Lab 06 — User ID controlled by request parameter, unpredictable IDs

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../access-control/06-user-id-controlled-by-request-parameter-unpredictable-ids.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (date: `2026-12-11`) |
| **Session note** | Initial thinking too linear (tried guessing ID first) |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | IDOR with Unpredictable IDs (CWE-639, CWE-200) |

## 📌 Summary

Even with unpredictable identifiers (UUIDs or random strings), the app
leaked the target's ID in public HTTP responses and lacked backend
authorization checks on the profile endpoint.

## 🔍 Mechanism & Attack

- **Observation:** the user ID could not be enumerated sequentially,
  but it appeared in plaintext across other app responses.
- **Setup:** systematically located where HTTP responses exposed user
  IDs, then reused the leaked ID in the profile request.

~~~text
# 1. Stop trying to guess UUIDs / random strings
# 2. Find where the app itself leaks the ID in HTTP responses
# 3. Replay the target ID on the profile endpoint -> AuthZ bypass
~~~

- **Note:** before trying to guess or brute-force an identifier, map
  every endpoint where the application already discloses it.

## 🔧 Root Cause & Fix

- **Cause:** relying on UUID unpredictability without backend AuthZ,
  combined with exposing internal IDs in public responses.
- **Fix:** enforce session authorization server-side on every profile
  lookup and stop leaking unnecessary internal identifiers.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> UUIDv4 IDs do not stop BOLA when they leak inside mentions, comments,
> share links, webhooks, or list APIs—finding the leak source turns it
> straight into cross-account access.
