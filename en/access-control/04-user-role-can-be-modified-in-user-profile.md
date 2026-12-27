# Lab 04 — User role can be modified in user profile

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../access-control/04-user-role-can-be-modified-in-user-profile.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (not recorded) |
| **Session note** | `js` filter active in Burp and missing comma in JSON |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | Privilege Escalation via Profile Update (CWE-284, CWE-915) |

## 📌 Summary

The JSON profile-update request accepted a role field (`roleid`) with
no server-side filtering. Setting `roleid:2` in Burp Repeater
escalated privileges, unlocked `/admin`, and allowed deleting `carlos`.

## 🔍 Mechanism & Attack

- **Observation:** after logging in as `wiener:peter`, the profile JSON
  response exposed the `roleid` field.
- **Setup:** sent the update request to Repeater, added/changed
  `roleid:2` in the JSON body, reloaded the browser, and opened `/admin`.

~~~text
# Login wiener:peter -> profile update in Burp Repeater
# JSON body modified with role field
"roleid": 2  -> admin privileges assigned
# Browser reload -> /admin unlocked -> delete carlos
~~~

- **Note:** remove `js` from HTTP history filter
  (`js,gif,jpg,png,ico,css,woff,woff2,ttf,svg`) and verify JSON syntax
  first (one missing comma stalled the attempt for a long time).

## 🔧 Root Cause & Fix

- **Cause:** mass assignment / missing allowlist on sensitive fields
  accepted inside the profile-update payload.
- **Fix:** enforce a strict server-side allowlist of user-editable
  fields; reject or ignore `roleid` and privilege attributes.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> B2B `PATCH /profile` and `PUT /users/me` endpoints often bind JSON
> directly to ORM models: replaying fields seen in responses (`roleid`,
> `isAdmin`, `orgRole`) frequently uncovers privilege escalation.
