# 🔑 Authentication & Session — Lab Log (Fast-Track)

> 🇮🇹 **[Versione Italiana](../../authentication-session/README.md)** · 📖 **[Cheatsheet](../cheatsheets/authentication-session.md)** · 🏠 **[Index](../../README.en.md)**

Concise notes for **Apprentice (`3 / 3`)** and **Practitioner (`0 / 9`)** labs — fast-track format: `Endpoint` -> `Flaw` -> `Payload / Bypass`.

---

## 🟢 Apprentice (`3 / 3`)

### 01 - Username enumeration via different responses
* **Endpoint:** `POST /login` -> **Flaw:** Distinct error message between non-existent user (`Invalid username`) and valid user (`Incorrect password`) -> **Payload:** `username=<VALID_USER>&password=<FUZZ_LIST>` (Sniper)

### 02 - 2FA simple bypass
* **Endpoint:** `GET /my-account` -> **Flaw:** Session already authenticated after first step (`POST /login`) without verifying `/login2` completion -> **Payload:** Direct request `GET /my-account?id=carlos` skipping `/login2`

### 03 - Password reset broken logic
* **Endpoint:** `POST /forgot-password` -> **Flaw:** Reset token (`temp-forgot-password-token`) is not bound to the requesting user, allowing `username` tampering in the body -> **Payload:** `temp-forgot-password-token=<TOKEN>&username=carlos&new-password-1=peter&new-password-2=peter`


---

## 🟡 Practitioner (`0 / 9`)

### 04 - Username enumeration via subtly different responses
* **Endpoint:** *Pending* -> **Flaw:** *...* -> **Payload:** *...*

### 05 - Username enumeration via response timing
* **Endpoint:** *Pending* -> **Flaw:** *...* -> **Payload:** *...*

### 06 - Broken brute-force protection, IP block
* **Endpoint:** *Pending* -> **Flaw:** *...* -> **Payload:** *...*

### 07 - Username enumeration via account lock
* **Endpoint:** *Pending* -> **Flaw:** *...* -> **Payload:** *...*

### 08 - Broken brute-force protection, multiple credentials per request
* **Endpoint:** *Pending* -> **Flaw:** *...* -> **Payload:** *...*

### 09 - 2FA broken logic
* **Endpoint:** *Pending* -> **Flaw:** *...* -> **Payload:** *...*

### 10 - Brute-forcing a stay-logged-in cookie
* **Endpoint:** *Pending* -> **Flaw:** *...* -> **Payload:** *...*

### 11 - Offline password cracking
* **Endpoint:** *Pending* -> **Flaw:** *...* -> **Payload:** *...*

### 12 - Password reset poisoning via middleware
* **Endpoint:** *Pending* -> **Flaw:** *...* -> **Payload:** *...*
