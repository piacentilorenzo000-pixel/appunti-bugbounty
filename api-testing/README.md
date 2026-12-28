**Italiano** · [English](../en/api-testing/README.md) · [Indice generale](../README.md)

# API Testing

Write-up dei laboratori PortSwigger Web Security Academy: 1 Apprentice, 3 Practitioner e 1 Expert, completati.

| # | Lab · Livello |
| :-: | :--- |
| 01 | [Sfruttamento di un endpoint API tramite la documentazione](01-exploiting-api-endpoint-using-documentation.md)<br><img src="../assets/badges/Apprentice.svg" alt="Apprentice" align="absmiddle"> |
| 02 | [Server-Side Parameter Pollution nella query string](02-exploiting-server-side-parameter-pollution-in-query-string.md)<br><img src="../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |
| 03 | [Individuazione e sfruttamento di un endpoint API inutilizzato](03-finding-and-exploiting-unused-api-endpoint.md)<br><img src="../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |
| 04 | [Sfruttamento di una vulnerabilità di mass assignment](04-exploiting-a-mass-assignment-vulnerability.md)<br><img src="../assets/badges/Practitioner.svg" alt="Practitioner" align="absmiddle"> |
| 05 | [Sfruttamento della server-side parameter pollution in un URL REST](05-exploiting-server-side-parameter-pollution-in-a-rest-url.md)<br><img src="../assets/badges/Expert.svg" alt="Expert" align="absmiddle"> |

<details>
<summary>Bilancio finale: Practitioner</summary>

Ho completato tutti e 3 i laboratori Practitioner (SSPP nella query string, method switching su endpoint inutilizzati e Mass Assignment nel checkout), consolidando la lettura delle risposte API e la precisione nella costruzione dei payload JSON in Burp Repeater.

</details>

<details>
<summary>Bilancio finale: Expert</summary>

Ho chiuso anche il laboratorio Expert sulla Server-Side Parameter Pollution nei path RESTful, ma con estrema difficoltà: arrivare a combinare il path traversal (`../../`) per uscire da `v2` e rientrare nella vecchia `v1` scoperta tramite `openapi.json` ha richiesto parecchia fatica. Proprio per questo, nei prossimi giorni tornerò ad approfondire meglio a mente fresca la normalizzazione dei path e il routing interno tra versioni API.

</details>
