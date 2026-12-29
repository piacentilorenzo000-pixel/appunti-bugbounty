# Lab 01 — Enumerazione username tramite risposte diverse

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../assets/badges/Category-authentication-session.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/authentication-session/01-username-enumeration-different-responses.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Enumerazione diretta da messaggio di errore distinto |
| **Strumento** | Burp Suite (Intruder — Sniper) |
| **Classe** | Username Enumeration via Different Responses (CWE-204) |

## Sintesi

Su `POST /login` il messaggio cambiava: `Invalid username` se l'utente non
esisteva, `Incorrect password` se esisteva. Trovato lo username, ho provato
la lista delle password con **Sniper**.

## Meccanismo e Attacco

- **Osservazione:** dal testo dell'errore si capiva se lo username esisteva oppure no.
- **Setup:** `Sniper` in Intruder, prima su `username` e poi su `password` con l'utente
  trovato.

~~~text
POST /login
# Fase 1: fuzz username -> Invalid username vs Incorrect password
# Fase 2: username=<VALID_USER>&password=<FUZZ_LIST> (Sniper)
~~~

- **Nota:** ordinando per `Length` o usando `Grep - Match` sul messaggio di errore, il
  risultato diverso si vede subito.

## Root Cause & Fix

- **Causa:** il login rispondeva in modo diverso a seconda che lo username fosse
  registrato o no.
- **Fix:** dare lo stesso messaggio in tutti e due i casi (es. credenziali non
  valide) e mettere un limite ai tentativi.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Se login e reset danno errori diversi, si può scoprire quali email
> aziendali esistono davvero, e poi usarle per il credential stuffing o il
> phishing.
