# 06 - User ID controlled by request parameter, with unpredictable user IDs

* **Status:** Completed
* **Date:** 2026-12-11
* **Vulnerability:** IDOR / Broken Access Control with an unpredictable identifier.
* **Key Pattern:** Even when a user ID is not predictable (e.g., UUID/random string), if the application exposes it in plain text on other pages or public responses and does not enforce backend permission checks on the profile request, the vulnerability remains exploitable.
* **Personal Notes & Retrospective:** In this lab I had initial difficulties because I thought too linearly and predictably, trying to guess or brute-force the ID instead of systematically analyzing where the application itself exposes it in HTTP responses.
