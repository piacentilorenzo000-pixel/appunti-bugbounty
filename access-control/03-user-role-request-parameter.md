# 03 - User role controlled by request parameter

- **Categoria:** Access Control
- **Obiettivo:** Ottenere i privilegi admin tramite parametro della richiesta ed eliminare `carlos`.
- **Passaggi:** Login con `wiener:peter`, inviata richiesta a Repeater, cambiato `Admin=false` in `Admin=true`, aperto `/admin` ed eliminato `carlos`.
- **Lezione:** Non fidarsi di flag di ruolo inviati dal client; verificare il ruolo lato server dalla sessione.
