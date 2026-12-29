# Lab 11 — Controllo d'accesso basato sul metodo aggirabile

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../assets/badges/Category-access-control.svg)
![Difficulty: Practitioner](../assets/badges/Difficulty-Practitioner.svg)

**Italiano** · [English](../en/access-control/11-method-based-access-control.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Cookie admin rimasto in Repeater dopo logout; bias `POST`/`PUT` |
| **Strumento** | Burp Suite (Repeater) |
| **Classe** | Method-Based Access Control Bypass (CWE-284, CWE-650) |

## Sintesi

Su `/admin-roles` il server bloccava solo il `POST` (`401 Unauthorized`), ma
la stessa azione passava anche in `GET`. Così ho promosso `wiener` usando la
sessione di `carlos`.

## Meccanismo e Attacco

- **Osservazione:** da `administrator:admin` la promozione mandava `POST /admin-roles` con
  `username=...&action=upgrade`. Con il cookie di `carlos:montoya` lo stesso
  `POST` dava `401`.
- **Setup:** in Repeater, clic destro e `Change request method` (`POST` -> `GET`): i
  parametri passano nella query string, con il cookie attivo di `carlos`.

~~~text
# Baseline POST con cookie carlos -> 401 Unauthorized
# Bypass via cambio metodo (query string)
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<cookie-attivo-di-carlos>
~~~

- **Nota:** Avevo inquadrato subito l'idea giusta — passare da `POST` a `GET`
  spostando i parametri nella *query string* — e la richiesta era scritta in
  modo corretto, eppure continuavo a ricevere `401 Unauthorized`. Guardando
  la soluzione ho capito che tutta la logica era esatta e che mi ero
  bloccato solo per una svista operativa: dopo aver fatto logout da
  `administrator` per entrare come `carlos`, nella tab di Repeater era
  rimasto il vecchio cookie dell'amministratore ormai invalidato dal server
  (infatti nella risposta arrivava ogni volta un nuovo header `Set-Cookie`).
  Appena ho incollato il cookie attivo di `carlos`, la richiesta è andata a
  buon fine al primo colpo.

## Root Cause & Fix

- **Causa:** il permesso era controllato solo sul `POST`, ma il codice dietro era
  *parameter-agnostic*: leggeva i parametri anche da una `GET` e faceva la
  stessa cosa.
- **Fix:** controllare i permessi sull'azione, con qualsiasi metodo HTTP, e
  disattivare i metodi che non servono.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Quando un'azione è bloccata in `POST`, la riprovo in `GET`, `PUT` e
> `PATCH` con un account normale. Prima però controllo di avere il cookie
> giusto in Repeater.
