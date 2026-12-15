# 🧩 Server-Side Parameter Pollution (SSPP) & API Mapping

> **Goal:** manipulate internal HTTP requests built by the back-end using URL-encoded syntax and leverage verbose API error messages to uncover hidden parameters and fields.

---

## 🔄 How the Internal Request Flow Works

In modern architectures, the public endpoint contacted by the browser often does not query the database directly, acting instead as a proxy toward a private microservice API:

    [Client]     POST /forgot-password   -->   username = mario
                                                    |
                                                    v  (unfiltered concatenation)
    [Back-end]   GET /internal/user?name=mario&role=user   -->   [Internal Micro-API]

If the front-end embeds user input into the internal query string without proper sanitization or encoding, URL syntax characters can alter the back-end call.

---

## 🔣 Key Query Syntax Characters (Always URL-Encoded)

| Character | URL-Encoded | Effect on Internal Query | Example Payload |
| :--- | :---: | :--- | :--- |
| `&` | `%26` | Appends a new parameter or overrides a trailing fixed one | `mario%26admin=true` |
| `#` | `%23` | Truncates the query string, dropping everything after it | `mario%23` |
| `?` | `%3f` | Starts a new query string (useful when input is placed in the path) | `mario%3fdebug=1` |
| `../` | `..%2f` | Traverses up the internal API endpoint path | `..%2fadmin%23` |

> [!IMPORTANT]
> **Why URL encoding (`%26`, `%23`) is mandatory:**
> If sent unencoded, `&` and `#` are parsed immediately by the front-end server (or stripped by the browser before transmission). Sending them URL-encoded ensures the front-end treats them as text, decodes them, and forwards them as literal syntax characters to the internal API.

---

## 🩺 Verbose Error Reconnaissance Playbook

In **Burp Repeater**, follow three structured steps while monitoring status codes and JSON error payloads:

1. **Confirm concatenation (`%26test=1`):**
   Append a non-existent parameter to your input. If the response shifts from normal behavior to an error like `"Invalid parameter: test"` or `"Parameter not supported"`, `%26` is being interpreted as a parameter delimiter by the internal API.
2. **Uncover hidden trailing parameters (`%23`):**
   Truncate the internal query with `%23`. If the API responds with `"Missing parameter: <name>"` or `"<name> is required"`, it exposes the exact name of the fixed parameter appended by the server.
3. **Override the discovered parameter (`%26<name>=...`):**
   Explicitly inject the revealed parameter with a test value (e.g., `%26<name>=invalid`) to inspect validation rules and identify valid field names or values.

> [!TIP]
> In Burp Repeater, highlight `&` or `#` and press **`Ctrl + U`** to URL-encode it cleanly without syntax mistakes.
