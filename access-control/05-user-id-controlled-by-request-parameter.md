# 05 - User ID controlled by request parameter

- **Categoria:** Access Control
- **Obiettivo:** Accedere all'account di un altro utente e recuperare la sua API key tramite un parametro identificativo controllabile dalla richiesta.
- **Tempo:** ~7 minuti e 40 secondi.

## Passaggi eseguiti
1. Effettuato il login con `wiener:peter` e osservato il comportamento della pagina account e delle richieste in Burp.
2. Analizzato il parametro identificativo dell'utente nella richiesta verso l'endpoint dell'account.
3. Modificato il valore per puntare a `carlos` e verificata la risposta ottenuta.
4. Estratta l'API key di `carlos` e inviata per completare il lab.

## Analisi tecnica e lezione chiave
- **Vulnerabilità:** Broken Access Control / Insecure Direct Object Reference (IDOR) basato su identificativo utente modificabile lato client.
- **Takeaway:** Il server deve verificare che l'utente autenticato nella sessione abbia effettivamente diritto ad accedere alla risorsa richiesta.

## Come ci sono arrivato
- L'ho capito quando continuavo a vedere che nell'`id` bastava il nome: provando a cambiare il riferimento verso `carlos` ho visto subito che il backend rispondeva senza bloccare l'accesso incrociato.
