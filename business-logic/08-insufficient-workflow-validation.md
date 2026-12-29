# Lab 08 — Validazione insufficiente del flusso di lavoro

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Business Logic](../assets/badges/Category-business-logic.svg)
![Difficulty: Practitioner](../assets/badges/Difficulty-Practitioner.svg)

**Italiano** · [English](../en/business-logic/08-insufficient-workflow-validation.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | ~4 min |
| **Note sessione** | Checkout legato alla sessione; sostituito articolo nel carrello |
| **Strumento** | Burp Suite (Repeater) |
| **Classe** | Logic Flaw / CWE-841 |

## Sintesi

Il server non ricontrollava il carrello quando confermava l'ordine. Ho
comprato un articolo che potevo permettermi, poi ho messo nel carrello la
`Lightweight "l33t" Leather Jacket` e ho rimandato la conferma: è passata.

## Meccanismo e Attacco

- **Osservazione:** checkout e carrello usavano la stessa sessione, ma il totale non veniva
  riconfrontato con il credito rimasto.
- **Setup:** ho comprato un articolo nel budget, ho guardato il flusso di `POST
  /cart/checkout` e ho mandato in Repeater la `GET /cart/order-confirmation`
  che viene dopo. Poi ho messo la giacca nel carrello e ho rimandato quella
  conferma.

```http
GET /cart/order-confirmation HTTP/2
Host: <lab-id>.web-security-academy.net

# Flusso:
# 1. Aggiungi e acquista un articolo entro il budget
# 2. Sostituisci il carrello con Lightweight "l33t" Leather Jacket
# 3. Reinvia GET /cart/order-confirmation sulla stessa sessione
```

## Prevenzione e Note VDP

- Ricontrollare credito, prezzo e contenuto del carrello sul server, nello
  stesso momento in cui si conferma l'ordine.
