# Lab 03 — Logica difettosa nel reset della password

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../assets/badges/Category-authentication-session.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/authentication-session/03-password-reset-broken-logic.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Token non legato all'utente; sovrascritto `username` in POST |
| **Strumento** | Burp Suite (Proxy / Repeater) |
| **Classe** | Password Reset Broken Logic (CWE-640, CWE-287) |

## Sintesi

In `POST /forgot-password` il token (`temp-forgot-password-token`) non era
legato all'utente che l'aveva chiesto. Ho usato un token mio, ho scritto
`username=carlos` e gli ho cambiato la password.

## Meccanismo e Attacco

- **Osservazione:** la richiesta finale del reset mandava nel body sia il token sia lo
  `username`.
- **Setup:** ho chiesto un reset per il mio account, ho mandato `POST /forgot-password`
  in Repeater e ho cambiato solo `username` in `carlos`.

~~~text
POST /forgot-password
temp-forgot-password-token=<TOKEN>&username=carlos&new-password-1=peter&new-password-2=peter
~~~

- **Nota:** con i token temporanei (reset, inviti, conferma email) va sempre
  controllato se sono davvero legati a un utente.

## Root Cause & Fix

- **Causa:** il server non guardava di chi fosse `temp-forgot-password-token` e
  cambiava la password dello `username` scritto nella richiesta.
- **Fix:** ricavare l'utente dal token salvato sul server (casuale, monouso e con
  scadenza breve) e ignorare lo username che arriva dal client.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Se un reset, un cambio email o un invito manda `user_id`, `email` o
> `org_id` insieme al token, provo a cambiarli: può essere un account
> takeover, anche tra tenant diversi.
