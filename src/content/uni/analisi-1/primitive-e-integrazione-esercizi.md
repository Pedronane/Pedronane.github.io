---
title: Primitive e integrazione (esercizi)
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

Esercizi tipo esame di [Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/). Testo in chiaro, soluzione chiusa: prima provaci da solo.

## Crocette (stile parte 1)

**C1.** Siano $G_1$ e $G_2$ due primitive di $f$ su un intervallo $I$. Allora:

- a) $G_1 + G_2$ è una primitiva di $f$
- b) $G_1 - G_2$ è una funzione costante
- c) $\frac{G_1}{G_2}$ è una funzione costante
- d) $G_1 = G_2$

> [!example]- Soluzione
> **b**. $(G_1 - G_2)' = f - f = 0$ su un intervallo, quindi la differenza è costante (slide 35). La a) è falsa: $(G_1 + G_2)' = 2f$. La d) è falsa: $x^2$ e $x^2 + 1$ sono entrambe primitive di $2x$. La c) è falsa: $\frac{x^2}{x^2+1}$ non è costante.

**C2.** $\int_{-2}^2 (x^3 + x^2)\,dx$ vale:

- a) $0$
- b) $\frac{16}{3}$
- c) $\frac{40}{3}$
- d) $\frac{8}{3}$

> [!example]- Soluzione
> **b**. $x^3$ è dispari e il suo integrale su $[-2, 2]$ è $0$; $x^2$ è pari e dà $2\int_0^2 x^2\,dx = 2\cdot\frac83 = \frac{16}{3}$ (slide 52). La a) tratta anche $x^2$ come dispari. La c) tratta tutto come pari, $2\int_0^2(x^3 + x^2)\,dx = 2\left(4 + \frac83\right) = \frac{40}{3}$. La d) dimentica il fattore $2$ del pari.

**C3.** $\int_0^2 xe^{x^2}\,dx$ vale:

- a) $\frac{e^2 - 1}{2}$
- b) $e^4 - 1$
- c) $\frac{e^4 - 1}{2}$
- d) $\frac{e^4 - 1}{4}$

> [!example]- Soluzione
> **c**. Con $t = x^2$ si ha $dt = 2x\,dx$, quindi $\int_0^2 xe^{x^2}\,dx = \frac12\int_0^4 e^t\,dt = \frac{e^4 - 1}{2}$, perché gli estremi diventano $\varphi(0) = 0$ e $\varphi(2) = 4$ (slide 48). La a) tiene gli estremi in $x$, la b) dimentica il fattore $\frac12$, la d) lo scambia con $\frac14$.

## Esercizi

**E1 (7 punti).** Calcolare gli integrali indefiniti.

- a) $\int e^{5x}\,dx$ (1 punto)
- b) $\int \frac{x}{x^2 + 4}\,dx$ (1 punto)
- c) $\int \cos x\,\sin^3 x\,dx$ (1 punto)
- d) $\int \frac{1}{1 + 9x^2}\,dx$ (1 punto)
- e) $\int x^3\sqrt{2x^2 + 1}\,dx$ (3 punti)

> [!example]- Soluzione
> a) $\varphi = 5x$: $\frac15\int 5e^{5x}\,dx = \frac15 e^{5x} + c$.
>
> b) Il numeratore è la derivata di $x^2 + 4$ a meno del fattore $2$: $\frac12\int\frac{2x}{x^2+4}\,dx = \frac12\log(x^2 + 4) + c$ (il modulo non serve, $x^2 + 4 > 0$).
>
> c) $\varphi = \sin x$, $\alpha = 3$: $\frac{\sin^4 x}{4} + c$.
>
> d) $\varphi = 3x$, $\varphi' = 3$, $\frac{1}{1+9x^2} = \frac{1}{1+\varphi^2}$: $\frac13\int\frac{3}{1+(3x)^2}\,dx = \frac13\arctan(3x) + c$.
>
> e) Con $t = 2x^2 + 1$ si ha $x^2 = \frac{t-1}{2}$ e $x\,dx = \frac{dt}{4}$. Allora $x^3\sqrt{2x^2+1}\,dx = x^2\cdot\sqrt{t}\cdot x\,dx = \frac{t-1}{2}\sqrt{t}\,\frac{dt}{4}$. L'integrale è $\frac18\int (t^{3/2} - t^{1/2})\,dt = \frac18\left(\frac25 t^{5/2} - \frac23 t^{3/2}\right) + c = \frac{t^{5/2}}{20} - \frac{t^{3/2}}{12} + c$, cioè $\frac{(2x^2+1)^{5/2}}{20} - \frac{(2x^2+1)^{3/2}}{12} + c$. È la versione con $x^3$ stampata sulla slide 47 (il prof risolve quella con $x$).

**E2 (7 punti).** Integrali definiti.

- a) Calcolare $\int_{-1}^3 |x^2 - 2x|\,dx$ (4 punti).
- b) Sia $f(x) = x^2$ per $x < 1$ e $f(x) = 2$ per $x \ge 1$. Calcolare $\int_0^3 f(x)\,dx$ e dire se $f$ ha una primitiva su $[0, 3]$ (3 punti).

> [!example]- Soluzione
> a) $x^2 - 2x = x(x-2)$ è positiva per $x < 0$ e per $x > 2$, negativa in $(0, 2)$. Una primitiva è $G(x) = \frac{x^3}{3} - x^2$, con $G(-1) = -\frac43$, $G(0) = 0$, $G(2) = -\frac43$, $G(3) = 0$.
> $\int_{-1}^3 |x^2 - 2x|\,dx = (G(0) - G(-1)) - (G(2) - G(0)) + (G(3) - G(2)) = \frac43 + \frac43 + \frac43 = 4$.
>
> b) Si spezza in $1$: $\int_0^1 x^2\,dx + \int_1^3 2\,dx = \frac13 + 4 = \frac{13}{3}$. In $x = 1$ il limite da sinistra è $1$ e da destra è $2$: $f$ ha un salto, quindi non ha una primitiva su $[0, 3]$ (slide 34 e 40). È integrabile perché continua a tratti.

**E3 (7 punti).** Integrazione per parti.

- a) $\int xe^x\,dx$ (2 punti)
- b) $\int \log x\,dx$ (2 punti)
- c) $\int x^2 e^x\,dx$ (3 punti)

> [!example]- Soluzione
> a) $f = x$, $g' = e^x$: $xe^x - \int e^x\,dx = (x - 1)e^x + c$.
>
> b) Si scrive $\log x = \log x\cdot 1$ con $f = \log x$ e $g' = 1$, quindi $f' = \frac1x$ e $g = x$: $x\log x - \int x\cdot\frac1x\,dx = x\log x - x + c$ (per $x > 0$).
>
> c) $f = x^2$, $g' = e^x$: $x^2e^x - \int 2xe^x\,dx$. Il secondo integrale è il doppio di quello del punto a): $x^2e^x - 2(x - 1)e^x + c = (x^2 - 2x + 2)e^x + c$. Il grado del polinomio scende a ogni passo.

**E4 (7 punti).** Sia $f(x) = |x|$ su $\mathbb{R}$.

- a) Trovare la primitiva $G$ di $f$ con $G(0) = 1$ e verificare che $G' = f$ anche in $0$ (3 punti).
- b) Dire se $g(x) = 0$ per $x < 0$ e $g(x) = 2$ per $x \ge 0$ ha una primitiva su $\mathbb{R}$ (2 punti).
- c) Calcolare $\int_{-2}^3 |x|\,dx$ con la formula fondamentale (2 punti).

> [!example]- Soluzione
> a) Per $x \ge 0$ una primitiva è $\frac{x^2}{2}$, per $x < 0$ è $-\frac{x^2}{2}$: insieme $\frac{x|x|}{2}$. Tutte le primitive sono $\frac{x|x|}{2} + c$ e $G(0) = c = 1$, quindi $G(x) = \frac{x|x|}{2} + 1$. In $0$ il rapporto incrementale è $\frac{h|h|/2}{h} = \frac{|h|}{2} \to 0 = f(0)$, quindi $G'(0) = 0$.
>
> b) No. Sarebbe $G = c_1$ su $(-\infty, 0)$ e $G = 2x + c_2$ su $(0, +\infty)$, con $c_1 = c_2$ per la continuità. Allora $G'(0^-) = 0$ e $G'(0^+) = 2$: $G$ non è derivabile in $0$ (slide 34).
>
> c) $G(x) = \frac{x|x|}{2}$: $G(3) - G(-2) = \frac92 - \left(-\frac42\right) = \frac92 + 2 = \frac{13}{2}$.

## Per casa del prof

**P1 (slide 41).** Con $f(x) = -\alpha x^2 + \beta$, $\alpha, \beta > 0$, calcolare l'area del segmento di parabola e confrontarla con il triangolo inscritto.

> [!example]- Soluzione
> Con $a = \sqrt{\beta/\alpha}$: $\int_{-a}^a (-\alpha x^2 + \beta)\,dx = 2\left(-\frac\alpha3 a^3 + \beta a\right) = 2\left(-\frac{\beta a}{3} + \beta a\right) = \frac43\beta a$, perché $\alpha a^2 = \beta$. Il triangolo con base $2a$ e altezza $\beta$ ha area $\beta a$. Il rapporto è $\frac43$.

**P2 (slide 48).** Calcolare $\int_0^1 \frac{1}{e^x + e^{-x}}\,dx$ con $\varphi(x) = e^x$.

> [!example]- Soluzione
> $\frac{1}{e^x + e^{-x}} = \frac{e^x}{e^{2x} + 1}$, quindi con $t = e^x$, $dt = e^x\,dx$ e gli estremi $\varphi(0) = 1$, $\varphi(1) = e$: $\int_1^e \frac{dt}{1 + t^2} = \arctan e - \frac\pi4 \approx 0{,}433$. Il prof sulla pagina scrive $\frac\pi2$ al posto di $\frac\pi4$ (errore di conto).
