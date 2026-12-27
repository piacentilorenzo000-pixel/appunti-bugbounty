# 🔑 Authentication & Session — Lab Log (Fast-Track)

> 🇮🇹 **[Versione Italiana](../../authentication-session/README.md)** · 📖 **[Cheatsheet](../cheatsheets/authentication-session.md)** · 🏠 **[Index](../../README.en.md)**

Concise notes for **Apprentice (`3 / 3`)** and **Practitioner (`5 / 9`)** labs — fast-track format: `Endpoint` -> `Flaw` -> `Payload / Bypass`.

---

## 🟢 Apprentice (`3 / 3`)

### 01 - Username enumeration via different responses
* **Endpoint:** `POST /login` -> **Flaw:** Distinct error message between non-existent user (`Invalid username`) and valid user (`Incorrect password`) -> **Payload:** `username=<VALID_USER>&password=<FUZZ_LIST>` (Sniper)

### 02 - 2FA simple bypass
* **Endpoint:** `GET /my-account` -> **Flaw:** Session already authenticated after first step (`POST /login`) without verifying `/login2` completion -> **Payload:** Direct request `GET /my-account?id=carlos` skipping `/login2`

### 03 - Password reset broken logic
* **Endpoint:** `POST /forgot-password` -> **Flaw:** Reset token (`temp-forgot-password-token`) is not bound to the requesting user, allowing `username` tampering in the body -> **Payload:** `temp-forgot-password-token=<TOKEN>&username=carlos&new-password-1=peter&new-password-2=peter`


---

## 🟡 Practitioner (`5 / 9`)

Full write-ups:

- ✅ [04 - Username enumeration via subtly different responses](04-username-enumeration-subtly-different-responses.md)
- ✅ [05 - Username enumeration via response timing](05-username-enumeration-response-timing.md)
- ✅ [06 - Broken brute-force protection, IP block](06-broken-brute-force-ip-block.md)
- ✅ [07 - Username enumeration via account lock](07-username-enumeration-account-lock.md)
- ✅ [08 - 2FA broken logic](08-2fa-broken-logic.md)

On hold:

- ⏸️ 09 - Brute-forcing a stay-logged-in cookie
- ⏸️ 10 - Offline password cracking
- ⏸️ 11 - Password reset poisoning via middleware
- ⏸️ 12 - Broken brute-force protection, multiple credentials per request
