# Lab 11: Method-based access control can be circumvented

* **Level:** Practitioner
* **Category:** Access Control
* **Goal:** Promote the user `wiener` to administrator using a low-privileged account (`carlos:montoya`).

---

## Analysis & Reconnaissance

1. First, I log in with the admin credentials (`administrator:admin`) to inspect how the user management panel works.
2. Promoting or demoting a user sends a `POST /admin-roles` request with `username=...&action=upgrade` inside the request body.
3. I send this request to **Burp Repeater** as a baseline, log out of `administrator`, and log in as the regular user `carlos` (`carlos:montoya`), grabbing his active `session` cookie.

---

## Exploitation

1. Replaying the original `POST /admin-roles` request with `carlos`'s active session cookie returns `401 Unauthorized`, confirming that access control is properly enforced on `POST`.
2. Next, I test whether the authorization check is tied strictly to the HTTP verb. In **Burp Repeater**, right-clicking the request and selecting **`Change request method`** converts the request from `POST` to `GET`, moving the parameters from the body into the *query string*:

```http
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<active-carlos-cookie>
```

3. The backend parses the parameters from the *query string* and executes the privilege upgrade without triggering the `POST`-only access control rule, promoting `wiener` to administrator and solving the lab.

---

## Mistakes Made & Lessons Learned

* **Forgetting to update the session cookie in Burp Repeater:** I had the right attack idea right away—switching from `POST` to `GET` and moving the parameters to the *query string*—and the request itself was properly formatted, yet I kept getting `401 Unauthorized`. Checking the solution confirmed that my logic and actions were completely spot-on, and the only thing holding me back was an operational oversight: after logging out of `administrator` to sign in as `carlos`, the old invalidated admin session cookie was still sitting in my Repeater tab (which is why the server kept returning a fresh `Set-Cookie` header). As soon as I swapped in `carlos`'s active session cookie, the exploit worked on the first try.
* **Not letting the "state change = POST/PUT only" bias limit testing:** Early on, I focused mostly on state-changing verbs (`POST`, `PUT`) or tried `HEAD`, assuming a plain `GET` wouldn't trigger a role update. In *parameter-agnostic* frameworks, however, the backend handler executes the exact same logic on `GET` as long as the parameters are passed in the *query string*.
* **Rule of thumb going forward:** Whenever I switch accounts in the browser during access control testing, the very first thing to double-check in Repeater is the `Cookie: session=...` header—before second-guessing the payload or the attack logic.

---

## Root Cause & Remediation

* **Why it happens:** Authorization is bound to a specific `(endpoint, HTTP method)` pair—blocking only `POST`—while the underlying backend controller is *parameter-agnostic* (pulling parameters seamlessly from either the body or the *query string*) and runs the exact same handler on `GET` requests.
* **How to fix it:** Enforce authorization checks centrally on the action/resource regardless of the HTTP verb used, and explicitly disallow unused HTTP methods on sensitive endpoints.
