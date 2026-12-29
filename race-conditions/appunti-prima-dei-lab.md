[Indice del modulo](README.md) · [Indice generale](../README.md)

# Race Conditions

> oggi ero al bar e dato che dovevo aspettare per incontrare un mio amico mi sono messo a pensare sul nome "race conditions" che avevo visto su portswigger e su cosa potesse essere quindi ho cercato solo la definizione e base logica e ho cercato un problema senza soluzione da risolvere trasmutandolo in "algebra" ovviamente con libero arbitrio sul nome dei vari componenti e nulla ho fatto questo ( facevo difficoltà a scrivere bene su foglio per sovrallenamento del tendine del tricipite )

**L'avevo scritta su foglio prima.**

---

```text
P¹ ]
P² ]= B=1 =   P¹ = P2
                 ↓
         P(1,2) - B(1) = B=-1
         P1+1      P2+1
```

un esempio pratico è quando per esempio sei con una persona vai al ristorante e iniziate a parlare ma accade questo:

```text
1  P¹     |     P²  1
2  CIAO.. |         2
3  ...    |  CIAO...3
4  VOLEV- |   VOLEV-4
5  STAV-  |    STAV-5
6  VAI TE |      ...6
7  ...    |       OK7
```

ovviamente si tratta solo di un esempio ma avete capito il concetto ovvero due "sistemi" che ricevendo 2 informazioni uguali allo stesso tempo finiscono per dare una precedenza che talvolta può essere exploitato. Se dovessi fare un altro es:

```text
P¹ --GET 1 BIGLIETTO--> [ SERVER ]
P² --GET 1 BIGLIETTO--> [ SERVER ]

P¹ + 1B <-- [ SERVER ]
P2 + 1B <-- [ SERVER ]
   ↓
NOTATE CHE QUALCOSA NON TORNA
```

METTIAMO CASO ABBIA SOLO 1 BIGLIETTO (B) IL SERVER VEDE LE 2 GET ALLO STESSO TEMPO

P.S. IN QUESTO ESEMPIO LE LINEE SONO DUI MA L'IDEA È QUELLA DI MANDARE PIÙ SEGNALI IN UNA

<details>
<summary>immagine</summary>

<img src="../assets/notes/race-conditions-foglio-1.jpg" width="100%" alt="foglio: RACE CONDITIONS">

</details>

---

```text
O² = RIMBORSATO
O¹ = PAGATO
W = 0
h = 0
R = RIMBORSO
F = FINE
AR = ANNULLO
CR = CREDITO SERVER
FW = CREDITO DI P FINALE
```

```text
A1 = O¹  CR=1000

A1 +(P'+R) = +Δt =
t + P¹R

M¹ = CR - R = W
F = O¹ → O²
```

```text
R Δt = 1    -|
          [ P¹(R) ] + Δt (0.3)
R Δt = 1    -|
M¹ (MICRO SERVIZIO PER R) = O¹→O²
Δt = 0.3    -|
             O²
```

```text
IF
A1 = O¹ + (t + P¹R*) + M¹ = O² = FW = 100

so   2.3 Δt + P²R = 2.6 Δt

A1 = O¹ + (t + P¹R)
        + (M¹ - P²AR) = O¹ (W=100) *

                    0.15 Δt
1000 - 100 = 900 = W100 — P²AR → O̶²̶
 CR     R           0.15Δt |
                        O1

THEN
*A1 = O¹(W=100) + (t + P³R) + M¹
    = O² = FW = 200
```

P.S.<br>
P = ATTACCANTE<br>
P¹, P², P³... = ATTACCHI

<details>
<summary>immagine</summary>

<img src="../assets/notes/race-conditions-foglio-2.jpg" width="100%" alt="foglio: O² = RIMBORSATO">

</details>
