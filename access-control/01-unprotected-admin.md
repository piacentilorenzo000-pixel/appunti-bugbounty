# Lab 01 — Funzionalità admin non protetta

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/access-control/01-unprotected-admin.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | URL admin esposto in `/robots.txt` |
| **Strumento** | Browser |
| **Classe** | Unprotected Admin Functionality (CWE-284, CWE-425) |

## 📌 Sintesi

Il pannello di amministrazione era accessibile senza autenticazione
né verifica del ruolo: il percorso compariva in chiaro dentro
`/robots.txt` e consentiva di eliminare `carlos`.

## 🔍 Meccanismo e Attacco

- **Osservazione:** `/robots.txt` elencava una direttiva `Disallow`
  verso il percorso del pannello admin.
- **Setup:** apertura diretta del path indicato da `Disallow` e
  rimozione dell'utente target.

~~~text
GET /robots.txt               -> Disallow: /administrator-panel-...
GET /administrator-panel-...  -> 200 OK (pannello admin aperto)
# Azione finale: eliminazione account carlos
~~~

- **Nota:** i file pensati per i crawler non nascondono mai gli
  endpoint; sono leggibili da chiunque.

## 🔧 Root Cause & Fix

- **Causa:** assenza di controllo di autorizzazione lato server sul
  pannello admin, affidato al solo oscuramento tramite `/robots.txt`.
- **Fix:** verificare autenticazione e ruolo admin lato server su
  ogni route sensibile; non elencare path privati in `/robots.txt`.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei SaaS multi-tenant, route interne o di supporto lasciate esposte
> in `/robots.txt`, sitemap o configurazioni pubbliche diventano
> subito bersagli di forced browsing se manca un middleware AuthZ
> centralizzato.
