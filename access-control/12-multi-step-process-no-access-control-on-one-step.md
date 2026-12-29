# Lab 12 — Processo multi-step senza controllo d'accesso su uno step

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../assets/badges/Category-access-control.svg)
![Difficulty: Practitioner](../assets/badges/Difficulty-Practitioner.svg)

**Italiano** · [English](../en/access-control/12-multi-step-process-no-access-control-on-one-step.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **13 min** |
| **Note sessione** | Mappato anche il downgrade; da rivedere gli stati intermedi |
| **Strumento** | Burp Suite (Proxy, Repeater) |
| **Classe** | Missing Access Control in Multi-Step Process (CWE-284, CWE-862) |

## Sintesi

Per cambiare ruolo c'erano più passaggi, con una conferma finale
(`confirmed=true`). La conferma diretta con `wiener` dava `401`, ma uno dei
passaggi non controllava i permessi: l'ho trovato facendo il downgrade e ho
promosso `wiener` ad `administrator`.

## Meccanismo e Attacco

- **Osservazione:** Ho effettuato l'accesso con l'account amministratore di test
  (`administrator:admin`) e ho osservato come funziona l'assegnazione dei
  ruoli nel pannello admin. Inizialmente ho provato a inviare direttamente
  la richiesta finale di conferma (`POST /admin-roles` con `action`,
  `confirmed=true` e `username`) usando la sessione di `wiener`, ma il
  server ha risposto `401 Unauthorized` perché lo step era protetto dai
  controlli di autorizzazione.
- **Setup:** Osservando meglio le opzioni disponibili dopo aver modificato i privilegi,
  ho notato la possibilità di effettuare il **downgrade** del mio stesso
  account: ho quindi eseguito l'operazione intercettandola e inviando la
  relativa richiesta a **Burp Repeater**. Da lì ho cambiato i parametri con
  la sessione di `wiener` e ho fatto l'upgrade.

~~~text
# Endpoint multi-step osservato come admin
POST /admin-roles  (action, confirmed=true, username)

# Test diretto come wiener -> 401 Unauthorized
# Test via step non protetto (da flusso downgrade) -> upgrade riuscito
~~~

- **Nota:** Anche se ho individuato la falla e capito come sfruttarla sul campo,
  voglio rivedere più nel dettaglio la logica esatta con cui il back-end
  gestiva gli stati intermedi della sessione tra i vari step.

## Root Cause & Fix

- **Causa:** i permessi erano controllati su alcuni passaggi, ma uno del cambio ruolo
  era rimasto scoperto.
- **Fix:** controllare permessi e stato della sessione a ogni passaggio, non solo al
  primo o all'ultimo.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei flussi a più passaggi (approvazioni, inviti, fatturazione, cambi di
> ruolo) provo ogni richiesta da sola, anche quella finale con
> `confirm=true`. A volte il server dà per scontato che i passaggi prima
> siano già stati fatti. Se una strada è bloccata guardo l'azione inversa,
> come il downgrade.
