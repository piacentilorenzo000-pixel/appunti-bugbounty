# Lab 03 — Ruolo utente controllato tramite parametro

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/access-control/03-user-role-request-parameter.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Escalation modificando `Admin=false` in `Admin=true` |
| **Strumento** | Burp Suite (Repeater) |
| **Classe** | Client-Controlled Role Flag (CWE-284, CWE-472) |

## 📌 Sintesi

Dopo il login come `wiener:peter`, l'applicazione inviava un flag
di ruolo modificabile dal client (`Admin=false`). Portandolo a
`Admin=true` in Burp Repeater ho aperto `/admin` ed eliminato
`carlos`.

## 🔍 Meccanismo e Attacco

- **Osservazione:** la richiesta autenticata trasportava il flag
  `Admin=false` controllabile liberamente dall'utente.
- **Setup:** richiesta inviata a Burp Repeater, sostituzione del
  parametro di ruolo e accesso a `/admin`.

~~~text
# Baseline con credenziali wiener:peter
Admin=false  -> accesso standard (/admin bloccato)
# Modifica lato client in Repeater
Admin=true   -> accesso /admin concesso
# Azione finale: eliminazione account carlos
~~~

- **Nota:** mai dare per scontato che un flag inviato dal browser
  sia firmato o verificato sul server.

## 🔧 Root Cause & Fix

- **Causa:** il server leggeva il livello di privilegio da un dato
  fornito dal client invece che dallo stato autorevole di sessione.
- **Fix:** derivare sempre ruoli e permessi lato server dalla
  sessione/DB; ignorare o rigettare flag di ruolo dal client.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei portali multi-tenant, cookie o parametri tipo `isAdmin`, `role`
> o `tier` non firmati aprono privilege escalation immediate e bypass
> di limiti di piano su interi workspace.
