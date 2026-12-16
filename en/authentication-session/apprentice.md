# 🟢 Authentication & Session — Apprentice (`3 / 3`)

> 🇮🇹 **[Versione Italiana](../../authentication-session/apprentice.md)** · 📖 **[Cheatsheet](../cheatsheets/authentication-session.md)** · 🏠 **[Index](../../README.en.md)**

---

### 01 - Username enumeration via different responses
* **Endpoint:** `POST /login` -> **Flaw:** Distinct error message between non-existent user (`Invalid username`) and valid user (`Incorrect password`) -> **Payload:** `username=<VALID_USER>&password=<FUZZ_LIST>` (Sniper)

### 02 - 2FA simple bypass
* **Endpoint:** `GET /my-account` -> **Flaw:** Session already authenticated after first step (`POST /login`) without verifying `/login2` completion -> **Payload:** Direct request `GET /my-account?id=carlos` skipping `/login2`

### 03 - Password reset broken logic
* **Endpoint:** `POST /forgot-password` -> **Flaw:** Reset token (`temp-forgot-password-token`) is not bound to the requesting user, allowing `username` tampering in the body -> **Payload:** `temp-forgot-password-token=<TOKEN>&username=carlos&new-password-1=peter&new-password-2=peter`
