**Italiano** · [English](./README.en.md)

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-phone.svg">
  <img src="assets/banner.svg" width="100%" alt="Appunti Bug Bounty &amp; Web Security">
</picture>
</p>

Studio sicurezza web e mi esercito sui laboratori PortSwigger. Di ogni lab che chiudo scrivo cosa ho notato, la richiesta che ho cambiato, la causa e come si corregge.

![Platform: PortSwigger Academy](assets/badges/Platform-PortSwigger_Academy.svg) ![Labs completed: 37](assets/badges/Labs_Completed-37.svg) ![Docs: IT | EN](assets/badges/Docs-IT_EN.svg) ![License: MIT](assets/badges/License-MIT.svg) ![Focus: AI Hacking](assets/badges/Focus-AI_Hacking.svg)

> Raccolta personale di metodologie di test, appunti tecnici e write-up ragionati dei laboratori **PortSwigger Web Security Academy**.

## ⏱️ Se hai 2 minuti

Tre write-up da cui partire:

<a href="business-logic/05-low-level-logic-flaw.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-overflow-phone.svg"><img src="assets/picks/pick-overflow.svg" width="100%" alt="Business Logic 05: 4.294.970.667 cent → $33.71"></picture></a>

<a href="api-testing/05-exploiting-server-side-parameter-pollution-in-a-rest-url.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-sspp-phone.svg"><img src="assets/picks/pick-sspp.svg" width="100%" alt="API Testing 05, Expert: v2 → v1, passwordResetToken"></picture></a>

<a href="authentication-session/07-username-enumeration-account-lock.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-lockout-phone.svg"><img src="assets/picks/pick-lockout.svg" width="100%" alt="Authentication 07: 3441 B → 3310 B"></picture></a>

E due risultati dall'altro repo, dove misuro modelli AI in locale e in cloud:

<a href="https://github.com/piacentilorenzo000-pixel/ai-optimization-lab/blob/main/docs/openrouter-costi.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-cost-phone.svg"><img src="assets/picks/pick-cost.svg" width="100%" alt="ai-optimization-lab: $0.01148 → $0.00284 per chiamata"></picture></a>

<a href="https://github.com/piacentilorenzo000-pixel/ai-optimization-lab/blob/main/docs/stack-locale.md"><picture><source media="(max-width: 640px)" srcset="assets/picks/pick-vram-phone.svg"><img src="assets/picks/pick-vram.svg" width="100%" alt="ai-optimization-lab: 12k ~36.4 tok/s → 8k ~45 tok/s"></picture></a>

**Progetto collegato:** [ai-optimization-lab](https://github.com/piacentilorenzo000-pixel/ai-optimization-lab), LLM locali e cloud per recon, business logic e triage.

## 📊 Avanzamento

**37 lab** completati. Ogni quadratino è un lab: chiaro Apprentice, pieno Practitioner, giallo Expert, tratteggiato ancora da fare. Clicca un modulo per l'indice completo.

<a href="access-control/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/access-control-phone.svg"><img src="assets/progress/access-control.svg" width="100%" alt="Access Control: 13 lab su 13, completato"></picture></a>

<a href="api-testing/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/api-testing-phone.svg"><img src="assets/progress/api-testing.svg" width="100%" alt="API Testing: 5 lab su 5, completato"></picture></a>

<a href="authentication-session/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/authentication-session-phone.svg"><img src="assets/progress/authentication-session.svg" width="100%" alt="Authentication & Session: 8 lab su 12, in pausa"></picture></a>

<a href="business-logic/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/business-logic-phone.svg"><img src="assets/progress/business-logic.svg" width="100%" alt="Business Logic: 11 lab su 12, Expert da fare"></picture></a>

## 🗺️ Mappa

Da quale lab arriva ogni tecnica e in quale cheatsheet la ritrovi. I numeri sono quelli dei lab nel modulo.

```mermaid
flowchart LR
  AC_t1["Access Control<br/>01 · 02"] --> t1(["Pannelli e rotte esposti"])
  AC_t2["Access Control<br/>10 · 11 · 13"] --> t2(["Verbo HTTP o header<br/>di cui il server si fida"])
  API_t2["API Testing<br/>01 · 03"] --> t2(["Verbo HTTP o header<br/>di cui il server si fida"])
  AC_t3["Access Control<br/>04"] --> t3(["Mass assignment"])
  API_t3["API Testing<br/>04"] --> t3(["Mass assignment"])
  AC_t4["Access Control<br/>05–09"] --> t4(["IDOR: cambiare l'ID"])
  AC_t5["Access Control<br/>03"] --> t5(["Ruolo o identità<br/>decisi dal client"])
  AU_t5["Authentication<br/>03 · 08"] --> t5(["Ruolo o identità<br/>decisi dal client"])
  BL_t5["Business Logic<br/>07"] --> t5(["Ruolo o identità<br/>decisi dal client"])
  AC_t6["Access Control<br/>12"] --> t6(["Step saltati in un flusso"])
  AU_t6["Authentication<br/>02"] --> t6(["Step saltati in un flusso"])
  BL_t6["Business Logic<br/>08 · 09"] --> t6(["Step saltati in un flusso"])
  AU_t7["Authentication<br/>01 · 04–07"] --> t7(["Enumerazione<br/>e brute-force"])
  API_t8["API Testing<br/>02 · 05"] --> t8(["Parametri iniettati<br/>in un'API interna"])
  BL_t9["Business Logic<br/>01 · 02 · 04 · 05 · 10"] --> t9(["Prezzi, quantità e coupon"])
  BL_t10["Business Logic<br/>03 · 06 · 11"] --> t10(["Stesso dato,<br/>controlli diversi"])
  h[["Metodi HTTP"]]
  g[["Glossario tecnico"]]
  a[["Authentication<br/>& Session"]]
  s[["Server-Side<br/>Parameter Pollution"]]
  n["ancora senza<br/>cheatsheet"]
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

## 📚 Cheatsheet

| Scheda | Contenuto |
| :--- | :--- |
| [Metodi (Verbi) HTTP e Funzioni](cheatsheets/metodi-http.md) | Tabella completa di proprietà (*Safe*, *Idempotenza*), trucchi per Burp Repeater e header di override. |
| [Glossario Tecnico: Web Security & Protocollo HTTP](cheatsheets/glossario-tecnico.md) | Definizioni pratiche di *Endpoint*, *Framework*, *Stateless*, *Parameter-agnostic*, AuthN/AuthZ e controlli fragili. |
| [Server-Side Parameter Pollution (SSPP) & Mappatura API](cheatsheets/server-side-parameter-pollution.md) | Tabella caratteri URL-encoded (`%26`, `%23`), flusso interno e playbook errori in Burp Repeater. |
| [Authentication & Session: Enumerazione, 2FA, Cookie & Reset](cheatsheets/authentication-session.md) | Modalità Burp Intruder (*Sniper*, *Pitchfork*, *Grep - Match*) e vettori ad alta resa su login, sessioni e password reset. |

---

> Tutto il materiale deriva da laboratori didattici. Usa queste tecniche solo dove sei autorizzato.
