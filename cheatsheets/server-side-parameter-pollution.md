**Italiano** · [English](../en/cheatsheets/server-side-parameter-pollution.md) · [Indice generale](../README.md)

# Server-Side Parameter Pollution (SSPP) & Mappatura API

> **Obiettivo:** manipolare le richieste HTTP interne generate dal back-end iniettando sintassi URL codificata e sfruttare i messaggi di errore dell'API per ricostruire parametri e campi nascosti.

## Come funziona il flusso interno

Nelle applicazioni moderne, l'endpoint pubblico contattato dal browser spesso non interroga direttamente il database, ma agisce da intermediario verso una micro-API privata:

    [Client]     POST /forgot-password   -->   username = mario
                                                    |
                                                    v  (concatenazione non filtrata)
    [Back-end]   GET /internal/user?name=mario&role=user   -->   [Micro-API Interna]

Se il server intermedio incolla l'input dell'utente dentro la query string senza sanitizzarlo o codificarlo, è possibile alterare la struttura della chiamata interna.

## Sintassi URL chiave (sempre URL-encoded)

| Carattere<br>URL-Encoded | Effetto sulla query interna |
| :--- | :--- |
| `&`<br>`%26` | Aggiunge un nuovo parametro o sovrascrive un parametro fisso<br>**Esempio di payload:** `mario%26admin=true` |
| `#`<br>`%23` | Tronca la query string ignorando tutto ciò che segue<br>**Esempio di payload:** `mario%23` |
| `?`<br>`%3f` | Avvia una nuova query string (utile se l'input finisce nel path)<br>**Esempio di payload:** `mario%3fdebug=1` |
| `../`<br>`..%2f` | Risale di livello nel percorso dell'endpoint interno<br>**Esempio di payload:** `..%2fadmin%23` |

> [!IMPORTANT]
> **Perché usare sempre l'URL encoding (`%26`, `%23`):**
> Se inviati in chiaro, `&` e `#` vengono interpretati subito dal primo server (o scartati dal browser prima dell'invio). Inviandoli codificati, il front-end li riceve come semplice testo, li decodifica e li inserisce come caratteri di controllo reali nella chiamata verso l'API interna.

## Playbook di ricognizione tramite errori verbose

In **Burp Repeater**, procedi in tre step ordinati osservando come cambiano status code e messaggi JSON:

1. **Conferma la concatenazione (`%26test=1`):**
   Aggiungi un parametro inesistente al tuo input. Se la risposta passa da comportamento standard a un errore come `"Invalid parameter: test"` o `"Parameter not supported"`, il back-end sta interpretando `%26` come separatore di parametro.
2. **Scopri i parametri nascosti accodati (`%23`):**
   Tronca la richiesta interna con `%23`. Se l'API risponde con `"Missing parameter: <nome>"` o `"<nome> is required"`, hai appena individuato il nome esatto del parametro fisso che il server aggiungeva dopo il tuo input.
3. **Sovrascrivi il parametro scoperto (`%26<nome>=...`):**
   Inietta esplicitamente il parametro rivelato con un valore di prova (es. `%26<nome>=invalid`) per leggere eventuali vincoli sui valori ammessi e individuare il campo corretto da estrarre.

> [!TIP]
> In Burp Repeater seleziona il carattere (`&` o `#`) e premi **`Ctrl + U`** per applicare subito l'URL-encoding senza errori di battitura.

## SSPP nel Path URL vs Query String

Quando invii un dato al server, il front-end lo inoltra spesso a un'API interna. Per capire come muoverti, il primo passo è scoprire **dove** finisce il tuo input nella chiamata interna: dopo il `?` (query string) oppure dentro il percorso vero e proprio (path URL).

### 1. Capire dove finisce l'input
| Segnale in Repeater · Cosa stai testando · Come interpretare la risposta |
| :--- |
| Aggiungi `%23` (`#`) al valore (es. `wiener%23`)<br>**Troncamento di un suffisso**<br>Se la risposta cambia rispetto a `wiener`, il server stava appendendo qualcosa dopo il tuo input (es. `/api/users/<input>/profile`). |
| Aggiungi `%26chiave=val` (`&`)<br>**Query string interna**<br>Se il server lo accetta senza rompere la chiamata base, sei dentro una query string (`?user=wiener&chiave=val`). |
| `%26` dà *Not found* / *Invalid user*<br>**Path URL interno**<br>Il server legge `%26` come parte del nome risorsa invece che come separatore. Prova `%3f` (`?`) per aprire tu una query string. |

### 2. Spostarsi nell'API interna con il Path Traversal (`../`)
Una volta capito che l'input entra nel **path** della richiesta interna (es. `/api/private/users/<input>`), puoi usare `../` per risalire i livelli e raggiungere altre rotte del back-end:

* **Risalire i livelli:** inviare `wiener/../../altro_endpoint` sposta la chiamata interna su `/api/private/altro_endpoint`.
* **Tagliare la coda fissa:** se il server aggiunge sempre un suffisso finale (es. `/details`), chiudi il payload con `%23` (es. `wiener/../../altro_endpoint%23`) per evitare errori `404`.
* **Bypassare i filtri front-end:** se il proxy normalizza o blocca `../` in chiaro, prova a codificarlo parzialmente o per intero (`%2e%2e/` oppure `%2e%2e%2f`).

### 3. Scoprire la documentazione API interna
Quando riesci a navigare le rotte interne con `../`, punta verso i percorsi standard in cui i framework espongono la documentazione OpenAPI / Swagger (spesso chiudendo con `%23`):

| Percorso da testare · Cosa espone di solito |
| :--- |
| `/openapi.json` · `/swagger.json`<br>Specifica completa con tutte le rotte, i metodi HTTP e i parametri attesi. |
| `/api-docs` · `/v1/api-docs`<br>Documentazione JSON/HTML degli endpoint attivi sull'API interna. |
| `/swagger/v1/swagger.json` · `/docs`<br>Schemi interattivi o definizioni di versione dell'API. |

> [!TIP]
> **Metodo rapido in Repeater:** controlla anche i file `.js` caricati dal front-end per vedere prefissi di versione (es. `/api/v1/`) e osserva come cambiano gli status code (`404`, `400`, `405`, `500`) mentre sali di livello con `../`: ti dicono subito quando hai raggiunto la radice dell'API.
