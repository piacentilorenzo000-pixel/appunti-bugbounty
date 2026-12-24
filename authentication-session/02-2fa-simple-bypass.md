### 02 - Bypass semplice della 2FA
* **Endpoint:** `GET /my-account` -> **Difetto:** Sessione autenticata già dopo il primo step (`POST /login`) senza verificare il completamento di `/login2` -> **Payload:** Richiesta diretta `GET /my-account?id=carlos` saltando `/login2`
