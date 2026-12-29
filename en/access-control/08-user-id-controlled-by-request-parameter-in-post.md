# Lab 08 — User ID controlled by request parameter in POST

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../access-control/08-user-id-controlled-by-request-parameter-in-post.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | **40 min** (stalled by `admin` vs `administrator` typo) |
| **Session note** | Avoid noisy method/host edits; keep a clean baseline |
| **Tool** | Burp Suite (Proxy, HTTP history, Repeater) |
| **Class** | Broken Access Control / IDOR in POST (CWE-284, CWE-639) |

## Summary

The `POST` request that updates the password trusted a field I could change.
With the exact value, `administrator`, the lab was solved.

## Mechanism & Attack

- **Observation:** I started from the password update `POST` in Burp (`Proxy -> HTTP history
  -> Repeater`).
- **Setup:** I dropped the tests on method and host, which had nothing to do with it,
  and only changed the right field to `administrator`.

~~~text
# Noise avoided during testing
GET on POST-only endpoint   -> 405 Method Not Allowed
Tampered Host header        -> 421 Misdirected Request
Switching protocols traffic -> 101 Switching Protocols

# Valid Repeater test
POST password update -> target field set to administrator
~~~

- **Note:** I was stuck for 40 minutes because I kept writing `admin` instead of
  `administrator`. Lesson learned: always check the exact spelling before
  making complex guesses in Repeater. Keep the baseline clean in Repeater
  and change one thing at a time.

## Root Cause & Fix

- **Cause:** the server changed the password of the account written in the `POST`,
  without checking it was the one in the session.
- **Fix:** take the account from the session and ignore the username that comes in
  the body.

## B2B SaaS Takeaway

> [!IMPORTANT]
> On requests that change passwords, emails or roles (`POST`/`PATCH`) the
> value has to be exact, like `administrator` or a real org ID. If it's
> wrong, an account takeover that works looks like a failed attempt.
