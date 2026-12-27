# Lab 02 — Bypass semplice della 2FA

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/authentication-session/02-2fa-simple-bypass.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Step `/login2` saltato chiedendo subito `/my-account` |
| **Strumento** | Burp Suite (Proxy / Repeater) / Browser |
| **Classe** | 2FA Simple Bypass (CWE-287, CWE-288) |

## 📌 Sintesi

Il server emetteva una sessione già valida subito dopo il primo step
(`POST /login`), senza verificare che l'utente avesse completato il
secondo fattore su `/login2`. Richiedendo direttamente
`GET /my-account?id=carlos` la 2FA veniva saltata del tutto.

## 🔍 Meccanismo e Attacco

- **Osservazione:** superato il primo login, il reindirizzamento verso
  `/login2` era solo un passaggio del flusso, non un blocco enforced
  sugli endpoint protetti.
- **Setup:** autenticazione al primo step (`POST /login`), poi navigazione
  o richiesta diretta verso `/my-account?id=carlos` saltando `/login2`.

~~~text
# 1. Login primo step (POST /login) -> sessione già emessa
# 2. Skip /login2 e richiesta diretta:
GET /my-account?id=carlos  -> accesso senza completare 2FA
~~~

- **Nota:** sui flussi multi-step verificare sempre ogni pagina protetta
  dopo il solo step 1, prima di assumere che la 2FA regga.

## 🔧 Root Cause & Fix

- **Causa:** la sessione veniva promossa a completamente autenticata
  prima della verifica 2FA, e gli endpoint interni non controllavano
  lo stato MFA della sessione.
- **Fix:** rilasciare la sessione autenticata (o il flag `mfa_verified`)
  solo dopo la validazione del secondo fattore e verificarlo su ogni
  route protetta.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei SaaS con MFA/SSO opzionale o step-up su azioni critiche, basta che
> una singola API o vista legacy dimentichi il check `mfa_verified` per
> aggirare l'intero secondo fattore.
