# 🟡 04 - Username enumeration via subtly different responses

> 🇮🇹 **[Versione Italiana](../../authentication-session/04-username-enumeration-subtly-different-responses.md)** · 📖 **[Cheatsheet](../cheatsheets/authentication-session.md)** · 🏠 **[Index](../../README.en.md)**

* **Endpoint:** `POST /login` -> **Flaw:** Nearly identical error message between non-existent (`Invalid username or password.`) and valid username (`Invalid username or password`, missing trailing period), detectable via Grep - Extract/Match or `Length` -> **Payload:** Sniper on `username`, then Sniper on `password` (`username=<VALID_USER>&password=<FUZZ_LIST>`) -> `302 Found`

> **Note:** I had already figured out and set up the right approach from the start — it felt odd that nothing stood out. Checking the first 5 steps as a hint revealed a classic typo in the grep filter (I had left out the trailing period). Once I spotted it, a quick Sniper on the found username's password closed the lab.
