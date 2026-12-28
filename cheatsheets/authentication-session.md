**Italiano** · [English](../en/cheatsheets/authentication-session.md) · [Indice generale](../README.md)

# Authentication & Session — Guida Operativa

Raccolta pratica delle tecniche ad alta resa su login, gestione sessioni, 2FA e flussi di password reset (focus su **Apprentice** e **Practitioner**).

## 1. Burp Intruder & Segnali da Monitorare

| Modalità | Quando usarla |
| :--- | :--- |
| **Sniper** (`1` posizione `§payload§`) | Lista di username o codici 2FA (`0000`–`9999`)<br>**Segnali chiave nei risultati:** **Status**, **Length** (anche 1 byte diverso), **Response received (ms)** |
| **Pitchfork** (`2+` posizioni `1-a-1`) | Coppie sincronizzate (es. header `X-Forwarded-For` + credenziali)<br>**Segnali chiave nei risultati:** Allineamento riga 1 lista A con riga 1 lista B |
| **Grep - Match** (*Settings -> Grep - Match*) | Filtrare risposte con stringhe specifiche (es. `Invalid username`)<br>**Segnali chiave nei risultati:** Evidenzia subito le eccezioni senza aprire ogni risposta |

## 2. Vettori ad Alta Resa

### A. Enumerazione & Bypass Rate-Limit
* **Risposte e tempi:** confronta sempre corpo, lunghezza e tempo di risposta tra utente valido e inesistente (password molto lunghe amplificano il ritardo dell'hash).
* **Bypass blocchi:** ruota IP con `X-Forwarded-For`, invia array JSON di password in una singola `POST` oppure azzera il contatore con un login valido (`wiener`) ogni pochi tentativi.

### B. Flussi Multi-Step & 2FA Bypass
* **Step-skipping:** dopo `POST /login`, prova a chiamare direttamente `/my-account` o gli endpoint `/api/...` prima di completare `/login2`.
* **User-swap:** verifica se `POST /login2` lascia modificare l'utente (`verify=carlos`) mentre invii il codice ricevuto sulla tua email.

### C. Cookie Persistenti & Gestione Sessione
* **Cookie decodificabili:** controlla cookie extra come `stay-logged-in` in *Inspector* o *Decoder* (spesso Base64 del tipo `utente:md5(password)`).
* **Invalidazione sessione:** cambia password da un browser e verifica se la sessione aperta su un secondo browser resta ancora attiva.

### D. Password Reset Flaws
* **Token scollegato dall'utente:** genera un token di reset per il tuo account (`wiener`) e invia il `POST` finale modificando `username=carlos`.
* **Host Header Poisoning:** inietta `X-Forwarded-Host` nella richiesta di reset per far puntare il link email della vittima verso il tuo server.
