# Lab 12 – Multi-step process with no access control on one step

## Objective
Exploit a broken access control flaw in a multi-step workflow to promote my own user (`wiener`) to the administrator role.

## Analysis & Walkthrough
1. I logged in with the test administrator account (`administrator:admin`) to observe how role assignment works in the admin panel: the operation is split across a multi-step flow ending in a confirmation request (`POST /admin-roles` with `action`, `confirmed=true`, and `username`).
2. At first, I tried sending the final confirmation request directly using `wiener`'s session, but the server returned `401 Unauthorized` because that step properly enforced authorization checks.
3. Looking closer at the options available after changing privileges, I noticed the ability to **downgrade** my own account. I triggered that action, intercepted the traffic, and sent the request to **Burp Repeater**.
4. Leveraging the multi-step flaw where access control was missing on one of the role-change steps, I adjusted the parameters in Repeater using my standard user session to upgrade `wiener` to `administrator`.

## Key Takeaways
* **Map every available action, including downgrades:** When a primary endpoint is blocked, testing related or reverse actions (such as downgrading privileges) reveals which requests a low-privileged user is allowed to initiate and where server-side checks fall short.
* **Flaws in multi-step workflows:** In multi-request HTTP processes, developers often secure the entry point or final confirmation step while omitting authorization checks on an intermediate step, assuming a user cannot reach it out of sequence.
* **Personal follow-up note:** Even though I understood the flaw and exploited it successfully, I plan to review the exact back-end session state handling between steps in greater detail.
