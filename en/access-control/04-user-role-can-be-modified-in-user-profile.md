# Lab 04 — User role can be modified in user profile

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../access-control/04-user-role-can-be-modified-in-user-profile.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | `js` filter active in Burp and missing comma in JSON |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | Privilege Escalation via Profile Update (CWE-284, CWE-915) |

## Summary

The JSON request that updates the profile also accepted the role field,
`roleid`. With `roleid:2` I became admin, opened `/admin` and deleted
`carlos`.

## Mechanism & Attack

- **Observation:** after logging in with `wiener:peter`, the profile JSON response also
  showed `roleid`.
- **Setup:** I sent the update request to Repeater, added `roleid:2` to the JSON, then
  reloaded the page and opened `/admin`.

~~~text
# Login wiener:peter -> profile update in Burp Repeater
# JSON body modified with role field
"roleid": 2  -> admin privileges assigned
# Browser reload -> /admin unlocked -> delete carlos
~~~

- **Note:** I had the `js,gif,jpg,png,ico,css,woff,woff2,ttf,svg` filter on in HTTP
  history, and it was hiding the JavaScript files that would have helped me
  understand what was going on. Removing `js` (and leaving images and other
  static files) let me see the picture better. I lost a lot of time (after
  having the right idea almost straight away) because I hadn't put the comma
  between the key-value pairs in the JSON. Always check the exact payload
  syntax before thinking the idea is wrong.

## Root Cause & Fix

- **Cause:** mass assignment: the server saved every field in the JSON without removing
  the ones a user shouldn't touch.
- **Fix:** keep a list on the server of the fields a user can edit, and leave out
  `roleid` and anything else that gives permissions.

## B2B SaaS Takeaway

> [!IMPORTANT]
> Endpoints like `PATCH /profile` or `PUT /users/me` sometimes save the JSON
> as it is. If I see `roleid`, `isAdmin` or `orgRole` in a response, I try
> sending them back in the request.
