# Lab 05 — Enumerazione username tramite tempi di risposta

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/authentication-session/05-username-enumeration-response-timing.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **6 min** |
| **Note sessione** | Bypass IP via `X-Forwarded-For` + delay anomalo in ms |
| **Strumento** | Burp Suite (Intruder — Pitchfork, Repeater) |
| **Classe** | Username Enumeration via Response Timing (CWE-208, CWE-204) |

## 📌 Sintesi

Il blocco IP leggeva il primo indirizzo di `X-Forwarded-For`. Ruotando
l'ultimo ottetto dell'IP con **Pitchfork** ho isolato lo username dal
picco di latenza (ms superiori alla baseline), poi ho ripetuto
**Pitchfork** sulle password fino al `302` / `Length` diversa.

## 🔍 Meccanismo e Attacco

- **Osservazione:** l'header `X-Forwarded-For` azzerava il rate limit
  per IP; gli utenti esistenti mostravano tempi di risposta più alti.
- **Setup:** doppio attacco `Pitchfork`:
  - Fase 1 (user enum): Set 1 = `Numbers` (1–N), Set 2 = wordlist user.
  - Fase 2 (pass brute): Set 1 = `Numbers` (1–N), Set 2 = wordlist pass.

~~~text
POST /login HTTP/1.1
Host: <TARGET_IN_SCOPE>
X-Forwarded-For: 192.0.2.§1§
Content-Type: application/x-www-form-urlencoded

username=§user§&password=§pass§
~~~

- **Nota:** anti-jitter in Repeater (3 invii o password lunga). Oltre
  254 tentativi ruotare il 3° ottetto o usare uno script Python stdlib.

## 🔧 Root Cause & Fix

- **Causa:** verifica/hashing della password eseguiti solo per account
  esistenti (side-channel temporale) e rate limit legato all'header
  `X-Forwarded-For` controllabile dal client.
- **Fix:** flussi di autenticazione constant-time (hash fittizio se
  utente assente) e IP estratto solo da proxy trusted.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Su target reali dietro load balancer o proxy, se il backend legge l'IP
> più a sinistra (`split(',')[0]`) in `X-Forwarded-For` è facile
> eludere i blocchi IP e condurre enumerazione via timing.
