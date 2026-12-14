# Cheatsheet: Metodi (Verbi) HTTP e Funzioni

> **Perché questo file:** Ho creato questo promemoria rapido per non dovermi ricordare a memoria ogni singolo verbo HTTP e le sue sfumature mentre analizzo un'applicazione. Tenerlo qui a portata di mano mi permette di liberare la testa e dedicare tutte le energie alla logica del target e alla ricerca delle vulnerabilità.

## Tabella di Riferimento Rapido

| Verbo HTTP | A cosa serve | Dove viaggiano i dati | Safe? | Idempotente? | Note pratiche per Web Security & Bug Bounty |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`GET`** | Legge o recupera una risorsa | Query string (`?k=v`) | Sì | Sì | Spesso escluso dalle regole di blocco pensate solo per le azioni di modifica |
| **`HEAD`** | Come `GET`, ma restituisce solo gli header (senza body) | Query string (`?k=v`) | Sì | Sì | Comodo per sondare endpoint o aggirare filtri mirati sul solo verbo `GET` |
| **`POST`** | Invia dati per creare risorse o eseguire azioni | Body della richiesta (o query) | No | No | Verbo standard per form e azioni privilegiate; di solito protetto da ACL/CSRF |
| **`PUT`** | Sostituisce o crea da zero una risorsa | Body della richiesta | No | Sì | Se lasciato aperto senza controlli può permettere sovrascrittura o upload di file |
| **`PATCH`** | Modifica solo una parte di una risorsa esistente | Body della richiesta | No | No | Può aggirare controlli applicati esclusivamente su `POST` o `PUT` |
| **`DELETE`** | Elimina la risorsa indicata | URL / Query string (o body) | No | Sì | Spesso bloccato da WAF o ACL, ma la stessa funzione può rispondere su altri verbi |
| **`OPTIONS`** | Chiede al server quali metodi HTTP sono supportati | Nessuno (solo URL/header) | Sì | Sì | Mostra i verbi attivi (`Allow`) e aiuta a capire come è configurato CORS |
| **`TRACE`** | Diagnostica: rimanda indietro la richiesta così com'è | Nessuno | Sì | Sì | Storicamente legato a Cross-Site Tracing (XST) e leak di header sensibili |
| **`CONNECT`** | Apre un tunnel TCP (es. traffico HTTPS via proxy) | Autorità (`host:porta`) | No | No | Utile nei test sul comportamento dei proxy e sulle regole di instradamento |

## Tre concetti da tenere a mente

* **Safe (Sicuro):** Sulla carta un metodo è *safe* se non altera lo stato del server. Nella realtà, applicazioni scritte con poca cura eseguono azioni o modifiche anche su semplici richieste `GET`.
* **Idempotente:** Un'operazione è *idempotente* se ripeterla più volte con gli stessi parametri lascia il server esattamente nello stesso stato della prima esecuzione (`GET`, `HEAD`, `PUT`, `DELETE`).
* **Parameter Agnostic:** Molti framework back-end leggono i parametri indifferentemente dalla *query string* o dal *body*, permettendo a verbi HTTP diversi di attivare la stessa identica logica.

## Trucchi pratici & Burp Suite

* **Cambiare metodo al volo in Burp Repeater (`Change request method`):**
  * Facendo **clic destro** sulla richiesta in Repeater e scegliendo **`Change request method`**, Burp converte in automatico la struttura tra `POST` e `GET`.
  * Passando da `POST` a `GET`, sposta i parametri dal **body** alla **query string** sulla prima riga (`?chiave=valore`) e ripulisce gli header legati al body (`Content-Type`, `Content-Length`).
  * Per provare altri verbi (`PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS` o metodi custom), basta modificare a mano la prima parola della richiesta HTTP.
* **Header di Override del Metodo HTTP:**
  * Alcuni framework e reverse proxy accettano header non standard per sovrascrivere il verbo indicato nella prima riga:
    * `X-HTTP-Method-Override: <METODO>`
    * `X-HTTP-Method: <METODO>`
    * `X-Method-Override: <METODO>`
  * Tornano utili quando un filtro perimetrale blocca un verbo specifico sulla *request line*, mentre il back-end si fida di questi header.
