# Lab 05 — Username enumeration via response timing

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

[Italiano](../../authentication-session/05-username-enumeration-response-timing.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **6 min** |
| **Session note** | IP bypass via `X-Forwarded-For` + anomalous ms delay |
| **Tool** | Burp Suite (Intruder — Pitchfork, Repeater) |
| **Class** | Username Enumeration via Response Timing (CWE-208, CWE-204) |

## 📌 Summary

IP blocking read the first address from `X-Forwarded-For`. Rotating the
last octet with **Pitchfork** isolated the valid username via a latency
spike (`ms > baseline`), followed by a second **Pitchfork** pass over
passwords until hitting a `302` / `Length` outlier.

## 🔍 Mechanism & Attack

- **Observation:** spoofing `X-Forwarded-For` bypassed per-IP throttling;
  valid users produced noticeably higher response times.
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

- **Note:** confirm spikes in Repeater (3 sends or long password) to
  filter jitter. Past 254 tries rotate the 3rd octet or use Python.

## 🔧 Root Cause & Fix

- **Cause:** password hashing ran only for existing accounts (timing
  side-channel), while rate limiting trusted the client-supplied
  `X-Forwarded-For` header.
- **Fix:** use constant-time auth checks (dummy hash on unknown user)
  and derive client IPs strictly from trusted reverse-proxy hops.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> Behind load balancers or reverse proxies, backends reading the leftmost
> `X-Forwarded-For` value (`split(',')[0]`) let attackers reset per-IP
> limits and run timing-based account enumeration.
