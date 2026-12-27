[Italiano](README.md) · **English**

<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-phone.en.svg">
  <img src="assets/banner.en.svg" width="100%" alt="Bug Bounty &amp; Web Security Notes">
</picture>

> Personal collection of testing methodologies, technical notes, and structured write-ups for **PortSwigger Web Security Academy** labs.

![Platform](https://img.shields.io/badge/Platform-PortSwigger_Academy-ff6633?style=flat-square)
![Labs](https://img.shields.io/badge/Labs_Completed-37-2ea44f?style=flat-square)
![Language](https://img.shields.io/badge/Docs-IT_%7C_EN-0969da?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-AI_Hacking-8957e5?style=flat-square)

> Everything here comes from training labs. Use these techniques only where you are authorized.

**Related project:** [ai-optimization-lab](https://github.com/piacentilorenzo000-pixel/ai-optimization-lab), local and cloud LLMs for recon, business logic and triage.

[![Access Control](https://img.shields.io/badge/Access_Control-1f6feb?style=for-the-badge)](#-access-control)
[![API Testing](https://img.shields.io/badge/API_Testing-8957e5?style=for-the-badge)](#-api-testing)
[![Authentication & Session](https://img.shields.io/badge/Authentication_%26_Session-d97706?style=for-the-badge)](#-authentication--session)
[![Business Logic](https://img.shields.io/badge/Business_Logic-0d9488?style=for-the-badge)](#-business-logic)

[📊 Progress](#-progress) · [📚 Cheatsheets](#-cheatsheets)

## 📊 Progress

| Module | 🟢 Apprentice | 🟡 Practitioner | 🔴 Expert | Status |
| :--- | :---: | :---: | :---: | :--- |
| 🔐 [Access Control](#-access-control) | 9 / 9 | 4 / 4 | — | ✅ Completed |
| 🔌 [API Testing](#-api-testing) | 1 / 1 | 3 / 3 | 1 / 1 | ✅ Completed |
| 🔑 [Authentication & Session](#-authentication--session) | 3 / 3 | 5 / 9 | — | ⏸️ Paused |
| 🧠 [Business Logic](#-business-logic) | 4 / 4 | 7 / 7 | 0 / 1 | ⏳ Expert to do |
| **Total** | | | | **37 labs** |

## 📚 Cheatsheets

| Sheet | What's inside |
| :--- | :--- |
| [HTTP Methods (Verbs) & Functions](en/cheatsheets/http-methods.md) | Complete breakdown of properties (*Safe*, *Idempotency*), Burp Repeater tips, and override headers. |
| [Technical Glossary: Web Security & HTTP Protocol](en/cheatsheets/technical-glossary.md) | Practical definitions of *Endpoint*, *Framework*, *Stateless*, *Parameter-agnostic*, AuthN/AuthZ, and fragile access controls. |
| [Server-Side Parameter Pollution (SSPP) & API Mapping](en/cheatsheets/server-side-parameter-pollution.md) | URL-encoded syntax table (`%26`, `%23`), internal flow diagram, and verbose error playbook in Burp Repeater. |
| [Authentication & Session: Enumeration, 2FA, Cookies & Reset](en/cheatsheets/authentication-session.md) | Burp Intruder modes (*Sniper*, *Pitchfork*, *Grep - Match*) and high-ROI vectors for login, sessions, and password reset. |

## 🔐 Access Control

9 Apprentice and 4 Practitioner, completed · [Module index](en/access-control/README.md)

| # | Lab | Level |
| :-: | :--- | :--- |
| 01 | [Unprotected admin functionality](en/access-control/01-unprotected-admin.md) | 🟢 Apprentice |
| 02 | [Unprotected admin functionality with unpredictable URL](en/access-control/02-unpredictable-admin-url.md) | 🟢 Apprentice |
| 03 | [User role controlled by request parameter](en/access-control/03-user-role-request-parameter.md) | 🟢 Apprentice |
| 04 | [User role can be modified in user profile](en/access-control/04-user-role-can-be-modified-in-user-profile.md) | 🟢 Apprentice |
| 05 | [User ID controlled by request parameter](en/access-control/05-user-id-controlled-by-request-parameter.md) | 🟢 Apprentice |
| 06 | [User ID controlled by request parameter, with unpredictable user IDs](en/access-control/06-user-id-controlled-by-request-parameter-unpredictable-ids.md) | 🟢 Apprentice |
| 07 | [User ID controlled by request parameter with data leakage in redirect](en/access-control/07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md) | 🟢 Apprentice |
| 08 | [User ID controlled by request parameter with password disclosure](en/access-control/08-user-id-controlled-by-request-parameter-in-post.md) | 🟢 Apprentice |
| 09 | [Insecure direct object references in chat transcripts](en/access-control/09-idor-chat-transcripts.md) | 🟢 Apprentice |
| 10 | [URL-based access control can be circumvented](en/access-control/10-url-based-access-control-can-be-circumvented.md) | 🟡 Practitioner |
| 11 | [Method-based access control can be circumvented](en/access-control/11-method-based-access-control.md) | 🟡 Practitioner |
| 12 | [Multi-step process with no access control on one step](en/access-control/12-multi-step-process-no-access-control-on-one-step.md) | 🟡 Practitioner |
| 13 | [Referer-based access control](en/access-control/13-referer-based-access-control.md) | 🟡 Practitioner |

<details>
<summary>Final retrospective: Apprentice</summary>

I completed all 9 Apprentice-level labs. Overall, the progression went smoothly, with the only two real slowdowns in **Lab 05** and **Lab 08**: in both cases, my attack logic was right from the start, but I got stuck due to simple spelling mistakes in parameter names and values (such as typing `admin` instead of `administrator`).

From this first phase, I take away two concrete lessons:
* **Technical precision and formal syntax:** always verify the exact syntax expected by the application (usernames, parameters, paths) before building complex hypotheses or switching strategies in Burp Repeater.
* **Lateral thinking:** never stop at the visible UI; observe indirect clues in server responses — such as sequential numbers in file URLs (`2.txt` hinting at `1.txt`), redirects, or pre-filled fields in the source code.

</details>

<details>
<summary>Final retrospective: Practitioner</summary>

I also wrapped up the Practitioner labs to round out the Access Control module.
Through these labs, I learned to better understand and leverage Access Control technical terminology and developed the ability to automatically spot, solve, and abuse simpler, recurring patterns—giving me bonus time to dig deeper into how things work under the hood.

</details>

## 🔌 API Testing

1 Apprentice, 3 Practitioner and 1 Expert, completed · [Module index](en/api-testing/README.md)

| # | Lab | Level |
| :-: | :--- | :--- |
| 01 | [Exploiting an API endpoint using documentation](en/api-testing/01-exploiting-api-endpoint-using-documentation.md) | 🟢 Apprentice |
| 02 | [Exploiting server-side parameter pollution in a query string](en/api-testing/02-exploiting-server-side-parameter-pollution-in-query-string.md) | 🟡 Practitioner |
| 03 | [Finding and exploiting an unused API endpoint](en/api-testing/03-finding-and-exploiting-unused-api-endpoint.md) | 🟡 Practitioner |
| 04 | [Exploiting a mass assignment vulnerability](en/api-testing/04-exploiting-a-mass-assignment-vulnerability.md) | 🟡 Practitioner |
| 05 | [Exploiting server-side parameter pollution in a REST URL](en/api-testing/05-exploiting-server-side-parameter-pollution-in-a-rest-url.md) | 🔴 Expert |

<details>
<summary>Final retrospective: Practitioner</summary>

Completed all 3 Practitioner labs (query-string SSPP, HTTP method switching on unused endpoints, and checkout Mass Assignment), sharpening API response inspection and clean JSON payload construction in Burp Repeater.

</details>

<details>
<summary>Final retrospective: Expert</summary>

I also completed the Expert lab on Server-Side Parameter Pollution in RESTful paths, though with extreme difficulty: combining path traversal (`../../`) to step out of `v2` and pivot into the legacy `v1` exposed via `openapi.json` took significant effort. Because of how demanding this lab was, I will revisit internal path normalization and routing across API versions with a fresh mind to solidify the mechanics.

</details>

## 🔑 Authentication & Session

3 Apprentice completed, 5 of 9 Practitioner · [Module index](en/authentication-session/README.md)

| # | Lab | Level | Status |
| :-: | :--- | :--- | :--- |
| 01 | [Username enumeration via different responses](en/authentication-session/01-username-enumeration-different-responses.md) | 🟢 Apprentice | ✅ Completed |
| 02 | [2FA simple bypass](en/authentication-session/02-2fa-simple-bypass.md) | 🟢 Apprentice | ✅ Completed |
| 03 | [Password reset broken logic](en/authentication-session/03-password-reset-broken-logic.md) | 🟢 Apprentice | ✅ Completed |
| 04 | [Username enumeration via subtly different responses](en/authentication-session/04-username-enumeration-subtly-different-responses.md) | 🟡 Practitioner | ✅ Completed |
| 05 | [Username enumeration via response timing](en/authentication-session/05-username-enumeration-response-timing.md) | 🟡 Practitioner | ✅ Completed |
| 06 | [Broken brute-force protection, IP block](en/authentication-session/06-broken-brute-force-ip-block.md) | 🟡 Practitioner | ✅ Completed |
| 07 | [Username enumeration via account lock](en/authentication-session/07-username-enumeration-account-lock.md) | 🟡 Practitioner | ✅ Completed |
| 08 | [2FA broken logic](en/authentication-session/08-2fa-broken-logic.md) | 🟡 Practitioner | ✅ Completed |
| 09 | Brute-forcing a stay-logged-in cookie | 🟡 Practitioner | ⏸️ Paused |
| 10 | Offline password cracking | 🟡 Practitioner | ⏸️ Paused |
| 11 | Password reset poisoning via middleware | 🟡 Practitioner | ⏸️ Paused |
| 12 | Password brute-force via password change | 🟡 Practitioner | ⏸️ Paused |

> **Paused:** focus on **Business Logic**; Labs `09–12` on hold.

## 🧠 Business Logic

4 Apprentice and 7 Practitioner completed, Expert to do · [Module index](en/business-logic/README.md)

| # | Lab | Level | Status |
| :-: | :--- | :--- | :--- |
| 01 | [Excessive trust in client-side controls](en/business-logic/01-excessive-trust-in-client-side-controls.md) | 🟢 Apprentice | ✅ Completed |
| 02 | [High-level logic vulnerability](en/business-logic/02-high-level-logic-vulnerability.md) | 🟢 Apprentice | ✅ Completed |
| 03 | [Inconsistent security controls](en/business-logic/03-inconsistent-security-controls.md) | 🟢 Apprentice | ✅ Completed |
| 04 | [Flawed enforcement of business rules](en/business-logic/04-flawed-enforcement-of-business-rules.md) | 🟢 Apprentice | ✅ Completed |
| 05 | [Low-level logic flaw](en/business-logic/05-low-level-logic-flaw.md) | 🟡 Practitioner | ✅ Completed |
| 06 | [Inconsistent handling of exceptional input](en/business-logic/06-inconsistent-handling-of-exceptional-input.md) | 🟡 Practitioner | ✅ Completed |
| 07 | [Weak isolation on dual-use endpoint](en/business-logic/07-weak-isolation-on-dual-use-endpoint.md) | 🟡 Practitioner | ✅ Completed |
| 08 | [Insufficient workflow validation](en/business-logic/08-insufficient-workflow-validation.md) | 🟡 Practitioner | ✅ Completed |
| 09 | [Authentication bypass via flawed state machine](en/business-logic/09-authentication-bypass-via-flawed-state-machine.md) | 🟡 Practitioner | ✅ Completed |
| 10 | [Infinite money logic flaw](en/business-logic/10-infinite-money-logic-flaw.md) | 🟡 Practitioner | ✅ Completed |
| 11 | [Authentication bypass via encryption oracle](en/business-logic/11-authentication-bypass-via-encryption-oracle.md) | 🟡 Practitioner | ✅ Completed (with walkthrough) |
| 12 | Bypassing access controls using email address parsing discrepancies | 🔴 Expert | ⏳ To do |
