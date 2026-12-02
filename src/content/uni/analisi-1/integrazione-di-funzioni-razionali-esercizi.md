---
title: Integrazione di funzioni razionali (esercizi)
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

Esercizi di [Integrazione di funzioni razionali](/uni/analisi-1/integrazione-di-funzioni-razionali/), presi dal libro (elenco di p. 277, es. 1-14, e es. 67 di p. 289). Il libro non dà i procedimenti: le soluzioni sono svolte qui e ogni primitiva è verificata per derivazione, ogni integrale definito anche numericamente. Testo in chiaro, soluzione chiusa: prima provaci da solo.

## Crocette (stile parte 1)

**C1.** La scomposizione in fratti semplici di $\frac{x^2 + 1}{(x - 1)(x^2 + 4)}$ ha la forma:

- a) $\frac{A}{x - 1} + \frac{B}{x^2 + 4}$
- b) $\frac{A}{x - 1} + \frac{Bx + C}{x^2 + 4}$
- c) $\frac{A}{x - 1} + \frac{B}{x + 2} + \frac{C}{x - 2}$
- d) $\frac{Ax + B}{x - 1} + \frac{C}{x^2 + 4}$

> [!example]- Soluzione
> **b**. Il fattore $x - 1$ è di primo grado e semplice, quindi ha numeratore costante. Il fattore $x^2 + 4$ ha $\Delta = -16 < 0$: è irriducibile e vuole il numeratore $Bx + C$. La a) dimentica la $x$; la c) scompone $x^2 + 4$ come se avesse radici reali; la d) scambia i ruoli.

**C2.** $\int_0^1 \frac{x}{x^2 + 1}\,dx$ vale:

- a) $\frac12\log 2$
- b) $\log 2$
- c) $\frac\pi4$
- d) $\frac12$

> [!example]- Soluzione
> **a**. Il numeratore è metà della derivata del denominatore: $\frac12\int_0^1 \frac{2x}{x^2+1}\,dx = \frac12\big[\log(x^2 + 1)\big]_0^1 = \frac12\log 2$. La b) dimentica il $\frac12$; la c) è il valore di $\int_0^1 \frac{dx}{1 + x^2}$.

**C3.** Una primitiva di $\frac{x^2 + 1}{x^2 - 1}$ su $(1, +\infty)$ è:

- a) $\arctan x$
- b) $x + \log\left|\frac{x - 1}{x + 1}\right|$
- c) $\log|x^2 - 1|$
- d) $x + \log|x^2 - 1|$

> [!example]- Soluzione
> **b**. Numeratore e denominatore hanno lo stesso grado: si divide, $\frac{x^2 + 1}{x^2 - 1} = 1 + \frac{2}{x^2 - 1} = 1 + \frac{1}{x - 1} - \frac{1}{x + 1}$, e si integra: $x + \log|x - 1| - \log|x + 1|$. La c) e la d) usano $\frac{f'}{f}$ dove il numeratore non è la derivata del denominatore.

## Esercizi

**E1 (libro, es. 1, p. 277).** $\int \frac{x^3}{1 + x^2}\,dx$. Tipo: grado del numeratore maggiore, divisione.

> [!tip]- Indizio
> Dividi: $x^3 = x(1 + x^2) - x$.

> [!example]- Soluzione
> $\frac{x^3}{1 + x^2} = x - \frac{x}{1 + x^2}$. Il primo pezzo vale $\frac{x^2}{2}$. Nel secondo il numeratore è metà della derivata del denominatore: $\int \frac{x}{1 + x^2}\,dx = \frac12\log(1 + x^2)$.
> $$
> \int \frac{x^3}{1 + x^2}\,dx = \frac{x^2}{2} - \frac12\log(1 + x^2) + c.
> $$

**E2 (libro, es. 3, p. 277).** $\int \frac{x + 2}{x^2 + 4x + 3}\,dx$. Tipo: $\Delta > 0$.

> [!example]- Soluzione
> $\Delta = 16 - 12 = 4 > 0$, radici $-1$ e $-3$: $x^2 + 4x + 3 = (x + 1)(x + 3)$. Con la scorciatoia, $A = \frac{1\cdot(-1) + 2}{-1 - (-3)} = \frac12$ e $B = \frac{1\cdot(-3) + 2}{-3 - (-1)} = \frac12$. Quindi
> $$
> \int \frac{x + 2}{x^2 + 4x + 3}\,dx = \frac12\log|x + 1| + \frac12\log|x + 3| + c = \frac12\log|x^2 + 4x + 3| + c.
> $$
> (Il numeratore è proprio metà della derivata del denominatore, $\frac12(2x + 4) = x + 2$: la via più corta.)

**E3 (libro, es. 2, p. 277).** $\int \frac{2x - 1}{x^2 + 2x + 4}\,dx$. Tipo: $\Delta < 0$.

> [!example]- Soluzione
> $\Delta = 4 - 16 < 0$. La derivata del denominatore è $2x + 2$ e $2x - 1 = (2x + 2) - 3$. Quindi $\int \frac{2x + 2}{x^2 + 2x + 4}\,dx - 3\int \frac{dx}{(x + 1)^2 + 3}$. Il primo pezzo è $\log(x^2 + 2x + 4)$; il secondo, con $a = \sqrt3$, è $\frac{1}{\sqrt3}\arctan\frac{x+1}{\sqrt3}$, e $\frac{3}{\sqrt3} = \sqrt3$.
> $$
> \int \frac{2x - 1}{x^2 + 2x + 4}\,dx = \log(x^2 + 2x + 4) - \sqrt3\arctan\frac{x + 1}{\sqrt3} + c.
> $$

**E4 (libro, es. 11, p. 277).** $\int \frac{2x + 3}{(3x + 2)^2}\,dx$. Tipo: $\Delta = 0$.

> [!tip]- Indizio
> Sostituzione $t = 3x + 2$ come nell'esempio 5.9.

> [!example]- Soluzione
> $t = 3x + 2$, $x = \frac{t - 2}{3}$, $dx = \frac{dt}{3}$, $2x + 3 = \frac{2t - 4}{3} + 3 = \frac{2t + 5}{3}$. L'integrale diventa $\frac19\int \frac{2t + 5}{t^2}\,dt = \frac19\int\left(\frac2t + \frac{5}{t^2}\right)dt = \frac19\left(2\log|t| - \frac5t\right)$.
> $$
> \int \frac{2x + 3}{(3x + 2)^2}\,dx = \frac29\log|3x + 2| - \frac{5}{9(3x + 2)} + c.
> $$

**E5 (libro, es. 14, p. 277).** $\int \frac{3x + 1}{x^2 + 4x + 4}\,dx$. Tipo: $\Delta = 0$ con numeratore non costante.

> [!example]- Soluzione
> $x^2 + 4x + 4 = (x + 2)^2$ e $3x + 1 = 3(x + 2) - 5$. Quindi $\frac{3x + 1}{(x+2)^2} = \frac{3}{x + 2} - \frac{5}{(x + 2)^2}$ e
> $$
> \int \frac{3x + 1}{x^2 + 4x + 4}\,dx = 3\log|x + 2| + \frac{5}{x + 2} + c.
> $$

**E6 (libro, es. 4, p. 277).** $\int \frac{x + 5}{x^2(x + 1)}\,dx$. Tipo: radice doppia e radice semplice.

> [!example]- Soluzione
> Forma: $\frac{A}{x} + \frac{B}{x^2} + \frac{C}{x + 1}$, quindi $x + 5 = Ax(x + 1) + B(x + 1) + Cx^2$. Con $x = 0$: $5 = B$. Con $x = -1$: $4 = C$. Il coefficiente di $x^2$ è $A + C = 0$, quindi $A = -4$.
> $$
> \int \frac{x + 5}{x^2(x + 1)}\,dx = -4\log|x| - \frac5x + 4\log|x + 1| + c.
> $$

**E7 (libro, es. 5, p. 277).** $\int \frac{1 + 2x^2}{x^4 - 1}\,dx$. Tipo: radici reali più fattore irriducibile.

> [!tip]- Indizio
> $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$.

> [!example]- Soluzione
> Forma: $\frac{A}{x - 1} + \frac{B}{x + 1} + \frac{Cx + D}{x^2 + 1}$. Con $x = 1$: $3 = A\cdot 2\cdot 2$, $A = \frac34$. Con $x = -1$: $3 = B\cdot(-2)\cdot 2$, $B = -\frac34$. Il coefficiente di $x^3$ è $A + B + C = 0$, quindi $C = 0$. Il numeratore da confrontare è $A(x+1)(x^2+1) + B(x-1)(x^2+1) + (Cx + D)(x^2 - 1)$. Con $x = 0$ vale $A - B - D$, che deve essere $1$: $D = A - B - 1 = \frac32 - 1 = \frac12$. Quindi
> $$
> \frac{1 + 2x^2}{x^4 - 1} = \frac{3}{4(x - 1)} - \frac{3}{4(x + 1)} + \frac{1}{2(x^2 + 1)}.
> $$
> $$
> \int \frac{1 + 2x^2}{x^4 - 1}\,dx = \frac34\log\left|\frac{x - 1}{x + 1}\right| + \frac12\arctan x + c.
> $$

**E8 (libro, es. 6, p. 277).** $\int \frac{1 - 2x}{(x + 1)^2(x^2 + 1)}\,dx$. Tipo: radice doppia e fattore irriducibile.

> [!example]- Soluzione
> Forma: $\frac{A}{x + 1} + \frac{B}{(x+1)^2} + \frac{Cx + D}{x^2 + 1}$. Con $x = -1$: $3 = B\cdot 2$, $B = \frac32$. Risolvendo il sistema dei coefficienti si trovano $A = \frac12$, $C = -\frac12$, $D = -1$:
> $$
> \frac{1 - 2x}{(x + 1)^2(x^2 + 1)} = \frac{1}{2(x + 1)} + \frac{3}{2(x + 1)^2} - \frac{x + 2}{2(x^2 + 1)}.
> $$
> L'ultimo pezzo: $\frac{x + 2}{2(x^2 + 1)} = \frac14\cdot\frac{2x}{x^2 + 1} + \frac{1}{x^2 + 1}$.
> $$
> \int \dots\,dx = \frac12\log|x + 1| - \frac{3}{2(x + 1)} - \frac14\log(x^2 + 1) - \arctan x + c.
> $$

**E9 (libro, es. 7, p. 277).** $\int_0^1 \frac{dx}{x^3 + 1}$. Tipo: integrale definito, denominatore di terzo grado.

> [!tip]- Indizio
> $x^3 + 1 = (x + 1)(x^2 - x + 1)$, e il secondo fattore ha $\Delta = -3$.

> [!example]- Soluzione
> $\frac{1}{x^3 + 1} = \frac{1}{3(x + 1)} + \frac{2 - x}{3(x^2 - x + 1)}$. Il secondo pezzo: $2 - x = -\frac12(2x - 1) + \frac32$, quindi $\frac{2 - x}{3(x^2-x+1)} = -\frac16\cdot\frac{2x - 1}{x^2 - x + 1} + \frac12\cdot\frac{1}{x^2 - x + 1}$, con $x^2 - x + 1 = \left(x - \frac12\right)^2 + \frac34$. Una primitiva è
> $$
> \frac13\log(x + 1) - \frac16\log(x^2 - x + 1) + \frac{1}{\sqrt3}\arctan\frac{2x - 1}{\sqrt3}.
> $$
> In $1$: $\frac13\log2 - 0 + \frac{1}{\sqrt3}\cdot\frac\pi6$. In $0$: $0 - 0 + \frac{1}{\sqrt3}\cdot\left(-\frac\pi6\right)$. La differenza è
> $$
> \frac13\log 2 + \frac{\pi}{3\sqrt3} \approx 0{,}8356.
> $$

**E10 (libro, es. 10, p. 277).** $\int_0^{\sqrt2} \frac{x + 2}{2x^2 + 1}\,dx$. Tipo: definito con $\Delta < 0$ e coefficiente di $x^2$ diverso da $1$.

> [!example]- Soluzione
> Si spezza: $\frac{x}{2x^2 + 1}$ ha numeratore pari a $\frac14$ della derivata $4x$, quindi $\frac14\log(2x^2 + 1)$. Per $\frac{2}{2x^2 + 1}$: $\int \frac{dx}{2x^2 + 1} = \frac{1}{\sqrt2}\arctan(\sqrt2\,x)$ (con $t = \sqrt2 x$), quindi il pezzo vale $\sqrt2\arctan(\sqrt2 x)$. Valutando tra $0$ e $\sqrt2$, con $2x^2 + 1 = 5$ e $\sqrt2\cdot\sqrt2 = 2$:
> $$
> \frac14\log 5 + \sqrt2\arctan 2 \approx 1{,}9681.
> $$

**E11 (libro, es. 12, p. 277).** $\int_2^5 \frac{2x + 3}{x^2 + x - 2}\,dx$. Tipo: definito con $\Delta > 0$.

> [!example]- Soluzione
> $x^2 + x - 2 = (x - 1)(x + 2)$. $A = \frac{2\cdot 1 + 3}{1 + 2} = \frac53$, $B = \frac{2\cdot(-2) + 3}{-2 - 1} = \frac13$. Una primitiva è $\frac53\log|x - 1| + \frac13\log|x + 2|$. In $5$: $\frac53\log 4 + \frac13\log 7$. In $2$: $0 + \frac13\log 4$.
> $$
> \frac43\log 4 + \frac13\log 7 = \frac83\log 2 + \frac13\log 7 \approx 2{,}497.
> $$

**E12 (libro, es. 8, p. 277).** $\int \frac{1 + e^{-x}}{\cosh x}\,dx$. Tipo: razionale di $e^x$.

> [!example]- Soluzione
> Con $t = e^x$, $dx = \frac{dt}{t}$, $1 + e^{-x} = \frac{t + 1}{t}$, $\cosh x = \frac{t^2 + 1}{2t}$. L'integranda in $t$ è $\frac{t + 1}{t}\cdot\frac{2t}{t^2 + 1}\cdot\frac1t = \frac{2(t + 1)}{t(t^2 + 1)}$. Fratti semplici: $\frac{t + 1}{t(t^2 + 1)} = \frac1t + \frac{1 - t}{t^2 + 1}$. Quindi $2\left[\log t - \frac12\log(t^2 + 1) + \arctan t\right]$.
> $$
> \int \frac{1 + e^{-x}}{\cosh x}\,dx = 2x - \log(e^{2x} + 1) + 2\arctan(e^x) + c.
> $$

**E13 (libro, es. 13, p. 277).** $\int \frac{1 - x^6}{1 - x}\,dx$. Tipo: si semplifica prima.

> [!example]- Soluzione
> Il numeratore è divisibile per $1 - x$: $1 - x^6 = (1 - x)(1 + x + x^2 + x^3 + x^4 + x^5)$. L'integranda è un polinomio (per $x \ne 1$):
> $$
> \int \frac{1 - x^6}{1 - x}\,dx = x + \frac{x^2}{2} + \frac{x^3}{3} + \frac{x^4}{4} + \frac{x^5}{5} + \frac{x^6}{6} + c.
> $$

**E14 (libro, es. 67, p. 289).** Calcolare, per ogni $n$ intero positivo, $a_n = \int_0^n \frac{x - 1}{(x + 1)^3}\,dx$. Tipo: radice tripla, estremo parametrico.

> [!example]- Soluzione
> $x - 1 = (x + 1) - 2$, quindi $\frac{x - 1}{(x + 1)^3} = \frac{1}{(x + 1)^2} - \frac{2}{(x + 1)^3}$. Una primitiva è $-\frac{1}{x + 1} + \frac{1}{(x + 1)^2}$. In $n$: $-\frac{1}{n + 1} + \frac{1}{(n+1)^2} = \frac{-n}{(n + 1)^2}$. In $0$: $-1 + 1 = 0$.
> $$
> a_n = -\frac{n}{(n + 1)^2}.
> $$
