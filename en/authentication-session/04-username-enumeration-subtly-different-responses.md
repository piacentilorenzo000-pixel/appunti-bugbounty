# Lab 04 — Username enumeration via subtly different responses

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../../assets/badges/Category-authentication-session.svg)
![Difficulty: Practitioner](../../assets/badges/Difficulty-Practitioner.svg)

[Italiano](../../authentication-session/04-username-enumeration-subtly-different-responses.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | N/A (not recorded) |
| **Session note** | Right flow from start; grep missed the trailing period |
| **Tool** | Burp Suite (Intruder — Sniper) |
| **Class** | Username Enumeration via Subtly Different Responses (CWE-204) |

## 📌 Summary

On `POST /login`, the error differed by a single trailing period
between nonexistent (`Invalid username or password.`) and valid users
(`Invalid username or password`). Catching the delta via `Grep -
Extract/Match` or `Length` led straight to a password **Sniper**.

## 🔍 Mechanism & Attack

- **Observation:** the setup was right immediately; checking the first
  5 hint steps exposed the missing trailing period in the grep filter.
- **Setup:** two Intruder `Sniper` runs: first on `username`, then on
  `password` with the valid user fixed until hitting `302 Found`.

~~~text
POST /login
# Phase 1: Sniper on username
#   Invalid username or password.  -> nonexistent user
#   Invalid username or password   -> valid user (no period)
# Phase 2: username=<VALID_USER>&password=<FUZZ_LIST> -> 302 Found
~~~

- **Note:** when errors look identical, always check `Length` and exact
  raw punctuation differences.

## 🔧 Root Cause & Fix

- **Cause:** single-character discrepancy in the authentication error
  revealing whether an account exists.
- **Fix:** return a byte-for-byte identical generic error message for
  both cases, plus rate limiting and progressive backoff.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In multi-tenant login and reset flows, even a trailing period, space,
> or markup difference can confirm valid corporate emails for targeted
> phishing or credential stuffing.
