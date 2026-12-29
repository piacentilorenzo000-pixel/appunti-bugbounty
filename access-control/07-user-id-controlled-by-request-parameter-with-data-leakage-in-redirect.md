# Lab 07 — User ID da parametro con data leakage nel redirect

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/access-control/07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | **8 min** (data: `2026-12-12`) |
| **Note sessione** | Ricognizione rapida da loggato e non loggato |
| **Strumento** | Burp Suite (Proxy, Repeater) |
| **Classe** | Broken Access Control / Data Leakage in Redirect (CWE-284, CWE-639) |

## Sintesi

Se provavo ad aprire i dati di un altro utente, l'app mi rimandava indietro
con un redirect. Nel corpo di quella risposta, però, i dati c'erano già.

## Meccanismo e Attacco

- **Osservazione:** cambiando l'ID nell'URL il browser seguiva il redirect, ma in Burp la
  risposta conteneva già i dati che cercavo.
- **Setup:** Ho iniziato facendo una ricognizione veloce su tutte le funzionalità
  dell'applicazione sia da loggato sia da non loggato. Modificando l'URL e
  osservando il traffico nel proxy, ho notato che la risposta HTTP generata
  non applicava alcun controllo reale sui dati restituiti e permetteva di
  recuperare le informazioni semplicemente inserendo l'ID target.

~~~text
# Richiesta con ID target intercettata in Burp (no follow redirect)
Risposta HTTP -> redirect, ma body valorizzato con i dati sensibili
~~~

- **Nota:** il browser non fa vedere il corpo dei redirect, quindi la risposta va
  guardata intera in Burp Proxy o Repeater.

## Root Cause & Fix

- **Causa:** il server mandava il redirect ma continuava a preparare la pagina (mancava
  un `exit`), e non controllava i permessi sui dati.
- **Fix:** controllare i permessi prima di leggere i dati e fermare l'esecuzione
  subito dopo il redirect.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Un `302` o un errore nella pagina non vuol dire che sia tutto bloccato.
> Quando provo ID di altri guardo sempre corpo e lunghezza della risposta,
> senza seguire il redirect.
