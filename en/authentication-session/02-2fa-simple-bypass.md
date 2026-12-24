### 02 - 2FA simple bypass
* **Endpoint:** `GET /my-account` -> **Flaw:** Session already authenticated after first step (`POST /login`) without verifying `/login2` completion -> **Payload:** Direct request `GET /my-account?id=carlos` skipping `/login2`
