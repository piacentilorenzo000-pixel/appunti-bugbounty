# Lab 08 — Logica difettosa nella 2FA

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../assets/badges/Category-authentication-session.svg)
![Difficulty: Practitioner](../assets/badges/Difficulty-Practitioner.svg)

**Italiano** · [English](../en/authentication-session/08-2fa-broken-logic.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **11 min** |
| **Note sessione** | Individuato subito il cookie `verify=wiener`; chiuso solo |
| **Strumento** | Burp Suite (Repeater) + **Turbo Intruder** (Jython 2.7) |
| **Classe** | Broken 2FA Logic / Auth Bypass (CWE-287, CWE-307) |

## Sintesi

Nel secondo passaggio della 2FA il server guardava il cookie `verify` per
sapere chi ero. Ho cambiato `verify=wiener` in `verify=carlos`, ho fatto
generare il codice per lui e l'ho trovato con **Turbo Intruder**, perché non
c'era limite ai tentativi.

## Meccanismo e Attacco

- **Osservazione:** dopo lo Step 1 con `wiener:peter`, lo Step 2 leggeva `Cookie:
  verify=wiener` e non controllava la sessione.
- **Setup:** `GET /login2` con `verify=carlos` per far generare il codice, poi
  brute-force da `0000` a `9999` su `POST /login2` con **Turbo Intruder**.

~~~text
# 1. Login Step 1 con wiener:peter
# 2. GET /login2 con Cookie: verify=carlos -> genera codice 2FA carlos
# 3. POST /login2 (Cookie: verify=carlos) con body mfa-code=%s (0000-9999)
#    -> nessun limite tentativi -> accesso all'account carlos
~~~

- **Nota:** un codice di 4 cifre senza limite di tentativi si trova in fretta. Se in
  più l'utente lo scelgo io dal cookie, l'account è preso.

## Root Cause & Fix

- **Causa:** il server si fidava del cookie `verify`, che potevo cambiare io, e non
  limitava i tentativi sul codice a 4 cifre.
- **Fix:** salvare sul server chi ha fatto lo Step 1, bloccare il codice dopo pochi
  errori e usarne uno più lungo.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Quando un flusso ha più passaggi (2FA, reset password, verifica di email o
> telefono) guardo come viene passato l'utente al secondo. Se è in un cookie
> o in un parametro, provo a cambiarlo.
