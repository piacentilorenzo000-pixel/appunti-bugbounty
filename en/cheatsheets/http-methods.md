# Cheatsheet: HTTP Methods (Verbs) & Functions

> **Why this file exists:** I put together this quick reference so I don't have to memorize every single HTTP verb and its quirks while testing an application. Keeping it handy frees up mental bandwidth and lets me focus entirely on application logic and hunting for vulnerabilities.

## Quick Reference Table

| HTTP Verb | What It Does | Where Data Travels | Safe? | Idempotent? | Practical Notes for Web Security & Bug Bounty |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`GET`** | Reads or retrieves a resource | Query string (`?k=v`) | Yes | Yes | Often left out of access control rules designed only for write actions |
| **`HEAD`** | Same as `GET`, but returns headers only (no body) | Query string (`?k=v`) | Yes | Yes | Handy for probing endpoints or bypassing filters targeting `GET` specifically |
| **`POST`** | Sends data to create resources or trigger actions | Request body (or query) | No | No | Standard verb for forms and privileged actions; usually guarded by ACLs/CSRF |
| **`PUT`** | Replaces or creates a resource from scratch | Request body | No | Yes | If left exposed without checks, it may allow arbitrary file uploads or overwrites |
| **`PATCH`** | Updates only part of an existing resource | Request body | No | No | Can slip past access controls enforced exclusively on `POST` or `PUT` |
| **`DELETE`** | Removes the specified resource | URL / Query string (or body) | No | Yes | Frequently blocked by WAFs or ACLs, though the backend action may work via other verbs |
| **`OPTIONS`** | Asks the server which HTTP methods are supported | None (URL/headers only) | Yes | Yes | Reveals allowed verbs (`Allow` header) and sheds light on CORS configurations |
| **`TRACE`** | Diagnostics: echoes the received request back | None | Yes | Yes | Historically tied to Cross-Site Tracing (XST) and sensitive header leaks |
| **`CONNECT`** | Opens a TCP tunnel (e.g., HTTPS through a proxy) | Authority (`host:port`) | No | No | Relevant when testing proxy behavior and routing rules |

## Three Concepts Worth Remembering

* **Safe:** On paper, a method is *safe* if it doesn't alter server state. In practice, poorly built applications often trigger state changes even on plain `GET` requests.
* **Idempotent:** An operation is *idempotent* if repeating it multiple times with the same parameters leaves the server in the exact same state as running it once (`GET`, `HEAD`, `PUT`, `DELETE`).
* **Parameter Agnostic:** Many backend frameworks pull parameters seamlessly from either the *query string* or the *request body*, letting different HTTP verbs trigger the exact same logic.

## Practical Tricks & Burp Suite

* **Switching Methods on the Fly in Burp Repeater (`Change request method`):**
  * **Right-clicking** inside the request pane in Repeater and selecting **`Change request method`** automatically converts the request layout between `POST` and `GET`.
  * When switching from `POST` to `GET`, Burp moves parameters from the **body** into the **query string** on the first line (`?key=value`) and strips body-related headers (`Content-Type`, `Content-Length`).
  * To test other verbs (`PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`, or custom methods), simply edit the verb keyword at the start of the first HTTP line manually.
* **HTTP Method Override Headers:**
  * Some frameworks and reverse proxies accept non-standard headers to override the verb specified on the request line:
    * `X-HTTP-Method-Override: <METHOD>`
    * `X-HTTP-Method: <METHOD>`
    * `X-Method-Override: <METHOD>`
  * Useful when a perimeter filter blocks a specific verb on the *request line*, while the backend trusts these headers.
