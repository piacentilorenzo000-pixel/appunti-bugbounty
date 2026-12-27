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

## 📌 Sintesi

Su `POST /login` l'applicazione restituiva due messaggi diversi tra
utente inesistente (`Invalid username`) e utente valido con password
errata (`Incorrect password`). Trovato lo username, ho completato il
lab testando la wordlist delle password in **Sniper**.

## 🔍 Meccanismo e Attacco

- **Osservazione:** il testo di errore distingueva nettamente se lo
  username esisteva oppure no nel database.
- **Setup:** attacco `Sniper` in Intruder prima sul parametro
  `username`, poi sul parametro `password` fissando l'utente valido.

~~~text
POST /login
# Fase 1: fuzz username -> Invalid username vs Incorrect password
# Fase 2: username=<VALID_USER>&password=<FUZZ_LIST> (Sniper)
~~~

- **Nota:** filtrare i risultati su `Length` o con `Grep - Match` sul
  messaggio di errore isola subito il valore anomalo.

## 🔧 Root Cause & Fix

- **Causa:** risposta di autenticazione asimmetrica che rivela se lo
  username richiesto è registrato.
- **Fix:** restituire un messaggio generico identico per entrambi i
  casi (es. credenziali non valide) e applicare rate limit e backoff.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei login e form di reset multi-tenant, errori distinti permettono di
> validare email aziendali reali prima di tentare credential stuffing o
> phishing mirato.
