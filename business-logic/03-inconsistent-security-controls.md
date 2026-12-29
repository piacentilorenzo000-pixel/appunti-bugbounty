# Lab 03 — Controlli di sicurezza incoerenti

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Business Logic](../assets/badges/Category-business-logic.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/business-logic/03-inconsistent-security-controls.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | **1 min 20 s** (80 s) |
| **Note sessione** | Asimmetria verifica email tra registrazione e cambio email in account |
| **Strumento** | Browser (nessuna alterazione HTTP richiesta) |
| **Classe** | Inconsistent Security Controls / Privilege Escalation (CWE-840, CWE-863) |

## Sintesi

Per entrare nel pannello admin bastava avere un'email con il dominio
dell'azienda, che il sito mostrava. In registrazione l'email andava
confermata, ma cambiandola dall'account no. Ho messo il dominio admin e il
pannello si è sbloccato.

## Meccanismo e Attacco

- **Osservazione:** il sito diceva quale dominio email serviva per il pannello admin, e quando
  si cambiava l'email dal profilo non chiedeva di confermarla.
- **Setup:** registrazione normale con la mia email, login, pagina account e cambio
  della sola parte finale dell'indirizzo con il dominio admin.

~~~text
# 1. Registrazione account con email propria (verifica completata)
# 2. Login -> My account
# 3. Aggiornamento email (nessuna ri-verifica richiesta):
#      utente@<dominio-personale>  -->  utente@<dominio-admin>
# 4. Accesso immediato al pannello admin sbloccato
~~~

- **Nota:** chiuso in **80 s** guardando due cose, `t0 -> t1` e *trust boundary*: due
  endpoint scrivono la stessa `email`, ma solo uno la verifica.

## Root Cause & Fix

- **Causa:** l'email era verificata alla registrazione ma non quando la cambiavi, e i
  permessi admin dipendevano proprio da quell'email.
- **Fix:** dare i permessi con dei ruoli lato server (RBAC), non con il dominio
  dell'email. Se l'email cambia, va confermata di nuovo e fino ad allora i
  permessi vanno tolti.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Se un SaaS fa entrare in automatico chi ha l'email aziendale
> (`@company.com`), provo tutti i punti dove si può cambiare: profilo, SSO,
> inviti, API come `PATCH /users/me`. Ne basta uno senza conferma.
