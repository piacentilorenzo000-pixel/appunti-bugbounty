# 04 - User role can be modified in user profile

* **Category:** Access Control
* **Objective:** Modify the user role via the profile and access `/admin` to delete the user `carlos`.

## Steps Taken

1. Logged in with `wiener:peter` and intercepted the profile update request in Burp.
2. Sent the request to Repeater and inspected the JSON profile payload/response (including `roleid`).
3. Tried adding/modifying `roleid:2` to escalate privileges.
4. Reloaded the page in the browser, opened the admin panel, and deleted `carlos`.

## Technical Analysis & Key Takeaway

* **Vulnerability:** Privilege escalation via a modifiable role parameter in the profile update request.
* **Takeaway:** The backend must never trust sensitive fields such as the role sent in the request body.

## Mistakes Made & Lessons Learned

* **Active `js` filter in Burp:** I had the filter `js,gif,jpg,png,ico,css,woff,woff2,ttf,svg` active in HTTP history, which hid JavaScript files useful for understanding what was happening. Removing `js` (while keeping images and other static assets filtered) gave me a clearer picture.
* **Missing comma in JSON:** I wasted a lot of time (after having the right idea almost immediately) because I forgot the comma between key-value pairs in the JSON. Always check the exact payload syntax before assuming the idea is wrong.
