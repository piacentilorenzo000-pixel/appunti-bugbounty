# Lab 03 — User role controlled by request parameter

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../access-control/03-user-role-request-parameter.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | Escalated by changing `Admin=false` to `Admin=true` |
| **Tool** | Burp Suite (Repeater) |
| **Class** | Client-Controlled Role Flag (CWE-284, CWE-472) |

## Summary

After login the browser sent a role flag, `Admin=false`, and the server
trusted it. Changing it to `Admin=true` was enough.

## Mechanism & Attack

- **Observation:** the logged-in request had `Admin=false` in it, and I could change it.
- **Setup:** logged in with `wiener:peter`, sent the request to Repeater, changed
  `Admin=false` to `Admin=true`, opened `/admin` and deleted `carlos`.

~~~text
# Baseline as wiener:peter
Admin=false  -> standard access (/admin denied)
# Client-side tampering in Repeater
Admin=true   -> /admin access granted
# Final action: delete user carlos
~~~

- **Note:** don't trust role flags sent by the client; check the role on the server
  from the session.

## Root Cause & Fix

- **Cause:** the server decided if I was admin from a value I sent, instead of looking
  at the session.
- **Fix:** take roles and permissions from the session or the DB and ignore role
  flags coming from the client.

## B2B SaaS Takeaway

> [!IMPORTANT]
> If a SaaS app has unsigned cookies or parameters like `isAdmin`, `role` or
> `tier`, I try changing them: they can give admin permissions or unlock a
> paid plan.
