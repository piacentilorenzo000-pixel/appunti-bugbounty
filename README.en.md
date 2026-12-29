[Italiano](README.md) · **English**

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-phone.en.svg">
  <img src="assets/banner.en.svg" width="100%" alt="Bug Bounty &amp; Web Security Notes">
</picture>
</p>

I study web security and practise on the PortSwigger labs. For every lab I finish I write down what I noticed, the request I changed, the cause and how to fix it.

<p><img src="assets/avatar.png" width="96" alt="Avatar: Daredevil"></p>

_Solved labs and notes are mine. Claude Code helped me with structure, graphics, text review and some corrections._

![Platform: PortSwigger Academy](assets/badges/Platform-PortSwigger_Academy.svg) ![Labs completed: 37](assets/badges/Labs_Completed-37.svg) ![Docs: IT | EN](assets/badges/Docs-IT_EN.svg) ![License: MIT](assets/badges/License-MIT.svg) ![Focus: Web & API](assets/badges/Focus-Web_API.svg)

> My notes, the methods I use when testing and the write-ups for the **PortSwigger Web Security Academy** labs.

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

<a href="en/race-conditions/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/race-conditions-phone.en.svg"><img src="assets/progress/race-conditions.en.svg" width="100%" alt="Race Conditions: 0 of 6 labs, in progress"></picture></a>

## Map

Which labs each technique comes from, and which cheatsheet covers it. Next to each module are its lab numbers.

<p align="center"><img src="assets/maps/study-map.en.svg" width="400" alt="Map: each technique with its source labs and cheatsheet"></p>

## Cheatsheets

| Sheet | What's inside |
| :--- | :--- |
| [HTTP Methods (Verbs) & Functions](en/cheatsheets/http-methods.md) | What each method does (*Safe*, *Idempotency*), Burp Repeater tips and override headers. |
| [Technical Glossary: Web Security & HTTP Protocol](en/cheatsheets/technical-glossary.md) | Practical definitions of *Endpoint*, *Framework*, *Stateless*, *Parameter-agnostic*, AuthN/AuthZ, and fragile access controls. |
| [Server-Side Parameter Pollution (SSPP) & API Mapping](en/cheatsheets/server-side-parameter-pollution.md) | URL-encoded syntax table (`%26`, `%23`), how the internal request travels and how to read the errors in Burp Repeater. |
| [Authentication & Session: Enumeration, 2FA, Cookies & Reset](en/cheatsheets/authentication-session.md) | Burp Intruder modes (*Sniper*, *Pitchfork*, *Grep - Match*) and the techniques that work best on login, sessions and password reset. |

---

> Everything here comes from training labs. Use these techniques only where you are authorized.
