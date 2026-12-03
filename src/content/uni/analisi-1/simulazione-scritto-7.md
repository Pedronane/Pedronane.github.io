---
title: Simulazione scritto 7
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

Settima simulazione dello scritto integrale di [Analisi Matematica 1](/uni/analisi-1/). Ha la forma della prova vera: 8 crocette e 4 esercizi da 5 punti, totale 32. Le crocette sono quasi tutte a enunciato: va riconosciuta l'affermazione vera fra ipotesi incomplete e controesempi. Fra gli esercizi ci sono serie, studio di una funzione con logaritmo e modulo, integrali, e un'equazione differenziale del secondo ordine con dato di Cauchy. Tutte le domande sono nuove, costruite sui tipi dei temi 2019-2026.

> [!info] Regole
> - **150 minuti**, niente calcolatrice, formulario A4 ammesso. Fai partire il cronometro e non guardare la correzione prima della fine.
> - **Test**: ogni risposta corretta vale $1{,}5$ punti, ogni risposta non data vale $0$ punti, ogni risposta sbagliata vale $-0{,}5$ punti. Il test è superato con almeno $5$ punti su $12$.
> - **Esercizi con svolgimento**: 4 esercizi da $5$ punti, massimo $20$ punti. Nella prova vera la parte aperta si corregge solo se il test arriva a $5$ punti.
> - Totale $32$. La griglia dei punti parziali in fondo è una stima fatta per questa simulazione, non quella del prof.

## Testo

### Parte 1 · crocette

### Domanda 1

Sia $(a_n)_{n \ge 1}$ una successione reale. Quale delle seguenti affermazioni è vera?

- a) se $a_n \ge 0$ per ogni $n$ e $\sum a_n$ converge, allora $\sum a_n^2$ converge
- b) se $a_n \to 0$, allora $\sum a_n$ converge
- c) se $a_n > 0$ e $\dfrac{a_{n+1}}{a_n} < 1$ per ogni $n$, allora $\sum a_n$ converge
- d) se $\sum a_n$ converge, allora $\sum \vert a_n\vert$ converge

### Domanda 2

Quante soluzioni complesse ha l'equazione $z^2\,\bar z = 8$?

- a) $0$
- b) $2$
- c) $3$
- d) $1$

### Domanda 3

Sia $f : \mathbb{R} \to \mathbb{R}$ continua con $\displaystyle\lim_{x \to -\infty} f(x) = -1$ e $\displaystyle\lim_{x \to +\infty} f(x) = 1$. Quale delle seguenti affermazioni è vera?

- a) $f$ ammette massimo
- b) $f$ si annulla in almeno un punto
- c) $f$ è strettamente crescente
- d) $-1 < f(x) < 1$ per ogni $x \in \mathbb{R}$

### Domanda 4

Quale delle seguenti affermazioni è vera?

- a) se $f$ è continua in $[a, b]$ e $f(a) = f(b)$, esiste $c \in (a, b)$ con $f'(c) = 0$
- b) se $f$ è derivabile in $(a, b)$ e $f(a) = f(b)$, esiste $c \in (a, b)$ con $f'(c) = 0$
- c) se $f$ è derivabile in $\mathbb{R}$ e $f'(x_0) = 0$, allora $x_0$ è un punto di massimo o di minimo relativo
- d) se $f$ è derivabile in $\mathbb{R}$ e $x_0$ è un punto di minimo relativo, allora $f'(x_0) = 0$

### Domanda 5

Per $x \to 0$, quale delle seguenti affermazioni è vera?

- a) $\tan x - x = o(x^2)$
- b) $\sin x - x = o(x^3)$
- c) $\log(1 + x) - x = o(x^2)$
- d) $1 - \cos x = o(x^2)$

### Domanda 6

Una soluzione particolare dell'equazione $y'' - 2y' + y = t e^t$ ha la forma, con $a, b \in \mathbb{R}$ da determinare:

- a) $(at + b)e^t$
- b) $t(at + b)e^t$
- c) $t^2(at + b)e^t$
- d) $a t^2 e^t$

### Domanda 7

Sia $f(t) = 1$ per $t \ge 0$ e $f(t) = -1$ per $t < 0$, e sia $H(x) = \displaystyle\int_0^x f(t)\,dt$. Quale delle seguenti affermazioni è vera?

- a) $H$ è derivabile in ogni $x \in \mathbb{R}$ e $H' = f$
- b) $H$ è continua in $0$ ma non derivabile in $0$
- c) $H$ non è continua in $0$
- d) $H(x) = x$ per ogni $x \in \mathbb{R}$

### Domanda 8

Sia $z \in \mathbb{C}$, $z \ne 0$, e $w = \dfrac{z}{\bar z}$. Quale delle seguenti affermazioni è vera?

- a) $w$ è un numero reale
- b) $\vert w\vert = \vert z\vert$
- c) $\vert w\vert = 1$
- d) $\operatorname{Arg} w = \operatorname{Arg} z$

### Parte 2 · esercizi

### Esercizio 1 · 5 punti

Determinare il carattere delle seguenti serie.

**(a)** (1,5 punti) $\displaystyle\sum_{n=1}^{\infty} \frac{(2n)!}{(n!)^2\, 5^n}$

**(b)** (2 punti) $\displaystyle\sum_{n=1}^{\infty} \left(\frac{n}{n+1}\right)^{n^2} \alpha^n$, al variare di $\alpha > 0$.

**(c)** (1,5 punti) $\displaystyle\sum_{n=1}^{\infty} (-1)^n \frac{\sqrt n}{n + 4}$. Dire se converge semplicemente e se converge assolutamente.

### Esercizio 2 · 5 punti

Si consideri la funzione
$$
f(x) = \log\left\vert e^x - 1\right\vert - 2x.
$$
Determinare il dominio e i limiti agli estremi, gli asintoti (anche obliqui), la derivata, gli intervalli di monotonia e i punti di estremo relativo, la convessità e gli eventuali flessi, l'immagine di $f$. Dire infine quante soluzioni ha l'equazione $f(x) = k$ al variare di $k \in \mathbb{R}$.

### Esercizio 3 · 5 punti

**(a)** (3 punti) Determinare per quali $\alpha \in \mathbb{R}$ converge l'integrale generalizzato
$$
\int_0^{+\infty} \frac{1 - e^{-x^2}}{x^\alpha}\,dx.
$$

**(b)** (2 punti) Calcolare
$$
\int_0^1 \arctan x\,dx.
$$

### Esercizio 4 · 5 punti

Si consideri il problema di Cauchy
$$
\begin{cases} y''(t) + 2y'(t) + 5y(t) = 5\cos t \\ y(0) = 2, \quad y'(0) = 1 \end{cases}
$$

**(a)** (1 punto) Determinare la soluzione generale dell'equazione omogenea associata.

**(b)** (1,5 punti) Determinare una soluzione particolare dell'equazione completa.

**(c)** (1,5 punti) Determinare la soluzione del problema di Cauchy.

**(d)** (1 punto) Dire se esiste $\displaystyle\lim_{t \to +\infty} y(t)$.

## Correzione

### Parte 1

### Domanda 1

Sia $(a_n)_{n \ge 1}$ una successione reale. Quale delle seguenti affermazioni è vera?

- a) se $a_n \ge 0$ per ogni $n$ e $\sum a_n$ converge, allora $\sum a_n^2$ converge
- b) se $a_n \to 0$, allora $\sum a_n$ converge
- c) se $a_n > 0$ e $\dfrac{a_{n+1}}{a_n} < 1$ per ogni $n$, allora $\sum a_n$ converge
- d) se $\sum a_n$ converge, allora $\sum \vert a_n\vert$ converge

> [!example]- Soluzione
> **a**. Se $\sum a_n$ converge, per la condizione necessaria $a_n \to 0$, quindi esiste $N$ con $0 \le a_n < 1$ per $n \ge N$. Allora $a_n^2 \le a_n$ per $n \ge N$ e il criterio del confronto fra serie a termini positivi dà la convergenza di $\sum a_n^2$.
> - b) è il viceversa della condizione necessaria: $a_n = \frac1n$ tende a $0$ e la serie armonica diverge.
> - c) il criterio del rapporto vuole che il limite del rapporto sia $< 1$, non che ogni rapporto sia $< 1$. Per $a_n = \frac1n$ vale $\frac{a_{n+1}}{a_n} = \frac{n}{n+1} < 1$ ma la serie diverge.
> - d) la convergenza assoluta implica quella semplice, non il contrario: $\sum \frac{(-1)^n}{n}$ converge per Leibniz e $\sum \frac1n$ diverge.

### Domanda 2

Quante soluzioni complesse ha l'equazione $z^2\,\bar z = 8$?

- a) $0$
- b) $2$
- c) $3$
- d) $1$

> [!example]- Soluzione
> **d**. Poiché $z\bar z = \vert z\vert^2$, l'equazione è $\vert z\vert^2\, z = 8$. Il primo membro è $z$ moltiplicato per un numero reale positivo (per $z = 0$ vale $0 \ne 8$), quindi $z$ deve essere reale e positivo. Con $z = \rho > 0$ si ha $\rho^3 = 8$, cioè $\rho = 2$. L'unica soluzione è $z = 2$.
> - a) pensa che $z^2\bar z$ non possa essere reale positivo, ma $z = 2$ dà $4 \cdot 2 = 8$.
> - b) aggiunge $z = -2$, che dà $z^2\bar z = 4\cdot(-2) = -8$.
> - c) risolve $z^3 = 8$ come se fosse $\bar z = z$: sono le tre radici cubiche di $8$, ma $2e^{\pm 2\pi i/3}$ non risolvono l'equazione, perché $z$ non è reale.

### Domanda 3

Sia $f : \mathbb{R} \to \mathbb{R}$ continua con $\displaystyle\lim_{x \to -\infty} f(x) = -1$ e $\displaystyle\lim_{x \to +\infty} f(x) = 1$. Quale delle seguenti affermazioni è vera?

- a) $f$ ammette massimo
- b) $f$ si annulla in almeno un punto
- c) $f$ è strettamente crescente
- d) $-1 < f(x) < 1$ per ogni $x \in \mathbb{R}$

> [!example]- Soluzione
> **b**. Per la permanenza del segno esistono $x_1$ con $f(x_1) < 0$ e $x_2$ con $f(x_2) > 0$, e si può prendere $x_1 < x_2$ perché $f < 0$ vicino a $-\infty$ e $f > 0$ vicino a $+\infty$. Su $[x_1, x_2]$ la funzione è continua e cambia segno: per il teorema degli zeri (Bolzano) esiste $c \in (x_1, x_2)$ con $f(c) = 0$.
> - a) cade con $f(x) = \tanh x$: l'estremo superiore $1$ non viene raggiunto.
> - c) e d) cadono entrambe con $f(x) = \tanh x + 2e^{-x^2}$, che ha gli stessi limiti agli estremi. Vale $f(0) = 2 > 1$, quindi d) è falsa. Vale $f(2) \approx 1{,}0007 < f(0)$ con $0 < 2$, quindi $f$ non è crescente e c) è falsa.

### Domanda 4

Quale delle seguenti affermazioni è vera?

- a) se $f$ è continua in $[a, b]$ e $f(a) = f(b)$, esiste $c \in (a, b)$ con $f'(c) = 0$
- b) se $f$ è derivabile in $(a, b)$ e $f(a) = f(b)$, esiste $c \in (a, b)$ con $f'(c) = 0$
- c) se $f$ è derivabile in $\mathbb{R}$ e $f'(x_0) = 0$, allora $x_0$ è un punto di massimo o di minimo relativo
- d) se $f$ è derivabile in $\mathbb{R}$ e $x_0$ è un punto di minimo relativo, allora $f'(x_0) = 0$

> [!example]- Soluzione
> **d**. È il teorema di Fermat: $x_0$ è interno al dominio $\mathbb{R}$, $f$ è derivabile in $x_0$ e $x_0$ è un estremo relativo, quindi $f'(x_0) = 0$.
> - a) e b) sono il teorema di Rolle con un'ipotesi tolta. Rolle vuole $f$ continua in $[a, b]$, derivabile in $(a, b)$ e $f(a) = f(b)$. In a) manca la derivabilità: $f(x) = \vert x\vert$ su $[-1, 1]$ non ha punti a derivata nulla. In b) manca la continuità agli estremi: $f(x) = x$ su $(0, 1)$ con $f(0) = f(1) = 0$ è derivabile in $(0, 1)$ con $f' = 1$.
> - c) Fermat è solo una condizione necessaria: $f(x) = x^3$ ha $f'(0) = 0$ ma $0$ non è un estremo.

### Domanda 5

Per $x \to 0$, quale delle seguenti affermazioni è vera?

- a) $\tan x - x = o(x^2)$
- b) $\sin x - x = o(x^3)$
- c) $\log(1 + x) - x = o(x^2)$
- d) $1 - \cos x = o(x^2)$

> [!example]- Soluzione
> **a**. $\tan x = x + \frac{x^3}{3} + o(x^3)$, quindi $\tan x - x \sim \frac{x^3}{3}$ e $\frac{\tan x - x}{x^2} \sim \frac{x}{3} \to 0$.
> - b) $\sin x - x = -\frac{x^3}{6} + o(x^3)$, quindi $\frac{\sin x - x}{x^3} \to -\frac16 \ne 0$.
> - c) $\log(1 + x) - x = -\frac{x^2}{2} + o(x^2)$, quindi il rapporto con $x^2$ tende a $-\frac12$.
> - d) $1 - \cos x = \frac{x^2}{2} + o(x^2)$, quindi il rapporto con $x^2$ tende a $\frac12$.
> In b), c), d) il primo termine dello sviluppo che non si cancella ha lo stesso ordine di quello nell'$o(\cdot)$, e un $o(\cdot)$ vuole un ordine strettamente maggiore.

### Domanda 6

Una soluzione particolare dell'equazione $y'' - 2y' + y = t e^t$ ha la forma, con $a, b \in \mathbb{R}$ da determinare:

- a) $(at + b)e^t$
- b) $t(at + b)e^t$
- c) $t^2(at + b)e^t$
- d) $a t^2 e^t$

> [!example]- Soluzione
> **c**. Il polinomio caratteristico è $\lambda^2 - 2\lambda + 1 = (\lambda - 1)^2$, con radice $\lambda = 1$ doppia. Il termine noto è un polinomio di grado $1$ per $e^{\mu t}$ con $\mu = 1$, che è radice di molteplicità $2$: la forma è $t^2(at + b)e^t$. Sostituendo si trova $a = \frac16$, $b = 0$, cioè $y_p = \frac{t^3 e^t}{6}$.
> - a) è la forma senza risonanza: $e^t$ e $te^t$ risolvono già l'equazione omogenea e non possono produrre $te^t$.
> - b) moltiplica per $t$ una sola volta, come per una radice semplice: $at^2e^t + bte^t$ non produce $te^t$.
> - d) ha il grado del polinomio sbagliato: serve un polinomio di grado $1$ prima di moltiplicare per $t^2$.

### Domanda 7

Sia $f(t) = 1$ per $t \ge 0$ e $f(t) = -1$ per $t < 0$, e sia $H(x) = \displaystyle\int_0^x f(t)\,dt$. Quale delle seguenti affermazioni è vera?

- a) $H$ è derivabile in ogni $x \in \mathbb{R}$ e $H' = f$
- b) $H$ è continua in $0$ ma non derivabile in $0$
- c) $H$ non è continua in $0$
- d) $H(x) = x$ per ogni $x \in \mathbb{R}$

> [!example]- Soluzione
> **b**. Per $x \ge 0$ vale $H(x) = x$; per $x < 0$ vale $H(x) = -\int_x^0 (-1)\,dt = -x$. Quindi $H(x) = \vert x\vert$, continua in $0$ con derivata destra $1$ e derivata sinistra $-1$.
> - a) il teorema fondamentale del calcolo dà $H'(x) = f(x)$ nei punti in cui $f$ è continua, cioè per $x \ne 0$. In $0$ $f$ ha un salto e $H$ ha un punto angoloso.
> - c) l'integrale di una funzione limitata e integrabile è una funzione continua, anche lipschitziana.
> - d) vale solo per $x \ge 0$.

### Domanda 8

Sia $z \in \mathbb{C}$, $z \ne 0$, e $w = \dfrac{z}{\bar z}$. Quale delle seguenti affermazioni è vera?

- a) $w$ è un numero reale
- b) $\vert w\vert = \vert z\vert$
- c) $\vert w\vert = 1$
- d) $\operatorname{Arg} w = \operatorname{Arg} z$

> [!example]- Soluzione
> **c**. $\vert \bar z\vert = \vert z\vert$, quindi $\vert w\vert = \frac{\vert z\vert}{\vert\bar z\vert} = 1$. In forma esponenziale $z = \rho e^{i\theta}$ dà $w = e^{2i\theta}$.
> - a) per $z = 1 + i$ vale $w = \frac{1+i}{1-i} = i$, che non è reale.
> - b) per $z = 2$ vale $w = 1$, con $\vert w\vert = 1 \ne 2$.
> - d) per $z = 1 + i$ l'argomento di $z$ è $\frac\pi4$ e quello di $w = i$ è $\frac\pi2$: in generale $\operatorname{Arg} w = 2\theta$ a meno di multipli di $2\pi$.

### Parte 2

### Esercizio 1

> [!example]- Soluzione (a)
> I termini sono positivi: uso il criterio del rapporto.
> $$
> \frac{a_{n+1}}{a_n} = \frac{(2n+2)!}{((n+1)!)^2\, 5^{n+1}} \cdot \frac{(n!)^2\, 5^n}{(2n)!} = \frac{(2n+2)(2n+1)}{5\,(n+1)^2} \longrightarrow \frac45 < 1
> $$
> perché $\frac{(2n+2)!}{(2n)!} = (2n+2)(2n+1)$ e $\frac{((n+1)!)^2}{(n!)^2} = (n+1)^2$. La serie converge.
>
> *Punteggio*: 0,5 per il rapporto scritto bene, 0,5 per il limite $\frac45$, 0,5 per la conclusione.

> [!example]- Soluzione (b)
> I termini sono positivi: uso il criterio della radice.
> $$
> \sqrt[n]{a_n} = \alpha\left(\frac{n}{n+1}\right)^n = \frac{\alpha}{\left(1 + \frac1n\right)^n} \longrightarrow \frac{\alpha}{e}
> $$
> Se $\alpha < e$ la serie converge. Se $\alpha > e$ il limite della radice è $> 1$ e la serie diverge, perché $a_n$ non è infinitesimo.
>
> Per $\alpha = e$ il criterio non decide. Si ha
> $$
> a_n = \exp\left(n - n^2 \log\left(1 + \tfrac1n\right)\right), \qquad \log\left(1 + \tfrac1n\right) = \frac1n - \frac{1}{2n^2} + o\left(\frac{1}{n^2}\right)
> $$
> quindi $n - n^2\log\left(1 + \frac1n\right) = \frac12 + o(1)$ e $a_n \to e^{1/2} \ne 0$. La condizione necessaria non vale e la serie diverge.
>
> Conclusione: converge se e solo se $0 < \alpha < e$.
>
> *Punteggio*: 1 per radice e limite $\frac\alpha e$, 0,5 per $\alpha > e$, 0,5 per il caso $\alpha = e$.

> [!example]- Soluzione (c)
> **Convergenza semplice.** Pongo $b_n = \frac{\sqrt n}{n + 4} \to 0$. Per $f(x) = \frac{\sqrt x}{x + 4}$ vale
> $$
> f'(x) = \frac{\frac{x + 4}{2\sqrt x} - \sqrt x}{(x + 4)^2} = \frac{4 - x}{2\sqrt x\,(x + 4)^2} < 0 \quad \text{per } x > 4
> $$
> quindi $b_n$ è decrescente da $n = 4$ in poi. Per il criterio di Leibniz la serie converge.
>
> **Convergenza assoluta.** $\sum b_n$ ha termini positivi e $\frac{b_n}{1/\sqrt n} = \frac{n}{n + 4} \to 1$. Per il confronto asintotico ha lo stesso carattere di $\sum \frac{1}{n^{1/2}}$, che diverge perché $\frac12 \le 1$.
>
> La serie converge semplicemente ma non assolutamente.
>
> *Punteggio*: 0,5 per $b_n \to 0$, 0,5 per la monotonia, 0,5 per la non assoluta convergenza.

### Esercizio 2

> [!example]- Soluzione
> **Dominio e limiti.** Serve $e^x - 1 \ne 0$, cioè $x \ne 0$: il dominio è $\mathbb{R} \setminus \{0\}$.
> - $x \to 0^\pm$: $\vert e^x - 1\vert \to 0^+$, quindi $\log\vert e^x - 1\vert \to -\infty$ e $f \to -\infty$ da entrambi i lati. Asintoto verticale $x = 0$.
> - $x \to -\infty$: $e^x \to 0$, $\log\vert e^x - 1\vert \to \log 1 = 0$, quindi $f(x) \sim -2x \to +\infty$.
> - $x \to +\infty$: $\log(e^x - 1) = x + \log(1 - e^{-x})$, quindi $f(x) = -x + \log(1 - e^{-x}) \to -\infty$.
>
> **Asintoti obliqui.** A $-\infty$: $\frac{f(x)}{x} \to -2$ e $f(x) + 2x = \log(1 - e^x) \to 0$, quindi $y = -2x$. A $+\infty$: $\frac{f(x)}{x} \to -1$ e $f(x) + x = \log(1 - e^{-x}) \to 0$, quindi $y = -x$.
>
> **Derivata.** Per $x > 0$, $f(x) = \log(e^x - 1) - 2x$; per $x < 0$, $f(x) = \log(1 - e^x) - 2x$. In entrambi i casi
> $$
> f'(x) = \frac{e^x}{e^x - 1} - 2 = \frac{2 - e^x}{e^x - 1}.
> $$
>
> **Monotonia.** Il numeratore $2 - e^x$ è positivo per $x < \log 2$. Il denominatore è negativo per $x < 0$ e positivo per $x > 0$.
> - $x < 0$: $f' < 0$, $f$ decrescente su $(-\infty, 0)$.
> - $0 < x < \log 2$: $f' > 0$, $f$ crescente.
> - $x > \log 2$: $f' < 0$, $f$ decrescente.
>
> **Estremi.** $x = \log 2$ è un punto di massimo relativo, con $f(\log 2) = \log 1 - 2\log 2 = -2\log 2 \approx -1{,}39$. Non ci sono estremi assoluti: su $(-\infty, 0)$ la funzione assume valori arbitrariamente grandi e arbitrariamente piccoli.
>
> **Convessità.**
> $$
> f''(x) = \frac{e^x(e^x - 1) - e^{2x}}{(e^x - 1)^2} = -\frac{e^x}{(e^x - 1)^2} < 0
> $$
> quindi $f$ è concava su $(-\infty, 0)$ e su $(0, +\infty)$ e non ci sono flessi.
>
> **Immagine.** Su $(-\infty, 0)$ $f$ è continua e strettamente decrescente da $+\infty$ a $-\infty$: per il teorema dei valori intermedi assume ogni valore reale. Quindi l'immagine di $f$ è $\mathbb{R}$. Su $(0, +\infty)$ l'immagine è $(-\infty, -2\log 2]$.
>
> **Soluzioni di $f(x) = k$.** Su $(-\infty, 0)$ ce n'è esattamente una per ogni $k$. Su $(0, +\infty)$: nessuna se $k > -2\log 2$, una ($x = \log 2$) se $k = -2\log 2$, due se $k < -2\log 2$. In totale: $1$ soluzione se $k > -2\log 2$, $2$ se $k = -2\log 2$, $3$ se $k < -2\log 2$.
>
> *Punteggio*: 2 per dominio, limiti e asintoti, 1,5 per derivata, monotonia ed estremi, 0,5 per la convessità, 1 per immagine e numero di soluzioni.

### Esercizio 3

> [!example]- Soluzione (a)
> L'integranda è continua e positiva su $(0, +\infty)$, con due punti critici: $0$ e $+\infty$. Spezzo $\int_0^{+\infty} = \int_0^1 + \int_1^{+\infty}$ e uso il confronto asintotico, valido per funzioni positive.
> - **Vicino a $0$.** $1 - e^{-x^2} \sim x^2$, quindi l'integranda è $\sim \frac{1}{x^{\alpha - 2}}$. L'integrale su $(0, 1]$ converge se e solo se $\alpha - 2 < 1$, cioè $\alpha < 3$.
> - **Vicino a $+\infty$.** $1 - e^{-x^2} \to 1$, quindi l'integranda è $\sim \frac{1}{x^\alpha}$. L'integrale su $[1, +\infty)$ converge se e solo se $\alpha > 1$.
>
> L'integrale converge se e solo se $1 < \alpha < 3$.
>
> *Punteggio*: 0,5 per lo spezzamento, 1 per il punto $0$, 1 per $+\infty$, 0,5 per l'intersezione.

> [!example]- Soluzione (b)
> Per parti, con $u = \arctan x$ e $v' = 1$, quindi $u' = \frac{1}{1 + x^2}$ e $v = x$:
> $$
> \int_0^1 \arctan x\,dx = \left[x \arctan x\right]_0^1 - \int_0^1 \frac{x}{1 + x^2}\,dx = \frac\pi4 - \left[\frac12 \log(1 + x^2)\right]_0^1 = \frac\pi4 - \frac12\log 2
> $$
>
> *Punteggio*: 1 per la scelta delle parti, 1 per il calcolo.

### Esercizio 4

> [!example]- Soluzione
> **(a)** Il polinomio caratteristico è $\lambda^2 + 2\lambda + 5 = 0$, con $\lambda = -1 \pm 2i$. La soluzione generale dell'omogenea è
> $$
> y_0(t) = e^{-t}\left(c_1 \cos 2t + c_2 \sin 2t\right), \qquad c_1, c_2 \in \mathbb{R}.
> $$
>
> **(b)** Il termine noto è $5\cos t$ e $\pm i$ non sono radici del polinomio caratteristico, quindi non c'è risonanza: cerco $y_p = A\cos t + B\sin t$. Allora $y_p' = -A\sin t + B\cos t$ e $y_p'' = -A\cos t - B\sin t$. Sostituisco:
> - coefficiente di $\cos t$: $-A + 2B + 5A = 4A + 2B = 5$;
> - coefficiente di $\sin t$: $-B - 2A + 5B = 4B - 2A = 0$.
>
> La seconda dà $A = 2B$, la prima $10B = 5$. Quindi $B = \frac12$, $A = 1$ e
> $$
> y_p(t) = \cos t + \tfrac12 \sin t.
> $$
>
> **(c)** La soluzione generale è $y = y_0 + y_p$. Dal dato $y(0) = c_1 + 1 = 2$ segue $c_1 = 1$. La derivata è
> $$
> y'(t) = e^{-t}\left[(-c_1 + 2c_2)\cos 2t - (c_2 + 2c_1)\sin 2t\right] - \sin t + \tfrac12\cos t
> $$
> e $y'(0) = -c_1 + 2c_2 + \frac12 = 1$ dà $2c_2 = \frac32$, cioè $c_2 = \frac34$. La soluzione è
> $$
> y(t) = e^{-t}\left(\cos 2t + \tfrac34\sin 2t\right) + \cos t + \tfrac12\sin t.
> $$
> *Controllo*: $y(0) = 1 + 1 = 2$ e $y'(0) = (-1 + \frac32) + \frac12 = 1$.
>
> **(d)** Il primo termine è $e^{-t}$ per una funzione limitata e tende a $0$. Il secondo, $y_p(t) = \cos t + \frac12\sin t$, è periodico e non costante: $y_p(2k\pi) = 1$ e $y_p((2k+1)\pi) = -1$. Lungo le due successioni $t_k = 2k\pi$ e $t_k = (2k+1)\pi$ i limiti di $y$ sono $1$ e $-1$, quindi il limite non esiste. La soluzione resta limitata.
>
> *Punteggio*: (a) 1 per le radici e la forma, (b) 0,5 per la forma di $y_p$, 1 per i coefficienti, (c) 0,5 per $c_1$, 1 per $c_2$, (d) 1.

### Griglia dei punti

**Parte 1.** Ogni domanda: $+1{,}5$ giusta, $-0{,}5$ sbagliata, $0$ non data. Risposte: 1 a, 2 d, 3 b, 4 d, 5 a, 6 c, 7 b, 8 c. Soglia: $5$ su $12$.

**Parte 2.** Ogni esercizio vale $5$ punti.

| Esercizio | Punto | Cosa si guarda | Punti |
| --- | --- | --- | --- |
| 1 | a | rapporto e limite $\frac45$ | 1,5 |
| 1 | b | radice, $\alpha < e$ e $\alpha > e$ | 1,5 |
| 1 | b | caso $\alpha = e$ con la condizione necessaria | 0,5 |
| 1 | c | Leibniz (infinitesima e decrescente) | 1 |
| 1 | c | non assolutamente, confronto con $n^{-1/2}$ | 0,5 |
| 2 |  | dominio, limiti, asintoto verticale e due obliqui | 2 |
| 2 |  | derivata, monotonia e massimo in $\log 2$ | 1,5 |
| 2 |  | convessità, nessun flesso | 0,5 |
| 2 |  | immagine e numero di soluzioni di $f = k$ | 1 |
| 3 | a | spezzamento e confronto asintotico | 0,5 |
| 3 | a | convergenza in $0$ e in $+\infty$, $1 < \alpha < 3$ | 2,5 |
| 3 | b | per parti | 1 |
| 3 | b | valore $\frac\pi4 - \frac12\log 2$ | 1 |
| 4 | a | radici complesse e forma di $y_0$ | 1 |
| 4 | b | soluzione particolare | 1,5 |
| 4 | c | costanti dai dati di Cauchy | 1,5 |
| 4 | d | il limite non esiste, con le due successioni | 1 |
