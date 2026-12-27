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

## 📌 Summary

The `SIGNUP30` welcome coupon (30% off) can be reused on every order,
including gift card purchases. Buying discounted gift cards and
redeeming them at full face value via Burp Intruder grows store credit
until it covers `Lightweight "l33t" Leather Jacket` (`$935.90` total
with `SIGNUP30`, `-$401.10`).

## 🔍 Mechanism & Attack

- **Observation:** `SIGNUP30` is not single-use and discounts gift
  cards while redemption still credits their full nominal value.
- **Setup:** repeatedly purchased `$10` gift cards with `SIGNUP30`, loaded
  91 codes into Burp Intruder (*Sniper* attack, *Simple list*) against
  `POST /gift-card`, and redeemed until reaching the target balance.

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

## 🔧 Prevention & VDP Notes

- Exclude gift cards from promo discounts, enforce single-use coupon
  redemption per account server-side, and track paid vs. credited
  value on the ledger.
