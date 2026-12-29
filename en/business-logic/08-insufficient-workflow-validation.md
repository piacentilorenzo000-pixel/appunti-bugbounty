# Lab 08 — Insufficient workflow validation

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Business Logic](../../assets/badges/Category-business-logic.svg)
![Difficulty: Practitioner](../../assets/badges/Difficulty-Practitioner.svg)

[Italiano](../../business-logic/08-insufficient-workflow-validation.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | ~4 min |
| **Session note** | Session-bound checkout; swapped cart item before final order |
| **Tool** | Burp Suite (Repeater) |
| **Class** | Logic Flaw / CWE-841 |

## Summary

The server didn't check the cart again when it confirmed the order. I bought
an item I could afford, then put the `Lightweight "l33t" Leather Jacket` in
the cart and sent the confirmation again: it went through.

## Mechanism & Attack

- **Observation:** checkout and cart used the same session, but the total wasn't compared
  again with the credit left.
- **Setup:** I bought an item within budget, looked at the `POST /cart/checkout` flow
  and sent the `GET /cart/order-confirmation` that comes after it to
  Repeater. Then I put the jacket in the cart and sent that confirmation
  again.

```http
GET /cart/order-confirmation HTTP/2
Host: <lab-id>.web-security-academy.net

# Flow:
# 1. Buy an in-budget item
# 2. Swap cart to Lightweight "l33t" Leather Jacket
# 3. Replay GET /cart/order-confirmation on the same session
```

## Prevention & VDP Notes

- Check credit, price and cart contents again on the server, at the same
  moment the order is confirmed.
