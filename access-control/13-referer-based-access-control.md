# Lab 13 — Controllo d'accesso basato sul Referer

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/access-control/13-referer-based-access-control.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **2 min** |
| **Note sessione** | Riusata simmetria `downgrade` -> `upgrade` su `GET` dal Lab 12 |
| **Strumento** | Burp Suite (Proxy, Repeater) |
| **Classe** | Referer-Based Access Control (CWE-284, CWE-293) |

## 📌 Sintesi

Il controllo d'accesso si affidava all'header HTTP `Referer` anziché
verificare i permessi lato server. Intercettando il `downgrade` in
`GET` dal flusso admin e sostituendo `downgrade` con `upgrade` in
Repeater con la sessione di `wiener`, ho promosso l'account ad admin.

## 🔍 Meccanismo e Attacco

- **Osservazione:** applicando la simmetria del Lab 12, il downgrade
  eseguito dal flusso amministrativo passava da una chiamata `GET`.
- **Setup:** catturata la richiesta `GET` di downgrade in Repeater e
  cambiato il parametro da `downgrade` a `upgrade` usando la sessione
  dell'utente standard `wiener`.

~~~text
# 1. Mappata azione inversa (downgrade) dal flusso admin -> metodo GET
# 2. Replay in Repeater con sessione wiener
downgrade  ->  upgrade  (account promosso ad administrator)
~~~

- **Nota:** osservare le azioni inverse mette subito in luce metodi
  insoliti (`GET`) e controlli basati solo sulla provenienza del flusso.

## 🔧 Root Cause & Fix

- **Causa:** autorizzazione legata all'header `Referer` o al percorso
  di navigazione atteso, entrambi falsificabili lato client.
- **Fix:** ignorare `Referer` per decisioni di sicurezza e verificare
  sempre autenticazione e ruolo autorevole lato server sull'azione.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei pannelli interni e negli endpoint amministrativi legacy, controlli
> su `Referer` o sulla sola UI lasciano passare richieste dirette appena
> si replica la chiamata inversa. Tempo bonus utile per approfondire i
> meccanismi sottostanti.
