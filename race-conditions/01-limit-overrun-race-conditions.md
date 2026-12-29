# Lab 01 — Race condition che supera un limite

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Race Conditions](../assets/badges/Category-race-conditions.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/race-conditions/01-limit-overrun-race-conditions.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | circa 2 minuti |
| **Note sessione** | 16 richieste uguali nello stesso momento (single packet attack) |
| **Strumento** | Burp Suite Community (Repeater — Send group in parallel) |
| **Classe** | Race Condition / Limit Overrun (CWE-362) |

## Sintesi

lab 1 risolto in circa 2 minuti è stato estremamente facile dato che si trattava di un apprentice , quello che ho fatto è stato provare ad applicare prima lo sconto due volte normalmente ma ovviamente non ha funzionato dopo di che ho provato le nuove funzioni e ho calcolato con la calcolatrice che per arrivare al mio budget mi servivano 16 richieste e nulla allora ho preso la richiesta in proxy l'ho mandata in repeater e ho fatto un gruppo da 16 richieste uguali da mandare nello stesso momento (single packet attack) e dopo aver sistemato il fatto che avevo spammato troppo ctrl+r quindi si erano buggati gli http l'ho inviato ed ha funzionato

## Meccanismo e Attacco

```http
POST /cart/coupon HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<session-cookie>
Content-Type: application/x-www-form-urlencoded

csrf=<csrf-token>&coupon=PROMO20
```

Risultato: giacca da `$1337.00` pagata `$37.62`.

## Prevenzione e Note VDP

- Controllare e registrare l'uso del coupon in un'unica operazione atomica
  (transazione con lock o vincolo di unicità sul database).
