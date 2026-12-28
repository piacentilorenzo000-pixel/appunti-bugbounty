[Italiano](../../api-testing/README.md) · **English** · [Main index](../../README.en.md)

# API Testing

Write-ups of PortSwigger Web Security Academy labs: 1 Apprentice, 3 Practitioner and 1 Expert, completed.

| # | Lab · Level |
| :-: | :--- |
| 01 | [Exploiting an API endpoint using documentation](01-exploiting-api-endpoint-using-documentation.md)<br><img src="../../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 02 | [Exploiting server-side parameter pollution in a query string](02-exploiting-server-side-parameter-pollution-in-query-string.md)<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |
| 03 | [Finding and exploiting an unused API endpoint](03-finding-and-exploiting-unused-api-endpoint.md)<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |
| 04 | [Exploiting a mass assignment vulnerability](04-exploiting-a-mass-assignment-vulnerability.md)<br><img src="../../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |
| 05 | [Exploiting server-side parameter pollution in a REST URL](05-exploiting-server-side-parameter-pollution-in-a-rest-url.md)<br><img src="../../assets/badges/Expert.svg" alt="Expert" align="absmiddle"> |

<details>
<summary>Final retrospective: Practitioner</summary>

Completed all 3 Practitioner labs (query-string SSPP, HTTP method switching on unused endpoints, and checkout Mass Assignment), sharpening API response inspection and clean JSON payload construction in Burp Repeater.

</details>

<details>
<summary>Final retrospective: Expert</summary>

I also completed the Expert lab on Server-Side Parameter Pollution in RESTful paths, though with extreme difficulty: combining path traversal (`../../`) to step out of `v2` and pivot into the legacy `v1` exposed via `openapi.json` took significant effort. Because of how demanding this lab was, I will revisit internal path normalization and routing across API versions with a fresh mind to solidify the mechanics.

</details>
