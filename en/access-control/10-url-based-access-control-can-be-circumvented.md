# Lab 10: URL-based access control can be circumvented

## General Information

* **Category:** Access Control
* **Level:** Practitioner
* **Objective:** Bypass the front-end URL-based access control to access the admin panel and delete the user `carlos`.
* **Time to Solve:** ~6–8 minutes (after initially studying the theory and HTTP header syntax).

## Analysis & Walkthrough

1. **Analyzing Front-End Behavior:** Attempting to access `/admin` directly is blocked by the front-end/proxy layer.
2. **Testing Override Headers in Burp Repeater:** Sending a `GET / HTTP/2` request in **Burp Repeater** with the added header `X-Original-URL: /admin` allows the request to pass through the front-end (which only inspects `/` on the request line), while the back-end honors the header and returns the admin panel HTML.
3. **Identifying the Delete Endpoint:** Inspecting the admin panel HTML response revealed the user deletion endpoint: `/admin/delete?username=carlos`.
4. **Exploitation & Separating Path from Query String:** To trigger the final action, I kept the query string parameters on the HTTP request line (`GET /?username=carlos HTTP/2`) and placed only the path inside the header (`X-Original-URL: /admin/delete`), solving the lab.

## Personal Notes & Retrospective

* **Initial Study & Syntax:** Since this was my first *Practitioner*-level lab, I took time to read up on and get comfortable with the new concepts (two-tier front-end/back-end architecture) and the exact HTTP header syntax in Burp Repeater (avoiding quotes or leftover HTML snippets).
* **Key Rule to Remember on Query Strings:** Query string parameters (e.g., `?username=carlos`) must always be placed on the **first line of the HTTP request** (`GET /?username=carlos HTTP/2`), keeping only the path inside the `X-Original-URL` header.
* **Fast Execution:** Once I got the hang of the technical and syntactic details of adding headers in Repeater, I solved the lab in about **6–8 minutes** simply by adding `X-Original-URL: /admin/delete`.

## Root Cause

Access control is enforced solely at the front-end/reverse proxy layer based on the request line path, while the back-end application blindly trusts and processes the `X-Original-URL` header from untrusted external requests to override internal routing.

## Remediation

* **Backend Access Control Enforcement:** Always enforce authorization checks directly within the backend application rather than relying solely on front-end proxy or WAF rules.
* **Strip Untrusted Internal Headers:** Configure the reverse proxy to strip or overwrite routing override headers (`X-Original-URL`, `X-Rewrite-URL`, etc.) originating from external clients.
