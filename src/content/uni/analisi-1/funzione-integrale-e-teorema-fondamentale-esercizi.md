---
title: Funzione integrale e Teorema Fondamentale (esercizi)
materia: analisi-1
materiaNome: Analisi Matematica 1
materiaBreve: Analisi 1
cfu: 12
hub: false
tipo: esercizi
stato: in corso
data: 2026-12-02
lezioni: []
ordine: 999
---

Esercizi tipo esame di [Funzione integrale e Teorema Fondamentale](/uni/analisi-1/funzione-integrale-e-teorema-fondamentale/). Testo in chiaro, soluzione chiusa: prima provaci da solo. Il prof non ha lasciato esercizi per casa su questa parte. Gli esercizi E3 ed E4 sono i punti 4 e 5 del Tutoraggio 9 (<span class="src">pagina 3</span>).

## Crocette (stile parte 1)

**C1.** Sia $f : [0,2] \to \mathbb{R}$, $f(x) = 1$ per $x \in [0,1]$ e $f(x) = 3$ per $x \in (1,2]$, e sia $F(x) = \int_0^x f(t)\,dt$. Allora:

- a) $F$ non è continua in $1$, perché $f$ non lo è
- b) $F$ è continua in $[0,2]$ ma non derivabile in $1$
- c) $F$ è derivabile in $1$ e $F'(1) = f(1) = 1$
- d) $F$ è derivabile in $[0,2]$ e $F' = f$ ovunque

> [!example]- Soluzione
> **b**. $f$ è integrabile (un salto), quindi $F$ è continua per il punto 1 del teorema. Il punto 2 non si applica in $1$, dove $f$ salta: $F(x) = x$ su $[0,1]$ e $F(x) = 1 + 3(x - 1)$ su $[1,2]$, con derivata sinistra $1$ e destra $3$ in $x = 1$. La a) confonde la continuità di $f$ con quella di $F$; la c) e la d) usano $F' = f$ dove $f$ non è continua.

**C2.** Sia $G(x) = \int_0^{x^2}\sqrt{1 + t^2}\,dt$. Allora $G'(1)$ vale:

- a) $\sqrt2$
- b) $2\sqrt2$
- c) $2$
- d) $G$ non è derivabile in $1$

> [!example]- Soluzione
> **b**. $G(x) = H(x^2)$ con $H(u) = \int_0^u\sqrt{1 + t^2}\,dt$, e $H'(u) = \sqrt{1 + u^2}$ perché l'integranda è continua. Per la regola della catena $G'(x) = \sqrt{1 + x^4}\cdot 2x$, quindi $G'(1) = 2\sqrt2$. La a) dimentica il fattore $2x$ della catena; la c) calcola $\sqrt{1 + 1}\cdot 2$ come se fosse $2$.

**C3.** Sia $g(x) = x$ per $x \in [0,2]$, $x \neq 1$, e $g(1) = 100$. Allora:

- a) $g$ non è integrabile, perché non è continua in $1$
- b) $g$ è integrabile e $\int_0^2 g = 102$
- c) $g$ è integrabile e $\int_0^2 g = 2$
- d) $g$ è integrabile ma l'integrale non si può calcolare

> [!example]- Soluzione
> **c**. $g$ differisce da $f(x) = x$ solo in $x = 1$, quindi per il lemma è integrabile con lo stesso integrale. $\int_0^2 x\,dx$ è l'area del triangolo di base $2$ e altezza $2$, cioè $2$. La a) scambia continuità e integrabilità; la b) somma il valore anomalo come se avesse peso.

## Esercizi

**E1 (7 punti).** Sia $f : [0,3] \to \mathbb{R}$ con $f(x) = 2$ per $x \in [0,1]$ e $f(x) = -1$ per $x \in (1,3]$, e sia $F$ la funzione integrale di $f$ con punto base $x_0 = 1$.
a) Scrivere $F(x)$ per $x \in [0,3]$ (3 punti).
b) Dire dove $F$ è continua e dove è derivabile, e calcolare $F'$ dove esiste (2 punti).
c) Trovare massimo e minimo di $F$ su $[0,3]$ (2 punti).

> [!example]- Soluzione
> a) $x \in [0,1]$: $F(x) = \int_1^x 2\,dt = 2(x - 1)$, per estremi scambiati. $x \in (1,3]$: $F(x) = \int_1^x(-1)\,dt = -(x - 1)$. Le due formule danno $0$ in $x = 1$ e si raccordano.
>
> b) $f$ è integrabile, quindi $F$ è continua su $[0,3]$ (punto 1). $f$ è continua fuori da $1$, quindi $F'(x) = 2$ su $(0,1)$ e $F'(x) = -1$ su $(1,3)$. In $1$ la derivata sinistra è $2$ e la destra $-1$: $F$ non è derivabile (spigolo).
>
> c) $F$ cresce su $[0,1]$ e decresce su $[1,3]$. Massimo $F(1) = 0$. Minimo tra gli estremi: $F(0) = -2$ e $F(3) = -2$, quindi il minimo è $-2$, raggiunto in $0$ e in $3$.

**E2 (7 punti).** Sia $F(x) = \int_1^x\frac{t^2 - t - 2}{t^2 + 1}\,dt$ per $x \in \mathbb{R}$.
a) Calcolare $F'$, studiare la monotonia e classificare gli estremi relativi (3 punti).
b) Calcolare $F''$ e studiare la convessità (3 punti).
c) Calcolare $\lim_{x \to 1}\frac{F(x)}{x - 1}$ (1 punto).

> [!example]- Soluzione
> a) L'integranda è continua su $\mathbb{R}$, quindi $F'(x) = \frac{x^2 - x - 2}{x^2 + 1} = \frac{(x - 2)(x + 1)}{x^2 + 1}$. Il denominatore è positivo, quindi il segno è quello di $(x - 2)(x + 1)$: $F' > 0$ per $x < -1$ e per $x > 2$, $F' < 0$ per $-1 < x < 2$. $F$ è crescente su $(-\infty,-1)$, decrescente su $(-1,2)$, crescente su $(2,+\infty)$: massimo relativo in $x = -1$, minimo relativo in $x = 2$.
>
> b) $F''(x) = \frac{(2x - 1)(x^2 + 1) - (x^2 - x - 2)\cdot 2x}{(x^2 + 1)^2} = \frac{x^2 + 6x - 1}{(x^2 + 1)^2}$. Le radici di $x^2 + 6x - 1$ sono $x = -3 \pm \sqrt{10}$. $F'' > 0$ per $x < -3 - \sqrt{10}$ e $x > -3 + \sqrt{10}$ ($F$ convessa), $F'' < 0$ in mezzo ($F$ concava). I due punti sono flessi, perché $F''$ cambia segno.
>
> c) $F(1) = 0$, quindi il limite è il rapporto incrementale di $F$ in $1$, cioè $F'(1) = \frac{(1 - 2)(1 + 1)}{1 + 1} = -1$.


Gli esercizi 4 e 5 del IX tutoraggio (derivabilità di una funzione integrale, limite con un integrale) sono in [Tutoraggio 9 svolto](/uni/analisi-1/tutoraggio-9-svolto/).
