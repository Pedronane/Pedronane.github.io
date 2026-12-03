---
title: Simulazione scritto 5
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

Quinta simulazione di [Analisi Matematica 1](/uni/analisi-1/), la prima sullo **scritto integrale** (8 crocette e 4 esercizi da 5 punti, totale 32). Il programma è tutto il corso: serie, numeri complessi, continuità, derivabilità, Taylor, EDO, integrali. Le domande sono nuove, costruite sui tipi dei temi 2019-2026 (vedi [Report temi passati](/uni/analisi-1/report-temi-passati/)). Le crocette sono quasi tutte «quale affermazione è vera»: servono gli enunciati con le loro ipotesi.

> [!info] Regole
> - **150 minuti**, niente calcolatrice, formulario A4 ammesso. Fai partire il cronometro e non guardare la correzione prima della fine.
> - **Test**: ogni risposta corretta vale $1{,}5$ punti, ogni risposta non data vale $0$ punti, ogni risposta sbagliata vale $-0{,}5$ punti. Il test è superato con almeno $5$ punti su $12$; la parte aperta si corregge solo se il test arriva a $5$.
> - **Esercizi con svolgimento**: $4$ esercizi da $5$ punti, in tutto $20$.

## Testo

### Parte 1 · crocette

### Domanda 1

Sia $(a_n)_{n \geq 1}$ una successione di numeri reali con $a_n \geq 0$ per ogni $n$. Quale delle seguenti affermazioni è vera?

- a) se $\lim_{n \to \infty} \frac{a_{n+1}}{a_n} = 1$, allora $\sum_{n=1}^{\infty} a_n$ diverge
- b) se $\sum_{n=1}^{\infty} a_n^2$ converge, allora $\sum_{n=1}^{\infty} a_n$ converge
- c) se $\sum_{n=1}^{\infty} a_n$ converge, allora $\sum_{n=1}^{\infty} a_n^2$ converge
- d) se $a_n \to 0$, allora $\sum_{n=1}^{\infty} (-1)^n a_n$ converge

### Domanda 2

Quante sono le soluzioni complesse dell'equazione $z^3 = \bar z$?

- a) $5$
- b) $4$
- c) $3$
- d) $6$

### Domanda 3

Sia $f : [0, +\infty) \to \mathbb{R}$ una funzione continua con $f(x) > 0$ per ogni $x \geq 0$ e $\lim_{x \to +\infty} f(x) = 0$. Quale delle seguenti affermazioni è vera?

- a) $f$ è decrescente
- b) $f$ ammette massimo
- c) $f$ ammette minimo
- d) esiste $m > 0$ tale che $f(x) \geq m$ per ogni $x \geq 0$

### Domanda 4

Sia $f : [0, 2] \to \mathbb{R}$ continua in $[0, 2]$ e derivabile in $(0, 2)$, con $f(0) = 0$ e $f(2) = 4$. Quale delle seguenti affermazioni è vera?

- a) $f$ è crescente
- b) esiste $c \in (0, 2)$ tale che $f'(c) = 2$
- c) esiste $c \in (0, 2)$ tale che $f'(c) = 0$
- d) $f$ è convessa

### Domanda 5

Il limite
$$
\lim_{x \to 0} \frac{e^{x^2} - \cos x - \frac32 x^2}{x^4}
$$
vale:

- a) $\frac12$
- b) $\frac{13}{24}$
- c) $\frac{11}{24}$
- d) $-\frac{1}{24}$

### Domanda 6

L'integrale generale dell'equazione differenziale $y'' - 2y' + 5y = 0$ è:

- a) $y(x) = e^{-x}\left(c_1 \cos 2x + c_2 \sin 2x\right)$
- b) $y(x) = c_1 e^{x} + c_2 e^{5x}$
- c) $y(x) = e^{2x}\left(c_1 \cos x + c_2 \sin x\right)$
- d) $y(x) = e^{x}\left(c_1 \cos 2x + c_2 \sin 2x\right)$

### Domanda 7

Sia $f : \mathbb{R} \to \mathbb{R}$ continua e sia $G(x) = \displaystyle\int_0^{x^2} f(t)\, dt$. Allora $G$ è derivabile e per ogni $x \in \mathbb{R}$ vale:

- a) $G'(x) = f(x^2)$
- b) $G'(x) = 2x f(x)$
- c) $G'(x) = 2x f(x^2)$
- d) $G'(x) = x^2 f(x^2)$

### Domanda 8

Quale delle seguenti uguaglianze è corretta?

- a) $\displaystyle\lim_{x \to 0} \frac{1 - \cos x}{x} = \frac12$
- b) $\displaystyle\lim_{x \to 0} \frac{\tan x - \sin x}{x^3} = \frac12$
- c) $\displaystyle\lim_{x \to 0} \frac{\sin x}{x^2} = 1$
- d) $\displaystyle\lim_{x \to +\infty} \left(1 + \frac1x\right)^{x^2} = e$

### Parte 2 · esercizi

### Esercizio 1 · 5 punti

Determinare il carattere delle seguenti serie.

**(a)** (1,5 punti) $\displaystyle\sum_{n=1}^{\infty} \frac{3^n\, n!}{n^n}$

**(b)** (2 punti) $\displaystyle\sum_{n=1}^{\infty} n^{\alpha}\left(\frac1n - \sin\frac1n\right)$, al variare di $\alpha \in \mathbb{R}$.

**(c)** (1,5 punti) $\displaystyle\sum_{n=1}^{\infty} (-1)^n \log\left(1 + \frac{1}{\sqrt n}\right)$. Dire se converge semplicemente e se converge assolutamente.

### Esercizio 2 · 5 punti

Si consideri la funzione
$$
f(x) = x + \sqrt{x^2 - 1}.
$$

1. Determinare il dominio di $f$ e i limiti agli estremi, con gli eventuali asintoti (anche obliqui).
2. Calcolare $f'$, studiare la monotonia e trovare gli estremi relativi e assoluti.
3. Determinare l'immagine di $f$.
4. Studiare la convessità, e dire per quali $\alpha \in \mathbb{R}$ l'equazione $f(x) = \alpha$ ha soluzione e quante.

### Esercizio 3 · 5 punti

**(a)** (3 punti) Determinare per quali $\alpha \in \mathbb{R}$ converge l'integrale generalizzato
$$
\int_0^{+\infty} \frac{\arctan x}{x^{\alpha}}\, dx.
$$

**(b)** (2 punti) Calcolare
$$
\int_0^{\pi/3} \sin^3 x\, dx.
$$

### Esercizio 4 · 5 punti

Al variare di $a, b \in \mathbb{R}$ si consideri
$$
f(x) := \begin{cases} \dfrac{e^{3x} - 1 - a x}{x} & \text{se } x > 0 \\[2mm] b \cos x + a \sin x & \text{se } x \leq 0 \end{cases}
$$

**(a)** (1,5 punti) Determinare per quali $a, b$ la funzione $f$ è continua in $\mathbb{R}$.

**(b)** (2,5 punti) Determinare per quali $a, b$ la funzione $f$ è derivabile in $\mathbb{R}$.

**(c)** (1 punto) Per i valori trovati in (b), scrivere l'equazione della retta tangente al grafico di $f$ nel punto di ascissa $0$.

## Correzione

### Parte 1

### Domanda 1

Sia $(a_n)_{n \geq 1}$ una successione di numeri reali con $a_n \geq 0$ per ogni $n$. Quale delle seguenti affermazioni è vera?

- a) se $\lim_{n \to \infty} \frac{a_{n+1}}{a_n} = 1$, allora $\sum_{n=1}^{\infty} a_n$ diverge
- b) se $\sum_{n=1}^{\infty} a_n^2$ converge, allora $\sum_{n=1}^{\infty} a_n$ converge
- c) se $\sum_{n=1}^{\infty} a_n$ converge, allora $\sum_{n=1}^{\infty} a_n^2$ converge
- d) se $a_n \to 0$, allora $\sum_{n=1}^{\infty} (-1)^n a_n$ converge

> [!example]- Soluzione
> **c**. Se $\sum a_n$ converge, per la condizione necessaria $a_n \to 0$, quindi da un certo indice in poi $0 \leq a_n \leq 1$ e $0 \leq a_n^2 \leq a_n$. Per il criterio del confronto fra serie a termini non negativi, $\sum a_n^2$ converge.
> - a) con $a_n = \frac{1}{n^2}$ il rapporto tende a $1$ e la serie converge: quando il limite del rapporto è $1$ il criterio non decide.
> - b) con $a_n = \frac1n$ la serie $\sum \frac{1}{n^2}$ converge e $\sum \frac1n$ diverge. L'implicazione vera è quella inversa (la c).
> - d) il criterio di Leibnitz chiede anche che $a_n$ sia decrescente. Con $a_n = \frac1n$ per $n$ pari e $a_n = \frac{1}{n^2}$ per $n$ dispari (da $n = 2$), $a_n \to 0$ ma $\sum (-1)^n a_n = \sum_{n \text{ pari}} \frac1n - \sum_{n \text{ dispari}} \frac{1}{n^2}$ diverge a $+\infty$: la prima serie diverge e la seconda converge.

### Domanda 2

Quante sono le soluzioni complesse dell'equazione $z^3 = \bar z$?

- a) $5$
- b) $4$
- c) $3$
- d) $6$

> [!example]- Soluzione
> **a**. $z = 0$ è soluzione. Per $z \neq 0$ scrivo $z = \rho e^{i\theta}$, quindi $\bar z = \rho e^{-i\theta}$ e l'equazione diventa $\rho^3 e^{3i\theta} = \rho e^{-i\theta}$.
> - Moduli: $\rho^3 = \rho$, cioè $\rho = 1$.
> - Argomenti: $3\theta = -\theta + 2k\pi$, cioè $\theta = k\frac\pi2$, con $k = 0, 1, 2, 3$ per gli argomenti distinti.
> - Le soluzioni sono $0, 1, i, -1, -i$: cinque in tutto.
> - b) dimentica $z = 0$, che risolve l'equazione ($0 = 0$).
> - c) e d) vengono dal grado $3$ o da argomenti sbagliati: l'equazione non è un polinomio in $z$ e il conteggio per grado non vale, perché c'è $\bar z$.

### Domanda 3

Sia $f : [0, +\infty) \to \mathbb{R}$ una funzione continua con $f(x) > 0$ per ogni $x \geq 0$ e $\lim_{x \to +\infty} f(x) = 0$. Quale delle seguenti affermazioni è vera?

- a) $f$ è decrescente
- b) $f$ ammette massimo
- c) $f$ ammette minimo
- d) esiste $m > 0$ tale che $f(x) \geq m$ per ogni $x \geq 0$

> [!example]- Soluzione
> **b**. Teorema di Weierstrass: una funzione continua su un intervallo chiuso e limitato ha massimo e minimo. L'intervallo qui è illimitato, quindi si riduce a un intervallo limitato. Poiché $f(0) > 0$ e $f \to 0$, esiste $R > 0$ con $f(x) < f(0)$ per $x > R$. Su $[0, R]$ Weierstrass dà un massimo $M \geq f(0)$, e fuori da $[0, R]$ si ha $f < f(0) \leq M$. Quindi $M$ è il massimo su tutto $[0, +\infty)$.
> - a) cade con $f(x) = \frac{2 + \sin x}{1 + x}$, che è positiva, continua, tende a $0$ e oscilla (non è monotona).
> - c) e d) cadono con $f(x) = \frac{1}{1 + x}$: è positiva, ma l'estremo inferiore è $0$ e non è raggiunto.

### Domanda 4

Sia $f : [0, 2] \to \mathbb{R}$ continua in $[0, 2]$ e derivabile in $(0, 2)$, con $f(0) = 0$ e $f(2) = 4$. Quale delle seguenti affermazioni è vera?

- a) $f$ è crescente
- b) esiste $c \in (0, 2)$ tale che $f'(c) = 2$
- c) esiste $c \in (0, 2)$ tale che $f'(c) = 0$
- d) $f$ è convessa

> [!example]- Soluzione
> **b**. Teorema di Lagrange: se $f$ è continua in $[a, b]$ e derivabile in $(a, b)$, esiste $c \in (a, b)$ con $f'(c) = \frac{f(b) - f(a)}{b - a}$. Qui il rapporto vale $\frac{4 - 0}{2 - 0} = 2$.
> - a) cade con $f(x) = 2x + 2\sin(\pi x)$: $f(0) = 0$, $f(2) = 4$ e $f'(1) = 2 - 2\pi < 0$.
> - c) cade con $f(x) = 2x$, che ha $f' \equiv 2$. Il teorema di Rolle servirebbe con $f(0) = f(2)$, e qui non è così.
> - d) cade con $f(x) = 4x - x^2$: $f(0) = 0$, $f(2) = 4$ e $f'' = -2 < 0$.

### Domanda 5

Il limite
$$
\lim_{x \to 0} \frac{e^{x^2} - \cos x - \frac32 x^2}{x^4}
$$
vale:

- a) $\frac12$
- b) $\frac{13}{24}$
- c) $\frac{11}{24}$
- d) $-\frac{1}{24}$

> [!example]- Soluzione
> **c**. Sviluppo con Taylor di Peano in $0$ fino a $x^4$: $e^{x^2} = 1 + x^2 + \frac{x^4}{2} + o(x^4)$ (si sostituisce $t = x^2$ in $e^t = 1 + t + \frac{t^2}{2} + \dots$) e $\cos x = 1 - \frac{x^2}{2} + \frac{x^4}{24} + o(x^4)$. Il numeratore diventa
> $$
> 1 + x^2 + \frac{x^4}{2} - 1 + \frac{x^2}{2} - \frac{x^4}{24} - \frac32 x^2 + o(x^4) = \left(\frac12 - \frac{1}{24}\right) x^4 + o(x^4) = \frac{11}{24}x^4 + o(x^4).
> $$
> I termini in $x^2$ si cancellano ($1 + \frac12 - \frac32 = 0$) e il limite è $\frac{11}{24}$.
> - a) dimentica il termine $\frac{x^4}{24}$ del coseno.
> - b) sbaglia il segno del termine in $x^4$ del coseno: $\frac12 + \frac{1}{24}$.
> - d) dimentica il termine $\frac{x^4}{2}$ dell'esponenziale.

### Domanda 6

L'integrale generale dell'equazione differenziale $y'' - 2y' + 5y = 0$ è:

- a) $y(x) = e^{-x}\left(c_1 \cos 2x + c_2 \sin 2x\right)$
- b) $y(x) = c_1 e^{x} + c_2 e^{5x}$
- c) $y(x) = e^{2x}\left(c_1 \cos x + c_2 \sin x\right)$
- d) $y(x) = e^{x}\left(c_1 \cos 2x + c_2 \sin 2x\right)$

> [!example]- Soluzione
> **d**. L'equazione è lineare omogenea a coefficienti costanti. L'equazione caratteristica $\lambda^2 - 2\lambda + 5 = 0$ ha $\Delta = 4 - 20 = -16 < 0$ e radici $\lambda = 1 \pm 2i$. Con radici complesse $\alpha \pm i\beta$ la soluzione generale è $e^{\alpha x}(c_1 \cos\beta x + c_2 \sin\beta x)$, qui con $\alpha = 1$, $\beta = 2$.
> - a) sbaglia il segno della parte reale ($-1$ invece di $+1$).
> - b) è la forma delle radici reali distinte: vale per $y'' - 6y' + 5y = 0$.
> - c) scambia parte reale e parte immaginaria.

### Domanda 7

Sia $f : \mathbb{R} \to \mathbb{R}$ continua e sia $G(x) = \displaystyle\int_0^{x^2} f(t)\, dt$. Allora $G$ è derivabile e per ogni $x \in \mathbb{R}$ vale:

- a) $G'(x) = f(x^2)$
- b) $G'(x) = 2x f(x)$
- c) $G'(x) = 2x f(x^2)$
- d) $G'(x) = x^2 f(x^2)$

> [!example]- Soluzione
> **c**. Teorema fondamentale del calcolo integrale: se $f$ è continua, $F(u) = \int_0^u f(t)\, dt$ è derivabile e $F'(u) = f(u)$. Qui $G(x) = F(x^2)$, quindi per la derivata di una composta $G'(x) = F'(x^2) \cdot 2x = 2x f(x^2)$. La continuità di $f$ è l'ipotesi che serve a derivare $F$.
> - a) dimentica la derivata dell'estremo $x^2$.
> - b) deriva l'estremo ma valuta $f$ in $x$ invece che in $x^2$.
> - d) usa l'estremo $x^2$ al posto della sua derivata $2x$.

### Domanda 8

Quale delle seguenti uguaglianze è corretta?

- a) $\displaystyle\lim_{x \to 0} \frac{1 - \cos x}{x} = \frac12$
- b) $\displaystyle\lim_{x \to 0} \frac{\tan x - \sin x}{x^3} = \frac12$
- c) $\displaystyle\lim_{x \to 0} \frac{\sin x}{x^2} = 1$
- d) $\displaystyle\lim_{x \to +\infty} \left(1 + \frac1x\right)^{x^2} = e$

> [!example]- Soluzione
> **b**. Si scrive $\tan x - \sin x = \sin x\left(\frac{1}{\cos x} - 1\right) = \sin x \cdot \frac{1 - \cos x}{\cos x}$, quindi
> $$
> \frac{\tan x - \sin x}{x^3} = \frac{\sin x}{x} \cdot \frac{1 - \cos x}{x^2} \cdot \frac{1}{\cos x} \to 1 \cdot \frac12 \cdot 1 = \frac12.
> $$
> - a) $\frac{1 - \cos x}{x} = x \cdot \frac{1 - \cos x}{x^2} \to 0 \cdot \frac12 = 0$: il limite notevole ha $x^2$ al denominatore.
> - c) $\frac{\sin x}{x^2} = \frac{\sin x}{x} \cdot \frac1x$ vale circa $\frac1x$: tende a $+\infty$ da destra e a $-\infty$ da sinistra, il limite non esiste.
> - d) $\left(1 + \frac1x\right)^{x^2} = \left[\left(1 + \frac1x\right)^x\right]^x$ ha base che tende a $e$ ed esponente che tende a $+\infty$: il limite è $+\infty$.

### Esercizio 1

> [!example]- Soluzione (a)
> I termini $a_n = \frac{3^n n!}{n^n}$ sono positivi e compaiono un fattoriale e una potenza $n$-esima: criterio del rapporto.
> $$
> \frac{a_{n+1}}{a_n} = \frac{3^{n+1}(n+1)!}{(n+1)^{n+1}} \cdot \frac{n^n}{3^n n!} = 3 \cdot \frac{n^n}{(n+1)^n} = \frac{3}{\left(1 + \frac1n\right)^n} \to \frac3e.
> $$
> Poiché $e < 3$, il limite $\frac3e$ è maggiore di $1$ (circa $1{,}10$). Per il criterio del rapporto la serie **diverge** a $+\infty$.

> [!example]- Soluzione (b)
> Per ogni $\alpha$ i termini sono positivi, perché $\sin t < t$ per $t > 0$, quindi si può usare il confronto asintotico. Dallo sviluppo $\sin t = t - \frac{t^3}{6} + o(t^3)$ con $t = \frac1n$, cioè dal limite $\frac{t - \sin t}{t^3} \to \frac16$:
> $$
> \frac{n^{\alpha}\left(\frac1n - \sin\frac1n\right)}{n^{\alpha - 3}} = \frac{\frac1n - \sin\frac1n}{\frac{1}{n^3}} \to \frac16 \in (0, +\infty).
> $$
> La serie ha lo stesso carattere di $\sum \frac{1}{n^{3 - \alpha}}$, che converge se e solo se $3 - \alpha > 1$.
> La serie converge se e solo se $\alpha < 2$ e diverge a $+\infty$ per $\alpha \geq 2$.

> [!example]- Soluzione (c)
> Sia $b_n = \log\left(1 + \frac{1}{\sqrt n}\right)$, positivo.
> - **Convergenza assoluta.** $\vert (-1)^n b_n\vert = b_n$ e $\frac{b_n}{1/\sqrt n} \to 1$ (limite notevole $\frac{\log(1 + t)}{t} \to 1$). Per il confronto asintotico $\sum b_n$ ha il carattere di $\sum \frac{1}{\sqrt n}$, che diverge (serie armonica generalizzata con esponente $\frac12 \leq 1$). Non c'è convergenza assoluta.
> - **Convergenza semplice.** Criterio di Leibnitz: $b_n \to 0$ perché $\frac{1}{\sqrt n} \to 0$, e $b_n$ è decrescente perché $\frac{1}{\sqrt n}$ decresce e il logaritmo è crescente.
> - La serie converge semplicemente, non assolutamente.

### Esercizio 2

> [!example]- Soluzione
> **1. Dominio e limiti.** Serve $x^2 - 1 \geq 0$: dominio $(-\infty, -1] \cup [1, +\infty)$. Per $x \to +\infty$ si ha $f(x) \to +\infty$ e $\frac{f(x)}{x} = 1 + \sqrt{1 - \frac{1}{x^2}} \to 2$. Inoltre
> $$
> f(x) - 2x = \sqrt{x^2 - 1} - x = \frac{-1}{\sqrt{x^2 - 1} + x} \to 0,
> $$
> quindi $y = 2x$ è asintoto obliquo a $+\infty$.
> Per $x \to -\infty$ si moltiplica e si divide per $x - \sqrt{x^2 - 1}$: $(x + \sqrt{x^2 - 1})(x - \sqrt{x^2 - 1}) = x^2 - (x^2 - 1) = 1$, quindi
> $$
> f(x) = \frac{1}{x - \sqrt{x^2 - 1}} \to 0^-,
> $$
> perché il denominatore tende a $-\infty$. Asintoto orizzontale $y = 0$ a $-\infty$ (e $f < 0$ per $x < -1$).
>
> **2. Derivata.** Per $\vert x\vert > 1$:
> $$
> f'(x) = 1 + \frac{x}{\sqrt{x^2 - 1}} = \frac{\sqrt{x^2 - 1} + x}{\sqrt{x^2 - 1}}.
> $$
> - Per $x > 1$ il numeratore è positivo: $f' > 0$.
> - Per $x < -1$ vale $\sqrt{x^2 - 1} < \vert x\vert = -x$, quindi il numeratore è negativo: $f' < 0$.
> - $f'$ non si annulla mai. In $\pm 1$ la tangente è verticale: $f'(x) \to +\infty$ per $x \to 1^+$ e $f'(x) \to -\infty$ per $x \to -1^-$.
>
> $f$ è strettamente decrescente su $(-\infty, -1]$ e strettamente crescente su $[1, +\infty)$.
>
> **Estremi.** $f(-1) = -1$ e $f(1) = 1$. Su $(-\infty, -1)$ vale $f > -1$ (è decrescente verso $-1$), su $[1, +\infty)$ vale $f \geq 1$. Quindi $x = -1$ è punto di **minimo assoluto**, con $\min f = -1$. $x = 1$ è un punto di minimo relativo, non assoluto. Non esiste massimo: $\sup f = +\infty$.
>
> **3. Immagine.** Su $(-\infty, -1]$, $f$ è continua e strettamente decrescente da $0^-$ (non raggiunto) a $-1$ (raggiunto): immagine $[-1, 0)$. Su $[1, +\infty)$ è continua e strettamente crescente da $1$ a $+\infty$: immagine $[1, +\infty)$. Per il teorema dei valori intermedi:
> $$
> f(D) = [-1, 0) \cup [1, +\infty).
> $$
>
> **4. Convessità.** Derivo ancora:
> $$
> f''(x) = \frac{1}{\sqrt{x^2 - 1}} - \frac{x^2}{(x^2 - 1)^{3/2}} = \frac{(x^2 - 1) - x^2}{(x^2 - 1)^{3/2}} = -\frac{1}{(x^2 - 1)^{3/2}}.
> $$
> Vale $f'' < 0$ in tutto $\vert x\vert > 1$: $f$ è concava su ciascun ramo e non ci sono flessi.
> Soluzioni di $f(x) = \alpha$: per $\alpha \in [-1, 0)$ una sola (sul ramo sinistro), per $\alpha \in [1, +\infty)$ una sola (sul ramo destro), per $\alpha < -1$ e per $\alpha \in [0, 1)$ nessuna.

### Esercizio 3

> [!example]- Soluzione (a)
> Per $x > 0$ l'integranda è continua e positiva, quindi si studiano separatamente gli estremi $0$ e $+\infty$: $\int_0^{+\infty} = \int_0^1 + \int_1^{+\infty}$, e l'integrale converge se e solo se convergono entrambi.
> - **Vicino a $0$.** $\arctan x \sim x$, quindi l'integranda è asintotica a $\frac{1}{x^{\alpha - 1}}$. Per il confronto asintotico, $\int_0^1 \frac{dx}{x^{\alpha - 1}}$ converge se e solo se $\alpha - 1 < 1$, cioè $\alpha < 2$.
> - **Vicino a $+\infty$.** $\arctan x \to \frac\pi2$, quindi l'integranda è asintotica a $\frac\pi2 \cdot \frac{1}{x^{\alpha}}$ e $\int_1^{+\infty} \frac{dx}{x^{\alpha}}$ converge se e solo se $\alpha > 1$.
> - L'integrale converge se e solo se $1 < \alpha < 2$.

> [!example]- Soluzione (b)
> Potenza dispari del seno: si stacca un $\sin x$ e si usa $\sin^2 x = 1 - \cos^2 x$, con la sostituzione $u = \cos x$, $du = -\sin x\,dx$:
> $$
> \int \sin^3 x\,dx = \int (1 - \cos^2 x)\sin x\,dx = -\cos x + \frac{\cos^3 x}{3}.
> $$
> Con $\cos 0 = 1$ e $\cos\frac\pi3 = \frac12$:
> $$
> \left[-\cos x + \frac{\cos^3 x}{3}\right]_0^{\pi/3} = \left(-\frac12 + \frac1{24}\right) - \left(-1 + \frac13\right) = -\frac{11}{24} + \frac23 = \frac{5}{24}.
> $$

### Esercizio 4

> [!example]- Soluzione (a)
> Per $x \neq 0$ la funzione è continua per ogni $a, b$ (composizione e quoziente di funzioni continue, con $x \neq 0$ al denominatore). Resta $x = 0$, dove $f(0) = b \cos 0 + a \sin 0 = b$.
> - Da sinistra $f$ è continua: il limite è $b$.
> - Da destra, con il limite notevole $\frac{e^{3x} - 1}{x} \to 3$:
> $$
> \lim_{x \to 0^+} \left(\frac{e^{3x} - 1}{x} - a\right) = 3 - a.
> $$
> $f$ è continua in $\mathbb{R}$ se e solo se $b = 3 - a$.

> [!example]- Soluzione (b)
> La derivabilità implica la continuità, quindi serve $b = 3 - a$ e si usano i rapporti incrementali con $f(0) = b = 3 - a$.
>
> **Derivata destra.**
> $$
> \lim_{x \to 0^+} \frac{f(x) - f(0)}{x} = \lim_{x \to 0^+} \frac{\frac{e^{3x} - 1 - ax}{x} - (3 - a)}{x} = \lim_{x \to 0^+} \frac{e^{3x} - 1 - 3x}{x^2} = 9 \cdot \frac12 = \frac92,
> $$
> con il limite notevole $\frac{e^t - 1 - t}{t^2} \to \frac12$ per $t = 3x$ (e $\frac{1}{x^2} = \frac{9}{t^2}$).
>
> **Derivata sinistra.**
> $$
> \lim_{x \to 0^-} \frac{b \cos x + a \sin x - b}{x} = b \cdot \lim_{x \to 0^-} \frac{\cos x - 1}{x} + a \cdot \lim_{x \to 0^-} \frac{\sin x}{x} = 0 + a = a.
> $$
>
> Servono $a = \frac92$ e $b = 3 - \frac92 = -\frac32$. Per questi valori $f$ è derivabile anche in $0$ e $f'(0) = \frac92$.

> [!example]- Soluzione (c)
> Con $a = \frac92$ e $b = -\frac32$: $f(0) = b = -\frac32$ e $f'(0) = \frac92$. La retta tangente è
> $$
> y = f(0) + f'(0)\, x = -\frac32 + \frac92 x.
> $$

### Griglia dei punti

**Parte 1.** Ogni domanda: $+1{,}5$ giusta, $-0{,}5$ sbagliata, $0$ non data. Risposte: 1 c, 2 a, 3 b, 4 b, 5 c, 6 d, 7 c, 8 b. Soglia: $5$ su $12$.

**Parte 2.** La griglia è una stima fatta per questa simulazione, non quella del prof.

| Esercizio | Punto | Cosa si guarda | Punti |
| --- | --- | --- | --- |
| 1 | a | rapporto calcolato e limite $\frac3e$ | 1 |
| 1 | a | confronto con $1$ e divergenza | 0,5 |
| 1 | b | confronto asintotico con $\sum \frac{1}{n^{3 - \alpha}}$ | 1,5 |
| 1 | b | condizione $\alpha < 2$ | 0,5 |
| 1 | c | non converge assolutamente | 0,5 |
| 1 | c | Leibnitz con ipotesi verificate | 1 |
| 2 | 1 | dominio | 0,5 |
| 2 | 1 | limiti e asintoto obliquo a $+\infty$ | 1 |
| 2 | 1 | asintoto orizzontale a $-\infty$ | 0,5 |
| 2 | 2 | derivata e segno sui due rami | 1 |
| 2 | 2 | estremi relativi e assoluti | 0,5 |
| 2 | 3 | immagine | 0,5 |
| 2 | 4 | derivata seconda e concavità | 0,5 |
| 2 | 4 | numero di soluzioni di $f = \alpha$ | 0,5 |
| 3 | a | studio separato di $0$ e $+\infty$ | 1 |
| 3 | a | asintotici corretti e confronto con $\frac{1}{x^s}$ | 1 |
| 3 | a | intervallo $1 < \alpha < 2$ | 1 |
| 3 | b | riscrittura con $\sin^2 = 1 - \cos^2$ e sostituzione | 1 |
| 3 | b | primitiva e valore $\frac{5}{24}$ | 1 |
| 4 | a | continuità fuori da $0$ e condizione $b = 3 - a$ | 1,5 |
| 4 | b | derivata destra $\frac92$ | 1 |
| 4 | b | derivata sinistra $a$ | 1 |
| 4 | b | valori $a = \frac92$, $b = -\frac32$ | 0,5 |
| 4 | c | retta tangente | 1 |
