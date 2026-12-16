[🇮🇹 Versione Italiana](README.md) · 🇬🇧 **English**

# 🛡️ Bug Bounty & Web Security Notes

> Personal collection of testing methodologies, technical notes, and structured write-ups for **PortSwigger Web Security Academy** labs.

![Platform](https://img.shields.io/badge/Platform-PortSwigger_Academy-ff6633?style=flat-square)
![Labs](https://img.shields.io/badge/Labs_Completed-21-2ea44f?style=flat-square)
![Language](https://img.shields.io/badge/Docs-IT_%7C_EN-0969da?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

---

## 📊 Learning Progress

| Module | Level | Status | Progress |
| :--- | :--- | :---: | :---: |
| 🔐 **Access Control** | Apprentice | ✅ Completed | `9 / 9` |
| 🔐 **Access Control** | Practitioner | ✅ Completed | `4 / 4` |
| 🔌 **API Testing** | Apprentice | ✅ Completed | `1 / 1` |
| 🔌 **API Testing** | Practitioner | ✅ Completed | `3 / 3` |
| 🔌 **API Testing** | Expert | ✅ Completed | `1 / 1` |
| 🔑 **Authentication & Session** | Apprentice | 🔄 In Progress | `3 / 4` |
| 🔑 **Authentication & Session** | Practitioner | ⏳ Not Started | `0 / 8` |

---

## 📚 Resources & Cheatsheets

* 📘 **[HTTP Methods (Verbs) & Functions](en/cheatsheets/http-methods.md)** — Complete breakdown of properties (*Safe*, *Idempotency*), Burp Repeater tips, and override headers.
* 📖 **[Technical Glossary: Web Security & HTTP Protocol](en/cheatsheets/technical-glossary.md)** — Practical definitions of *Endpoint*, *Framework*, *Stateless*, *Parameter-agnostic*, AuthN/AuthZ, and fragile access controls.
* 🧩 [Server-Side Parameter Pollution (SSPP) & API Mapping](en/cheatsheets/server-side-parameter-pollution.md) — URL-encoded syntax table (`%26`, `%23`), internal flow diagram, and verbose error playbook in Burp Repeater.
* 🔑 [Authentication & Session: Enumeration, 2FA, Cookies & Reset](en/cheatsheets/authentication-session.md) — Burp Intruder modes (*Sniper*, *Pitchfork*, *Grep - Match*) and high-ROI vectors for login, sessions, and password reset.

---

## 🗂️ Table of Contents

### 🔐 Access Control

#### 🟢 Apprentice — Completed (`9 / 9`)

- [01 - Unprotected admin functionality](en/access-control/01-unprotected-admin.md)
- [02 - Unprotected admin functionality with unpredictable URL](en/access-control/02-unpredictable-admin-url.md)
- [03 - User role controlled by request parameter](en/access-control/03-user-role-request-parameter.md)
- [04 - User role can be modified in user profile](en/access-control/04-user-role-can-be-modified-in-user-profile.md)
- [05 - User ID controlled by request parameter](en/access-control/05-user-id-controlled-by-request-parameter.md)
- [06 - User ID controlled by request parameter, with unpredictable user IDs](en/access-control/06-user-id-controlled-by-request-parameter-unpredictable-ids.md)
- [07 - User ID controlled by request parameter with data leakage in redirect](en/access-control/07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md)
- [08 - User ID controlled by request parameter with password disclosure](en/access-control/08-user-id-controlled-by-request-parameter-in-post.md)
- [09 - Insecure direct object references in chat transcripts](en/access-control/09-idor-chat-transcripts.md)

> 📝 **Final Retrospective – Apprentice Module (Access Control)**
>
> I completed all 9 Apprentice-level labs. Overall, the progression went smoothly, with the only two real slowdowns in **Lab 05** and **Lab 08**: in both cases, my attack logic was right from the start, but I got stuck due to simple spelling mistakes in parameter names and values (such as typing `admin` instead of `administrator`).
>
> From this first phase, I take away two concrete lessons:
> * **Technical precision and formal syntax:** always verify the exact syntax expected by the application (usernames, parameters, paths) before building complex hypotheses or switching strategies in Burp Repeater.
> * **Lateral thinking:** never stop at the visible UI; observe indirect clues in server responses — such as sequential numbers in file URLs (`2.txt` hinting at `1.txt`), redirects, or pre-filled fields in the source code.

#### 🟡 Practitioner — Completed (`4 / 4`)

- [10 - URL-based access control can be circumvented](en/access-control/10-url-based-access-control-can-be-circumvented.md)
- [11 - Method-based access control can be circumvented](en/access-control/11-method-based-access-control.md)
- [12 - Multi-step process with no access control on one step](en/access-control/12-multi-step-process-no-access-control-on-one-step.md)
- [13 - Referer-based access control](en/access-control/13-referer-based-access-control.md)

> 📝 **Final summary — Practitioner Module (Access Control)**
> I also wrapped up the Practitioner labs to round out the Access Control module.
> Through these labs, I learned to better understand and leverage Access Control technical terminology and developed the ability to automatically spot, solve, and abuse simpler, recurring patterns—giving me bonus time to dig deeper into how things work under the hood.

---

### 🔌 API Testing

#### 🟢 Apprentice — Completed (`1 / 1`)

* [01 - Exploiting an API endpoint using documentation](en/api-testing/01-exploiting-api-endpoint-using-documentation.md)

#### 🟡 Practitioner — Completed (`3 / 3`)

* [02 - Exploiting server-side parameter pollution in a query string](en/api-testing/02-exploiting-server-side-parameter-pollution-in-query-string.md)
* [03 - Finding and exploiting an unused API endpoint](en/api-testing/03-finding-and-exploiting-unused-api-endpoint.md)
* [04 - Exploiting a mass assignment vulnerability](en/api-testing/04-exploiting-a-mass-assignment-vulnerability.md)

> 📄 **Final Review — Practitioner Module (API Testing)** Completed all 3 Practitioner labs (query-string SSPP, HTTP method switching on unused endpoints, and checkout Mass Assignment), sharpening API response inspection and clean JSON payload construction in Burp Repeater.

#### 🔴 Expert — Completed (`1 / 1`)

* [05 - Exploiting server-side parameter pollution in a REST URL](en/api-testing/05-exploiting-server-side-parameter-pollution-in-a-rest-url.md)

> 📄 **Final Review — Expert Module (API Testing)** I also completed the Expert lab on Server-Side Parameter Pollution in RESTful paths, though with extreme difficulty: combining path traversal (`../../`) to step out of `v2` and pivot into the legacy `v1` exposed via `openapi.json` took significant effort. Because of how demanding this lab was, I will revisit internal path normalization and routing across API versions with a fresh mind to solidify the mechanics.

---

### 🔑 Authentication & Session

🟢 **Apprentice — In Progress (`3 / 4`)**

* [01 - Username enumeration via different responses](en/authentication-session/README.md#01---username-enumeration-via-different-responses)
* [02 - 2FA simple bypass](en/authentication-session/README.md#02---2fa-simple-bypass)
* [03 - Password reset broken logic](en/authentication-session/README.md#03---password-reset-broken-logic)
* [04 - Username enumeration via subtly different responses](en/authentication-session/README.md#04---username-enumeration-via-subtly-different-responses)

🟡 **Practitioner — Not Started (`0 / 8`)**

* [05 - Username enumeration via response timing](en/authentication-session/README.md#05---username-enumeration-via-response-timing)
* [06 - Broken brute-force protection, IP block](en/authentication-session/README.md#06---broken-brute-force-protection-ip-block)
* [07 - Username enumeration via account lock](en/authentication-session/README.md#07---username-enumeration-via-account-lock)
* [08 - Broken brute-force protection, multiple credentials per request](en/authentication-session/README.md#08---broken-brute-force-protection-multiple-credentials-per-request)
* [09 - 2FA broken logic](en/authentication-session/README.md#09---2fa-broken-logic)
* [10 - Brute-forcing a stay-logged-in cookie](en/authentication-session/README.md#10---brute-forcing-a-stay-logged-in-cookie)
* [11 - Offline password cracking](en/authentication-session/README.md#11---offline-password-cracking)
* [12 - Password reset poisoning via middleware](en/authentication-session/README.md#12---password-reset-poisoning-via-middleware)
