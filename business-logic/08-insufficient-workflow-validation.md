# Lab 08 — Validazione insufficiente del flusso di lavoro

![Status](https://img.shields.io/badge/Status-Solved-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Business%20Logic-0d9488?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/business-logic/08-insufficient-workflow-validation.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | ~4 min |
| **Note sessione** | Checkout legato alla sessione; sostituito articolo nel carrello |
| **Strumento** | Burp Suite (Repeater) |
| **Classe** | Logic Flaw / CWE-841 |

## 📌 Sintesi

Il flusso di acquisto non lega l'autorizzazione di spesa allo stato
effettivo del carrello al momento della conferma: completando prima un
ordine entro il budget e poi sostituendo nel carrello l'articolo con
`Lightweight "l33t" Leather Jacket`, la conferma finale accetta il
nuovo contenuto sul lato sessione.

## 🔍 Meccanismo e Attacco

- **Osservazione:** il checkout e il carrello condividono la stessa
  sessione senza ri-verificare il totale contro il credito residuo.
- **Setup:** acquisto iniziale di un articolo nel budget, analisi del
  flusso `POST /cart/checkout` e invio a Repeater della `GET
  /cart/order-confirmation` che segue, sostituzione del prodotto nel
  carrello con la giacca e conferma finale.

```http
GET /cart/order-confirmation HTTP/2
Host: <lab-id>.web-security-academy.net

# Flusso:
# 1. Aggiungi e acquista un articolo entro il budget
# 2. Sostituisci il carrello con Lightweight "l33t" Leather Jacket
# 3. Reinvia GET /cart/order-confirmation sulla stessa sessione
```

## 🔧 Prevenzione e Note VDP

- Ricalcolare e verificare credito, prezzo e integrità del carrello in
  modo atomico sul server immediatamente prima della conferma ordine.
