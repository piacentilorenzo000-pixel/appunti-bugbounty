# Lab 11 — Method-based access control can be circumvented

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

[Italiano](../../access-control/11-controllo-accesso-metodo.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | N/A (not recorded) |
| **Session note** | Stale admin cookie left in Repeater after logout; `POST`/`PUT` bias |
| **Tool** | Burp Suite (Repeater) |
| **Class** | Method-Based Access Control Bypass (CWE-284, CWE-650) |

## 📌 Summary

Access control on `/admin-roles` blocked only `POST` (`401 Unauthorized`),
while the controller accepted the same parameters over `GET` in the
query string. Converting the method in Repeater promoted `wiener` using
`carlos`'s session.

## 🔍 Mechanism & Attack

- **Observation:** as `administrator:admin`, role upgrades sent
  `POST /admin-roles` with `username=...&action=upgrade`. With
  `carlos:montoya`'s active cookie, `POST` returned `401`.
- **Setup:** used `Change request method` (`POST` -> `GET`) in Burp
  Repeater to move parameters into the query string with `carlos`'s
  cookie.

~~~text
# Baseline POST with carlos cookie -> 401 Unauthorized
# Bypass via method switching (query string)
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<active-carlos-cookie>
~~~

- **Note:** after switching accounts, check the `Cookie` header in
  Repeater first (the invalidated admin cookie triggered `Set-Cookie`
  on every response) before questioning the attack idea.

## 🔧 Root Cause & Fix

- **Cause:** AuthZ rule bound to `(endpoint, HTTP method)` blocking
  only `POST`, on a *parameter-agnostic* controller executing the same
  logic on `GET`.
- **Fix:** enforce authorization at the function/resource level
  regardless of HTTP verb and explicitly disable unused HTTP methods.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> On *parameter-agnostic* controllers and legacy APIs behind edge rules,
> always test `GET` alongside `PUT`/`PATCH` on state-changing routes with
> a low-privileged account—and verify the live session cookie first.
