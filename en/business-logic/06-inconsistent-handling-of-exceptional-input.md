# Lab 06 — Inconsistent handling of exceptional input

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Business Logic](../../assets/badges/Category-business-logic.svg)
![Difficulty: Practitioner](../../assets/badges/Difficulty-Practitioner.svg)

[Italiano](../../business-logic/06-inconsistent-handling-of-exceptional-input.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | — |
| **Session note** | Email truncation at 255 chars (238 + 17) — minimal hint |
| **Tool** | Burp Suite Community (Repeater, Email client) |
| **Class** | Input Truncation / Logic Flaw (CWE-20, CWE-840) |

## 📌 Summary

Registration validates and delivers mail using the full address, but
the backend silently truncates the stored email to 255 characters. By
sending `255 - 17 = 238` prefix characters followed by
`@dontwannacry.com.<your-subdomain>`, confirmation still arrives on
the controlled mail server while the stored value ends with
`@dontwannacry.com`, granting admin privileges.

## 🔍 Mechanism & Attack

- **Observation:** submitting an oversized local-part before `@`
  causes no error, yet the account page displays the email truncated
  at **255 characters**.
- **Setup:** measured `@dontwannacry.com` (17 chars), prepended `238`
  padding chars (`255 - 17`), and appended the attacker-controlled
  email subdomain to receive the verification link.

```http
POST /register HTTP/2
Host: <lab-id>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

username=test&email=<238x 'a'>%40dontwannacry.com.<subdomain>&password=test

# Payload generator (paste into Repeater):
# python3 -c 'print("a"*238 + "@dontwannacry.com.<subdomain>")'
# Stored value (255 chars): <238x 'a'>@dontwannacry.com
```

## 🔧 Prevention & VDP Notes

- Never trust a `200`/`302` `POST` response alone: always diff the
  **stored** value (`GET` profile/API) and test boundary lengths
  (`> 100 / 255 / 320`) in Repeater.
- **Fix:** reject over-length input instead of silently truncating
  it, and authorize via server-side roles rather than email suffixes.
