# Lab 09: Insecure Direct Object References (IDOR) in Chat Transcripts

## General Information

* **Category:** Access Control
* **Level:** Apprentice
* **Objective:** Retrieve the password of user `carlos` by reading chat transcripts stored on the server and log in to their account.

## Analysis & Walkthrough

1. **Exploring the Live Chat feature:** Navigating to the *Live chat* section of the application and starting a conversation, I noticed the **View transcript** button, which downloads the message history as a text file.
2. **Intercepting traffic in Burp Suite:** Clicking *View transcript*, the browser sends an HTTP `GET` request to a static URL structured with an incremental numeric index:

   `GET /download-transcript/2.txt HTTP/2` (Host: `<lab-id>.web-security-academy.net`)

3. **Key Observation (Personal Note):** Identifying the attack vector was straightforward: even though it was my first time using the chat, the downloaded log file already started at number `2.txt`. This immediately suggested that at least one earlier file (`1.txt`) had been generated before my session and saved in the same public directory.
4. **Exploiting (IDOR) in Repeater:** I sent the request to **Burp Repeater** and manually modified the URL path, replacing `2.txt` with `1.txt`:

   `GET /download-transcript/1.txt HTTP/2`

   The server performs no authorization check on the requester's identity (nor does it verify the session cookie against the chat owner), immediately returning `200 OK` with the full contents of `1.txt`.
5. **Credential Recovery & Access:** Inside `1.txt`, a user (Carlos) had shared their password in plain text during a previous support conversation. Using the recovered credentials on the `/login` page, I logged in as `carlos`, completing the lab.

## Root Cause

The application exposes sensitive files via sequential, predictable static URLs (`/download-transcript/<id>.txt`) without verifying whether the authenticated user actually has permission to access that specific resource (**Insecure Direct Object Reference - IDOR**).

## Remediation

* **Server-side access control:** Always verify that the requesting user is the legitimate owner of the transcript before serving the file.
* **Unpredictable identifiers:** Avoid incremental filenames (`1.txt`, `2.txt`, etc.) and instead use high-entropy random identifiers (e.g., UUIDv4).
* **Protected storage:** Do not store files containing sensitive data or private conversations in static web directories directly accessible via URL.
