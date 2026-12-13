# Lab 10: URL-based access control can be circumvented

## Informazioni Generali

* **Categoria:** Access Control
* **Livello:** Practitioner
* **Obiettivo:** Aggirare il controllo d'accesso basato sull'URL configurato sul front-end per accedere al pannello amministrativo ed eliminare l'utente `carlos`.
* **Tempo di risoluzione:** ~6/8 minuti (dopo lo studio iniziale della teoria e della sintassi degli header).

## Analisi e Svolgimento

1. **Analisi del comportamento Front-End:** Tentando di accedere direttamente a `/admin`, la richiesta viene bloccata dal livello front-end/proxy.
2. **Test degli header di override in Burp Repeater:** Inviando una richiesta `GET / HTTP/2` in **Burp Repeater** e aggiungendo l'header `X-Original-URL: /admin`, il front-end lascia passare la richiesta (poiché vede `/` sulla prima riga), mentre il back-end onora l'header e restituisce il codice HTML del pannello amministrativo.
3. **Individuazione dell'endpoint di eliminazione:** Dalla risposta HTML del pannello admin è emerso il percorso per l'eliminazione degli utenti: `/admin/delete?username=carlos`.
4. **Sfruttamento e separazione tra percorso e query string:** Per eseguire l'azione finale ho mantenuto i parametri della query string nella prima riga della richiesta HTTP (`GET /?username=carlos HTTP/2`) e inserito il solo percorso nell'header (`X-Original-URL: /admin/delete`), completando così il laboratorio.

## Note Personali e Retrospettiva

* **Studio iniziale e sintassi:** Essendo il primo laboratorio di livello *Practitioner*, mi sono preso del tempo per leggere e prendere mano con i concetti nuovi (architettura a due livelli front-end/back-end) e con la sintassi corretta degli header HTTP in Burp Repeater (evitando virgolette o testo HTML residuo).
* **Regola chiave da ricordare sulle query string:** I parametri della query string (es. `?username=carlos`) vanno sempre inseriti nella **prima riga della richiesta HTTP** (`GET /?username=carlos HTTP/2`), lasciando dentro l'header `X-Original-URL` esclusivamente il percorso (`path`).
* **Esecuzione rapida:** Una volta assimilata la parte tecnica e sintattica delle aggiunte in Repeater, ho risolto il laboratorio in circa **6/8 minuti** semplicemente impostando `X-Original-URL: /admin/delete`.

## Causa della Vulnerabilità

Il controllo degli accessi è implementato esclusivamente a livello di front-end/reverse proxy analizzando il percorso della *request line*, mentre l'applicazione back-end accetta e processa ciecamente l'header `X-Original-URL` proveniente da fonti esterne non fidate per sovrascrivere il routing interno.

## Remediation

* **Controlli d'accesso lato back-end:** Applicare sempre le verifiche di autorizzazione direttamente sul server applicativo (back-end), senza delegarle esclusivamente al proxy o WAF front-end.
* **Filtraggio degli header interni:** Configurare il reverse proxy affinché rimova o sovrascriva eventuali header di instradamento interno (`X-Original-URL`, `X-Rewrite-URL`, ecc.) inviati direttamente dai client esterni.
