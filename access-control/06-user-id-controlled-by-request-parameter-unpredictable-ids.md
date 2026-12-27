# Lab 06 — User ID da parametro con ID imprevedibili

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/access-control/06-user-id-controlled-by-request-parameter-unpredictable-ids.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (data: `2026-12-11`) |
| **Note sessione** | Approccio iniziale troppo lineare nel cercare di indovinare l'ID |
| **Strumento** | Burp Suite (Proxy, Repeater) |
| **Classe** | IDOR with Unpredictable IDs (CWE-639, CWE-200) |

## 📌 Sintesi

Anche usando identificativi non prevedibili (UUID o stringhe casuali),
il backend esponeva l'ID del target in risposte pubbliche dell'app e
non applicava verifiche di autorizzazione sull'endpoint del profilo.

## 🔍 Meccanismo e Attacco

- **Osservazione:** l'ID utente non era sequenziale né intuibile, ma
  compariva in chiaro in altre pagine/risposte HTTP dell'applicazione.
- **Setup:** ricerca sistematica del punto in cui l'app espone gli ID
  nelle risposte HTTP, poi riuso dell'ID trovato nella richiesta profilo.

~~~text
# 1. Evitare di indovinare UUID/stringhe casuali
# 2. Cercare dove l'app stessa espone l'ID nelle risposte HTTP
# 3. Riusare l'ID del target sull'endpoint del profilo -> bypass AuthZ
~~~

- **Nota:** prima di provare a prevedere o forzare un ID, mappare
  sempre dove l'applicazione lo restituisce in chiaro.

## 🔧 Root Cause & Fix

- **Causa:** affidamento sulla sola imprevedibilità dell'UUID (senza
  AuthZ backend) unito all'esposizione dell'ID su risposte pubbliche.
- **Fix:** verificare lato server i permessi della sessione su ogni
  accesso al profilo e non esporre identificativi interni non necessari.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Gli UUIDv4 non fermano il BOLA se compaiono in commenti, menzioni, URL
> di condivisione, webhook o risposte API di lista: trovare la sorgente
> dell'ID trasforma il leak in accesso incrociato.
