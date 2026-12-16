# 🟡 04 - Enumerazione username tramite risposte leggermente diverse

> 🇬🇧 **[English Version](../en/authentication-session/04-username-enumeration-subtly-different-responses.md)** · 📖 **[Cheatsheet](../cheatsheets/authentication-session.md)** · 🏠 **[Indice](../README.md)**

* **Endpoint:** `POST /login` -> **Difetto:** Messaggio di errore quasi identico tra username inesistente (`Invalid username or password.`) e valido (`Invalid username or password`, senza punto finale), rilevabile via Grep - Extract/Match o `Length` -> **Payload:** Sniper su `username`, poi Sniper su `password` (`username=<VALID_USER>&password=<FUZZ_LIST>`) -> `302 Found`

> **Nota:** Avevo già capito e impostato il flusso corretto fin da subito — mi sembrava strano non vedere differenze. Controllando i primi 5 step come indizio ho scoperto il classico errore di battitura nel grep (non avevo messo il punto finale). Appena l'ho notato, mi è bastato tirare uno Sniper sulla password dello username trovato per chiudere il lab.
