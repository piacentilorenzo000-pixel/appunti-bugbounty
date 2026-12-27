# Lab 08 — Insufficient workflow validation

![Status](https://img.shields.io/badge/Status-Solved-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Business%20Logic-0d9488?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

[Italiano](../../business-logic/08-insufficient-workflow-validation.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | ~4 min |
| **Session note** | Session-bound checkout; swapped cart item before final order |
| **Tool** | Burp Suite (Repeater) |
| **Class** | Logic Flaw / CWE-841 |

## 📌 Summary

The checkout flow does not bind prior budget validation to the cart
contents at order confirmation, allowing a swapped item to complete on
the same session.

## 🔍 Mechanism & Attack

- **Observation:** checkout and cart share session state without
  re-enforcing store credit on the final transition.
- **Setup:** complete an in-budget purchase, inspect the `POST
  /cart/checkout` flow and send the `GET /cart/order-confirmation` that
  follows to Repeater, replace the cart item with the jacket, and confirm.

```http
GET /cart/order-confirmation HTTP/2
Host: <lab-id>.web-security-academy.net

# Flow:
# 1. Buy an in-budget item
# 2. Swap cart to Lightweight "l33t" Leather Jacket
# 3. Replay GET /cart/order-confirmation on the same session
```

## 🔧 Prevention & VDP Notes

- Atomically re-validate cart contents, pricing, and account balance
  server-side right before committing the order.
