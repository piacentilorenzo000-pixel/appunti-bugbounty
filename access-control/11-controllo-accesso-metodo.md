# Lab 11 — Controllo d'accesso basato sul metodo aggirabile

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/access-control/11-method-based-access-control.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Cookie admin rimasto in Repeater dopo logout; bias `POST`/`PUT` |
| **Strumento** | Burp Suite (Repeater) |
| **Classe** | Method-Based Access Control Bypass (CWE-284, CWE-650) |

## 📌 Sintesi

Il controllo d'accesso su `/admin-roles` bloccava solo il metodo
`POST` (`401 Unauthorized`), ma il controller accettava gli stessi
parametri anche via `GET` nella query string. Convertendo la chiamata
in Repeater ho promosso `wiener` con la sessione di `carlos`.

## 🔍 Meccanismo e Attacco

- **Osservazione:** loggando come `administrator:admin`, l'upgrade
  inviava `POST /admin-roles` con `username=...&action=upgrade`.
  Con il cookie attivo di `carlos:montoya` il `POST` dava `401`.
- **Setup:** in Repeater `Change request method` (`POST` -> `GET`)
  spostando i parametri nella query string con il cookie di `carlos`.

~~~text
# Baseline POST con cookie carlos -> 401 Unauthorized
# Bypass via cambio metodo (query string)
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<cookie-attivo-di-carlos>
~~~

- **Nota:** dopo ogni cambio account controllare sempre `Cookie` in
  Repeater (il vecchio cookie invalidato restituiva `Set-Cookie` ad
  ogni risposta) prima di dubitare del payload.

## 🔧 Root Cause & Fix

- **Causa:** regola AuthZ vincolata alla coppia `(endpoint, verbo)`
  che bloccava solo `POST`, su controller *parameter-agnostic* attivo
  anche su `GET`.
- **Fix:** verificare i permessi a livello di funzione/risorsa per
  ogni metodo HTTP e disabilitare esplicitamente i verbi non usati.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei controller *parameter-agnostic* e nelle API legacy dietro WAF/proxy,
> testare sempre `GET` (oltre a `PUT`/`PATCH`) sugli endpoint mutativi
> con un account standard, dopo aver verificato la sessione in Repeater.
