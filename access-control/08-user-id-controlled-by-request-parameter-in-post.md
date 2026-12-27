# Lab 08 — User ID controllato tramite parametro in POST

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/access-control/08-user-id-controlled-by-request-parameter-in-post.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | **40 min** (blocco per typo `admin` vs `administrator`) |
| **Note sessione** | Evitare test inutili su metodo/host; tenere baseline pulita |
| **Strumento** | Burp Suite (Proxy, HTTP history, Repeater) |
| **Classe** | Broken Access Control / IDOR in POST (CWE-284, CWE-639) |

## 📌 Sintesi

La richiesta `POST` di aggiornamento password accettava un parametro
identificativo modificabile lato client. Impostando il valore esatto
atteso dall'applicazione (`administrator`) in Repeater ho chiuso il lab.

## 🔍 Meccanismo e Attacco

- **Osservazione:** analisi in `Proxy -> HTTP history -> Repeater`
  della richiesta `POST` di cambio password.
- **Setup:** scartate modifiche irrilevanti a metodo o host, verifica
  mirata del solo campo rilevante con il valore esatto `administrator`.

~~~text
# Rumore evitato durante la sessione
GET su endpoint solo POST   -> 405 Method Not Allowed
Modifiche header Host       -> 421 Misdirected Request
Traffico switching          -> 101 Switching Protocols

# Test valido in Repeater
POST aggiornamento password -> campo impostato su administrator
~~~

- **Nota:** bloccato 40 min scrivendo `admin` invece di
  `administrator`. Controllare sempre ortografia e formato atteso prima
  di formulare ipotesi complesse.

## 🔧 Root Cause & Fix

- **Causa:** il server applicava la modifica password sull'account
  indicato nel parametro `POST` senza vincolarlo alla sessione attiva.
- **Fix:** derivare l'account target esclusivamente dalla sessione
  autenticata lato server e ignorare identificativi utente dal body.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Negli endpoint mutativi (`POST`/`PATCH` cambio password, email o ruoli)
> basta un singolo valore esatto (`administrator`, ID org reale) per
> trasformare una prova apparentemente fallita in account takeover.
