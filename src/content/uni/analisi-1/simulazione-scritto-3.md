---
title: Simulazione scritto 3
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

Terza simulazione dello scritto integrale: 8 crocette e 4 esercizi da 5 punti, totale 32. Le crocette sono quasi tutte del tipo «quale affermazione è vera», con ipotesi incomplete e controesempi fra le opzioni, come nelle prove 2019-2026. Gli esercizi sono su serie, studio di funzione con valore assoluto, integrale generalizzato con parametro e funzione integrale. Le domande sono nuove, costruite sui tipi dei temi passati.

> [!info] Regole
> - **150 minuti**, niente calcolatrice, formulario A4 ammesso. Fai partire il cronometro e non guardare la correzione prima della fine.
> - **Test**: ogni risposta corretta vale $1{,}5$ punti, ogni risposta non data vale $0$ punti, ogni risposta sbagliata vale $-0{,}5$ punti. Il test è superato con almeno $5$ punti su $12$; sotto soglia gli esercizi non si correggono.
> - **Esercizi con svolgimento**: scrivere in modo sintetico lo svolgimento dei seguenti esercizi. Ogni esercizio vale $5$ punti, massimo $20$ punti.

## Testo

### Parte 1 · crocette

### Domanda 1

Sia $(a_n)_{n \geq 1}$ una successione di numeri reali. Quale delle seguenti affermazioni è vera?

- a) se $a_n \to 0$, allora la serie $\sum a_n$ converge
- b) se la serie $\sum a_n$ converge, allora la serie $\sum \vert a_n\vert$ converge
- c) se $a_n \geq 0$ per ogni $n$ e la serie $\sum a_n$ converge, allora la serie $\sum a_n^2$ converge
- d) se $a_n > 0$ e $\frac{a_{n+1}}{a_n} < 1$ per ogni $n$, allora la serie $\sum a_n$ converge

### Domanda 2

Quante sono le soluzioni complesse dell'equazione $z^3 = 4\,\bar z$?

- a) $4$
- b) $5$
- c) $3$
- d) $6$

### Domanda 3

Sia $f : \mathbb{R} \to \mathbb{R}$ una funzione continua tale che $\lim_{x \to +\infty} f(x) = \lim_{x \to -\infty} f(x) = 0$ e $f(0) > 0$. Quale delle seguenti affermazioni è vera?

- a) $f$ ammette massimo
- b) $f$ ammette minimo
- c) $f$ si annulla in almeno un punto
- d) $f(x) > 0$ per ogni $x \in \mathbb{R}$

### Domanda 4

Sia $f : [0, 2] \to \mathbb{R}$ una funzione con $f(0) = f(2)$. Quale delle seguenti affermazioni è vera?

- a) se $f$ è continua in $[0, 2]$, allora $f'$ si annulla in almeno un punto di $(0, 2)$
- b) se $f$ è derivabile in $(0, 2)$, allora $f'$ si annulla in almeno un punto di $(0, 2)$
- c) se $f$ è continua in $[0, 2]$ e derivabile in $(0, 2)$, allora $f'$ si annulla in un solo punto di $(0, 2)$
- d) se $f$ è continua in $[0, 2]$ e derivabile in $(0, 2)$, allora $f'$ si annulla in almeno un punto di $(0, 2)$

### Domanda 5

Sia $f$ una funzione di classe $C^2$ in un intorno di $0$, con $f(0) = 0$, $f'(0) = 0$ e $f''(0) = 4$. Quale delle seguenti affermazioni è vera?

- a) $f(x) \sim 4x^2$ per $x \to 0$
- b) $f$ ha un punto di massimo relativo in $0$
- c) $f(x) = 2x^2 + o(x^2)$ per $x \to 0$
- d) $f$ ha un punto di flesso in $0$

### Domanda 6

Siano $a, b : I \to \mathbb{R}$ continue su un intervallo $I$, con $b$ non identicamente nulla, e siano $y_1 \neq y_2$ due soluzioni su $I$ dell'equazione $y' + a(t)\,y = b(t)$. Quale delle seguenti affermazioni è vera?

- a) $y_1 - y_2$ è soluzione dell'equazione omogenea $y' + a(t)\,y = 0$
- b) $y_1 + y_2$ è soluzione dell'equazione $y' + a(t)\,y = b(t)$
- c) $y_1 - y_2$ è soluzione dell'equazione $y' + a(t)\,y = b(t)$
- d) ogni soluzione dell'equazione $y' + a(t)\,y = b(t)$ è un multiplo di $y_1$

### Domanda 7

Sia $f : [a, b] \to \mathbb{R}$. Quale delle seguenti affermazioni è vera?

- a) se $f$ è limitata, allora $f$ è integrabile secondo Riemann in $[a, b]$
- b) se $\vert f\vert$ è integrabile in $[a, b]$, allora $f$ è integrabile in $[a, b]$
- c) se $f$ è integrabile in $[a, b]$, allora $f$ è continua in $[a, b]$
- d) se $f$ è integrabile in $[a, b]$, allora $\vert f\vert$ è integrabile in $[a, b]$

### Domanda 8

Sia $A = \left\{x \in \mathbb{R} : x = \frac1n - \frac1m,\ n, m \in \mathbb{N},\ n, m \geq 1\right\}$. Quale delle seguenti affermazioni è vera?

- a) $\max A = 1$ e $\min A = -1$
- b) $\sup A = 1$ e $\inf A = -1$, ma $A$ non ha né massimo né minimo
- c) $\sup A = 1$ e $\inf A = 0$
- d) $\sup A = 2$ e $\inf A = -2$

### Parte 2 · esercizi

### Esercizio 1 · 5 punti

Si studi il carattere delle seguenti serie.

**(a)** al variare di $\alpha \in \mathbb{R}$:
$$
\sum_{n=1}^{\infty} \left(\sqrt{n+1} - \sqrt n\right)^{\alpha}
$$

**(b)** al variare di $x \in \mathbb{R}$:
$$
\sum_{n=1}^{\infty} \frac{n!}{n^n}\, x^n
$$

**(c)** dire se converge semplicemente e se converge assolutamente:
$$
\sum_{n=1}^{\infty} (-1)^n \frac{\ln n}{n^2}
$$

### Esercizio 2 · 5 punti

Sia
$$
f(x) = \frac{x^2}{\vert x - 1\vert}.
$$

- determinare il dominio e i limiti agli estremi del dominio, e gli asintoti, anche obliqui;
- calcolare $f'$, studiare la monotonia e trovare gli estremi relativi e assoluti;
- studiare la convessità;
- determinare l'immagine di $f$ e tracciare un grafico qualitativo.

### Esercizio 3 · 5 punti

**(a)** Determinare tutti i valori di $\alpha \in \mathbb{R}$ per cui l'integrale generalizzato
$$
\int_0^{+\infty} \frac{1}{x^{\alpha}\left(1 + \sqrt x\right)}\, dx
$$
converge.

**(b)** Calcolare
$$
\int_1^4 \frac{\ln x}{\sqrt x}\, dx.
$$

### Esercizio 4 · 5 punti

Sia
$$
F(x) = \int_0^{x^2} \frac{t - 2}{1 + t^2}\, dt, \qquad x \in \mathbb{R}.
$$

- mostrare che $F$ è pari e calcolare $F'(x)$;
- studiare la monotonia di $F$ e determinarne gli estremi relativi e assoluti;
- calcolare $\lim_{x \to 0} \frac{F(x)}{x^2}$ e $\lim_{x \to +\infty} F(x)$;
- determinare l'immagine di $F$.

## Correzione

### Parte 1

### Domanda 1

Sia $(a_n)_{n \geq 1}$ una successione di numeri reali. Quale delle seguenti affermazioni è vera?

- a) se $a_n \to 0$, allora la serie $\sum a_n$ converge
- b) se la serie $\sum a_n$ converge, allora la serie $\sum \vert a_n\vert$ converge
- c) se $a_n \geq 0$ per ogni $n$ e la serie $\sum a_n$ converge, allora la serie $\sum a_n^2$ converge
- d) se $a_n > 0$ e $\frac{a_{n+1}}{a_n} < 1$ per ogni $n$, allora la serie $\sum a_n$ converge

> [!example]- Soluzione
> **c**. Se $\sum a_n$ converge, la condizione necessaria dà $a_n \to 0$, quindi esiste $N$ con $0 \leq a_n \leq 1$ per $n \geq N$. Per quegli $n$ vale $a_n^2 \leq a_n$, e il criterio del confronto per serie a termini non negativi dà la convergenza di $\sum a_n^2$.
> - a) La condizione $a_n \to 0$ è necessaria, non sufficiente: $a_n = \frac1n$ tende a $0$ e la serie armonica diverge.
> - b) La convergenza semplice non implica quella assoluta: $\sum \frac{(-1)^n}{n}$ converge per Leibniz, ma $\sum \frac1n$ diverge.
> - d) Il rapporto minore di $1$ a ogni passo non basta: serve un limite strettamente minore di $1$. Con $a_n = \frac1n$ si ha $\frac{a_{n+1}}{a_n} = \frac{n}{n+1} < 1$ per ogni $n$, ma la serie diverge.

### Domanda 2

Quante sono le soluzioni complesse dell'equazione $z^3 = 4\,\bar z$?

- a) $4$
- b) $5$
- c) $3$
- d) $6$

> [!example]- Soluzione
> **b**. $z = 0$ è soluzione. Per $z \neq 0$ si scrive $z = \rho e^{i\theta}$, quindi $\rho^3 e^{3i\theta} = 4\rho\, e^{-i\theta}$. I moduli danno $\rho^2 = 4$, cioè $\rho = 2$. Gli argomenti danno $3\theta = -\theta + 2k\pi$, cioè $\theta = k\frac\pi2$: gli argomenti distinti sono $0, \frac\pi2, \pi, \frac{3\pi}2$ e le soluzioni sono $2, 2i, -2, -2i$. Con $z = 0$ in tutto sono $5$.
> - a) Dimentica $z = 0$.
> - c) Conta il grado dell'equazione, ma l'equazione non è un polinomio in $z$: c'è anche $\bar z$.
> - d) Lascia correre $k$ da $0$ a $5$ senza accorgersi che dopo $k = 3$ gli argomenti si ripetono.
>
> *Controllo*: per $z = 2i$, $z^3 = -8i$ e $4\bar z = 4(-2i) = -8i$.

### Domanda 3

Sia $f : \mathbb{R} \to \mathbb{R}$ una funzione continua tale che $\lim_{x \to +\infty} f(x) = \lim_{x \to -\infty} f(x) = 0$ e $f(0) > 0$. Quale delle seguenti affermazioni è vera?

- a) $f$ ammette massimo
- b) $f$ ammette minimo
- c) $f$ si annulla in almeno un punto
- d) $f(x) > 0$ per ogni $x \in \mathbb{R}$

> [!example]- Soluzione
> **a**. Si usa il teorema di Weierstrass (una funzione continua su un intervallo chiuso e limitato ha massimo e minimo), ma $\mathbb{R}$ non è limitato, quindi prima si riduce a un intervallo chiuso. Per la definizione di limite con $\varepsilon = f(0)$ esiste $R > 0$ tale che $f(x) < f(0)$ per $\vert x\vert > R$. Su $[-R, R]$, che contiene $0$, $f$ ha un massimo $M \geq f(0)$. Fuori da $[-R, R]$ vale $f < f(0) \leq M$, quindi $M$ è il massimo su $\mathbb{R}$.
> - b) cade con $f(x) = e^{-x^2}$: l'estremo inferiore è $0$ ma non viene mai raggiunto, e vale $0 < f(0) = 1$.
> - c) cade con la stessa $f(x) = e^{-x^2}$, sempre positiva. Bolzano non si applica: manca un punto in cui $f$ è negativa.
> - d) cade con $f(x) = (1 - x)\,e^{-x^2}$: è continua, tende a $0$ a $\pm\infty$, $f(0) = 1$ e $f(2) = -e^{-4} < 0$.

### Domanda 4

Sia $f : [0, 2] \to \mathbb{R}$ una funzione con $f(0) = f(2)$. Quale delle seguenti affermazioni è vera?

- a) se $f$ è continua in $[0, 2]$, allora $f'$ si annulla in almeno un punto di $(0, 2)$
- b) se $f$ è derivabile in $(0, 2)$, allora $f'$ si annulla in almeno un punto di $(0, 2)$
- c) se $f$ è continua in $[0, 2]$ e derivabile in $(0, 2)$, allora $f'$ si annulla in un solo punto di $(0, 2)$
- d) se $f$ è continua in $[0, 2]$ e derivabile in $(0, 2)$, allora $f'$ si annulla in almeno un punto di $(0, 2)$

> [!example]- Soluzione
> **d**. È il teorema di Rolle: $f$ continua in $[a, b]$, derivabile in $(a, b)$ e $f(a) = f(b)$ implicano che esiste $c \in (a, b)$ con $f'(c) = 0$. Le ipotesi sono tutte e tre necessarie.
> - a) Manca la derivabilità: $f(x) = \vert x - 1\vert$ è continua, $f(0) = f(2) = 1$, ma dove esiste $f'$ vale $\pm 1$ e in $x = 1$ non esiste.
> - b) Manca la continuità agli estremi: $f(x) = x$ per $x \in [0, 2)$ e $f(2) = 0$ è derivabile in $(0, 2)$ con $f(0) = f(2) = 0$, ma $f' \equiv 1$.
> - c) Rolle garantisce almeno un punto, non uno solo: $f(x) = \sin(2\pi x)$ ha $f(0) = f(2) = 0$ e $f'(x) = 2\pi\cos(2\pi x)$ si annulla in $\frac14, \frac34, \frac54, \frac74$.

### Domanda 5

Sia $f$ una funzione di classe $C^2$ in un intorno di $0$, con $f(0) = 0$, $f'(0) = 0$ e $f''(0) = 4$. Quale delle seguenti affermazioni è vera?

- a) $f(x) \sim 4x^2$ per $x \to 0$
- b) $f$ ha un punto di massimo relativo in $0$
- c) $f(x) = 2x^2 + o(x^2)$ per $x \to 0$
- d) $f$ ha un punto di flesso in $0$

> [!example]- Soluzione
> **c**. La formula di Taylor con resto di Peano al secondo ordine dà $f(x) = f(0) + f'(0)\,x + \frac12 f''(0)\,x^2 + o(x^2) = 2x^2 + o(x^2)$.
> - a) Dimentica il fattore $\frac12$ del termine di secondo grado: il coefficiente di $x^2$ è $\frac{f''(0)}{2} = 2$, non $f''(0)$.
> - b) Da $f(x) = 2x^2 + o(x^2)$ segue $f(x) > 0 = f(0)$ per $x \neq 0$ vicino a $0$: è un punto di minimo relativo.
> - d) Con $f''(0) = 4 > 0$ e $f''$ continua, $f''$ resta positiva vicino a $0$, quindi $f$ è convessa e non cambia concavità: non c'è flesso.

### Domanda 6

Siano $a, b : I \to \mathbb{R}$ continue su un intervallo $I$, con $b$ non identicamente nulla, e siano $y_1 \neq y_2$ due soluzioni su $I$ dell'equazione $y' + a(t)\,y = b(t)$. Quale delle seguenti affermazioni è vera?

- a) $y_1 - y_2$ è soluzione dell'equazione omogenea $y' + a(t)\,y = 0$
- b) $y_1 + y_2$ è soluzione dell'equazione $y' + a(t)\,y = b(t)$
- c) $y_1 - y_2$ è soluzione dell'equazione $y' + a(t)\,y = b(t)$
- d) ogni soluzione dell'equazione $y' + a(t)\,y = b(t)$ è un multiplo di $y_1$

> [!example]- Soluzione
> **a**. L'insieme delle soluzioni dell'equazione completa è uno spazio affine modellato sullo spazio delle soluzioni dell'omogenea: la differenza di due soluzioni della completa risolve l'omogenea. Infatti $(y_1 - y_2)' + a\,(y_1 - y_2) = b - b = 0$.
> - b) La somma risolve l'equazione con $2b$ al posto di $b$: $(y_1 + y_2)' + a\,(y_1 + y_2) = 2b$, che differisce da $b$ nei punti dove $b \neq 0$. Per esempio $y' + y = 1$ ha le soluzioni $1$ e $1 + e^{-t}$, e la loro somma $2 + e^{-t}$ dà $2$ al secondo membro.
> - c) La differenza dà $0$ al secondo membro, e $b$ non è identicamente nulla.
> - d) Per $y' + y = 1$ la funzione $y \equiv 1$ è soluzione ma non è un multiplo della soluzione $1 + e^{-t}$.

### Domanda 7

Sia $f : [a, b] \to \mathbb{R}$. Quale delle seguenti affermazioni è vera?

- a) se $f$ è limitata, allora $f$ è integrabile secondo Riemann in $[a, b]$
- b) se $\vert f\vert$ è integrabile in $[a, b]$, allora $f$ è integrabile in $[a, b]$
- c) se $f$ è integrabile in $[a, b]$, allora $f$ è continua in $[a, b]$
- d) se $f$ è integrabile in $[a, b]$, allora $\vert f\vert$ è integrabile in $[a, b]$

> [!example]- Soluzione
> **d**. Fra le proprietà dell'integrale di Riemann c'è il valore assoluto: se $f$ è integrabile allora $\vert f\vert$ è integrabile e vale $\left\vert\int_a^b f\right\vert \leq \int_a^b \vert f\vert$.
> - a) La limitatezza serve per definire l'integrale ma non basta: la funzione di Dirichlet ($1$ sui razionali, $0$ sugli irrazionali) è limitata e le somme inferiori e superiori valgono sempre $0$ e $1$.
> - b) È il viceversa della proprietà. Su $[0, 1]$ la funzione che vale $1$ sui razionali e $-1$ sugli irrazionali ha $\vert f\vert \equiv 1$, integrabile, ma $f$ non lo è: $f = 2 \cdot (\text{Dirichlet}) - 1$.
> - c) L'integrabilità non richiede la continuità: una funzione monotona e limitata è integrabile, e per esempio $f(x) = 0$ su $[0, \frac12)$, $f(x) = 1$ su $[\frac12, 1]$ è integrabile con un salto.

### Domanda 8

Sia $A = \left\{x \in \mathbb{R} : x = \frac1n - \frac1m,\ n, m \in \mathbb{N},\ n, m \geq 1\right\}$. Quale delle seguenti affermazioni è vera?

- a) $\max A = 1$ e $\min A = -1$
- b) $\sup A = 1$ e $\inf A = -1$, ma $A$ non ha né massimo né minimo
- c) $\sup A = 1$ e $\inf A = 0$
- d) $\sup A = 2$ e $\inf A = -2$

> [!example]- Soluzione
> **b**. Per ogni $n, m \geq 1$ si ha $0 < \frac1n \leq 1$ e $0 < \frac1m \leq 1$, quindi $-1 < \frac1n - \frac1m < 1$: $1$ è un maggiorante e $-1$ un minorante. Per la caratterizzazione dell'estremo superiore, fissato $\varepsilon > 0$ si prende $n = 1$ e, per Archimede, $m \in \mathbb{N}$ con $m > \frac1\varepsilon$: allora $1 - \frac1m > 1 - \varepsilon$, quindi $\sup A = 1$. Con $m = 1$ e $n$ grande, allo stesso modo, $\inf A = -1$. Le disuguaglianze sono strette, quindi $1 \notin A$ e $-1 \notin A$: non ci sono né massimo né minimo.
> - a) Scambia estremo e massimo: $1$ e $-1$ non vengono mai raggiunti.
> - c) $A$ contiene i valori negativi $\frac12 - 1 = -\frac12$, quindi l'estremo inferiore non può essere $0$.
> - d) Somma i massimi di $\frac1n$ e di $-\frac1m$ senza notare che $\frac1m$ e $\frac1n$ stanno entrambi in $(0, 1]$: la differenza resta in $(-1, 1)$.

### Esercizio 1

> [!example]- Soluzione (a), 2 punti
> I termini sono positivi. Razionalizzando, $\sqrt{n+1} - \sqrt n = \frac{1}{\sqrt{n+1} + \sqrt n} \sim \frac{1}{2\sqrt n}$ per $n \to \infty$. Elevando a $\alpha$ (l'equivalenza asintotica fra quantità positive si conserva con ogni esponente reale),
> $$
> \left(\sqrt{n+1} - \sqrt n\right)^{\alpha} \sim 2^{-\alpha}\, n^{-\alpha/2}.
> $$
> Per il criterio del confronto asintotico la serie ha lo stesso carattere di $\sum \frac{1}{n^{\alpha/2}}$, che converge se e solo se $\frac\alpha2 > 1$.
> **Converge se e solo se $\alpha > 2$**, diverge per $\alpha \leq 2$.
> *Punteggio suggerito*: equivalenza asintotica $1$, confronto con la serie armonica generalizzata e conclusione $1$.

> [!example]- Soluzione (b), 2 punti
> Si studia prima la convergenza assoluta con il criterio del rapporto su $\left\vert a_n\right\vert = \frac{n!}{n^n}\vert x\vert^n$:
> $$
> \frac{\vert a_{n+1}\vert}{\vert a_n\vert} = \frac{(n+1)!}{(n+1)^{n+1}} \cdot \frac{n^n}{n!}\,\vert x\vert = \left(\frac{n}{n+1}\right)^n \vert x\vert \longrightarrow \frac{\vert x\vert}{e}.
> $$
> - Se $\vert x\vert < e$ la serie converge assolutamente, quindi converge.
> - Se $\vert x\vert > e$ il rapporto supera $1$ da un certo punto in poi: $\vert a_n\vert$ cresce, non tende a $0$, e la serie non converge per la condizione necessaria.
> - Se $\vert x\vert = e$ il criterio non decide, ma il rapporto vale $e\left(\frac{n}{n+1}\right)^n = \frac{e}{\left(1 + \frac1n\right)^n} > 1$ per ogni $n$, perché $\left(1 + \frac1n\right)^n < e$. Quindi $\vert a_n\vert$ è crescente, $\vert a_n\vert \geq \vert a_1\vert = e > 0$, e la serie non converge.
>
> **Converge se e solo se $\vert x\vert < e$.**
> *Punteggio suggerito*: rapporto con il limite $\frac{\vert x\vert}{e}$ $1$, caso $\vert x\vert > e$ $0{,}5$, caso $\vert x\vert = e$ $0{,}5$.

> [!example]- Soluzione (c), 1 punto
> Per ogni $n \geq 1$ si ha $\ln n \leq \sqrt n$, quindi
> $$
> \left\vert (-1)^n \frac{\ln n}{n^2}\right\vert \leq \frac{\sqrt n}{n^2} = \frac{1}{n^{3/2}}.
> $$
> La serie $\sum \frac{1}{n^{3/2}}$ converge ($\frac32 > 1$), quindi per il confronto la serie dei valori assoluti converge: **converge assolutamente**, e di conseguenza anche semplicemente.
> *Punteggio suggerito*: maggiorazione $0{,}5$, conclusione assoluta e semplice $0{,}5$.

### Esercizio 2

> [!example]- Soluzione
> **Dominio e forma a tratti.** Il dominio è $\mathbb{R} \setminus \{1\}$. Vale
> $$
> f(x) = \begin{cases} \dfrac{x^2}{1 - x} & x < 1 \\[2mm] \dfrac{x^2}{x - 1} & x > 1. \end{cases}
> $$
> Si ha $f \geq 0$ e $f(x) = 0$ solo in $x = 0$.
>
> **Limiti e asintoti.** $\lim_{x \to 1^\pm} f(x) = +\infty$: $x = 1$ è asintoto verticale da entrambi i lati. Per $x \to +\infty$, $\frac{f(x)}{x} \to 1$ e $f(x) - x = \frac{x^2}{x - 1} - x = \frac{x}{x - 1} \to 1$: asintoto obliquo $y = x + 1$. Per $x \to -\infty$, $\frac{f(x)}{x} \to -1$ e $f(x) + x = \frac{x^2 + x(1 - x)}{1 - x} = \frac{x}{1 - x} \to -1$: asintoto obliquo $y = -x - 1$. Ai due infiniti $f \to +\infty$.
>
> **Derivata e monotonia.**
> $$
> f'(x) = \frac{x(2 - x)}{(1 - x)^2}\ (x < 1), \qquad f'(x) = \frac{x(x - 2)}{(x - 1)^2}\ (x > 1).
> $$
> - $x < 0$: $f' < 0$, $f$ decrescente da $+\infty$ a $f(0) = 0$.
> - $0 < x < 1$: $f' > 0$, $f$ crescente da $0$ a $+\infty$.
> - $1 < x < 2$: $f' < 0$, $f$ decrescente da $+\infty$ a $f(2) = 4$.
> - $x > 2$: $f' > 0$, $f$ crescente da $4$ a $+\infty$.
>
> In $x = 0$ c'è un minimo relativo e assoluto ($f(0) = 0$, derivata nulla); in $x = 2$ un minimo relativo con $f(2) = 4$, non assoluto. Non ci sono massimi, e $\sup f = +\infty$.
>
> **Convessità.** Si scrive $f(x) = -x - 1 + \frac{1}{1 - x}$ per $x < 1$ e $f(x) = x + 1 + \frac{1}{x - 1}$ per $x > 1$. Quindi $f''(x) = \frac{2}{(1 - x)^3} > 0$ per $x < 1$ e $f''(x) = \frac{2}{(x - 1)^3} > 0$ per $x > 1$: $f$ è convessa in $(-\infty, 1)$ e in $(1, +\infty)$. Non ci sono flessi: $x = 1$ non sta nel dominio.
>
> **Immagine.** Su $(-\infty, 1)$ la funzione è continua, ha minimo $0$ e tende a $+\infty$ ai due estremi: la sua immagine è $[0, +\infty)$. Su $(1, +\infty)$ l'immagine è $[4, +\infty)$, già contenuta nella prima. Quindi $\operatorname{Im} f = [0, +\infty)$.
>
> **Grafico.** Un ramo a $U$ che scende dall'asintoto $y = -x - 1$ a sinistra, tocca l'origine e risale verso $x = 1$; un secondo ramo a $U$ a destra di $x = 1$, con minimo in $(2, 4)$ e asintoto $y = x + 1$.
>
> *Punteggio suggerito*: dominio, limiti e asintoti $1{,}5$; derivata, monotonia ed estremi $2$; convessità $0{,}5$; immagine e grafico $1$.

### Esercizio 3

> [!example]- Soluzione (a), 3 punti
> L'integrale è generalizzato in $0$ (se $\alpha > 0$) e in $+\infty$: si spezza in $\int_0^1 + \int_1^{+\infty}$ e servono entrambi finiti.
> - **In $0$.** Per $x \to 0^+$, $1 + \sqrt x \to 1$, quindi l'integranda è asintotica a $\frac{1}{x^\alpha}$. Per il confronto asintotico con $\int_0^1 \frac{dx}{x^\alpha}$ l'integrale converge se e solo se $\alpha < 1$.
> - **In $+\infty$.** Per $x \to +\infty$, $1 + \sqrt x \sim \sqrt x$, quindi l'integranda è asintotica a $\frac{1}{x^{\alpha + 1/2}}$. Per il confronto con $\int_1^{+\infty} \frac{dx}{x^{\alpha + 1/2}}$ converge se e solo se $\alpha + \frac12 > 1$, cioè $\alpha > \frac12$.
>
> Per $\alpha \leq 0$ l'integrale in $0$ non è generalizzato ma quello in $+\infty$ diverge, coerentemente con $\alpha > \frac12$.
> **Converge se e solo se $\frac12 < \alpha < 1$.**
> *Punteggio suggerito*: spezzare in due $0{,}5$, condizione in $0$ $1$, condizione in $+\infty$ $1$, intersezione $0{,}5$.

> [!example]- Soluzione (b), 2 punti
> Per parti, con $f = \ln x$ e $g' = x^{-1/2}$, quindi $g = 2\sqrt x$:
> $$
> \int \frac{\ln x}{\sqrt x}\, dx = 2\sqrt x\,\ln x - \int 2\sqrt x \cdot \frac1x\, dx = 2\sqrt x\,\ln x - 2\int x^{-1/2}\, dx = 2\sqrt x\,\ln x - 4\sqrt x + c.
> $$
> Fra $1$ e $4$:
> $$
> \left[2\sqrt x\,\ln x - 4\sqrt x\right]_1^4 = (4\ln 4 - 8) - (0 - 4) = 4\ln 4 - 4 = 8\ln 2 - 4.
> $$
> *Controllo*: derivando $2\sqrt x\,\ln x - 4\sqrt x$ si ottiene $\frac{\ln x}{\sqrt x} + \frac{2}{\sqrt x} - \frac{2}{\sqrt x} = \frac{\ln x}{\sqrt x}$. Il valore è circa $1{,}545$.
> *Punteggio suggerito*: scelta delle parti $0{,}5$, primitiva $1$, valore $0{,}5$.

### Esercizio 4

> [!example]- Soluzione
> **Parità e derivata.** Il parametro $x$ entra solo attraverso $x^2$, quindi $F(-x) = F(x)$ e $F$ è pari. L'integranda $g(t) = \frac{t - 2}{1 + t^2}$ è continua su $\mathbb{R}$; per il teorema fondamentale del calcolo e la regola della composizione, con $\phi(x) = x^2$,
> $$
> F'(x) = g(x^2)\cdot 2x = \frac{2x\,(x^2 - 2)}{1 + x^4}.
> $$
>
> **Monotonia ed estremi.** Il denominatore è positivo, il segno è quello di $x\,(x^2 - 2)$:
> - $x < -\sqrt2$: $F' < 0$, $F$ decrescente;
> - $-\sqrt2 < x < 0$: $F' > 0$, $F$ crescente;
> - $0 < x < \sqrt2$: $F' < 0$, $F$ decrescente;
> - $x > \sqrt2$: $F' > 0$, $F$ crescente.
>
> In $x = 0$ c'è un massimo relativo con $F(0) = 0$. In $x = \pm\sqrt2$ ci sono due minimi relativi. Una primitiva di $g$ è $\frac12 \ln(1 + t^2) - 2\arctan t$, quindi
> $$
> F(\pm\sqrt2) = \frac12\ln 5 - 2\arctan 2 \approx -1{,}41.
> $$
> Poiché $F \to +\infty$ per $x \to \pm\infty$ (vedi sotto), questi due sono minimi assoluti e non c'è massimo assoluto.
>
> **Limiti.** Per $x \to 0$ si ha una forma $\frac00$ e per De L'Hospital (numeratore e denominatore derivabili, $F(0) = 0$)
> $$
> \lim_{x \to 0}\frac{F(x)}{x^2} = \lim_{x \to 0}\frac{2x\,(x^2 - 2)}{(1 + x^4)\cdot 2x} = \lim_{x \to 0}\frac{x^2 - 2}{1 + x^4} = -2.
> $$
> Per $x \to +\infty$, dalla primitiva, $F(x) = \frac12\ln(1 + x^4) - 2\arctan(x^2) \to +\infty$. Senza la primitiva: per $t \geq 4$, $\frac{t - 2}{1 + t^2} \geq \frac{t/2}{2t^2} = \frac{1}{4t}$, e $\int_4^{+\infty}\frac{dt}{4t}$ diverge, quindi $\int_0^{+\infty} g = +\infty$.
>
> **Immagine.** $F$ è continua, il minimo assoluto vale $\frac12\ln5 - 2\arctan2$ e $F \to +\infty$: per il teorema dei valori intermedi $\operatorname{Im}F = \left[\frac12\ln5 - 2\arctan2,\ +\infty\right)$.
>
> *Punteggio suggerito*: parità $0{,}5$ e derivata $1$; monotonia $1$; estremi $1$ (valore del minimo incluso); limite in $0$ $0{,}5$ e in $+\infty$ $0{,}5$; immagine $0{,}5$.

### Griglia dei punti

**Parte 1.** Ogni domanda: $+1{,}5$ giusta, $-0{,}5$ sbagliata, $0$ non data. Risposte: 1 c, 2 b, 3 a, 4 d, 5 c, 6 a, 7 d, 8 b. Soglia: $5$ su $12$.

**Parte 2.** La griglia è una stima fatta per questa simulazione, non quella del prof. Ogni esercizio vale $5$ punti.

| Esercizio | Punto | Cosa si guarda | Punti |
| --- | --- | --- | --- |
| 1 | a | equivalenza asintotica con $\frac{1}{2\sqrt n}$ | 1 |
| 1 | a | confronto e condizione $\alpha > 2$ | 1 |
| 1 | b | rapporto e limite $\frac{\vert x\vert}{e}$ | 1 |
| 1 | b | caso $\vert x\vert > e$ | 0,5 |
| 1 | b | caso $\vert x\vert = e$ | 0,5 |
| 1 | c | maggiorazione con $\frac{1}{n^{3/2}}$ | 0,5 |
| 1 | c | convergenza assoluta e semplice | 0,5 |
| 2 | | dominio, limiti, asintoto verticale e obliqui | 1,5 |
| 2 | | derivata, monotonia, estremi | 2 |
| 2 | | convessità | 0,5 |
| 2 | | immagine e grafico | 1 |
| 3 | a | spezzare, condizione in $0$ | 1,5 |
| 3 | a | condizione in $+\infty$ e intersezione | 1,5 |
| 3 | b | per parti e primitiva | 1,5 |
| 3 | b | valore | 0,5 |
| 4 | | parità e derivata | 1,5 |
| 4 | | monotonia | 1 |
| 4 | | estremi e valore del minimo | 1 |
| 4 | | due limiti | 1 |
| 4 | | immagine | 0,5 |
