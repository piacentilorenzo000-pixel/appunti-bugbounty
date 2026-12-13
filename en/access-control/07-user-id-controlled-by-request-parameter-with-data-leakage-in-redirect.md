# 07 - User ID controlled by request parameter with data leakage in redirect

* **Status:** Completed (solved in 8 minutes)
* **Date:** 2026-12-12
* **Vulnerability:** Broken Access Control / Data Leakage in HTTP redirect response
* **Key Pattern:** Even when the application blocks unauthorized access with a redirect, if it still includes sensitive data in the HTTP response body before redirecting, intercepting traffic in the proxy and tampering with the ID in the request is enough to read the data.
* **Methodology & Personal Notes:** I started by doing a quick reconnaissance of all application features both while logged in and logged out. By modifying the URL and observing traffic in the proxy, I noticed that the generated HTTP response did not enforce any real access control on the returned data and allowed retrieving the information simply by entering the target ID.
