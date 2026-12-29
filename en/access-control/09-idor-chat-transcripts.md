# Lab 09 — Insecure direct object references (IDOR) in chat transcripts

![Status: Solved](../../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../../assets/badges/Difficulty-Apprentice.svg)

[Italiano](../../access-control/09-idor-chat-transcripts.md) · **English** · [Module index](README.md) · [Main index](../../README.en.md) · [Cheatsheet](../cheatsheets/)

| Field | Detail |
| :--- | :--- |
| **Status** | Solved |
| **Difficulty** | Apprentice |
| **Time spent** | N/A (fast; spotted `2.txt` right away) |
| **Session note** | First chat saved as `2.txt` -> checked `1.txt` immediately |
| **Tool** | Burp Suite (Proxy, Repeater) |
| **Class** | Insecure Direct Object Reference / IDOR (CWE-639, CWE-284) |

## Summary

The Live Chat saved conversations in numbered files,
`/download-transcript/<id>.txt`, that anyone could download. I changed
`2.txt` to `1.txt`, found `carlos`'s password in plain text and logged into
his account.

## Mechanism & Attack

- **Observation:** finding the way in was really easy: it was the first time I had written in
  the chat, but the log file I downloaded already started from `2.txt`. So
  there had to be at least one earlier file (`1.txt`), created before my
  session and saved in the same public folder.
- **Setup:** I sent the request to **Burp Repeater** and changed the URL path by hand,
  replacing `2.txt` with `1.txt`.

~~~text
# Baseline (*View transcript* on first chat)
GET /download-transcript/2.txt HTTP/2
Host: <lab-id>.web-security-academy.net

# IDOR probe in Repeater
GET /download-transcript/1.txt HTTP/2  -> 200 OK (carlos password)
~~~

- **Note:** the server gave me the file without looking at the session cookie or at
  whose chat it was.

## Root Cause & Fix

- **Cause:** files with private data on numbered URLs
  (`/download-transcript/<id>.txt`), with no check on who asks for them.
- **Fix:** check on the server that the transcript belongs to whoever asks for it,
  use random names (e.g. UUIDv4) and don't keep these files in a public web
  folder.

## B2B SaaS Takeaway

> [!IMPORTANT]
> CSV exports, PDF receipts, ticket attachments and chat logs often work the
> same way. I try `id - 1`, or I use one test account to download the other
> one's file.
