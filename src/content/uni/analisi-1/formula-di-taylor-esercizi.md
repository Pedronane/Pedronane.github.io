---
title: Formula di Taylor (esercizi)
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

Teoria in [Formula di Taylor](/uni/analisi-1/formula-di-taylor/). Prima le crocette, poi quattro esercizi da 7 punti, poi i limiti lasciati per casa dal prof.

## Crocette

**1.** Il valore di $\displaystyle\lim_{x \to 0}\frac{\tan x - x}{x^3}$ è:

- a) $0$
- b) $\frac13$
- c) $1$
- d) $-\frac13$

> [!example]- Soluzione
> **b)**. $\tan x = x + \frac{x^3}3 + o(x^3)$, quindi $\tan x - x = \frac{x^3}3 + o(x^3)$ e il rapporto tende a $\frac13$. La d) nasce dal segno sbagliato di $T_3$ di $\tan x$ scritto a lezione.

**2.** Per $x \to 0$ quale affermazione è vera?

- a) $x = o(x^2)$
- b) $x^3 = o(x^2)$
- c) $o(x) + o(x^2) = o(x^2)$
- d) $\frac1x = o(1)$

> [!example]- Soluzione
> **b)**. $\frac{x^3}{x^2} = x \to 0$. La a) è falsa perché $\frac{x}{x^2} = \frac1x$ non tende a $0$. La c) è falsa: in una somma si tiene la potenza più bassa, quindi $o(x) + o(x^2) = o(x)$. La d) è falsa perché $\frac1x$ non è infinitesima.

**3.** Sia $f$ derivabile due volte in $0$ con $f(x) = 2x + 5x^2 + o(x^2)$ per $x \to 0$. Allora $f''(0)$ vale:

- a) $5$
- b) $10$
- c) $2$
- d) non si può dire

> [!example]- Soluzione
> **b)**. Lo sviluppo con resto di Peano di ordine $2$ ha coefficiente $\frac{f''(0)}{2!}$ davanti a $x^2$, e il polinomio di Taylor è l'unico che soddisfa quella formula: $\frac{f''(0)}2 = 5$, quindi $f''(0) = 10$. Qui l'ipotesi di derivabilità due volte in $0$ è data: senza di essa la risposta sarebbe d).

## Esercizi

### Esercizio 1 (7 punti)

Calcolare
$$
\lim_{x \to 0}\frac{e^{x^2} - \cos x - \frac32x^2}{x^4}.
$$

> [!example]- Soluzione
> Il denominatore è di ordine $4$: si sviluppa il numeratore fino a $o(x^4)$.
> - $e^{x^2} = 1 + x^2 + \frac12x^4 + o(x^4)$, con la sostituzione $y = x^2$ (lecita, $y = 0$ per $x = 0$).
> - $\cos x = 1 - \frac{x^2}2 + \frac{x^4}{24} + o(x^4)$.
> - Numeratore: $1 + x^2 + \frac12x^4 - 1 + \frac{x^2}2 - \frac{x^4}{24} - \frac32x^2 + o(x^4) = \left(\frac12 - \frac1{24}\right)x^4 + o(x^4) = \frac{11}{24}x^4 + o(x^4)$.
> - Il limite è $\frac{11}{24}$.

### Esercizio 2 (7 punti)

Per $x \to 0$ determinare l'ordine di infinitesimo e la parte principale di
$$
f(x) = \log(1 + \sin x) - x + \frac{x^2}2.
$$

> [!example]- Soluzione
> Si usa lo sviluppo di $\log(1+y)$ con $y = \sin x = x - \frac{x^3}6 + o(x^3)$.
> - $y^2 = x^2 + o(x^3)$ e $y^3 = x^3 + o(x^3)$.
> - $\log(1 + \sin x) = x - \frac{x^3}6 - \frac12x^2 + \frac13x^3 + o(x^3) = x - \frac12x^2 + \frac16x^3 + o(x^3)$.
> - $f(x) = \frac16x^3 + o(x^3)$.
> - Quindi $\lim_{x \to 0}\frac{f(x)}{x^3} = \frac16 \neq 0$: $f$ è un infinitesimo di ordine $3$ rispetto a $x$, con parte principale $\frac{x^3}6$ (definizione della slide 8: stessa velocità, limite finito non nullo).

### Esercizio 3 (7 punti)

Calcolare il polinomio di Taylor di ordine $3$ di $f(x) = \sqrt x$ di centro $x_0 = 4$.

> [!example]- Soluzione
> - $f(4) = 2$.
> - $f'(x) = \frac1{2\sqrt x}$, $f'(4) = \frac14$.
> - $f''(x) = -\frac1{4x^{3/2}}$, $f''(4) = -\frac1{32}$.
> - $f'''(x) = \frac3{8x^{5/2}}$, $f'''(4) = \frac3{256}$.
> - Coefficienti $\frac{f^{(k)}(4)}{k!}$: $2,\ \frac14,\ -\frac1{64},\ \frac{3}{256\cdot6} = \frac1{512}$.
> - $T_3(x) = 2 + \frac14(x-4) - \frac1{64}(x-4)^2 + \frac1{512}(x-4)^3$.

### Esercizio 4 (7 punti)

Calcolare
$$
\lim_{x \to +\infty}x^3\left(\arctan\frac1x - \sin\frac1x\right).
$$

> [!example]- Soluzione
> Si pone $y = \frac1x$, con $y \to 0^+$: il limite diventa $\lim_{y \to 0^+}\frac{\arctan y - \sin y}{y^3}$.
> - $\arctan y = y - \frac{y^3}3 + o(y^3)$.
> - $\sin y = y - \frac{y^3}6 + o(y^3)$.
> - $\arctan y - \sin y = \left(-\frac13 + \frac16\right)y^3 + o(y^3) = -\frac16y^3 + o(y^3)$.
> - Il limite è $-\frac16$.

## Lasciati per casa dal prof

### Limite (1) della slide 40

Calcolare $\displaystyle\lim_{x \to 0}\frac{\sin x - xe^x + x^2\cos x}{x^3}$.

> [!example]- Soluzione
> - $\sin x = x - \frac{x^3}6 + o(x^3)$.
> - $xe^x = x + x^2 + \frac{x^3}2 + o(x^3)$.
> - $x^2\cos x = x^2 + o(x^3)$.
> - Numeratore: $x - \frac{x^3}6 - x - x^2 - \frac{x^3}2 + x^2 + o(x^3) = -\frac23x^3 + o(x^3)$.
> - Il limite è $-\frac23$.

### Limite (6) della slide 40

Calcolare $\displaystyle\lim_{n \to +\infty}\left[n^6\log\left(\frac{3n^2 + n^5}{n^5}\right) - 3n^3\right]$.

> [!example]- Soluzione
> - $\frac{3n^2 + n^5}{n^5} = 1 + \frac3{n^3}$; con $y = \frac1{n^3} \to 0$: $\log(1 + 3y) = 3y - \frac92y^2 + o(y^2)$.
> - $n^6\log\left(1 + \frac3{n^3}\right) = n^6\left(\frac3{n^3} - \frac92\cdot\frac1{n^6} + o\left(\frac1{n^6}\right)\right) = 3n^3 - \frac92 + o(1)$.
> - Sottraendo $3n^3$ resta $-\frac92 + o(1)$: il limite è $-\frac92$.

### Polinomio di Taylor di 1/(1+e^x) (slide 23)

Calcolare il polinomio di MacLaurin di ordine $3$ di $f(x) = \frac1{1+e^x}$.

> [!example]- Soluzione
> - $e^x = 1 + x + \frac{x^2}2 + \frac{x^3}6 + o(x^3)$, quindi $1 + e^x = 2\left(1 + \frac x2 + \frac{x^2}4 + \frac{x^3}{12} + o(x^3)\right)$.
> - Con $t = \frac x2 + \frac{x^2}4 + \frac{x^3}{12}$: $\frac1{1+t} = 1 - t + t^2 - t^3 + o(x^3)$.
> - $t^2 = \frac{x^2}4 + \frac{x^3}4 + o(x^3)$ e $t^3 = \frac{x^3}8 + o(x^3)$.
> - $\frac1{1+t} = 1 - \frac x2 - \frac{x^2}4 - \frac{x^3}{12} + \frac{x^2}4 + \frac{x^3}4 - \frac{x^3}8 + o(x^3) = 1 - \frac x2 + 0\cdot x^2 + \frac1{24}x^3 + o(x^3)$.
> - Dividendo per $2$: $T_3(x) = \frac12 - \frac x4 + \frac1{48}x^3$.
