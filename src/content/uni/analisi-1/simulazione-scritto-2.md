---
title: Simulazione scritto 2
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

[Analisi Matematica 1](/uni/analisi-1/)


Seconda simulazione dello scritto integrale di [Analisi Matematica 1](/uni/analisi-1/), con la stessa forma della [Simulazione scritto 1](/uni/simulazioni/analisi-1/simulazione-scritto-1/): 8 crocette e 4 esercizi da 5 punti, totale 32. Le crocette sono quasi tutte del tipo «quale affermazione è vera», con ipotesi incomplete e controesempi nelle opzioni sbagliate. Gli esercizi sono nuovi e diversi dalla prima simulazione: serie con radice, parametro e confronto, una funzione razionale con asintoto obliquo, un integrale generalizzato con parametro e un problema di Cauchy lineare del primo ordine.

> [!info] Regole
> - **150 minuti**, niente calcolatrice, formulario A4 ammesso. Fai partire il cronometro e non guardare la correzione prima della fine.
> - **Test**: ogni risposta corretta vale $1{,}5$ punti, ogni risposta non data vale $0$ punti, ogni risposta sbagliata vale $-0{,}5$ punti. Il test è superato con almeno $5$ punti su $12$. Nei temi passati la parte aperta si corregge solo se il test arriva a questa soglia.
> - **Esercizi con svolgimento**: quattro esercizi da $5$ punti, massimo $20$ punti. Totale $32$.

## Testo

### Parte 1 · crocette

### Domanda 1

Sia $(a_n)_{n\ge1}$ una successione di numeri reali. Quale delle seguenti affermazioni è vera?

- a) se $a_n \to 0$ allora $\sum (-1)^n a_n$ converge
- b) se $\sum a_n$ converge allora $\sum \vert a_n\vert$ converge
- c) se $\sum \vert a_n\vert$ converge allora $\sum a_n$ converge
- d) se $\sum a_n^2$ converge allora $\sum a_n$ converge

### Domanda 2

Le soluzioni complesse dell'equazione $z^3 = -8i$ sono:

- a) $\{-2i,\ \sqrt3 + i,\ -\sqrt3 + i\}$
- b) $\{2i,\ \sqrt3 - i,\ -\sqrt3 - i\}$
- c) $\{2,\ -1 + i\sqrt3,\ -1 - i\sqrt3\}$
- d) $\{4i,\ 2\sqrt3 - 2i,\ -2\sqrt3 - 2i\}$

### Domanda 3

Sia $f : [0, +\infty) \to \mathbb{R}$ continua con $\lim_{x \to +\infty} f(x) = 0$. Quale delle seguenti affermazioni è vera?

- a) $f$ ammette massimo
- b) $f$ ammette minimo
- c) $f$ è strettamente decrescente
- d) $f$ ammette massimo oppure minimo

### Domanda 4

Quale delle seguenti affermazioni è vera?

- a) se $f$ è derivabile in $(a,b)$ e $f'(x) \geq 0$ per ogni $x \in (a,b)$, allora $f$ è crescente in $(a,b)$
- b) se $f'(x) = 0$ per ogni $x \in (-1,0) \cup (0,1)$, allora $f$ è costante in $(-1,0) \cup (0,1)$
- c) se $f$ è strettamente crescente e derivabile in $\mathbb{R}$, allora $f'(x) > 0$ per ogni $x$
- d) se $\displaystyle\lim_{x\to x_0}\frac{f'(x)}{g'(x)} = \ell$, allora $\displaystyle\lim_{x\to x_0}\frac{f(x)}{g(x)} = \ell$

### Domanda 5

Sia $f : \mathbb{R} \to \mathbb{R}$ di classe $C^2$ con $f(x) = 1 + 3x - x^2 + o(x^2)$ per $x \to 0$. Quale delle seguenti affermazioni è vera?

- a) $f'(0) = 3$ e $f''(0) = -1$
- b) $f'(0) = 1$ e $f''(0) = 3$
- c) $0$ è un punto di massimo relativo
- d) $f'(0) = 3$ e $f''(0) = -2$

### Domanda 6

Si consideri $y'' - 3y' + 2y = e^{2t}$. Una soluzione particolare ha la forma, con $a \in \mathbb{R}$:

- a) $a\, e^{2t}$
- b) $a\, t^2 e^{2t}$
- c) $a\, t\, e^{2t}$
- d) $a\, t\, e^{t}$

### Domanda 7

Sia $f : [1, +\infty) \to \mathbb{R}$ continua e positiva. Quale delle seguenti affermazioni è vera?

- a) se $f(x) \to 0$ per $x \to +\infty$, allora $\displaystyle\int_1^{+\infty} f(x)\, dx$ converge
- b) se $f(x) \sim \dfrac{3}{x^{3/2}}$ per $x \to +\infty$, allora $\displaystyle\int_1^{+\infty} f(x)\, dx$ converge
- c) se $\displaystyle\int_1^{+\infty} f(x)\, dx$ converge, allora $f(x) \to 0$ per $x \to +\infty$
- d) se $\displaystyle\lim_{x \to +\infty} x\, f(x) = 1$, allora $\displaystyle\int_1^{+\infty} f(x)\, dx$ converge

### Domanda 8

Il limite $\displaystyle\lim_{n \to \infty}\left(\frac{n+3}{n-1}\right)^n$ vale:

- a) $e^4$
- b) $e^2$
- c) $e^3$
- d) $1$

### Parte 2 · esercizi

### Esercizio 1 · 5 punti

Determinare il carattere delle seguenti serie.

**(a)** (1 punto) $\displaystyle\sum_{n=1}^{+\infty} \left(1 - \frac1n\right)^{n^2}$

**(b)** (2,5 punti) al variare di $\alpha \in \mathbb{R}$: $\displaystyle\sum_{n=1}^{+\infty} \frac{(-1)^n\, n}{n^{\alpha} + 1}$. Per ogni $\alpha$ dire se converge semplicemente, assolutamente, o non converge.

**(c)** (1,5 punti) $\displaystyle\sum_{n=1}^{+\infty} \left(\sqrt[3]{n^3 + n} - n\right)\sin\frac{1}{\sqrt n}$

### Esercizio 2 · 5 punti

Si consideri la funzione
$$
f(x) = \frac{x^2 + x + 7}{x + 2}.
$$
Determinare dominio, limiti agli estremi del dominio e asintoti (anche obliqui), derivata prima, intervalli di monotonia, punti di estremo relativo, immagine di $f$. Dire quante soluzioni ha l'equazione $f(x) = k$ al variare di $k \in \mathbb{R}$. Studiare inoltre convessità e flessi.

### Esercizio 3 · 5 punti

**(a)** (3 punti) Determinare per quali $\alpha \in \mathbb{R}$ converge l'integrale generalizzato
$$
\int_0^{+\infty} \frac{\arctan(x^2)}{x^{\alpha}\,\sqrt{1 + x^3}}\, dx
$$

**(b)** (2 punti) Calcolare
$$
\int_0^{\pi/2} \frac{\cos x}{\sin^2 x - 5\sin x + 6}\, dx
$$

### Esercizio 4 · 5 punti

Si consideri il problema di Cauchy
$$
\begin{cases} y'(t) + \dfrac{2}{t}\, y(t) = e^t \\[2mm] y(1) = 0 \end{cases}
$$

**(a)** (3,5 punti) Determinare la soluzione.

**(b)** (1,5 punti) Dire in quale intervallo massimale è definita la soluzione e calcolare $\displaystyle\lim_{t \to 0^+} y(t)$ e $\displaystyle\lim_{t \to +\infty} \frac{y(t)}{e^t}$.

## Correzione

### Parte 1

### Domanda 1

Sia $(a_n)_{n\ge1}$ una successione di numeri reali. Quale delle seguenti affermazioni è vera?

- a) se $a_n \to 0$ allora $\sum (-1)^n a_n$ converge
- b) se $\sum a_n$ converge allora $\sum \vert a_n\vert$ converge
- c) se $\sum \vert a_n\vert$ converge allora $\sum a_n$ converge
- d) se $\sum a_n^2$ converge allora $\sum a_n$ converge

> [!example]- Soluzione
> **c**. Una serie assolutamente convergente è convergente: se $\sum \vert a_n\vert$ converge, le serie delle parti positiva e negativa $a_n^{\pm} = \max(\pm a_n, 0) \leq \vert a_n\vert$ convergono per confronto, e $a_n = a_n^+ - a_n^-$ è la differenza di due serie convergenti.
> - a) Leibniz chiede anche che $\vert a_n\vert$ sia decrescente. Cade con $a_n = \frac{1}{\sqrt n} + \frac{(-1)^n}{n} \to 0$: $\sum (-1)^n a_n = \sum \frac{(-1)^n}{\sqrt n} + \sum \frac1n$ è convergente più divergente, quindi diverge.
> - b) cade con $a_n = \frac{(-1)^n}{n}$: converge (Leibniz), ma $\sum \frac1n$ diverge. Convergere semplicemente non basta.
> - d) cade con $a_n = \frac1n$: $\sum \frac1{n^2}$ converge, $\sum \frac1n$ no.

### Domanda 2

Le soluzioni complesse dell'equazione $z^3 = -8i$ sono:

- a) $\{-2i,\ \sqrt3 + i,\ -\sqrt3 + i\}$
- b) $\{2i,\ \sqrt3 - i,\ -\sqrt3 - i\}$
- c) $\{2,\ -1 + i\sqrt3,\ -1 - i\sqrt3\}$
- d) $\{4i,\ 2\sqrt3 - 2i,\ -2\sqrt3 - 2i\}$

> [!example]- Soluzione
> **b**. Si scrive $-8i = 8\, e^{-i\pi/2}$. Le radici cubiche hanno modulo $\sqrt[3]{8} = 2$ e argomenti $\theta_k = -\frac\pi6 + \frac{2k\pi}3$, $k = 0, 1, 2$, cioè $-\frac\pi6, \frac\pi2, \frac{7\pi}6$. Danno $2\left(\cos\frac\pi6 - i\sin\frac\pi6\right) = \sqrt3 - i$, $2i$ e $-\sqrt3 - i$.
> *Controllo*: $(2i)^3 = 8 i^3 = -8i$.
> - a) sono le radici cubiche di $+8i$: $(-2i)^3 = 8i$.
> - c) sono le radici cubiche di $8$.
> - d) ha le tre radici sul modulo sbagliato: $(4i)^3 = -64i$.

### Domanda 3

Sia $f : [0, +\infty) \to \mathbb{R}$ continua con $\lim_{x \to +\infty} f(x) = 0$. Quale delle seguenti affermazioni è vera?

- a) $f$ ammette massimo
- b) $f$ ammette minimo
- c) $f$ è strettamente decrescente
- d) $f$ ammette massimo oppure minimo

> [!example]- Soluzione
> **d**. Se $f \equiv 0$ ogni punto è sia di massimo sia di minimo. Altrimenti esiste $x_1$ con $f(x_1) = c \neq 0$. Se $c > 0$, per il limite esiste $M > x_1$ con $f(x) < \frac c2$ per $x > M$. Su $[0, M]$, chiuso e limitato, Weierstrass dà un massimo, che è $\geq f(x_1) = c$, quindi è maggiore di tutti i valori su $(M, +\infty)$: è il massimo di $f$ su tutto il dominio. Se $c < 0$ si ragiona allo stesso modo sul minimo.
> - a) cade con $f(x) = -\frac{1}{1+x}$: $\sup f = 0$ non è assunto.
> - b) cade con $f(x) = \frac1{1+x}$: $\inf f = 0$ non è assunto.
> - c) cade con $f(x) = \frac{\sin x}{1+x}$, che tende a $0$ ma oscilla.

### Domanda 4

Quale delle seguenti affermazioni è vera?

- a) se $f$ è derivabile in $(a,b)$ e $f'(x) \geq 0$ per ogni $x \in (a,b)$, allora $f$ è crescente in $(a,b)$
- b) se $f'(x) = 0$ per ogni $x \in (-1,0) \cup (0,1)$, allora $f$ è costante in $(-1,0) \cup (0,1)$
- c) se $f$ è strettamente crescente e derivabile in $\mathbb{R}$, allora $f'(x) > 0$ per ogni $x$
- d) se $\displaystyle\lim_{x\to x_0}\frac{f'(x)}{g'(x)} = \ell$, allora $\displaystyle\lim_{x\to x_0}\frac{f(x)}{g(x)} = \ell$

> [!example]- Soluzione
> **a**. Conseguenza del teorema di Lagrange: per $x_1 < x_2$ in $(a,b)$, $f$ è continua su $[x_1, x_2]$ e derivabile in $(x_1, x_2)$, quindi $f(x_2) - f(x_1) = f'(c)(x_2 - x_1) \geq 0$.
> - b) Lagrange lavora su un intervallo. Il dominio $(-1,0) \cup (0,1)$ non lo è: $f = 0$ per $x < 0$ e $f = 1$ per $x > 0$ ha derivata nulla ma non è costante.
> - c) cade con $f(x) = x^3$: strettamente crescente e derivabile, ma $f'(0) = 0$.
> - d) il Teorema di De L'Hospital richiede una forma indeterminata $\frac00$ o $\frac\infty\infty$. Con $f(x) = 1 + x$ e $g(x) = 2 + x$ in $x_0 = 0$ il rapporto delle derivate vale $1$, ma $\frac{f}{g} \to \frac12$.

### Domanda 5

Sia $f : \mathbb{R} \to \mathbb{R}$ di classe $C^2$ con $f(x) = 1 + 3x - x^2 + o(x^2)$ per $x \to 0$. Quale delle seguenti affermazioni è vera?

- a) $f'(0) = 3$ e $f''(0) = -1$
- b) $f'(0) = 1$ e $f''(0) = 3$
- c) $0$ è un punto di massimo relativo
- d) $f'(0) = 3$ e $f''(0) = -2$

> [!example]- Soluzione
> **d**. Per una $f$ due volte derivabile vale $f(x) = f(0) + f'(0)\,x + \frac{f''(0)}{2}\,x^2 + o(x^2)$, e il polinomio di Taylor di grado $2$ è unico. Il confronto dà $f(0) = 1$, $f'(0) = 3$ e $\frac{f''(0)}{2} = -1$, cioè $f''(0) = -2$.
> - a) dimentica il fattore $\frac12$: il coefficiente di $x^2$ è $\frac{f''(0)}{2}$, non $f''(0)$.
> - b) scambia i coefficienti con il valore $f(0)$.
> - c) cade perché $f'(0) = 3 \neq 0$: per il teorema di Fermat un estremo relativo interno ha derivata nulla.

### Domanda 6

Si consideri $y'' - 3y' + 2y = e^{2t}$. Una soluzione particolare ha la forma, con $a \in \mathbb{R}$:

- a) $a\, e^{2t}$
- b) $a\, t^2 e^{2t}$
- c) $a\, t\, e^{2t}$
- d) $a\, t\, e^{t}$

> [!example]- Soluzione
> **c**. Il termine noto è $e^{2t}$ e l'equazione caratteristica è $\lambda^2 - 3\lambda + 2 = (\lambda - 1)(\lambda - 2) = 0$. Poiché $2$ è radice semplice, c'è risonanza e la soluzione particolare si cerca come $a\, t\, e^{2t}$. Sostituendo: $y' = a e^{2t}(1 + 2t)$, $y'' = a e^{2t}(4 + 4t)$ e
> $$
> y'' - 3y' + 2y = a e^{2t}\left(4 + 4t - 3 - 6t + 2t\right) = a\, e^{2t}
> $$
> che vale $e^{2t}$ per $a = 1$.
> - a) $a e^{2t}$ risolve l'omogenea, quindi il primo membro dà $0$, mai $e^{2t}$.
> - b) $a t^2 e^{2t}$ serve se $2$ fosse radice doppia: qui dà $2a(t+1)e^{2t}$, che non è un multiplo di $e^{2t}$.
> - d) $e^{t}$ è l'altra radice, non quella del termine noto.

### Domanda 7

Sia $f : [1, +\infty) \to \mathbb{R}$ continua e positiva. Quale delle seguenti affermazioni è vera?

- a) se $f(x) \to 0$ per $x \to +\infty$, allora $\displaystyle\int_1^{+\infty} f(x)\, dx$ converge
- b) se $f(x) \sim \dfrac{3}{x^{3/2}}$ per $x \to +\infty$, allora $\displaystyle\int_1^{+\infty} f(x)\, dx$ converge
- c) se $\displaystyle\int_1^{+\infty} f(x)\, dx$ converge, allora $f(x) \to 0$ per $x \to +\infty$
- d) se $\displaystyle\lim_{x \to +\infty} x\, f(x) = 1$, allora $\displaystyle\int_1^{+\infty} f(x)\, dx$ converge

> [!example]- Soluzione
> **b**. Criterio del confronto asintotico per integrali generalizzati: $f$ continua e positiva, $f \sim g$ con $g > 0$. Gli integrali di $f$ e $g$ hanno lo stesso carattere. Qui $g(x) = \frac{3}{x^{3/2}}$ e $\int_1^{+\infty} x^{-3/2} dx$ converge perché $\frac32 > 1$.
> - a) cade con $f(x) = \frac1x$: infinitesima, ma $\int_1^{+\infty}\frac{dx}{x} = +\infty$.
> - c) l'integrale può convergere con $f$ che non tende a $0$: basta una funzione continua con picchi triangolari di altezza $1$ in $x = n$ e base $\frac1{n^2}$, più il termine positivo $e^{-x}$. Ogni picco ha area al più $\frac1{n^2}$, la somma converge, e $f(n) \geq 1$ per ogni $n$.
> - d) cade con $f(x) = \frac1x$: $x f(x) = 1$ ma l'integrale diverge. Serve un esponente maggiore di $1$.

### Domanda 8

Il limite $\displaystyle\lim_{n \to \infty}\left(\frac{n+3}{n-1}\right)^n$ vale:

- a) $e^4$
- b) $e^2$
- c) $e^3$
- d) $1$

> [!example]- Soluzione
> **a**. Forma $1^\infty$. Si scrive $\frac{n+3}{n-1} = \frac{1 + \frac3n}{1 - \frac1n}$, quindi
> $$
> \left(\frac{n+3}{n-1}\right)^n = \frac{\left(1 + \frac3n\right)^n}{\left(1 - \frac1n\right)^n} \to \frac{e^3}{e^{-1}} = e^4
> $$
> usando $\left(1 + \frac an\right)^n \to e^a$ per ogni $a \in \mathbb{R}$.
> - b) calcola $3 - 1 = 2$. Il denominatore $\left(1 - \frac1n\right)^n$ tende a $e^{-1}$ e si divide per esso, quindi l'esponente è $3 - (-1) = 4$.
> - c) tiene solo il numeratore e ignora il denominatore.
> - d) conclude $1$ perché la base tende a $1$: è una forma indeterminata, e la base che tende a $1$ non basta se l'esponente diverge.

### Parte 2

### Esercizio 1

> [!example]- Soluzione (a)
> Termini positivi con $n$ all'esponente: criterio della radice. $\sqrt[n]{a_n} = \left(1 - \frac1n\right)^n \to \frac1e < 1$. La serie **converge**.

> [!example]- Soluzione (b)
> Sia $b_n = \frac{n}{n^\alpha + 1} > 0$. La serie è $\sum (-1)^n b_n$.
> - **$\alpha \leq 1$.** Se $\alpha = 1$, $b_n = \frac{n}{n+1} \to 1$. Se $\alpha < 1$, $b_n \to +\infty$ (per $0 < \alpha < 1$ è $b_n \sim n^{1-\alpha}$, per $\alpha = 0$ vale $\frac n2$, per $\alpha < 0$ è $b_n \sim n$). In ogni caso $(-1)^n b_n \not\to 0$: per la condizione necessaria la serie **non converge**.
> - **$1 < \alpha \leq 2$.** Ora $b_n \to 0$. Come funzione di $t > 0$, la derivata di $\frac{t}{t^\alpha + 1}$ è $\frac{1 - (\alpha - 1)t^\alpha}{(t^\alpha + 1)^2}$, negativa quando $t^\alpha > \frac{1}{\alpha - 1}$: $b_n$ è definitivamente decrescente. Per Leibniz la serie **converge**. Non converge assolutamente: $b_n \sim n^{1-\alpha}$ e $\alpha - 1 \leq 1$, quindi $\sum b_n$ ha lo stesso carattere di una serie armonica generalizzata con esponente $\alpha - 1 \leq 1$ e diverge. Converge **semplicemente ma non assolutamente**.
> - **$\alpha > 2$.** $b_n \sim n^{1-\alpha}$ con $\alpha - 1 > 1$: $\sum b_n$ converge, quindi la serie **converge assolutamente**.
> *Controllo*: per $\alpha = 2$ è $b_n = \frac{n}{n^2+1} \sim \frac1n$, come nella serie armonica alternata.

> [!example]- Soluzione (c)
> Per $n \geq 1$ vale $\sqrt[3]{n^3 + n} > n$, quindi i termini sono positivi. Con lo sviluppo binomiale $(1 + u)^{1/3} = 1 + \frac u3 + o(u)$ e $u = \frac{1}{n^2}$:
> $$
> \sqrt[3]{n^3 + n} - n = n\left[\left(1 + \frac1{n^2}\right)^{1/3} - 1\right] = \frac{1}{3n} + o\!\left(\frac1n\right)
> $$
> Inoltre $\sin\frac1{\sqrt n} \sim \frac{1}{\sqrt n}$. Il termine è asintotico a $\frac{1}{3}\, n^{-3/2}$. Per il confronto asintotico con $\sum \frac1{n^{3/2}}$, che converge ($\frac32 > 1$), la serie **converge**.
> *Controllo*: $\lim n^{3/2} a_n = \frac13$ con sympy.

### Esercizio 2

> [!example]- Soluzione
> **Dominio e segno.** $x \neq -2$. Il numeratore ha $\Delta = 1 - 28 < 0$, quindi è sempre positivo: $f$ non ha zeri e ha il segno di $x + 2$.
>
> **Limiti e asintoti.**
> - $x \to -2^+$: $\frac{9}{0^+} = +\infty$. $x \to -2^-$: $\frac{9}{0^-} = -\infty$. Asintoto verticale $x = -2$.
> - $x \to \pm\infty$: $\frac{f(x)}{x} \to 1$ e dalla divisione $x^2 + x + 7 = (x + 2)(x - 1) + 9$ si ha $f(x) = x - 1 + \frac{9}{x + 2}$, quindi $f(x) - (x - 1) \to 0$. Asintoto obliquo $y = x - 1$ a $\pm\infty$. La curva sta sopra l'asintoto per $x > -2$ e sotto per $x < -2$.
>
> **Derivata.** $f'(x) = 1 - \frac{9}{(x+2)^2} = \frac{(x+2)^2 - 9}{(x+2)^2} = \frac{(x - 1)(x + 5)}{(x + 2)^2}$.
> - $x < -5$: positiva, $f$ crescente;
> - $-5 < x < -2$ e $-2 < x < 1$: negativa, $f$ decrescente;
> - $x > 1$: positiva, $f$ crescente.
>
> **Estremi.** $x = -5$ è massimo relativo con $f(-5) = \frac{25 - 5 + 7}{-3} = -9$. $x = 1$ è minimo relativo con $f(1) = \frac{9}{3} = 3$. Non sono assoluti: $f \to \pm\infty$ agli estremi.
>
> **Immagine.** Su $(-\infty, -2)$: $f$ cresce da $-\infty$ a $-9$, poi decresce da $-9$ a $-\infty$, quindi l'immagine è $(-\infty, -9]$. Su $(-2, +\infty)$: $f$ decresce da $+\infty$ a $3$, poi cresce da $3$ a $+\infty$, quindi l'immagine è $[3, +\infty)$. In tutto $f(D) = (-\infty, -9] \cup [3, +\infty)$.
>
> **Equazione $f(x) = k$.** Nell'immagine: $2$ soluzioni per $k < -9$ e per $k > 3$, $1$ soluzione per $k = -9$ e per $k = 3$, nessuna per $-9 < k < 3$. Controllo algebrico: $f(x) = k$ equivale a $x^2 + (1 - k)x + 7 - 2k = 0$, con discriminante $k^2 + 6k - 27 = (k + 9)(k - 3)$.
>
> **Convessità.** $f''(x) = \frac{18}{(x+2)^3}$: concava per $x < -2$, convessa per $x > -2$. Il cambio di segno avviene in $x = -2$, fuori dal dominio: nessun flesso.

### Esercizio 3

> [!example]- Soluzione (a)
> L'integrando è continuo e positivo su $(0, +\infty)$ e può essere improprio in $0$ e a $+\infty$: serve la convergenza in entrambi.
> - **In $0^+$**: $\arctan(x^2) \sim x^2$ e $\sqrt{1 + x^3} \to 1$, quindi l'integrando è asintotico a $\frac{1}{x^{\alpha - 2}}$. Converge se e solo se $\alpha - 2 < 1$, cioè $\alpha < 3$.
> - **A $+\infty$**: $\arctan(x^2) \to \frac\pi2$ e $\sqrt{1 + x^3} \sim x^{3/2}$, quindi l'integrando è asintotico a $\frac{\pi}{2}\,\frac{1}{x^{\alpha + 3/2}}$. Converge se e solo se $\alpha + \frac32 > 1$, cioè $\alpha > -\frac12$.
>
> L'integrale **converge se e solo se $-\frac12 < \alpha < 3$**.

> [!example]- Soluzione (b)
> Con $u = \sin x$, $du = \cos x\, dx$, e gli estremi $x = 0 \mapsto u = 0$, $x = \frac\pi2 \mapsto u = 1$:
> $$
> \int_0^1 \frac{du}{u^2 - 5u + 6} = \int_0^1 \frac{du}{(u - 2)(u - 3)}
> $$
> Fratti semplici: $\frac{1}{(u-2)(u-3)} = \frac{1}{u - 3} - \frac{1}{u - 2}$, perché $\frac{(u-2) - (u-3)}{(u-2)(u-3)} = \frac{1}{(u-2)(u-3)}$. Per $u \in [0,1]$ vale $u - 3 < 0$ e $u - 2 < 0$, quindi
> $$
> \left[\log\vert u - 3\vert - \log\vert u - 2\vert\right]_0^1 = (\log 2 - \log 1) - (\log 3 - \log 2) = 2\log 2 - \log 3 = \log\frac43
> $$
> *Controllo*: $\log\frac43 \approx 0{,}2877$, uguale al valore numerico dell'integrale.

### Esercizio 4

> [!example]- Soluzione (a)
> Equazione lineare del primo ordine $y' + a(t)\,y = b(t)$ con $a(t) = \frac2t$ e $b(t) = e^t$, continue su $(0, +\infty)$ e $(-\infty, 0)$. Il dato iniziale è in $t_0 = 1$, quindi si lavora su $t > 0$.
> - Una primitiva di $a$ è $A(t) = 2\log t$. Il fattore integrante è $e^{A(t)} = t^2$.
> - Moltiplicando: $\left(t^2\, y\right)' = t^2 e^t$.
> - Per parti due volte: $\int t^2 e^t\, dt = e^t(t^2 - 2t + 2) + c$. Derivando: $e^t(t^2 - 2t + 2) + e^t(2t - 2) = t^2 e^t$.
> - Soluzione generale: $y(t) = \dfrac{e^t(t^2 - 2t + 2) + c}{t^2}$.
> - Condizione iniziale: $y(1) = e\,(1 - 2 + 2) + c = e + c = 0$, quindi $c = -e$.
>
> $$
> y(t) = \frac{e^t(t^2 - 2t + 2) - e}{t^2}
> $$
> *Controllo*: sympy conferma che $y' + \frac2t y - e^t = 0$ e $y(1) = 0$.

> [!example]- Soluzione (b)
> **Intervallo.** I coefficienti $a$ e $b$ sono continui su $(0, +\infty)$, che contiene $t_0 = 1$, e non sono continui in $t = 0$ ($a$ ha un polo). L'intervallo massimale è $(0, +\infty)$.
> **Limite in $0^+$.** Il numeratore tende a $e^0 \cdot 2 - e = 2 - e < 0$ e il denominatore tende a $0^+$: $y(t) \to -\infty$.
> **Limite di $\frac{y}{e^t}$.** $\frac{y(t)}{e^t} = \frac{t^2 - 2t + 2 - e^{1 - t}}{t^2} \to 1$, perché $e^{1-t} \to 0$ e $\frac{t^2 - 2t + 2}{t^2} \to 1$. La soluzione cresce come $e^t$.

### Griglia dei punti

**Parte 1.** Ogni domanda: $+1{,}5$ giusta, $-0{,}5$ sbagliata, $0$ non data. Risposte: 1 c, 2 b, 3 d, 4 a, 5 d, 6 c, 7 b, 8 a. Soglia: $5$ su $12$.

**Parte 2.** La griglia è una stima fatta per questa simulazione, non quella del prof.

| Esercizio | Punto | Cosa si guarda | Punti |
| --- | --- | --- | --- |
| 1 | a | radice e limite $\frac1e$ | 1 |
| 1 | b | $\alpha \leq 1$: condizione necessaria | 0,5 |
| 1 | b | $1 < \alpha \leq 2$: Leibniz e non assoluta | 1,25 |
| 1 | b | $\alpha > 2$: convergenza assoluta | 0,75 |
| 1 | c | sviluppo binomiale | 1 |
| 1 | c | confronto asintotico | 0,5 |
| 2 |  | dominio e limiti, asintoto verticale e obliquo | 1,5 |
| 2 |  | derivata, monotonia, estremi | 1,5 |
| 2 |  | immagine e numero di soluzioni di $f = k$ | 1,25 |
| 2 |  | derivata seconda e convessità | 0,75 |
| 3 | a | studio in $0$ e a $+\infty$ separato | 1,5 |
| 3 | a | esponenti e condizioni su $\alpha$ | 1,5 |
| 3 | b | sostituzione, cambio degli estremi | 0,75 |
| 3 | b | fratti semplici e valore $\log\frac43$ | 1,25 |
| 4 | a | fattore integrante e formula risolutiva | 1,5 |
| 4 | a | integrale per parti due volte | 1 |
| 4 | a | costante dal dato iniziale | 1 |
| 4 | b | intervallo massimale | 0,5 |
| 4 | b | i due limiti | 1 |
