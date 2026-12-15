# 📖 Technical Glossary: Web Security & HTTP Protocol

> [!NOTE]
> **Why this file:** a practical reference covering core web architecture, HTTP protocol mechanics, and access control concepts in direct operational language, making it clear what happens between client, proxy, and back-end during target analysis.

---

## 1. 🏗️ Web Architecture & HTTP Anatomy

### Anatomy of an HTTP Request
An HTTP request is divided into **three distinct sections** separated by a blank line:

    GET /api/orders?status=active HTTP/2       <-- 1. Request Line (Method + Path + Query String)
    Host: example.com                          <-- 2. Headers (Metadata, Cookies, Content-Type)
    Cookie: session=xyz123
                                               <-- (Mandatory blank line)
    {"note": "express delivery"}               <-- 3. Body (Used mainly with POST, PUT, PATCH)

### Front-End / Reverse Proxy vs Back-End

| Layer | Architectural Role | Security Risk |
| :--- | :--- | :--- |
| **Front-End / Reverse Proxy / WAF** | Receives internet traffic, load-balances requests, and enforces perimeter URL rules. | May parse paths, encodings, or headers differently than the back-end (*parsing discrepancy*). |
| **Application Server (Back-End)** | Executes business logic, queries the database, and handles permissions and APIs. | Trusting front-end filters or internal headers blindly leaves direct authorization gaps. |

### Core Concepts
* **Endpoint:** exact URL path (e.g., `/login`, `/profile`, `/api/user/carlos`) where the server exposes a specific feature or resource.
* **Framework (Back-End):** server-side software scaffold (e.g., *Express*, *Spring*, *Django*, *Laravel*) that handles routing, sessions, JSON parsing, and HTTP requests.
* **Stateless Protocol:** HTTP retains no memory between consecutive requests; user identity is reconstructed on every call via session cookies or tokens (`Authorization`). In *multi-step* flows, if the final step fails to verify prior state, intermediate steps can be skipped.
* **Auto-Binding (Mass Assignment):** framework behavior that automatically maps JSON fields sent by the client onto internal database object properties (e.g., `role`, `is_admin`).

---

## 2. ⚙️ Properties & Behavior of HTTP Verbs

* **Safe Method:** an HTTP method is *safe* if, by specification, it only retrieves data without altering server state (`GET`, `HEAD`, `OPTIONS`). In practice, poorly built applications sometimes trigger state changes even via plain `GET` requests.
* **Parameter-Agnostic:** framework behavior that merges all incoming parameters (from both *query string* and *body*) into a single unified collection, allowing different verbs (`GET` instead of `POST`) to trigger the exact same handler.

### Idempotency in Practice

| Request | Idempotent? | Effect of Repeating the Call Multiple Times |
| :--- | :---: | :--- |
| `DELETE /api/users/42` | ✅ Yes | The first call deletes user `42`; subsequent calls leave the final state unchanged. |
| `PUT /api/users/42` (`name=Luca`) | ✅ Yes | Setting the name to `Luca` once or five times produces the exact same end state. |
| `POST /api/orders` | ❌ No | Sending the request twice creates two separate orders in the database. |

### Override Headers

| Category | Common Headers | Effect on the Back-End |
| :--- | :--- | :--- |
| **Routing Override** | `X-Original-URL`, `X-Rewrite-URL` | Overrides the URL path read by the application compared to the *Request Line*. |
| **Method Override** | `X-HTTP-Method-Override`, `X-HTTP-Method`, `X-Method-Override` | Changes the HTTP verb interpreted by the framework (e.g., from `POST` to `DELETE`). |

---

## 3. 🛡️ Access Control & Vulnerabilities

### Authentication vs Authorization

| Concept | Core Question | Practical Example |
| :--- | :--- | :--- |
| **Authentication (`AuthN`)** | *Who are you?* | Logging in with username and password and receiving a session cookie. |
| **Authorization (`AuthZ`)** | *What are you allowed to do?* | An authenticated user can view their own profile, but cannot delete other accounts. |

### Escalation & Fragile Controls
* **Vertical Privilege Escalation:** a standard user accesses functionality reserved for a higher role (e.g., an `admin` panel).
* **Horizontal Privilege Escalation:** a user accesses or modifies data belonging to another user at the same privilege level.
* **IDOR (*Insecure Direct Object Reference*):** vulnerability where an API uses a direct identifier (numeric ID, username, filename) to fetch a resource without checking whether the caller owns it.

| Fragile Defense | How It Works | Why It Fails |
| :--- | :--- | :--- |
| **URL-based** | Blocks a path solely at the front-end proxy. | Bypassable via rewrite headers (`X-Original-URL`) or path variations. |
| **Method-based** | Protects an endpoint only on a specific verb (e.g., `POST`). | Exposed on other methods (`GET`, `HEAD`, `PATCH`, `DELETE`) or via method override. |
| **Referer-based** | Checks the `Referer` header sent by the browser. | Any HTTP client or proxy can arbitrarily spoof headers in a request. |
| **Allowlist** | API Testing / AuthZ | Explicit list of the only fields, parameters, or values permitted to be accepted and modified by an endpoint; primary defense against Mass Assignment. *(e.g., `allowed_fields = ["bio", "timezone"]`)* |
| **Hidden Parameters** | API Testing | Attributes present in the server-side data model (or internal API query) that are omitted from the UI but can still be modified or injected in requests. *(e.g., `"is_featured": true`)* |
| **RESTful API** | API Testing | API architecture built around resources identified by uniform URL paths where the performed operation depends on the HTTP verb (GET, POST, PUT, PATCH, DELETE). *(e.g., `PATCH /api/products/1/price`)* |
| **HTTP Method Switching** | API Testing | Technique of changing the HTTP verb on a known API route (e.g., from GET to PATCH or DELETE) to uncover functionality not exposed by the front-end. *(e.g., `GET -> PATCH`)* |
| **405 Method Not Allowed & Allow Header** | HTTP / API Testing | Status code indicating that the route exists but does not support the submitted verb; the Allow response header often lists the accepted HTTP methods. *(e.g., `Allow: GET, PATCH, OPTIONS`)* |
| **415 Unsupported Media Type & Content-Type** | HTTP / API Testing | Status code returned when the HTTP method is active but the back-end parser expects a specific request body format declared via Content-Type. *(e.g., `Content-Type: application/json`)* |
| **Server-Side Parameter Pollution (SSPP)** | API Testing | Injection of unsanitized syntax or parameters into user input that gets embedded into an internal server-to-server API request. *(e.g., `username=administrator%26field=reset_token%23`)* |
| **URL Encoding (%26 and %23)** | HTTP / SSPP | Percent-encoding of reserved characters (%26 for &, %23 for #) so the front-end parser forwards them intact into the internal back-end query. *(e.g., `%26 / %23`)* |
| **Front-end JS Bundle Analysis** | Recon / API Testing | Inspecting client-side .js files in HTTP history to uncover hidden API routes, internal field names, and client-built redirect URLs. *(e.g., `data.result -> /forgot-password?reset_token=`)* |

> [!TIP]
> **Operational rule:** never trust what the UI hides or disables. Always verify what the endpoint actually accepts in **Burp Repeater**.
