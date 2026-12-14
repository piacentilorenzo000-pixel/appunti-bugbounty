# Glossario Tecnico: Web Security & Protocollo HTTP

> **Perché questo file:** Quando studi sicurezza web e analizzi richieste HTTP, capita spesso di incontrare termini tecnici che nei manuali vengono spiegati in modo troppo astratto. Ho raccolto qui le definizioni chiave con esempi pratici e un linguaggio diretto, così da avere sempre chiaro cosa succede davvero dietro le quinte tra client, proxy e server.

---

## 1. Architettura Web & Anatomia HTTP

* **Endpoint:** È il percorso URL preciso (es. `/login`, `/profilo`, `/api/ordini`) dietro cui il server espone una determinata funzionalità. Puoi immaginarlo come uno specifico "sportello" dentro un grande edificio (`https://esempio.com`): a seconda dello sportello a cui bussi e dei dati che presenti, il server esegue un'azione diversa.
* **Framework (Back-End):** È l'"impalcatura" software con cui viene costruito il lato server di un'applicazione (es. *Express* per Node.js, *Spring* per Java, *Django* per Python, *Laravel* per PHP). Fornisce già pronti gli strumenti per gestire URL, cookie, sessioni e richieste HTTP, facendo da "centralinista" tra la rete e il codice scritto dagli sviluppatori.
* **Stateless (Protocollo senza stato):** HTTP non ha memoria propria: ogni richiesta viaggia in modo completamente indipendente da quella prima e da quella dopo. Per capire chi sei tra una pagina e l'altra, il server deve appoggiarsi a meccanismi esterni come i cookie di sessione o i token. Nei flussi a più passaggi (*multi-step*), questa caratteristica è critica: se l'ultimo passaggio non ricontrolla chi sei, si fida ciecamente del fatto che tu abbia completato i passaggi precedenti.
* **Front-End / Reverse Proxy vs Back-End:** Molte applicazioni moderne sono divise su due livelli. Davanti c'è un **reverse proxy / WAF** (front-end) che riceve il traffico da Internet, filtra gli URL o bilancia il carico; dietro c'è il **server applicativo** (back-end) che esegue il codice vero e proprio. Se i due livelli interpretano la stessa richiesta in modo diverso (*parsing discrepancy*), si creano varchi di sicurezza.
* **Request Line, Query String e Body:** Sono le tre zone principali di una richiesta HTTP:
  * **Request Line (prima riga):** contiene il verbo HTTP, il percorso e l'eventuale query string (es. `GET /prodotti?id=10 HTTP/2`).
  * **Query String:** i parametri accodati all'URL dopo il punto interrogativo (`?chiave=valore&altro=1`), visibili direttamente nella prima riga.
  * **Body (corpo):** la sezione in fondo alla richiesta (separata dagli header da una riga vuota) usata soprattutto da `POST`, `PUT` e `PATCH` per inviare dati strutturati o moduli.

---

## 2. Proprietà e Comportamento dei Verbi HTTP

* **Safe (Metodo Sicuro):** Un metodo HTTP è definito *safe* se, per specifica, serve solo a leggere informazioni senza modificare lo stato del server (es. `GET`, `HEAD`, `OPTIONS`). Nella pratica, applicazioni scritte con poca cura eseguono azioni o modifiche sul database anche tramite semplici richieste `GET`.
* **Idempotente:** Un'operazione è *idempotente* quando ripeterla 10 volte di fila con gli stessi identici parametri lascia il server nello stesso identico stato della prima esecuzione:
  * `DELETE /utenti/42` è **idempotente**: la prima volta elimina l'utente `42`; dalla seconda volta in poi l'utente resta comunque eliminato.
  * `PUT /utenti/42` (con `nome=Luca`) è **idempotente**: impostare il nome su `Luca` una o cinque volte produce lo stesso risultato finale.
  * `POST /ordini` **non** è idempotente: inviarlo due volte crea due ordini distinti.
* **Parameter-Agnostic:** Indica il comportamento di molti framework back-end che, per comodità dello sviluppatore, raccolgono tutti i parametri in arrivo (sia dalla *query string* sia dal *body*) in un unico contenitore unificato, senza controllare quale verbo HTTP li abbia trasportati. Questo permette a verbi diversi (es. `GET` invece di `POST`) di attivare la stessa identica funzione.
* **Header di Override (Routing & Method Override):** Header HTTP non standard accettati da alcuni framework o proxy per sovrascrivere il percorso o il verbo indicato nella prima riga della richiesta:
  * *Routing override:* `X-Original-URL`, `X-Rewrite-URL` (cambiano il percorso interno letto dal back-end).
  * *Method override:* `X-HTTP-Method-Override`, `X-HTTP-Method`, `X-Method-Override` (cambiano il verbo HTTP interpretato dal server).

---

## 3. Controllo d'Accesso & Vulnerabilità

* **Autenticazione (AuthN) vs Autorizzazione (AuthZ):**
  * **Autenticazione:** verifica *chi sei* (es. login con username e password, rilascio del cookie di sessione).
  * **Autorizzazione:** verifica *cosa hai il permesso di fare* una volta autenticato (es. un utente normale può leggere il proprio profilo, ma non può accedere al pannello admin).
* **Privilege Escalation (Verticale vs Orizzontale):**
  * **Verticale:** un utente con pochi privilegi riesce a eseguire azioni o accedere a funzioni riservate a un ruolo superiore (es. da utente standard ad amministratore).
  * **Orizzontale:** un utente riesce ad accedere o modificare dati appartenenti a un altro utente con il suo stesso livello di privilegi (es. leggere le fatture o i messaggi di un altro account).
* **IDOR (Insecure Direct Object Reference):** Forma comune di privilege escalation orizzontale (o verticale) in cui l'applicazione usa un identificativo diretto (un ID numerico, uno username, il nome di un file) per recuperare una risorsa senza verificare lato server che l'utente loggato sia effettivamente autorizzato a vederla.
* **Controllo d'Accesso Fragile (URL-based, Method-based, Referer-based):** Difese lato server che, invece di verificare i permessi reali dell'utente sulla risorsa richiesta, legano il blocco a condizioni facilmente aggirabili:
  * *URL-based:* blocca un percorso solo sul proxy front-end, ignorando gli header di riscrittura del back-end.
  * *Method-based:* protegge un endpoint solo su un verbo HTTP specifico (es. `POST`), lasciandolo esposto su altri verbi (`GET`, `HEAD`, ecc.).
  * *Referer-based:* controlla l'header `Referer` inviato dal browser per verificare da quale pagina arriva l'utente, dimenticando che qualsiasi header client può essere falsificato liberamente.
