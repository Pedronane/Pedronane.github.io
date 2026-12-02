---
title: Convessità (esercizi)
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

Esercizi tipo esame di [Convessità](/uni/analisi-1/convessita/). Testo in chiaro, soluzione chiusa: prima provaci da solo.

## Crocette (stile parte 1)

**C1.** Sia $f(x) = x^4$ su $\mathbb{R}$. Allora:

- a) $0$ è un punto di flesso, perché $f''(0) = 0$
- b) $f$ è strettamente convessa su $\mathbb{R}$ e $f''(0) = 0$
- c) $f$ è convessa ma non strettamente, perché $f''(0) = 0$
- d) $f$ è concava su $(-\infty, 0)$ e convessa su $(0, +\infty)$

> [!example]- Soluzione
> **b**. $f'(x) = 4x^3$ è strettamente crescente, quindi $f$ è strettamente convessa (slide 64). Che $f''(0) = 0$ non contraddice nulla: $f'' > 0$ implica la stretta convessità ma non viceversa (slide 65). La a) usa $f''(0) = 0$ come se fosse sufficiente per il flesso, mentre è solo necessaria (slide 68). La d) è falsa perché $f''(x) = 12x^2 \ge 0$ ovunque.

**C2.** Sia $f(x) = x\vert x\vert$. Nel punto $x_0 = 0$:

- a) $f$ non è derivabile, quindi $0$ non può essere un flesso
- b) $0$ è un flesso e $f''(0) = 0$
- c) $0$ è un flesso, ma $f''(0)$ non esiste
- d) $f$ è convessa su $\mathbb{R}$

> [!example]- Soluzione
> **c**. $f(x) = x^2$ per $x \ge 0$ e $-x^2$ per $x < 0$, con $f'(x) = 2\vert x\vert$: $f$ è derivabile in $0$ con $f'(0) = 0$, quindi la definizione di flesso si può applicare. Per $x < 0$ si ha $f'' = -2$ (concava) e per $x > 0$ si ha $f'' = 2$ (convessa), quindi il segno cambia. Ma $f'(x) = 2\vert x\vert$ ha un punto angoloso in $0$, per cui $f''(0)$ non esiste. La d) è falsa: $f'$ decresce su $(-\infty, 0)$, quindi non è monotona crescente su $\mathbb{R}$.

**C3.** Sia $f(x) = \vert x\vert^3$. Allora:

- a) $f \in C^3(\mathbb{R})$
- b) $f \in C^2(\mathbb{R})$ ma $f'''(0)$ non esiste
- c) $f$ è derivabile in $0$ ma $f''(0)$ non esiste
- d) $f \in C^1(\mathbb{R})$ e $f'$ non è derivabile in $0$

> [!example]- Soluzione
> **b**. È l'esempio $\vert x^3\vert$ del prof. $f'(x) = 3x\vert x\vert$ e $f''(x) = 6\vert x\vert$, entrambe continue con $f'(0) = f''(0) = 0$ (rapporti incrementali $h\vert h\vert$ e $3\vert h\vert$, che tendono a $0$). $f'''(x) = 6\,\mathrm{sgn}(x)$ per $x \neq 0$, e il rapporto incrementale di $f''$ in $0$ è $\frac{6\vert h\vert}{h} = \pm 6$: nessun limite. La c) è falsa perché $f''(0)$ esiste ed è $0$.

## Esercizi

**E1 (7 punti).** Sia $f(x) = x e^{-x}$.
a) Calcolare i limiti per $x \to \pm\infty$ (1 punto).
b) Studiare la monotonia e trovare gli estremi (2 punti).
c) Studiare convessità e concavità e trovare i flessi (3 punti).
d) Scrivere la retta tangente nel flesso (1 punto).

> [!example]- Soluzione
> a) Per $x \to +\infty$, $xe^{-x} = \frac{x}{e^x} \to 0$ (l'esponenziale batte la potenza). Per $x \to -\infty$, $x \to -\infty$ e $e^{-x} \to +\infty$, quindi $f \to -\infty$.
>
> b) $f'(x) = e^{-x} - xe^{-x} = (1 - x)e^{-x}$. Il segno è quello di $1 - x$: $f$ cresce su $(-\infty, 1]$ e decresce su $[1, +\infty)$. In $x = 1$ c'è un massimo, con $f(1) = \frac1e$.
>
> c) $f''(x) = -e^{-x} - (1-x)e^{-x} = (x - 2)e^{-x}$. Il segno è quello di $x - 2$: $f'' < 0$ su $(-\infty, 2)$, quindi $f$ concava; $f'' > 0$ su $(2, +\infty)$, quindi convessa. Il segno cambia in $x = 2$: flesso, e infatti $f''(2) = 0$ come richiede la condizione necessaria.
>
> d) $f(2) = \frac{2}{e^2}$ e $f'(2) = -\frac{1}{e^2}$. La tangente è $y = \frac{2}{e^2} - \frac{1}{e^2}(x - 2) = \frac{4 - x}{e^2}$.

**E2 (7 punti).** Usare la convessità per dimostrare disuguaglianze.
a) Mostrare che $g(x) = x\log x$ è convessa su $(0, +\infty)$ e che $x\log x \ge x - 1$ per ogni $x > 0$ (3 punti).
b) Dedurne che $\log x \ge 1 - \frac1x$ per ogni $x > 0$ (1 punto).
c) Mostrare che $\sqrt{x} \le 1 + \frac x4$ per ogni $x \ge 0$ e dedurne una maggiorazione di $\sqrt5$ (3 punti).

> [!example]- Soluzione
> a) $g'(x) = \log x + 1$ e $g''(x) = \frac1x > 0$ su $(0, +\infty)$: $g$ è convessa (strettamente) per il teorema della slide 65. Il grafico sta sopra la tangente in ogni punto (slide 64). In $x_0 = 1$: $g(1) = 0$ e $g'(1) = 1$, quindi la tangente è $y = x - 1$ e $x\log x \ge x - 1$.
>
> b) Si divide per $x > 0$ (il verso non cambia): $\log x \ge 1 - \frac1x$.
>
> c) Per $x > 0$, $h(x) = \sqrt{x}$ ha $h''(x) = -\frac{1}{4x^{3/2}} < 0$, quindi è concava e il grafico sta sotto la tangente. In $x_0 = 4$: $h(4) = 2$ e $h'(4) = \frac14$, quindi la tangente è $y = 2 + \frac{x - 4}{4} = 1 + \frac x4$ e $\sqrt{x} \le 1 + \frac x4$. In $x = 0$ si ha $0 \le 1$, vero direttamente. Con $x = 5$: $\sqrt5 \le 1 + \frac54 = \frac94 = 2{,}25$ (il valore vero è circa $2{,}236$).

**E3 (7 punti).** Sia $f(x) = x^{2/3}(x - 5)$, definita su $\mathbb{R}$ (si intende $x^{2/3} = \sqrt[3]{x^2}$).
a) Calcolare $f'$ per $x \neq 0$ e i limiti di $f'$ per $x \to 0^\pm$ (2 punti).
b) Calcolare $f''$ per $x \neq 0$ e studiarne il segno (2 punti).
c) Determinare i flessi e spiegare perché $x = 0$ non lo è (2 punti).
d) La funzione è convessa su $(-1, +\infty)$? (1 punto).

> [!example]- Soluzione
> a) $f(x) = x^{5/3} - 5x^{2/3}$, quindi per $x \neq 0$: $f'(x) = \frac53 x^{2/3} - \frac{10}{3}x^{-1/3} = \frac{5(x - 2)}{3\sqrt[3]{x}}$. Per $x \to 0^+$ il numeratore va a $-10$ e $\sqrt[3]{x} \to 0^+$: $f' \to -\infty$. Per $x \to 0^-$, $\sqrt[3]{x} \to 0^-$: $f' \to +\infty$. Lo stesso valgono i rapporti incrementali: $\frac{f(h)}{h} = h^{-1/3}(h - 5)$ va a $-\infty$ da destra e a $+\infty$ da sinistra.
>
> b) $f''(x) = \frac{10}{9}x^{-1/3} + \frac{10}{9}x^{-4/3} = \frac{10(x + 1)}{9\sqrt[3]{x^4}}$. Poiché $\sqrt[3]{x^4} > 0$ per $x \neq 0$, il segno è quello di $x + 1$: $f'' < 0$ su $(-\infty, -1)$ (concava), $f'' > 0$ su $(-1, 0)$ e su $(0, +\infty)$ (convessa).
>
> c) In $x = -1$: $f''(-1) = 0$ e il segno cambia, quindi è un flesso. Con $f(-1) = -6$ e $f'(-1) = 5$ la tangente è $y = -6 + 5(x + 1) = 5x - 1$. In $x = 0$ la funzione è convessa da entrambi i lati, quindi non c'è cambio di convessità. In più $f'$ non esiste e $f' \to +\infty$ da sinistra e $-\infty$ da destra: non è nemmeno la situazione "derivabile oppure $f'(x_0) = \pm\infty$" richiesta dalla definizione di flesso. È una cuspide (massimo relativo, con $f(0) = 0$ e $f < 0$ vicino).
>
> d) No. Anche se $f'' > 0$ su $(-1, 0)$ e su $(0, +\infty)$, $f'$ vale $+\infty$ a sinistra di $0$ e $-\infty$ a destra: non è monotona crescente su $(-1, +\infty)$. Del resto $f$ non è nemmeno derivabile in $0$. Non si può concludere convessità su un intervallo dal solo segno di $f''$ lontano dal punto in cui $f$ non è derivabile.

**E4 (7 punti).** Sia $f(x) = x^3 + ax^2 + bx$ con $a, b \in \mathbb{R}$.
a) Determinare $a, b$ in modo che $x_0 = 1$ sia un punto di flesso con tangente orizzontale (3 punti).
b) Verificare che con quei valori $1$ è davvero un flesso (2 punti).
c) Perché $f''(1) = 0$ da sola non basterebbe? Fare un esempio (2 punti).

> [!example]- Soluzione
> a) Per il teorema della slide 68, in un flesso con $f''$ definita deve valere $f''(1) = 0$. $f''(x) = 6x + 2a$, quindi $6 + 2a = 0$ e $a = -3$. La tangente orizzontale chiede $f'(1) = 0$: $f'(x) = 3x^2 + 2ax + b$, quindi $3 - 6 + b = 0$ e $b = 3$.
>
> b) Con $a = -3$ e $b = 3$: $f(x) = x^3 - 3x^2 + 3x = (x-1)^3 + 1$ e $f''(x) = 6(x - 1)$, negativa per $x < 1$ (concava) e positiva per $x > 1$ (convessa). Il segno cambia, quindi $1$ è un flesso, con tangente $y = 1$. Inoltre $f'(x) = 3(x-1)^2 \ge 0$: $f$ è crescente e non ha estremi.
>
> c) La condizione $f''(x_0) = 0$ è solo necessaria. Esempio: $g(x) = (x - 1)^4$ ha $g''(x) = 12(x-1)^2$, che vale $0$ in $x = 1$ ma resta $\ge 0$ ai due lati: $g$ è convessa su $\mathbb{R}$ e $1$ non è un flesso (è un minimo).
