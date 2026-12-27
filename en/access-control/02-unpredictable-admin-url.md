# Lab 02 — Unprotected admin functionality with unpredictable URL

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../access-control/02-unpredictable-admin-url.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | Path discovered via client-side HTML/JS review |
| **Tool** | Burp Suite (HTTP history) / DevTools |
| **Class** | Unpredictable Admin URL (CWE-284, CWE-200) |

## 📌 Summary

The admin panel used a randomized path, but the full URL was
embedded in client-side HTML/JS. After extracting it from HTTP
history or DevTools, I accessed the panel and deleted `carlos`.

## 🔍 Mechanism & Attack

- **Observation:** reviewing HTML/JS responses revealed a hardcoded
  reference to `/admin-...`.
- **Setup:** inspected client code via Burp HTTP history and
  DevTools, then navigated directly to the discovered URL.

~~~text
# Client-side HTML / JavaScript inspection
Extracted path -> /admin-...
GET /admin-... -> 200 OK (admin panel accessible)
# Final action: delete user carlos
~~~

- **Note:** anything shipped to the browser is user-readable; keep
  Burp HTTP history from hiding `js` responses during recon.

## 🔧 Root Cause & Fix

- **Cause:** reliance on security through obscurity with a random
  URL leaked to the client and no server-side role verification.
- **Fix:** enforce server-side AuthZ on every privileged route and
  keep internal routes out of public client-side bundles.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> Modern SPA JavaScript bundles routinely expose admin routes, hidden
> feature flags, and legacy endpoints—turning missing backend role
> checks into high-impact privilege flaws.
