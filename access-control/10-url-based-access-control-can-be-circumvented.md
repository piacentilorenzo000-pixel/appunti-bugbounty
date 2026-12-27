# Lab 10 — Controllo d'accesso basato su URL aggirabile

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/access-control/10-url-based-access-control-can-be-circumvented.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **6–8 min** (dopo studio teoria front/back-end) |
| **Note sessione** | Primo Practitioner: attenzione a query string fuori header |
| **Strumento** | Burp Suite (Repeater) |
| **Classe** | URL-Based Access Control Bypass (CWE-284, CWE-436) |

## 📌 Sintesi

Il front-end bloccava `/admin` leggendo la request line, ma il back-end
onorava l'header `X-Original-URL`. Inviando `GET /?username=carlos` con
`X-Original-URL: /admin/delete` in Repeater ho eliminato `carlos`.

## 🔍 Meccanismo e Attacco

- **Osservazione:** accesso diretto a `/admin` negato dal proxy, mentre
  `GET /` con `X-Original-URL: /admin` restituiva l'HTML del pannello
  admin e rivelava `/admin/delete?username=carlos`.
- **Setup:** separare il percorso dalla query string: parametri nella
  request line e solo path nell'header `X-Original-URL`.

~~~text
# 1. Verifica bypass lettura pannello admin
GET / HTTP/2
X-Original-URL: /admin                 -> HTML pannello admin

# 2. Azione finale (query string su request line)
GET /?username=carlos HTTP/2
X-Original-URL: /admin/delete          -> eliminazione carlos
~~~

- **Nota:** pulire gli header in Repeater (no virgolette o HTML residuo)
  e non mettere mai `?username=...` dentro `X-Original-URL`.

## 🔧 Root Cause & Fix

- **Causa:** controllo accessi delegato solo al proxy/front-end sulla
  request line, mentre il back-end accettava `X-Original-URL` da client
  non fidati per riscrivere il routing interno.
- **Fix:** applicare sempre l'AuthZ sul server applicativo (back-end) e
  far rimuovere/sovrascrivere dal reverse proxy header di routing
  interno come `X-Original-URL` e `X-Rewrite-URL`.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei SaaS dietro gateway/reverse proxy, discrepanze di routing e header
> di override (`X-Original-URL`, `X-Rewrite-URL`) aprono bypass di WAF e
> pannelli interni ogni volta che la policy vive solo sul layer edge.
