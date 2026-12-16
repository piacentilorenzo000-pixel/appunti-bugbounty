# 🔑 Authentication & Session — Log Lab (Fast-Track)

> 🇬🇧 **[English Version](../en/authentication-session/README.md)** · 📖 **[Cheatsheet](../cheatsheets/authentication-session.md)** · 🏠 **[Indice](../README.md)**

Appunti essenziali dei laboratori **Apprentice (`0 / 4`)** e **Practitioner (`0 / 8`)** — formato rapido: `Endpoint` -> `Difetto` -> `Payload / Bypass`.

---

## 🟢 Apprentice (`0 / 4`)

### 01 - Enumerazione username tramite risposte diverse
* **Endpoint:** `POST /login` -> **Difetto:** *In corso...* -> **Payload:** *...*

### 02 - Bypass semplice della 2FA
* **Endpoint:** *Da fare* -> **Difetto:** *...* -> **Payload:** *...*

### 03 - Logica difettosa nel reset della password
* **Endpoint:** *Da fare* -> **Difetto:** *...* -> **Payload:** *...*

### 04 - Enumerazione username tramite risposte leggermente diverse
* **Endpoint:** *Da fare* -> **Difetto:** *...* -> **Payload:** *...*

---

## 🟡 Practitioner (`0 / 8`)

### 05 - Enumerazione username tramite tempi di risposta
* **Endpoint:** *Da fare* -> **Difetto:** *...* -> **Payload:** *...*

### 06 - Protezione brute-force difettosa: blocco IP
* **Endpoint:** *Da fare* -> **Difetto:** *...* -> **Payload:** *...*

### 07 - Enumerazione username tramite blocco account
* **Endpoint:** *Da fare* -> **Difetto:** *...* -> **Payload:** *...*

### 08 - Protezione brute-force difettosa: credenziali multiple per richiesta
* **Endpoint:** *Da fare* -> **Difetto:** *...* -> **Payload:** *...*

### 09 - Logica difettosa nella 2FA
* **Endpoint:** *Da fare* -> **Difetto:** *...* -> **Payload:** *...*

### 10 - Brute-force del cookie stay-logged-in
* **Endpoint:** *Da fare* -> **Difetto:** *...* -> **Payload:** *...*

### 11 - Cracking offline della password
* **Endpoint:** *Da fare* -> **Difetto:** *...* -> **Payload:** *...*

### 12 - Avvelenamento del reset password tramite middleware
* **Endpoint:** *Da fare* -> **Difetto:** *...* -> **Payload:** *...*

### 🟢 Lab 01 — Enumerazione username tramite risposte diverse
- **Endpoint:** `POST /login`
- **Difetto:** Messaggio di errore distinto tra username inesistente (`Invalid username`) e utente valido (`Incorrect password`), permettendo enumeration e brute-force.
- **Payload:** `username=<VALID_USER>&password=<FUZZ_LIST>` (Burp Intruder Sniper) → `302 Found`

### 🟢 Lab 02 — Bypass semplice della 2FA
- **Endpoint:** `GET /my-account` (dopo `POST /login` su `/login2`)
- **Difetto:** La sessione risulta già autenticata dopo il primo fattore senza verificare il completamento dello step `/login2`.
- **Payload:** Navigazione diretta a `GET /my-account?id=carlos` saltando `/login2` → `200 OK`
