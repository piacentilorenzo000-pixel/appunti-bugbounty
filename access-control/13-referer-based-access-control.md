# Lab 13 – Controllo d'accesso basato sul Referer

## Obiettivo
Sfruttare una falla nel controllo d'accesso basato sull'header HTTP `Referer` per promuovere il proprio account (`wiener`) al ruolo di amministratore.

## Analisi e Svolgimento
1. Ho adottato la stessa logica già vista nel Lab 12: mi sono promosso ad amministratore passando dall'account admin, per poi eseguire il downgrade dell'account `wiener` (passando dalla vista/flusso con privilegi amministrativi) così da mappare la richiesta inversa.
2. Ho intercettato la richiesta di downgrade e l'ho inviata a **Burp Repeater**, notando che la chiamata avveniva tramite metodo `GET`.
3. Modificando il parametro da `downgrade` a `upgrade` direttamente in Repeater con la sessione dell'utente standard, sono riuscito a promuovere `wiener` ad amministratore.

## Cosa ho imparato
* **Simmetria tra upgrade e downgrade:** osservare le azioni inverse e come viaggiano (incluso il metodo HTTP, come `GET`) permette di individuare subito eventuali controlli d'accesso asimmetrici o mancanti.
* **Fragilità dei controlli legati a flussi/header del client:** affidarsi a presupposti di navigazione o a intestazioni manipolabili lato client invece di validare i permessi effettivi lato server espone a bypass diretti.
* **Nota sul tempo bonus:** il laboratorio è stato estremamente semplice da chiudere in questo modo, quindi sfrutterò il tempo extra guadagnato per approfondire meglio i meccanismi sottostanti.
