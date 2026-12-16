🇮🇹 **Italiano** · [🇬🇧 English Version](README.en.md)

# 🛡️ Appunti Bug Bounty & Web Security

> Raccolta personale di metodologie di test, appunti tecnici e write-up ragionati dei laboratori **PortSwigger Web Security Academy**.

![Platform](https://img.shields.io/badge/Platform-PortSwigger_Academy-ff6633?style=flat-square)
![Labs](https://img.shields.io/badge/Labs_Completed-21-2ea44f?style=flat-square)
![Language](https://img.shields.io/badge/Docs-IT_%7C_EN-0969da?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

---

## 📊 Avanzamento Percorso

| Modulo | Livello | Stato | Progresso |
| :--- | :--- | :---: | :---: |
| 🔐 **Access Control** | Apprentice | ✅ Completato | `9 / 9` |
| 🔐 **Access Control** | Practitioner | ✅ Completato | `4 / 4` |
| 🔌 **API Testing** | Apprentice | ✅ Completato | `1 / 1` |
| 🔌 **API Testing** | Practitioner | ✅ Completato | `3 / 3` |
| 🔌 **API Testing** | Expert | ✅ Completato | `1 / 1` |
| 🔑 **Authentication & Session** | Apprentice | ✅ Completato | `3 / 3` |
| 🔑 **Authentication & Session** | Practitioner | ⏳ Da iniziare | `0 / 9` |

---

## 📚 Risorse & Cheatsheet

* 📘 **[Metodi (Verbi) HTTP e Funzioni](cheatsheets/metodi-http.md)** — Tabella completa di proprietà (*Safe*, *Idempotenza*), trucchi per Burp Repeater e header di override.
* 📖 **[Glossario Tecnico: Web Security & Protocollo HTTP](cheatsheets/glossario-tecnico.md)** — Definizioni pratiche di *Endpoint*, *Framework*, *Stateless*, *Parameter-agnostic*, AuthN/AuthZ e controlli fragili.
* 🧩 [Server-Side Parameter Pollution (SSPP) & Mappatura API](cheatsheets/server-side-parameter-pollution.md) — Tabella caratteri URL-encoded (`%26`, `%23`), flusso interno e playbook errori in Burp Repeater.
* 🔑 [Authentication & Session: Enumerazione, 2FA, Cookie & Reset](cheatsheets/authentication-session.md) — Modalità Burp Intruder (*Sniper*, *Pitchfork*, *Grep - Match*) e vettori ad alta resa su login, sessioni e password reset.

---

## 🗂️ Indice degli Argomenti

### 🔐 Access Control

#### 🟢 Apprentice — Completato (`9 / 9`)

- [01 - Funzionalità admin non protetta](access-control/01-unprotected-admin.md)
- [02 - Funzionalità admin non protetta con URL imprevedibile](access-control/02-unpredictable-admin-url.md)
- [03 - Ruolo utente controllato tramite parametro della richiesta](access-control/03-user-role-request-parameter.md)
- [04 - Il ruolo utente può essere modificato nel profilo utente](access-control/04-user-role-can-be-modified-in-user-profile.md)
- [05 - User ID controllato tramite parametro della richiesta](access-control/05-user-id-controlled-by-request-parameter.md)
- [06 - User ID controllato tramite parametro della richiesta, con ID utente imprevedibili](access-control/06-user-id-controlled-by-request-parameter-unpredictable-ids.md)
- [07 - User ID controllato tramite parametro della richiesta con data leakage nel redirect](access-control/07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md)
- [08 - User ID controllato tramite parametro della richiesta in POST](access-control/08-user-id-controlled-by-request-parameter-in-post.md)
- [09 - Insecure direct object references nelle trascrizioni delle chat](access-control/09-idor-chat-transcripts.md)

> 📝 **Bilancio finale – Modulo Apprentice (Access Control)**
>
> Ho completato tutti e 9 i laboratori di livello Apprentice. Nel complesso il percorso è filato liscio, con gli unici due veri rallentamenti nei **Lab 05** e **Lab 08**: in entrambi i casi la logica d'attacco era corretta fin da subito, ma sono rimasto bloccato per banali sviste di ortografia nei parametri e nei valori inseriti (ad esempio scrivere `admin` al posto di `administrator`).
>
> Da questa prima fase porto a casa due lezioni concrete:
> * **Precisione tecnica e linguaggio formale:** verificare sempre la sintassi esatta attesa dall'applicazione (nomi utente, parametri, percorsi) prima di fare ipotesi complesse o cambiare strategia su Burp Repeater.
> * **Pensiero laterale:** non fermarsi all'interfaccia visibile, ma osservare i dettagli indiretti delle risposte del server — come numeri sequenziali negli URL dei file (`2.txt` che suggerisce l'esistenza di `1.txt`), redirect o campi precompilati nel codice sorgente.

#### 🟡 Practitioner — Completato (`4 / 4`)

* [04 - Enumerazione username tramite risposte leggermente diverse](authentication-session/README.md#04---enumerazione-username-tramite-risposte-leggermente-diverse)
- [10 - Il controllo d'accesso basato su URL può essere aggirato](access-control/10-url-based-access-control-can-be-circumvented.md)
- [11 - Il controllo d'accesso basato sul metodo può essere aggirato](access-control/11-controllo-accesso-metodo.md)
- [12 - Processo multi-step senza controllo d'accesso su uno step](access-control/12-multi-step-process-no-access-control-on-one-step.md)
- [13 - Controllo d'accesso basato sul Referer](access-control/13-referer-based-access-control.md)

> 📝 **Bilancio finale — Modulo Practitioner (Access Control)**
> Ho completato anche i laboratori di livello Practitioner chiudendo il cerchio su Access Control.
> In questi lab ho imparato a sfruttare e capire meglio i termini tecnici dell'Access Control e sono riuscito a sviluppare l'abilità di risolvere automaticamente i problemi più semplici e già visti e abusarne, lasciandomi così tempo extra per approfondire meglio i meccanismi sottostanti.

---

### 🔌 API Testing

#### 🟢 Apprentice — Completato (`1 / 1`)

* [01 - Sfruttamento di un endpoint API tramite la documentazione](api-testing/01-exploiting-api-endpoint-using-documentation.md)

#### 🟡 Practitioner — Completato (`3 / 3`)

* [02 - Server-Side Parameter Pollution nella query string](api-testing/02-exploiting-server-side-parameter-pollution-in-query-string.md)
* [03 - Individuazione e sfruttamento di un endpoint API inutilizzato](api-testing/03-finding-and-exploiting-unused-api-endpoint.md)
* [04 - Sfruttamento di una vulnerabilità di mass assignment](api-testing/04-exploiting-a-mass-assignment-vulnerability.md)

> 📄 **Bilancio finale — Modulo Practitioner (API Testing)** Ho completato tutti e 3 i laboratori Practitioner (SSPP nella query string, method switching su endpoint inutilizzati e Mass Assignment nel checkout), consolidando la lettura delle risposte API e la precisione nella costruzione dei payload JSON in Burp Repeater.

#### 🔴 Expert — Completato (`1 / 1`)

* [05 - Sfruttamento della server-side parameter pollution in un URL REST](api-testing/05-exploiting-server-side-parameter-pollution-in-a-rest-url.md)

> 📄 **Bilancio finale — Modulo Expert (API Testing)** Ho chiuso anche il laboratorio Expert sulla Server-Side Parameter Pollution nei path RESTful, ma con estrema difficoltà: arrivare a combinare il path traversal (`../../`) per uscire da `v2` e rientrare nella vecchia `v1` scoperta tramite `openapi.json` ha richiesto parecchia fatica. Proprio per questo, nei prossimi giorni tornerò ad approfondire meglio a mente fresca la normalizzazione dei path e il routing interno tra versioni API.

---

### 🔑 Authentication & Session

🟢 **Apprentice — In corso (`3 / 4`)**

* [01 - Enumerazione username tramite risposte diverse](authentication-session/README.md#01---enumerazione-username-tramite-risposte-diverse)
* [02 - Bypass semplice della 2FA](authentication-session/README.md#02---bypass-semplice-della-2fa)
* [03 - Logica difettosa nel reset della password](authentication-session/README.md#03---logica-difettosa-nel-reset-della-password)

🟡 **Practitioner — Da iniziare (`0 / 9`)**

* [05 - Enumerazione username tramite tempi di risposta](authentication-session/README.md#05---enumerazione-username-tramite-tempi-di-risposta)
* [06 - Protezione brute-force difettosa: blocco IP](authentication-session/README.md#06---protezione-brute-force-difettosa-blocco-ip)
* [07 - Enumerazione username tramite blocco account](authentication-session/README.md#07---enumerazione-username-tramite-blocco-account)
* [08 - Protezione brute-force difettosa: credenziali multiple per richiesta](authentication-session/README.md#08---protezione-brute-force-difettosa-credenziali-multiple-per-richiesta)
* [09 - Logica difettosa nella 2FA](authentication-session/README.md#09---logica-difettosa-nella-2fa)
* [10 - Brute-force del cookie stay-logged-in](authentication-session/README.md#10---brute-force-del-cookie-stay-logged-in)
* [11 - Cracking offline della password](authentication-session/README.md#11---cracking-offline-della-password)
* [12 - Avvelenamento del reset password tramite middleware](authentication-session/README.md#12---avvelenamento-del-reset-password-tramite-middleware)
