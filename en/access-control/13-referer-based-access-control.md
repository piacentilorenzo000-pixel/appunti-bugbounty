# Lab 13 — Referer-based access control

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

[Italiano](../../access-control/13-referer-based-access-control.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **2 min** |
| **Session note** | Reused Lab 12 symmetry (`downgrade` -> `upgrade` on `GET`) |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | Referer-Based Access Control (CWE-284, CWE-293) |

## 📌 Summary

Access control trusted the HTTP `Referer` header instead of verifying
server-side role permissions. Capturing the admin-flow `GET` downgrade
request and swapping `downgrade` for `upgrade` in Repeater with
`wiener`'s session promoted the account to admin.

## 🔍 Mechanism & Attack

- **Observation:** reusing Lab 12's symmetry approach, downgrading
  `wiener` from the admin view issued a `GET` request.
- **Setup:** sent the intercepted `GET` downgrade request to Repeater
  and flipped `downgrade` to `upgrade` under `wiener`'s standard
  session.

~~~text
# 1. Mapped inverse action (downgrade) from admin flow -> GET method
# 2. Replayed in Repeater with wiener session
downgrade  ->  upgrade  (account promoted to administrator)
~~~

- **Note:** mapping inverse actions quickly exposes unusual HTTP
  methods (`GET`) and checks tied only to navigation origin.

## 🔧 Root Cause & Fix

- **Cause:** authorization relied on the `Referer` header or expected
  navigation path, both trivially spoofed by the client.
- **Fix:** never base AuthZ on `Referer`; always verify authentication
  and authoritative server-side roles for every action.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In legacy admin panels and internal endpoints, `Referer`-based checks
> or UI-only assumptions break immediately once an inverse request is
> replayed. Bonus time saved goes toward reviewing the underlying logic.
