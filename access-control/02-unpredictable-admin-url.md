# Lab 02 — Funzionalità admin non protetta con URL imprevedibile

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/access-control/02-unpredictable-admin-url.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Percorso trovato analizzando HTML e JS client-side |
| **Strumento** | Burp Suite (HTTP history) / DevTools |
| **Classe** | Unpredictable Admin URL (CWE-284, CWE-200) |

## Sintesi

L'URL del pannello admin sembrava casuale, ma era scritto nel codice HTML/JS
della pagina. L'ho trovato e ho eliminato `carlos`.

## Meccanismo e Attacco

- **Osservazione:** a prima vista non c'era niente di utile, ma nella risposta HTML/JS
  compariva il percorso `/admin-...`.
- **Setup:** Analizzato HTML e JS (HTTP history / DevTools), trovato percorso
  `/admin-...` e eliminato `carlos`.

~~~text
# Analisi sorgente HTML / JavaScript client-side
Match trovato -> /admin-...
GET /admin-... -> 200 OK (pannello admin accessibile)
# Azione finale: eliminazione account carlos
~~~

- **Nota:** Il codice client-side è leggibile; un URL casuale non sostituisce il
  controllo permessi lato server. In Burp conviene togliere il filtro su
  `js`, se è attivo.

## Root Cause & Fix

- **Causa:** il pannello era protetto solo da un URL difficile da indovinare, che però
  finiva nel codice mandato al browser.
- **Fix:** controllare i permessi lato server sulle pagine admin e non mettere
  percorsi o flag admin nel codice che arriva al client.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei SaaS i file `.js` sono pubblici e spesso ci si trovano pagine admin,
> feature flag e vecchi endpoint. Diventano un problema vero quando il
> backend non controlla il ruolo.
