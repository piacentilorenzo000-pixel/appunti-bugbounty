# Lab 06 — User ID da parametro con ID imprevedibili

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/access-control/06-user-id-controlled-by-request-parameter-unpredictable-ids.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (data: `2026-12-11`) |
| **Note sessione** | Approccio iniziale troppo lineare nel cercare di indovinare l'ID |
| **Strumento** | Burp Suite (Proxy, Repeater) |
| **Classe** | IDOR with Unpredictable IDs (CWE-639, CWE-200) |

## Sintesi

Gli ID utente erano casuali (tipo UUID), quindi non si potevano indovinare.
Però l'app li mostrava in altre pagine pubbliche, e il profilo non
controllava i permessi.

## Meccanismo e Attacco

- **Osservazione:** l'ID non era in sequenza, ma compariva in chiaro in altre pagine e
  risposte HTTP dell'applicazione.
- **Setup:** ho cercato dove l'app mostrava l'ID nelle risposte HTTP e l'ho usato nella
  richiesta del profilo.

~~~text
# 1. Evitare di indovinare UUID/stringhe casuali
# 2. Cercare dove l'app stessa espone l'ID nelle risposte HTTP
# 3. Riusare l'ID del target sull'endpoint del profilo -> bypass AuthZ
~~~

- **Nota:** In questo lab ho avuto difficoltà iniziali perché ho pensato in modo
  troppo lineare e scontato, cercando di prevedere o forzare l'ID invece di
  analizzare sistematicamente dove l'applicazione stessa lo espone nelle
  risposte HTTP.

## Root Cause & Fix

- **Causa:** ci si affidava solo al fatto che l'UUID fosse difficile da indovinare, ma
  l'app lo mostrava e il backend non controllava i permessi.
- **Fix:** controllare i permessi della sessione ogni volta che si apre un profilo e
  non mostrare ID interni quando non servono.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Un UUIDv4 non basta a fermare un BOLA. Prima cerco dove l'app lo fa
> vedere: commenti, menzioni, URL di condivisione, webhook, API che
> restituiscono liste.
