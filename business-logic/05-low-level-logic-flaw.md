# Lab 05 — Vulnerabilità di logica di basso livello

![Status](https://img.shields.io/badge/Status-Solved-2ea44f?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-ff6633?style=flat-square)
![Category](https://img.shields.io/badge/Category-Business%20Logic-0d9488?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Practitioner-d29922?style=flat-square)

**Italiano** · [English](../en/business-logic/05-low-level-logic-flaw.md) · [Indice del modulo](README.md) · [Indice generale](../README.md) · [Cheatsheet](../cheatsheets/)

| Campo | Dettaglio |
| :--- | :--- |
| **Stato** | Completato |
| **Livello** | Practitioner |
| **Tempo effettivo** | **10 min** |
| **Note sessione** | Overflow intero `int32` sul totale del carrello via Turbo Intruder |
| **Strumento** | Burp Suite (Repeater, Turbo Intruder) |
| **Classe** | Integer Overflow / Low-Level Logic Flaw (CWE-190, CWE-840) |

## 📌 Sintesi

L'endpoint `POST /cart` limitava la quantità della singola richiesta
(`quantity=99`; valori superiori restituivano `Quantity invalid`), ma
non impediva l'accumulo seriale né proteggeva il totale in centesimi
da **integer overflow a 32 bit con segno (`int32`)**. Ripetendo `POST
/cart` con Turbo Intruder il totale ha superato $2^{31}-1$ centesimi,
ripartendo in negativo fino a permettere di calibrare la somma a
`$33.71` (sotto i `$100.00` di store credit).

## 🔍 Meccanismo e Attacco

- **Osservazione:** alzando `quantity` nella singola richiesta è
  comparso l'errore di validazione (`quantity invalid`), segnalando un
  limite per-request (`99`) ma non sul totale complessivo del carrello.
- **Setup:** inviata `POST /cart` con `productId=1&quantity=99&redir=CART`
  a Turbo Intruder in modalità seriale (`concurrentConnections=1`,
  `requestsPerConnection=100`, `engine=Engine.BURP2`) lanciata a blocchi
  (es. `COUNT = 20`) fino a far sfondare il limite `int32` (`2.147.483.647`
  centesimi), riportare il subtotale appena sotto lo zero e risalire con
  prodotti di prezzo inferiore (`Cheshire Cat Grin`, `$96.59`).

~~~text
POST /cart HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<session-cookie>
Content-Type: application/x-www-form-urlencoded
Content-Length: 34

productId=1&quantity=99&redir=CART

# Script Turbo Intruder (senza %s, invio seriale):
#   concurrentConnections=1, requestsPerConnection=100, pipeline=False
#   engine=Engine.BURP2, COUNT=20 (lanciato a blocchi; tutte 302 Found -> /cart)
# Carrello finale (32136 articoli):
#   32123x Lightweight "l33t" Leather Jacket ($1337.00)
#          = 4.294.845.100 cent (wrap int32 mod 2^32 -> -$1221.96)
#      13x Cheshire Cat Grin ($96.59)
#          =   125.567 cent (+$1255.67)
# Totale: $33.71 | Store credit: $100.00 (-> $66.29 dopo Place order)
~~~

- **Nota:** **10 min** netti al primo Practitioner del modulo. Il
  conteggio di `32123` giacche equivale a `324 × 99 + 47`; la somma
  esatta con le `13` unità di *Cheshire Cat Grin* porta il totale
  aritmetico a `4.294.970.667` centesimi (`4.294.970.667 - 2^32 = 3371`,
  cioè `$33.71`).

## 🔧 Root Cause & Fix

- **Causa:** il totale monetario è accumulato come intero a 32 bit con
  segno senza controlli di overflow aritmetico e senza un tetto massimo
  di quantità/importo cumulato sul carrello.
- **Fix:** usare tipi a precisione arbitraria/64 bit sicuri (`BigDecimal`
  / `NUMERIC` per valute), verificare esplicitamente l'overflow su ogni
  somma o moltiplicazione (`Math.addExact` / `multiplyExact`), imporre
  un limite massimo aggregato di unità e rifiutare qualsiasi totale
  negativo o inferiore al prezzo minimo atteso al checkout.

## 🏢 Riflesso su SaaS B2B

> [!IMPORTANT]
> Sui billing engine, contatori di quote API, acquisto seat o crediti
> prepagati, testare sempre **accumulo ripetuto** anche quando la singola
> richiesta ha un cap (`max=99`): un limite per-request non protegge da
> overflow su totali, contatori `int32` o accumuli multi-riga.
