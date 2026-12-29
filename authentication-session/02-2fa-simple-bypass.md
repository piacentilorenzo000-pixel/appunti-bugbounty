# Lab 02 — Bypass semplice della 2FA

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../assets/badges/Category-authentication-session.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/authentication-session/02-2fa-simple-bypass.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Step `/login2` saltato chiedendo subito `/my-account` |
| **Strumento** | Burp Suite (Proxy / Repeater) / Browser |
| **Classe** | 2FA Simple Bypass (CWE-287, CWE-288) |

## Sintesi

Dopo il primo passaggio (`POST /login`) ero già dentro. Il server non
controllava che avessi messo il codice su `/login2`, quindi con `GET
/my-account?id=carlos` la 2FA si saltava.

## Meccanismo e Attacco

- **Osservazione:** dopo il primo login il sito mandava a `/login2`, ma era solo un redirect:
  le altre pagine si aprivano lo stesso.
- **Setup:** ho fatto il primo passaggio (`POST /login`) e poi ho aperto direttamente
  `/my-account?id=carlos`, senza passare da `/login2`.

~~~text
# 1. Login primo step (POST /login) -> sessione già emessa
# 2. Skip /login2 e richiesta diretta:
GET /my-account?id=carlos  -> accesso senza completare 2FA
~~~

- **Nota:** quando il login ha più passaggi, dopo il primo provo ad aprire le pagine
  protette prima di dire che la 2FA funziona.

## Root Cause & Fix

- **Causa:** la sessione era già valida prima del codice 2FA e le pagine interne non
  controllavano se era stato inserito.
- **Fix:** dare la sessione completa (o il flag `mfa_verified`) solo dopo il codice,
  e controllarla su ogni pagina protetta.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Basta una sola API o una vecchia pagina che non controlla `mfa_verified` e
> la 2FA non serve più. Per questo vanno provate una per una.
