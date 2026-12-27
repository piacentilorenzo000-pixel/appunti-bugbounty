# Lab 07 — Isolamento debole su endpoint dual-use

![Status](https://img.shields.io/badge/Status-Solved-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Business%20Logic-0d9488?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/business-logic/07-weak-isolation-on-dual-use-endpoint.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | 3 min 12 s |
| **Note sessione** | Rimosso controllo password corrente; cambio diretto password di administrator |
| **Strumento** | Burp Suite (Repeater) |
| **Classe** | Broken Access Control / Logic Flaw (CWE-285, CWE-840) |

## 📌 Sintesi

L'endpoint `POST /my-account/change-password` gestisce sia gli utenti
standard sia il reset lato amministratore, ma assume che l'assenza del
parametro `current-password` identifichi una richiesta privilegiata.
Rimuovendo quel parametro e cambiando `username` da `wiener` ad
`administrator`, è possibile impostare una nuova password arbitraria,
accedere al pannello admin ed eliminare `carlos`.

## 🔍 Meccanismo e Attacco

- **Osservazione:** il backend accetta richieste di cambio password
  contenenti solo la nuova password (senza verificare quella attuale).
- **Setup:** inviata `POST /my-account/change-password` in Repeater,
  rimosso `current-password`, modificato `username=administrator` e
  impostati `new-password-1` e `new-password-2` con un valore noto;
  poi login come `administrator` e cancellazione di `carlos` da `/admin`.

```http
POST /my-account/change-password HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<session-cookie>
Content-Type: application/x-www-form-urlencoded

csrf=<csrf-token>&username=administrator&new-password-1=<nuova-password>&new-password-2=<nuova-password>

# Flusso successivo:
# 1. Login come administrator con <nuova-password>
# 2. Accesso a /admin -> Delete carlos
```

## 🔧 Prevenzione e Note VDP

- Separare gli endpoint di cambio password utente da quelli di reset
  amministrativo e verificare sempre ruolo e identità dalla sessione
  lato server, mai dalla presenza o assenza di parametri nella request.
