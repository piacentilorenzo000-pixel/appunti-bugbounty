### 01 - Enumerazione username tramite risposte diverse
* **Endpoint:** `POST /login` -> **Difetto:** Messaggio di errore distinto tra utente inesistente (`Invalid username`) e utente valido (`Incorrect password`) -> **Payload:** `username=<VALID_USER>&password=<FUZZ_LIST>` (Sniper)
