**Italiano** · [English](../en/cheatsheets/http-methods.md) · [Indice generale](../README.md)

# 📘 Cheatsheet: Metodi (Verbi) HTTP e Funzioni

> [!NOTE]
> **Promemoria operativo:** riferimento rapido su comportamento, proprietà e vettori d'attacco dei principali verbi HTTP durante l'analisi di applicazioni web e API REST in Burp Suite.

---

## Tabella di Riferimento Rapido

| Verbo | A cosa serve | Dove viaggiano i dati | Safe? | Idempotente? | Note pratiche per Web Security & API |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `GET` | Legge o recupera una risorsa | Query string (`?k=v`) | ✅ Sì | ✅ Sì | Spesso escluso dalle regole di blocco pensate solo per le modifiche |
| `HEAD` | Come `GET`, ma restituisce solo gli header | Query string (`?k=v`) | ✅ Sì | ✅ Sì | Ottimo per sondare endpoint o aggirare filtri mirati sul solo verbo `GET` |
| `POST` | Crea risorse o esegue azioni | Body (o query string) | ❌ No | ❌ No | Verbo standard per form e azioni; di solito protetto da ACL/CSRF |
| `PUT` | Sostituisce o crea da zero una risorsa | Body della richiesta | ❌ No | ✅ Sì | Se lasciato aperto senza controlli permette sovrascrittura o upload file |
| `PATCH` | Modifica solo alcuni campi di una risorsa | Body (spesso JSON) | ❌ No | ❌ No | Molto usato nelle API REST; può aggirare controlli applicati solo a `POST`/`PUT` |
| `DELETE` | Elimina la risorsa indicata | Path URL / Query / Body | ❌ No | ✅ Sì | Spesso esposto sugli endpoint REST (`/api/user/<id>`) senza check sui permessi |
| `OPTIONS` | Chiede quali metodi HTTP sono supportati | Nessuno | ✅ Sì | ✅ Sì | Rivela i verbi attivi nell'header `Allow` e la configurazione CORS |
| `TRACE` | Rimanda indietro la richiesta ricevuta | Nessuno | ✅ Sì | ✅ Sì | Utile per verificare se proxy intermedi iniettano header sensibili |
| `CONNECT` | Apre un tunnel TCP (es. HTTPS via proxy) | Autorità (`host:porta`) | ❌ No | ❌ No | Usato per testare comportamento dei proxy e regole di instradamento |

---

## Tre concetti da tenere a mente

* **Safe (Sicuro):** sulla carta non modifica lo stato del server, ma applicazioni mal progettate eseguono azioni critiche anche su richieste `GET`.
* **Idempotente:** ripetere la stessa chiamata più volte lascia il server nello stesso stato della prima esecuzione (`GET`, `HEAD`, `PUT`, `DELETE`).
* **Parameter-Agnostic:** molti framework leggono i parametri indifferentemente dalla *query string* o dal *body*, permettendo di cambiare verbo HTTP senza perdere i dati inviati.

---

## Trucchi Pratici & Burp Suite Repeater

### 1. Esempio di Method Override su API/Proxy
Quando un filtro front-end blocca `DELETE` o `PATCH` sulla prima riga, prova a inviare una `POST` aggiungendo uno degli header di override:

    POST /api/user/carlos HTTP/2
    Host: esempio.web-security-academy.net
    X-HTTP-Method-Override: DELETE
    Content-Length: 0

### 2. Scorciatoie utili in Burp Repeater
* **Cambio rapido `POST` ↔ `GET`:** fai **clic destro** sulla richiesta in Repeater e seleziona **`Change request method`**. Burp sposta in automatico i parametri dal *body* alla *query string* (e viceversa) sistemando gli header `Content-Type` e `Content-Length`.
* **Enumerazione verbi su endpoint API:** quando trovi un endpoint in lettura (es. `GET /api/user/wiener`), testa sistematicamente `OPTIONS`, `PATCH`, `PUT` e `DELETE` modificando la prima parola della *Request Line* (aggiungendo `Content-Type: application/json` se invii un body JSON).

> [!TIP]
> Se un'API risponde con **`405 Method Not Allowed`**, controlla subito l'header **`Allow`** nella risposta: spesso elenca esattamente quali altri verbi sono accettati da quell'endpoint.
