# Lab 03 — Ruolo utente controllato tramite parametro

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/access-control/03-user-role-request-parameter.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | Escalation modificando `Admin=false` in `Admin=true` |
| **Strumento** | Burp Suite (Repeater) |
| **Classe** | Client-Controlled Role Flag (CWE-284, CWE-472) |

## Sintesi

Dopo il login il browser mandava un flag di ruolo, `Admin=false`, e il
server si fidava. È bastato cambiarlo in `Admin=true`.

## Meccanismo e Attacco

- **Osservazione:** nella richiesta fatta da loggato c'era `Admin=false`, che potevo cambiare
  io.
- **Setup:** Login con `wiener:peter`, inviata richiesta a Repeater, cambiato
  `Admin=false` in `Admin=true`, aperto `/admin` ed eliminato `carlos`.

~~~text
# Baseline con credenziali wiener:peter
Admin=false  -> accesso standard (/admin bloccato)
# Modifica lato client in Repeater
Admin=true   -> accesso /admin concesso
# Azione finale: eliminazione account carlos
~~~

- **Nota:** Non fidarsi di flag di ruolo inviati dal client; verificare il ruolo lato
  server dalla sessione.

## Root Cause & Fix

- **Causa:** il server decideva se ero admin guardando un valore mandato da me, invece
  di guardare la sessione.
- **Fix:** prendere ruoli e permessi dalla sessione o dal DB e ignorare i flag di
  ruolo che arrivano dal client.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Se in un SaaS vedo cookie o parametri come `isAdmin`, `role` o `tier` non
> firmati, provo a cambiarli: possono dare permessi da admin o sbloccare un
> piano a pagamento.
