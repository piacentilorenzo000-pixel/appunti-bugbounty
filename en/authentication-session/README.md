# 🔑 Authentication & Session — Lab Log (Fast-Track)

> 🇮🇹 **[Versione Italiana](../../authentication-session/README.md)** · 📖 **[Cheatsheet](../cheatsheets/authentication-session.md)** · 🏠 **[Index](../../README.en.md)**

Concise notes for **Apprentice (`0 / 4`)** and **Practitioner (`0 / 8`)** labs — fast-track format: `Endpoint` -> `Flaw` -> `Payload / Bypass`.

---

## 🟢 Apprentice (`0 / 4`)

### 01 - Username enumeration via different responses
* **Endpoint:** `POST /login` -> **Flaw:** *In progress...* -> **Payload:** *...*

### 02 - 2FA simple bypass
* **Endpoint:** *Pending* -> **Flaw:** *...* -> **Payload:** *...*

### 03 - Password reset broken logic
* **Endpoint:** *Pending* -> **Flaw:** *...* -> **Payload:** *...*

### 04 - Username enumeration via subtly different responses
* **Endpoint:** *Pending* -> **Flaw:** *...* -> **Payload:** *...*

---

## 🟡 Practitioner (`0 / 8`)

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

### 🟢 Lab 01 — Username enumeration via different responses
- **Endpoint:** `POST /login`
- **Flaw:** Distinct error message between non-existent username (`Invalid username`) and valid user (`Incorrect password`), enabling enumeration and brute-force.
- **Payload:** `username=<VALID_USER>&password=<FUZZ_LIST>` (Burp Intruder Sniper) → `302 Found`

### 🟢 Lab 02 — 2FA simple bypass
- **Endpoint:** `GET /my-account` (after `POST /login` on `/login2`)
- **Flaw:** Session is already authenticated after the first factor without enforcing completion of the `/login2` step.
- **Payload:** Direct navigation to `GET /my-account?id=carlos` skipping `/login2` → `200 OK`
