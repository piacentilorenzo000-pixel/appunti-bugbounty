# PortSwigger Access Control — Lab 08

## Stato
- **Esito:** Risolto
- **NOTA:** Sono rimasto bloccato per 40 minuti perché continuavo a scrivere `admin` invece di `administrator`. Lezione imparata: controllare sempre l'ortografia esatta prima di fare ipotesi complesse su Repeater.

## Analisi e metodo
- Punto di partenza: analisi della richiesta `POST` legata all'aggiornamento password in Burp Suite (`Proxy` → `HTTP history` → `Repeater`).
- Evitate variazioni inutili su routing/protocollo (`GET` su endpoint che accetta solo `POST` → `405 Method Not Allowed`, modifiche sull'host → `421 Misdirected Request`, traffico switching protocols `101`).
- Verifica mirata sul parametro/campo rilevante utilizzando il valore esatto atteso dall'applicazione (`administrator`).

## Takeaway
- Verificare sempre i valori esatti (nomi utente, parametri, formato atteso) prima di fare ipotesi complesse sul comportamento del server.
- Mantenere pulita la baseline su Repeater e cambiare una cosa alla volta.
