# Lab 01 — Eccessiva fiducia nei controlli lato client

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Business%20Logic-0d9488?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/business-logic/01-excessive-trust-in-client-side-controls.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | **50 s** |
| **Note sessione** | Parametro `price` esposto in chiaro nel `POST /cart` |
| **Strumento** | Burp Suite (Proxy, Repeater) |
| **Classe** | Client-Side Price Tampering (CWE-602, CWE-472) |

## 📌 Sintesi

Aggiungendo la giacca al carrello, il form `POST /cart` trasmetteva
direttamente il parametro `price` dal client senza validazione lato
server. Impostando `price=1` in Burp Repeater (`302 Found` su
`/product?productId=1`), il prodotto è entrato nel carrello a un
centesimo (`$0,01`) permettendo di chiudere l'ordine.

## 🔍 Meccanismo e Attacco

- **Osservazione:** intercettando l'aggiunta al carrello della giacca
  (`productId=1`), nel body `application/x-www-form-urlencoded`
  spiccava il campo `price` controllato dal browser (valore originale
  in centesimi per la giacca: `133700`, ossia `$1.337,00`).
- **Setup:** richiesta inviata in Repeater modificando solo il
  parametro `price=1` (lasciando invariati `productId=1`,
  `redir=PRODUCT` e `quantity=1`), poi completamento dell'ordine dal
  carrello.

~~~text
POST /cart HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<session-cookie>
Content-Type: application/x-www-form-urlencoded
Content-Length: 44

productId=1&redir=PRODUCT&quantity=1&price=1

# Risposta: HTTP/2 302 Found
# Location: /product?productId=1
~~~

- **Nota:** il server ha accettato `price=1` senza confrontarlo con il
  listino interno. Usare sempre `1` (positivo minimo) al primo test
  prima di provare `0` o valori negativi.

## 🔧 Root Cause & Fix

- **Causa:** il back-end si fida di un valore critico (`price`) inviato
  dal client nei parametri del form invece di leggerlo dal database.
- **Fix:** accettare dal client solo `productId` e `quantity` (interi
  positivi validati) e ricavare il prezzo autorevole esclusivamente
  lato server al momento dell'aggiunta al carrello e del checkout.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei flussi di upgrade piano, acquisto add-on, preventivi o carrelli
> e-commerce B2B, verificare sempre se la `POST` iniziale invia campi
> come `price`, `amount`, `unit_cost`, `currency` o `tier_price`: anche
> se `hidden` nel DOM, possono alterare il totale fatturato.
