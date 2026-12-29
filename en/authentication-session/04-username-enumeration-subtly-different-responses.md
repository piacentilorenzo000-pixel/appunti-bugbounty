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

## Summary

On `POST /login` the two errors were almost the same: `Invalid username or
password.` if the user didn't exist, `Invalid username or password` with no
full stop if it did. You can see the difference with `Grep - Extract/Match`
or `Length`.

## Mechanism & Attack

- **Observation:** I had already understood and set up the right flow from the start — it
  seemed strange not to see any difference. Checking the first 5 steps as a
  hint, I found the classic typo in my grep (I hadn't put the final full
  stop).
- **Setup:** as soon as I noticed it, one `Sniper` on the `password` of the `username`
  I had found was enough to solve the lab (`302 Found`).

~~~text
POST /login
# Phase 1: Sniper on username
#   Invalid username or password.  -> nonexistent user
#   Invalid username or password   -> valid user (no period)
# Phase 2: username=<VALID_USER>&password=<FUZZ_LIST> -> 302 Found
~~~

- **Note:** if the responses look the same, check the `Length` column and the
  punctuation in the raw response.

## Root Cause & Fix

- **Cause:** one different character in the message was enough to tell if a username
  existed.
- **Fix:** use exactly the same message in both cases and limit the attempts.

## B2B SaaS Takeaway

> [!IMPORTANT]
> Even a different space, full stop or HTML tag is enough to tell which
> company emails exist. From there you get to phishing or credential
> stuffing.
