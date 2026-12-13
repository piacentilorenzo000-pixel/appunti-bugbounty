# 01 - Unprotected admin functionality

* **Category:** Access Control
* **Objective:** Identify the unprotected admin panel and delete `carlos`.
* **Steps:** Checked `/robots.txt`, found `Disallow: /administrator-panel-...`, opened the URL, and deleted `carlos`.
* **Lesson:** `/robots.txt` does not protect an endpoint; proper server-side authorization checks are required.
