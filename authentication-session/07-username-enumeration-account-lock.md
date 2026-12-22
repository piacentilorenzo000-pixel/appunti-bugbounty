# 🟡 07 - Enumerazione username tramite blocco account

> 🇬🇧 **[English Version](../en/authentication-session/07-username-enumeration-account-lock.md)** · 📖 **[Cheatsheet](../cheatsheets/authentication-session.md)** · 🏠 **[Indice](../README.md)**


**Il bug**
Dopo qualche errore l'account si bloccava solo se lo username esisteva davvero. Anche a blocco attivo, la password giusta dava un `200 OK` diverso dagli errori normali e dal blocco.

**Come l'ho risolto**
Con Turbo Intruder in sequenza (`concurrentConnections=1`, `pipeline=False`, `table.add(req)`): prima 5 tentativi di fila per username finché è uscita l'anomalia, poi `%s` sulla password. Anche con tutti `200`, c'erano 3 gruppi netti: errori (`3389` B / `1862` parole), blocco (`3441` B / `1875` parole) e `666666` (`3310` B / `1825` parole). La logica mi è tornata in 10–15 min; ci ho messo di più per stanchezza dal setup di oggi (più un `504` iniziale e mezza lista tagliata).

**Cosa mi porto dietro**
Non fermarmi a `Status 200` o `TTFB`: guardare sempre `Words`, `Length`, `Retries: 0` e verificare che la lista sia intera. Fix corretto: stesse risposte e blocco identico per utenti veri e finti, senza distinguere la password a blocco attivo.
