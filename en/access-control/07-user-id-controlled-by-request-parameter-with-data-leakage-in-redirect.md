# Lab 07 — User ID controlled by request parameter with data leakage in redirect

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../access-control/07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | **8 min** (date: `2026-12-12`) |
| **Session note** | Quick recon both authenticated and unauthenticated |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | Broken Access Control / Data Leakage in Redirect (CWE-284, CWE-639) |

## 📌 Summary

The app blocked unauthorized access with an HTTP redirect, yet still
included sensitive data in the response body before redirecting.
Tampering with the ID in the proxy revealed the target's data.

## 🔍 Mechanism & Attack

- **Observation:** changing the ID in the URL made the browser follow
  the redirect, while the raw HTTP response body in Burp already held
  the requested data.
- **Setup:** quick recon logged in and out, then swapped the ID to the
  target account and inspected the raw proxy response without following
  the redirect.

~~~text
# Request with target ID intercepted in Burp (no follow redirect)
HTTP response -> redirect, body still populated with sensitive data
~~~

- **Note:** browsers hide redirect bodies; always inspect the raw HTTP
  response in Burp Proxy or Repeater.

## 🔧 Root Cause & Fix

- **Cause:** failing to halt execution after sending the redirect
  header, combined with missing authorization before returning data.
- **Fix:** stop execution immediately after issuing a redirect and
  enforce server-side permission checks before querying or emitting data.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In multi-tenant SaaS apps and legacy controllers, a redirect or blocked
> UI screen does not prove protection—always inspect raw body and length
> (no auto-redirect) when swapping object IDs.
