# Lab 07 — Enumerazione username tramite blocco account

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/authentication-session/07-username-enumeration-account-lock.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **10–15 min** (logica) + stanchezza setup |
| **Note sessione** | Setup Burp/Ollama in parallelo; `504` iniziale e mezza lista tagliata |
| **Strumento** | Burp Suite + **Turbo Intruder** (Jython 2.7) |
| **Classe** | Username Enumeration via Account Lock (CWE-204, CWE-307) |

---

## 📌 Sintesi

Il blocco account scattava dopo pochi errori solo sugli utenti esistenti. Anche a blocco attivo, la password corretta dava un `200 OK` diverso da errori e blocco. Con **Turbo Intruder** in sequenza (`table.add(req)`) ho trovato prima lo username valido e poi `666666`.

## 🔍 Meccanismo e Attacco

- **Osservazione:** tutti `Status 200`, ma `Words`, `Length` e `Anomaly` separavano 3 gruppi netti (`TTFB` non affidabile).
- **Setup:** `concurrentConnections=1`, `requestsPerConnection=100`, `pipeline=False`, `table.add(req)`. Prima 5 tentativi per username, poi `%s` su `password`.

```text
# Fase 1: username=%s (5 tentativi di fila per utente)
# Fase 2: password=%s su utente valido (Status 200)
0-2   123456, password, 12345678 -> 3389 B | 1862 parole (errore, Anomaly 12,314)
3-14  qwerty ... monkey          -> 3441 B | 1875 parole (blocco, Anomaly 543)
18    666666                     -> 3310 B | 1825 parole (valida, Anomaly 52,650)
```

- **Nota:** controllare `Retries: 0`, lista intera e scarti in `Words`/`Length`.

## 🔧 Root Cause & Fix

- **Causa:** lockout solo su utenti reali e check password attivo anche durante il blocco.
- **Fix:** risposte e lockout identici per utenti veri e finti, rate limit per `(account, IP)`, stop alla verifica finché il blocco è attivo, MFA.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei login multi-tenant, risposte asimmetriche a blocco attivo permettono di enumerare email aziendali e trovare password deboli senza redirect `302`. Meglio separare i setup pesanti dalle sessioni di lab.
