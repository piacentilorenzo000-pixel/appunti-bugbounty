**Italiano** · [English](./README.en.md)

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-phone.svg">
  <img src="assets/banner.svg" width="100%" alt="Appunti Bug Bounty &amp; Web Security">
</picture>
</p>

Studio sicurezza web e mi esercito sui laboratori PortSwigger. Di ogni lab che chiudo scrivo cosa ho notato, la richiesta che ho cambiato, la causa e come si corregge.

<p><img src="assets/avatar.png" width="96" alt="Avatar: Daredevil"></p>

_Lab risolti e appunti miei. Claude Code mi ha aiutato con struttura, grafica, revisione dei testi e alcune correzioni._

![Platform: PortSwigger Academy](assets/badges/Platform-PortSwigger_Academy.svg) ![Labs completed: 39](assets/badges/Labs_Completed-39.svg) ![Docs: IT | EN](assets/badges/Docs-IT_EN.svg) ![License: MIT](assets/badges/License-MIT.svg) ![Focus: Web & API](assets/badges/Focus-Web_API.svg)

> I miei appunti, i metodi che uso nei test e i write-up dei laboratori **PortSwigger Web Security Academy**.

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

**39 lab** completati. Ogni quadratino è un lab: chiaro Apprentice, pieno Practitioner, giallo Expert, tratteggiato ancora da fare. Clicca un modulo per l'indice completo.

<a href="access-control/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/access-control-phone.svg"><img src="assets/progress/access-control.svg" width="100%" alt="Access Control: 13 lab su 13, completato"></picture></a>

<a href="api-testing/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/api-testing-phone.svg"><img src="assets/progress/api-testing.svg" width="100%" alt="API Testing: 5 lab su 5, completato"></picture></a>

<a href="authentication-session/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/authentication-session-phone.svg"><img src="assets/progress/authentication-session.svg" width="100%" alt="Authentication & Session: 8 lab su 12, in pausa"></picture></a>

<a href="business-logic/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/business-logic-phone.svg"><img src="assets/progress/business-logic.svg" width="100%" alt="Business Logic: 11 lab su 12, Expert da fare"></picture></a>

<a href="race-conditions/README.md"><picture><source media="(max-width: 640px)" srcset="assets/progress/race-conditions-phone.svg"><img src="assets/progress/race-conditions.svg" width="100%" alt="Race Conditions: 2 lab su 6, in corso"></picture></a>

## Mappa

Da quale lab arriva ogni tecnica e in quale cheatsheet la ritrovi. Accanto a ogni modulo ci sono i numeri dei suoi lab.

<p align="center"><img src="assets/maps/study-map.svg" width="400" alt="Mappa: ogni tecnica con i lab di provenienza e la cheatsheet"></p>

## Cheatsheet

| Scheda | Contenuto |
| :--- | :--- |
| [Metodi (Verbi) HTTP e Funzioni](cheatsheets/metodi-http.md) | Cosa fa ogni metodo (*Safe*, *Idempotenza*), trucchi per Burp Repeater e header di override. |
| [Glossario Tecnico: Web Security & Protocollo HTTP](cheatsheets/glossario-tecnico.md) | Definizioni pratiche di *Endpoint*, *Framework*, *Stateless*, *Parameter-agnostic*, AuthN/AuthZ e controlli fragili. |
| [Server-Side Parameter Pollution (SSPP) & Mappatura API](cheatsheets/server-side-parameter-pollution.md) | Tabella caratteri URL-encoded (`%26`, `%23`), come gira la richiesta interna e come leggere gli errori in Burp Repeater. |
| [Authentication & Session: Enumerazione, 2FA, Cookie & Reset](cheatsheets/authentication-session.md) | Modalità Burp Intruder (*Sniper*, *Pitchfork*, *Grep - Match*) e le tecniche che rendono di più su login, sessioni e password reset. |

---

> Tutto il materiale deriva da laboratori didattici. Usa queste tecniche solo dove sei autorizzato.
