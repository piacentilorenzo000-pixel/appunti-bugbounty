# Lab 09 — Bypass autenticazione tramite macchina a stati difettosa

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Business Logic](../assets/badges/Category-business-logic.svg)
![Difficulty: Practitioner](../assets/badges/Difficulty-Practitioner.svg)

**Italiano** · [English](../en/business-logic/09-authentication-bypass-via-flawed-state-machine.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | 28 min (20 min tentativi + 5 min studio Intercept + 3 min exploit) |
| **Note sessione** | Prima soluzione consultata; studiato Burp Intercept; drop GET ruolo |
| **Strumento** | Burp Suite (Proxy Intercept) |
| **Classe** | Broken Authentication / State Machine Flaw (CWE-288, CWE-841) |

## Sintesi

Dopo 20 minuti di tentativi ho consultato per la prima volta la soluzione
ufficiale e ho passato 5 minuti a studiare Burp Intercept. Poi in 3 minuti
l'ho chiuso: ho intercettato il login, l'ho inoltrato e ho droppato la `GET`
del ruolo. Ricaricando la home via URL ero admin e ho eliminato `carlos`.

## Meccanismo e Attacco

- **Osservazione:** se dopo il login si droppa `GET /role-selector`, il ruolo non viene mai
  scelto e il sito ti lascia quello da admin.
- **Setup:** con Burp Proxy Intercept attivo ho inoltrato la richiesta di login, ho
  droppato la `GET` del ruolo, poi sono andato sulla home e su `/admin` per
  eliminare `carlos`.

```http
GET /admin HTTP/2
Host: <lab-id>.web-security-academy.net

# Sequenza:
# 1. Intercetta e inoltra (Forward) la richiesta POST /login
# 2. Drop della richiesta GET /role-selector
# 3. Ricarica la home tramite URL -> sessione con privilegi admin -> /admin
```

## Prevenzione e Note VDP

- Controllare sul server che ogni passaggio del login sia stato completato,
  e non dare nessun ruolo finché l'utente non l'ha scelto.
