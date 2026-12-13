# 02 - Unprotected admin functionality with unpredictable URL

* **Category:** Access Control
* **Objective:** Find the unpredictable URL of the admin panel and delete `carlos`.
* **Steps:** Analyzed HTML and JS (HTTP history / DevTools), found the `/admin-...` path, and deleted `carlos`.
* **Lesson:** Client-side code is readable; a random URL does not replace server-side permission checks.
