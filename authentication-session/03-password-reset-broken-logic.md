# Lab 03 — Logica difettosa nel reset della password

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/authentication-session/03-password-reset-broken-logic.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Token non legato all'utente; sovrascritto `username` in POST |
| **Strumento** | Burp Suite (Proxy / Repeater) |
| **Classe** | Password Reset Broken Logic (CWE-640, CWE-287) |

## 📌 Sintesi

Su `POST /forgot-password` il token di reset
(`temp-forgot-password-token`) non era associato al legittimo
proprietario lato server. Usando un token valido mio e sovrascrivendo
`username=carlos` nel body ho cambiato la password della vittima.

## 🔍 Meccanismo e Attacco

- **Osservazione:** il modulo di conferma reset accettava sia il token
  sia lo `username` in chiaro dentro il body `POST`.
- **Setup:** richiesto un token legittimo sul proprio account, poi
  inviata la `POST /forgot-password` in Repeater sostituendo solo il
  campo `username` con `carlos`.

~~~text
POST /forgot-password
temp-forgot-password-token=<TOKEN>&username=carlos&new-password-1=peter&new-password-2=peter
~~~

- **Nota:** verificare sempre se i token temporanei (reset, inviti,
  conferma email) vincolano davvero l'identità lato server.

## 🔧 Root Cause & Fix

- **Causa:** mancata associazione tra `temp-forgot-password-token` e
  account proprietario; il backend applicava il cambio allo `username`
  fornito dal client.
- **Fix:** derivare l'utente da aggiornare esclusivamente dal record
  server del token (casuale, monouso e a scadenza breve) e ignorare
  identificativi utente inviati dal client.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei flussi di reset password, cambio email o accettazione inviti B2B,
> accettare `user_id`/`email`/`org_id` insieme al token apre account
> takeover diretto e cross-tenant.
