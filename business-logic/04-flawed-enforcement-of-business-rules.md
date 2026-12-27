# Lab 04 — Applicazione difettosa delle regole di business

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Business%20Logic-0d9488?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/business-logic/04-flawed-enforcement-of-business-rules.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | **50 s** |
| **Note sessione** | Chiuso solo da browser senza aprire Burp Suite (alternanza coupon) |
| **Strumento** | Browser (nessuna alterazione HTTP richiesta) |
| **Classe** | Flawed Enforcement of Business Rules / Coupon Reuse (CWE-840, CWE-841) |

## 📌 Sintesi

Il carrello bloccava il riutilizzo consecutivo dello stesso codice
sconto, ma ricordava solo l'ultimo coupon applicato anziché lo storico
dei codici già usati sull'ordine. Alternando `NEWCUST5` (`-$5.00`) e
`SIGNUP30` (`-$401.10`, 30% di `$1337.00`) cinque volte ciascuno ho
azzerato il totale della giacca fino a `$0.00`, chiudendo poi l'ordine.

## 🔍 Meccanismo e Attacco

- **Osservazione:** il sito esponeva il codice `NEWCUST5` nel banner e
  offriva il codice `SIGNUP30` (`-$401.10`). Verificando subito se il
  controllo sullo storico si azzerasse cambiando codice, è emerso che
  il backend tracciava unicamente l'ultimo coupon inserito.
- **Setup:** aggiunta al carrello di *Lightweight "l33t" Leather
  Jacket* (`$1337.00`), applicazione alternata di `NEWCUST5` e
  `SIGNUP30` direttamente dal form `Coupon` del browser fino a `Total:
  $0.00`, poi `Place order`.

~~~text
# Carrello: 1x Lightweight "l33t" Leather Jacket ($1337.00)
# Sequenza applicata nel form Coupon (5 coppie alternate):
1.  NEWCUST5  -> -$5.00
2.  SIGNUP30  -> -$401.10   (30% sul prezzo originale, non sul residuo)
3.  NEWCUST5  -> -$5.00
4.  SIGNUP30  -> -$401.10
5.  NEWCUST5  -> -$5.00
6.  SIGNUP30  -> -$401.10
7.  NEWCUST5  -> -$5.00
8.  SIGNUP30  -> -$401.10
9.  NEWCUST5  -> -$5.00
10. SIGNUP30  -> -$401.10

# Somma sconti: -$2030.50 -> Totale teorico -$693.50 (clamped a $0.00)
# Store credit intatto: $100.00 -> Place order
~~~

- **Nota:** **50 s** senza nemmeno aprire Burp Suite — esempio puro
  della lente *FSM / memoria di stato*: il controllo ricorda solo
  l'ultima transizione invece dell'insieme di coupon già applicati.

## 🔧 Root Cause & Fix

- **Causa:** il server impedisce solo la ripetizione *adiacente* dello
  stesso codice (confronto con l'ultimo coupon applicato) e ricalcola
  lo sconto percentuale sempre sul totale pieno anziché tracciare un
  set univoco di coupon già riscattati.
- **Fix:** memorizzare lato server l'insieme dei codici già applicati
  a carrello/ordine/utente con vincolo di unicità (`UNIQUE`), applicare
  regole esplicite di cumulabilità e limiti di utilizzo per account e
  ricalcolare l'importo finale in modo idempotente prima dell'addebito.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei flussi di promo code, credit voucher, trial extension o referral
> stacking, non testare solo la doppia applicazione identica `A -> A`:
> prova sempre la sequenza alternata `A -> B -> A` e verifica se gli
> sconti percentuali continuano a scalare dal listino pieno.
