# 11 - Il controllo d'accesso basato sul metodo può essere aggirato

* **Livello:** Practitioner
* **Categoria:** Access Control
* **Obiettivo:** Promuovere l'utente `wiener` ad amministratore sfruttando un account con privilegi standard (`carlos:montoya`).

---

## Analisi & Ricognizione

1. Accedo prima con le credenziali amministrative (`administrator:admin`) per osservare come funziona il pannello di gestione utenti.
2. Quando promuovo o declasso un utente, l'applicazione invia una richiesta `POST /admin-roles` con i parametri `username=...&action=upgrade` nel body.
3. Invio questa richiesta in **Burp Repeater** come riferimento, poi faccio logout da `administrator` e accedo con l'utente standard `carlos` (`carlos:montoya`), recuperando il suo nuovo cookie `session`.

---

## Sfruttamento (Exploitation)

1. Inviando la richiesta originale `POST /admin-roles` con il cookie di sessione attivo di `carlos`, il server risponde con `401 Unauthorized`: il controllo d'accesso sul metodo `POST` è attivo e funziona.
2. Verifico quindi se la regola di autorizzazione sia legata solo al verbo HTTP usato. In **Burp Repeater**, facendo clic destro sulla richiesta e selezionando **`Change request method`**, converto la chiamata da `POST` a `GET` (spostando i parametri dal body alla *query string*):

```http
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<cookie-attivo-di-carlos>
```

3. Il back-end legge i parametri dalla *query string* ed esegue comunque l'azione senza applicare il blocco previsto per il `POST`. L'utente `wiener` viene promosso ad amministratore e il laboratorio risulta risolto.

---

## Errori commessi & Lezioni imparate

* **Dimenticare di aggiornare il cookie di sessione in Burp Repeater:** Avevo inquadrato subito l'idea giusta — passare da `POST` a `GET` spostando i parametri nella *query string* — e la richiesta era scritta in modo corretto, eppure continuavo a ricevere `401 Unauthorized`. Guardando la soluzione ho capito che tutta la logica era esatta e che mi ero bloccato solo per una svista operativa: dopo aver fatto logout da `administrator` per entrare come `carlos`, nella tab di Repeater era rimasto il vecchio cookie dell'amministratore ormai invalidato dal server (infatti nella risposta arrivava ogni volta un nuovo header `Set-Cookie`). Appena ho incollato il cookie attivo di `carlos`, la richiesta è andata a buon fine al primo colpo.
* **Non farsi frenare dal bias "modifica dati = solo POST o PUT":** All'inizio tendevo a concentrarmi sui verbi pensati per modificare risorse (`POST`, `PUT`) o a testare `HEAD`, dando per scontato che un semplice `GET` non bastasse per aggiornare un ruolo. Nei framework *parameter-agnostic*, invece, il controller esegue la stessa identica logica anche su `GET` se i parametri arrivano nella *query string*.
* **Regola pratica per i prossimi lab:** Ogni volta che cambio account nel browser durante un test di Access Control, la prima cosa da controllare in Repeater è sempre l'header `Cookie: session=...`, prima ancora di mettere in dubbio il payload o l'idea d'attacco.

---

## Causa Tecnica & Remediation

* **Perché succede:** La regola di autorizzazione è vincolata alla coppia `(endpoint, verbo HTTP)` e blocca solo il metodo `POST`, mentre il controller applicativo è *parameter-agnostic* (estrae i parametri indifferentemente dal body o dalla *query string*) ed esegue la stessa identica logica anche su richieste `GET`.
* **Come si corregge:** I controlli sui permessi vanno applicati a livello di funzione/risorsa indipendentemente dal verbo HTTP ricevuto, disabilitando esplicitamente sull'endpoint tutti i metodi HTTP non necessari.
