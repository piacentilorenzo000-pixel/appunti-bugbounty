# Lab 10 — Infinite money logic flaw

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Business Logic](../../assets/badges/Category-business-logic.svg)
![Difficulty: Practitioner](../../assets/badges/Difficulty-Practitioner.svg)

[Italiano](../../business-logic/10-infinite-money-logic-flaw.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | 5 min (spotted in 30 s; slowed by Community Intruder) |
| **Session note** | Reusable `SIGNUP30` coupon on gift cards; 91 codes via Intruder |
| **Tool** | Burp Suite Community (Intruder — Sniper) |
| **Class** | Business Logic Flaw / Credit Cycle Abuse (CWE-840) |

## Summary

The `SIGNUP30` coupon (30% off) could be used on every order, gift cards
included. I bought them discounted and redeemed them at full value with Burp
Intruder, until I had enough credit for the `Lightweight "l33t" Leather
Jacket` (total `$935.90` with `SIGNUP30`, `-$401.10`).

## Mechanism & Attack

- **Observation:** `SIGNUP30` wasn't single use, and a discounted gift card was still worth
  the full price when I redeemed it.
- **Setup:** I bought `$10` gift cards several times with `SIGNUP30`, collected the
  codes and sent them with Intruder (*Sniper*, *Simple list*, 91 payloads)
  to `POST /gift-card` until I had enough credit.

```http
POST /gift-card HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<session-cookie>
Content-Type: application/x-www-form-urlencoded

csrf=<csrf-token>&gift-card=<gift-card-code>

# Flow:
# 1. Buy gift cards with the SIGNUP30 coupon applied
# 2. Load the code list into Intruder (Sniper -> Simple list)
# 3. Redeem until reaching $935.90 ($1337.00 - $401.10 SIGNUP30)
```

## Prevention & VDP Notes

- Don't let discounts apply to gift cards, allow the signup coupon only once
  per account and check that the credit given matches what was paid.
