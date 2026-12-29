# Lab 11 — Method-based access control can be circumvented

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Practitioner](../../assets/badges/Difficulty-Practitioner.svg)

[Italiano](../../access-control/11-controllo-accesso-metodo.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | N/A (not recorded) |
| **Session note** | Stale admin cookie left in Repeater after logout; `POST`/`PUT` bias |
| **Tool** | Burp Suite (Repeater) |
| **Class** | Method-Based Access Control Bypass (CWE-284, CWE-650) |

## Summary

On `/admin-roles` the server only blocked `POST` (`401 Unauthorized`), but
the same action also worked with `GET`. That's how I promoted `wiener` using
`carlos`'s session.

## Mechanism & Attack

- **Observation:** as `administrator:admin`, the promotion sent `POST /admin-roles` with
  `username=...&action=upgrade`. With `carlos:montoya`'s cookie the same
  `POST` gave `401`.
- **Setup:** in Repeater, right click and `Change request method` (`POST` -> `GET`):
  the parameters move to the query string, with `carlos`'s active cookie.

~~~text
# Baseline POST with carlos cookie -> 401 Unauthorized
# Bypass via method switching (query string)
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<active-carlos-cookie>
~~~

- **Note:** I had the right idea straight away — going from `POST` to `GET` and moving
  the parameters to the *query string* — and the request was written
  correctly, but I kept getting `401 Unauthorized`. Looking at the solution
  I saw that my logic was right and that I was only stuck on a slip: after
  logging out of `administrator` to log in as `carlos`, the Repeater tab
  still had the old admin cookie, already invalidated by the server (every
  response came with a new `Set-Cookie` header). As soon as I pasted
  `carlos`'s active cookie, the request worked first time.

## Root Cause & Fix

- **Cause:** the permission was only checked on `POST`, but the code behind it was
  *parameter-agnostic*: it also read the parameters from a `GET` and did the
  same thing.
- **Fix:** check permissions on the action, whatever the HTTP method, and turn off
  the methods you don't need.

## B2B SaaS Takeaway

> [!IMPORTANT]
> When an action is blocked on `POST`, I try it again with `GET`, `PUT` and
> `PATCH` from a normal account. But first I check I have the right cookie
> in Repeater.
