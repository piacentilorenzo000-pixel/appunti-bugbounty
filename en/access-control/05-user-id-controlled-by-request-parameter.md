# 05 - User ID controlled by request parameter

* **Category:** Access Control
* **Objective:** Access another user's account and retrieve their API key via a client-controllable identifier parameter.
* **Time:** ~7 minutes and 40 seconds.

## Steps Taken

1. Logged in with `wiener:peter` and observed the account page behavior and requests in Burp.
2. Analyzed the user identifier parameter in the request to the account endpoint.
3. Changed the value to target `carlos` and verified the returned response.
4. Extracted `carlos`'s API key and submitted it to complete the lab.

## Technical Analysis & Key Takeaway

* **Vulnerability:** Broken Access Control / Insecure Direct Object Reference (IDOR) based on a client-modifiable user identifier.
* **Takeaway:** The server must verify that the authenticated user in the session actually has the right to access the requested resource.

## How I Figured It Out

* I realized it when I kept seeing that `id` just took the username: trying to change the reference to `carlos`, I immediately saw that the backend responded without blocking cross-account access.
