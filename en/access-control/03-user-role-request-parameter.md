# 03 - User role controlled by request parameter

* **Category:** Access Control
* **Objective:** Obtain admin privileges via a request parameter and delete `carlos`.
* **Steps:** Logged in with `wiener:peter`, sent the request to Repeater, changed `Admin=false` to `Admin=true`, accessed `/admin`, and deleted `carlos`.
* **Lesson:** Do not trust role flags sent by the client; verify the user's role server-side from the session.
