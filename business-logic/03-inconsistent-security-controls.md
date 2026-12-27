# Lab 03 — Controlli di sicurezza incoerenti

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Business%20Logic-0d9488?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

**Italiano** · [English](../en/business-logic/03-inconsistent-security-controls.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | **1 min 20 s** (80 s) |
| **Note sessione** | Asimmetria verifica email tra registrazione e cambio email in account |
| **Strumento** | Browser (nessuna alterazione HTTP richiesta) |
| **Classe** | Inconsistent Security Controls / Privilege Escalation (CWE-840, CWE-863) |

## 📌 Sintesi

L'accesso al pannello admin era vincolato esclusivamente al suffisso
(dominio) dell'email aziendale, valore condiviso ed esposto dal sito.
La registrazione validava la casella email, ma il cambio email dentro
l'account non applicava lo stesso controllo: sostituendo la parte
finale dell'email con il dominio admin ho sbloccato subito il pannello.

## 🔍 Meccanismo e Attacco

- **Osservazione:** il sito esponeva il requisito comune per accedere
  al pannello admin (appartenenza allo stesso dominio email), mentre
  nel flusso di aggiornamento del profilo mancava la ri-verifica
  dell'indirizzo.
- **Setup:** registrazione regolare con la propria email, login,
  accesso alla sezione account e modifica del solo dominio finale
  dell'indirizzo email con quello privilegiato.

~~~text
# 1. Registrazione account con email propria (verifica completata)
# 2. Login -> My account
# 3. Aggiornamento email (nessuna ri-verifica richiesta):
#      utente@<dominio-personale>  -->  utente@<dominio-admin>
# 4. Accesso immediato al pannello admin sbloccato
~~~

- **Nota:** chiusura in **80 s** applicando le lenti `t0 -> t1` e
  *trust boundary*: due endpoint che scrivono lo stesso attributo
  (`email`) con garanzie di verifica diverse.

## 🔧 Root Cause & Fix

- **Causa:** controllo di sicurezza incoerente tra registrazione
  (email verificata) e aggiornamento profilo (email non ri-verificata),
  combinato con un'autorizzazione basata su un attributo mutabile
  dall'utente invece che su ruoli/permessi server-side.
- **Fix:** separare sempre l'autorizzazione dal dominio email tramite
  RBAC lato server; per qualunque modifica a un attributo usato come
  identificativo/trust signal, applicare lo stesso flusso di conferma
  e revocare i privilegi finché il nuovo valore non è verificato.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei SaaS con auto-join per dominio aziendale o ruoli legati all'email
> (`@company.com`), controllare sempre ogni punto di scrittura secondario
> (update profilo, SSO fallback, inviti, API `PATCH /users/me`): se uno
> solo salta la conferma email, è bypass di tenant o privilege escalation.
