# Lab 04 — Enumerazione username tramite risposte leggermente diverse

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/authentication-session/04-username-enumeration-subtly-different-responses.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Flusso corretto subito; grep mancava del punto finale |
| **Strumento** | Burp Suite (Intruder — Sniper) |
| **Classe** | Username Enumeration via Subtly Different Responses (CWE-204) |

## 📌 Sintesi

Su `POST /login` l'errore cambiava di un solo punto finale tra utente
inesistente (`Invalid username or password.`) e valido (`Invalid
username or password`). Rilevato il delta con `Grep - Extract/Match`
o `Length`, ho chiuso il lab con uno **Sniper** sulla password.

## 🔍 Meccanismo e Attacco

- **Osservazione:** il flusso era impostato bene fin dall'inizio; solo
  controllando i primi 5 step come indizio è emerso il punto finale
  omesso nel filtro grep.
- **Setup:** doppio attacco `Sniper` in Intruder: prima su `username`,
  poi su `password` fissando l'utente individuato fino al `302 Found`.

~~~text
POST /login
# Fase 1: Sniper su username
#   Invalid username or password.  -> utente inesistente
#   Invalid username or password   -> utente valido (senza punto)
# Fase 2: username=<VALID_USER>&password=<FUZZ_LIST> -> 302 Found
~~~

- **Nota:** in assenza di differenze evidenti, confrontare sempre la
  colonna `Length` e l'esatta punteggiatura delle risposte raw.

## 🔧 Root Cause & Fix

- **Causa:** asimmetria di un singolo carattere nel messaggio di errore
  che permette di distinguere se uno username esiste.
- **Fix:** restituire un messaggio identico byte-per-byte in entrambi
  i casi e abbinare rate limiting e backoff progressivo.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei login e reset multi-tenant anche uno spazio, un punto o un tag HTML
> diverso bastano a validare email aziendali reali prima di phishing o
> credential stuffing.
