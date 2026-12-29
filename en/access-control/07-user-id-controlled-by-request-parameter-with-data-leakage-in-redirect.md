# Lab 07 — User ID controlled by request parameter with data leakage in redirect

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../access-control/07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | **8 min** (date: `2026-12-12`) |
| **Session note** | Quick recon both authenticated and unauthenticated |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | Broken Access Control / Data Leakage in Redirect (CWE-284, CWE-639) |

## Summary

If I tried to open another user's data, the app sent me back with a
redirect. But the data was already in the body of that response.

## Mechanism & Attack

- **Observation:** when I changed the ID in the URL the browser followed the redirect, but in
  Burp the response already had the data I was looking for.
- **Setup:** I started with a quick look at every feature of the app, both logged in
  and logged out. Changing the URL and watching the traffic in the proxy, I
  noticed that the HTTP response had no real check on the data it returned,
  so putting in the target ID was enough to read it.

~~~text
# Request with target ID intercepted in Burp (no follow redirect)
HTTP response -> redirect, body still populated with sensitive data
~~~

- **Note:** the browser doesn't show the body of a redirect, so look at the whole
  response in Burp Proxy or Repeater.

## Root Cause & Fix

- **Cause:** the server sent the redirect but kept building the page (an `exit` was
  missing), and it didn't check permissions on the data.
- **Fix:** check permissions before reading the data and stop right after the
  redirect.

## B2B SaaS Takeaway

> [!IMPORTANT]
> A `302` or an error on the page doesn't mean everything is blocked. When I
> try other people's IDs I always look at the body and length of the
> response, without following the redirect.
