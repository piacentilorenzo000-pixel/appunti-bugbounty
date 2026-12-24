### 03 - Password reset broken logic
* **Endpoint:** `POST /forgot-password` -> **Flaw:** Reset token (`temp-forgot-password-token`) is not bound to the requesting user, allowing `username` tampering in the body -> **Payload:** `temp-forgot-password-token=<TOKEN>&username=carlos&new-password-1=peter&new-password-2=peter`
