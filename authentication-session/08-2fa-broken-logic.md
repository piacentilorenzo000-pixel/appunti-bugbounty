# Lab 08 — Logica difettosa nella 2FA

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/authentication-session/08-2fa-broken-logic.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **11 min** |
| **Note sessione** | Individuato subito il cookie `verify=wiener`; chiuso solo |
| **Strumento** | Burp Suite (Repeater) + **Turbo Intruder** (Jython 2.7) |
| **Classe** | Broken 2FA Logic / Auth Bypass (CWE-287, CWE-307) |

## 📌 Sintesi

Il backend si fidava del cookie client-side `verify` per decidere
quale utente verificare nello step 2FA. Sostituendo `verify=wiener`
con `verify=carlos` ho generato il codice per la vittima e l'ho
trovato con **Turbo Intruder** (nessun limite ai tentativi).

## 🔍 Meccanismo e Attacco

- **Osservazione:** dopo lo Step 1 con `wiener:peter`, lo Step 2
  leggeva `Cookie: verify=wiener` senza controllare la sessione.
- **Setup:** richiesta `GET /login2` con `verify=carlos` per emettere
  il codice, poi brute-force `0000`–`9999` su `POST /login2` tramite
  **Turbo Intruder**.

~~~text
# 1. Login Step 1 con wiener:peter
# 2. GET /login2 con Cookie: verify=carlos -> genera codice 2FA carlos
# 3. POST /login2 (Cookie: verify=carlos) con body mfa-code=%s (0000-9999)
#    -> nessun limite tentativi -> accesso all'account carlos
~~~

- **Nota:** combinare trust su identificativo client e assenza di rate
  limit trasforma una 2FA a 4 cifre in account takeover diretto.

## 🔧 Root Cause & Fix

- **Causa:** fiducia nel cookie `verify` controllabile dal client allo
  Step 2 e nessuna protezione anti brute-force sul codice a 4 cifre.
- **Fix:** legare l'utente MFA a uno stato server-side creato allo
  Step 1, invalidare/limitare il codice dopo pochi errori e rafforzare
  l'entropia del token.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei flussi multi-step (2FA, reset password, verifica email/telefono),
> passare l'identità allo Step 2 tramite cookie o parametri client
> permette di saltare la password e attaccare direttamente il token.
