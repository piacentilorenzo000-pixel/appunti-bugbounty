# Lab 06 — Protezione brute-force difettosa: blocco IP

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Authentication%20%26%20Session-d97706?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/authentication-session/06-broken-brute-force-ip-block.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/authentication-session.md)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **10 min** (2 min logica + 8 min Intruder lento) |
| **Note sessione** | Setup parallelo AI locale (Ollama `tutor` + `bizlogic`) |
| **Strumento** | Burp Suite (Intruder — Pitchfork) |
| **Classe** | Broken Brute-Force Protection / Counter Reset (CWE-307) |

## 📌 Sintesi

Il blocco anti brute-force basato su IP si azzerava alternando login
validi e tentativi errati. Individuata la logica (**2 min**), un
**Pitchfork** in Intruder (**8 min** per i limiti di Community Edition)
ha trovato la password di `carlos`.

## 🔍 Meccanismo e Attacco

- **Osservazione:** alternando credenziali valide (`wiener:peter`) ai
  tentativi errati, il blocco non scattava perché il login riuscito
  azzerava il contatore legato all'IP.
- **Setup:** attacco `Pitchfork` sequenziale inviando `wiener:peter`
  ogni due tentativi `carlos:<password>` della wordlist.

~~~text
# Pattern sequenziale (Pitchfork: set 1 = username, set 2 = password)
1. wiener : peter        # reset contatore
2. carlos : <pwd_1>
3. carlos : <pwd_2>
4. wiener : peter        # reset contatore
5. carlos : <pwd_3>
6. carlos : <pwd_4>
~~~

- **Nota:** 10 min netti di lab; durata complessiva della sessione
  allungata dal setup parallelo dell'AI locale.

## 🔧 Root Cause & Fix

- **Causa:** un login riuscito su un account arbitrario (`wiener`)
  azzera un contatore condiviso anche per tentativi verso altri utenti.
- **Fix:** tracciare i fallimenti per coppia `(account, IP)`, vietare
  reset cross-account, applicare backoff indipendente e MFA.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Su target reali cercare protezioni anti-abuse condivise per IP o tenant
> in cui una richiesta valida del proprio account azzera o allenta i
> limiti sulle azioni rivolte ad altri utenti o risorse.
