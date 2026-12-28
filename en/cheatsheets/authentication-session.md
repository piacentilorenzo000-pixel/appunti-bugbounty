[Italiano](../../cheatsheets/authentication-session.md) · **English** · [Main index](../../README.en.md)

# Authentication & Session — Field Guide

Practical notes on the most useful techniques across login flows, session management, 2FA, and password reset (focused on **Apprentice** and **Practitioner**).

## 1. Burp Intruder & Key Signals

| Attack Mode | Best Use Case |
| :--- | :--- |
| **Sniper** (`1` position `§payload§`) | Username wordlists or 2FA codes (`0000`–`9999`)<br>**Signals to Watch:** **Status**, **Length** (even a 1-byte diff), **Response received (ms)** |
| **Pitchfork** (`2+` positions `1-to-1`) | Paired lists (e.g., `X-Forwarded-For` rotation + credentials)<br>**Signals to Watch:** Exact row-by-row pairing across lists |
| **Grep - Match** (*Settings -> Grep - Match*) | Flag responses containing strings like `Invalid username`<br>**Signals to Watch:** Highlights anomalies automatically without manual inspection |

## 2. Key Attack Vectors

### A. Enumeration & Rate-Limit Bypass
* **Responses & timing:** compare body, length, and response time between valid and invalid users (long passwords amplify password-hashing delays).
* **Lockout bypass:** rotate `X-Forwarded-For`, send a JSON array of passwords in one `POST`, or reset the failure counter with a valid login (`wiener`) every few attempts.

### B. Multi-Step Flows & 2FA Bypass
* **Step-skipping:** right after `POST /login`, browse directly to `/my-account` or `/api/...` endpoints before completing `/login2`.
* **User-swap:** test whether `POST /login2` lets you swap the target user (`verify=carlos`) while submitting the OTP sent to your email.

### C. Persistent Cookies & Session Management
* **Forgeable cookies:** inspect extra cookies like `stay-logged-in` in *Inspector* or *Decoder* (often Base64 `user:md5(password)`).
* **Session invalidation:** change the account password in one session and check if a second active session remains valid.

### D. Password Reset Flaws
* **Token not bound to user:** request a reset token for your own account (`wiener`) and submit the final `POST` with `username=carlos`.
* **Host Header Poisoning:** inject `X-Forwarded-Host` in the reset request to leak the victim's reset link and token to your server.
