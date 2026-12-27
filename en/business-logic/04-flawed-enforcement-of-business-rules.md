# Lab 04 — Flawed enforcement of business rules

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Business%20Logic-0d9488?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../business-logic/04-flawed-enforcement-of-business-rules.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | **50 s** |
| **Session note** | Solved directly in browser without opening Burp Suite (coupon alternation) |
| **Tool** | Browser (no HTTP tampering needed) |
| **Class** | Flawed Enforcement of Business Rules / Coupon Reuse (CWE-840, CWE-841) |

## 📌 Summary

The cart blocked immediate reuse of the same coupon, but tracked only
the *last* applied code instead of the full history of codes used on
the order. Alternating `NEWCUST5` (`-$5.00`) and `SIGNUP30` (`-$401.10`,
30% of `$1337.00`) five times each dropped the jacket total to `$0.00`
for checkout.

## 🔍 Mechanism & Attack

- **Observation:** `NEWCUST5` appeared in the store banner and
  `SIGNUP30` gave `-$401.10`. Testing right away whether the reuse
  counter reset when switching codes showed the backend only checked
  the most recent coupon.
- **Setup:** added *Lightweight "l33t" Leather Jacket* (`$1337.00`) to
  the cart, alternated `NEWCUST5` and `SIGNUP30` via the browser
  `Coupon` form until `Total: $0.00`, then submitted `Place order`.

~~~text
# Cart: 1x Lightweight "l33t" Leather Jacket ($1337.00)
# Sequence submitted via Coupon form (5 alternating pairs):
1.  NEWCUST5  -> -$5.00
2.  SIGNUP30  -> -$401.10   (30% off original price, not remaining)
3.  NEWCUST5  -> -$5.00
4.  SIGNUP30  -> -$401.10
5.  NEWCUST5  -> -$5.00
6.  SIGNUP30  -> -$401.10
7.  NEWCUST5  -> -$5.00
8.  SIGNUP30  -> -$401.10
9.  NEWCUST5  -> -$5.00
10. SIGNUP30  -> -$401.10

# Total discount: -$2030.50 -> raw total -$693.50 (clamped to $0.00)
# Store credit untouched: $100.00 -> Place order
~~~

- **Note:** **50 s** without even opening Burp Suite — textbook *FSM /
  state memory* flaw where only the last transition is remembered
  instead of the set of redeemed coupons.

## 🔧 Root Cause & Fix

- **Cause:** the backend rejected only *consecutive* duplicates
  (comparing against the last applied code) and recalculated percentage
  discounts off the full list price without tracking unique redemptions.
- **Fix:** store the set of redeemed coupon codes per cart/order/user
  with uniqueness constraints, enforce explicit stacking and usage
  rules, and recompute the final price idempotently at checkout.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In promo code, credit voucher, trial extension, or referral stacking
> flows, never stop at testing `A -> A`: always probe `A -> B -> A` and
> check whether percentage discounts keep deducting from the original
> list price.
