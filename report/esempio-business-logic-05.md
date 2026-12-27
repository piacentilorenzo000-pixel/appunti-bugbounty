**Italiano** · [English](../en/report/sample-business-logic-05.md) · [Indice generale](../README.md)

# 📝 Report d'esempio: totale del carrello in overflow

> È un esercizio: il negozio è il laboratorio PortSwigger [Business Logic 05](../business-logic/05-low-level-logic-flaw.md), non un'azienda vera. Segue il mio [template per i report](https://github.com/piacentilorenzo000-pixel/ai-optimization-lab/blob/main/core/report-template.md).

## Titolo

[Business Logic / Integer Overflow] Ordine pagato $33.71 invece di $42,949,706.67 tramite `POST /cart`

## Severity

- **Proposta:** Medium, CVSS 3.1 **6.5** (`CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:N`)
- **Perché:** basta un account normale e il danno è sull'integrità degli ordini. Non si leggono dati di altri utenti e il servizio resta su.

## Sintesi

Il totale del carrello è un intero a 32 bit con segno, in centesimi. `POST /cart` limita la quantità della singola richiesta a 99, ma non quella accumulata: ripetendo la richiesta il totale supera il massimo, diventa negativo e si può riportare a una cifra piccola a piacere. Il checkout la accetta.

## Passi per riprodurre

**Serve:** un account di prova con $100.00 di credito.

1. Accedi e intercetta l'aggiunta al carrello della giacca (`productId=1`, $1,337.00).
2. Manda la richiesta con `quantity=99` per 324 volte, una dopo l'altra, poi una volta con `quantity=47`. Sono 32.123 giacche.
3. Apri il carrello: il totale è **-$1,221.96**.
4. Aggiungi 13 *Cheshire Cat Grin* da $96.59. Il totale diventa **$33.71**.
5. Conferma l'ordine: passa, e il credito scende da $100.00 a $66.29.

| | Totale |
| :--- | ---: |
| **Atteso** | $42,949,706.67, ordine rifiutato per credito insufficiente |
| **Ottenuto** | $33.71, ordine accettato |

## Prova HTTP

~~~http
POST /cart HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<session-cookie>
Content-Type: application/x-www-form-urlencoded

productId=1&quantity=99&redir=CART
~~~

Il conto, in centesimi:

~~~text
32.123 × 133.700 + 13 × 9.659 = 4.294.970.667
4.294.970.667 − 2^32          = 3.371  →  $33.71
~~~

## Impatto

Chi ha un account può comprare merce a un prezzo scelto da lui, senza toccare il prezzo nella richiesta.

**Limiti, per non esagerare:** servono almeno 325 richieste solo per le giacche e un ordine da 32.136 articoli in un negozio vero si noterebbe. Il rischio cresce dove non c'è niente da spedire, come crediti prepagati o posti in abbonamento.

## Fix

1. Usare un tipo adatto ai soldi (`NUMERIC` / `BigDecimal`) e controllare l'overflow a ogni somma e moltiplicazione.
2. Mettere un tetto a quantità e importo di tutto il carrello, non solo della singola richiesta.
3. Al checkout ricalcolare il totale e rifiutarlo se è negativo o incoerente con le righe.

**Per verificare il fix:** ripetere i passi 1-3. Il carrello deve fermarsi al tetto, senza mai mostrare un totale negativo.
