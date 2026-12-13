# Lab 09: Insecure Direct Object References (IDOR) in Chat Transcripts

## Informazioni Generali
* **Categoria:** Access Control
* **Livello:** Apprentice
* **Obiettivo:** Recuperare la password dell'utente `carlos` leggendo le trascrizioni delle chat salvate sul server e accedere al suo account.

---

## Analisi e Svolgimento

1. **Esplorazione della funzionalità Live Chat:**
   Accedendo alla sezione *Live chat* dell'applicazione e avviando una conversazione, ho notato la presenza del pulsante **View transcript**, che permette di scaricare lo storico dei messaggi sotto forma di file di testo.

2. **Intercettazione del traffico in Burp Suite:**
   Cliccando su *View transcript*, il browser effettua una richiesta HTTP `GET` verso un URL statico strutturato con un indice numerico incrementale:
   ```http
   GET /download-transcript/2.txt HTTP/2
   Host: <lab-id>.web-security-academy.net
   ```

3. **Osservazione chiave (Nota personale):**
   È stato estremamente semplice individuare il vettore d'attacco: nonostante fosse la prima volta che scrivevo in chat, il file di log scaricato partiva già dal numero `2.txt`. Questo faceva intuire subito che esistesse almeno un file precedente (`1.txt`) generato prima della mia sessione e salvato nella stessa directory pubblica.

4. **Sfruttamento (IDOR) su Repeater:**
   Ho inviato la richiesta a **Burp Repeater** e ho modificato manualmente il percorso dell'URL sostituendo `2.txt` con `1.txt`:
   ```http
   GET /download-transcript/1.txt HTTP/2
   ```
   Il server non effettua alcun controllo di autorizzazione sull'identità del richiedente (né verifica il cookie di sessione rispetto al proprietario della chat), restituendo subito `200 OK` con il contenuto completo del file `1.txt`.

5. **Recupero credenziali e accesso:**
   All'interno del transcript `1.txt`, un utente (Carlos) aveva condiviso in chiaro la propria password durante una precedente conversazione con il supporto. Usando le credenziali recuperate nella pagina `/login`, ho effettuato l'accesso come `carlos` completando il laboratorio.

---

## Causa della Vulnerabilità
L'applicazione espone file sensibili tramite URL statici sequenziali e prevedibili (`/download-transcript/<id>.txt`) senza verificare che l'utente autenticato abbia effettivamente i permessi per accedere a quella specifica risorsa (**Insecure Direct Object Reference - IDOR**).

## Remediation
* **Controllo degli accessi lato server:** Verificare sempre che l'utente richiedente sia il legittimo proprietario del transcript prima di servire il file.
* **Identificativi non prevedibili:** Evitare nomi file incrementali (`1.txt`, `2.txt`, ecc.) utilizzando invece identificativi casuali ad alta entropia (es. UUIDv4).
* **Archiviazione protetta:** Non salvare file contenenti dati sensibili o conversazioni private in directory web statiche direttamente accessibili tramite URL.
