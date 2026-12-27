# Lab 09 — IDOR nelle trascrizioni delle chat

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/access-control/09-idor-chat-transcripts.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (rapido; notato subito `2.txt`) |
| **Note sessione** | Prima chat numerata `2.txt` -> verificato subito `1.txt` |
| **Strumento** | Burp Suite (Proxy, Repeater) |
| **Classe** | Insecure Direct Object Reference / IDOR (CWE-639, CWE-284) |

## 📌 Sintesi

La Live Chat serviva i file di trascrizione tramite URL statici
incrementali (`/download-transcript/<id>.txt`) senza controlli di
proprietà. Sostituendo `2.txt` con `1.txt` ho letto la password di
`carlos` in chiaro e fatto login nel suo account.

## 🔍 Meccanismo e Attacco

- **Osservazione:** alla prima sessione di chat il pulsante *View
  transcript* scaricava `2.txt`, suggerendo l'esistenza di `1.txt`
  nella stessa directory pubblica.
- **Setup:** richiesta inviata a Burp Repeater e sostituzione manuale
  di `2.txt` con `1.txt` senza cambiare cookie o sessione.

~~~text
# Baseline (*View transcript* nella prima chat)
GET /download-transcript/2.txt HTTP/2
Host: <lab-id>.web-security-academy.net

# Test IDOR in Repeater
GET /download-transcript/1.txt HTTP/2  -> 200 OK (password carlos)
~~~

- **Nota:** il server serviva il file senza verificare né il cookie di
  sessione né la titolarità della conversazione.

## 🔧 Root Cause & Fix

- **Causa:** esposizione di file sensibili tramite URL statici
  sequenziali (`/download-transcript/<id>.txt`) privi di AuthZ.
- **Fix:** verificare lato server il proprietario del transcript,
  usare identificativi casuali ad alta entropia (es. UUIDv4) e non
  salvare file sensibili in directory web statiche pubbliche.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Export CSV, ricevute PDF, allegati ticket e log di chat support nei
> SaaS B2B spesso finiscono dietro path sequenziali o bucket statici:
> provare sempre `id - 1` o l'export di un secondo account di prova.
