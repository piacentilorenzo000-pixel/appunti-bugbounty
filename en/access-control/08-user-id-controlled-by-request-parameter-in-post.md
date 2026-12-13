# PortSwigger Access Control — Lab 08

## Status

* **Result:** Solved
* **NOTE:** I got stuck for 40 minutes because I kept typing `admin` instead of `administrator`. Lesson learned: always double-check exact spelling before formulating complex hypotheses in Repeater.

## Analysis & Method

* **Starting point:** analysis of the `POST` request related to password updates in Burp Suite (`Proxy` -> `HTTP history` -> `Repeater`).
* **Avoided unnecessary routing/protocol changes:** (`GET` on a `POST`-only endpoint -> `405 Method Not Allowed`, host modifications -> `421 Misdirected Request`, switching protocols traffic `101`).
* **Targeted check** on the relevant parameter/field using the exact value expected by the application (`administrator`).

## Takeaway

* Always verify the exact values (usernames, parameters, expected format) before making complex assumptions about server behavior.
* Keep the baseline clean in Repeater and change one thing at a time.
