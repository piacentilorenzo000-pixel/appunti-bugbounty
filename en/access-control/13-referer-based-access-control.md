# Lab 13 – Referer-based access control

## Objective
Exploit a broken access control flaw tied to the HTTP `Referer` header to elevate my own account (`wiener`) to the administrator role.

## Analysis & Walkthrough
1. I followed the same approach from Lab 12: I upgraded the account from the admin side first and then downgraded `wiener` (from the admin-capable flow) to capture the reverse request.
2. I sent the downgrade request to **Burp Repeater**, where I noticed it used a `GET` request.
3. Changing `downgrade` to `upgrade` in Repeater with the standard user session successfully elevated `wiener` to administrator.

## Key Takeaways
* **Symmetry between upgrade and downgrade:** inspecting reverse actions and their transport details (including HTTP methods like `GET`) makes it easy to spot missing or uneven authorization checks.
* **Weakness of client-controlled assumptions:** relying on navigation order or client-supplied context instead of strict server-side permission checks leaves endpoints open to direct manipulation.
* **Bonus time note:** this lab was very straightforward to solve with this approach, so I will use the extra time I saved to dig deeper into how the underlying mechanics work.
