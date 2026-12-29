# Lab 09 — Authentication bypass via flawed state machine

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Business Logic](../../assets/badges/Category-business-logic.svg)
![Difficulty: Practitioner](../../assets/badges/Difficulty-Practitioner.svg)

[Italiano](../../business-logic/09-authentication-bypass-via-flawed-state-machine.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | 28 min (20 min attempts + 5 min Intercept study + 3 min exploit) |
| **Session note** | First official solution viewed; studied Burp Intercept; dropped role GET |
| **Tool** | Burp Suite (Proxy Intercept) |
| **Class** | Broken Authentication / State Machine Flaw (CWE-288, CWE-841) |

## Summary

After 20 minutes of attempts I looked at the official solution for the first
time and spent 5 minutes studying Burp Intercept. Then I solved it in 3
minutes: I intercepted the login, forwarded it and dropped the role `GET`.
Reloading the home page by URL I was admin, and I deleted `carlos`.

## Mechanism & Attack

- **Observation:** if you drop `GET /role-selector` after the login, the role is never chosen
  and the site leaves you with the admin one.
- **Setup:** with Burp Proxy Intercept on I forwarded the login request, dropped the
  role `GET`, then went to the home page and to `/admin` to delete `carlos`.

```http
GET /admin HTTP/2
Host: <lab-id>.web-security-academy.net

# Sequence:
# 1. Intercept and forward the POST /login request
# 2. Drop the GET /role-selector request
# 3. Reload home via URL -> admin session -> /admin
```

## Prevention & VDP Notes

- Check on the server that every step of the login was completed, and don't
  give any role until the user has chosen it.
