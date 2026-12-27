# Lab 10 — Vulnerabilità logica di denaro infinito

![Status](https://img.shields.io/badge/Status-Solved-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Business%20Logic-0d9488?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/business-logic/10-infinite-money-logic-flaw.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | 5 min (idea in 30 s; rallentato da Intruder Community) |
| **Note sessione** | Coupon `SIGNUP30` riutilizzabile su gift card; 91 codici in Intruder |
| **Strumento** | Burp Suite Community (Intruder — Sniper) |
| **Classe** | Business Logic Flaw / Credit Cycle Abuse (CWE-840) |

## 📌 Sintesi

Il coupon di benvenuto `SIGNUP30` (30% di sconto) è riutilizzabile su
ogni ordine e si applica anche all'acquisto delle gift card. Comprando
gift card scontate e riscattandole al valore nominale pieno tramite
Burp Intruder, il credito sale fino a coprire `Lightweight "l33t"
Leather Jacket` (totale `$935.90` con `SIGNUP30`, `-$401.10`).

## 🔍 Meccanismo e Attacco

- **Osservazione:** il codice `SIGNUP30` non è monouso e riduce il
  prezzo delle gift card pur mantenendone intatto il valore al riscatto.
- **Setup:** acquisto ciclico di gift card con sconto `SIGNUP30`,
  raccolta dei codici e invio in Burp Intruder (attacco *Sniper*,
  *Simple list*, 91 payload) verso `POST /gift-card` fino a raggiungere
  il credito necessario per l'ordine finale.

```http
POST /gift-card HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<session-cookie>
Content-Type: application/x-www-form-urlencoded

csrf=<csrf-token>&gift-card=<gift-card-code>

# Flusso:
# 1. Acquista gift card applicando il coupon SIGNUP30
# 2. Carica la lista dei codici in Intruder (Sniper -> Simple list)
# 3. Riscatta fino a coprire $935.90 ($1337.00 - $401.10 SIGNUP30)
```

## 🔧 Prevenzione e Note VDP

- Escludere le gift card dagli sconti promozionali, legare i coupon di
  registrazione a un solo utilizzo per account e verificare la
  coerenza tra importo pagato e valore accreditato sul ledger.
