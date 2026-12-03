---
title: Simulazione scritto 8
materia: analisi-1
materiaNome: Analisi Matematica 1
materiaBreve: Analisi 1
cfu: 12
hub: false
tipo: simulazione
stato: completa
data: 2026-12-03
lezioni: []
ordine: 999
durata: 150
---

Ottava simulazione dello scritto integrale di [Analisi Matematica 1](/uni/analisi-1/). Ha la forma della prova vera: 8 crocette e 4 esercizi da 5 punti, totale 32. Le crocette sono quasi tutte a enunciato, con ipotesi tolte e controesempi nelle opzioni. Fra gli esercizi ci sono serie con parametro, lo studio di una funzione trigonometrica su un intervallo aperto, un integrale generalizzato con un integrale da calcolare, e una funzione integrale con estremo variabile. Tutte le domande sono nuove, costruite sui tipi dei temi 2019-2026.

> [!info] Regole
> - **150 minuti**, niente calcolatrice, formulario A4 ammesso. Fai partire il cronometro e non guardare la correzione prima della fine.
> - **Test**: ogni risposta corretta vale $1{,}5$ punti, ogni risposta non data vale $0$ punti, ogni risposta sbagliata vale $-0{,}5$ punti. Il test è superato con almeno $5$ punti su $12$.
> - **Esercizi con svolgimento**: 4 esercizi da $5$ punti, massimo $20$ punti. Nella prova vera la parte aperta si corregge solo se il test arriva a $5$ punti.
> - Totale $32$. La griglia dei punti parziali in fondo è una stima fatta per questa simulazione, non quella del prof.

## Testo

### Parte 1 · crocette

### Domanda 1

Siano $(a_n)$ e $(b_n)$ successioni reali. Quale delle seguenti affermazioni è vera?

- a) se $0 < a_n \le b_n$ per ogni $n$ e $\sum a_n$ converge, allora $\sum b_n$ converge
- b) se $a_n \sim b_n$ per $n \to \infty$ e $\sum a_n$ converge, allora $\sum b_n$ converge
- c) se $\sum \vert a_n\vert$ converge, allora $\sum a_n$ converge
- d) se $a_n \to 0$, allora $\sum (-1)^n a_n$ converge

### Domanda 2

L'insieme delle soluzioni complesse dell'equazione $z^2 = \bar z^2$ è:

- a) l'asse reale
- b) l'unione dell'asse reale e dell'asse immaginario
- c) una circonferenza di centro l'origine
- d) il solo punto $z = 0$

### Domanda 3

Sia $f : [0, +\infty) \to \mathbb{R}$ continua con $f(0) = 1$ e $\displaystyle\lim_{x \to +\infty} f(x) = 0$. Quale delle seguenti affermazioni è vera?

- a) $f$ si annulla in almeno un punto
- b) $f$ ammette minimo
- c) $f$ è decrescente
- d) $f$ ammette massimo

### Domanda 4

Quale delle seguenti affermazioni è vera?

- a) se $f$ è derivabile in $\mathbb{R}$ e $f'(x) \ne 0$ per ogni $x$, allora $f$ è iniettiva
- b) se $f, g$ sono derivabili e $\displaystyle\lim_{x \to x_0} \frac{f'(x)}{g'(x)} = L$, allora $\displaystyle\lim_{x \to x_0} \frac{f(x)}{g(x)} = L$
- c) se $f$ è derivabile e strettamente crescente in $\mathbb{R}$, allora $f'(x) > 0$ per ogni $x$
- d) se $f, g \to +\infty$ per $x \to +\infty$ e $\displaystyle\lim_{x \to +\infty} \frac{f(x)}{g(x)} = L$, allora $\displaystyle\lim_{x \to +\infty} \frac{f'(x)}{g'(x)} = L$

### Domanda 5

Sia $f$ derivabile tre volte in $0$, con polinomio di Taylor di ordine $3$ centrato in $0$ dato da $T_3(x) = 1 + 2x - 3x^2 + 6x^3$. Quale delle seguenti affermazioni è vera?

- a) $f''(0) = -3$
- b) $f'''(0) = 6$
- c) $f'''(0) = 36$
- d) $0$ è un punto di minimo relativo per $f$

### Domanda 6

Quale delle seguenti funzioni è la soluzione del problema di Cauchy $\begin{cases} y'(t) + 2t\,y(t) = 4t \\ y(0) = 3 \end{cases}$ ?

- a) $y(t) = 2 + e^{-t^2}$
- b) $y(t) = 2 + e^{t^2}$
- c) $y(t) = 3e^{-t^2}$
- d) $y(t) = 2 + 3e^{-t^2}$

### Domanda 7

Sia $f : [0, +\infty) \to \mathbb{R}$ continua tale che $\displaystyle\int_0^{+\infty} f(t)\,dt$ converge. Quale delle seguenti affermazioni è vera?

- a) $f$ è limitata
- b) $\displaystyle\lim_{x \to +\infty} \int_x^{+\infty} f(t)\,dt = 0$
- c) $\displaystyle\lim_{x \to +\infty} f(x) = 0$
- d) $\displaystyle\int_0^{+\infty} \vert f(t)\vert\,dt$ converge

### Domanda 8

Quanto vale la somma della serie $\displaystyle\sum_{n=1}^{\infty} \left(\frac{1}{n(n+2)} + \frac{1}{2^n}\right)$?

- a) $2$
- b) $\dfrac52$
- c) $\dfrac{11}{4}$
- d) $\dfrac74$

### Parte 2 · esercizi

### Esercizio 1 · 5 punti

Determinare il carattere delle seguenti serie.

**(a)** (2 punti) $\displaystyle\sum_{n=1}^{\infty} \left(e^{1/n} - 1 - \frac1n\right)^{\alpha}$, al variare di $\alpha \in \mathbb{R}$.

**(b)** (1,5 punti) $\displaystyle\sum_{n=1}^{\infty} \frac{n^n}{3^n\, n!}$

**(c)** (1,5 punti) $\displaystyle\sum_{n=1}^{\infty} (-1)^n \frac{n^\alpha}{n^2 + 1}$, al variare di $\alpha \in \mathbb{R}$. Per ogni $\alpha$ dire se converge semplicemente e se converge assolutamente.

### Esercizio 2 · 5 punti

Si consideri la funzione
$$
f(x) = \tan x - 2x \qquad \text{per } x \in \left(-\frac\pi2, \frac\pi2\right).
$$
Studiare la simmetria, i limiti agli estremi del dominio e gli asintoti, la derivata, gli intervalli di monotonia e i punti di estremo relativo, la convessità e i flessi, l'immagine. Determinare infine il numero di soluzioni dell'equazione $f(x) = 0$.

### Esercizio 3 · 5 punti

**(a)** (3 punti) Determinare per quali $\alpha \in \mathbb{R}$ converge l'integrale generalizzato
$$
\int_1^{+\infty} \frac{\log x}{x^\alpha\sqrt{x^2 - 1}}\,dx.
$$

**(b)** (2 punti) Calcolare
$$
\int_0^1 \frac{3x + 1}{(x + 1)(x^2 + 1)}\,dx.
$$

### Esercizio 4 · 5 punti

Sia $g(t) = \dfrac{e^t - 1}{t}$ per $t \ne 0$ e $g(0) = 1$, e sia
$$
F(x) = \int_0^{x^2} g(t)\,dt.
$$

**(a)** (1 punto) Spiegare perché $F$ è definita e derivabile su $\mathbb{R}$ e calcolare $F'$.

**(b)** (1 punto) Studiare il segno di $F'$, la monotonia e gli estremi di $F$.

**(c)** (2 punti) Calcolare $\displaystyle\lim_{x \to 0} \frac{F(x)}{x^2}$ e $\displaystyle\lim_{x \to 0} \frac{F(x) - x^2}{x^4}$.

**(d)** (1 punto) Calcolare $\displaystyle\lim_{x \to +\infty} \frac{F(x)}{e^{x^2}}$.

## Correzione

### Parte 1

### Domanda 1

Siano $(a_n)$ e $(b_n)$ successioni reali. Quale delle seguenti affermazioni è vera?

- a) se $0 < a_n \le b_n$ per ogni $n$ e $\sum a_n$ converge, allora $\sum b_n$ converge
- b) se $a_n \sim b_n$ per $n \to \infty$ e $\sum a_n$ converge, allora $\sum b_n$ converge
- c) se $\sum \vert a_n\vert$ converge, allora $\sum a_n$ converge
- d) se $a_n \to 0$, allora $\sum (-1)^n a_n$ converge

> [!example]- Soluzione
> **c**. La convergenza assoluta implica la convergenza semplice: se $\sum \vert a_n\vert$ converge, anche $\sum (a_n + \vert a_n\vert)$ converge per confronto con $\sum 2\vert a_n\vert$, e $\sum a_n$ è la differenza di due serie convergenti.
> - a) il confronto va nell'altro verso: converge la serie più grande, non la più piccola. Con $a_n = \frac{1}{n^2}$ e $b_n = \frac1n$ vale $a_n \le b_n$, $\sum a_n$ converge e $\sum b_n$ diverge.
> - b) il confronto asintotico vale per termini di segno costante. Con $a_n = \frac{(-1)^n}{\sqrt n}$ e $b_n = \frac{(-1)^n}{\sqrt n} + \frac1n$ si ha $\frac{b_n}{a_n} \to 1$, ma $\sum a_n$ converge (Leibniz) e $\sum b_n$ diverge, perché somma di una serie convergente e di una divergente.
> - d) a Leibniz serve anche che $a_n$ sia decrescente. Con $a_{2k} = \frac{1}{\sqrt{2k}}$ e $a_{2k+1} = \frac{1}{2k+1}$ la serie $\sum (-1)^n a_n$ ha i termini pari che sommano a $+\infty$ e quelli dispari che sommano a $-\infty$ molto più lentamente: diverge.

### Domanda 2

L'insieme delle soluzioni complesse dell'equazione $z^2 = \bar z^2$ è:

- a) l'asse reale
- b) l'unione dell'asse reale e dell'asse immaginario
- c) una circonferenza di centro l'origine
- d) il solo punto $z = 0$

> [!example]- Soluzione
> **b**. Con $z = x + iy$ vale $z^2 - \bar z^2 = (z - \bar z)(z + \bar z) = (2iy)(2x) = 4ixy$, che si annulla se e solo se $x = 0$ o $y = 0$.
> - a) dimentica $x = 0$: per $z = i$ vale $z^2 = -1 = \bar z^2$.
> - c) per $z = 1 + i$ vale $z^2 = 2i$ e $\bar z^2 = -2i$, diversi; e $z = 1$ e $z = 2$ sono soluzioni con moduli diversi, quindi nessuna circonferenza con centro nell'origine le contiene tutte.
> - d) $z = 1$ è soluzione.

### Domanda 3

Sia $f : [0, +\infty) \to \mathbb{R}$ continua con $f(0) = 1$ e $\displaystyle\lim_{x \to +\infty} f(x) = 0$. Quale delle seguenti affermazioni è vera?

- a) $f$ si annulla in almeno un punto
- b) $f$ ammette minimo
- c) $f$ è decrescente
- d) $f$ ammette massimo

> [!example]- Soluzione
> **d**. Poiché $f \to 0 < 1$, esiste $R > 0$ con $f(x) < \frac12$ per $x > R$. Su $[0, R]$, intervallo chiuso e limitato, $f$ è continua e il teorema di Weierstrass dà un massimo $M \ge f(0) = 1$. Fuori da $[0, R]$ si ha $f < \frac12 < M$, quindi $M$ è il massimo su tutto $[0, +\infty)$.
> - a) e b) cadono con $f(x) = e^{-x}$: sempre positiva, con estremo inferiore $0$ non raggiunto.
> - c) cade con $f(x) = \frac{1 + x}{1 + x^3}$: $f(0) = 1$, $f \to 0$ e $f\left(\frac12\right) = \frac43 > f(0)$, quindi non è decrescente.

### Domanda 4

Quale delle seguenti affermazioni è vera?

- a) se $f$ è derivabile in $\mathbb{R}$ e $f'(x) \ne 0$ per ogni $x$, allora $f$ è iniettiva
- b) se $f, g$ sono derivabili e $\displaystyle\lim_{x \to x_0} \frac{f'(x)}{g'(x)} = L$, allora $\displaystyle\lim_{x \to x_0} \frac{f(x)}{g(x)} = L$
- c) se $f$ è derivabile e strettamente crescente in $\mathbb{R}$, allora $f'(x) > 0$ per ogni $x$
- d) se $f, g \to +\infty$ per $x \to +\infty$ e $\displaystyle\lim_{x \to +\infty} \frac{f(x)}{g(x)} = L$, allora $\displaystyle\lim_{x \to +\infty} \frac{f'(x)}{g'(x)} = L$

> [!example]- Soluzione
> **a**. Se per assurdo $f(x_1) = f(x_2)$ con $x_1 < x_2$, $f$ è continua in $[x_1, x_2]$ e derivabile in $(x_1, x_2)$. Per il teorema di Rolle esiste $c \in (x_1, x_2)$ con $f'(c) = 0$, contro l'ipotesi.
> - b) il teorema di De L'Hospital richiede una forma indeterminata, $\frac00$ o $\frac\infty\infty$. Con $f(x) = x + 1$, $g(x) = x + 2$ e $x_0 = 0$ vale $\frac{f'}{g'} = 1$ ma $\frac{f}{g} \to \frac12$.
> - c) è il viceversa del criterio di monotonia: $f(x) = x^3$ è strettamente crescente e $f'(0) = 0$.
> - d) De L'Hospital non si inverte: con $f(x) = x + \sin x$ e $g(x) = x$ vale $\frac fg \to 1$, ma $\frac{f'}{g'} = 1 + \cos x$ non ha limite.

### Domanda 5

Sia $f$ derivabile tre volte in $0$, con polinomio di Taylor di ordine $3$ centrato in $0$ dato da $T_3(x) = 1 + 2x - 3x^2 + 6x^3$. Quale delle seguenti affermazioni è vera?

- a) $f''(0) = -3$
- b) $f'''(0) = 6$
- c) $f'''(0) = 36$
- d) $0$ è un punto di minimo relativo per $f$

> [!example]- Soluzione
> **c**. Il coefficiente di $x^k$ nel polinomio di Taylor è $\frac{f^{(k)}(0)}{k!}$. Per $k = 3$: $\frac{f'''(0)}{6} = 6$, quindi $f'''(0) = 36$.
> - a) $-3$ è il coefficiente, non la derivata: $f''(0) = 2! \cdot (-3) = -6$.
> - b) stesso errore per $k = 3$: $3! \cdot 6 = 36$.
> - d) $f'(0) = 2 \ne 0$, e per il teorema di Fermat un punto di estremo relativo di una funzione derivabile ha derivata nulla.

### Domanda 6

Quale delle seguenti funzioni è la soluzione del problema di Cauchy $\begin{cases} y'(t) + 2t\,y(t) = 4t \\ y(0) = 3 \end{cases}$ ?

- a) $y(t) = 2 + e^{-t^2}$
- b) $y(t) = 2 + e^{t^2}$
- c) $y(t) = 3e^{-t^2}$
- d) $y(t) = 2 + 3e^{-t^2}$

> [!example]- Soluzione
> **a**. L'equazione è lineare del primo ordine con $a(t) = 2t$, $A(t) = t^2$. L'omogenea ha soluzioni $ce^{-t^2}$, e $y = 2$ è una soluzione particolare: $0 + 2t \cdot 2 = 4t$. La soluzione generale è $y = 2 + ce^{-t^2}$, e $y(0) = 2 + c = 3$ dà $c = 1$.
> - b) ha il segno dell'esponente sbagliato: $y = 2 + e^{t^2}$ dà $y' + 2ty = 4t + 4te^{t^2} \ne 4t$.
> - c) trascura la soluzione particolare: $y' + 2ty = 0 \ne 4t$.
> - d) risolve l'equazione ma impone $c = 3$ al posto di $y(0) = 3$: vale $y(0) = 5$.

### Domanda 7

Sia $f : [0, +\infty) \to \mathbb{R}$ continua tale che $\displaystyle\int_0^{+\infty} f(t)\,dt$ converge. Quale delle seguenti affermazioni è vera?

- a) $f$ è limitata
- b) $\displaystyle\lim_{x \to +\infty} \int_x^{+\infty} f(t)\,dt = 0$
- c) $\displaystyle\lim_{x \to +\infty} f(x) = 0$
- d) $\displaystyle\int_0^{+\infty} \vert f(t)\vert\,dt$ converge

> [!example]- Soluzione
> **b**. Se $L = \int_0^{+\infty} f$, per $x \ge 0$ vale $\int_x^{+\infty} f = L - \int_0^x f$, e $\int_0^x f \to L$ per definizione di integrale generalizzato. Quindi la coda tende a $0$.
> - a) e c) cadono con una $f \ge 0$ fatta di picchi triangolari centrati nei punti $n$. Con altezza $n$ e base $\frac{1}{n^3}$ l'area dei picchi è $\frac{1}{2n^2}$, sommabile, e $f$ non è limitata. Con altezza $1$ e base $\frac{1}{n^2}$ l'integrale converge, $f$ è limitata e non ha limite per $x \to +\infty$.
> - d) cade con $f(t) = \frac{\sin t}{1 + t}$: per parti, $\int_0^x \frac{\sin t}{1 + t}\,dt = \left[-\frac{\cos t}{1 + t}\right]_0^x - \int_0^x \frac{\cos t}{(1 + t)^2}\,dt$ converge, ma $\frac{\vert\sin t\vert}{1 + t} \ge \frac{\sin^2 t}{1 + t} = \frac{1 - \cos 2t}{2(1 + t)}$ e l'integrale del valore assoluto diverge.

### Domanda 8

Quanto vale la somma della serie $\displaystyle\sum_{n=1}^{\infty} \left(\frac{1}{n(n+2)} + \frac{1}{2^n}\right)$?

- a) $2$
- b) $\dfrac52$
- c) $\dfrac{11}{4}$
- d) $\dfrac74$

> [!example]- Soluzione
> **d**. Le due serie convergono e la somma è la somma dei valori. Geometrica, con ragione $\frac12$ e primo termine $\frac12$: $\sum_{n \ge 1} \frac{1}{2^n} = \frac{1/2}{1 - 1/2} = 1$. Telescopica: $\frac{1}{n(n+2)} = \frac12\left(\frac1n - \frac{1}{n+2}\right)$, e la somma parziale è
> $$
> s_N = \frac12\left(1 + \frac12 - \frac{1}{N+1} - \frac{1}{N+2}\right) \longrightarrow \frac12 \cdot \frac32 = \frac34
> $$
> Il totale è $\frac34 + 1 = \frac74$.
> - a) tratta la serie telescopica come $\sum \frac{1}{n(n+1)} = 1$.
> - b) dimentica il fattore $\frac12$ nella decomposizione: $\frac32 + 1$.
> - c) somma la geometrica da $n = 0$, che vale $2$, invece che da $n = 1$: $\frac34 + 2$.

### Parte 2

### Esercizio 1

> [!example]- Soluzione (a)
> Con $t = \frac1n$ e lo sviluppo $e^t = 1 + t + \frac{t^2}{2} + o(t^2)$:
> $$
> e^{1/n} - 1 - \frac1n = \frac{1}{2n^2} + o\left(\frac{1}{n^2}\right) > 0
> $$
> quindi la base è positiva e $a_n = \left(\frac{1}{2n^2}\right)^\alpha (1 + o(1))^\alpha \sim \frac{2^{-\alpha}}{n^{2\alpha}}$, per ogni $\alpha \in \mathbb{R}$. I termini sono positivi: per il confronto asintotico la serie ha lo stesso carattere di $\sum \frac{1}{n^{2\alpha}}$, che converge se e solo se $2\alpha > 1$.
>
> La serie converge se e solo se $\alpha > \frac12$. Per $\alpha \le 0$ il termine non è infinitesimo, e il confronto dà comunque divergenza.
>
> *Punteggio*: 1 per lo sviluppo, 0,5 per l'asintotico, 0,5 per la conclusione su $\alpha$.

> [!example]- Soluzione (b)
> I termini sono positivi: criterio del rapporto.
> $$
> \frac{a_{n+1}}{a_n} = \frac{(n+1)^{n+1}}{3^{n+1}(n+1)!} \cdot \frac{3^n\, n!}{n^n} = \frac13 \cdot \frac{(n+1)^{n+1}}{(n+1)\,n^n} = \frac13\left(1 + \frac1n\right)^n \longrightarrow \frac{e}{3} < 1
> $$
> perché $e < 3$. La serie converge.
>
> *Punteggio*: 1 per il rapporto semplificato, 0,5 per il limite $\frac e3$ e la conclusione.

> [!example]- Soluzione (c)
> Pongo $b_n = \frac{n^\alpha}{n^2 + 1} > 0$.
> - **$\alpha \ge 2$.** Se $\alpha = 2$, $b_n \to 1$; se $\alpha > 2$, $b_n \sim n^{\alpha - 2} \to +\infty$. Il termine generale non è infinitesimo, la serie non converge né semplicemente né assolutamente.
> - **$\alpha < 2$.** Vale $b_n \sim \frac{1}{n^{2 - \alpha}} \to 0$. La serie dei valori assoluti ha lo stesso carattere di $\sum \frac{1}{n^{2 - \alpha}}$, che converge se e solo se $2 - \alpha > 1$, cioè $\alpha < 1$. Per la monotonia, $g(x) = \frac{x^\alpha}{x^2 + 1}$ ha
> $$
> g'(x) = \frac{x^{\alpha - 1}\left(\alpha - (2 - \alpha)x^2\right)}{(x^2 + 1)^2} < 0 \quad \text{quando } (2 - \alpha)x^2 > \alpha
> $$
> condizione che vale per ogni $x > 0$ se $\alpha \le 0$ e per $x^2 > \frac{\alpha}{2 - \alpha}$ se $0 < \alpha < 2$. Quindi $b_n$ è decrescente da un certo $n$ in poi e il criterio di Leibniz dà la convergenza semplice per ogni $\alpha < 2$.
>
> Riassunto: per $\alpha \ge 2$ diverge; per $1 \le \alpha < 2$ converge semplicemente ma non assolutamente; per $\alpha < 1$ converge assolutamente.
>
> *Punteggio*: 0,5 per $\alpha \ge 2$, 0,5 per la convergenza semplice con Leibniz, 0,5 per la convergenza assoluta.

### Esercizio 2

> [!example]- Soluzione
> **Simmetria.** $f(-x) = -\tan x + 2x = -f(x)$: $f$ è dispari, il grafico è simmetrico rispetto all'origine.
>
> **Limiti e asintoti.** Per $x \to \frac{\pi}{2}^-$, $\tan x \to +\infty$ e $-2x \to -\pi$, quindi $f \to +\infty$. Per la simmetria $f \to -\infty$ per $x \to -\frac\pi2^+$. Le rette $x = \pm\frac\pi2$ sono asintoti verticali. Il dominio è limitato: non ci sono asintoti obliqui.
>
> **Derivata.**
> $$
> f'(x) = \frac{1}{\cos^2 x} - 2 = \tan^2 x - 1 = -\frac{\cos 2x}{\cos^2 x}
> $$
> Vale $f'(x) > 0$ se e solo se $\tan^2 x > 1$, cioè $\vert x\vert > \frac\pi4$.
>
> **Monotonia ed estremi.** $f$ è crescente su $\left(-\frac\pi2, -\frac\pi4\right]$, decrescente su $\left[-\frac\pi4, \frac\pi4\right]$, crescente su $\left[\frac\pi4, \frac\pi2\right)$. Il punto $x = -\frac\pi4$ è un massimo relativo con $f\left(-\frac\pi4\right) = \frac\pi2 - 1 \approx 0{,}57$; il punto $x = \frac\pi4$ è un minimo relativo con $f\left(\frac\pi4\right) = 1 - \frac\pi2 \approx -0{,}57$. Non ci sono estremi assoluti, perché $f$ è illimitata in entrambi i versi.
>
> **Convessità.**
> $$
> f''(x) = \frac{2\sin x}{\cos^3 x}
> $$
> Su $\left(-\frac\pi2, \frac\pi2\right)$ vale $\cos x > 0$, quindi il segno è quello di $\sin x$: $f$ è concava su $\left(-\frac\pi2, 0\right)$ e convessa su $\left(0, \frac\pi2\right)$. In $x = 0$ c'è un flesso, con $f(0) = 0$ e $f'(0) = -1$: la tangente inflessionale è $y = -x$.
>
> **Immagine.** $f$ è continua sull'intervallo $\left(-\frac\pi2, \frac\pi2\right)$ e ha limiti $\pm\infty$ agli estremi: per il teorema dei valori intermedi l'immagine è $\mathbb{R}$.
>
> **Zeri.** $f(0) = 0$. Su $\left[\frac\pi4, \frac\pi2\right)$ $f$ è strettamente crescente, con $f\left(\frac\pi4\right) < 0$ e $f \to +\infty$: per i valori intermedi e la monotonia c'è esattamente uno zero $\xi$ in $\left(\frac\pi4, \frac\pi2\right)$. Per la simmetria $-\xi$ è l'unico zero in $\left(-\frac\pi2, -\frac\pi4\right]$. Su $\left(-\frac\pi4, \frac\pi4\right)$ $f$ è strettamente decrescente e lo zero è solo $x = 0$. In totale $f(x) = 0$ ha $3$ soluzioni.
>
> *Punteggio*: 1,5 per simmetria, limiti e asintoti, 1,5 per derivata, monotonia ed estremi, 1 per la convessità e il flesso, 1 per immagine e numero di zeri.

### Esercizio 3

> [!example]- Soluzione (a)
> L'integranda è continua e positiva su $(1, +\infty)$, con punti critici $1$ (dove si annulla il radicale) e $+\infty$. Spezzo in $\int_1^2 + \int_2^{+\infty}$ e uso il confronto asintotico.
> - **Vicino a $1$.** Con $t = x - 1 \to 0^+$: $\log x = \log(1 + t) \sim t$, $x^2 - 1 = t(t + 2) \sim 2t$ e $x^\alpha \to 1$. L'integranda è $\sim \dfrac{t}{\sqrt{2t}} = \dfrac{\sqrt t}{\sqrt 2}$, che è limitata e tende a $0$: l'integrale su $(1, 2]$ converge per ogni $\alpha \in \mathbb{R}$.
> - **Vicino a $+\infty$.** $\sqrt{x^2 - 1} \sim x$, quindi l'integranda è $\sim \dfrac{\log x}{x^{\alpha + 1}}$. Per $s = \alpha + 1$: se $s > 1$ si sceglie $\varepsilon$ con $s - \varepsilon > 1$, vale $\log x \le x^{\varepsilon}$ definitivamente e $\int^{+\infty} \frac{dx}{x^{s - \varepsilon}}$ converge; se $s \le 1$ vale $\frac{\log x}{x^s} \ge \frac1x$ per $x \ge e$ e l'integrale diverge. Quindi converge se e solo se $\alpha + 1 > 1$, cioè $\alpha > 0$.
>
> L'integrale converge se e solo se $\alpha > 0$.
>
> *Punteggio*: 0,5 per lo spezzamento, 1 per il punto $1$, 1 per $+\infty$, 0,5 per la conclusione.

> [!example]- Soluzione (b)
> La razionale è propria e il denominatore è già fattorizzato. Cerco
> $$
> \frac{3x + 1}{(x + 1)(x^2 + 1)} = \frac{A}{x + 1} + \frac{Bx + C}{x^2 + 1}
> $$
> cioè $3x + 1 = A(x^2 + 1) + (Bx + C)(x + 1)$. Per $x = -1$: $-2 = 2A$, quindi $A = -1$. Coefficiente di $x^2$: $0 = A + B$, quindi $B = 1$. Termine noto: $1 = A + C$, quindi $C = 2$. Controllo sul coefficiente di $x$: $B + C = 3$.
> $$
> \int_0^1 \left(-\frac{1}{x + 1} + \frac{x + 2}{x^2 + 1}\right)dx = \left[-\log(x + 1) + \tfrac12\log(x^2 + 1) + 2\arctan x\right]_0^1 = -\log 2 + \tfrac12\log 2 + \frac\pi2 = \frac\pi2 - \frac12\log 2
> $$
>
> *Punteggio*: 1 per i fratti semplici, 1 per le primitive e il valore.

### Esercizio 4

> [!example]- Soluzione
> **(a)** $g$ è continua su $\mathbb{R}$: per $t \ne 0$ è un quoziente di funzioni continue, e in $0$ vale $\lim_{t \to 0}\frac{e^t - 1}{t} = 1 = g(0)$ per il limite notevole. Per il teorema fondamentale del calcolo $G(s) = \int_0^s g(t)\,dt$ è derivabile su $\mathbb{R}$ con $G' = g$. Poiché $F(x) = G(x^2)$, $F$ è definita e derivabile su $\mathbb{R}$ e
> $$
> F'(x) = 2x\, g(x^2) = \frac{2\left(e^{x^2} - 1\right)}{x} \quad (x \ne 0), \qquad F'(0) = 0.
> $$
>
> **(b)** Per ogni $t$ i numeri $e^t - 1$ e $t$ hanno lo stesso segno, quindi $g(t) > 0$, e $g(0) = 1$. Allora $F'(x)$ ha il segno di $x$: $F$ è decrescente su $(-\infty, 0]$ e crescente su $[0, +\infty)$. Il punto $x = 0$ è di minimo assoluto, con $F(0) = 0$, quindi $F(x) \ge 0$ ovunque. $F$ è pari, perché dipende da $x^2$.
>
> **(c)** Primo limite: forma $\frac00$ perché $F(0) = 0$. Per De L'Hospital
> $$
> \lim_{x \to 0}\frac{F'(x)}{2x} = \lim_{x \to 0} g(x^2) = 1
> $$
> e il limite cercato vale $1$.
>
> Secondo limite: forma $\frac00$. Derivando numeratore e denominatore:
> $$
> \frac{F'(x) - 2x}{4x^3} = \frac{\frac{2(e^{x^2} - 1)}{x} - 2x}{4x^3} = \frac{e^{x^2} - 1 - x^2}{2x^4}
> $$
> Con $e^{x^2} = 1 + x^2 + \frac{x^4}{2} + o(x^4)$ il numeratore è $\frac{x^4}{2} + o(x^4)$ e il rapporto tende a $\frac14$. Per De L'Hospital anche il limite di partenza vale $\frac14$.
>
> **(d)** Poiché $g(t) \ge 1$ per $t \ge 0$, vale $F(x) \ge x^2 \to +\infty$, e anche $e^{x^2} \to +\infty$: forma $\frac\infty\infty$. Derivando:
> $$
> \frac{F'(x)}{2x\,e^{x^2}} = \frac{e^{x^2} - 1}{x^2\, e^{x^2}} = \frac{1 - e^{-x^2}}{x^2} \longrightarrow 0
> $$
> Il limite vale $0$.
>
> *Punteggio*: (a) 1, (b) 1, (c) 1 per il primo limite e 1 per il secondo, (d) 1.

### Griglia dei punti

**Parte 1.** Ogni domanda: $+1{,}5$ giusta, $-0{,}5$ sbagliata, $0$ non data. Risposte: 1 c, 2 b, 3 d, 4 a, 5 c, 6 a, 7 b, 8 d. Soglia: $5$ su $12$.

**Parte 2.** Ogni esercizio vale $5$ punti.

| Esercizio | Punto | Cosa si guarda | Punti |
| --- | --- | --- | --- |
| 1 | a | sviluppo di Taylor e confronto asintotico | 1,5 |
| 1 | a | conclusione $\alpha > \frac12$ e caso $\alpha \le 0$ | 0,5 |
| 1 | b | rapporto e limite $\frac e3$ | 1,5 |
| 1 | c | $\alpha \ge 2$, termine non infinitesimo | 0,5 |
| 1 | c | Leibniz per $\alpha < 2$ con la monotonia | 0,5 |
| 1 | c | convergenza assoluta per $\alpha < 1$ | 0,5 |
| 2 |  | simmetria, limiti e asintoti verticali | 1,5 |
| 2 |  | derivata, monotonia ed estremi | 1,5 |
| 2 |  | convessità e flesso | 1 |
| 2 |  | immagine e tre zeri | 1 |
| 3 | a | spezzamento e confronto asintotico | 0,5 |
| 3 | a | convergenza in $1$ per ogni $\alpha$ e in $+\infty$, $\alpha > 0$ | 2,5 |
| 3 | b | fratti semplici | 1 |
| 3 | b | primitive e valore $\frac\pi2 - \frac12\log 2$ | 1 |
| 4 | a | continuità di $g$, TFC e $F'$ | 1 |
| 4 | b | segno di $F'$, minimo in $0$ | 1 |
| 4 | c | primo limite | 1 |
| 4 | c | secondo limite | 1 |
| 4 | d | limite all'infinito con De L'Hospital | 1 |
