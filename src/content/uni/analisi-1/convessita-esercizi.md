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

**C4 (libro, p. 199).** Sia $f(x) = x^{-1/2}$ su $(0,+\infty)$. Allora:

- a) $f$ è concava, perché è decrescente
- b) $f$ è convessa, perché $\alpha(\alpha-1) > 0$ con $\alpha = -\frac12$
- c) $f$ è concava, perché $0 < \alpha < 1$ in valore assoluto
- d) $f$ non è né convessa né concava

> [!example]- Soluzione
> **b**. $f''(x) = \alpha(\alpha-1)x^{\alpha-2}$ con $\alpha = -\frac12$ dà $f''(x) = \frac34 x^{-5/2} > 0$ su $(0,+\infty)$. La a) confonde monotonia e concavità: $\frac1x$ è decrescente e convessa. La c) applica la regola $0 < \alpha < 1$ a un esponente che non sta in quell'intervallo.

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

## Dal libro

**E5 (7 punti, libro, es. 106, p. 226).** Siano $f, g : \mathbb{R} \to \mathbb{R}$ derivabili due volte, $f$ convessa e $g$ concava.
a) Mostrare che $h = f - g$ è convessa (2 punti).
b) Supporre che $f$ e $g$ abbiano tre punti di intersezione $x_1 < x_2 < x_3$. Mostrare che $h = 0$ su tutto $[x_1, x_3]$ (4 punti).
c) Il libro chiede di provare che $f$ e $g$ non hanno più di due intersezioni: è vero come scritto? (1 punto).

> [!tip]- Indizio
> Per a) $-g$ è convessa e la somma di funzioni convesse è convessa (si sommano le disuguaglianze delle corde). Per b) usa la disuguaglianza con $\lambda$ sui tre punti, prima con $x_2$ tra $x_1$ e $x_3$, poi con un punto $t$ tra $x_1$ e $x_2$ e con $x_2$ tra $t$ e $x_3$.

> [!example]- Soluzione
> a) $g$ concava significa $-g$ convessa. La convessità è una disuguaglianza lineare sulle corde: se $f(\lambda x + (1-\lambda)y) \le \lambda f(x) + (1-\lambda)f(y)$ e lo stesso vale per $-g$, sommando si ottiene la stessa disuguaglianza per $h = f + (-g)$. Quindi $h$ è convessa, e $h(x_i) = 0$ nei tre punti.
>
> b) Per $t \in (x_1, x_2)$ si scrive $t$ come combinazione di $x_1$ e $x_2$, con $\lambda \in (0,1)$: $h(t) \le \lambda h(x_1) + (1-\lambda)h(x_2) = 0$, quindi $h(t) \le 0$. D'altra parte $x_2$ sta tra $t$ e $x_3$: $x_2 = \mu t + (1-\mu)x_3$ con $\mu \in (0,1)$, e $0 = h(x_2) \le \mu h(t) + (1-\mu)h(x_3) = \mu h(t)$, quindi $h(t) \ge 0$. Insieme: $h(t) = 0$ su $(x_1, x_2)$. Lo stesso argomento a specchio dà $h = 0$ su $(x_2, x_3)$. Dunque $f = g$ su tutto $[x_1, x_3]$.
>
> c) No, non come scritto. Sia $f(x) = 0$ per $\vert x\vert \le 1$ e $f(x) = (\vert x\vert - 1)^3$ per $\vert x\vert > 1$, e sia $g = 0$. La funzione $f$ è derivabile due volte (le derivate seconde $6(\vert x\vert-1)$ e $0$ valgono entrambe $0$ in $x = \pm1$) e $f'' \ge 0$, quindi è convessa; $g$ è concava. Eppure hanno infiniti punti in comune, tutto $[-1,1]$. L'enunciato giusto: o $f$ e $g$ coincidono su un intervallo, oppure hanno al più due intersezioni. Con $f$ strettamente convessa o $g$ strettamente concava il caso dell'intervallo è escluso, e le intersezioni sono al più due. (Verificato da me, non dal libro: il testo dà l'enunciato senza la precisazione.)

**E6 (4 punti, libro, p. 195-196).** Calcolare il raggio di curvatura del grafico:
a) di $y = x^2$ in $x = 0$ e in $x = 1$ (2 punti);
b) di $y = e^x$ in $x = 0$ (2 punti).

> [!tip]- Indizio
> La formula è $\frac1R = \frac{\vert f''\vert}{(1 + f'^2)^{3/2}}$: calcola $f'$ e $f''$ nel punto e sostituisci.

> [!example]- Soluzione
> a) $f' = 2x$, $f'' = 2$. In $x = 0$: $\frac1R = \frac{2}{1^{3/2}} = 2$, quindi $R = \frac12$. In $x = 1$: $f'(1) = 2$, $1 + f'^2 = 5$, $\frac1R = \frac{2}{5^{3/2}} \approx 0.179$ e $R = \frac{5\sqrt5}{2} \approx 5.59$. La curvatura è massima nel vertice.
>
> b) $f'(0) = f''(0) = 1$, quindi $\frac1R = \frac{1}{2^{3/2}} = \frac{\sqrt2}{4}$ e $R = 2\sqrt2 \approx 2.83$.

**E7 (4 punti, libro, p. 199-200).** Usare il triangolo tra corda e tangenti per $f(x) = e^x$ sull'intervallo $[0,1]$.
a) Scrivere le due tangenti agli estremi e la corda (2 punti).
b) Ricavarne una stima di $e^{1/2}$ dall'alto e dal basso (2 punti).

> [!tip]- Indizio
> Una funzione convessa derivabile sta sopra ogni tangente e sotto ogni corda.

> [!example]- Soluzione
> a) Tangente in $0$: $y = 1 + x$ (perché $f(0) = f'(0) = 1$). Tangente in $1$: $y = e + e(x-1) = ex$. Corda tra $(0,1)$ e $(1,e)$: $y = 1 + (e-1)x$.
>
> b) $e^x$ è convessa, quindi per $x \in [0,1]$ vale $\max\{1+x,\ ex\} \le e^x \le 1 + (e-1)x$. In $x = \frac12$: $\max\{1.5,\ 1.359\} = 1.5 \le e^{1/2} \le 1 + \frac{e-1}{2} \approx 1.859$. Il valore vero è $1.6487$. La stima è grossolana ma non richiede nessun polinomio di Taylor.

**E8 (4 punti, libro, p. 201).** Sia $f(x) = e^{-x^2}$.
a) Studiare convessità e concavità, e trovare i flessi (3 punti).
b) Scrivere la pendenza delle tangenti nei flessi (1 punto).

> [!example]- Soluzione
> a) $f'(x) = -2xe^{-x^2}$ e $f''(x) = -2e^{-x^2} + 4x^2e^{-x^2} = e^{-x^2}(4x^2 - 2)$. Il fattore $e^{-x^2}$ è sempre positivo, quindi il segno di $f''$ è quello di $4x^2 - 2$: positivo per $\vert x\vert > \frac1{\sqrt2}$, negativo per $\vert x\vert < \frac1{\sqrt2}$. La funzione è convessa su $\left(-\infty, -\frac1{\sqrt2}\right]$ e su $\left[\frac1{\sqrt2}, +\infty\right)$, concava su $\left[-\frac1{\sqrt2}, \frac1{\sqrt2}\right]$. Il segno cambia in $x = \pm\frac1{\sqrt2}$: sono due flessi.
>
> b) $f'\!\left(\frac1{\sqrt2}\right) = -\frac{2}{\sqrt2}e^{-1/2} = -\sqrt{\frac2e} \approx -0.858$, e per simmetria $f'\!\left(-\frac1{\sqrt2}\right) = +\sqrt{\frac2e}$.
