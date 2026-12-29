# Lab 05 — Username enumeration via response timing

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../../assets/badges/Category-authentication-session.svg)
![Difficulty: Practitioner](../../assets/badges/Difficulty-Practitioner.svg)

[Italiano](../../authentication-session/05-username-enumeration-response-timing.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **6 min** |
| **Session note** | IP bypass via `X-Forwarded-For` + anomalous ms delay |
| **Tool** | Burp Suite (Intruder — Pitchfork, Repeater) |
| **Class** | Username Enumeration via Response Timing (CWE-208, CWE-204) |

## Summary

The IP block read the first address in `X-Forwarded-For`, so changing it on
every attempt was enough. With **Pitchfork** I found the username from the
slower response, then I ran **Pitchfork** again on the passwords until I got
a `302` / different `Length`.

## Mechanism & Attack

- **Observation:** changing `X-Forwarded-For` reset the per-IP limit, and with existing users
  the response was slower.
- **Setup:** two `Pitchfork` runs:
  - Phase 1 (user enum): Set 1 = `Numbers` (1–N), Set 2 = user wordlist.
  - Phase 2 (pass brute): Set 1 = `Numbers` (1–N), Set 2 = pass wordlist.

~~~text
POST /login HTTP/1.1
Host: <TARGET_IN_SCOPE>
X-Forwarded-For: 192.0.2.§1§
Content-Type: application/x-www-form-urlencoded

username=§user§&password=§pass§
~~~

- **Note:** confirm the spike in Repeater (3 sends or a long password). Over 254
  attempts, rotate the 3rd octet or use Python stdlib.

## Root Cause & Fix

- **Cause:** the password was only checked if the user existed, and you could see that
  extra time. Also, the limit used `X-Forwarded-For`, which anyone can
  write.
- **Fix:** make the login take the same time even if the user doesn't exist (with a
  fake hash) and only take the IP from trusted proxies.

## B2B SaaS Takeaway

> [!IMPORTANT]
> On real targets it works if the server reads the leftmost IP
> (`split(',')[0]`) in `X-Forwarded-For`. In that case the IP block doesn't
> do much.
