[Italiano](../../cheatsheets/glossario-tecnico.md) · **English** · [Main index](../../README.en.md)

# Technical Glossary: Web Security & HTTP Protocol

> [!NOTE]
> **Why this file:** practical reference of core web architecture, HTTP, access control, and API testing concepts explained directly and operationally, keeping clear what happens between client, proxy, and server while testing a target.

**Quick navigation:** [1. Architecture & HTTP](#1-web-architecture--http-anatomy) · [2. Verbs & Headers](#2-http-verbs--control-headers) · [3. Access Control](#3-access-control--authentication) · [4. API Testing](#4-api-testing--application-vulnerabilities)

## 1. Web Architecture & HTTP Anatomy

### Anatomy of an HTTP Request
An HTTP request is divided into **three distinct zones** separated by a blank line:

```http
GET /api/orders?status=active HTTP/2   <-- 1. Request Line (Method + Path + Query String)
Host: example.com                     <-- 2. Headers (Metadata, Cookies, Content-Type)
Cookie: session=xyz123

                                      <-- (Mandatory blank line)
{"note": "fast delivery"}             <-- 3. Body (Mainly used in POST, PUT, PATCH)
```

### Core Components
| Term · What it means in practice |
| :--- |
| **Front-End / Reverse Proxy / WAF**<br>Receives internet traffic, balances load, and applies perimeter URL filters.<br>*Security risk or operational detail:* May parse paths, encodings, or headers differently from the back-end (*parsing discrepancy*). |
| **Application Server (Back-End)**<br>Runs business logic, queries the database, and enforces permissions and APIs.<br>*Security risk or operational detail:* Blindly trusting front-end filters or internal headers exposes direct vulnerabilities. |
| **Endpoint**<br>Specific URL path (e.g., `/login`, `/profile`, `/api/user/carlos`) exposing a resource or function.<br>*Security risk or operational detail:* Always check how it responds to different HTTP methods and path variations. |
| **Framework (Back-End)**<br>Server-side software structure (e.g., *Express*, *Spring*, *Django*, *Laravel*) handling routing, sessions, and JSON parsing.<br>*Security risk or operational detail:* Default auto-binding and parameter handling behaviors often create edge cases. |
| **Stateless Protocol**<br>HTTP keeps no memory between requests; identity is sent on every call via session cookies or tokens (`Authorization`).<br>*Security risk or operational detail:* In *multi-step* flows, if the final step fails to verify prior steps, you can skip them. |
| **Front-end JS Bundle Analysis**<br>Inspecting `.js` files loaded by the browser in *HTTP history* to find API routes, internal fields, and client-built URLs.<br>*Security risk or operational detail:* Example: `data.result -> /forgot-password?reset_token=`. |

## 2. HTTP Verbs & Control Headers

### HTTP Method Properties
* **Safe Method:** designed to retrieve data without altering server state (`GET`, `HEAD`, `OPTIONS`). In practice, poorly built apps sometimes modify state even via `GET`.
* **Parameter-Agnostic:** framework behavior that merges *query string* and *body* parameters into one unified container, allowing different verbs (e.g., `GET` instead of `POST`) to trigger the same logic.
* **HTTP Method Switching:** changing the HTTP verb on a known route (e.g., `GET -> PATCH` or `DELETE`) to uncover functionality not exposed by the front-end.

### Idempotency in Practice
| Request | Effect of repeating the call multiple times |
| :--- | :--- |
| `DELETE /api/users/42` | **Idempotent?** Yes<br>The first call deletes user `42`; subsequent calls leave the final state unchanged. |
| `PUT /api/users/42` (`name=Luke`) | **Idempotent?** Yes<br>Setting the name to `Luke` once or five times produces the exact same state. |
| `POST /api/orders` | **Idempotent?** No<br>Sending the request twice creates two separate orders in the database. |

### Useful Headers & Status Codes
| Term · Usage / Meaning |
| :--- |
| **Routing Override**<br>Headers that overwrite the URL path read by the application compared to the *Request Line*.<br>*Practical Example:* `X-Original-URL`, `X-Rewrite-URL` |
| **Method Override**<br>Headers that alter the HTTP verb interpreted by the back-end framework.<br>*Practical Example:* `X-HTTP-Method-Override`, `X-HTTP-Method`, `X-Method-Override` |
| **405 Method Not Allowed & `Allow`**<br>Indicates the route exists but rejects the submitted verb; the `Allow` header often lists accepted methods.<br>*Practical Example:* `Allow: GET, PATCH, OPTIONS` |
| **415 Unsupported Media Type & `Content-Type`**<br>The HTTP method is active, but the parser requires a specific body format declared via `Content-Type`.<br>*Practical Example:* `Content-Type: application/json` |
| **URL Encoding (`%26` and `%23`)**<br>Percent-encoding reserved characters (`%26` for `&`, `%23` for `#`) so the front-end parser forwards them intact to the back-end.<br>*Practical Example:* `username=admin%26field=reset_token%23` |

## 3. Access Control & Authentication

### Authentication vs Authorization
| Concept · Key Question |
| :--- |
| **Authentication (`AuthN`)**<br>*Who are you?*<br>*Practical Example:* Logging in with credentials and receiving a session cookie or token. |
| **Authorization (`AuthZ`)**<br>*What are you allowed to do?*<br>*Practical Example:* An authenticated user can read their own profile, but cannot delete another user's account. |

### Escalation & Fragile Defenses
* **Vertical Privilege Escalation:** a standard user accesses functionality reserved for a higher-privileged role (e.g., `admin` panel).
* **Horizontal Privilege Escalation:** a user reads or modifies resources belonging to another user at the same privilege level.
* **IDOR (*Insecure Direct Object Reference*):** using a direct identifier (numeric ID, username, filename) to access a resource without ownership verification.

| Fragile Defense · How it works |
| :--- |
| **URL-based**<br>Blocks a path only at the front-end proxy.<br>*Why it fails:* Bypassed using rewrite headers (`X-Original-URL`) or path variations. |
| **Method-based**<br>Protects an endpoint only on one verb (e.g., `POST`).<br>*Why it fails:* Exposed on alternative methods (`GET`, `HEAD`, `PATCH`, `DELETE`) or via *method override*. |
| **Referer-based**<br>Checks the `Referer` header sent by the browser.<br>*Why it fails:* Any client or proxy can freely spoof the header in the request. |

## 4. API Testing & Application Vulnerabilities

| Term · What it is & how to spot it |
| :--- |
| **Mass Assignment (Auto-binding)**<br>Framework automatically binds request body fields (e.g., JSON) to internal object properties without filtering.<br>*Scope:* `API Testing`<br>*Practical Example:* Sending `"isAdmin": true` in a `PATCH`/`POST` |
| **Allowlist**<br>Explicit list of the only fields or values permitted on input; primary defense against *Mass Assignment*.<br>*Scope:* `API Testing` / `AuthZ`<br>*Practical Example:* `allowed_fields = ["bio", "timezone"]` |
| **Hidden Parameters**<br>Fields present in the server-side data model (or internal API query) omitted from the UI but accepted by the back-end.<br>*Scope:* `API Testing`<br>*Practical Example:* `"is_featured": true` |
| **RESTful API**<br>Architecture built around resource URLs where the operation depends on the HTTP verb (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).<br>*Scope:* `API Testing`<br>*Practical Example:* `PATCH /api/products/1/price` |
| **Server-Side Parameter Pollution (SSPP)**<br>Injecting unvalidated syntax or parameters into user input that gets embedded into an internal back-end API request.<br>*Scope:* `API Testing`<br>*Practical Example:* `username=administrator%26field=reset_token%23` |

> [!TIP]
> **Operational rule:** never trust what the UI hides or disables. Always verify what the endpoint actually accepts in **Burp Repeater**.
