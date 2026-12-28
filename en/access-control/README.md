[Italiano](../../access-control/README.md) · **English** · [Main index](../../README.en.md)

# Access Control

Write-ups of PortSwigger Web Security Academy labs: 9 Apprentice and 4 Practitioner, completed.

| # | Lab · Level |
| :-: | :--- |
| 01 | [Unprotected admin functionality](01-unprotected-admin.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 02 | [Unprotected admin functionality with unpredictable URL](02-unpredictable-admin-url.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 03 | [User role controlled by request parameter](03-user-role-request-parameter.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 04 | [User role can be modified in user profile](04-user-role-can-be-modified-in-user-profile.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 05 | [User ID controlled by request parameter](05-user-id-controlled-by-request-parameter.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 06 | [User ID controlled by request parameter, with unpredictable user IDs](06-user-id-controlled-by-request-parameter-unpredictable-ids.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 07 | [User ID controlled by request parameter with data leakage in redirect](07-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 08 | [User ID controlled by request parameter with password disclosure](08-user-id-controlled-by-request-parameter-in-post.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 09 | [Insecure direct object references in chat transcripts](09-idor-chat-transcripts.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 10 | [URL-based access control can be circumvented](10-url-based-access-control-can-be-circumvented.md)<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |
| 11 | [Method-based access control can be circumvented](11-method-based-access-control.md)<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |
| 12 | [Multi-step process with no access control on one step](12-multi-step-process-no-access-control-on-one-step.md)<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |
| 13 | [Referer-based access control](13-referer-based-access-control.md)<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |

<details>
<summary>Final retrospective: Apprentice</summary>

I completed all 9 Apprentice-level labs. Overall, the progression went smoothly, with the only two real slowdowns in **Lab 05** and **Lab 08**: in both cases, my attack logic was right from the start, but I got stuck due to simple spelling mistakes in parameter names and values (such as typing `admin` instead of `administrator`).

From this first phase, I take away two concrete lessons:
* **Technical precision and formal syntax:** always verify the exact syntax expected by the application (usernames, parameters, paths) before building complex hypotheses or switching strategies in Burp Repeater.
* **Lateral thinking:** never stop at the visible UI; observe indirect clues in server responses — such as sequential numbers in file URLs (`2.txt` hinting at `1.txt`), redirects, or pre-filled fields in the source code.

</details>

<details>
<summary>Final retrospective: Practitioner</summary>

I also wrapped up the Practitioner labs to round out the Access Control module.
Through these labs, I learned to better understand and leverage Access Control technical terminology and developed the ability to automatically spot, solve, and abuse simpler, recurring patterns—giving me bonus time to dig deeper into how things work under the hood.

</details>
