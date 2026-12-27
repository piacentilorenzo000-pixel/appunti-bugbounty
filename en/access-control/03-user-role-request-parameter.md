# Lab 03 — User role controlled by request parameter

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../access-control/03-user-role-request-parameter.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | Escalated by changing `Admin=false` to `Admin=true` |
| **Tool** | Burp Suite (Repeater) |
| **Class** | Client-Controlled Role Flag (CWE-284, CWE-472) |

## 📌 Summary

After signing in as `wiener:peter`, the app passed a client-editable
role flag (`Admin=false`). Flipping it to `Admin=true` in Burp
Repeater unlocked `/admin` and allowed deleting `carlos`.

## 🔍 Mechanism & Attack

- **Observation:** authenticated requests carried an `Admin=false`
  parameter/flag under full client control.
- **Setup:** sent the request to Burp Repeater, flipped the role
  value, and requested `/admin`.

~~~text
# Baseline as wiener:peter
Admin=false  -> standard access (/admin denied)
# Client-side tampering in Repeater
Admin=true   -> /admin access granted
# Final action: delete user carlos
~~~

- **Note:** never assume a role flag coming from the browser is
  signed or verified server-side.

## 🔧 Root Cause & Fix

- **Cause:** backend trusted privilege state supplied by the client
  instead of reading it from authoritative server-side session data.
- **Fix:** always resolve roles and permissions from server-side
  session/DB state; ignore or reject client-supplied role flags.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In multi-tenant SaaS apps, unsigned cookies or params like `isAdmin`,
> `role`, or `tier` allow direct privilege escalation and billing-tier
> bypass across workspaces.
