# Lab 12 — Processo multi-step senza controllo d'accesso su uno step

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/access-control/12-multi-step-process-no-access-control-on-one-step.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **13 min** |
| **Note sessione** | Mappato anche il downgrade; da rivedere gli stati intermedi |
| **Strumento** | Burp Suite (Proxy, Repeater) |
| **Classe** | Missing Access Control in Multi-Step Process (CWE-284, CWE-862) |

## 📌 Sintesi

L'assegnazione ruoli su `POST /admin-roles` attraversava più step con
conferma finale (`confirmed=true`). Con `wiener` lo step diretto dava
`401`, ma sfruttando il passaggio privo di controlli osservato nel
flusso di downgrade ho promosso `wiener` ad `administrator`.

## 🔍 Meccanismo e Attacco

- **Osservazione:** come `administrator:admin`, il cambio ruolo
  passava da una conferma finale `POST /admin-roles` (`action`,
  `confirmed=true`, `username`). Replicandola con `wiener` il server
  rispondeva `401 Unauthorized`.
- **Setup:** eseguito il **downgrade** del proprio account per mappare
  le richieste del flusso, poi rigiocata in Repeater la chiamata di
  cambio ruolo con la sessione di `wiener` per l'upgrade.

~~~text
# Endpoint multi-step osservato come admin
POST /admin-roles  (action, confirmed=true, username)

# Test diretto come wiener -> 401 Unauthorized
# Test via step non protetto (da flusso downgrade) -> upgrade riuscito
~~~

- **Nota:** quando un flusso è bloccato, mappare sempre anche le azioni
  inverse o secondarie (es. downgrade) per isolare gli step scoperti.

## 🔧 Root Cause & Fix

- **Causa:** controllo di autorizzazione applicato allo step iniziale o
  di conferma ma assente su uno degli step intermedi del cambio ruolo.
- **Fix:** verificare privilegi e coerenza dello stato di sessione su
  ogni singolo step del processo, non solo sul primo o sull'ultimo.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Nei workflow multi-step B2B (approvazioni, inviti, billing, cambi di
> ruolo), gli step finali `confirm=true` sono quasi sempre i più esposti
> a bypass se il backend presume il passaggio obbligatorio dai precedenti.
> Promemoria: rivedere la gestione lato server degli stati intermedi.
