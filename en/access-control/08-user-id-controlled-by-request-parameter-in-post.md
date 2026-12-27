# Lab 08 — User ID controlled by request parameter in POST

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../access-control/08-user-id-controlled-by-request-parameter-in-post.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | **40 min** (stalled by `admin` vs `administrator` typo) |
| **Session note** | Avoid noisy method/host edits; keep a clean baseline |
| **Tool** | Burp Suite (Proxy, HTTP history, Repeater) |
| **Class** | Broken Access Control / IDOR in POST (CWE-284, CWE-639) |

## 📌 Summary

The password-update `POST` request trusted a client-supplied user
identifier. Setting the exact value expected by the application
(`administrator`) in Burp Repeater solved the lab.

## 🔍 Mechanism & Attack

- **Observation:** inspected the password-update `POST` request via
  `Proxy -> HTTP history -> Repeater`.
- **Setup:** dropped unrelated method/host tweaks and updated only the
  relevant identifier field with the exact value `administrator`.

~~~text
# Noise avoided during testing
GET on POST-only endpoint   -> 405 Method Not Allowed
Tampered Host header        -> 421 Misdirected Request
Switching protocols traffic -> 101 Switching Protocols

# Valid Repeater test
POST password update -> target field set to administrator
~~~

- **Note:** stalled 40 min typing `admin` instead of `administrator`.
  Always verify exact spelling and expected format before spinning up
  complex hypotheses.

## 🔧 Root Cause & Fix

- **Cause:** backend updated the account specified in the `POST` body
  without binding it to the authenticated session user.
- **Fix:** derive the target account strictly from server-side session
  state and ignore user identifiers sent in the request body.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> On state-changing endpoints (`POST`/`PATCH` for password, email, or
> roles), testing the exact expected identifier keeps valid BOLA/ATO
> hypotheses from looking like false negatives.
