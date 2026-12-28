[Italiano](../../cheatsheets/metodi-http.md) · **English** · [Main index](../../README.en.md)

# Cheatsheet: HTTP Methods (Verbs) & Functions

> [!NOTE]
> **Operational reference:** quick lookup covering behavior, properties, and attack vectors of standard HTTP verbs when testing web applications and REST APIs in Burp Suite.

## Quick Reference Matrix

| Verb | Purpose · Practical Notes for Web Security & APIs |
| :--- | :--- |
| `GET` | **Reads or retrieves a resource**<br>Where Data Travels: Query string (`?k=v`)<br>Safe? Yes · Idempotent? Yes<br>Often excluded from block rules designed only for state-changing actions |
| `HEAD` | **Same as `GET`, returns headers only**<br>Where Data Travels: Query string (`?k=v`)<br>Safe? Yes · Idempotent? Yes<br>Useful for probing endpoints or bypassing filters targeting only `GET` |
| `POST` | **Creates resources or triggers actions**<br>Where Data Travels: Body (or query string)<br>Safe? No · Idempotent? No<br>Standard verb for forms and actions; usually protected by ACL/CSRF |
| `PUT` | **Replaces or creates a resource from scratch**<br>Where Data Travels: Request body<br>Safe? No · Idempotent? Yes<br>Left unprotected, may allow arbitrary file upload or resource overwrite |
| `PATCH` | **Partially updates an existing resource**<br>Where Data Travels: Body (often JSON)<br>Safe? No · Idempotent? No<br>Common in REST APIs; can bypass checks applied exclusively to `POST`/`PUT` |
| `DELETE` | **Deletes the specified resource**<br>Where Data Travels: URL path / Query / Body<br>Safe? No · Idempotent? Yes<br>Frequently exposed on REST routes (`/api/user/<id>`) without auth checks |
| `OPTIONS` | **Queries which HTTP methods are supported**<br>Where Data Travels: None<br>Safe? Yes · Idempotent? Yes<br>Reveals active verbs in the `Allow` header and CORS configuration |
| `TRACE` | **Echoes back the received request**<br>Where Data Travels: None<br>Safe? Yes · Idempotent? Yes<br>Useful to check whether intermediate proxies inject sensitive headers |
| `CONNECT` | **Opens a TCP tunnel (e.g., HTTPS via proxy)**<br>Where Data Travels: Authority (`host:port`)<br>Safe? No · Idempotent? No<br>Used to test proxy behavior and routing rules |

## Three Core Concepts to Keep in Mind

* **Safe:** on paper it does not alter server state, yet poorly designed apps often execute state-changing logic on `GET` requests.
* **Idempotent:** repeating the exact same call multiple times leaves the server in the same state as the first execution (`GET`, `HEAD`, `PUT`, `DELETE`).
* **Parameter-Agnostic:** many frameworks read parameters interchangeably from the *query string* or the *body*, letting you switch HTTP verbs without losing payload data.

## Practical Tricks & Burp Suite Repeater

### 1. Method Override Example on APIs / Proxies
When a front-end filter blocks `DELETE` or `PATCH` on the request line, test sending a `POST` request with an override header:

    POST /api/user/carlos HTTP/2
    Host: example.web-security-academy.net
    X-HTTP-Method-Override: DELETE
    Content-Length: 0

### 2. Handy Burp Repeater Shortcuts
* **Quick `POST` ↔ `GET` toggle:** **right-click** anywhere in the Repeater request pane and choose **`Change request method`**. Burp automatically moves parameters between the *body* and *query string* while updating `Content-Type` and `Content-Length`.
* **Enumerating verbs on API endpoints:** whenever you spot a read endpoint (e.g., `GET /api/user/wiener`), systematically test `OPTIONS`, `PATCH`, `PUT`, and `DELETE` by editing the first word of the *Request Line* (including `Content-Type: application/json` when sending a JSON payload).

> [!TIP]
> If an API responds with **`405 Method Not Allowed`**, inspect the **`Allow`** response header immediately—it often lists the exact verbs accepted by that endpoint.
