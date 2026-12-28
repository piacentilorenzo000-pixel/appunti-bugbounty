**Italiano** · [English](../en/cheatsheets/technical-glossary.md) · [Indice generale](../README.md)

# Glossario Tecnico: Web Security & Protocollo HTTP

> [!NOTE]
> **Perché questo file:** raccolta pratica dei concetti chiave di architettura web, HTTP, controllo d'accesso e API testing spiegati in modo diretto e operativo, per avere sempre chiaro cosa succede tra client, proxy e server durante l'analisi di un target.

**Indice rapido:** [1. Architettura & HTTP](#1-architettura-web--anatomia-http) · [2. Verbi & Header](#2-verbi-http--header-di-controllo) · [3. Controllo d'Accesso](#3-controllo-daccesso--autenticazione) · [4. API Testing](#4-api-testing--vulnerabilità-applicative)

## 1. Architettura Web & Anatomia HTTP

### Anatomia di una richiesta HTTP
Una richiesta HTTP si divide in **tre zone distinte** separate da una riga vuota:

```http
GET /api/ordini?stato=attivo HTTP/2   <-- 1. Request Line (Metodo + Path + Query String)
Host: esempio.com                     <-- 2. Headers (Metadati, Cookie, Content-Type)
Cookie: session=xyz123

                                      <-- (Riga vuota obbligatoria)
{"note": "consegna rapida"}          <-- 3. Body (Presente soprattutto in POST, PUT, PATCH)
```

### Componenti principali
| Termine · Cosa significa in pratica |
| :--- |
| **Front-End / Reverse Proxy / WAF**<br>Riceve il traffico da Internet, bilancia il carico e applica filtri perimetrali sugli URL.<br>*Rischio o dettaglio operativo:* Può interpretare path, codifiche o header in modo diverso dal back-end (*parsing discrepancy*). |
| **Server Applicativo (Back-End)**<br>Esegue la logica di business, interroga il database e gestisce permessi e API.<br>*Rischio o dettaglio operativo:* Se si fida ciecamente dei filtri del front-end o di header interni, lascia varchi diretti. |
| **Endpoint**<br>Percorso URL preciso (es. `/login`, `/profilo`, `/api/user/carlos`) dietro cui il server espone una risorsa o funzione.<br>*Rischio o dettaglio operativo:* Controlla sempre come risponde a metodi diversi e a variazioni del path. |
| **Framework (Back-End)**<br>Struttura software lato server (es. *Express*, *Spring*, *Django*, *Laravel*) che gestisce routing, sessioni e parsing JSON.<br>*Rischio o dettaglio operativo:* Il comportamento di default su binding e parametri spesso fa la differenza. |
| **Stateless (Senza stato)**<br>HTTP non salva memoria tra una richiesta e la successiva; l'identità arriva a ogni chiamata via cookie o token (`Authorization`).<br>*Rischio o dettaglio operativo:* Nei flussi *multi-step*, se l'ultimo step non verifica i precedenti, puoi saltarli. |
| **Front-end JS Bundle Analysis**<br>Lettura dei file `.js` caricati dal browser nella *HTTP history* per trovare rotte API, campi interni e URL costruiti dal client.<br>*Rischio o dettaglio operativo:* Esempio: `data.result -> /forgot-password?reset_token=`. |

## 2. Verbi HTTP & Header di Controllo

### Proprietà dei metodi HTTP
* **Safe (Sicuro):** serve per leggere senza alterare lo stato del server (`GET`, `HEAD`, `OPTIONS`). Nella pratica alcune app modificano dati anche su `GET`.
* **Parameter-Agnostic:** comportamento dei framework che raccolgono parametri da *query string* e *body* in un unico contenitore, permettendo a verbi diversi (es. `GET` al posto di `POST`) di attivare la stessa logica.
* **HTTP Method Switching:** cambiare il verbo HTTP su una rotta nota (es. `GET -> PATCH` o `DELETE`) per scoprire funzioni non esposte dal front-end.

### Idempotenza in pratica
| Richiesta | Effetto ripetendo la chiamata più volte |
| :--- | :--- |
| `DELETE /api/utenti/42` | **Idempotente?** Sì<br>La prima chiamata elimina l'utente `42`; dalle successive lo stato finale non cambia. |
| `PUT /api/utenti/42` (`nome=Luca`) | **Idempotente?** Sì<br>Impostare il nome su `Luca` una o cinque volte produce lo stesso identico stato. |
| `POST /api/ordini` | **Idempotente?** No<br>Inviare due volte la richiesta crea due ordini distinti nel database. |

### Header e status code utili
| Termine · Uso / Significato |
| :--- |
| **Routing Override**<br>Header che sovrascrivono il percorso URL letto dall'applicazione rispetto alla *Request Line*.<br>*Esempio pratico:* `X-Original-URL`, `X-Rewrite-URL` |
| **Method Override**<br>Header che cambiano il verbo HTTP interpretato dal framework.<br>*Esempio pratico:* `X-HTTP-Method-Override`, `X-HTTP-Method`, `X-Method-Override` |
| **405 Method Not Allowed & `Allow`**<br>Indica che la rotta esiste ma rifiuta il verbo; l'header `Allow` elenca spesso i metodi accettati.<br>*Esempio pratico:* `Allow: GET, PATCH, OPTIONS` |
| **415 Unsupported Media Type & `Content-Type`**<br>Il metodo è attivo, ma il parser richiede un formato specifico del body dichiarato via `Content-Type`.<br>*Esempio pratico:* `Content-Type: application/json` |
| **URL Encoding (`%26` e `%23`)**<br>Codifica percentuale dei caratteri riservati (`%26` per `&`, `%23` per `#`) così il parser non li tronca prima del back-end.<br>*Esempio pratico:* `username=admin%26field=reset_token%23` |

## 3. Controllo d'Accesso & Autenticazione

### Autenticazione vs Autorizzazione
| Concetto · Domanda chiave |
| :--- |
| **Autenticazione (`AuthN`)**<br>*Chi sei?*<br>*Esempio pratico:* Login con credenziali e rilascio del cookie di sessione o token. |
| **Autorizzazione (`AuthZ`)**<br>*Cosa hai il permesso di fare?*<br>*Esempio pratico:* Un utente autenticato può leggere il proprio profilo, ma non cancellare quello di altri. |

### Escalation & difese fragili
* **Privilege Escalation Verticale:** un utente standard accede a funzioni di un ruolo superiore (es. pannello `admin`).
* **Privilege Escalation Orizzontale:** un utente accede o modifica risorse di un altro utente con pari privilegi.
* **IDOR (*Insecure Direct Object Reference*):** uso di un identificativo diretto (ID numerico, username, nome file) per accedere a una risorsa senza verificare che il richiedente ne sia il proprietario.

| Difesa fragile · Come funziona |
| :--- |
| **URL-based**<br>Blocca un path solo sul proxy front-end.<br>*Perché fallisce:* Aggirabile con header di riscrittura (`X-Original-URL`) o varianti di path. |
| **Method-based**<br>Protegge un endpoint solo su un verbo (es. `POST`).<br>*Perché fallisce:* Esposto su altri metodi (`GET`, `HEAD`, `PATCH`, `DELETE`) o via *method override*. |
| **Referer-based**<br>Controlla l'header `Referer` inviato dal browser.<br>*Perché fallisce:* Qualsiasi client o proxy può modificare liberamente l'header nella richiesta. |

## 4. API Testing & Vulnerabilità Applicative

| Termine · Cos'è e come si riconosce |
| :--- |
| **Mass Assignment (Auto-binding)**<br>Il framework associa automaticamente i campi del body (es. JSON) alle proprietà di un oggetto interno senza filtrarli.<br>*Ambito:* `API Testing`<br>*Esempio pratico:* Inviare `"isAdmin": true` in una `PATCH`/`POST` |
| **Allowlist**<br>Elenco esplicito degli unici campi o valori consentiti in ingresso; è la difesa principale contro il *Mass Assignment*.<br>*Ambito:* `API Testing` / `AuthZ`<br>*Esempio pratico:* `allowed_fields = ["bio", "timezone"]` |
| **Hidden Parameters**<br>Campi presenti nel modello dati interno (o nella query interna verso un'API) non mostrati nella UI ma accettati dal back-end.<br>*Ambito:* `API Testing`<br>*Esempio pratico:* `"is_featured": true` |
| **RESTful API**<br>Architettura basata su risorse identificate da URL dove l'azione dipende dal verbo HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).<br>*Ambito:* `API Testing`<br>*Esempio pratico:* `PATCH /api/products/1/price` |
| **Server-Side Parameter Pollution (SSPP)**<br>Iniezione di caratteri o parametri non filtrati nell'input utente che finiscono dentro una richiesta interna verso un'API di back-end.<br>*Ambito:* `API Testing`<br>*Esempio pratico:* `username=administrator%26field=reset_token%23` |

> [!TIP]
> **Regola operativa:** non fidarti mai di ciò che l'interfaccia grafica nasconde o disabilita. Controlla sempre cosa accetta davvero l'endpoint in **Burp Repeater**.
