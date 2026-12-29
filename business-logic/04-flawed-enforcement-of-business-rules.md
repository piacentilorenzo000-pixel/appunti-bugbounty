# Lab 04 — Applicazione difettosa delle regole di business

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Business Logic](../assets/badges/Category-business-logic.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/business-logic/04-flawed-enforcement-of-business-rules.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | **50 s** |
| **Note sessione** | Chiuso solo da browser senza aprire Burp Suite (alternanza coupon) |
| **Strumento** | Browser (nessuna alterazione HTTP richiesta) |
| **Classe** | Flawed Enforcement of Business Rules / Coupon Reuse (CWE-840, CWE-841) |

## Sintesi

Il carrello non accettava lo stesso coupon due volte di fila, ma si
ricordava solo l'ultimo. Ho alternato `NEWCUST5` (`-$5.00`) e `SIGNUP30`
(`-$401.10`, 30% di `$1337.00`) cinque volte ciascuno, il totale è arrivato
a `$0.00` e ho chiuso l'ordine.

## Meccanismo e Attacco

- **Osservazione:** `NEWCUST5` era nel banner e il sito dava anche `SIGNUP30` (`-$401.10`). Ho
  provato subito a cambiare codice per vedere se il controllo si azzerava, e
  infatti guardava solo l'ultimo inserito.
- **Setup:** ho messo nel carrello la *Lightweight "l33t" Leather Jacket* (`$1337.00`),
  ho alternato `NEWCUST5` e `SIGNUP30` nel campo `Coupon` del browser fino a
  `Total: $0.00`, poi `Place order`.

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

- **Nota:** **50 s** senza nemmeno aprire Burp Suite. Il controllo si ricorda solo
  l'ultimo passaggio, non tutti i coupon già usati (*FSM / memoria di
  stato*).

## Root Cause & Fix

- **Causa:** il server confrontava il codice solo con l'ultimo inserito, e il 30% era
  sempre calcolato sul prezzo pieno.
- **Fix:** salvare tutti i codici già usati su carrello, ordine e utente (con un
  vincolo `UNIQUE`), decidere quali si possono sommare e ricalcolare il
  totale prima di far pagare.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Con promo code, voucher, estensioni di prova o referral non provo solo `A
> -> A`, ma anche `A -> B -> A`. Poi guardo se la percentuale è calcolata
> ancora sul prezzo pieno.
