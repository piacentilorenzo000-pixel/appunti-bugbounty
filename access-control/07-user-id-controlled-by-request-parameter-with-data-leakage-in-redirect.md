# 07 - User ID controlled by request parameter with data leakage in redirect

- **Stato:** Completato (risolto in 8 minuti)
- **Data:** 2026-12-12
- **Vulnerabilità:** Broken Access Control / Data Leakage nella risposta HTTP di redirect
- **Pattern chiave:** Anche quando l'applicazione blocca l'accesso non autorizzato con un redirect, se include comunque i dati sensibili nel corpo della risposta HTTP prima del reindirizzamento, basta intercettare il traffico nel proxy e manipolare l'ID nella richiesta per leggere le informazioni.
- **Metodologia e note personali:** Ho iniziato facendo una ricognizione veloce su tutte le funzionalità dell'applicazione sia da loggato sia da non loggato. Modificando l'URL e osservando il traffico nel proxy, ho notato che la risposta HTTP generata non applicava alcun controllo reale sui dati restituiti e permetteva di recuperare le informazioni semplicemente inserendo l'ID target.
