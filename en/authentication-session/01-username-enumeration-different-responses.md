# Lab 01 — Username enumeration via different responses

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../../assets/badges/Category-authentication-session.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../authentication-session/01-username-enumeration-different-responses.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | Direct enumeration from distinct error messages |
| **Tool** | Burp Suite (Intruder — Sniper) |
| **Class** | Username Enumeration via Different Responses (CWE-204) |

## Summary

On `POST /login` the message changed: `Invalid username` if the user didn't
exist, `Incorrect password` if it did. Once I had the username, I tried the
password list with **Sniper**.

## Mechanism & Attack

- **Observation:** you could tell from the error text whether the username existed or not.
- **Setup:** `Sniper` in Intruder, first on `username` and then on `password` with the
  user I had found.

~~~text
POST /login
# Phase 1: fuzz username -> Invalid username vs Incorrect password
# Phase 2: username=<VALID_USER>&password=<FUZZ_LIST> (Sniper)
~~~

- **Note:** if you sort by `Length` or use `Grep - Match` on the error message, the
  different result stands out straight away.

## Root Cause & Fix

- **Cause:** the login answered differently depending on whether the username was
  registered.
- **Fix:** give the same message in both cases (e.g. invalid credentials) and limit
  the attempts.

## B2B SaaS Takeaway

> [!IMPORTANT]
> If login and reset give different errors, you can find out which company
> emails really exist, and then use them for credential stuffing or
> phishing.
