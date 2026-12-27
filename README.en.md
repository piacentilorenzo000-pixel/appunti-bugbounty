[Italiano](README.md) · **English**

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-phone.en.svg">
  <img src="assets/banner.en.svg" width="100%" alt="Bug Bounty &amp; Web Security Notes">
</picture>
</p>

I study web security and practise on the PortSwigger labs. For every lab I finish I write down what I noticed, the request I changed, the cause and how to fix it.

![Platform: PortSwigger Academy](assets/badges/Platform-PortSwigger_Academy.svg) ![Labs completed: 37](assets/badges/Labs_Completed-37.svg) ![Docs: IT | EN](assets/badges/Docs-IT_EN.svg) ![License: MIT](assets/badges/License-MIT.svg) ![Focus: AI Hacking](assets/badges/Focus-AI_Hacking.svg)

> Personal collection of testing methodologies, technical notes, and structured write-ups for **PortSwigger Web Security Academy** labs.

## ⏱️ If you have 2 minutes

Three write-ups to start from:

<a href="en/business-logic/05-low-level-logic-flaw.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-overflow-phone.en.svg"><img src="assets/picks/pick-overflow.en.svg" width="100%" alt="Business Logic 05: 4,294,970,667 cents → $33.71"></picture></a>

<a href="en/api-testing/05-exploiting-server-side-parameter-pollution-in-a-rest-url.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-sspp-phone.en.svg"><img src="assets/picks/pick-sspp.en.svg" width="100%" alt="API Testing 05, Expert: v2 → v1, passwordResetToken"></picture></a>

<a href="en/authentication-session/07-username-enumeration-account-lock.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-lockout-phone.en.svg"><img src="assets/picks/pick-lockout.en.svg" width="100%" alt="Authentication 07: 3441 B → 3310 B"></picture></a>

And two results from my other repo, where I measure local and cloud AI models:

<a href="https://github.com/piacentilorenzo000-pixel/ai-optimization-lab/blob/main/docs/en/openrouter-costs.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-cost-phone.en.svg"><img src="assets/picks/pick-cost.en.svg" width="100%" alt="ai-optimization-lab: $0.01148 → $0.00284 per call"></picture></a>

<a href="https://github.com/piacentilorenzo000-pixel/ai-optimization-lab/blob/main/docs/en/local-stack.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-vram-phone.en.svg"><img src="assets/picks/pick-vram.en.svg" width="100%" alt="ai-optimization-lab: 12k ~36.4 tok/s → 8k ~45 tok/s"></picture></a>

**Related project:** [ai-optimization-lab](https://github.com/piacentilorenzo000-pixel/ai-optimization-lab), local and cloud LLMs for recon, business logic and triage.

## 📊 Progress

**37 labs** completed. Each square is a lab: light for Apprentice, solid for Practitioner, yellow for Expert, dashed for still to do. Click a module for its full index.

<a href="en/access-control/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/access-control-phone.en.svg"><img src="assets/progress/access-control.en.svg" width="100%" alt="Access Control: 13 of 13 labs, completed"></picture></a>

<a href="en/api-testing/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/api-testing-phone.en.svg"><img src="assets/progress/api-testing.en.svg" width="100%" alt="API Testing: 5 of 5 labs, completed"></picture></a>

<a href="en/authentication-session/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/authentication-session-phone.en.svg"><img src="assets/progress/authentication-session.en.svg" width="100%" alt="Authentication & Session: 8 of 12 labs, paused"></picture></a>

<a href="en/business-logic/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/business-logic-phone.en.svg"><img src="assets/progress/business-logic.en.svg" width="100%" alt="Business Logic: 11 of 12 labs, Expert to do"></picture></a>

## 🗺️ Map

Which labs each technique comes from, and which cheatsheet covers it. Numbers are the lab numbers in each module.

```mermaid
flowchart LR
  AC_t1["Access Control<br/>01 · 02"] --> t1(["Exposed panels and routes"])
  AC_t2["Access Control<br/>10 · 11 · 13"] --> t2(["HTTP verb or header<br/>the server trusts"])
  API_t2["API Testing<br/>01 · 03"] --> t2(["HTTP verb or header<br/>the server trusts"])
  AC_t3["Access Control<br/>04"] --> t3(["Mass assignment"])
  API_t3["API Testing<br/>04"] --> t3(["Mass assignment"])
  AC_t4["Access Control<br/>05–09"] --> t4(["IDOR: changing the ID"])
  AC_t5["Access Control<br/>03"] --> t5(["Role or identity<br/>set by the client"])
  AU_t5["Authentication<br/>03 · 08"] --> t5(["Role or identity<br/>set by the client"])
  BL_t5["Business Logic<br/>07"] --> t5(["Role or identity<br/>set by the client"])
  AC_t6["Access Control<br/>12"] --> t6(["Skipped steps in a flow"])
  AU_t6["Authentication<br/>02"] --> t6(["Skipped steps in a flow"])
  BL_t6["Business Logic<br/>08 · 09"] --> t6(["Skipped steps in a flow"])
  AU_t7["Authentication<br/>01 · 04–07"] --> t7(["Enumeration<br/>and brute-force"])
  API_t8["API Testing<br/>02 · 05"] --> t8(["Parameters injected<br/>into an internal API"])
  BL_t9["Business Logic<br/>01 · 02 · 04 · 05 · 10"] --> t9(["Prices, quantities, coupons"])
  BL_t10["Business Logic<br/>03 · 06 · 11"] --> t10(["Same data,<br/>different checks"])
  h[["HTTP methods"]]
  g[["Technical glossary"]]
  a[["Authentication<br/>& Session"]]
  s[["Server-Side<br/>Parameter Pollution"]]
  n["no cheatsheet<br/>yet"]
  t1 --> g
  t2 --> h
  t2 --> g
  t3 --> g
  t4 --> g
  t5 --> g
  t5 --> a
  t6 --> a
  t7 --> a
  t8 --> s
  t8 --> g
  t9 -.-> n
  t10 -.-> n
  classDef AC fill:#2a3fd6,stroke:#2a3fd6,color:#ffffff
  class AC_t1,AC_t2,AC_t3,AC_t4,AC_t5,AC_t6 AC
  classDef API fill:#7429b5,stroke:#7429b5,color:#ffffff
  class API_t2,API_t3,API_t8 API
  classDef AU fill:#b8400e,stroke:#b8400e,color:#ffffff
  class AU_t5,AU_t6,AU_t7 AU
  classDef BL fill:#a51d5d,stroke:#a51d5d,color:#ffffff
  class BL_t5,BL_t6,BL_t9,BL_t10 BL
  classDef tec fill:#e8ebff,stroke:#8790b5,color:#14161c
  class t1,t2,t3,t4,t5,t6,t7,t8,t9,t10 tec
  classDef sh fill:#e6f24a,stroke:#a9b51c,color:#14161c
  class h,g,a,s sh
  classDef no fill:transparent,stroke:#8790b5,stroke-dasharray:5 4
  class n no
  linkStyle default stroke:#8790b5
```

## 📚 Cheatsheets

| Sheet | What's inside |
| :--- | :--- |
| [HTTP Methods (Verbs) & Functions](en/cheatsheets/http-methods.md) | Complete breakdown of properties (*Safe*, *Idempotency*), Burp Repeater tips, and override headers. |
| [Technical Glossary: Web Security & HTTP Protocol](en/cheatsheets/technical-glossary.md) | Practical definitions of *Endpoint*, *Framework*, *Stateless*, *Parameter-agnostic*, AuthN/AuthZ, and fragile access controls. |
| [Server-Side Parameter Pollution (SSPP) & API Mapping](en/cheatsheets/server-side-parameter-pollution.md) | URL-encoded syntax table (`%26`, `%23`), internal flow diagram, and verbose error playbook in Burp Repeater. |
| [Authentication & Session: Enumeration, 2FA, Cookies & Reset](en/cheatsheets/authentication-session.md) | Burp Intruder modes (*Sniper*, *Pitchfork*, *Grep - Match*) and high-ROI vectors for login, sessions, and password reset. |

---

> Everything here comes from training labs. Use these techniques only where you are authorized.
