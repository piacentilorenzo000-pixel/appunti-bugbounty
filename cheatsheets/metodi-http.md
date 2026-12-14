# Cheatsheet: Metodi (Verbi) HTTP e Funzioni

> **Nota personale:** Ho creato questo promemoria rapido per liberare carico cognitivo durante l'analisi: invece di sprecare energie mentali per ricordare a memoria il comportamento di ogni singolo verbo HTTP, posso consultarlo in un secondo e dedicare tutta l'attenzione alla logica dell'applicazione e all'individuazione delle vulnerabilità.

## Tabella di Riferimento Rapido

| Verbo HTTP | Scopo Principale | Dove viaggiano i dati | Safe? | Idempotente? | Note chiave per Web Security & Bug Bounty |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`GET`** | Legge / recupera una risorsa | Query string (`?k=v`) | Sì | Sì | Spesso escluso dalle regole ACL pensate solo per azioni di modifica/scrittura |
| **`HEAD`** | Identico a `GET`, ma restituisce solo gli header (no body) | Query string (`?k=v`) | Sì | Sì | Utile per sondare endpoint o aggirare filtri basati sul solo verbo `GET` |
| **`POST`** | Invia dati per creare risorse o eseguire azioni | Body della richiesta (o query) | No | No | Verbo standard per form e azioni privilegiate; spesso protetto da ACL/CSRF |
| **`PUT`** | Sostituisce o crea completamente una risorsa | Body della richiesta | No | Sì | Se abilitato senza ACL può consentire sovrascrittura o upload di file |
| **`PATCH`** | Applica modifiche parziali a una risorsa esistente | Body della richiesta | No | No | Può aggirare controlli applicati esclusivamente su `POST` o `PUT` |
| **`DELETE`** | Elimina la risorsa specificata | URL / Query string (o body) | No | Sì | Spesso bloccato da WAF/ACL, ma l'azione può essere esposta anche su altri verbi |
| **`OPTIONS`** | Chiede quali metodi HTTP sono supportati dall'endpoint | Nessuno (solo URL/header) | Sì | Sì | Rivela i verbi attivi (`Allow`) e le configurazioni CORS |
| **`TRACE`** | Diagnostica: rimanda indietro la richiesta ricevuta | Nessuno | Sì | Sì | Storicamente legato a Cross-Site Tracing (XST) e leak di header sensibili |
| **`CONNECT`** | Stabilisce un tunnel TCP (es. traffico HTTPS via proxy) | Autorità (`host:porta`) | No | No | Rilevante nei test su proxy e regole di instradamento |

## Concetti Chiave da Tenere a Mente

* **Safe (Sicuro):** Un metodo è definito *safe* se, per specifica, non altera lo stato del server. Nella pratica, applicazioni scritte male eseguono modifiche di stato anche tramite richieste `GET`.
* **Idempotente:** Un'operazione è *idempotente* se ripeterla $N$ volte con gli stessi parametri lascia il server nello stesso identico stato della prima esecuzione (`GET`, `HEAD`, `PUT`, `DELETE`).
* **Parameter Agnostic:** Molti framework back-end estraggono i parametri indifferentemente dalla *query string* o dal *body*, permettendo a verbi HTTP diversi di attivare la stessa identica logica applicativa.
