# Lab 09 — Insecure direct object references (IDOR) in chat transcripts

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-1f6feb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-2ea44f?style=flat-square)

[Italiano](../../access-control/09-idor-chat-transcripts.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (fast; spotted `2.txt` right away) |
| **Session note** | First chat saved as `2.txt` -> checked `1.txt` immediately |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | Insecure Direct Object Reference / IDOR (CWE-639, CWE-284) |

## 📌 Summary

The Live Chat served transcript files through predictable sequential
URLs (`/download-transcript/<id>.txt`) with no ownership check. Swapping
`2.txt` for `1.txt` exposed `carlos`'s plaintext password and led to
account takeover.

## 🔍 Mechanism & Attack

- **Observation:** during the very first chat session, *View transcript*
  fetched `2.txt`, hinting that `1.txt` already existed in the same
  public folder.
- **Setup:** sent the download request to Burp Repeater and manually
  replaced `2.txt` with `1.txt` without changing session state.

~~~text
# Baseline (*View transcript* on first chat)
GET /download-transcript/2.txt HTTP/2
Host: <lab-id>.web-security-academy.net

# IDOR probe in Repeater
GET /download-transcript/1.txt HTTP/2  -> 200 OK (carlos password)
~~~

- **Note:** the server returned the file without validating the session
  cookie or ownership of the chat transcript.

## 🔧 Root Cause & Fix

- **Cause:** sensitive files exposed via static sequential URLs
  (`/download-transcript/<id>.txt`) with no server-side authorization.
- **Fix:** enforce server-side ownership checks before serving files,
  use high-entropy random identifiers (e.g., UUIDv4), and store private
  transcripts outside public static web directories.

## 🏢 B2B SaaS Takeaway

> [!IMPORTANT]
> CSV exports, PDF invoices, ticket attachments, and support chat logs in
> B2B SaaS apps often sit behind sequential paths or static storage—always
> test `id - 1` or cross-account download URLs.
