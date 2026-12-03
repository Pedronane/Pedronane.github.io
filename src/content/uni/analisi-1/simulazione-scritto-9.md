---
title: Simulazione scritto 9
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

Nona simulazione dello scritto integrale di [Analisi Matematica 1](/uni/analisi-1/), nella forma della prova vera: 8 crocette e 4 esercizi da 5 punti, totale 32. Copre tutto il programma. Le crocette sono quasi tutte a enunciato: si sceglie l'affermazione vera fra ipotesi incomplete e controesempi. Gli esercizi cadono su serie, studio di una funzione con una potenza $x^{1/x}$, integrali generalizzati e successioni con il numero di Nepero.

> [!info] Regole
> - **150 minuti**, niente calcolatrice, formulario A4 ammesso. Fai partire il cronometro e non guardare la correzione prima della fine.
> - **Test**: ogni risposta corretta vale $1{,}5$ punti, ogni risposta non data vale $0$ punti, ogni risposta sbagliata vale $-0{,}5$ punti. Il test è superato con almeno $5$ punti su $12$.
> - **Esercizi con svolgimento**: $4$ esercizi da $5$ punti, massimo $20$ punti. Scrivere in modo sintetico lo svolgimento.

## Testo

### Parte 1 · crocette

### Domanda 1

Sia $(a_n)_{n \geq 1}$ una successione reale. Quale delle seguenti affermazioni è vera?

- a) se $a_n \to 0$ allora $\sum a_n$ converge
- b) se $\sum a_n$ converge allora $\sum a_n^2$ converge
- c) se $\sum \vert a_n\vert$ converge allora $\sum a_n$ converge
- d) se $\sum a_n$ converge allora $\sum \vert a_n\vert$ converge

### Domanda 2

Quante sono le soluzioni complesse dell'equazione $z^5 = \bar z^{\,3}$?

- a) $8$
- b) $9$
- c) $5$
- d) $3$

### Domanda 3

Sia $f : [0, 1] \cup [2, 3] \to \mathbb{R}$ una funzione continua con $f(0) = -1$ e $f(3) = 1$. Quale delle seguenti affermazioni è vera?

- a) esiste $x$ con $f(x) = 0$
- b) $f$ assume tutti i valori dell'intervallo $[-1, 1]$
- c) $f$ è strettamente crescente
- d) $f$ ammette massimo e minimo

### Domanda 4

Sia $f : [0, 2] \to \mathbb{R}$ continua in $[0, 2]$ e derivabile in $(0, 2)$, con $f(0) = 0$ e $f(2) = 4$. Quale delle seguenti affermazioni è vera?

- a) esiste $c \in (0, 2)$ con $f'(c) = 2$
- b) $f'(x) = 2$ per ogni $x \in (0, 2)$
- c) $f$ è crescente
- d) esiste $c \in (0, 2)$ con $f'(c) = 4$

### Domanda 5

Sia $f : \mathbb{R} \to \mathbb{R}$ di classe $C^2$ con $f(0) = 0$, $f'(0) = 0$, $f''(0) = 4$. Quale delle seguenti affermazioni è vera per $x \to 0$?

- a) $f(x) = 4x^2 + o(x^2)$
- b) $f(x) = x^2 + o(x^2)$
- c) $f(x) = 2x^2 + o(x^2)$
- d) $f(x) = 2x^2 + o(x^3)$

### Domanda 6

Quale delle seguenti è la forma di una soluzione particolare dell'equazione $y'' - 2y' + y = e^t$, con $A \in \mathbb{R}$ da determinare?

- a) $A e^t$
- b) $A t e^t$
- c) $A \cos t + B \sin t$ con $A, B \in \mathbb{R}$
- d) $A t^2 e^t$

### Domanda 7

Sia $f : [0, +\infty) \to \mathbb{R}$ continua con $f \geq 0$. Quale delle seguenti affermazioni è vera?

- a) se $\int_0^{+\infty} f(x)\,dx$ converge allora $\lim_{x \to +\infty} f(x) = 0$
- b) se $f(x) \leq \frac{1}{1 + x^2}$ per ogni $x$ allora $\int_0^{+\infty} f(x)\,dx$ converge
- c) se $\lim_{x \to +\infty} f(x) = 0$ allora $\int_0^{+\infty} f(x)\,dx$ converge
- d) se $f(x) \leq \frac{1}{1 + x}$ per ogni $x$ allora $\int_0^{+\infty} f(x)\,dx$ converge

### Domanda 8

Sia $f(x) = \sqrt{1 + x^3}$. La retta tangente al grafico di $f$ nel punto di ascissa $2$ ha equazione:

- a) $y = 2x - 1$
- b) $y = 4x - 5$
- c) $y = \frac16 x + \frac83$
- d) $y = 2x - 4$

### Parte 2 · esercizi

### Esercizio 1 · 5 punti

Si studi il carattere delle seguenti serie.

**(a)** (2 punti) $\displaystyle\sum_{n=1}^{\infty}\left(\frac{\alpha n + 1}{n + 3}\right)^{n}$, al variare di $\alpha \geq 0$.

**(b)** (1,5 punti) $\displaystyle\sum_{n=2}^{\infty}\frac{(-1)^n}{\sqrt n\,\log n}$. Dire se converge semplicemente e se converge assolutamente.

**(c)** (1,5 punti) $\displaystyle\sum_{n=1}^{\infty}\left(\sqrt[3]{n^3 + n} - n\right)$.

### Esercizio 2 · 5 punti

Si consideri la funzione
$$
f(x) = x^{1/x}
$$
**(a)** Determinare il dominio e i limiti agli estremi del dominio, compresi gli eventuali asintoti.

**(b)** Calcolare $f'$ e studiare la monotonia. Determinare estremi relativi e assoluti.

**(c)** Determinare l'immagine di $f$ e dire, al variare di $k > 0$, quante soluzioni ha l'equazione $f(x) = k$.

**(d)** Dire se $f$ si prolunga con continuità in $x = 0$ e se il prolungamento è derivabile in $0$.

### Esercizio 3 · 5 punti

**(a)** (3 punti) Determinare per quali $\alpha \in \mathbb{R}$ converge
$$
\int_0^{+\infty}\frac{\log(1 + x)}{x^{\alpha}\,(1 + x^2)}\,dx
$$

**(b)** (2 punti) Calcolare
$$
\int_1^2\frac{x + 3}{x^3 + x}\,dx
$$

### Esercizio 4 · 5 punti

**(a)** (2 punti) Calcolare, se esistono, i limiti
$$
\lim_{n \to \infty}\left(\frac{n + 2}{n - 1}\right)^{n}; \qquad \lim_{n \to \infty}\left(\frac{n^2 + 1}{n^2 - n}\right)^{n}; \qquad \lim_{n \to \infty} n\left(\sqrt[n]{3} - 1\right)
$$

**(b)** (3 punti) Sia $a_n = (-1)^n\left(1 + \frac1n\right)^n$ per $n \geq 1$ e sia $A = \{a_n : n \geq 1\}$. Dire se $a_n$ ha limite. Determinare estremo superiore e inferiore di $A$ e dire se $A$ ammette massimo e/o minimo.

## Correzione

### Parte 1

### Domanda 1

Sia $(a_n)_{n \geq 1}$ una successione reale. Quale delle seguenti affermazioni è vera?

- a) se $a_n \to 0$ allora $\sum a_n$ converge
- b) se $\sum a_n$ converge allora $\sum a_n^2$ converge
- c) se $\sum \vert a_n\vert$ converge allora $\sum a_n$ converge
- d) se $\sum a_n$ converge allora $\sum \vert a_n\vert$ converge

> [!example]- Soluzione
> **c**. È il **criterio della convergenza assoluta**: se la serie dei moduli converge, converge anche la serie di partenza, senza altre ipotesi sul segno.
> - a) è lo scambio fra condizione necessaria e sufficiente: $a_n = \frac1n \to 0$ ma la serie armonica diverge.
> - b) e d) cadono con $a_n = \frac{(-1)^n}{\sqrt n}$: $\sum a_n$ converge per Leibniz, mentre $\sum a_n^2 = \sum \frac1n$ e $\sum \vert a_n\vert = \sum \frac{1}{\sqrt n}$ divergono. La convergenza semplice non implica quella assoluta.

### Domanda 2

Quante sono le soluzioni complesse dell'equazione $z^5 = \bar z^{\,3}$?

- a) $8$
- b) $9$
- c) $5$
- d) $3$

> [!example]- Soluzione
> **b**. $z = 0$ è soluzione. Per $z = \rho e^{i\theta} \neq 0$ si ha $\bar z = \rho e^{-i\theta}$ e l'equazione diventa $\rho^5 e^{5i\theta} = \rho^3 e^{-3i\theta}$. I moduli danno $\rho^2 = 1$, cioè $\rho = 1$. Gli argomenti danno $5\theta = -3\theta + 2k\pi$, cioè $\theta = k\frac\pi4$, con otto valori distinti $k = 0, 1, \dots, 7$. Sono le $8$ radici ottave dell'unità, più $z = 0$: in tutto nove.
> - a) dimentica $z = 0$, che si perde quando si divide per $\rho$.
> - c) conta il grado $5$ dell'equazione, ma $\bar z$ non è un polinomio in $z$ e il teorema fondamentale dell'algebra non si applica.
> - d) scrive $5\theta = 3\theta + 2k\pi$ senza cambiare segno all'argomento di $\bar z$: ottiene $\theta = k\pi$, due valori, più l'origine.

### Domanda 3

Sia $f : [0, 1] \cup [2, 3] \to \mathbb{R}$ una funzione continua con $f(0) = -1$ e $f(3) = 1$. Quale delle seguenti affermazioni è vera?

- a) esiste $x$ con $f(x) = 0$
- b) $f$ assume tutti i valori dell'intervallo $[-1, 1]$
- c) $f$ è strettamente crescente
- d) $f$ ammette massimo e minimo

> [!example]- Soluzione
> **d**. Il dominio è l'unione di due intervalli chiusi e limitati, quindi è chiuso e limitato. Vale il **teorema di Weierstrass**: una funzione continua su un insieme chiuso e limitato ha massimo e minimo. L'ipotesi che serve è la compattezza del dominio, non che sia un intervallo.
> - a) e b) sono la conclusione del teorema dei valori intermedi (Bolzano), che richiede un **intervallo** come dominio. Qui il dominio ha un buco: $f = -1$ su $[0, 1]$ e $f = 1$ su $[2, 3]$ è continua e non assume nessun valore fra $-1$ e $1$.
> - c) cade con la stessa funzione costante a tratti, che non è strettamente crescente.

### Domanda 4

Sia $f : [0, 2] \to \mathbb{R}$ continua in $[0, 2]$ e derivabile in $(0, 2)$, con $f(0) = 0$ e $f(2) = 4$. Quale delle seguenti affermazioni è vera?

- a) esiste $c \in (0, 2)$ con $f'(c) = 2$
- b) $f'(x) = 2$ per ogni $x \in (0, 2)$
- c) $f$ è crescente
- d) esiste $c \in (0, 2)$ con $f'(c) = 4$

> [!example]- Soluzione
> **a**. È il **teorema di Lagrange**: se $f$ è continua in $[a, b]$ e derivabile in $(a, b)$, esiste $c \in (a, b)$ con $f'(c) = \frac{f(b) - f(a)}{b - a}$. Qui $\frac{4 - 0}{2 - 0} = 2$.
> - b) scambia "esiste un punto" con "in ogni punto": per $f(x) = x^2$ si ha $f'(x) = 2x$, che vale $2$ solo in $x = 1$.
> - c) cade con $f(x) = 2x + \sin(\pi x)$: $f(0) = 0$, $f(2) = 4$, ma $f'(x) = 2 + \pi\cos(\pi x)$ è negativa vicino a $x = 1$.
> - d) usa $f(2) - f(0) = 4$ senza dividere per $b - a = 2$. Per $f(x) = 2x$ vale $f' \equiv 2$ e non esiste nessun punto con $f' = 4$.

### Domanda 5

Sia $f : \mathbb{R} \to \mathbb{R}$ di classe $C^2$ con $f(0) = 0$, $f'(0) = 0$, $f''(0) = 4$. Quale delle seguenti affermazioni è vera per $x \to 0$?

- a) $f(x) = 4x^2 + o(x^2)$
- b) $f(x) = x^2 + o(x^2)$
- c) $f(x) = 2x^2 + o(x^2)$
- d) $f(x) = 2x^2 + o(x^3)$

> [!example]- Soluzione
> **c**. Per la **formula di Taylor con il resto di Peano** all'ordine $2$, $f$ derivabile due volte in $0$: $f(x) = f(0) + f'(0)x + \frac{f''(0)}{2}x^2 + o(x^2) = 0 + 0 + 2x^2 + o(x^2)$.
> - a) dimentica di dividere $f''(0)$ per $2! = 2$.
> - b) usa $\frac{f''(0)}{4}$, un coefficiente inventato.
> - d) pretende un resto più piccolo di quanto garantisca l'ipotesi: con $f$ solo di classe $C^2$ il resto di ordine $3$ non è assicurato. Per $f(x) = 2x^2 + x^{5/2}$ si ha $f'' = 4 + \frac{15}{4}\sqrt x$ continua, $f$ è $C^2$ con i dati richiesti, ma $x^{5/2}$ non è $o(x^3)$.

### Domanda 6

Quale delle seguenti è la forma di una soluzione particolare dell'equazione $y'' - 2y' + y = e^t$, con $A \in \mathbb{R}$ da determinare?

- a) $A e^t$
- b) $A t e^t$
- c) $A \cos t + B \sin t$ con $A, B \in \mathbb{R}$
- d) $A t^2 e^t$

> [!example]- Soluzione
> **d**. L'equazione caratteristica è $\lambda^2 - 2\lambda + 1 = (\lambda - 1)^2 = 0$, con la radice $\lambda = 1$ **doppia**. Il termine noto $e^t$ ha esponente $1$, che è radice con molteplicità $2$: la soluzione particolare si cerca nella forma $A\, t^{2} e^{t}$, con il fattore $t^m$ dove $m$ è la molteplicità. Per la verifica, $y = \frac{t^2}{2}e^t$ risolve l'equazione, quindi $A = \frac12$.
> - a) funzionerebbe se $1$ non fosse radice dell'equazione caratteristica, e invece $e^t$ risolve già l'omogenea.
> - b) funzionerebbe se $1$ fosse radice semplice: anche $te^t$ risolve l'omogenea, quindi inserito nel primo membro dà $0$.
> - c) è la forma adatta a un termine noto $\cos t$ o $\sin t$, non a $e^t$.

### Domanda 7

Sia $f : [0, +\infty) \to \mathbb{R}$ continua con $f \geq 0$. Quale delle seguenti affermazioni è vera?

- a) se $\int_0^{+\infty} f(x)\,dx$ converge allora $\lim_{x \to +\infty} f(x) = 0$
- b) se $f(x) \leq \frac{1}{1 + x^2}$ per ogni $x$ allora $\int_0^{+\infty} f(x)\,dx$ converge
- c) se $\lim_{x \to +\infty} f(x) = 0$ allora $\int_0^{+\infty} f(x)\,dx$ converge
- d) se $f(x) \leq \frac{1}{1 + x}$ per ogni $x$ allora $\int_0^{+\infty} f(x)\,dx$ converge

> [!example]- Soluzione
> **b**. È il **criterio del confronto** per integrali generalizzati: per $0 \leq f \leq g$ su $[0, +\infty)$ con $f, g$ continue, se $\int_0^{+\infty} g$ converge allora converge anche $\int_0^{+\infty} f$. Qui $g = \frac{1}{1 + x^2}$ ha integrale $\frac\pi2$.
> - a) a differenza delle serie, per gli integrali la condizione necessaria non vale: esistono $f \geq 0$ continue con integrale finito che non tendono a $0$, per esempio un picco triangolare di altezza $1$ e base $\frac{1}{2^k}$ centrato in ogni $k \in \mathbb{N}$.
> - c) cade con $f(x) = \frac{1}{1 + x}$: tende a $0$ ma $\int_0^{M}\frac{dx}{1 + x} = \log(1 + M) \to +\infty$.
> - d) maggiorare con una funzione il cui integrale diverge non dice niente sul carattere di $f$: $f(x) = \frac{1}{1 + x}$ stessa soddisfa l'ipotesi e l'integrale diverge.

### Domanda 8

Sia $f(x) = \sqrt{1 + x^3}$. La retta tangente al grafico di $f$ nel punto di ascissa $2$ ha equazione:

- a) $y = 2x - 1$
- b) $y = 4x - 5$
- c) $y = \frac16 x + \frac83$
- d) $y = 2x - 4$

> [!example]- Soluzione
> **a**. $f(2) = \sqrt{9} = 3$. La derivata della composta $\sqrt{u}$ con $u = 1 + x^3$ è $f'(x) = \frac{1}{2\sqrt{1 + x^3}} \cdot 3x^2$, quindi $f'(2) = \frac{12}{2 \cdot 3} = 2$. La retta è $y = 3 + 2(x - 2) = 2x - 1$.
> - b) dimentica il fattore $\frac12$ di $\sqrt u$: usa $f'(2) = 4$.
> - c) dimentica la derivata dell'argomento $3x^2$: usa $f'(2) = \frac{1}{2 \cdot 3} = \frac16$.
> - d) ha la pendenza giusta ma passa per $(2, 0)$ invece che per $(2, 3)$.

### Esercizio 1

> [!example]- Soluzione (a), 2 punti
> I termini sono positivi per ogni $\alpha \geq 0$. Si usa il **criterio della radice**: $\sqrt[n]{a_n} = \frac{\alpha n + 1}{n + 3} \to \alpha$. Per $\alpha < 1$ la serie converge, per $\alpha > 1$ diverge (il limite è maggiore di $1$). Per $\alpha = 1$ il criterio della radice non decide.
> - $\alpha = 1$: $a_n = \left(\frac{n + 1}{n + 3}\right)^n = \left(1 - \frac{2}{n + 3}\right)^n \to e^{-2} \neq 0$. Non è soddisfatta la condizione necessaria $a_n \to 0$, quindi diverge.
> - Conclusione: converge se e solo se $0 \leq \alpha < 1$.
>
> *Punteggio*: radice e limite $\alpha$ (1), caso $\alpha > 1$ (0,25), caso $\alpha = 1$ con $a_n \not\to 0$ (0,75).

> [!example]- Soluzione (b), 1,5 punti
> Sia $b_n = \frac{1}{\sqrt n\,\log n}$ per $n \geq 2$. È $b_n > 0$, strettamente decrescente (il denominatore è prodotto di due funzioni positive crescenti) e $b_n \to 0$. Per il **criterio di Leibniz** la serie $\sum (-1)^n b_n$ converge semplicemente.
> Non converge assolutamente: $\log n \leq \sqrt n$ per ogni $n \geq 1$, quindi $b_n \geq \frac{1}{\sqrt n \sqrt n} = \frac1n$, e per il confronto con la serie armonica $\sum b_n$ diverge.
>
> *Punteggio*: Leibniz con le tre ipotesi (1), non assoluta (0,5).

> [!example]- Soluzione (c), 1,5 punti
> I termini sono positivi. Si scrive $\sqrt[3]{n^3 + n} = n\left(1 + \frac{1}{n^2}\right)^{1/3}$ e con $(1 + t)^{1/3} - 1 \sim \frac t3$ per $t \to 0$:
> $$
> \sqrt[3]{n^3 + n} - n = n\left[\left(1 + \frac1{n^2}\right)^{1/3} - 1\right] \sim n \cdot \frac{1}{3n^2} = \frac{1}{3n}
> $$
> Per il **confronto asintotico** con la serie armonica $\sum \frac{1}{3n}$ la serie diverge a $+\infty$.
>
> *Punteggio*: stima asintotica (1), conclusione con il criterio (0,5).

### Esercizio 2

> [!example]- Soluzione
> **(a)** $f(x) = e^{\frac{\log x}{x}}$, definita per $x > 0$: dominio $(0, +\infty)$. Per $x \to 0^+$, $\frac{\log x}{x} \to -\infty$, quindi $f(x) \to 0$. Per $x \to +\infty$, $\frac{\log x}{x} \to 0$, quindi $f(x) \to 1$: asintoto orizzontale $y = 1$ a $+\infty$. Non ci sono asintoti obliqui (il limite $\frac{f(x)}{x}$ vale $0$) né verticali.
>
> **(b)** $f'(x) = f(x)\cdot\frac{1 - \log x}{x^2} = x^{\frac1x - 2}\,(1 - \log x)$. Con $f > 0$ il segno dipende da $1 - \log x$: $f' > 0$ per $0 < x < e$, $f' < 0$ per $x > e$. Quindi $f$ cresce su $(0, e]$ e decresce su $[e, +\infty)$. Il punto $x = e$ è di massimo assoluto, con $f(e) = e^{1/e} \approx 1{,}44$. Non ci sono altri estremi relativi. Non c'è minimo: l'estremo inferiore è $0$ e non viene assunto.
>
> **(c)** $f$ è continua e strettamente crescente su $(0, e]$ con $f \to 0^+$ in $0$ e $f(e) = e^{1/e}$: l'immagine di $(0, e]$ è $(0, e^{1/e}]$. Su $[e, +\infty)$ è strettamente decrescente da $e^{1/e}$ a $1$ (non assunto): immagine $(1, e^{1/e}]$. Quindi $f((0, +\infty)) = (0, e^{1/e}]$.
> Numero di soluzioni di $f(x) = k$: per $k \leq 0$ o $k > e^{1/e}$ nessuna; per $k = e^{1/e}$ una sola ($x = e$); per $1 < k < e^{1/e}$ due, una in $(0, e)$ e una in $(e, +\infty)$; per $k = 1$ una sola, $x = 1$ (su $(e, +\infty)$ la funzione resta maggiore di $1$); per $0 < k < 1$ una sola in $(0, 1)$.
> Controllo del caso $1 < k < e^{1/e}$: $f(1) = 1$ e $f$ cresce fino a $e^{1/e}$ passando per $k$ in $(1, e)$, poi decresce verso $1$ passando per $k$ in $(e, +\infty)$.
>
> **(d)** Poiché $\lim_{x \to 0^+} f(x) = 0$, ponendo $f(0) = 0$ si ottiene un prolungamento continuo in $0$. Per la derivabilità si usa il corollario del teorema di Lagrange: se il prolungamento è continuo in $0$ e $\lim_{x \to 0^+} f'(x)$ esiste, quello è la derivata destra. Qui $f'(x) = e^{\frac{\log x}{x}}\cdot\frac{1 - \log x}{x^2}$. Con $t = \frac1x \to +\infty$ diventa $e^{-t\log t}\,t^2\,(1 + \log t)$, e $e^{-t\log t}$ tende a $0$ più in fretta di qualunque potenza di $t$: $f'(x) \to 0$. Quindi il prolungamento è derivabile in $0$ con derivata $0$.
>
> *Punteggio*: dominio e limiti con asintoto (1), derivata, monotonia ed estremi (1,5), immagine e numero di soluzioni (1,5), prolungamento e derivata in $0$ (1).

### Esercizio 3

> [!example]- Soluzione (a), 3 punti
> L'integranda è continua e positiva su $(0, +\infty)$, con due punti da studiare.
> - **In $0^+$**: $\log(1 + x) \sim x$ e $1 + x^2 \to 1$, quindi $f(x) \sim \frac{x}{x^{\alpha}} = \frac{1}{x^{\alpha - 1}}$. Converge se e solo se $\alpha - 1 < 1$, cioè $\alpha < 2$.
> - **In $+\infty$**: $f(x) \sim \frac{\log x}{x^{\alpha + 2}}$. Se $\alpha + 2 > 1$ si ha $\frac{\log x}{x^{\alpha + 2}} = o\!\left(\frac{1}{x^{s}}\right)$ per ogni $s$ con $1 < s < \alpha + 2$, quindi converge. Se $\alpha + 2 \leq 1$ si ha $\frac{\log x}{x^{\alpha + 2}} \geq \frac{1}{x^{\alpha+2}}$ per $x \geq e$ e diverge. Converge se e solo se $\alpha > -1$.
> - **Conclusione**: l'integrale converge se e solo se $-1 < \alpha < 2$.
>
> *Punteggio*: studio in $0$ (1), studio in $+\infty$ con il logaritmo (1,5), conclusione (0,5).

> [!example]- Soluzione (b), 2 punti
> Si scompone con le **frazioni parziali**: $x^3 + x = x(x^2 + 1)$ e
> $$
> \frac{x + 3}{x(x^2 + 1)} = \frac{A}{x} + \frac{Bx + C}{x^2 + 1}
> $$
> Moltiplicando: $x + 3 = A(x^2 + 1) + (Bx + C)x$, da cui $A + B = 0$, $C = 1$, $A = 3$, quindi $B = -3$. Allora
> $$
> \int \frac{x + 3}{x^3 + x}\,dx = 3\log x - \frac32\log(x^2 + 1) + \arctan x + c
> $$
> Da $1$ a $2$: $\left(3\log 2 - \frac32\log 5 + \arctan 2\right) - \left(0 - \frac32\log 2 + \frac\pi4\right) = \frac92\log 2 - \frac32\log 5 + \arctan 2 - \frac\pi4 \approx 1{,}03$.
>
> *Punteggio*: scomposizione (1), primitiva (0,5), valutazione agli estremi (0,5).

### Esercizio 4

> [!example]- Soluzione (a), 2 punti
> **Primo limite.** Forma $1^\infty$: $\frac{n + 2}{n - 1} = 1 + \frac{3}{n - 1}$. Con $b_n = \frac{3}{n - 1} \to 0$:
> $$
> \left(1 + b_n\right)^n = \left[\left(1 + b_n\right)^{1/b_n}\right]^{n b_n}
> $$
> La base tende a $e$ e $n b_n = \frac{3n}{n - 1} \to 3$. Il limite è $e^3$.
>
> **Secondo limite.** $\frac{n^2 + 1}{n^2 - n} = 1 + \frac{n + 1}{n^2 - n}$, con $b_n = \frac{n + 1}{n^2 - n} \to 0$ e $n b_n = \frac{n(n + 1)}{n^2 - n} \to 1$. Il limite è $e$.
>
> **Terzo limite.** Con $t = \frac1n \to 0$ e il limite notevole $\frac{a^t - 1}{t} \to \log a$: $n(\sqrt[n]{3} - 1) = \frac{3^{1/n} - 1}{1/n} \to \log 3$.
>
> *Punteggio*: $0{,}75$ ciascuno per i primi due, $0{,}5$ per il terzo.

> [!example]- Soluzione (b), 3 punti
> Sia $e_n = \left(1 + \frac1n\right)^n$. Per il **teorema sulla successione di Nepero**, $e_n$ è strettamente crescente e $e_n \to e$, quindi $2 = e_1 \leq e_n < e$ per ogni $n$. Allora $a_n = (-1)^n e_n$:
> - per $n$ pari, $a_n = e_n > 0$ è strettamente crescente verso $e$;
> - per $n$ dispari, $a_n = -e_n < 0$ è strettamente decrescente verso $-e$.
>
> **Limite.** Le sottosuccessioni dei pari e dei dispari tendono a $e$ e a $-e$, che sono diversi: il limite di $a_n$ non esiste.
>
> **Estremi.** Ogni $a_n$ soddisfa $-e < a_n < e$, quindi $e$ è maggiorante e $-e$ è minorante. Inoltre $a_{2k} \to e$, quindi per ogni $\varepsilon > 0$ esiste un termine pari maggiore di $e - \varepsilon$: $\sup A = e$. Analogamente con i dispari $\inf A = -e$. Poiché $a_n \neq \pm e$ per ogni $n$ (la disuguaglianza è stretta), né il massimo né il minimo esistono.
>
> *Punteggio*: monotonia e limiti delle sottosuccessioni, quindi nessun limite (1), $\sup$ e $\inf$ con la giustificazione (1,5), niente massimo e niente minimo (0,5).

### Griglia dei punti

**Parte 1.** Ogni domanda: $+1{,}5$ giusta, $-0{,}5$ sbagliata, $0$ non data. Risposte: 1 c, 2 b, 3 d, 4 a, 5 c, 6 d, 7 b, 8 a. Soglia: $5$ su $12$.

**Parte 2.** Ogni esercizio vale $5$ punti. La griglia è una stima fatta per questa simulazione, non quella del prof.

| Esercizio | Punto | Cosa si guarda | Punti |
| --- | --- | --- | --- |
| 1 | a | radice, limite $\alpha$, caso $\alpha > 1$ | 1,25 |
| 1 | a | caso $\alpha = 1$ con condizione necessaria | 0,75 |
| 1 | b | Leibniz con le tre ipotesi | 1 |
| 1 | b | non converge assolutamente | 0,5 |
| 1 | c | stima asintotica | 1 |
| 1 | c | confronto con la serie armonica | 0,5 |
| 2 | a | dominio, limiti, asintoto $y = 1$ | 1 |
| 2 | b | derivata, monotonia, massimo in $e$, niente minimo | 1,5 |
| 2 | c | immagine $(0, e^{1/e}]$ | 0,75 |
| 2 | c | numero di soluzioni al variare di $k$ | 0,75 |
| 2 | d | prolungamento continuo e derivata destra $0$ | 1 |
| 3 | a | studio in $0$ | 1 |
| 3 | a | studio in $+\infty$ | 1,5 |
| 3 | a | conclusione $-1 < \alpha < 2$ | 0,5 |
| 3 | b | frazioni parziali | 1 |
| 3 | b | primitiva e valore | 1 |
| 4 | a | primo e secondo limite | 1,5 |
| 4 | a | terzo limite | 0,5 |
| 4 | b | monotonia e limiti, nessun limite | 1 |
| 4 | b | $\sup A = e$, $\inf A = -e$ con giustificazione | 1,5 |
| 4 | b | niente massimo e minimo | 0,5 |
