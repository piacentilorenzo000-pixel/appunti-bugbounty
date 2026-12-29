# Lab 02 — Unprotected admin functionality with unpredictable URL

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../access-control/02-unpredictable-admin-url.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | Path discovered via client-side HTML/JS review |
| **Tool** | Burp Suite (HTTP history) / DevTools |
| **Class** | Unpredictable Admin URL (CWE-284, CWE-200) |

## Summary

The admin panel URL looked random, but it was written in the page's HTML/JS
code. I found it and deleted `carlos`.

## Mechanism & Attack

- **Observation:** nothing useful at first sight, but the HTML/JS response contained the path
  `/admin-...`.
- **Setup:** looked through HTML and JS (HTTP history / DevTools), found the path
  `/admin-...` and deleted `carlos`.

~~~text
# Client-side HTML / JavaScript inspection
Extracted path -> /admin-...
GET /admin-... -> 200 OK (admin panel accessible)
# Final action: delete user carlos
~~~

- **Note:** client-side code can be read; a random URL doesn't replace a permission
  check on the server. In Burp it's better to remove the `js` filter if it's
  on.

## Root Cause & Fix

- **Cause:** the panel was only protected by a URL that was hard to guess, but that URL
  was in the code sent to the browser.
- **Fix:** check permissions on the server for admin pages and don't put admin paths
  or flags in code that reaches the client.

## B2B SaaS Takeaway

> [!IMPORTANT]
> In SaaS apps the `.js` files are public and you often find admin pages,
> feature flags and old endpoints in them. They become a real problem when
> the backend doesn't check the role.
