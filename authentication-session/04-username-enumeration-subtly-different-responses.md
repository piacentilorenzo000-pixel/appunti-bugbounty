# Lab 04 — Enumerazione username tramite risposte leggermente diverse

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../assets/badges/Category-authentication-session.svg)
![Difficulty: Practitioner](../assets/badges/Difficulty-Practitioner.svg)

**Italiano** · [English](../en/authentication-session/04-username-enumeration-subtly-different-responses.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Flusso corretto subito; grep mancava del punto finale |
| **Strumento** | Burp Suite (Intruder — Sniper) |
| **Classe** | Username Enumeration via Subtly Different Responses (CWE-204) |

## Sintesi

Su `POST /login` i due errori erano quasi uguali: `Invalid username or
password.` se l'utente non esisteva, `Invalid username or password` senza
punto se esisteva. La differenza si vede con `Grep - Extract/Match` o
`Length`.

## Meccanismo e Attacco

- **Osservazione:** Avevo già capito e impostato il flusso corretto fin da subito — mi
  sembrava strano non vedere differenze. Controllando i primi 5 step come
  indizio ho scoperto il classico errore di battitura nel grep (non avevo
  messo il punto finale).
- **Setup:** Appena l'ho notato, mi è bastato tirare uno `Sniper` sulla `password`
  dello `username` trovato per chiudere il lab (`302 Found`).

~~~text
POST /login
# Fase 1: Sniper su username
#   Invalid username or password.  -> utente inesistente
#   Invalid username or password   -> utente valido (senza punto)
# Fase 2: username=<VALID_USER>&password=<FUZZ_LIST> -> 302 Found
~~~

- **Nota:** se le risposte sembrano uguali, guardare la colonna `Length` e la
  punteggiatura nella risposta raw.

## Root Cause & Fix

- **Causa:** un solo carattere di differenza nel messaggio bastava per capire se uno
  username esisteva.
- **Fix:** usare lo stesso identico messaggio in tutti e due i casi e mettere un
  limite ai tentativi.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Anche uno spazio, un punto o un tag HTML diverso basta per capire quali
> email aziendali esistono. Da lì si passa a phishing o credential stuffing.
