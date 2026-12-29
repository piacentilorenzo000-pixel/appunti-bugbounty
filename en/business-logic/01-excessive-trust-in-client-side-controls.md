# Lab 01 — Excessive trust in client-side controls

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Business Logic](../../assets/badges/Category-business-logic.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../business-logic/01-excessive-trust-in-client-side-controls.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | **50 s** |
| **Session note** | Exposed `price` parameter directly in `POST /cart` |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | Client-Side Price Tampering (CWE-602, CWE-472) |

## Summary

When I added the jacket to the cart, the browser also sent the price
(`price`) in `POST /cart` and the server took it as good. With `price=1` in
Repeater (`302 Found` to `/product?productId=1`) the jacket went into the
cart for one cent (`$0.01`) and I finished the order.

## Mechanism & Attack

- **Observation:** the request body for the jacket (`productId=1`) had `price` in cents:
  `133700`, so `$1,337.00`. The body was
  `application/x-www-form-urlencoded`.
- **Setup:** in Repeater I only changed `price=1`, leaving `productId=1`,
  `redir=PRODUCT` and `quantity=1`. Then I finished the order from the cart.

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

- **Note:** the server accepted `price=1` without comparing it with its own price
  list. For the first test it's better to use `1`, and only then try `0` or
  negative values.

## Root Cause & Fix

- **Cause:** the server trusts the `price` sent by the client instead of reading it
  from the database.
- **Fix:** only accept `productId` and `quantity` (positive integers) from the client
  and take the price from the database, both in the cart and at checkout.

## B2B SaaS Takeaway

> [!IMPORTANT]
> In plan upgrades, add-ons, quotes and carts I check if the first `POST`
> sends `price`, `amount`, `unit_cost`, `currency` or `tier_price`. Even if
> they are `hidden` on the page, they can change the total.
