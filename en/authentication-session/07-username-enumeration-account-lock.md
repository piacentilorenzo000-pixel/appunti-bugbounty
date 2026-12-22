# 🟡 07 - Username enumeration via account lock

> 🇮🇹 **[Versione Italiana](../../authentication-session/07-username-enumeration-account-lock.md)** · 📖 **[Cheatsheet](../cheatsheets/authentication-session.md)** · 🏠 **[Index](../../README.en.md)**


**The bug**
After a few failed attempts, the account locked only if the username actually existed. Even while locked, the right password returned a different `200 OK` response than regular errors and lockout messages.

**How I solved it**
Sequential Turbo Intruder run (`concurrentConnections=1`, `pipeline=False`, `table.add(req)`): first 5 consecutive attempts per username until the anomaly showed up, then `%s` on the password field. Despite all `200` statuses, three clear groups stood out: errors (`3389` B / `1862` words), lockout (`3441` B / `1875` words), and `666666` (`3310` B / `1825` words). The logic clicked in 10–15 min; the rest was fatigue from today's setup (plus an initial `504` and half the wordlist accidentally trimmed).

**Takeaways**
Never stop at `Status 200` or `TTFB`: always check `Words`, `Length`, `Retries: 0`, and confirm the full wordlist ran. Proper fix: keep responses and lockout behavior identical for real and fake users, and don't keep differentiating passwords while locked.
