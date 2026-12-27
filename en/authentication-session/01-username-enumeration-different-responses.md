# Lab 01 — Username enumeration via different responses

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../authentication-session/01-username-enumeration-different-responses.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | Direct enumeration from distinct error messages |
| **Tool** | Burp Suite (Intruder — Sniper) |
| **Class** | Username Enumeration via Different Responses (CWE-204) |

## 📌 Summary

On `POST /login`, the app returned distinct errors for nonexistent
users (`Invalid username`) vs valid users with a wrong password
(`Incorrect password`). After isolating the username, I brute-forced
the password list with **Sniper**.

## 🔍 Mechanism & Attack

- **Observation:** error wording clearly revealed whether the submitted
  username existed in the database.
- **Setup:** Intruder `Sniper` attack first on `username`, then on
  `password` with the confirmed username fixed.

~~~text
POST /login
# Phase 1: fuzz username -> Invalid username vs Incorrect password
# Phase 2: username=<VALID_USER>&password=<FUZZ_LIST> (Sniper)
~~~

- **Note:** sorting by `Length` or using `Grep - Match` on the error
  string immediately highlights the outlier.

## 🔧 Root Cause & Fix

- **Cause:** asymmetric authentication error messages leaking whether
  an account exists.
- **Fix:** return one generic error message for both cases, plus rate
  limiting and progressive backoff.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In multi-tenant login and password-reset flows, distinct error strings
> let attackers confirm valid corporate emails before credential stuffing
> or targeted phishing.
