# 02 - Unprotected admin functionality with unpredictable URL

- **Categoria:** Access Control
- **Obiettivo:** Trovare l'URL non prevedibile del pannello admin ed eliminare `carlos`.
- **Passaggi:** Analizzato HTML e JS (HTTP history / DevTools), trovato percorso `/admin-...` e eliminato `carlos`.
- **Lezione:** Il codice client-side è leggibile; un URL casuale non sostituisce il controllo permessi lato server.
