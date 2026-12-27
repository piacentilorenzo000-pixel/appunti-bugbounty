**Italiano** · [English](./README.en.md)

<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-phone.svg">
  <img src="assets/banner.svg" width="100%" alt="Appunti Bug Bounty &amp; Web Security">
</picture>

> Raccolta personale di metodologie di test, appunti tecnici e write-up ragionati dei laboratori **PortSwigger Web Security Academy**.

![Platform](https://img.shields.io/badge/Platform-PortSwigger_Academy-ff6633?style=flat-square)
![Labs](https://img.shields.io/badge/Labs_Completed-37-2ea44f?style=flat-square)
![Language](https://img.shields.io/badge/Docs-IT_%7C_EN-0969da?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-AI_Hacking-8957e5?style=flat-square)

> Tutto il materiale deriva da laboratori didattici. Usa queste tecniche solo dove sei autorizzato.

**Progetto collegato:** [ai-optimization-lab](https://github.com/piacentilorenzo000-pixel/ai-optimization-lab), LLM locali e cloud per recon, business logic e triage.

[![Access Control](https://img.shields.io/badge/Access_Control-1f6feb?style=for-the-badge)](#-access-control)
[![API Testing](https://img.shields.io/badge/API_Testing-8957e5?style=for-the-badge)](#-api-testing)
[![Authentication & Session](https://img.shields.io/badge/Authentication_%26_Session-d97706?style=for-the-badge)](#-authentication--session)
[![Business Logic](https://img.shields.io/badge/Business_Logic-0d9488?style=for-the-badge)](#-business-logic)

[📊 Avanzamento](#-avanzamento) · [📚 Cheatsheet](#-cheatsheet)

## 📊 Avanzamento

| Modulo | 🟢 Apprentice | 🟡 Practitioner | 🔴 Expert | Stato |
| :--- | :---: | :---: | :---: | :--- |
| 🔐 [Access Control](#-access-control) | 9 / 9 | 4 / 4 | — | ✅ Completato |
| 🔌 [API Testing](#-api-testing) | 1 / 1 | 3 / 3 | 1 / 1 | ✅ Completato |
| 🔑 [Authentication & Session](#-authentication--session) | 3 / 3 | 5 / 9 | — | ⏸️ In pausa |
| 🧠 [Business Logic](#-business-logic) | 4 / 4 | 7 / 7 | 0 / 1 | ⏳ Expert da fare |
| **Totale** | | | | **37 lab** |

## 📚 Cheatsheet

| Scheda | Contenuto |
| :--- | :--- |
| [Metodi (Verbi) HTTP e Funzioni](cheatsheets/metodi-http.md) | Tabella completa di proprietà (*Safe*, *Idempotenza*), trucchi per Burp Repeater e header di override. |
| [Glossario Tecnico: Web Security & Protocollo HTTP](cheatsheets/glossario-tecnico.md) | Definizioni pratiche di *Endpoint*, *Framework*, *Stateless*, *Parameter-agnostic*, AuthN/AuthZ e controlli fragili. |
| [Server-Side Parameter Pollution (SSPP) & Mappatura API](cheatsheets/server-side-parameter-pollution.md) | Tabella caratteri URL-encoded (`%26`, `%23`), flusso interno e playbook errori in Burp Repeater. |
| [Authentication & Session: Enumerazione, 2FA, Cookie & Reset](cheatsheets/authentication-session.md) | Modalità Burp Intruder (*Sniper*, *Pitchfork*, *Grep - Match*) e vettori ad alta resa su login, sessioni e password reset. |

## 🔐 Access Control

9 Apprentice e 4 Practitioner, completati · [Indice del modulo](access-control/README.md)

| # | Lab | Livello |
| :-: | :--- | :--- |
| 01 | [Funzionalità admin non protetta](access-control/01-unprotected-admin.md) | 🟢 Apprentice |
| 02 | [Funzionalità admin non protetta con URL imprevedibile](access-control/02-unpredictable-admin-url.md) | 🟢 Apprentice |
| 03 | [Ruolo utente controllato tramite parametro della richiesta](access-control/03-user-role-request-parameter.md) | 🟢 Apprentice |
| 04 | [Il ruolo utente può essere modificato nel profilo utente](access-control/04-user-role-can-be-modified-in-user-profile.md) | 🟢 Apprentice |
| 05 | [User ID controllato tramite parametro della richiesta](access-control/05-user-id-controlled-by-request-parameter.md) | 🟢 Apprentice |
| 06 | [User ID controllato tramite parametro della richiesta, con ID utente imprevedibili](access-control/06-user-id-controlled-by-request-parameter-unpredictable-ids.md) | 🟢 Apprentice |
| 07 | [User ID controllato tramite parametro della richiesta con data leakage nel redirect](access-control/07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md) | 🟢 Apprentice |
| 08 | [User ID controllato tramite parametro della richiesta in POST](access-control/08-user-id-controlled-by-request-parameter-in-post.md) | 🟢 Apprentice |
| 09 | [Insecure direct object references nelle trascrizioni delle chat](access-control/09-idor-chat-transcripts.md) | 🟢 Apprentice |
| 10 | [Il controllo d'accesso basato su URL può essere aggirato](access-control/10-url-based-access-control-can-be-circumvented.md) | 🟡 Practitioner |
| 11 | [Il controllo d'accesso basato sul metodo può essere aggirato](access-control/11-controllo-accesso-metodo.md) | 🟡 Practitioner |
| 12 | [Processo multi-step senza controllo d'accesso su uno step](access-control/12-multi-step-process-no-access-control-on-one-step.md) | 🟡 Practitioner |
| 13 | [Controllo d'accesso basato sul Referer](access-control/13-referer-based-access-control.md) | 🟡 Practitioner |

<details>
<summary>Bilancio finale: Apprentice</summary>

Ho completato tutti e 9 i laboratori di livello Apprentice. Nel complesso il percorso è filato liscio, con gli unici due veri rallentamenti nei **Lab 05** e **Lab 08**: in entrambi i casi la logica d'attacco era corretta fin da subito, ma sono rimasto bloccato per banali sviste di ortografia nei parametri e nei valori inseriti (ad esempio scrivere `admin` al posto di `administrator`).

Da questa prima fase porto a casa due lezioni concrete:
* **Precisione tecnica e linguaggio formale:** verificare sempre la sintassi esatta attesa dall'applicazione (nomi utente, parametri, percorsi) prima di fare ipotesi complesse o cambiare strategia su Burp Repeater.
* **Pensiero laterale:** non fermarsi all'interfaccia visibile, ma osservare i dettagli indiretti delle risposte del server — come numeri sequenziali negli URL dei file (`2.txt` che suggerisce l'esistenza di `1.txt`), redirect o campi precompilati nel codice sorgente.

</details>

<details>
<summary>Bilancio finale: Practitioner</summary>

Ho completato anche i laboratori di livello Practitioner chiudendo il cerchio su Access Control.
In questi lab ho imparato a sfruttare e capire meglio i termini tecnici dell'Access Control e sono riuscito a sviluppare l'abilità di risolvere automaticamente i problemi più semplici e già visti e abusarne, lasciandomi così tempo extra per approfondire meglio i meccanismi sottostanti.

</details>

## 🔌 API Testing

1 Apprentice, 3 Practitioner e 1 Expert, completati · [Indice del modulo](api-testing/README.md)

| # | Lab | Livello |
| :-: | :--- | :--- |
| 01 | [Sfruttamento di un endpoint API tramite la documentazione](api-testing/01-exploiting-api-endpoint-using-documentation.md) | 🟢 Apprentice |
| 02 | [Server-Side Parameter Pollution nella query string](api-testing/02-exploiting-server-side-parameter-pollution-in-query-string.md) | 🟡 Practitioner |
| 03 | [Individuazione e sfruttamento di un endpoint API inutilizzato](api-testing/03-finding-and-exploiting-unused-api-endpoint.md) | 🟡 Practitioner |
| 04 | [Sfruttamento di una vulnerabilità di mass assignment](api-testing/04-exploiting-a-mass-assignment-vulnerability.md) | 🟡 Practitioner |
| 05 | [Sfruttamento della server-side parameter pollution in un URL REST](api-testing/05-exploiting-server-side-parameter-pollution-in-a-rest-url.md) | 🔴 Expert |

<details>
<summary>Bilancio finale: Practitioner</summary>

Ho completato tutti e 3 i laboratori Practitioner (SSPP nella query string, method switching su endpoint inutilizzati e Mass Assignment nel checkout), consolidando la lettura delle risposte API e la precisione nella costruzione dei payload JSON in Burp Repeater.

</details>

<details>
<summary>Bilancio finale: Expert</summary>

Ho chiuso anche il laboratorio Expert sulla Server-Side Parameter Pollution nei path RESTful, ma con estrema difficoltà: arrivare a combinare il path traversal (`../../`) per uscire da `v2` e rientrare nella vecchia `v1` scoperta tramite `openapi.json` ha richiesto parecchia fatica. Proprio per questo, nei prossimi giorni tornerò ad approfondire meglio a mente fresca la normalizzazione dei path e il routing interno tra versioni API.

</details>

## 🔑 Authentication & Session

3 Apprentice completati, 5 Practitioner su 9 · [Indice del modulo](authentication-session/README.md)

| # | Lab | Livello | Stato |
| :-: | :--- | :--- | :--- |
| 01 | [Enumerazione username tramite risposte diverse](authentication-session/01-username-enumeration-different-responses.md) | 🟢 Apprentice | ✅ Completato |
| 02 | [Bypass semplice della 2FA](authentication-session/02-2fa-simple-bypass.md) | 🟢 Apprentice | ✅ Completato |
| 03 | [Logica difettosa nel reset della password](authentication-session/03-password-reset-broken-logic.md) | 🟢 Apprentice | ✅ Completato |
| 04 | [Enumerazione username tramite risposte leggermente diverse](authentication-session/04-username-enumeration-subtly-different-responses.md) | 🟡 Practitioner | ✅ Completato |
| 05 | [Enumerazione username tramite tempi di risposta](authentication-session/05-username-enumeration-response-timing.md) | 🟡 Practitioner | ✅ Completato |
| 06 | [Protezione brute-force difettosa: blocco IP](authentication-session/06-broken-brute-force-ip-block.md) | 🟡 Practitioner | ✅ Completato |
| 07 | [Enumerazione username tramite blocco account](authentication-session/07-username-enumeration-account-lock.md) | 🟡 Practitioner | ✅ Completato |
| 08 | [Logica difettosa nella 2FA](authentication-session/08-2fa-broken-logic.md) | 🟡 Practitioner | ✅ Completato |
| 09 | Brute-force del cookie stay-logged-in | 🟡 Practitioner | ⏸️ In pausa |
| 10 | Cracking offline della password | 🟡 Practitioner | ⏸️ In pausa |
| 11 | Avvelenamento del reset password tramite middleware | 🟡 Practitioner | ⏸️ In pausa |
| 12 | Brute-force della password tramite cambio password | 🟡 Practitioner | ⏸️ In pausa |

> **In pausa:** focus su **Business Logic**; Lab `09–12` fermi.

## 🧠 Business Logic

4 Apprentice e 7 Practitioner completati, Expert da fare · [Indice del modulo](business-logic/README.md)

| # | Lab | Livello | Stato |
| :-: | :--- | :--- | :--- |
| 01 | [Eccessiva fiducia nei controlli lato client](business-logic/01-excessive-trust-in-client-side-controls.md) | 🟢 Apprentice | ✅ Completato |
| 02 | [Vulnerabilità di logica di alto livello](business-logic/02-high-level-logic-vulnerability.md) | 🟢 Apprentice | ✅ Completato |
| 03 | [Controlli di sicurezza incoerenti](business-logic/03-inconsistent-security-controls.md) | 🟢 Apprentice | ✅ Completato |
| 04 | [Applicazione difettosa delle regole di business](business-logic/04-flawed-enforcement-of-business-rules.md) | 🟢 Apprentice | ✅ Completato |
| 05 | [Vulnerabilità di logica di basso livello](business-logic/05-low-level-logic-flaw.md) | 🟡 Practitioner | ✅ Completato |
| 06 | [Gestione incoerente di input eccezionali](business-logic/06-inconsistent-handling-of-exceptional-input.md) | 🟡 Practitioner | ✅ Completato |
| 07 | [Isolamento debole su endpoint dual-use](business-logic/07-weak-isolation-on-dual-use-endpoint.md) | 🟡 Practitioner | ✅ Completato |
| 08 | [Validazione insufficiente del flusso di lavoro](business-logic/08-insufficient-workflow-validation.md) | 🟡 Practitioner | ✅ Completato |
| 09 | [Bypass autenticazione tramite macchina a stati difettosa](business-logic/09-authentication-bypass-via-flawed-state-machine.md) | 🟡 Practitioner | ✅ Completato |
| 10 | [Vulnerabilità logica di denaro infinito](business-logic/10-infinite-money-logic-flaw.md) | 🟡 Practitioner | ✅ Completato |
| 11 | [Bypass autenticazione tramite oracle di cifratura](business-logic/11-authentication-bypass-via-encryption-oracle.md) | 🟡 Practitioner | ✅ Completato (con walkthrough) |
| 12 | Bypass controlli di accesso tramite parsing email | 🔴 Expert | ⏳ Da fare |
