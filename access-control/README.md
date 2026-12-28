**Italiano** · [English](../en/access-control/README.md) · [Indice generale](../README.md)

# Access Control

Write-up dei laboratori PortSwigger Web Security Academy: 9 Apprentice e 4 Practitioner, completati.

| # | Lab · Livello |
| :-: | :--- |
| 01 | [Funzionalità admin non protetta](01-unprotected-admin.md)<br><img src="../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 02 | [Funzionalità admin non protetta con URL imprevedibile](02-unpredictable-admin-url.md)<br><img src="../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 03 | [Ruolo utente controllato tramite parametro della richiesta](03-user-role-request-parameter.md)<br><img src="../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 04 | [Il ruolo utente può essere modificato nel profilo utente](04-user-role-can-be-modified-in-user-profile.md)<br><img src="../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 05 | [User ID controllato tramite parametro della richiesta](05-user-id-controlled-by-request-parameter.md)<br><img src="../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 06 | [User ID controllato tramite parametro della richiesta, con ID utente imprevedibili](06-user-id-controlled-by-request-parameter-unpredictable-ids.md)<br><img src="../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 07 | [User ID controllato tramite parametro della richiesta con data leakage nel redirect](07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md)<br><img src="../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 08 | [User ID controllato tramite parametro della richiesta in POST](08-user-id-controlled-by-request-parameter-in-post.md)<br><img src="../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 09 | [Insecure direct object references nelle trascrizioni delle chat](09-idor-chat-transcripts.md)<br><img src="../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 10 | [Il controllo d'accesso basato su URL può essere aggirato](10-url-based-access-control-can-be-circumvented.md)<br><img src="../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |
| 11 | [Il controllo d'accesso basato sul metodo può essere aggirato](11-controllo-accesso-metodo.md)<br><img src="../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |
| 12 | [Processo multi-step senza controllo d'accesso su uno step](12-multi-step-process-no-access-control-on-one-step.md)<br><img src="../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |
| 13 | [Controllo d'accesso basato sul Referer](13-referer-based-access-control.md)<br><img src="../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |

<details>
<summary>Bilancio finale: Apprentice</summary>

Ho completato tutti e 9 i laboratori di livello Apprentice. Nel complesso il percorso è filato liscio, con gli unici due veri rallentamenti nei **Lab 05** e **Lab 08**: in entrambi i casi la logica d'attacco era corretta fin da subito, ma sono rimasto bloccato per banali sviste di ortografia nei parametri e nei valori inseriti (ad esempio scrivere `admin` al posto di `administrator`).

Da questa prima fase porto a casa due lezioni concrete:
* **Precisione tecnica e linguaggio formale:** verificare sempre la sintassi esatta attesa dall'applicazione (nomi utente, parametri, percorsi) prima di fare ipotesi complesse o cambiare strategia su Burp Repeater.
* **Pensiero laterale:** non fermarsi all'interfaccia visibile, ma osservare i dettagli indiretti delle risposte del server — come numeri sequenziali negli URL dei file (`2.txt` che suggerisce l'esistenza di `1.txt`), redirect o campi precompilati nel codice sorgente.

</details>

<details>
<summary>Bilancio finale: Practitioner</summary>

Ho completato anche i laboratori di livello Practitioner chiudendo il cerchio su Access Control.
In questi lab ho imparato a sfruttare e capire meglio i termini tecnici dell'Access Control e sono riuscito a sviluppare l'abilità di risolvere automaticamente i problemi più semplici e già visti e abusarne, lasciandomi così tempo extra per approfondire meglio i meccanismi sottostanti.

</details>
