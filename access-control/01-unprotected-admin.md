# 01 - Unprotected admin functionality

- **Categoria:** Access Control
- **Obiettivo:** Individuare il pannello admin non protetto ed eliminare `carlos`.
- **Passaggi:** Controllato `/robots.txt`, trovato `Disallow: /administrator-panel-...`, aperto l'URL ed eliminato `carlos`.
- **Lezione:** `/robots.txt` non protegge l'endpoint; servono controlli di autorizzazione lato server.
