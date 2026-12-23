# Lab 08 — Logica difettosa nella 2FA

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-0969da?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

> 🇬🇧 **[English Version](../en/authentication-session/08-2fa-broken-logic.md)** · 📖 **[Cheatsheet](../cheatsheets/authentication-session.md)** · 🏠 **[Indice](../README.md)**

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **11 min** |
| **Note sessione** | Individuato subito il cookie `verify=wiener` e chiuso in autonomia |
| **Strumento** | Burp Suite Repeater + **Turbo Intruder** (Jython 2.7) |
| **Classe** | Broken 2FA Logic / Auth Bypass (CWE-287, CWE-307) |

---

## Sintesi

Il backend si fidava ciecamente del cookie `verify` inviato dal client per decidere quale utente stesse effettuando la verifica 2FA. Cambiando `verify=wiener` in `verify=carlos` è bastato forzare la generazione di un codice 2FA per la vittima e trovarlo via brute-force con **Turbo Intruder**, vista l'assenza di limiti sui tentativi errati.

## Meccanismo e Attacco

- **Osservazione:** dopo lo Step 1 con `wiener:peter`, lo Step 2 usava il cookie `verify=wiener` per identificare l'account lato server senza verificare la sessione.
- **Setup:** prima modifica del cookie in `verify=carlos` su `GET /login2` per generare il codice, poi brute-force delle 4 cifre (`0000`–`9999`) su `POST /login2` con **Turbo Intruder**.

```text
# 1. Login Step 1 con wiener:peter
# 2. GET /login2 con Cookie: verify=carlos -> genera codice 2FA per carlos
# 3. POST /login2 con Cookie: verify=carlos&mfa-code=%s (0000-9999)
#    -> nessun limite tentativi -> accesso all'account carlos
```

## Root Cause & Fix

- **Causa:** fiducia cieca in un identificativo controllabile dal client (`verify`) allo Step 2 e totale assenza di protezione anti brute-force sul codice a 4 cifre.
- **Fix:** legare l'utente da verificare a uno stato server-side creato allo Step 1 (mai al cookie client), applicare rate limiting / invalidazione del codice dopo pochi errori e usare token più robusti.

## Riflesso su SaaS B2B

Nei flussi multi-step (2FA, reset password, verifica email/telefono), affidare l'identità allo Step 2 tramite cookie o parametri client-side permette di saltare la password e attaccare direttamente il token di verifica.
