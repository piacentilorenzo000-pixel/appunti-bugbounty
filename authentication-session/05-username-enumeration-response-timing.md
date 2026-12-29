# Lab 05 — Enumerazione username tramite tempi di risposta

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../assets/badges/Category-authentication-session.svg)
![Difficulty: Practitioner](../assets/badges/Difficulty-Practitioner.svg)

**Italiano** · [English](../en/authentication-session/05-username-enumeration-response-timing.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **6 min** |
| **Note sessione** | Bypass IP via `X-Forwarded-For` + delay anomalo in ms |
| **Strumento** | Burp Suite (Intruder — Pitchfork, Repeater) |
| **Classe** | Username Enumeration via Response Timing (CWE-208, CWE-204) |

## Sintesi

Il blocco IP leggeva il primo indirizzo di `X-Forwarded-For`, quindi bastava
cambiarlo a ogni tentativo. Con **Pitchfork** ho trovato lo username dal
tempo di risposta più alto, poi ho rifatto **Pitchfork** sulle password fino
al `302` / `Length` diversa.

## Meccanismo e Attacco

- **Osservazione:** cambiando `X-Forwarded-For` il limite per IP ripartiva da zero, e con gli
  utenti esistenti la risposta era più lenta.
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

- **Nota:** conferma il picco in Repeater (3 invii o password lunga). Oltre 254
  tentativi ruota il 3° ottetto o usa Python stdlib.

## Root Cause & Fix

- **Causa:** la password veniva controllata solo se l'utente esisteva, e quel tempo in
  più si vedeva. In più il limite usava `X-Forwarded-For`, che può scrivere
  chiunque.
- **Fix:** far durare il login lo stesso tempo anche se l'utente non esiste (con un
  hash finto) e prendere l'IP solo da proxy fidati.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Su target reali funziona se il server legge l'IP a sinistra
> (`split(',')[0]`) in `X-Forwarded-For`. In quel caso il blocco IP non
> serve a molto.
