🇬🇧 [English version](README.en.md)

# Appunti Bug Bounty & Web Security

Raccolta personale di note operative, metodologie di test e write-up dei laboratori PortSwigger Web Security Academy.

## Risorse & Cheatsheet

- [Metodi (Verbi) HTTP e Funzioni](cheatsheets/metodi-http.md)
- [Glossario Tecnico: Web Security & Protocollo HTTP](cheatsheets/glossario-tecnico.md)

---

## Indice degli argomenti

### Access Control — Apprentice (Completato)

- [01 - Funzionalità admin non protetta](access-control/01-unprotected-admin.md)
- [02 - Funzionalità admin non protetta con URL imprevedibile](access-control/02-unpredictable-admin-url.md)
- [03 - Ruolo utente controllato tramite parametro della richiesta](access-control/03-user-role-request-parameter.md)
- [04 - Il ruolo utente può essere modificato nel profilo utente](access-control/04-user-role-can-be-modified-in-user-profile.md)
- [05 - User ID controllato tramite parametro della richiesta](access-control/05-user-id-controlled-by-request-parameter.md)
- [06 - User ID controllato tramite parametro della richiesta, con ID utente imprevedibili](access-control/06-user-id-controlled-by-request-parameter-unpredictable-ids.md)
- [07 - User ID controllato tramite parametro della richiesta con data leakage nel redirect](access-control/07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md)
- [08 - User ID controllato tramite parametro della richiesta in POST](access-control/08-user-id-controlled-by-request-parameter-in-post.md)
- [09 - Insecure direct object references nelle trascrizioni delle chat](access-control/09-idor-chat-transcripts.md)

#### Bilancio finale – Modulo Apprentice (Access Control)

Ho completato tutti e 9 i laboratori di livello Apprentice. Nel complesso il percorso è filato liscio, con gli unici due veri rallentamenti nei **Lab 05** e **Lab 08**: in entrambi i casi la logica d'attacco era corretta fin da subito, ma sono rimasto bloccato per banali sviste di ortografia nei parametri e nei valori inseriti (ad esempio scrivere `admin` al posto di `administrator`).

Da questa prima fase porto a casa due lezioni concrete:

- **Precisione tecnica e linguaggio formale:** verificare sempre la sintassi esatta attesa dall'applicazione (nomi utente, parametri, percorsi) prima di fare ipotesi complesse o cambiare strategia su Burp Repeater.
- **Pensiero laterale:** non fermarsi all'interfaccia visibile, ma osservare i dettagli indiretti delle risposte del server — come numeri sequenziali negli URL dei file (`2.txt` che suggerisce l'esistenza di `1.txt`), redirect o campi precompilati nel codice sorgente.

---

### Access Control — Practitioner (In corso)

- [10 - Il controllo d'accesso basato su URL può essere aggirato](access-control/10-url-based-access-control-can-be-circumvented.md)
- [11 - Il controllo d'accesso basato sul metodo può essere aggirato](access-control/11-controllo-accesso-metodo.md)
