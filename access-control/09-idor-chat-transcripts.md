# Lab 09 — IDOR nelle trascrizioni delle chat

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/access-control/09-idor-chat-transcripts.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (rapido; notato subito `2.txt`) |
| **Note sessione** | Prima chat numerata `2.txt` -> verificato subito `1.txt` |
| **Strumento** | Burp Suite (Proxy, Repeater) |
| **Classe** | Insecure Direct Object Reference / IDOR (CWE-639, CWE-284) |

## Sintesi

La Live Chat salvava le conversazioni in file numerati,
`/download-transcript/<id>.txt`, che poteva scaricare chiunque. Ho cambiato
`2.txt` in `1.txt`, dentro c'era la password di `carlos` in chiaro e sono
entrato nel suo account.

## Meccanismo e Attacco

- **Osservazione:** È stato estremamente semplice individuare il vettore d'attacco: nonostante
  fosse la prima volta che scrivevo in chat, il file di log scaricato
  partiva già dal numero `2.txt`. Questo faceva intuire subito che esistesse
  almeno un file precedente (`1.txt`) generato prima della mia sessione e
  salvato nella stessa directory pubblica.
- **Setup:** Ho inviato la richiesta a **Burp Repeater** e ho modificato manualmente il
  percorso dell'URL sostituendo `2.txt` con `1.txt`.

~~~text
# Baseline (*View transcript* nella prima chat)
GET /download-transcript/2.txt HTTP/2
Host: <lab-id>.web-security-academy.net

# Test IDOR in Repeater
GET /download-transcript/1.txt HTTP/2  -> 200 OK (password carlos)
~~~

- **Nota:** il server dava il file senza guardare il cookie di sessione né di chi
  fosse la chat.

## Root Cause & Fix

- **Causa:** file con dati privati a URL numerati in fila
  (`/download-transcript/<id>.txt`), senza nessun controllo su chi li
  chiede.
- **Fix:** controllare lato server che il transcript sia di chi lo chiede, usare nomi
  casuali (es. UUIDv4) e non tenere questi file in una cartella web
  pubblica.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Export CSV, ricevute PDF, allegati dei ticket e log delle chat spesso
> funzionano allo stesso modo. Provo `id - 1`, oppure scarico con un account
> di prova il file dell'altro.
