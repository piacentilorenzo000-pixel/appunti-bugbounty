# Lab 08 — User ID controllato tramite parametro in POST

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/access-control/08-user-id-controlled-by-request-parameter-in-post.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | **40 min** (blocco per typo `admin` vs `administrator`) |
| **Note sessione** | Evitare test inutili su metodo/host; tenere baseline pulita |
| **Strumento** | Burp Suite (Proxy, HTTP history, Repeater) |
| **Classe** | Broken Access Control / IDOR in POST (CWE-284, CWE-639) |

## Sintesi

La richiesta `POST` per aggiornare la password si fidava di un campo che
potevo cambiare io. Con il valore esatto, `administrator`, il lab si è
chiuso.

## Meccanismo e Attacco

- **Osservazione:** sono partito dalla richiesta `POST` dell'aggiornamento password in Burp
  (`Proxy -> HTTP history -> Repeater`).
- **Setup:** ho lasciato perdere le prove su metodo e host, che non c'entravano, e ho
  cambiato solo il campo giusto con `administrator`.

~~~text
# Rumore evitato durante la sessione
GET su endpoint solo POST   -> 405 Method Not Allowed
Modifiche header Host       -> 421 Misdirected Request
Traffico switching          -> 101 Switching Protocols

# Test valido in Repeater
POST aggiornamento password -> campo impostato su administrator
~~~

- **Nota:** Sono rimasto bloccato per 40 minuti perché continuavo a scrivere `admin`
  invece di `administrator`. Lezione imparata: controllare sempre
  l'ortografia esatta prima di fare ipotesi complesse su Repeater. Mantenere
  pulita la baseline su Repeater e cambiare una cosa alla volta.

## Root Cause & Fix

- **Causa:** il server cambiava la password dell'account scritto nella `POST`, senza
  controllare che fosse quello della sessione.
- **Fix:** prendere l'account dalla sessione e ignorare il nome utente che arriva nel
  body.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Sulle richieste che cambiano password, email o ruoli (`POST`/`PATCH`) il
> valore deve essere quello esatto, come `administrator` o un ID org vero.
> Se è sbagliato, un account takeover che funziona sembra un tentativo
> fallito.
