# Lab 02 — Funzionalità admin non protetta con URL imprevedibile

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/access-control/02-unpredictable-admin-url.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Percorso trovato analizzando HTML e JS client-side |
| **Strumento** | Burp Suite (HTTP history) / DevTools |
| **Classe** | Unpredictable Admin URL (CWE-284, CWE-200) |

## 📌 Sintesi

Il pannello admin usava un URL apparentemente casuale, ma il path
era inserito nel codice client-side (HTML/JS). Recuperato il
percorso da HTTP history o DevTools, ho eliminato `carlos`.

## 🔍 Meccanismo e Attacco

- **Osservazione:** nessuna direttiva utile in vista, ma la risposta
  HTML/JS conteneva il riferimento al path `/admin-...`.
- **Setup:** ispezione di codice sorgente e traffico in Burp HTTP
  history / DevTools, poi accesso diretto all'endpoint trovato.

~~~text
# Analisi sorgente HTML / JavaScript client-side
Match trovato -> /admin-...
GET /admin-... -> 200 OK (pannello admin accessibile)
# Azione finale: eliminazione account carlos
~~~

- **Nota:** qualsiasi risorsa caricata dal browser è ispezionabile
  dall'utente; togliere sempre eventuali filtri su `js` in Burp.

## 🔧 Root Cause & Fix

- **Causa:** security through obscurity tramite URL casuale esposto
  al client senza verifica dei privilegi lato server.
- **Fix:** proteggere le route privilegiate con AuthZ lato server e
  non includere path o flag admin nei bundle distribuiti al client.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei SaaS con SPA moderne, i bundle `.js` pubblici espongono spesso
> rotte admin, feature flag e endpoint deprecati che diventano
> vulnerabilità reali appena manca il controllo ruolo sul backend.
