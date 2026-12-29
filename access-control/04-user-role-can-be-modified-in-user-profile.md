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

## Sintesi

La richiesta JSON per aggiornare il profilo accettava anche il campo del
ruolo, `roleid`. Con `roleid:2` sono diventato admin, ho aperto `/admin` ed
eliminato `carlos`.

## Meccanismo e Attacco

- **Osservazione:** dopo il login con `wiener:peter`, nella risposta JSON del profilo si
  vedeva anche `roleid`.
- **Setup:** ho mandato la richiesta di aggiornamento in Repeater, ho aggiunto
  `roleid:2` nel JSON, poi ho ricaricato la pagina e aperto `/admin`.

~~~text
# Login wiener:peter -> update profilo in Burp Repeater
# Body JSON modificato con il campo di ruolo
"roleid": 2  -> privilegi admin assegnati
# Reload browser -> /admin accessibile -> delete carlos
~~~

- **Nota:** Avevo attivo il filtro `js,gif,jpg,png,ico,css,woff,woff2,ttf,svg` nella
  HTTP history, che nascondeva i file JavaScript utili a capire meglio cosa
  stava succedendo. Rimuovere `js` (lasciando pure le immagini e le altre
  risorse statiche) mi ha permesso di vedere meglio il quadro. Ho perso un
  sacco di tempo (dopo aver avuto l'idea giusta quasi subito) perché non
  avevo messo la virgola tra le coppie chiave-valore nel JSON. Controllare
  sempre la sintassi esatta del payload prima di pensare che l'idea sia
  sbagliata.

## Root Cause & Fix

- **Causa:** mass assignment: il server salvava tutti i campi del JSON senza togliere
  quelli che l'utente non dovrebbe toccare.
- **Fix:** tenere lato server una lista dei campi che l'utente può modificare e
  lasciare fuori `roleid` e tutto quello che dà permessi.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Endpoint come `PATCH /profile` o `PUT /users/me` a volte salvano il JSON
> così com'è. Se in una risposta vedo `roleid`, `isAdmin` o `orgRole`, provo
> a rimandarli nella richiesta.
