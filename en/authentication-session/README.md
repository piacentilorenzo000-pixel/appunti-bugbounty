# Authentication & Session — Lab Log

[Italiano](../../authentication-session/README.md) · **English** · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

Concise notes for **Apprentice (`3 / 3`)** and **Practitioner (`5 / 9`)** labs — short format: `Endpoint` -> `Flaw` -> `Payload / Bypass`.

| # | Lab · Level · Status |
| :-: | :--- |
| 01 | [Username enumeration via different responses](01-username-enumeration-different-responses.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> Completed |
| 02 | [2FA simple bypass](02-2fa-simple-bypass.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> Completed |
| 03 | [Password reset broken logic](03-password-reset-broken-logic.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> Completed |
| 04 | [Username enumeration via subtly different responses](04-username-enumeration-subtly-different-responses.md)<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> Completed |
| 05 | [Username enumeration via response timing](05-username-enumeration-response-timing.md)<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> Completed |
| 06 | [Broken brute-force protection, IP block](06-broken-brute-force-ip-block.md)<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> Completed |
| 07 | [Username enumeration via account lock](07-username-enumeration-account-lock.md)<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> Completed |
| 08 | [2FA broken logic](08-2fa-broken-logic.md)<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> Completed |
| 09 | Brute-forcing a stay-logged-in cookie<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> Paused |
| 10 | Offline password cracking<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> Paused |
| 11 | Password reset poisoning via middleware<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> Paused |
| 12 | Password brute-force via password change<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> Paused |

> **Paused:** focus on **Business Logic**; Labs `09–12` on hold.

## Apprentice (`3 / 3`)

### 01 - Username enumeration via different responses
* **Endpoint:** `POST /login` -> **Flaw:** Distinct error message between non-existent user (`Invalid username`) and valid user (`Incorrect password`) -> **Payload:** `username=<VALID_USER>&password=<FUZZ_LIST>` (Sniper)

### 02 - 2FA simple bypass
* **Endpoint:** `GET /my-account` -> **Flaw:** Session already authenticated after first step (`POST /login`) without verifying `/login2` completion -> **Payload:** Direct request `GET /my-account?id=carlos` skipping `/login2`

### 03 - Password reset broken logic
* **Endpoint:** `POST /forgot-password` -> **Flaw:** Reset token (`temp-forgot-password-token`) is not bound to the requesting user, allowing `username` tampering in the body -> **Payload:** `temp-forgot-password-token=<TOKEN>&username=carlos&new-password-1=peter&new-password-2=peter`


## Practitioner (`5 / 9`)

Full write-ups:

- [04 - Username enumeration via subtly different responses](04-username-enumeration-subtly-different-responses.md)
- [05 - Username enumeration via response timing](05-username-enumeration-response-timing.md)
- [06 - Broken brute-force protection, IP block](06-broken-brute-force-ip-block.md)
- [07 - Username enumeration via account lock](07-username-enumeration-account-lock.md)
- [08 - 2FA broken logic](08-2fa-broken-logic.md)

On hold:

- 09 - Brute-forcing a stay-logged-in cookie
- 10 - Offline password cracking
- 11 - Password reset poisoning via middleware
- 12 - Password brute-force via password change
