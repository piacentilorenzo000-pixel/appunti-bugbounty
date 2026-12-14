# Technical Glossary: Web Security & HTTP Protocol

> **Why this file exists:** When studying web security and inspecting HTTP traffic, technical terms are often explained in overly abstract textbook language. I put together these definitions with practical examples and plain English so it's always crystal clear what is actually happening behind the scenes between client, proxy, and server.

---

## 1. Web Architecture & HTTP Anatomy

* **Endpoint:** The specific URL path (e.g., `/login`, `/profile`, `/api/orders`) behind which a server exposes a given functionality. Think of it as a specific service window inside a large building (`https://example.com`): depending on which window you knock on and what data you submit, the server performs a different action.
* **Framework (Back-End):** The software scaffolding used to build the server side of an application (e.g., *Express* for Node.js, *Spring* for Java, *Django* for Python, *Laravel* for PHP). It provides built-in tools to handle routing, cookies, sessions, and HTTP parsing, acting as a switchboard operator between the network and the developer's business logic.
* **Stateless Protocol:** HTTP has no built-in memory—every request travels completely independently from the ones before and after it. To recognize who you are across pages, servers rely on external mechanisms like session cookies or tokens. In *multi-step* workflows, this matters greatly: if the final confirmation step doesn't re-verify your permissions on its own, it blindly assumes you legitimately passed the earlier steps.
* **Front-End / Reverse Proxy vs Back-End:** Many modern applications use a two-tier setup. In front sits a **reverse proxy / WAF** (front-end) that receives internet traffic, filters URLs, or balances load; behind it sits the **application server** (back-end) running the core code. Whenever the two layers parse the same request differently (*parsing discrepancy*), security gaps appear.
* **Request Line, Query String, and Body:** The three primary areas of an HTTP request:
  * **Request Line (first line):** contains the HTTP verb, path, and optional query string (e.g., `GET /products?id=10 HTTP/2`).
  * **Query String:** key-value parameters appended to the URL after a question mark (`?key=value&other=1`), sitting directly on the first line.
  * **Body:** the payload section at the bottom of the request (separated from headers by a blank line), primarily used by `POST`, `PUT`, and `PATCH` to send structured data or form fields.

---

## 2. HTTP Verb Properties & Behavior

* **Safe Method:** An HTTP method is considered *safe* if, by specification, it is strictly read-only and does not alter server state (e.g., `GET`, `HEAD`, `OPTIONS`). In practice, poorly built applications frequently trigger state changes even on plain `GET` requests.
* **Idempotent:** An operation is *idempotent* if repeating it 10 times in a row with the exact same parameters leaves the server in the exact same state as running it once:
  * `DELETE /users/42` is **idempotent**: the first request deletes user `42`; every subsequent identical request leaves the user deleted.
  * `PUT /users/42` (with `name=Luca`) is **idempotent**: setting the name to `Luca` once or five times yields the exact same final state.
  * `POST /orders` is **not** idempotent: sending it twice creates two separate orders.
* **Parameter-Agnostic:** Refers to backend frameworks that, for developer convenience, pull incoming parameters from both the *query string* and the *request body* into a single unified object without checking which HTTP verb carried them. This allows different verbs (e.g., `GET` instead of `POST`) to trigger the exact same backend handler.
* **Override Headers (Routing & Method Override):** Non-standard HTTP headers honored by certain frameworks or reverse proxies to overwrite the path or verb declared on the request line:
  * *Routing override:* `X-Original-URL`, `X-Rewrite-URL` (rewrites the internal path processed by the backend).
  * *Method override:* `X-HTTP-Method-Override`, `X-HTTP-Method`, `X-Method-Override` (overrides the HTTP verb interpreted by the server).

---

## 3. Access Control & Vulnerabilities

* **Authentication (AuthN) vs Authorization (AuthZ):**
  * **Authentication:** verifies *who you are* (e.g., logging in with username and password to receive a session cookie).
  * **Authorization:** verifies *what you are allowed to do* once authenticated (e.g., a standard user can view their own profile, but cannot access the admin panel).
* **Privilege Escalation (Vertical vs Horizontal):**
  * **Vertical:** a lower-privileged user manages to perform actions or access features reserved for a higher role (e.g., standard user escalating to administrator).
  * **Horizontal:** a user accesses or modifies data belonging to another user at the same privilege level (e.g., reading another customer's invoices or chat logs).
* **IDOR (Insecure Direct Object Reference):** A common form of horizontal (or vertical) privilege escalation where an application uses a direct identifier (a numeric ID, username, or filename) to fetch a resource without verifying server-side that the logged-in user is authorized to access it.
* **Fragile Access Controls (URL-based, Method-based, Referer-based):** Server-side defenses that tie access restrictions to easily bypassed request attributes rather than verifying the session's actual role and ownership:
  * *URL-based:* blocks a path only at the front-end proxy while ignoring backend routing override headers.
  * *Method-based:* enforces authorization only on one specific HTTP verb (e.g., `POST`), leaving the same endpoint exposed via other verbs (`GET`, `HEAD`, etc.).
  * *Referer-based:* inspects the browser's `Referer` header to check which page the request originated from, overlooking the fact that any client-supplied header can be freely forged.
