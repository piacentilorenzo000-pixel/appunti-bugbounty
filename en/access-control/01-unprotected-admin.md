# Lab 01 — Unprotected admin functionality

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../access-control/01-unprotected-admin.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | Admin path exposed in `/robots.txt` |
| **Tool** | Browser |
| **Class** | Unprotected Admin Functionality (CWE-284, CWE-425) |

## Summary

The admin panel was open to anyone, with no login and no role check. Its
path was written in plain text inside `/robots.txt`.

## Mechanism & Attack

- **Observation:** `/robots.txt` had a `Disallow` line with the path of the admin panel.
- **Setup:** checked `/robots.txt`, found `Disallow: /administrator-panel-...`, opened
  the URL and deleted `carlos`.

~~~text
GET /robots.txt               -> Disallow: /administrator-panel-...
GET /administrator-panel-...  -> 200 OK (admin panel exposed)
# Final action: delete user carlos
~~~

- **Note:** `/robots.txt` doesn't protect the endpoint; you need authorization checks
  on the server.

## Root Cause & Fix

- **Cause:** the server didn't check who was opening the admin panel. The only
  "defence" was that the path was just in `/robots.txt`, which anyone can
  read.
- **Fix:** check login and admin role on the server for every sensitive page, and
  don't write private paths in `/robots.txt`.

## B2B SaaS Takeaway

> [!IMPORTANT]
> In SaaS apps too it's worth looking at `/robots.txt`, sitemaps and public
> config first: if an internal page is in there and the server doesn't check
> permissions, you just open it.
