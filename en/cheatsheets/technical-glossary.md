[Italiano](../../cheatsheets/glossario-tecnico.md) · **English** · [Main index](../../README.en.md)

# 📖 Technical Glossary: Web Security & HTTP Protocol

> [!NOTE]
> **Why this file:** practical reference of core web architecture, HTTP, access control, and API testing concepts explained directly and operationally, keeping clear what happens between client, proxy, and server while testing a target.

**Quick navigation:** [1. Architecture & HTTP](#1-web-architecture--http-anatomy) · [2. Verbs & Headers](#2-http-verbs--control-headers) · [3. Access Control](#3-access-control--authentication) · [4. API Testing](#4-api-testing--application-vulnerabilities)

---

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
| Term | What it means in practice | Security risk or operational detail |
| :--- | :--- | :--- |
| **Front-End / Reverse Proxy / WAF** | Receives internet traffic, balances load, and applies perimeter URL filters. | May parse paths, encodings, or headers differently from the back-end (*parsing discrepancy*). |
| **Application Server (Back-End)** | Runs business logic, queries the database, and enforces permissions and APIs. | Blindly trusting front-end filters or internal headers exposes direct vulnerabilities. |
| **Endpoint** | Specific URL path (e.g., `/login`, `/profile`, `/api/user/carlos`) exposing a resource or function. | Always check how it responds to different HTTP methods and path variations. |
| **Framework (Back-End)** | Server-side software structure (e.g., *Express*, *Spring*, *Django*, *Laravel*) handling routing, sessions, and JSON parsing. | Default auto-binding and parameter handling behaviors often create edge cases. |
| **Stateless Protocol** | HTTP keeps no memory between requests; identity is sent on every call via session cookies or tokens (`Authorization`). | In *multi-step* flows, if the final step fails to verify prior steps, you can skip them. |
| **Front-end JS Bundle Analysis** | Inspecting `.js` files loaded by the browser in *HTTP history* to find API routes, internal fields, and client-built URLs. | Example: `data.result -> /forgot-password?reset_token=`. |

---

## 2. HTTP Verbs & Control Headers

### HTTP Method Properties
* **Safe Method:** designed to retrieve data without altering server state (`GET`, `HEAD`, `OPTIONS`). In practice, poorly built apps sometimes modify state even via `GET`.
* **Parameter-Agnostic:** framework behavior that merges *query string* and *body* parameters into one unified container, allowing different verbs (e.g., `GET` instead of `POST`) to trigger the same logic.
* **HTTP Method Switching:** changing the HTTP verb on a known route (e.g., `GET -> PATCH` or `DELETE`) to uncover functionality not exposed by the front-end.

### Idempotency in Practice
| Request | Idempotent? | Effect of repeating the call multiple times |
| :--- | :---: | :--- |
| `DELETE /api/users/42` | ✅ Yes | The first call deletes user `42`; subsequent calls leave the final state unchanged. |
| `PUT /api/users/42` (`name=Luke`) | ✅ Yes | Setting the name to `Luke` once or five times produces the exact same state. |
| `POST /api/orders` | ❌ No | Sending the request twice creates two separate orders in the database. |

### Useful Headers & Status Codes
| Term | Usage / Meaning | Practical Example |
| :--- | :--- | :--- |
| **Routing Override** | Headers that overwrite the URL path read by the application compared to the *Request Line*. | `X-Original-URL`, `X-Rewrite-URL` |
| **Method Override** | Headers that alter the HTTP verb interpreted by the back-end framework. | `X-HTTP-Method-Override`, `X-HTTP-Method`, `X-Method-Override` |
| **405 Method Not Allowed & `Allow`** | Indicates the route exists but rejects the submitted verb; the `Allow` header often lists accepted methods. | `Allow: GET, PATCH, OPTIONS` |
| **415 Unsupported Media Type & `Content-Type`** | The HTTP method is active, but the parser requires a specific body format declared via `Content-Type`. | `Content-Type: application/json` |
| **URL Encoding (`%26` and `%23`)** | Percent-encoding reserved characters (`%26` for `&`, `%23` for `#`) so the front-end parser forwards them intact to the back-end. | `username=admin%26field=reset_token%23` |

---

## 3. Access Control & Authentication

### Authentication vs Authorization
| Concept | Key Question | Practical Example |
| :--- | :--- | :--- |
| **Authentication (`AuthN`)** | *Who are you?* | Logging in with credentials and receiving a session cookie or token. |
| **Authorization (`AuthZ`)** | *What are you allowed to do?* | An authenticated user can read their own profile, but cannot delete another user's account. |

### Escalation & Fragile Defenses
* **Vertical Privilege Escalation:** a standard user accesses functionality reserved for a higher-privileged role (e.g., `admin` panel).
* **Horizontal Privilege Escalation:** a user reads or modifies resources belonging to another user at the same privilege level.
* **IDOR (*Insecure Direct Object Reference*):** using a direct identifier (numeric ID, username, filename) to access a resource without ownership verification.

| Fragile Defense | How it works | Why it fails |
| :--- | :--- | :--- |
| **URL-based** | Blocks a path only at the front-end proxy. | Bypassed using rewrite headers (`X-Original-URL`) or path variations. |
| **Method-based** | Protects an endpoint only on one verb (e.g., `POST`). | Exposed on alternative methods (`GET`, `HEAD`, `PATCH`, `DELETE`) or via *method override*. |
| **Referer-based** | Checks the `Referer` header sent by the browser. | Any client or proxy can freely spoof the header in the request. |

---

## 4. API Testing & Application Vulnerabilities

| Term | Scope | What it is & how to spot it | Practical Example |
| :--- | :--- | :--- | :--- |
| **Mass Assignment (Auto-binding)** | `API Testing` | Framework automatically binds request body fields (e.g., JSON) to internal object properties without filtering. | Sending `"isAdmin": true` in a `PATCH`/`POST` |
| **Allowlist** | `API Testing` / `AuthZ` | Explicit list of the only fields or values permitted on input; primary defense against *Mass Assignment*. | `allowed_fields = ["bio", "timezone"]` |
| **Hidden Parameters** | `API Testing` | Fields present in the server-side data model (or internal API query) omitted from the UI but accepted by the back-end. | `"is_featured": true` |
| **RESTful API** | `API Testing` | Architecture built around resource URLs where the operation depends on the HTTP verb (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`). | `PATCH /api/products/1/price` |
| **Server-Side Parameter Pollution (SSPP)** | `API Testing` | Injecting unvalidated syntax or parameters into user input that gets embedded into an internal back-end API request. | `username=administrator%26field=reset_token%23` |

> [!TIP]
> **Operational rule:** never trust what the UI hides or disables. Always verify what the endpoint actually accepts in **Burp Repeater**.
