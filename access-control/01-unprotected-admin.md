# Lab 01 — Funzionalità admin non protetta

![Status: Solved](../assets/badges/Status-Solved.svg)
![Platform: PortSwigger Academy](../assets/badges/Platform-PortSwigger_Academy.svg)
![Category: Access Control](../assets/badges/Category-access-control.svg)
![Difficulty: Apprentice](../assets/badges/Difficulty-Apprentice.svg)

**Italiano** · [English](../en/access-control/01-unprotected-admin.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Apprentice |
| **Tempo effettivo** | N/D (non registrato) |
| **Note sessione** | URL admin esposto in `/robots.txt` |
| **Strumento** | Browser |
| **Classe** | Unprotected Admin Functionality (CWE-284, CWE-425) |

## Sintesi

Il pannello admin era aperto a chiunque, senza login e senza controllo del
ruolo. Il percorso era scritto in chiaro dentro `/robots.txt`.

## Meccanismo e Attacco

- **Osservazione:** in `/robots.txt` c'era una riga `Disallow` con il percorso del pannello
  admin.
- **Setup:** Controllato `/robots.txt`, trovato `Disallow: /administrator-panel-...`,
  aperto l'URL ed eliminato `carlos`.

~~~text
GET /robots.txt               -> Disallow: /administrator-panel-...
GET /administrator-panel-...  -> 200 OK (pannello admin aperto)
# Azione finale: eliminazione account carlos
~~~

- **Nota:** `/robots.txt` non protegge l'endpoint; servono controlli di autorizzazione
  lato server.

## Root Cause & Fix

- **Causa:** il server non controllava chi apriva il pannello admin. L'unica "difesa"
  era che il percorso stava solo in `/robots.txt`, che però leggono tutti.
- **Fix:** controllare login e ruolo admin lato server su ogni pagina sensibile, e
  non scrivere percorsi privati in `/robots.txt`.

## Riflesso su SaaS B2B

> [!IMPORTANT]
> Anche nei SaaS conviene guardare subito `/robots.txt`, sitemap e
> configurazioni pubbliche: se dentro c'è una pagina interna e il server non
> controlla i permessi, basta aprirla.
