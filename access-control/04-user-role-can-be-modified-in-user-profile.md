# 04 - User role can be modified in user profile

- **Categoria:** Access Control
- **Obiettivo:** Modificare il ruolo utente tramite il profilo e accedere a `/admin` per eliminare l'utente `carlos`.

## Passaggi eseguiti
1. Effettuato il login con `wiener:peter` e intercettato in Burp la richiesta di aggiornamento del profilo.
2. Inviata la richiesta in **Repeater** e osservato il payload/risposta JSON relativo al profilo (incluso `roleid`).
3. Provato ad aggiungere/modificare `roleid:2` per scalare i privilegi.
4. Ricaricata la pagina nel browser, aperto il pannello admin ed eliminato `carlos`.

## Analisi tecnica e lezione chiave
- **Vulnerabilità:** Privilege Escalation tramite parametro di ruolo modificabile nella richiesta di aggiornamento profilo.
- **Takeaway:** Il backend non deve mai fidarsi di campi sensibili come il ruolo inviati nel body della richiesta.

## Errori fatti e cosa ho imparato
- **Filtro `js` attivo in Burp:** Avevo attivo il filtro `js,gif,jpg,png,ico,css,woff,woff2,ttf,svg` nella HTTP history, che nascondeva i file JavaScript utili a capire meglio cosa stava succedendo. Rimuovere `js` (lasciando pure le immagini e le altre risorse statiche) mi ha permesso di vedere meglio il quadro.
- **Virgola mancante nel JSON:** Ho perso un sacco di tempo (dopo aver avuto l'idea giusta quasi subito) perché non avevo messo la virgola tra le coppie chiave-valore nel JSON. Controllare sempre la sintassi esatta del payload prima di pensare che l'idea sia sbagliata.
