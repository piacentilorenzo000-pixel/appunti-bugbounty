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

## 📌 Sintesi

Dopo 20 minuti di tentativi ho consultato per la prima volta la soluzione
ufficiale e dedicato 5 minuti a studiare Burp Intercept. In 3 minuti ho
aggirato il flusso intercettando la richiesta di login, inoltrandola e
droppando la `GET` del ruolo: ricaricando la home via URL l'accesso è
risultato come admin, permettendo di eliminare `carlos`.

## 🔍 Meccanismo e Attacco

- **Osservazione:** il flusso di autenticazione non blocca l'accesso
  privilegiato quando, dopo il login, viene droppata la
  richiesta `GET /role-selector` associata al ruolo.
- **Setup:** attivato Burp Proxy Intercept, intercettata e inoltrata la
  richiesta di login, droppata la `GET` del ruolo, poi navigazione
  diretta verso la home e `/admin` per rimuovere `carlos`.

```http
GET /admin HTTP/2
Host: <lab-id>.web-security-academy.net

# Sequenza:
# 1. Intercetta e inoltra (Forward) la richiesta POST /login
# 2. Drop della richiesta GET /role-selector
# 3. Ricarica la home tramite URL -> sessione con privilegi admin -> /admin
```

## 🔧 Prevenzione e Note VDP

- Validare ruolo, identità e completamento di ogni passaggio in modo
  atomico sul server, senza affidarsi a transizioni parziali o
  richieste di ruolo saltabili.
