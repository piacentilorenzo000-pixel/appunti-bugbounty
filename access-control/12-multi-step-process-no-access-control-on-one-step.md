# Lab 12 – Processo multi-step senza controllo d'accesso su uno step

## Obiettivo
Sfruttare una falla di controllo d'accesso in un processo suddiviso in più passaggi per promuovere il proprio utente (`wiener`) al ruolo di amministratore.

## Analisi e Svolgimento
1. Ho effettuato l'accesso con l'account amministratore di test (`administrator:admin`) e ho osservato come funziona l'assegnazione dei ruoli nel pannello admin: l'operazione non avviene in un'unica richiesta, ma attraversa un flusso multi-step con una schermata di conferma finale (`POST /admin-roles` con i parametri `action`, `confirmed=true` e `username`).
2. Inizialmente ho provato a inviare direttamente la richiesta finale di conferma usando la sessione di `wiener`, ma il server ha risposto `401 Unauthorized` perché lo step era protetto dai controlli di autorizzazione.
3. Osservando meglio le opzioni disponibili dopo aver modificato i privilegi, ho notato la possibilità di effettuare il **downgrade** del mio stesso account: ho quindi eseguito l'operazione intercettandola e inviando la relativa richiesta a **Burp Repeater**.
4. Analizzando la struttura del flusso multi-step, ho sfruttato la mancanza di verifica dei permessi sullo step specifico legato al cambio ruolo, modificando i parametri nella richiesta in Repeater con la sessione dell'utente standard per eseguire l'upgrade a `administrator`.

## Cosa ho imparato
* **Mappare tutte le funzioni disponibili, anche il downgrade:** Quando un endpoint sembra bloccato, osservare azioni correlate o inverse (come il downgrade dei privilegi) permette di vedere quali richieste riesce ad avviare un utente non privilegiato e dove si interrompono i controlli lato server.
* **Vulnerabilità nei flussi multi-step:** Nei processi divisi su più chiamate HTTP, gli sviluppatori spesso proteggono con rigore lo step iniziale o quello di conferma, ma dimenticano di verificare i permessi su uno dei passaggi interposti dando per scontato che l'utente non possa raggiungerlo direttamente.
* **Nota personale di approfondimento:** Anche se ho individuato la falla e capito come sfruttarla sul campo, voglio rivedere più nel dettaglio la logica esatta con cui il back-end gestiva gli stati intermedi della sessione tra i vari step.
