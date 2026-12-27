# Lab 04 — Ruolo utente modificabile dal profilo

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/access-control/04-user-role-can-be-modified-in-user-profile.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Filtro `js` attivo in Burp e virgola mancante nel JSON |
| **Strumento** | Burp Suite (Proxy, Repeater) |
| **Classe** | Privilege Escalation via Profile Update (CWE-284, CWE-915) |

## 📌 Sintesi

La richiesta JSON di aggiornamento profilo accettava un campo di ruolo
(`roleid`) non filtrato lato server. Impostandolo a `roleid:2` in
Burp Repeater ho scalato i privilegi, aperto `/admin` ed eliminato
`carlos`.

## 🔍 Meccanismo e Attacco

- **Osservazione:** loggandomi con `wiener:peter`, la risposta JSON
  del profilo mostrava il campo `roleid`.
- **Setup:** richiesta di update inviata a Repeater, aggiunto/modificato
  `roleid:2` nel body JSON, poi ricaricata la pagina e aperto `/admin`.

~~~text
# Login wiener:peter -> update profilo in Burp Repeater
# Body JSON modificato con il campo di ruolo
"roleid": 2  -> privilegi admin assegnati
# Reload browser -> /admin accessibile -> delete carlos
~~~

- **Nota:** togliere `js` dal filtro di HTTP history
  (`js,gif,jpg,png,ico,css,woff,woff2,ttf,svg`) e controllare sempre la
  sintassi JSON (una virgola mancante ha bloccato a lungo il test).

## 🔧 Root Cause & Fix

- **Causa:** mass assignment / mancato filtraggio dei campi sensibili
  nel payload di aggiornamento profilo.
- **Fix:** allowlist esplicita lato server dei soli campi modificabili
  dall'utente; escludere `roleid` e attributi di privilegio.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei portali B2B gli endpoint `PATCH /profile` o `PUT /users/me` spesso
> accettano oggetti JSON passati dritti all'ORM: testare campi visti in
> risposta (`roleid`, `isAdmin`, `orgRole`) porta spesso a escalation.
