# Lab 05 — User ID controllato tramite parametro

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/access-control/05-user-id-controlled-by-request-parameter.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | ~7 min 40 s |
| **Note sessione** | Individuato subito vedendo il nome utente dentro `id` |
| **Strumento** | Burp Suite (Proxy / Repeater) |
| **Classe** | IDOR / Broken Access Control (CWE-284, CWE-639) |

## 📌 Sintesi

La pagina account identificava l'utente tramite il parametro `id` nella
richiesta senza controllare il proprietario della sessione. Cambiandolo
da `wiener` a `carlos` ho letto la sua API key e chiuso il lab.

## 🔍 Meccanismo e Attacco

- **Osservazione:** loggandomi con `wiener:peter`, l'endpoint account
  usava lo username in chiaro come valore del parametro `id`.
- **Setup:** sostituzione di `id=wiener` con `id=carlos` nella richiesta
  verso l'account ed estrazione dell'API key dalla risposta.

~~~text
# Baseline autenticata come wiener:peter
id=wiener  -> dati profilo e API key di wiener
# Modifica riferimento oggetto
id=carlos  -> dati profilo e API key di carlos esposti
~~~

- **Nota:** controllare sempre se il backend incrocia il parametro
  ricevuto con l'identità associata al token di sessione.

## 🔧 Root Cause & Fix

- **Causa:** riferimento diretto all'oggetto utente (`id`) privo di
  verifica di proprietà rispetto alla sessione autenticata.
- **Fix:** derivare l'utente corrente dalla sessione lato server oppure
  verificare l'autorizzazione esplicita su ogni `id` richiesto.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei SaaS multi-tenant, parametri leggibili come `user_id`, `email` o
> `accountId` su endpoint di profilo/fatturazione vanno sempre testati tra
> due account distinti per rilevare accessi incrociati (BOLA/IDOR).
