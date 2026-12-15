# 🧩 Server-Side Parameter Pollution (SSPP) & Mappatura API

> **Obiettivo:** manipolare le richieste HTTP interne generate dal back-end iniettando sintassi URL codificata e sfruttare i messaggi di errore dell'API per ricostruire parametri e campi nascosti.

---

## 🔄 Come funziona il flusso interno

Nelle applicazioni moderne, l'endpoint pubblico contattato dal browser spesso non interroga direttamente il database, ma agisce da intermediario verso una micro-API privata:

    [Client]     POST /forgot-password   -->   username = mario
                                                    |
                                                    v  (concatenazione non filtrata)
    [Back-end]   GET /internal/user?name=mario&role=user   -->   [Micro-API Interna]

Se il server intermedio incolla l'input dell'utente dentro la query string senza sanitizzarlo o codificarlo, è possibile alterare la struttura della chiamata interna.

---

## 🔣 Sintassi URL chiave (sempre URL-encoded)

| Carattere | URL-Encoded | Effetto sulla query interna | Esempio di payload |
| :--- | :---: | :--- | :--- |
| `&` | `%26` | Aggiunge un nuovo parametro o sovrascrive un parametro fisso | `mario%26admin=true` |
| `#` | `%23` | Tronca la query string ignorando tutto ciò che segue | `mario%23` |
| `?` | `%3f` | Avvia una nuova query string (utile se l'input finisce nel path) | `mario%3fdebug=1` |
| `../` | `..%2f` | Risale di livello nel percorso dell'endpoint interno | `..%2fadmin%23` |

> [!IMPORTANT]
> **Perché usare sempre l'URL encoding (`%26`, `%23`):**
> Se inviati in chiaro, `&` e `#` vengono interpretati subito dal primo server (o scartati dal browser prima dell'invio). Inviandoli codificati, il front-end li riceve come semplice testo, li decodifica e li inserisce come caratteri di controllo reali nella chiamata verso l'API interna.

---

## 🩺 Playbook di ricognizione tramite errori verbose

In **Burp Repeater**, procedi in tre step ordinati osservando come cambiano status code e messaggi JSON:

1. **Conferma la concatenazione (`%26test=1`):**
   Aggiungi un parametro inesistente al tuo input. Se la risposta passa da comportamento standard a un errore come `"Invalid parameter: test"` o `"Parameter not supported"`, il back-end sta interpretando `%26` come separatore di parametro.
2. **Scopri i parametri nascosti accodati (`%23`):**
   Tronca la richiesta interna con `%23`. Se l'API risponde con `"Missing parameter: <nome>"` o `"<nome> is required"`, hai appena individuato il nome esatto del parametro fisso che il server aggiungeva dopo il tuo input.
3. **Sovrascrivi il parametro scoperto (`%26<nome>=...`):**
   Inietta esplicitamente il parametro rivelato con un valore di prova (es. `%26<nome>=invalid`) per leggere eventuali vincoli sui valori ammessi e individuare il campo corretto da estrarre.

> [!TIP]
> In Burp Repeater seleziona il carattere (`&` o `#`) e premi **`Ctrl + U`** per applicare subito l'URL-encoding senza errori di battitura.
