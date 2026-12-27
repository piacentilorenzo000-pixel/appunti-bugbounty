# Lab 01 — Unprotected admin functionality

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../access-control/01-unprotected-admin.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | Admin path exposed in `/robots.txt` |
| **Tool** | Browser |
| **Class** | Unprotected Admin Functionality (CWE-284, CWE-425) |

## 📌 Summary

The admin panel was reachable with no authentication or role check:
its path appeared in plaintext inside `/robots.txt`, allowing
direct deletion of `carlos`.

## 🔍 Mechanism & Attack

- **Observation:** `/robots.txt` listed a `Disallow` rule pointing
  to the admin panel URL.
- **Setup:** browsed directly to the disclosed path and triggered
  deletion of the target user.

~~~text
GET /robots.txt               -> Disallow: /administrator-panel-...
GET /administrator-panel-...  -> 200 OK (admin panel exposed)
# Final action: delete user carlos
~~~

- **Note:** crawler directive files never protect endpoints; anyone
  can fetch and read them.

## 🔧 Root Cause & Fix

- **Cause:** missing server-side authorization on admin routes,
  relying only on hiding paths via `/robots.txt`.
- **Fix:** enforce server-side authentication and admin role checks
  on every privileged route; omit internal paths from `/robots.txt`.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In multi-tenant SaaS apps, internal or back-office paths listed in
> `/robots.txt`, sitemaps, or public configs immediately turn into
> forced-browsing findings when centralized AuthZ middleware is absent.
