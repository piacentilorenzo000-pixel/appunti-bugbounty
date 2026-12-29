# Lab 04 — Flawed enforcement of business rules

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Business Logic](../../assets/badges/Category-business-logic.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../business-logic/04-flawed-enforcement-of-business-rules.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | **50 s** |
| **Session note** | Solved directly in browser without opening Burp Suite (coupon alternation) |
| **Tool** | Browser (no HTTP tampering needed) |
| **Class** | Flawed Enforcement of Business Rules / Coupon Reuse (CWE-840, CWE-841) |

## Summary

The cart didn't accept the same coupon twice in a row, but it only
remembered the last one. I alternated `NEWCUST5` (`-$5.00`) and `SIGNUP30`
(`-$401.10`, 30% of `$1337.00`) five times each, the total got to `$0.00`
and I finished the order.

## Mechanism & Attack

- **Observation:** `NEWCUST5` was in the banner and the site also gave out `SIGNUP30`
  (`-$401.10`). I tried switching codes straight away to see if the check
  reset, and it did: it only looked at the last one entered.
- **Setup:** I put the *Lightweight "l33t" Leather Jacket* (`$1337.00`) in the cart,
  alternated `NEWCUST5` and `SIGNUP30` in the browser's `Coupon` field until
  `Total: $0.00`, then `Place order`.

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

- **Note:** **50 s** without even opening Burp Suite. The check only remembers the
  last step, not all the coupons already used (*FSM / state memory*).

## Root Cause & Fix

- **Cause:** the server only compared the code with the last one entered, and the 30%
  was always worked out on the full price.
- **Fix:** save every code already used on the cart, order and user (with a `UNIQUE`
  constraint), decide which ones can be combined and work out the total
  again before charging.

## B2B SaaS Takeaway

> [!IMPORTANT]
> With promo codes, vouchers, trial extensions or referrals I don't only try
> `A -> A`, but also `A -> B -> A`. Then I check if the percentage is still
> worked out on the full price.
