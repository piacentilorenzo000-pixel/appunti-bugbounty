# Lab 12 — Multi-step process with no access control on one step

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Practitioner](../../assets/badges/Difficulty-Practitioner.svg)

[Italiano](../../access-control/12-multi-step-process-no-access-control-on-one-step.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Practitioner |
| **Time spent** | **13 min** |
| **Session note** | Mapped downgrade flow too; revisit intermediate states |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | Missing Access Control in Multi-Step Process (CWE-284, CWE-862) |

## Summary

Changing a role took several steps, with a final confirmation
(`confirmed=true`). Sending the confirmation directly as `wiener` gave
`401`, but one of the steps didn't check permissions: I found it by doing
the downgrade, and promoted `wiener` to `administrator`.

## Mechanism & Attack

- **Observation:** I logged in with the test admin account (`administrator:admin`) and
  watched how roles are assigned in the admin panel. At first I tried
  sending the final confirmation directly (`POST /admin-roles` with
  `action`, `confirmed=true` and `username`) with `wiener`'s session, but
  the server answered `401 Unauthorized` because that step was protected.
- **Setup:** looking better at the options I had after changing the privileges, I
  noticed I could **downgrade** my own account: so I did it, intercepted it
  and sent the request to **Burp Repeater**. From there I changed the
  parameters with `wiener`'s session and did the upgrade.

~~~text
# Multi-step endpoint observed as admin
POST /admin-roles  (action, confirmed=true, username)

# Direct replay as wiener -> 401 Unauthorized
# Replay on unprotected step (from downgrade flow) -> upgrade succeeded
~~~

- **Note:** even though I found the flaw and understood how to use it, I want to look
  in more detail at how the back-end handled the intermediate session states
  between the steps.

## Root Cause & Fix

- **Cause:** permissions were checked on some steps, but one of the role change steps
  was left uncovered.
- **Fix:** check permissions and session state at every step, not only the first or
  the last one.

## B2B SaaS Takeaway

> [!IMPORTANT]
> In flows with several steps (approvals, invites, billing, role changes) I
> try each request on its own, including the final one with `confirm=true`.
> Sometimes the server assumes the earlier steps were already done. If one
> way is blocked I look at the opposite action, like the downgrade.
