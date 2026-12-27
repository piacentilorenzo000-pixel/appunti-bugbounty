# Lab 07 — User ID da parametro con data leakage nel redirect

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/access-control/07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | **8 min** (data: `2026-12-12`) |
| **Note sessione** | Ricognizione rapida da loggato e non loggato |
| **Strumento** | Burp Suite (Proxy, Repeater) |
| **Classe** | Broken Access Control / Data Leakage in Redirect (CWE-284, CWE-639) |

## 📌 Sintesi

L'applicazione bloccava l'accesso non autorizzato con un redirect HTTP,
ma includeva comunque i dati sensibili nel corpo della risposta prima
del reindirizzamento. Manipolando l'ID nel proxy ho letto i dati del
target.

## 🔍 Meccanismo e Attacco

- **Osservazione:** cambiando l'ID nell'URL, il browser seguiva il
  redirect ma il body della risposta HTTP grezza in Burp conteneva già
  i dati richiesti.
- **Setup:** ricognizione da loggato e non loggato, poi modifica del
  parametro ID verso l'utente target leggendo la risposta nel proxy
  senza seguire il redirect.

~~~text
# Richiesta con ID target intercettata in Burp (no follow redirect)
Risposta HTTP -> redirect, ma body valorizzato con i dati sensibili
~~~

- **Nota:** il browser nasconde il body dei redirect; ispezionare
  sempre la risposta HTTP completa in Burp Proxy o Repeater.

## 🔧 Root Cause & Fix

- **Causa:** esecuzione mancata di `exit`/interruzione dopo l'invio
  dell'header di redirect e assenza di controllo autorizzativo sui dati
  restituiti.
- **Fix:** terminare immediatamente l'esecuzione dopo il redirect e
  verificare i permessi lato server prima di leggere o inviare dati.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei portali multi-tenant e nelle API legacy, un `302` o un errore UI
> non esclude un leak reale: controllare sempre body e lunghezza della
> risposta raw (senza redirect) quando si testano ID altrui.
