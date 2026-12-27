# Lab 01 — Excessive trust in client-side controls

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Business%20Logic-0d9488?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../business-logic/01-excessive-trust-in-client-side-controls.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | **50 s** |
| **Session note** | Exposed `price` parameter directly in `POST /cart` |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | Client-Side Price Tampering (CWE-602, CWE-472) |

## 📌 Summary

Adding the jacket to the cart sent the `price` parameter directly from
the client on `POST /cart` without server-side validation. Changing it
to `price=1` in Burp Repeater (`302 Found` to `/product?productId=1`)
added the item for one cent (`$0.01`), allowing checkout to succeed.

## 🔍 Mechanism & Attack

- **Observation:** intercepting the add-to-cart call for the jacket
  (`productId=1`) revealed a browser-controlled `price` field inside
  the `application/x-www-form-urlencoded` body (in cents: `133700`,
  i.e., `$1,337.00`).
- **Setup:** replayed the request in Repeater changing only `price=1`
  (keeping `productId=1`, `redir=PRODUCT`, and `quantity=1`), then
  placed the order from the cart.

~~~text
POST /cart HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<session-cookie>
Content-Type: application/x-www-form-urlencoded
Content-Length: 44

productId=1&redir=PRODUCT&quantity=1&price=1

# Response: HTTP/2 302 Found
# Location: /product?productId=1
~~~

- **Note:** the server accepted `price=1` without verifying it against
  its catalog. Testing `1` first is a clean baseline check before
  probing `0` or negative numbers.

## 🔧 Root Cause & Fix

- **Cause:** the backend trusted a critical client-supplied parameter
  (`price`) from the form body instead of looking it up server-side.
- **Fix:** accept only `productId` and `quantity` (validated positive
  integers) from the client, and resolve authoritative pricing strictly
  on the server at cart and checkout time.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In B2B plan upgrades, add-on purchases, quote forms, or checkout APIs,
> always check whether the initial `POST` carries `price`, `amount`,
> `unit_cost`, `currency`, or `tier_price`: even `hidden` DOM inputs can
> rewrite the final invoice total.
