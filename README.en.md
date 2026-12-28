[Italiano](README.md) · **English**

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-phone.en.svg">
  <img src="assets/banner.en.svg" width="100%" alt="Bug Bounty &amp; Web Security Notes">
</picture>
</p>

I study web security and practise on the PortSwigger labs. For every lab I finish I write down what I noticed, the request I changed, the cause and how to fix it.

![Platform: PortSwigger Academy](assets/badges/Platform-PortSwigger_Academy.svg) ![Labs completed: 37](assets/badges/Labs_Completed-37.svg) ![Docs: IT | EN](assets/badges/Docs-IT_EN.svg) ![License: MIT](assets/badges/License-MIT.svg) ![Focus: Web & API](assets/badges/Focus-Web_API.svg)

> Personal collection of testing methodologies, technical notes, and structured write-ups for **PortSwigger Web Security Academy** labs.

## If you have 2 minutes

Three write-ups to start from:

<a href="en/business-logic/05-low-level-logic-flaw.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-overflow-phone.en.svg"><img src="assets/picks/pick-overflow.en.svg" width="100%" alt="Business Logic 05: 4,294,970,667 cents → $33.71"></picture></a>

<a href="en/api-testing/05-exploiting-server-side-parameter-pollution-in-a-rest-url.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-sspp-phone.en.svg"><img src="assets/picks/pick-sspp.en.svg" width="100%" alt="API Testing 05, Expert: v2 → v1, passwordResetToken"></picture></a>

<a href="en/authentication-session/07-username-enumeration-account-lock.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-lockout-phone.en.svg"><img src="assets/picks/pick-lockout.en.svg" width="100%" alt="Authentication 07: 3441 B → 3310 B"></picture></a>

And two results from my other repo, where I measure local and cloud AI models:

<a href="https://github.com/piacentilorenzo000-pixel/ai-optimization-lab/blob/main/docs/en/openrouter-costs.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-cost-phone.en.svg"><img src="assets/picks/pick-cost.en.svg" width="100%" alt="ai-optimization-lab: $0.01148 → $0.00284 per call"></picture></a>

<a href="https://github.com/piacentilorenzo000-pixel/ai-optimization-lab/blob/main/docs/en/local-stack.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-vram-phone.en.svg"><img src="assets/picks/pick-vram.en.svg" width="100%" alt="ai-optimization-lab: 12k ~36.4 tok/s → 8k ~45 tok/s"></picture></a>

**Related project:** [ai-optimization-lab](https://github.com/piacentilorenzo000-pixel/ai-optimization-lab), local and cloud LLMs for recon, business logic and triage.

## How I work

- **Only where I'm allowed to.** This repo has PortSwigger labs only, no real targets. Cookies, tokens and lab addresses are replaced with placeholders.
- **I also write down what I couldn't do on my own.** I finished [Business Logic 11](en/business-logic/11-authentication-bypass-via-encryption-oracle.md) by following a video, and it says so.
- **A full report:** [the cart overflow written the way I'd send it to a company](en/report/sample-business-logic-05.md), with impact, limits and fix.
- **Before submitting:** a [checklist](https://github.com/piacentilorenzo000-pixel/ai-optimization-lab/blob/main/core/pre-submit-checklist.md) (in Italian) on scope, test accounts and data to strip out.

## Progress

**37 labs** completed. Each square is a lab: light for Apprentice, solid for Practitioner, yellow for Expert, dashed for still to do. Click a module for its full index.

<a href="en/access-control/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/access-control-phone.en.svg"><img src="assets/progress/access-control.en.svg" width="100%" alt="Access Control: 13 of 13 labs, completed"></picture></a>

<a href="en/api-testing/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/api-testing-phone.en.svg"><img src="assets/progress/api-testing.en.svg" width="100%" alt="API Testing: 5 of 5 labs, completed"></picture></a>

<a href="en/authentication-session/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/authentication-session-phone.en.svg"><img src="assets/progress/authentication-session.en.svg" width="100%" alt="Authentication & Session: 8 of 12 labs, paused"></picture></a>

<a href="en/business-logic/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/business-logic-phone.en.svg"><img src="assets/progress/business-logic.en.svg" width="100%" alt="Business Logic: 11 of 12 labs, Expert to do"></picture></a>

## Map

Which labs each technique comes from, and which cheatsheet covers it. The numbers on the arrows are the lab numbers in each module.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 130, "rankSpacing": 34, "nodeSpacing": 14, "padding": 8}, "themeVariables": {"fontSize": "22px"}}}%%
flowchart LR
  AC["Access Control"]
  API["API Testing"]
  AU["Authentication"]
  BL["Business Logic"]
  t4(["IDOR: changing the ID"])
  t1(["Exposed panels and routes"])
  t3(["Mass assignment"])
  t2(["Trusted HTTP verb or header"])
  t8(["Parameters into an internal API"])
  t5(["Role or identity from the client"])
  t6(["Skipped steps in a flow"])
  t7(["Enumeration and brute-force"])
  t9(["Prices, quantities, coupons"])
  t10(["Same data, different checks"])
  g["Technical glossary"]
  h["HTTP methods"]
  s["Parameter Pollution"]
  a["Authentication & Session"]
  n["no cheatsheet yet"]
  AC -->|"05–09"| t4
  AC -->|"01 · 02"| t1
  AC -->|"04"| t3
  API -->|"04"| t3
  AC -->|"10 · 11 · 13"| t2
  API -->|"01 · 03"| t2
  API -->|"02 · 05"| t8
  AC -->|"03"| t5
  AU -->|"03 · 08"| t5
  BL -->|"07"| t5
  AC -->|"12"| t6
  AU -->|"02"| t6
  BL -->|"08 · 09"| t6
  AU -->|"01 · 04–07"| t7
  BL -->|"01 · 02 · 04 · 05 · 10"| t9
  BL -->|"03 · 06 · 11"| t10
  t4 --> g
  t1 --> g
  t3 --> g
  t2 --> h
  t2 --> g
  t8 --> s
  t8 --> g
  t5 --> g
  t5 --> a
  t6 --> a
  t7 --> a
  t9 -.-> n
  t10 -.-> n
  linkStyle default stroke:#8790b5
  linkStyle 0,1,2,4,7,10 stroke:#2a3fd6,stroke-width:2px
  linkStyle 3,5,6 stroke:#7429b5,stroke-width:2px
  linkStyle 8,11,13 stroke:#b8400e,stroke-width:2px
  linkStyle 9,12,14,15 stroke:#a51d5d,stroke-width:2px
  style AC fill:#2a3fd6,stroke:#2a3fd6,color:#ffffff
  style API fill:#7429b5,stroke:#7429b5,color:#ffffff
  style AU fill:#b8400e,stroke:#b8400e,color:#ffffff
  style BL fill:#a51d5d,stroke:#a51d5d,color:#ffffff
  classDef tec fill:#e8ebff,stroke:#8790b5,color:#14161c
  class t4,t1,t3,t2,t8,t5,t6,t7,t9,t10 tec
  classDef sh fill:#e6f24a,stroke:#a9b51c,color:#14161c
  class g,h,s,a sh
  classDef no fill:transparent,stroke:#8790b5,stroke-dasharray:5 4
  class n no
```

## Cheatsheets

| Sheet | What's inside |
| :--- | :--- |
| [HTTP Methods (Verbs) & Functions](en/cheatsheets/http-methods.md) | Complete breakdown of properties (*Safe*, *Idempotency*), Burp Repeater tips, and override headers. |
| [Technical Glossary: Web Security & HTTP Protocol](en/cheatsheets/technical-glossary.md) | Practical definitions of *Endpoint*, *Framework*, *Stateless*, *Parameter-agnostic*, AuthN/AuthZ, and fragile access controls. |
| [Server-Side Parameter Pollution (SSPP) & API Mapping](en/cheatsheets/server-side-parameter-pollution.md) | URL-encoded syntax table (`%26`, `%23`), internal flow diagram, and verbose error playbook in Burp Repeater. |
| [Authentication & Session: Enumeration, 2FA, Cookies & Reset](en/cheatsheets/authentication-session.md) | Burp Intruder modes (*Sniper*, *Pitchfork*, *Grep - Match*) and key vectors for login, sessions, and password reset. |

---

> Everything here comes from training labs. Use these techniques only where you are authorized.
