🇬🇧 [English version](README.en.md)

# Appunti Bug Bounty & Web Security

Raccolta personale di note operative, metodologie di test e write-up dei laboratori PortSwigger Web Security Academy.

## Indice degli argomenti

### Access Control — Apprentice (Completato)

- [01 - Unprotected admin functionality](access-control/01-unprotected-admin.md)
- [02 - Unprotected admin functionality with unpredictable URL](access-control/02-unpredictable-admin-url.md)
- [03 - User role controlled by request parameter](access-control/03-user-role-request-parameter.md)
- [04 - User role can be modified in user profile](access-control/04-user-role-can-be-modified-in-user-profile.md)
- [05 - User ID controlled by request parameter](access-control/05-user-id-controlled-by-request-parameter.md)
- [06 - User ID controlled by request parameter, with unpredictable user IDs](access-control/06-user-id-controlled-by-request-parameter-unpredictable-ids.md)
- [07 - User ID controlled by request parameter with data leakage in redirect](access-control/07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md)
- [08 - User ID controlled by request parameter with password disclosure](access-control/08-user-id-controlled-by-request-parameter-in-post.md)
- [09 - Insecure direct object references in chat transcripts](access-control/09-idor-chat-transcripts.md)

#### Bilancio finale – Modulo Apprentice (Access Control)

Ho completato tutti e 9 i laboratori di livello Apprentice. Nel complesso il percorso è filato liscio, con gli unici due veri rallentamenti nei **Lab 05** e **Lab 08**: in entrambi i casi la logica d'attacco era corretta fin da subito, ma sono rimasto bloccato per banali sviste di ortografia nei parametri e nei valori inseriti (ad esempio scrivere `admin` al posto di `administrator`).

Da questa prima fase porto a casa due lezioni concrete:

- **Precisione tecnica e linguaggio formale:** verificare sempre la sintassi esatta attesa dall'applicazione (nomi utente, parametri, percorsi) prima di fare ipotesi complesse o cambiare strategia su Burp Repeater.
- **Pensiero laterale:** non fermarsi all'interfaccia visibile, ma osservare i dettagli indiretti delle risposte del server — come numeri sequenziali negli URL dei file (`2.txt` che suggerisce l'esistenza di `1.txt`), redirect o campi precompilati nel codice sorgente.

---

### Access Control — Practitioner (In corso)

- [10 - URL-based access control can be circumvented](access-control/10-url-based-access-control-can-be-circumvented.md)
