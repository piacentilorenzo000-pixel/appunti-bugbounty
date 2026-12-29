# Lab 13 — Referer-based access control

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Practitioner](../../assets/badges/Difficulty-Practitioner.svg)

[Italiano](../../access-control/13-referer-based-access-control.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **2 min** |
| **Session note** | Reused Lab 12 symmetry (`downgrade` -> `upgrade` on `GET`) |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | Referer-Based Access Control (CWE-284, CWE-293) |

## Summary

The server decided if I could change roles by looking at the `Referer`
header, not at my permissions. I took the `downgrade` request, wrote
`upgrade` instead and promoted `wiener`.

## Mechanism & Attack

- **Observation:** I used the same logic as in Lab 12: I promoted myself to admin from the
  admin account, then downgraded `wiener` to map the opposite request. The
  call was a `GET`.
- **Setup:** by changing the parameter from `downgrade` to `upgrade` directly in
  Repeater with the normal user's session, I managed to promote `wiener` to
  admin.

~~~text
# 1. Mapped inverse action (downgrade) from admin flow -> GET method
# 2. Replayed in Repeater with wiener session
downgrade  ->  upgrade  (account promoted to administrator)
~~~

- **Note:** the lab was really easy to finish this way, so I'll use the extra time to
  study the mechanisms behind it better.

## Root Cause & Fix

- **Cause:** the permission depended on `Referer`, a header that whoever sends the
  request can write as they like.
- **Fix:** don't use `Referer` to decide permissions, and check login and role on the
  server for every action.

## B2B SaaS Takeaway

> [!IMPORTANT]
> In older internal panels the check is sometimes only on `Referer` or in
> the interface. I take the opposite action, send it back changed and see if
> it goes through.
