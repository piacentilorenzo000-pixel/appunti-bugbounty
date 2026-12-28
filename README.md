**Italiano** · [English](./README.en.md)

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-phone.svg">
  <img src="assets/banner.svg" width="100%" alt="Appunti Bug Bounty &amp; Web Security">
</picture>
</p>

Studio sicurezza web e mi esercito sui laboratori PortSwigger. Di ogni lab che chiudo scrivo cosa ho notato, la richiesta che ho cambiato, la causa e come si corregge.

![Platform: PortSwigger Academy](assets/badges/Platform-PortSwigger_Academy.svg) ![Labs completed: 37](assets/badges/Labs_Completed-37.svg) ![Docs: IT | EN](assets/badges/Docs-IT_EN.svg) ![License: MIT](assets/badges/License-MIT.svg) ![Focus: Web & API](assets/badges/Focus-Web_API.svg)

> Raccolta personale di metodologie di test, appunti tecnici e write-up ragionati dei laboratori **PortSwigger Web Security Academy**.

## Se hai 2 minuti

Tre write-up da cui partire:

<a href="business-logic/05-low-level-logic-flaw.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-overflow-phone.svg"><img src="assets/picks/pick-overflow.svg" width="100%" alt="Business Logic 05: 4.294.970.667 cent → $33.71"></picture></a>

<a href="api-testing/05-exploiting-server-side-parameter-pollution-in-a-rest-url.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-sspp-phone.svg"><img src="assets/picks/pick-sspp.svg" width="100%" alt="API Testing 05, Expert: v2 → v1, passwordResetToken"></picture></a>

<a href="authentication-session/07-username-enumeration-account-lock.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-lockout-phone.svg"><img src="assets/picks/pick-lockout.svg" width="100%" alt="Authentication 07: 3441 B → 3310 B"></picture></a>

E due risultati dall'altro repo, dove misuro modelli AI in locale e in cloud:

<a href="https://github.com/piacentilorenzo000-pixel/ai-optimization-lab/blob/main/docs/openrouter-costi.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-cost-phone.svg"><img src="assets/picks/pick-cost.svg" width="100%" alt="ai-optimization-lab: $0.01148 → $0.00284 per chiamata"></picture></a>

<a href="https://github.com/piacentilorenzo000-pixel/ai-optimization-lab/blob/main/docs/stack-locale.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-vram-phone.svg"><img src="assets/picks/pick-vram.svg" width="100%" alt="ai-optimization-lab: 12k ~36.4 tok/s → 8k ~45 tok/s"></picture></a>

**Progetto collegato:** [ai-optimization-lab](https://github.com/piacentilorenzo000-pixel/ai-optimization-lab), LLM locali e cloud per recon, business logic e triage.

## Come lavoro

- **Solo dove posso.** Qui ci sono soltanto laboratori PortSwigger, nessun target reale. Al posto di cookie, token e indirizzi dei lab trovi dei segnaposto.
- **Scrivo anche cosa non mi è riuscito da solo.** Il [Business Logic 11](business-logic/11-authentication-bypass-via-encryption-oracle.md) l'ho chiuso seguendo un video, e c'è scritto.
- **Un report completo:** [il carrello in overflow scritto come lo manderei a un'azienda](report/esempio-business-logic-05.md), con impatto, limiti e fix.
- **Prima di inviare:** una [checklist](https://github.com/piacentilorenzo000-pixel/ai-optimization-lab/blob/main/core/pre-submit-checklist.md) su scope, account di prova e dati da togliere.

## Avanzamento

**37 lab** completati. Ogni quadratino è un lab: chiaro Apprentice, pieno Practitioner, giallo Expert, tratteggiato ancora da fare. Clicca un modulo per l'indice completo.

<a href="access-control/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/access-control-phone.svg"><img src="assets/progress/access-control.svg" width="100%" alt="Access Control: 13 lab su 13, completato"></picture></a>

<a href="api-testing/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/api-testing-phone.svg"><img src="assets/progress/api-testing.svg" width="100%" alt="API Testing: 5 lab su 5, completato"></picture></a>

<a href="authentication-session/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/authentication-session-phone.svg"><img src="assets/progress/authentication-session.svg" width="100%" alt="Authentication & Session: 8 lab su 12, in pausa"></picture></a>

<a href="business-logic/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/business-logic-phone.svg"><img src="assets/progress/business-logic.svg" width="100%" alt="Business Logic: 11 lab su 12, Expert da fare"></picture></a>

## Mappa

Da quale lab arriva ogni tecnica e in quale cheatsheet la ritrovi. I numeri sulle frecce sono quelli dei lab nel modulo.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 130, "rankSpacing": 34, "nodeSpacing": 14, "padding": 8}, "themeVariables": {"fontSize": "22px"}}}%%
flowchart LR
  AC["Access Control"]
  API["API Testing"]
  AU["Authentication"]
  BL["Business Logic"]
  t4(["IDOR: cambiare l'ID"])
  t1(["Pannelli e rotte esposti"])
  t3(["Mass assignment"])
  t2(["Verbo HTTP o header fidato"])
  t8(["Parametri in un'API interna"])
  t5(["Ruolo o identità dal client"])
  t6(["Step saltati in un flusso"])
  t7(["Enumerazione e brute-force"])
  t9(["Prezzi, quantità e coupon"])
  t10(["Stesso dato, controlli diversi"])
  g["Glossario tecnico"]
  h["Metodi HTTP"]
  s["Parameter Pollution"]
  a["Authentication & Session"]
  n["ancora senza cheatsheet"]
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

## Cheatsheet

| Scheda | Contenuto |
| :--- | :--- |
| [Metodi (Verbi) HTTP e Funzioni](cheatsheets/metodi-http.md) | Tabella completa di proprietà (*Safe*, *Idempotenza*), trucchi per Burp Repeater e header di override. |
| [Glossario Tecnico: Web Security & Protocollo HTTP](cheatsheets/glossario-tecnico.md) | Definizioni pratiche di *Endpoint*, *Framework*, *Stateless*, *Parameter-agnostic*, AuthN/AuthZ e controlli fragili. |
| [Server-Side Parameter Pollution (SSPP) & Mappatura API](cheatsheets/server-side-parameter-pollution.md) | Tabella caratteri URL-encoded (`%26`, `%23`), flusso interno e playbook errori in Burp Repeater. |
| [Authentication & Session: Enumerazione, 2FA, Cookie & Reset](cheatsheets/authentication-session.md) | Modalità Burp Intruder (*Sniper*, *Pitchfork*, *Grep - Match*) e vettori ad alta resa su login, sessioni e password reset. |

---

> Tutto il materiale deriva da laboratori didattici. Usa queste tecniche solo dove sei autorizzato.
