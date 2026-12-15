# 📖 Glossario Tecnico: Web Security & Protocollo HTTP

> [!NOTE]
> **Perché questo file:** raccolta pratica dei concetti chiave di architettura web, protocollo HTTP e controllo d'accesso spiegati in modo diretto e operativo, per avere sempre chiaro cosa succede tra client, proxy e server durante l'analisi di un target.

---

## 1. 🏗️ Architettura Web & Anatomia HTTP

### Anatomia di una richiesta HTTP
Una richiesta HTTP è divisa in **tre zone distinte** separate da una riga vuota:

    GET /api/ordini?stato=attivo HTTP/2        <-- 1. Request Line (Metodo + Path + Query String)
    Host: esempio.com                          <-- 2. Headers (Metadati, Cookie, Content-Type)
    Cookie: session=xyz123
                                               <-- (Riga vuota obbligatoria)
    {"note": "consegna rapida"}                <-- 3. Body (Presente soprattutto in POST, PUT, PATCH)

### Front-End / Reverse Proxy vs Back-End

| Livello | Ruolo nell'architettura | Rischio di sicurezza |
| :--- | :--- | :--- |
| **Front-End / Reverse Proxy / WAF** | Riceve il traffico da Internet, bilancia il carico e applica filtri perimetrali sugli URL. | Può interpretare path, codifiche o header in modo diverso dal back-end (*parsing discrepancy*). |
| **Server Applicativo (Back-End)** | Esegue la logica di business, interroga il database e gestisce permessi e API. | Se si fida ciecamente dei filtri del front-end o di header interni, lascia varchi diretti. |

### Concetti fondamentali
* **Endpoint:** percorso URL preciso (es. `/login`, `/profilo`, `/api/user/carlos`) dietro cui il server espone una specifica funzionalità o risorsa.
* **Framework (Back-End):** impalcatura software lato server (es. *Express*, *Spring*, *Django*, *Laravel*) che gestisce routing, sessioni, parsing JSON e richieste HTTP.
* **Stateless (Protocollo senza stato):** HTTP non conserva memoria tra una richiesta e la successiva; l'identità dell'utente viene ricostruita a ogni chiamata tramite cookie di sessione o token (`Authorization`). Nei flussi *multi-step*, se l'ultimo passaggio non verifica lo stato precedente, è possibile saltare gli step intermedi.
* **Auto-Binding (Mass Assignment):** meccanismo con cui molti framework mappano automaticamente i campi JSON inviati dal client sulle proprietà interne di un oggetto del database (es. `role`, `is_admin`).

---

## 2. ⚙️ Proprietà e Comportamento dei Verbi HTTP

* **Safe (Metodo Sicuro):** un metodo è *safe* se, per specifica, serve solo a leggere dati senza alterare lo stato del server (`GET`, `HEAD`, `OPTIONS`). Nella pratica, applicativi scritti con poca cura eseguono modifiche anche tramite semplici `GET`.
* **Parameter-Agnostic:** comportamento dei framework che raccolgono tutti i parametri in arrivo (sia dalla *query string* sia dal *body*) in un unico contenitore unificato, permettendo a verbi diversi (`GET` al posto di `POST`) di attivare la stessa logica.

### Idempotenza in pratica

| Richiesta | Idempotente? | Effetto ripetendo la chiamata più volte |
| :--- | :---: | :--- |
| `DELETE /api/utenti/42` | ✅ Sì | La prima chiamata elimina l'utente `42`; dalla seconda in poi lo stato finale non cambia. |
| `PUT /api/utenti/42` (`nome=Luca`) | ✅ Sì | Impostare il nome su `Luca` una o cinque volte produce lo stesso identico stato. |
| `POST /api/ordini` | ❌ No | Inviare due volte la richiesta crea due ordini distinti nel database. |

### Header di Override

| Categoria | Header principali | Effetto sul back-end |
| :--- | :--- | :--- |
| **Routing Override** | `X-Original-URL`, `X-Rewrite-URL` | Sovrascrivono il percorso URL letto dall'applicazione rispetto alla *Request Line*. |
| **Method Override** | `X-HTTP-Method-Override`, `X-HTTP-Method`, `X-Method-Override` | Cambiano il verbo HTTP interpretato dal framework (es. da `POST` a `DELETE`). |

---

## 3. 🛡️ Controllo d'Accesso & Vulnerabilità

### Autenticazione vs Autorizzazione

| Concetto | Domanda chiave | Esempio pratico |
| :--- | :--- | :--- |
| **Autenticazione (`AuthN`)** | *Chi sei?* | Login con username e password e rilascio del cookie di sessione. |
| **Autorizzazione (`AuthZ`)** | *Cosa hai il permesso di fare?* | Un utente autenticato può leggere il proprio profilo, ma non eliminare altri account. |

### Escalation & Controlli Fragili
* **Privilege Escalation Verticale:** un utente standard accede a funzioni riservate a un ruolo superiore (es. pannello `admin`).
* **Privilege Escalation Orizzontale:** un utente accede o modifica dati di un altro utente con lo stesso livello di privilegi.
* **IDOR (*Insecure Direct Object Reference*):** vulnerabilità in cui l'API usa un identificativo diretto (ID numerico, username, nome file) per recuperare una risorsa senza verificare che il chiamante ne sia il proprietario.

| Difesa fragile | Come funziona | Perché fallisce |
| :--- | :--- | :--- |
| **URL-based** | Blocca un path solo sul proxy front-end. | Aggirabile tramite header di riscrittura (`X-Original-URL`) o variazioni di path. |
| **Method-based** | Protegge un endpoint solo su un verbo (es. `POST`). | Esposto su altri metodi (`GET`, `HEAD`, `PATCH`, `DELETE`) o tramite method override. |
| **Referer-based** | Controlla l'header `Referer` inviato dal browser. | Qualsiasi client o proxy può falsificare liberamente l'header nella richiesta. |
| **Allowlist** | API Testing / AuthZ | Lista esplicita degli unici campi, parametri o valori autorizzati a essere accettati e modificati da un endpoint; difesa principale contro il Mass Assignment. *(Es. `allowed_fields = ["bio", "timezone"]`)* |
| **Hidden Parameters (Parametri nascosti)** | API Testing | Attributi presenti nel modello dati interno del back-end (o nella query interna verso un'API) non visibili nella UI ma modificabili o iniettabili nella richiesta. *(Es. `"is_featured": true`)* |
| **RESTful API** | API Testing | Architettura API basata su risorse identificate da percorsi URL uniformi dove l'azione dipende dal verbo HTTP inviato (GET, POST, PUT, PATCH, DELETE). *(Es. `PATCH /api/products/1/price`)* |
| **HTTP Method Switching** | API Testing | Tecnica che consiste nel cambiare il verbo HTTP su una rotta API nota (es. da GET a PATCH o DELETE) per scoprire funzionalità non esposte dal front-end. *(Es. `GET -> PATCH`)* |
| **405 Method Not Allowed & Header Allow** | HTTP / API Testing | Status code che indica che la rotta esiste ma non supporta il verbo inviato; l'header di risposta Allow elenca spesso i metodi accettati dall'endpoint. *(Es. `Allow: GET, PATCH, OPTIONS`)* |
| **415 Unsupported Media Type & Content-Type** | HTTP / API Testing | Status code restituito quando il metodo HTTP è attivo ma il parser richiede un formato specifico del body tramite l'header Content-Type. *(Es. `Content-Type: application/json`)* |
| **Server-Side Parameter Pollution (SSPP)** | API Testing | Iniezione di sintassi o parametri non sanificati nell'input utente che vengono inoltrati in una richiesta interna server-to-server verso un'API di back-end. *(Es. `username=administrator%26field=reset_token%23`)* |
| **URL Encoding (%26 e %23)** | HTTP / SSPP | Codifica percentuale dei caratteri riservati (%26 per &, %23 per #) per evitare che il parser front-end li interpreti prima dell'inoltro al back-end. *(Es. `%26 / %23`)* |
| **Front-end JS Bundle Analysis** | Recon / API Testing | Ispezione dei file .js caricati dal client nella HTTP history per ricavare rotte API, nomi esatti di campi interni e percorsi di redirect. *(Es. `data.result -> /forgot-password?reset_token=`)* |

> [!TIP]
> **Regola operativa:** non fidarti mai di ciò che l'interfaccia grafica nasconde o disabilita. Controlla sempre cosa accetta realmente l'endpoint in **Burp Repeater**.
