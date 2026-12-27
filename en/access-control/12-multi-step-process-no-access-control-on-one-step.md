# Lab 12 — Multi-step process with no access control on one step

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

[Italiano](../../access-control/12-multi-step-process-no-access-control-on-one-step.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **13 min** |
| **Session note** | Mapped downgrade flow too; revisit intermediate states |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | Missing Access Control in Multi-Step Process (CWE-284, CWE-862) |

## 📌 Summary

Role updates on `POST /admin-roles` used a multi-step flow with a final
confirmation (`confirmed=true`). Direct replay as `wiener` returned
`401`, yet tampering the unprotected role-change step spotted via the
downgrade flow promoted `wiener` to `administrator`.

## 🔍 Mechanism & Attack

- **Observation:** as `administrator:admin`, role changes ended with a
  confirmation `POST /admin-roles` (`action`, `confirmed=true`,
  `username`). Replaying it as `wiener` returned `401 Unauthorized`.
- **Setup:** performed a **downgrade** on my own account to map all
  flow requests, then replayed the role-change step in Repeater using
  `wiener`'s session to trigger an upgrade.

~~~text
# Multi-step endpoint observed as admin
POST /admin-roles  (action, confirmed=true, username)

# Direct replay as wiener -> 401 Unauthorized
# Replay on unprotected step (from downgrade flow) -> upgrade succeeded
~~~

- **Note:** when an endpoint is blocked, inspect inverse or secondary
  actions (like downgrade) to expose which steps lack AuthZ checks.

## 🔧 Root Cause & Fix

- **Cause:** authorization enforced on initial/confirmation steps while
  omitted on a specific role-change step in the multi-step workflow.
- **Fix:** validate caller permissions and session workflow state
  server-side on every individual step, not only the first or last.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> In multi-step B2B workflows (approvals, invites, billing, role edits),
> final `confirm=true` steps often assume earlier gates ran and skip
> AuthZ. Follow-up: review exact server-side intermediate state handling.
