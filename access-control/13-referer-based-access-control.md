# Lab 13 — Controllo d'accesso basato sul Referer

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../assets/badges/Category-access-control.svg)
![Difficulty: Practitioner](../assets/badges/Difficulty-Practitioner.svg)

**Italiano** · [English](../en/access-control/13-referer-based-access-control.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **2 min** |
| **Note sessione** | Riusata simmetria `downgrade` -> `upgrade` su `GET` dal Lab 12 |
| **Strumento** | Burp Suite (Proxy, Repeater) |
| **Classe** | Referer-Based Access Control (CWE-284, CWE-293) |

## Sintesi

Il server decideva se potevo cambiare ruolo guardando l'header `Referer`,
non i miei permessi. Ho preso la richiesta di `downgrade`, ho scritto
`upgrade` al suo posto e ho promosso `wiener`.

## Meccanismo e Attacco

- **Osservazione:** Ho adottato la stessa logica già vista nel Lab 12: mi sono promosso ad
  amministratore passando dall'account admin, per poi eseguire il downgrade
  dell'account `wiener` così da mappare la richiesta inversa. La chiamata
  era una `GET`.
- **Setup:** Modificando il parametro da `downgrade` a `upgrade` direttamente in
  Repeater con la sessione dell'utente standard, sono riuscito a promuovere
  `wiener` ad amministratore.

~~~text
# 1. Mappata azione inversa (downgrade) dal flusso admin -> metodo GET
# 2. Replay in Repeater con sessione wiener
downgrade  ->  upgrade  (account promosso ad administrator)
~~~

- **Nota:** il laboratorio è stato estremamente semplice da chiudere in questo modo,
  quindi sfrutterò il tempo extra guadagnato per approfondire meglio i
  meccanismi sottostanti.

## Root Cause & Fix

- **Causa:** il permesso dipendeva dal `Referer`, cioè da un header che chi manda la
  richiesta può scrivere come vuole.
- **Fix:** non usare `Referer` per decidere i permessi e controllare login e ruolo
  lato server su ogni azione.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei pannelli interni un po' vecchi può capitare che il controllo sia solo
> sul `Referer` o sull'interfaccia. Prendo l'azione inversa, la rimando
> cambiata e vedo se passa.
