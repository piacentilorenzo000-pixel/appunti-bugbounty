[Italiano](../../cheatsheets/server-side-parameter-pollution.md) · **English** · [Main index](../../README.en.md)

# Server-Side Parameter Pollution (SSPP) & API Mapping

> **Goal:** manipulate internal HTTP requests built by the back-end using URL-encoded syntax and leverage verbose API error messages to uncover hidden parameters and fields.

## How the Internal Request Flow Works

In modern architectures, the public endpoint contacted by the browser often does not query the database directly, acting instead as a proxy toward a private microservice API:

    [Client]     POST /forgot-password   -->   username = mario
                                                    |
                                                    v  (unfiltered concatenation)
    [Back-end]   GET /internal/user?name=mario&role=user   -->   [Internal Micro-API]

If the front-end embeds user input into the internal query string without proper sanitization or encoding, URL syntax characters can alter the back-end call.

## Key Query Syntax Characters (Always URL-Encoded)

| Character<br>URL-Encoded | Effect on Internal Query |
| :--- | :--- |
| `&`<br>`%26` | Appends a new parameter or overrides a trailing fixed one<br>**Example Payload:** `mario%26admin=true` |
| `#`<br>`%23` | Truncates the query string, dropping everything after it<br>**Example Payload:** `mario%23` |
| `?`<br>`%3f` | Starts a new query string (useful when input is placed in the path)<br>**Example Payload:** `mario%3fdebug=1` |
| `../`<br>`..%2f` | Traverses up the internal API endpoint path<br>**Example Payload:** `..%2fadmin%23` |

> [!IMPORTANT]
> **Why URL encoding (`%26`, `%23`) is mandatory:**
> If sent unencoded, `&` and `#` are parsed immediately by the front-end server (or stripped by the browser before transmission). Sending them URL-encoded ensures the front-end treats them as text, decodes them, and forwards them as literal syntax characters to the internal API.

## Verbose Error Reconnaissance Playbook

In **Burp Repeater**, follow three structured steps while monitoring status codes and JSON error payloads:

1. **Confirm concatenation (`%26test=1`):**
   Append a non-existent parameter to your input. If the response shifts from normal behavior to an error like `"Invalid parameter: test"` or `"Parameter not supported"`, `%26` is being interpreted as a parameter delimiter by the internal API.
2. **Uncover hidden trailing parameters (`%23`):**
   Truncate the internal query with `%23`. If the API responds with `"Missing parameter: <name>"` or `"<name> is required"`, it exposes the exact name of the fixed parameter appended by the server.
3. **Override the discovered parameter (`%26<name>=...`):**
   Explicitly inject the revealed parameter with a test value (e.g., `%26<name>=invalid`) to inspect validation rules and identify valid field names or values.

> [!TIP]
> In Burp Repeater, highlight `&` or `#` and press **`Ctrl + U`** to URL-encode it cleanly without syntax mistakes.

## SSPP in URL Path vs Query String

When you submit input to the front-end, it often gets forwarded into an internal API request. Your first step is figuring out **where** your input lands in that server-to-server call: after the `?` (query string) or directly inside the route itself (URL path).

### 1. Identifying Where Your Input Lands
| Probe in Repeater · What you are testing · How to read the response |
| :--- |
| Append `%23` (`#`) to the value (e.g., `wiener%23`)<br>**Suffix truncation**<br>If the response differs from `wiener`, the server was appending a fixed suffix after your input (e.g., `/api/users/<input>/profile`). |
| Append `%26key=val` (`&`)<br>**Internal query string**<br>If the server accepts it without breaking the base lookup, your input sits inside a query string (`?user=wiener&key=val`). |
| `%26` returns *Not found* / *Invalid user*<br>**Internal URL path**<br>The back-end treats `%26` as part of the resource name rather than a parameter separator. Try `%3f` (`?`) to open a query string yourself. |

### 2. Navigating the Internal API via Path Traversal (`../`)
Once you confirm that your input is embedded in the internal **URL path** (e.g., `/api/private/users/<input>`), you can use `../` sequences to climb directories and reach other back-end routes:

* **Climb path levels:** sending `wiener/../../other_endpoint` shifts the internal request to `/api/private/other_endpoint`.
* **Strip trailing suffixes:** if the server always appends a fixed tail (e.g., `/details`), terminate your payload with `%23` (e.g., `wiener/../../other_endpoint%23`) to avoid `404` errors.
* **Bypass front-end normalization:** if the front-end proxy blocks or resolves plain `../`, try partial or full URL encoding (`%2e%2e/` or `%2e%2e%2f`).

### 3. Discovering Internal API Documentation
When you can traverse internal routes with `../`, point the path toward common locations where frameworks expose OpenAPI / Swagger definitions (often ending with `%23`):

| Path to probe · What it typically exposes |
| :--- |
| `/openapi.json` · `/swagger.json`<br>Full API specification listing routes, HTTP methods, and expected parameters. |
| `/api-docs` · `/v1/api-docs`<br>JSON or HTML documentation of active endpoints on the internal API. |
| `/swagger/v1/swagger.json` · `/docs`<br>Interactive schemas or versioned API definitions. |

> [!TIP]
> **Quick Repeater workflow:** also inspect front-end `.js` bundles for version prefixes (such as `/api/v1/`) and watch how status codes (`404`, `400`, `405`, `500`) shift as you step upward with `../`—they immediately tell you when you hit the API root.
