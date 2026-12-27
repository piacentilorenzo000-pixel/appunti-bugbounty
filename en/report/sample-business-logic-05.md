[Italiano](../../report/esempio-business-logic-05.md) · **English** · [Main index](../../README.en.md)

# 📝 Sample report: cart total overflow

> This is an exercise: the shop is the PortSwigger lab [Business Logic 05](../business-logic/05-low-level-logic-flaw.md), not a real company. It follows my [report template](https://github.com/piacentilorenzo000-pixel/ai-optimization-lab/blob/main/core/report-template.md).

## Title

[Business Logic / Integer Overflow] Order paid $33.71 instead of $42,949,706.67 via `POST /cart`

## Severity

- **Proposed:** Medium, CVSS 3.1 **6.5** (`CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:N`)
- **Why:** a regular account is enough and the damage is to order integrity. No other user's data is exposed and the service stays up.

## Summary

The cart total is a signed 32-bit integer, in cents. `POST /cart` caps the quantity of a single request at 99, but not the accumulated one: by repeating the request the total passes the maximum, turns negative and can be brought back to any small amount. Checkout accepts it.

## Steps to reproduce

**You need:** a test account with $100.00 of store credit.

1. Log in and intercept the request that adds the jacket to the cart (`productId=1`, $1,337.00).
2. Send it with `quantity=99` 324 times, one after the other, then once with `quantity=47`. That makes 32,123 jackets.
3. Open the cart: the total is **-$1,221.96**.
4. Add 13 *Cheshire Cat Grin* at $96.59. The total becomes **$33.71**.
5. Place the order: it goes through, and store credit drops from $100.00 to $66.29.

| | Total |
| :--- | ---: |
| **Expected** | $42,949,706.67, order refused for insufficient credit |
| **Actual** | $33.71, order accepted |

## HTTP proof

~~~http
POST /cart HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<session-cookie>
Content-Type: application/x-www-form-urlencoded

productId=1&quantity=99&redir=CART
~~~

The maths, in cents:

~~~text
32,123 × 133,700 + 13 × 9,659 = 4,294,970,667
4,294,970,667 − 2^32          = 3,371  →  $33.71
~~~

## Impact

Anyone with an account can buy goods at a price they choose, without touching the price in the request.

**Limits, so as not to oversell it:** the jackets alone take at least 325 requests, and a 32,136-item order would stand out in a real shop. The risk grows where nothing gets shipped, such as prepaid credits or subscription seats.

## Fix

1. Use a type meant for money (`NUMERIC` / `BigDecimal`) and check for overflow on every addition and multiplication.
2. Cap quantity and amount for the whole cart, not just for a single request.
3. At checkout, recompute the total and refuse it if it is negative or doesn't match the lines.

**To verify the fix:** repeat steps 1-3. The cart must stop at the cap and never show a negative total.
