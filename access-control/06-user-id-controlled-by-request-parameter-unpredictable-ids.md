# 06 - User ID controlled by request parameter, with unpredictable user IDs

- **Stato:** Completato
- **Data:** 2026-12-11
- **Vulnerabilità:** IDOR / Broken Access Control con identificativo non prevedibile
- **Pattern chiave:** Anche quando l'ID utente non è prevedibile (es. UUID/stringa casuale), se l'applicazione lo espone in chiaro in altre pagine o risposte pubbliche e non verifica i permessi lato backend sulla richiesta del profilo, la vulnerabilità resta sfruttabile.
- **Note personali e retrospettiva:** In questo lab ho avuto difficoltà iniziali perché ho pensato in modo troppo lineare e scontato, cercando di prevedere o forzare l'ID invece di analizzare sistematicamente dove l'applicazione stessa lo espone nelle risposte HTTP.
