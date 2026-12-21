# Lab 06 — Protezione brute-force difettosa: blocco IP

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-0969da?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-f59e0b?style=flat-square)

| Campo | Dettaglio |
| --- | --- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **10 min** (2 min logica + 8 min Burp Intruder lento) |
| **Note sessione** | Tempo extra impiegato in parallelo per setup AI locale (Ollama `tutor` + `bizlogic`) |
| **Strumento** | Burp Suite Intruder (**Pitchfork**) |
| **Classe** | Broken Brute-Force Protection / Counter Reset Logic Flaw (CWE-307) |

---

## Sintesi
Il blocco anti brute-force basato su IP si azzerava alternando login validi e tentativi errati. Individuata la logica fallata (**2 min**), è bastato un attacco **Pitchfork** in Burp Intruder (**8 min** per la lentezza di Community Edition) per ottenere la password di `carlos`.

## Meccanismo e Attacco
* **Osservazione chiave:** alternando credenziali corrette (`wiener:peter`) e tentativi sbagliati, la protezione anti brute-force non scatta perché il login valido azzera il contatore legato all'IP.
* **Setup Intruder (`Pitchfork`):** invio sequenziale di `wiener:peter` **ogni due tentativi** `carlos:<password>` presi dalla wordlist.

~~~text
# Pattern sequenziale (Pitchfork: set 1 = username, set 2 = password)
1. wiener : peter        # reset contatore
2. carlos : <pwd_1>
3. carlos : <pwd_2>
4. wiener : peter        # reset contatore
5. carlos : <pwd_3>
6. carlos : <pwd_4>
...
~~~

## Root Cause & Fix
* **Causa:** un login riuscito su un account arbitrario (`wiener`) azzera un contatore condiviso con i tentativi verso altri utenti (`carlos`).
* **Fix:** tracciare i tentativi falliti per coppia `(account, IP)`, vietare reset globali cross-account, applicare rate limiting / backoff indipendente e MFA.

## Riflesso su SaaS B2B
Su target reali cerca protezioni anti-abuse condivise per IP o tenant in cui una richiesta valida del proprio account azzera o allenta i limiti sulle azioni dirette a un altro utente o risorsa.

> **Bilancio:** 10 minuti netti di lab (2 min di analisi + 8 min di attesa su Intruder). Durata complessiva della sessione allungata dal setup parallelo dell'AI locale.
