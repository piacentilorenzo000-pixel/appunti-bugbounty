# Cheatsheet: HTTP Methods (Verbs) & Functions

> **Personal Note:** I created this quick reference guide to free up mental bandwidth during testing—instead of wasting time and focus trying to recall every HTTP verb's behavior from memory, I can check it at a glance and dedicate all my brainpower to application logic and finding vulnerabilities.

## Quick Reference Table

| HTTP Verb | Primary Purpose | Where Data Travels | Safe? | Idempotent? | Key Notes for Web Security & Bug Bounty |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`GET`** | Reads / retrieves a resource | Query string (`?k=v`) | Yes | Yes | Often excluded from ACL rules designed only for write/state-changing actions |
| **`HEAD`** | Identical to `GET`, but returns headers only (no body) | Query string (`?k=v`) | Yes | Yes | Useful for probing endpoints or bypassing filters targeting `GET` specifically |
| **`POST`** | Submits data to create resources or trigger actions | Request body (or query) | No | No | Standard verb for forms and privileged actions; typically protected by ACL/CSRF |
| **`PUT`** | Replaces or creates a resource completely | Request body | No | Yes | If enabled without proper ACLs, may allow arbitrary file upload or overwrite |
| **`PATCH`** | Applies partial modifications to an existing resource | Request body | No | No | Can bypass access controls enforced exclusively on `POST` or `PUT` |
| **`DELETE`** | Deletes the specified resource | URL / Query string (or body) | No | Yes | Often blocked by WAF/ACLs, though the underlying action may work via other verbs |
| **`OPTIONS`** | Queries which HTTP methods are supported on an endpoint | None (URL/headers only) | Yes | Yes | Reveals allowed verbs (`Allow` header) and CORS configurations |
| **`TRACE`** | Diagnostics: echoes back the received request | None | Yes | Yes | Historically associated with Cross-Site Tracing (XST) and sensitive header leaks |
| **`CONNECT`** | Establishes a TCP tunnel (e.g., HTTPS through a proxy) | Authority (`host:port`) | No | No | Relevant when testing proxy behavior and routing rules |

## Key Concepts to Keep in Mind

* **Safe:** A method is considered *safe* if, by specification, it does not alter server state. In practice, poorly designed applications frequently perform state-changing actions over `GET`.
* **Idempotent:** An operation is *idempotent* if repeating it $N$ times with the same parameters leaves the server in the exact same state as executing it once (`GET`, `HEAD`, `PUT`, `DELETE`).
* **Parameter Agnostic:** Many backend frameworks extract parameters seamlessly from either the *query string* or the *request body*, enabling different HTTP verbs to trigger the exact same application logic.
