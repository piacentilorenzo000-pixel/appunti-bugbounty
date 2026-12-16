# Authentication & Session — High-ROI Cheatsheet (IT / EN)

## 1. Burp Intruder & Segnali / Signals
| Modalità / Mode | Uso / Use Case | Cosa guardare / What to check |
| :--- | :--- | :--- |
| **Sniper** | 1 posizione `§payload§` (lista username o codici 2FA `0000`-`9999`) | **Status**, **Length** (anche 1 byte diverso), **Response received (ms)** |
| **Pitchfork** | 2+ posizioni in parallelo `1-a-1` (es. user/pass o header IP + tentativo) | Accoppiamento esatto riga 1 con riga 1 |
| **Grep - Match** | *Settings -> Grep - Match* (es. `Invalid username`) | Spunta automatica sulle risposte che contengono/escludono la stringa |

---

## 2. Vettori ad Alta Resa / High-ROI Attack Vectors

### A. Enumerazione & Bypass Blocchi / Enumeration & Rate-Limit Bypass
- **IT:** Confronta sempre risposta, lunghezza e tempi tra utente valido e inesistente (password lunghe amplificano il ritardo dell'hash). Aggira i blocchi con `X-Forwarded-For`, array JSON di password o un login valido (`wiener`) ogni pochi tentativi.
- **EN:** Compare response body, length, and timing between valid and invalid users (long passwords amplify hash delay). Bypass lockouts via `X-Forwarded-For`, JSON password arrays, or a valid login (`wiener`) every few attempts.

### B. Flussi Multi-Step & 2FA / Multi-Step Flows & 2FA Bypass
- **IT:** Dopo il primo step (`POST /login`), prova a forzare direttamente `/my-account` in Repeater. Controlla se `POST /login2` accetta lo scambio utente (`verify=carlos`) usando il codice arrivato sulla tua email.
- **EN:** After step one (`POST /login`), force-browse `/my-account` directly in Repeater. Check if `POST /login2` allows swapping the target user (`verify=carlos`) while submitting the OTP sent to your email.

### C. Cookie & Sessioni / Cookies & Session Management
- **IT:** Ispeziona ogni cookie extra (es. `stay-logged-in`) con *Inspector* o *Decoder* (spesso Base64 `user:md5(password)`). Verifica se al cambio password le vecchie sessioni restano ancora valide.
- **EN:** Inspect extra cookies (e.g., `stay-logged-in`) via *Inspector* or *Decoder* (often Base64 `user:md5(password)`). Test whether existing sessions remain valid after a password change.

### D. Password Reset Flaws
- **IT:** Richiedi il reset per te (`wiener`), prendi il token dalla tua email e invia il `POST` finale cambiando `username=carlos`. Testa anche `X-Forwarded-Host` per dirottare il link con il token della vittima.
- **EN:** Request a reset for yourself (`wiener`), grab your token, and submit the final `POST` with `username=carlos`. Also test `X-Forwarded-Host` to leak the victim's reset link and token.
