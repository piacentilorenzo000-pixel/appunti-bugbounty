# Lab 05 — User ID controllato tramite parametro

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/access-control/05-user-id-controlled-by-request-parameter.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | ~7 min 40 s |
| **Note sessione** | Individuato subito vedendo il nome utente dentro `id` |
| **Strumento** | Burp Suite (Proxy / Repeater) |
| **Classe** | IDOR / Broken Access Control (CWE-284, CWE-639) |

## Sintesi

La pagina account sceglieva l'utente dal parametro `id`, senza controllare
di chi fosse la sessione. Ho cambiato `wiener` in `carlos`, ho letto la sua
API key e ho chiuso il lab.

## Meccanismo e Attacco

- **Osservazione:** L'ho capito quando continuavo a vedere che nell'`id` bastava il nome:
  provando a cambiare il riferimento verso `carlos` ho visto subito che il
  backend rispondeva senza bloccare l'accesso incrociato.
- **Setup:** login con `wiener:peter`, cambiato `id=wiener` in `id=carlos` nella
  richiesta dell'account e presa l'API key dalla risposta.

~~~text
# Baseline autenticata come wiener:peter
id=wiener  -> dati profilo e API key di wiener
# Modifica riferimento oggetto
id=carlos  -> dati profilo e API key di carlos esposti
~~~

- **Nota:** Il server deve verificare che l'utente autenticato nella sessione abbia
  effettivamente diritto ad accedere alla risorsa richiesta.

## Root Cause & Fix

- **Causa:** il server usava `id` per scegliere l'account e non controllava che fosse
  quello di chi aveva fatto il login.
- **Fix:** prendere l'utente dalla sessione, oppure controllare i permessi ogni volta
  che arriva un `id`.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Quando vedo parametri leggibili come `user_id`, `email` o `accountId` su
> profilo o fatturazione, li provo con due account miei: se uno vede i dati
> dell'altro è BOLA/IDOR.
