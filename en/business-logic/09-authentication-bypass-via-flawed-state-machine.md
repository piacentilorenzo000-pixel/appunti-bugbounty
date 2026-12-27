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

## 📌 Summary

After 20 minutes I checked the official solution for the first time
and spent 5 minutes learning Burp Intercept. In 3 minutes I bypassed
the state machine by intercepting and forwarding the login request and
dropping the role `GET`; reloading home via URL granted admin access
to delete `carlos`.

## 🔍 Mechanism & Attack

- **Observation:** the authentication state machine fails to enforce
  role resolution when, after login, the `GET /role-selector` is dropped.
- **Setup:** intercept and forward the login request in Burp Proxy, drop
  the role `GET`, then reload home by URL and delete `carlos` on
  `/admin`.

```http
GET /admin HTTP/2
Host: <lab-id>.web-security-academy.net

# Sequence:
# 1. Intercept and forward the POST /login request
# 2. Drop the GET /role-selector request
# 3. Reload home via URL -> admin session -> /admin
```

## 🔧 Prevention & VDP Notes

- Enforce authentication state, identity, and role checks strictly
  server-side across every transition rather than trusting skipped or
  dropped requests.
