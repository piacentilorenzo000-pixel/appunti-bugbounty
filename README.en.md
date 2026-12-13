🇮🇹 [Versione italiana](README.md)

# Bug Bounty & Web Security Notes

Personal collection of operational notes, testing methodologies, and write-ups from the PortSwigger Web Security Academy labs.

## Table of Contents

### Access Control

* [01 - Unprotected admin functionality](en/access-control/01-unprotected-admin.md)
* [02 - Unprotected admin functionality with unpredictable URL](en/access-control/02-unpredictable-admin-url.md)
* [03 - User role controlled by request parameter](en/access-control/03-user-role-request-parameter.md)
* [04 - User role can be modified in user profile](en/access-control/04-user-role-can-be-modified-in-user-profile.md)
* [05 - User ID controlled by request parameter](en/access-control/05-user-id-controlled-by-request-parameter.md)
* [06 - User ID controlled by request parameter, with unpredictable user IDs](en/access-control/06-user-id-controlled-by-request-parameter-unpredictable-ids.md)
* [07 - User ID controlled by request parameter with data leakage in redirect](en/access-control/07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md)
* [08 - User ID controlled by request parameter with password disclosure](en/access-control/08-user-id-controlled-by-request-parameter-in-post.md)
* [09 - Insecure direct object references in chat transcripts](en/access-control/09-idor-chat-transcripts.md)

## Final Assessment – Apprentice Module (Access Control)

I completed all 9 Apprentice-level labs. Overall, the path went smoothly, with the only two real slowdowns occurring in **Lab 05** and **Lab 08**: in both cases, the attack logic was right from the start, but I got stuck due to minor spelling oversights in parameters and input values (for example, typing `admin` instead of `administrator`).

From this first phase, I take away two concrete lessons:

* **Technical precision and formal syntax:** always verify the exact syntax expected by the application (usernames, parameters, paths) before formulating complex hypotheses or changing strategy in Burp Repeater.
* **Lateral thinking:** do not stop at the visible interface, but observe indirect details in server responses — such as sequential numbers in file URLs (`2.txt` suggesting the existence of `1.txt`), redirects, or pre-filled fields in the source code.
