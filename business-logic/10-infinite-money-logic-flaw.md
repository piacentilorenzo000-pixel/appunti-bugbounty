# Lab 10 — Vulnerabilità logica di denaro infinito

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Business Logic](../assets/badges/Category-business-logic.svg)
![Difficulty: Practitioner](../assets/badges/Difficulty-Practitioner.svg)

**Italiano** · [English](../en/business-logic/10-infinite-money-logic-flaw.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | 5 min (idea in 30 s; rallentato da Intruder Community) |
| **Note sessione** | Coupon `SIGNUP30` riutilizzabile su gift card; 91 codici in Intruder |
| **Strumento** | Burp Suite Community (Intruder — Sniper) |
| **Classe** | Business Logic Flaw / Credit Cycle Abuse (CWE-840) |

## Sintesi

Il coupon `SIGNUP30` (30% di sconto) si poteva usare a ogni ordine, anche
sulle gift card. Le compravo scontate e le riscattavo a prezzo pieno con
Burp Intruder, finché il credito non è bastato per la `Lightweight "l33t"
Leather Jacket` (totale `$935.90` con `SIGNUP30`, `-$401.10`).

## Meccanismo e Attacco

- **Osservazione:** `SIGNUP30` non era monouso, e la gift card scontata valeva comunque il
  prezzo pieno quando la riscattavo.
- **Setup:** ho comprato più volte gift card da `$10` con `SIGNUP30`, ho raccolto i
  codici e li ho mandati con Intruder (*Sniper*, *Simple list*, 91 payload)
  a `POST /gift-card` fino ad avere abbastanza credito.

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

## Prevenzione e Note VDP

- Non far usare gli sconti sulle gift card, permettere il coupon di
  registrazione una volta sola per account e controllare che il credito dato
  corrisponda a quello pagato.
