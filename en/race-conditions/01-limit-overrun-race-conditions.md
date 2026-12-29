# Lab 01 — Limit overrun race conditions

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Race Conditions](../../assets/badges/Category-race-conditions.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../race-conditions/01-limit-overrun-race-conditions.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | about 2 minutes |
| **Session note** | 16 identical requests at the same time (single packet attack) |
| **Tool** | Burp Suite Community (Repeater — Send group in parallel) |
| **Class** | Race Condition / Limit Overrun (CWE-362) |

## Summary

Lab 1 solved in about 2 minutes, it was extremely easy since it was an apprentice. What I did was first try to apply the discount twice the normal way, but obviously it didn't work. After that I tried the new functions and worked out with the calculator that to get down to my budget I needed 16 requests. So I took the request in proxy, sent it to repeater and made a group of 16 identical requests to send at the same time (single packet attack), and after fixing the fact that I had spammed ctrl+r too much, so the http versions had got bugged, I sent it and it worked.

## Mechanism & Attack

```http
POST /cart/coupon HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<session-cookie>
Content-Type: application/x-www-form-urlencoded

csrf=<csrf-token>&coupon=PROMO20
```

Result: the `$1337.00` jacket paid `$37.62`.

## Prevention & VDP Notes

- Check and record the coupon use in a single atomic operation (transaction
  with a lock or a uniqueness constraint in the database).
