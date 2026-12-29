# Lab 06 — Protezione brute-force difettosa: blocco IP

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Authentication & Session](../assets/badges/Category-authentication-session.svg)
![Difficulty: Practitioner](../assets/badges/Difficulty-Practitioner.svg)

**Italiano** · [English](../en/authentication-session/06-broken-brute-force-ip-block.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **10 min** (2 min logica + 8 min Intruder lento) |
| **Note sessione** | Setup parallelo AI locale (Ollama `tutor` + `bizlogic`) |
| **Strumento** | Burp Suite (Intruder — Pitchfork) |
| **Classe** | Broken Brute-Force Protection / Counter Reset (CWE-307) |

## Sintesi

Il blocco per IP si azzerava ogni volta che facevo un login valido. Capito
questo (**2 min**), ho usato **Pitchfork** in Intruder (**8 min**, la
Community Edition è lenta) e ho trovato la password di `carlos`.

## Meccanismo e Attacco

- **Osservazione:** alternando il login giusto (`wiener:peter`) a quelli sbagliati il blocco
  non scattava, perché il login valido azzera il contatore legato all'IP.
- **Setup:** `Pitchfork` in sequenza, con `wiener:peter` ogni due tentativi
  `carlos:<password>` presi dalla wordlist.

~~~text
# Pattern sequenziale (Pitchfork: set 1 = username, set 2 = password)
1. wiener : peter        # reset contatore
2. carlos : <pwd_1>
3. carlos : <pwd_2>
4. wiener : peter        # reset contatore
5. carlos : <pwd_3>
6. carlos : <pwd_4>
~~~

- **Nota:** 10 minuti netti di lab (2 min di analisi + 8 min di attesa su Intruder).
  Durata complessiva della sessione allungata dal setup parallelo dell'AI
  locale.

## Root Cause & Fix

- **Causa:** entrare con il mio account (`wiener`) azzerava anche il conto dei
  tentativi fatti su altri utenti.
- **Fix:** contare gli errori per coppia `(account, IP)`, non azzerarli quando entra
  un altro account, e aggiungere la MFA.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Su target reali cerco limiti condivisi per IP o tenant: se una richiesta
> valida del mio account li azzera, posso continuare a provare su un altro
> utente.
