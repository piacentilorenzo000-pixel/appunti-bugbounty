# 🔑 Authentication & Session — Log Lab (Fast-Track)

> 🇬🇧 **[English Version](../en/authentication-session/README.md)** · 📖 **[Cheatsheet](../cheatsheets/authentication-session.md)** · 🏠 **[Indice](../README.md)**

Appunti essenziali dei laboratori **Apprentice (`3 / 3`)** e **Practitioner (`0 / 9`)** — formato rapido: `Endpoint` -> `Difetto` -> `Payload / Bypass`.

---

## 🟢 Apprentice (`3 / 3`)

### 01 - Enumerazione username tramite risposte diverse
* **Endpoint:** `POST /login` -> **Difetto:** Messaggio di errore distinto tra utente inesistente (`Invalid username`) e utente valido (`Incorrect password`) -> **Payload:** `username=<VALID_USER>&password=<FUZZ_LIST>` (Sniper)

### 02 - Bypass semplice della 2FA
* **Endpoint:** `GET /my-account` -> **Difetto:** Sessione autenticata già dopo il primo step (`POST /login`) senza verificare il completamento di `/login2` -> **Payload:** Richiesta diretta `GET /my-account?id=carlos` saltando `/login2`

### 03 - Logica difettosa nel reset della password
* **Endpoint:** `POST /forgot-password` -> **Difetto:** Il token di reset (`temp-forgot-password-token`) non viene associato al proprietario, permettendo di sovrascrivere `username` nel body -> **Payload:** `temp-forgot-password-token=<TOKEN>&username=carlos&new-password-1=peter&new-password-2=peter`


---

## 🟡 Practitioner (`0 / 9`)

### 04 - Enumerazione username tramite risposte leggermente diverse
* **Endpoint:** *Da fare* -> **Difetto:** *...* -> **Payload:** *...*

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
