# Lab 10 — URL-based access control can be circumvented

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Practitioner](../../assets/badges/Difficulty-Practitioner.svg)

[Italiano](../../access-control/10-url-based-access-control-can-be-circumvented.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **6–8 min** (after initial front/back-end theory) |
| **Session note** | First Practitioner lab: keep query string outside header |
| **Tool** | Burp Suite (Repeater) |
| **Class** | URL-Based Access Control Bypass (CWE-284, CWE-436) |

## Summary

The front-end blocked `/admin` by looking only at the first line of the
request, but the back-end listened to the `X-Original-URL` header. With `GET
/?username=carlos` and `X-Original-URL: /admin/delete` I deleted `carlos`.

## Mechanism & Attack

- **Observation:** `/admin` was blocked directly. With `GET /` and `X-Original-URL: /admin` I
  got the panel's HTML instead, and in there I found
  `/admin/delete?username=carlos`.
- **Setup:** query string parameters (e.g. `?username=carlos`) always go in the **first
  line of the HTTP request** (`GET /?username=carlos HTTP/2`), and the
  `X-Original-URL` header only gets the path.

~~~text
# 1. Verify admin panel bypass
GET / HTTP/2
X-Original-URL: /admin                 -> admin panel HTML

# 2. Final action (query string on request line)
GET /?username=carlos HTTP/2
X-Original-URL: /admin/delete          -> carlos deleted
~~~

- **Note:** since it was my first *Practitioner* lab, I took some time to read and get
  used to the new concepts (front-end/back-end architecture) and to the
  right syntax for HTTP headers in Burp Repeater (no quotes or leftover
  HTML).

## Root Cause & Fix

- **Cause:** only the front-end did the check, while the back-end accepted
  `X-Original-URL` from anyone and switched page.
- **Fix:** check permissions on the back-end too, and make the reverse proxy strip
  headers like `X-Original-URL` and `X-Rewrite-URL` when they come from
  outside.

## B2B SaaS Takeaway

> [!IMPORTANT]
> If there's a gateway or reverse proxy in front of the app blocking a page,
> I try `X-Original-URL` and `X-Rewrite-URL`: if the check is only there,
> you can skip it.
