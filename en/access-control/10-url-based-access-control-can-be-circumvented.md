# Lab 10 — URL-based access control can be circumvented

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

[Italiano](../../access-control/10-url-based-access-control-can-be-circumvented.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **6–8 min** (after initial front/back-end theory) |
| **Session note** | First Practitioner lab: keep query string outside header |
| **Tool** | Burp Suite (Repeater) |
| **Class** | URL-Based Access Control Bypass (CWE-284, CWE-436) |

## 📌 Summary

The front-end blocked `/admin` by checking the request line, while the
back-end trusted the `X-Original-URL` header. Sending
`GET /?username=carlos` with `X-Original-URL: /admin/delete` in
Repeater deleted `carlos`.

## 🔍 Mechanism & Attack

- **Observation:** direct `/admin` requests were denied by the proxy,
  whereas `GET /` with `X-Original-URL: /admin` returned the admin HTML
  exposing `/admin/delete?username=carlos`.
- **Setup:** split path from query string—keep query params in the
  request line and only the route path inside `X-Original-URL`.

~~~text
# 1. Verify admin panel bypass
GET / HTTP/2
X-Original-URL: /admin                 -> admin panel HTML

# 2. Final action (query string on request line)
GET /?username=carlos HTTP/2
X-Original-URL: /admin/delete          -> carlos deleted
~~~

- **Note:** keep Repeater headers clean (no quotes or leftover HTML)
  and never place `?username=...` inside `X-Original-URL`.

## 🔧 Root Cause & Fix

- **Cause:** access control enforced only at the front-end proxy using
  the request line, while the back-end blindly honored untrusted
  `X-Original-URL` headers to override internal routing.
- **Fix:** enforce authorization directly on the back-end application
  and strip/overwrite internal routing headers (`X-Original-URL`,
  `X-Rewrite-URL`, etc.) at the reverse proxy.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In SaaS stacks behind API gateways or reverse proxies, routing override
> headers (`X-Original-URL`, `X-Rewrite-URL`) bypass edge policies and
> reach internal endpoints whenever AuthZ is not enforced server-side.
