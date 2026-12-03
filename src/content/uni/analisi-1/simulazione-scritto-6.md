---
title: Simulazione scritto 6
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

Sesta simulazione di [Analisi Matematica 1](/uni/analisi-1/) e seconda sullo **scritto integrale** (8 crocette e 4 esercizi da 5 punti, totale 32), dopo [Simulazione scritto 5](/uni/simulazioni/analisi-1/simulazione-scritto-5/). Programma di tutto il corso. Le domande sono nuove, costruite sui tipi dei temi 2019-2026 (vedi [Report temi passati](/uni/analisi-1/report-temi-passati/)): crocette quasi tutte «quale affermazione è vera», con le ipotesi dei teoremi e i controesempi nelle opzioni sbagliate.

> [!info] Regole
> - **150 minuti**, niente calcolatrice, formulario A4 ammesso. Fai partire il cronometro e non guardare la correzione prima della fine.
> - **Test**: ogni risposta corretta vale $1{,}5$ punti, ogni risposta non data vale $0$ punti, ogni risposta sbagliata vale $-0{,}5$ punti. Il test è superato con almeno $5$ punti su $12$; la parte aperta si corregge solo se il test arriva a $5$.
> - **Esercizi con svolgimento**: $4$ esercizi da $5$ punti, in tutto $20$.

## Testo

### Parte 1 · crocette

### Domanda 1

Sia $(a_n)_{n \geq 1}$ una successione di numeri reali tale che la serie $\sum_{n=1}^{\infty} (-1)^n a_n$ converge. Quale delle seguenti affermazioni è vera?

- a) $\sum_{n=1}^{\infty} a_n$ converge
- b) $a_n \geq 0$ da un certo indice in poi
- c) $a_n \to 0$
- d) $(a_n)$ è decrescente da un certo indice in poi

### Domanda 2

Siano $z_1, \dots, z_6$ le soluzioni complesse dell'equazione $z^6 = -64$. Quale delle seguenti affermazioni è vera?

- a) $z = 2$ e $z = -2$ sono soluzioni
- b) esattamente due delle soluzioni sono numeri immaginari puri
- c) il prodotto $z_1 z_2 \cdots z_6$ vale $-64$
- d) la somma $z_1 + z_2 + \cdots + z_6$ vale $64$

### Domanda 3

Sia $f : \mathbb{R} \to \mathbb{R}$ una funzione continua e periodica, di periodo $T > 0$. Quale delle seguenti affermazioni è vera?

- a) $f$ è limitata e ammette massimo e minimo
- b) $f$ è derivabile
- c) $f$ è iniettiva
- d) $f$ ha almeno uno zero

### Domanda 4

Sia $f : \mathbb{R} \to \mathbb{R}$ e sia $x_0$ un punto di minimo relativo per $f$. Quale delle seguenti affermazioni è vera?

- a) $f$ è derivabile in $x_0$
- b) $f'(x_0) = 0$
- c) se $f$ è due volte derivabile in $x_0$, allora $f''(x_0) > 0$
- d) se $f$ è derivabile in $x_0$, allora $f'(x_0) = 0$

### Domanda 5

Per $x \to 0$, quale delle seguenti affermazioni è vera?

- a) $\sin x - x \sim x^3$
- b) $1 - \cos x = o(x)$
- c) $e^x - 1 \sim x^2$
- d) $x^2 + x = o(x)$

### Domanda 6

Si consideri l'equazione $y'' - 3y' + 2y = e^{x}$. Quale delle seguenti è la forma di una soluzione particolare, con $A \in \mathbb{R}$ da determinare?

- a) $y(x) = A e^{x}$
- b) $y(x) = A x e^{x}$
- c) $y(x) = A x^2 e^{x}$
- d) $y(x) = A e^{2x}$

### Domanda 7

Sia $f : [0, 1] \to \mathbb{R}$. Quale delle seguenti affermazioni è vera?

- a) se $f$ è limitata, allora è integrabile secondo Riemann
- b) se $f$ è integrabile secondo Riemann, allora è continua
- c) se $f$ è continua, allora è integrabile secondo Riemann
- d) se $f$ è integrabile secondo Riemann, allora ammette una primitiva su $[0, 1]$

### Domanda 8

Sia $f : [0, 1] \to \mathbb{R}$ una funzione. Quale delle seguenti affermazioni è vera?

- a) se $f$ è continua e iniettiva, allora è strettamente monotona
- b) se $f$ è strettamente crescente, allora $f'(x) > 0$ per ogni $x \in (0, 1)$
- c) se $f$ è invertibile e derivabile, allora $f^{-1}$ è derivabile
- d) se $f$ è derivabile e $f'(x) \geq 0$ per ogni $x \in (0, 1)$, allora $f$ è iniettiva

### Parte 2 · esercizi

### Esercizio 1 · 5 punti

Determinare il carattere delle seguenti serie.

**(a)** (1,5 punti) $\displaystyle\sum_{n=1}^{\infty} \frac{1}{3^n}\left(1 + \frac1n\right)^{n^2}$

**(b)** (2 punti) $\displaystyle\sum_{n=2}^{\infty} \frac{1}{n\,(\log n)^{\alpha}}$, al variare di $\alpha \in \mathbb{R}$.

**(c)** (1,5 punti) $\displaystyle\sum_{n=1}^{\infty} (-1)^n \frac{n^2}{n^3 + 1}$. Dire se converge semplicemente e se converge assolutamente.

### Esercizio 2 · 5 punti

Si consideri la funzione
$$
f(x) = x\, e^{1/x}.
$$

1. Determinare il dominio di $f$ e i limiti agli estremi del dominio, con gli eventuali asintoti (anche obliqui).
2. Calcolare $f'$, studiare la monotonia e trovare gli estremi relativi e assoluti.
3. Determinare l'immagine di $f$.
4. Studiare la convessità e gli eventuali flessi, e dire per quali $\alpha \in \mathbb{R}$ l'equazione $f(x) = \alpha$ ha soluzione e quante.

### Esercizio 3 · 5 punti

**(a)** (3 punti) Determinare per quali $\alpha \in \mathbb{R}$ converge l'integrale generalizzato
$$
\int_0^{+\infty} \frac{\log(1 + x)}{x^{\alpha}\,(1 + x)}\, dx.
$$

**(b)** (2 punti) Calcolare
$$
\int_1^{e} x^2 \log x\, dx.
$$

### Esercizio 4 · 5 punti

**(a)** (2 punti) Determinare l'ordine di infinitesimo e la parte principale, per $x \to 0$, di
$$
f(x) = e^{x}\sin x - x - x^2.
$$

**(b)** (2 punti) Al variare di $\alpha \in \mathbb{R}$, determinare l'ordine di infinitesimo e la parte principale, per $x \to 0$, di
$$
h_\alpha(x) = \log(\cos x) + \alpha x^2.
$$

**(c)** (1 punto) Calcolare
$$
\lim_{x \to 0} \frac{e^{x}\sin x - x - x^2}{x\,(1 - \cos x)}.
$$

## Correzione

### Parte 1

### Domanda 1

Sia $(a_n)_{n \geq 1}$ una successione di numeri reali tale che la serie $\sum_{n=1}^{\infty} (-1)^n a_n$ converge. Quale delle seguenti affermazioni è vera?

- a) $\sum_{n=1}^{\infty} a_n$ converge
- b) $a_n \geq 0$ da un certo indice in poi
- c) $a_n \to 0$
- d) $(a_n)$ è decrescente da un certo indice in poi

> [!example]- Soluzione
> **c**. Condizione necessaria per la convergenza: se $\sum b_n$ converge, allora $b_n \to 0$. Qui $b_n = (-1)^n a_n$ e $\vert b_n\vert = \vert a_n\vert \to 0$, quindi $a_n \to 0$.
> - a) con $a_n = \frac1n$ la serie $\sum \frac{(-1)^n}{n}$ converge (Leibnitz) ma $\sum \frac1n$ diverge.
> - b) con $a_n = -\frac1n$ la serie $\sum \frac{(-1)^{n+1}}{n}$ converge e $a_n < 0$ per ogni $n$.
> - d) con $a_n = \frac1n + \frac{(-1)^n}{n^2}$ la serie $\sum (-1)^n a_n = \sum \frac{(-1)^n}{n} + \sum \frac{1}{n^2}$ converge (somma di due convergenti), ma $a_n - a_{n+1} = \frac{1}{n(n+1)} + (-1)^n\left(\frac{1}{n^2} + \frac{1}{(n+1)^2}\right)$ è positivo per $n$ pari e negativo per $n$ dispari: $a_n$ non è monotona da nessun indice in poi. Leibnitz dà una condizione sufficiente, non necessaria.

### Domanda 2

Siano $z_1, \dots, z_6$ le soluzioni complesse dell'equazione $z^6 = -64$. Quale delle seguenti affermazioni è vera?

- a) $z = 2$ e $z = -2$ sono soluzioni
- b) esattamente due delle soluzioni sono numeri immaginari puri
- c) il prodotto $z_1 z_2 \cdots z_6$ vale $-64$
- d) la somma $z_1 + z_2 + \cdots + z_6$ vale $64$

> [!example]- Soluzione
> **b**. Si scrive $-64 = 64 e^{i\pi}$. Le radici seste hanno modulo $\sqrt[6]{64} = 2$ e argomenti $\frac\pi6 + k\frac\pi3$, $k = 0, \dots, 5$. Sono $2e^{i\pi/6}$, $2i$ ($k = 1$), $2e^{5i\pi/6}$, $2e^{7i\pi/6}$, $-2i$ ($k = 4$), $2e^{11i\pi/6}$. Le due immaginarie pure sono $\pm 2i$; le altre hanno parte reale $\pm\sqrt3$.
> - a) $2^6 = (-2)^6 = 64 \neq -64$: nessuna radice è reale.
> - c) le radici sono le soluzioni di $z^6 + 64 = 0$, e il prodotto delle radici di un polinomio monico di grado $6$ è il termine noto con segno $(-1)^6$: vale $+64$.
> - d) la somma delle radici è il coefficiente di $z^5$ cambiato di segno, cioè $0$. Si vede anche dai vertici di un esagono regolare centrato nell'origine.

### Domanda 3

Sia $f : \mathbb{R} \to \mathbb{R}$ una funzione continua e periodica, di periodo $T > 0$. Quale delle seguenti affermazioni è vera?

- a) $f$ è limitata e ammette massimo e minimo
- b) $f$ è derivabile
- c) $f$ è iniettiva
- d) $f$ ha almeno uno zero

> [!example]- Soluzione
> **a**. Per periodicità $f(\mathbb{R}) = f([0, T])$. Su $[0, T]$, intervallo chiuso e limitato, $f$ è continua e per il teorema di Weierstrass ha massimo e minimo: sono anche massimo e minimo su tutto $\mathbb{R}$.
> - b) cade con $f(x) = \vert\sin x\vert$, continua e periodica ma non derivabile in $0$.
> - c) una funzione periodica non è mai iniettiva: $f(0) = f(T)$ con $0 \neq T$.
> - d) cade con $f(x) = 2 + \sin x$, sempre positiva.

### Domanda 4

Sia $f : \mathbb{R} \to \mathbb{R}$ e sia $x_0$ un punto di minimo relativo per $f$. Quale delle seguenti affermazioni è vera?

- a) $f$ è derivabile in $x_0$
- b) $f'(x_0) = 0$
- c) se $f$ è due volte derivabile in $x_0$, allora $f''(x_0) > 0$
- d) se $f$ è derivabile in $x_0$, allora $f'(x_0) = 0$

> [!example]- Soluzione
> **d**. Teorema di Fermat: se $x_0$ è un punto di estremo relativo, **interno** al dominio, e $f$ è **derivabile** in $x_0$, allora $f'(x_0) = 0$. Il dominio è $\mathbb{R}$, quindi ogni punto è interno, e l'ipotesi che resta da avere è la derivabilità.
> - a) e b) cadono con $f(x) = \vert x\vert$, che ha minimo in $0$ ma non è derivabile lì (e quindi $f'(0)$ non esiste).
> - c) cade con $f(x) = x^4$: minimo in $0$, ma $f''(0) = 0$. La condizione $f''(x_0) \geq 0$ è necessaria, la condizione $f''(x_0) > 0$ con $f'(x_0) = 0$ è sufficiente.

### Domanda 5

Per $x \to 0$, quale delle seguenti affermazioni è vera?

- a) $\sin x - x \sim x^3$
- b) $1 - \cos x = o(x)$
- c) $e^x - 1 \sim x^2$
- d) $x^2 + x = o(x)$

> [!example]- Soluzione
> **b**. $1 - \cos x \sim \frac{x^2}{2}$, quindi $\frac{1 - \cos x}{x} \sim \frac x2 \to 0$, che è proprio la definizione di $o(x)$.
> - a) $\sin x - x = -\frac{x^3}{6} + o(x^3)$: è dello stesso ordine di $x^3$ ma non asintotico a $x^3$ (il rapporto tende a $-\frac16$).
> - c) $e^x - 1 \sim x$, e $\frac{e^x - 1}{x^2} \sim \frac1x$ non tende a $1$.
> - d) $x^2 + x \sim x$, quindi $\frac{x^2 + x}{x} \to 1 \neq 0$.

### Domanda 6

Si consideri l'equazione $y'' - 3y' + 2y = e^{x}$. Quale delle seguenti è la forma di una soluzione particolare, con $A \in \mathbb{R}$ da determinare?

- a) $y(x) = A e^{x}$
- b) $y(x) = A x e^{x}$
- c) $y(x) = A x^2 e^{x}$
- d) $y(x) = A e^{2x}$

> [!example]- Soluzione
> **b**. L'equazione caratteristica $\lambda^2 - 3\lambda + 2 = 0$ ha radici $\lambda = 1$ e $\lambda = 2$. Il termine noto $e^{x}$ ha esponente $1$, che è radice semplice: c'è risonanza e la soluzione particolare si cerca moltiplicando per $x$, cioè $y = A x e^{x}$.
> - Sostituendo: $y' = A(1 + x)e^{x}$, $y'' = A(2 + x)e^{x}$, quindi $y'' - 3y' + 2y = A e^{x}\left[(2 + x) - 3(1 + x) + 2x\right] = -A e^{x}$. Da $-A = 1$ si ha $A = -1$.
> - a) e d) sono soluzioni dell'omogenea: sostituite danno $0$ per ogni $A$, e $0 = e^{x}$ è impossibile.
> - c) è la forma per una radice doppia: sostituita non dà un $A$ costante.

### Domanda 7

Sia $f : [0, 1] \to \mathbb{R}$. Quale delle seguenti affermazioni è vera?

- a) se $f$ è limitata, allora è integrabile secondo Riemann
- b) se $f$ è integrabile secondo Riemann, allora è continua
- c) se $f$ è continua, allora è integrabile secondo Riemann
- d) se $f$ è integrabile secondo Riemann, allora ammette una primitiva su $[0, 1]$

> [!example]- Soluzione
> **c**. Ogni funzione continua su un intervallo chiuso e limitato è integrabile secondo Riemann (teorema di integrabilità delle funzioni continue).
> - a) la funzione di Dirichlet ($1$ sui razionali, $0$ sugli irrazionali) è limitata ma non integrabile: le somme inferiori valgono $0$ e le superiori $1$.
> - b) la funzione $f = 0$ su $[0, \frac12)$ e $f = 1$ su $[\frac12, 1]$ è integrabile (ha una sola discontinuità) ma non continua.
> - d) la stessa funzione non ha primitiva: una derivata ha la proprietà dei valori intermedi (teorema di Darboux) e $f$ salta da $0$ a $1$ senza assumere i valori intermedi. La primitiva esiste invece per $f$ continua (teorema fondamentale).

### Domanda 8

Sia $f : [0, 1] \to \mathbb{R}$ una funzione. Quale delle seguenti affermazioni è vera?

- a) se $f$ è continua e iniettiva, allora è strettamente monotona
- b) se $f$ è strettamente crescente, allora $f'(x) > 0$ per ogni $x \in (0, 1)$
- c) se $f$ è invertibile e derivabile, allora $f^{-1}$ è derivabile
- d) se $f$ è derivabile e $f'(x) \geq 0$ per ogni $x \in (0, 1)$, allora $f$ è iniettiva

> [!example]- Soluzione
> **a**. Una funzione continua e iniettiva su un intervallo è strettamente monotona: se non lo fosse, esisterebbero tre punti $x_1 < x_2 < x_3$ con $f(x_2)$ fuori dall'intervallo fra $f(x_1)$ e $f(x_3)$, e per il teorema dei valori intermedi $f$ assumerebbe due volte lo stesso valore, contro l'iniettività.
> - b) cade con $f(x) = \left(x - \frac12\right)^3$: strettamente crescente su $[0, 1]$ ma $f'\left(\frac12\right) = 0$. Strettamente crescente implica solo $f' \geq 0$.
> - c) cade con $f(x) = x^3$: invertibile e derivabile, ma $f^{-1}(y) = \sqrt[3]{y}$ non è derivabile in $0$, dove $f'$ si annulla. Serve $f'(x) \neq 0$.
> - d) cade con $f$ costante: $f' \equiv 0 \geq 0$ e $f$ non è iniettiva.

### Esercizio 1

> [!example]- Soluzione (a)
> I termini $a_n = \frac{1}{3^n}\left(1 + \frac1n\right)^{n^2}$ sono positivi e $n$ compare nell'esponente: criterio della radice.
> $$
> \sqrt[n]{a_n} = \frac13\left(1 + \frac1n\right)^{n} \to \frac{e}{3}.
> $$
> Poiché $e < 3$, il limite $\frac e3$ (circa $0{,}91$) è minore di $1$: la serie **converge**.

> [!example]- Soluzione (b)
> Per $n \geq 2$ i termini sono positivi. Si distinguono due casi.
> - **$\alpha \leq 0$.** Allora $(\log n)^{-\alpha} \geq 1$ per $n \geq 3$ (perché $\log n \geq 1$), quindi $\frac{1}{n(\log n)^{\alpha}} \geq \frac1n$ e per il confronto la serie diverge.
> - **$\alpha > 0$.** La funzione $g(x) = \frac{1}{x(\log x)^{\alpha}}$ è positiva, continua e decrescente su $[2, +\infty)$: criterio integrale. Con $u = \log x$,
> $$
> \int_2^{R} \frac{dx}{x(\log x)^{\alpha}} = \int_{\log 2}^{\log R} u^{-\alpha}\, du.
> $$
> Per $\alpha = 1$ vale $\log\log R - \log\log 2 \to +\infty$. Per $\alpha \neq 1$ vale $\left[\frac{u^{1 - \alpha}}{1 - \alpha}\right]_{\log 2}^{\log R}$, che ha limite finito se e solo se $1 - \alpha < 0$.
>
> La serie converge se e solo se $\alpha > 1$.

> [!example]- Soluzione (c)
> Sia $b_n = \frac{n^2}{n^3 + 1}$, positivo.
> - **Convergenza assoluta.** $\frac{b_n}{1/n} = \frac{n^3}{n^3 + 1} \to 1$, quindi per il confronto asintotico $\sum b_n$ ha il carattere di $\sum \frac1n$, che diverge. Non c'è convergenza assoluta.
> - **Convergenza semplice.** Criterio di Leibnitz: $b_n \to 0$, e $b_n$ è decrescente. La funzione $h(x) = \frac{x^2}{x^3 + 1}$ ha $h'(x) = \frac{x(2 - x^3)}{(x^3 + 1)^2} < 0$ per $x > \sqrt[3]{2} \approx 1{,}26$, quindi $b_n$ decresce da $n = 2$, e $b_1 = \frac12 > b_2 = \frac49$ copre anche il primo passo.
> - La serie converge semplicemente, non assolutamente.

### Esercizio 2

> [!example]- Soluzione
> **1. Dominio e limiti.** Serve $x \neq 0$: dominio $(-\infty, 0) \cup (0, +\infty)$.
> - $x \to 0^+$: $\frac1x \to +\infty$, quindi $x e^{1/x} \to +\infty$ (l'esponenziale vince sulla potenza). $x = 0$ è asintoto verticale da destra.
> - $x \to 0^-$: $\frac1x \to -\infty$, $e^{1/x} \to 0$ e $f(x) \to 0^-$ (da sinistra non c'è asintoto verticale).
> - $x \to \pm\infty$: $f(x) \to \pm\infty$. $\frac{f(x)}{x} = e^{1/x} \to 1$ e
> $$
> f(x) - x = x\left(e^{1/x} - 1\right) = \frac{e^{1/x} - 1}{1/x} \to 1,
> $$
> per il limite notevole $\frac{e^t - 1}{t} \to 1$ con $t = \frac1x \to 0$. L'asintoto obliquo è $y = x + 1$, sia a $+\infty$ sia a $-\infty$.
>
> **2. Derivata.**
> $$
> f'(x) = e^{1/x} + x e^{1/x}\left(-\frac{1}{x^2}\right) = e^{1/x}\left(1 - \frac1x\right) = e^{1/x}\,\frac{x - 1}{x}.
> $$
> Il segno è quello di $\frac{x - 1}{x}$: positivo per $x < 0$ e per $x > 1$, negativo in $(0, 1)$, nullo in $x = 1$.
> $f$ è strettamente crescente su $(-\infty, 0)$, strettamente decrescente su $(0, 1]$, strettamente crescente su $[1, +\infty)$.
>
> **Estremi.** $x = 1$ è un punto di minimo relativo, con $f(1) = e$. Non è minimo assoluto, perché $f$ assume valori negativi per $x < 0$. Non esistono massimi né minimi assoluti: $\sup f = +\infty$ e $\inf f = -\infty$.
>
> **3. Immagine.**
> - Su $(-\infty, 0)$: $f$ è continua, strettamente crescente, da $-\infty$ a $0$ (non raggiunto). Immagine $(-\infty, 0)$.
> - Su $(0, 1]$: continua e strettamente decrescente da $+\infty$ a $e$: immagine $[e, +\infty)$. Su $[1, +\infty)$: continua e crescente da $e$ a $+\infty$: stessa immagine $[e, +\infty)$.
>
> $$
> f(D) = (-\infty, 0) \cup [e, +\infty).
> $$
>
> **4. Convessità.** Derivando $f'(x) = e^{1/x}\left(1 - \frac1x\right)$:
> $$
> f''(x) = e^{1/x}\left(-\frac{1}{x^2}\right)\left(1 - \frac1x\right) + e^{1/x}\frac{1}{x^2} = \frac{e^{1/x}}{x^2}\cdot\frac1x = \frac{e^{1/x}}{x^3}.
> $$
> $f'' > 0$ per $x > 0$ (convessa), $f'' < 0$ per $x < 0$ (concava). Il cambio avviene in $x = 0$, che non sta nel dominio: non ci sono flessi.
>
> **Soluzioni di $f(x) = \alpha$.** Per $\alpha < 0$ una sola (su $x < 0$); per $0 \leq \alpha < e$ nessuna; per $\alpha = e$ una sola ($x = 1$); per $\alpha > e$ due, una in $(0, 1)$ e una in $(1, +\infty)$.

### Esercizio 3

> [!example]- Soluzione (a)
> Per $x > 0$ l'integranda è continua e positiva. Si studiano separatamente $0$ e $+\infty$.
> - **Vicino a $0$.** $\log(1 + x) \sim x$ e $1 + x \to 1$, quindi l'integranda è asintotica a $\frac{x}{x^{\alpha}} = \frac{1}{x^{\alpha - 1}}$. Converge se e solo se $\alpha - 1 < 1$, cioè $\alpha < 2$.
> - **Vicino a $+\infty$.** $\frac{\log(1 + x)}{1 + x} \sim \frac{\log x}{x}$, quindi l'integranda è asintotica a $\frac{\log x}{x^{\alpha + 1}}$.
>   - Se $\alpha > 0$: $\log x = o\left(x^{\alpha/2}\right)$, quindi per $x$ grande l'integranda è $\leq \frac{1}{x^{1 + \alpha/2}}$, con $1 + \frac\alpha2 > 1$: converge per confronto.
>   - Se $\alpha \leq 0$: per $x \geq e$ vale $\frac{\log x}{x^{\alpha + 1}} \geq \frac{1}{x}\cdot x^{-\alpha} \geq \frac1x$, e $\int^{+\infty} \frac{dx}{x}$ diverge.
> - L'integrale converge se e solo se $0 < \alpha < 2$.

> [!example]- Soluzione (b)
> Per parti con $f = \log x$, $g' = x^2$, $g = \frac{x^3}{3}$:
> $$
> \int_1^e x^2 \log x\, dx = \left[\frac{x^3}{3}\log x\right]_1^e - \int_1^e \frac{x^3}{3}\cdot\frac1x\, dx = \frac{e^3}{3} - \frac13\left[\frac{x^3}{3}\right]_1^e = \frac{e^3}{3} - \frac{e^3 - 1}{9} = \frac{2e^3 + 1}{9}.
> $$

### Esercizio 4

> [!example]- Soluzione (a)
> L'ordine di infinitesimo è il $p$ tale che $f(x) \sim c\, x^{p}$ con $c \neq 0$, e $c\,x^p$ è la parte principale. Sviluppo con Taylor di Peano fino a $x^3$:
> $$
> e^x = 1 + x + \frac{x^2}{2} + \frac{x^3}{6} + o(x^3), \qquad \sin x = x - \frac{x^3}{6} + o(x^3).
> $$
> Il prodotto, tenendo i termini fino a $x^3$:
> $$
> e^x \sin x = x + x\cdot x + \frac{x^2}{2}\cdot x - \frac{x^3}{6} + o(x^3) = x + x^2 + \frac{x^3}{3} + o(x^3).
> $$
> Quindi $f(x) = \frac{x^3}{3} + o(x^3)$: ordine di infinitesimo $3$, parte principale $\frac{x^3}{3}$.

> [!example]- Soluzione (b)
> Sviluppo il coseno fino a $x^4$: $\cos x = 1 + t$ con $t = -\frac{x^2}{2} + \frac{x^4}{24} + o(x^4)$. Con $\log(1 + t) = t - \frac{t^2}{2} + o(t^2)$ e $t^2 = \frac{x^4}{4} + o(x^4)$:
> $$
> \log(\cos x) = -\frac{x^2}{2} + \frac{x^4}{24} - \frac{x^4}{8} + o(x^4) = -\frac{x^2}{2} - \frac{x^4}{12} + o(x^4).
> $$
> Quindi $h_\alpha(x) = \left(\alpha - \frac12\right)x^2 - \frac{x^4}{12} + o(x^4)$.
> - Se $\alpha \neq \frac12$: ordine $2$, parte principale $\left(\alpha - \frac12\right)x^2$.
> - Se $\alpha = \frac12$: il termine in $x^2$ si annulla, ordine $4$, parte principale $-\frac{x^4}{12}$.

> [!example]- Soluzione (c)
> Il numeratore è $f(x) \sim \frac{x^3}{3}$ per il punto (a). Per il denominatore $1 - \cos x \sim \frac{x^2}{2}$, quindi $x(1 - \cos x) \sim \frac{x^3}{2}$. Il rapporto di due infinitesimi si può sostituire con il rapporto delle parti principali:
> $$
> \lim_{x \to 0} \frac{e^{x}\sin x - x - x^2}{x(1 - \cos x)} = \lim_{x \to 0} \frac{x^3/3}{x^3/2} = \frac23.
> $$

### Griglia dei punti

**Parte 1.** Ogni domanda: $+1{,}5$ giusta, $-0{,}5$ sbagliata, $0$ non data. Risposte: 1 c, 2 b, 3 a, 4 d, 5 b, 6 b, 7 c, 8 a. Soglia: $5$ su $12$.

**Parte 2.** La griglia è una stima fatta per questa simulazione, non quella del prof.

| Esercizio | Punto | Cosa si guarda | Punti |
| --- | --- | --- | --- |
| 1 | a | radice $n$-esima e limite $\frac e3$ | 1 |
| 1 | a | confronto con $1$ e convergenza | 0,5 |
| 1 | b | caso $\alpha \leq 0$ con il confronto | 0,5 |
| 1 | b | criterio integrale con ipotesi (positiva, decrescente) | 1 |
| 1 | b | condizione $\alpha > 1$ con il caso $\alpha = 1$ | 0,5 |
| 1 | c | non converge assolutamente | 0,5 |
| 1 | c | Leibnitz con ipotesi verificate | 1 |
| 2 | 1 | dominio e limiti in $0^\pm$ | 0,75 |
| 2 | 1 | asintoto obliquo $y = x + 1$ | 0,75 |
| 2 | 2 | derivata e monotonia | 1 |
| 2 | 2 | estremi relativi e assoluti | 0,5 |
| 2 | 3 | immagine | 0,5 |
| 2 | 4 | derivata seconda e assenza di flessi | 1 |
| 2 | 4 | numero di soluzioni di $f = \alpha$ | 0,5 |
| 3 | a | studio separato di $0$ e $+\infty$ | 1 |
| 3 | a | caso $0$: $\alpha < 2$ | 0,5 |
| 3 | a | caso $+\infty$ con $\log$: $\alpha > 0$ | 1,5 |
| 3 | b | per parti | 1 |
| 3 | b | valore $\frac{2e^3 + 1}{9}$ | 1 |
| 4 | a | sviluppo del prodotto | 1 |
| 4 | a | ordine $3$ e parte principale | 1 |
| 4 | b | sviluppo di $\log\cos x$ | 1 |
| 4 | b | i due casi di $\alpha$ | 1 |
| 4 | c | limite $\frac23$ | 1 |
