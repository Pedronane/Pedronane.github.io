---
title: Simulazione scritto 4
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

Quarta simulazione dello scritto integrale: 8 crocette e 4 esercizi da 5 punti, totale 32. Le crocette a enunciato sono cinque su otto: bisogna scegliere l'affermazione vera fra ipotesi incomplete, implicazioni scambiate e controesempi. Gli esercizi sono su serie, studio di una funzione con arctan, integrale generalizzato con parametro e successione per ricorrenza. Le domande sono nuove, costruite sui tipi dei temi passati.

> [!info] Regole
> - **150 minuti**, niente calcolatrice, formulario A4 ammesso. Fai partire il cronometro e non guardare la correzione prima della fine.
> - **Test**: ogni risposta corretta vale $1{,}5$ punti, ogni risposta non data vale $0$ punti, ogni risposta sbagliata vale $-0{,}5$ punti. Il test è superato con almeno $5$ punti su $12$; sotto soglia gli esercizi non si correggono.
> - **Esercizi con svolgimento**: scrivere in modo sintetico lo svolgimento dei seguenti esercizi. Ogni esercizio vale $5$ punti, massimo $20$ punti.

## Testo

### Parte 1 · crocette

### Domanda 1

Sia $(a_n)_{n \geq 1}$ una successione di numeri reali. Quale delle seguenti affermazioni è vera?

- a) se $a_n \to 0$, allora la serie $\sum (-1)^n a_n$ converge
- b) se $a_n > 0$ e $a_n \to 0$, allora la serie $\sum (-1)^n a_n$ converge assolutamente
- c) se la serie $\sum a_n$ converge, allora la serie $\sum (-1)^n a_n$ converge
- d) se $a_n > 0$ è decrescente e $a_n \to 0$, allora la serie $\sum (-1)^n a_n$ converge

### Domanda 2

Quale delle seguenti affermazioni sull'equazione $z^6 = 64$ in $\mathbb{C}$ è vera?

- a) le soluzioni sono i sei numeri $2e^{ik\pi/3}$, $k = 0, 1, 2, 3, 4, 5$
- b) le soluzioni sono i sei numeri $64\,e^{ik\pi/3}$, $k = 0, 1, 2, 3, 4, 5$
- c) le uniche soluzioni sono $2$ e $-2$
- d) le soluzioni sono i sei numeri $2e^{ik\pi/6}$, $k = 0, 1, 2, 3, 4, 5$

### Domanda 3

Sia $f : [0, 2] \to \mathbb{R}$ una funzione continua con $f(0) = 1$ e $f(2) = 3$. Quale delle seguenti affermazioni è vera?

- a) $f$ si annulla in almeno un punto di $[0, 2]$
- b) $f$ è crescente
- c) $f$ assume ogni valore dell'intervallo $[1, 3]$
- d) il massimo di $f$ in $[0, 2]$ vale $3$

### Domanda 4

Sia $f : \mathbb{R} \to \mathbb{R}$ una funzione derivabile e sia $x_0 \in \mathbb{R}$. Quale delle seguenti affermazioni è vera?

- a) se $f'(x_0) = 0$, allora $x_0$ è un punto di estremo relativo
- b) se $x_0$ è un punto di minimo relativo, allora $f'(x_0) = 0$
- c) se $f'(x_0) = 0$ e $f''(x_0) = 0$, allora $x_0$ è un punto di flesso
- d) la funzione $f'$ è continua in $\mathbb{R}$

### Domanda 5

Sia $f(x) = e^{x^2} \sin(x^2)$. Quanto vale $f^{(6)}(0)$?

- a) $120$
- b) $\frac13$
- c) $720$
- d) $240$

### Domanda 6

Si consideri l'equazione $y'' - 2y' + y = e^t$. Quale delle seguenti è la forma di una soluzione particolare, con $c$ costante da determinare?

- a) $y_p(t) = c\, e^t$
- b) $y_p(t) = c\, t\, e^t$
- c) $y_p(t) = c\, t^2 e^t$
- d) $y_p(t) = c\, t^3 e^t$

### Domanda 7

Sia $f : [1, +\infty) \to \mathbb{R}$ continua. Quale delle seguenti affermazioni è vera?

- a) se $\int_1^{+\infty} \vert f(x)\vert\, dx$ converge, allora $\int_1^{+\infty} f(x)\, dx$ converge
- b) se $\int_1^{+\infty} f(x)\, dx$ converge, allora $\int_1^{+\infty} \vert f(x)\vert\, dx$ converge
- c) se $f(x) \to 0$ per $x \to +\infty$, allora $\int_1^{+\infty} f(x)\, dx$ converge
- d) se $\int_1^{+\infty} f(x)\, dx$ converge, allora $f(x) \to 0$ per $x \to +\infty$

### Domanda 8

Quante soluzioni reali ha l'equazione $x^2 e^{-x} = 1$?

- a) nessuna
- b) esattamente una
- c) esattamente due
- d) esattamente tre

### Parte 2 · esercizi

### Esercizio 1 · 5 punti

Si studi il carattere delle seguenti serie.

**(a)** al variare di $\alpha \in \mathbb{R}$:
$$
\sum_{n=1}^{\infty} n^{\alpha}\left(1 - \cos\frac1n\right)
$$

**(b)** al variare di $x \in \mathbb{R}$:
$$
\sum_{n=1}^{\infty} \left(\frac{n}{n+2}\right)^{n^2} x^n
$$

**(c)** dire se converge semplicemente e se converge assolutamente:
$$
\sum_{n=1}^{\infty} (-1)^n \arctan\frac{1}{\sqrt n}
$$

### Esercizio 2 · 5 punti

Sia
$$
f(x) = \arctan\frac1x + \frac x2.
$$

- determinare il dominio, studiare la parità e calcolare i limiti agli estremi del dominio, compresi i limiti laterali in $0$, e gli asintoti, anche obliqui;
- calcolare $f'$, studiare la monotonia e trovare gli estremi relativi;
- studiare la convessità;
- determinare l'immagine di $f$ e tracciare un grafico qualitativo.

### Esercizio 3 · 5 punti

**(a)** Determinare tutti i valori di $\alpha \in \mathbb{R}$ per cui l'integrale generalizzato
$$
\int_0^{+\infty} \frac{\ln(1 + x^2)}{x^{\alpha}}\, dx
$$
converge.

**(b)** Calcolare
$$
\int_0^1 \frac{x + 2}{(x + 1)(x^2 + 1)}\, dx.
$$

### Esercizio 4 · 5 punti

Si consideri la successione definita per ricorrenza da
$$
a_0 = a, \qquad a_{n+1} = a_n^2 - 2a_n + 2.
$$

- trovare i punti fissi della ricorrenza e mostrare che $a_n = 1 + (a - 1)^{2^n}$ per ogni $n$;
- per $a = \frac32$ studiare la monotonia e la limitatezza e calcolare $\lim a_n$;
- per $a = 3$ calcolare $\lim a_n$;
- al variare di $a \in \mathbb{R}$ dire per quali valori la successione converge e a quale limite.

## Correzione

### Parte 1

### Domanda 1

Sia $(a_n)_{n \geq 1}$ una successione di numeri reali. Quale delle seguenti affermazioni è vera?

- a) se $a_n \to 0$, allora la serie $\sum (-1)^n a_n$ converge
- b) se $a_n > 0$ e $a_n \to 0$, allora la serie $\sum (-1)^n a_n$ converge assolutamente
- c) se la serie $\sum a_n$ converge, allora la serie $\sum (-1)^n a_n$ converge
- d) se $a_n > 0$ è decrescente e $a_n \to 0$, allora la serie $\sum (-1)^n a_n$ converge

> [!example]- Soluzione
> **d**. È il criterio di Leibniz (nelle slide «di Leibnitz»): una serie a segni alterni $\sum (-1)^n a_n$ con $a_n > 0$, $a_n$ decrescente e $a_n \to 0$ converge. Servono tutte e tre le ipotesi.
> - a) Manca la positività e la decrescenza. Con $a_n = \frac{1}{\sqrt n} + \frac{(-1)^n}{n}$ si ha $a_n > 0$, $a_n \to 0$, e $(-1)^n a_n = \frac{(-1)^n}{\sqrt n} + \frac1n$ è la somma di una serie convergente (Leibniz) e della serie armonica divergente, quindi diverge.
> - b) Il criterio dà la convergenza semplice, non quella assoluta: $a_n = \frac1n$ soddisfa le ipotesi ma $\sum \frac1n$ diverge.
> - c) Cambiare i segni può rompere la convergenza: $a_n = \frac{(-1)^n}{n}$ dà $\sum a_n$ convergente ma $\sum (-1)^n a_n = \sum \frac1n$ divergente.

### Domanda 2

Quale delle seguenti affermazioni sull'equazione $z^6 = 64$ in $\mathbb{C}$ è vera?

- a) le soluzioni sono i sei numeri $2e^{ik\pi/3}$, $k = 0, 1, 2, 3, 4, 5$
- b) le soluzioni sono i sei numeri $64\,e^{ik\pi/3}$, $k = 0, 1, 2, 3, 4, 5$
- c) le uniche soluzioni sono $2$ e $-2$
- d) le soluzioni sono i sei numeri $2e^{ik\pi/6}$, $k = 0, 1, 2, 3, 4, 5$

> [!example]- Soluzione
> **a**. Le radici $n$-esime di $w = \rho e^{i\theta}$ sono $\sqrt[n]{\rho}\,e^{i(\theta + 2k\pi)/n}$ per $k = 0, \dots, n - 1$. Con $w = 64$, $\rho = 64$, $\theta = 0$, $n = 6$: modulo $\sqrt[6]{64} = 2$ e argomenti $\frac{2k\pi}{6} = \frac{k\pi}3$.
> - b) Sbaglia il modulo: $\left(64\right)^6 \neq 64$. Il modulo della radice è $\sqrt[6]{64}$, non $64$.
> - c) Le soluzioni reali sono $\pm 2$, ma in $\mathbb{C}$ un polinomio di grado $6$ ha $6$ radici contate con molteplicità: ce ne sono altre quattro non reali, per esempio $2e^{i\pi/3} = 1 + i\sqrt3$.
> - d) Sbaglia l'angolo: per $k = 1$, $\left(2e^{i\pi/6}\right)^6 = 64\,e^{i\pi} = -64 \neq 64$.

### Domanda 3

Sia $f : [0, 2] \to \mathbb{R}$ una funzione continua con $f(0) = 1$ e $f(2) = 3$. Quale delle seguenti affermazioni è vera?

- a) $f$ si annulla in almeno un punto di $[0, 2]$
- b) $f$ è crescente
- c) $f$ assume ogni valore dell'intervallo $[1, 3]$
- d) il massimo di $f$ in $[0, 2]$ vale $3$

> [!example]- Soluzione
> **c**. È il teorema dei valori intermedi, conseguenza di Bolzano (una funzione continua su un intervallo chiuso e limitato che cambia segno si annulla): per $y_0 \in [1, 3]$ si applica Bolzano a $g(x) = f(x) - y_0$, continua su $[0, 2]$, con $g(0) = 1 - y_0 \leq 0 \leq 3 - y_0 = g(2)$.
> - a) Bolzano richiede segni opposti agli estremi: $f(x) = 1 + x$ è continua con $f(0) = 1$ e $f(2) = 3$ e non si annulla.
> - b) La continuità non dà monotonia: $f(x) = 1 + 3x - x^2$ ha $f(0) = 1$ e $f(2) = 3$, ma cresce fino a $x = \frac32$ e poi decresce.
> - d) Per Weierstrass il massimo esiste, ma non vale per forza $f(2)$: con la stessa $f(x) = 1 + 3x - x^2$ il massimo è $f\left(\frac32\right) = \frac{13}{4} > 3$.

### Domanda 4

Sia $f : \mathbb{R} \to \mathbb{R}$ una funzione derivabile e sia $x_0 \in \mathbb{R}$. Quale delle seguenti affermazioni è vera?

- a) se $f'(x_0) = 0$, allora $x_0$ è un punto di estremo relativo
- b) se $x_0$ è un punto di minimo relativo, allora $f'(x_0) = 0$
- c) se $f'(x_0) = 0$ e $f''(x_0) = 0$, allora $x_0$ è un punto di flesso
- d) la funzione $f'$ è continua in $\mathbb{R}$

> [!example]- Soluzione
> **b**. È il teorema di Fermat: se $x_0$ è un punto di estremo relativo interno al dominio e $f$ è derivabile in $x_0$, allora $f'(x_0) = 0$. Qui il dominio è $\mathbb{R}$, quindi ogni punto è interno.
> - a) È il viceversa di Fermat, falso: $f(x) = x^3$ ha $f'(0) = 0$ ma è strettamente crescente.
> - c) Anche con $f'' (x_0) = 0$ si può avere un estremo: $f(x) = x^4$ ha $f'(0) = f''(0) = 0$ e in $0$ un minimo.
> - d) Derivabile non vuol dire $C^1$: $f(x) = x^2 \sin\frac1x$ per $x \neq 0$ e $f(0) = 0$ è derivabile in ogni punto con $f'(0) = 0$, ma $f'(x) = 2x\sin\frac1x - \cos\frac1x$ per $x \neq 0$ non ha limite per $x \to 0$.

### Domanda 5

Sia $f(x) = e^{x^2} \sin(x^2)$. Quanto vale $f^{(6)}(0)$?

- a) $120$
- b) $\frac13$
- c) $720$
- d) $240$

> [!example]- Soluzione
> **d**. Con $u = x^2$, $e^u = 1 + u + \frac{u^2}2 + o(u^2)$ e $\sin u = u - \frac{u^3}6 + o(u^3)$. Il termine in $u^3$ del prodotto è $u\cdot\frac{u^2}2 - \frac{u^3}6 = \frac{u^3}3$, quindi $f(x) = x^2 + x^4 + \frac13 x^6 + o(x^6)$. Il coefficiente di $x^6$ in Taylor è $\frac{f^{(6)}(0)}{6!}$, da cui $f^{(6)}(0) = 720 \cdot \frac13 = 240$.
> - a) Usa il coefficiente $\frac16$ al posto di $\frac13$, cioè dimentica il contributo di $e^u$ al prodotto.
> - b) Dà il coefficiente di $x^6$ e non la derivata: manca il fattore $6!$.
> - c) Prende il coefficiente uguale a $1$, come se fosse il primo termine $x^2$ ripetuto.

### Domanda 6

Si consideri l'equazione $y'' - 2y' + y = e^t$. Quale delle seguenti è la forma di una soluzione particolare, con $c$ costante da determinare?

- a) $y_p(t) = c\, e^t$
- b) $y_p(t) = c\, t\, e^t$
- c) $y_p(t) = c\, t^2 e^t$
- d) $y_p(t) = c\, t^3 e^t$

> [!example]- Soluzione
> **c**. Il polinomio caratteristico è $\lambda^2 - 2\lambda + 1 = (\lambda - 1)^2$, con $\lambda = 1$ radice doppia. Il termine noto $e^t$ è risonante con molteplicità $2$, quindi col metodo di somiglianza si cerca $y_p = c\,t^2 e^t$. Sostituendo, $c = \frac12$ e la soluzione generale è $y(t) = \left(c_1 + c_2 t + \frac{t^2}2\right)e^t$.
> - a) $e^t$ risolve l'omogenea: dà $0$ al primo membro e non può dare $e^t$.
> - b) Anche $t e^t$ risolve l'omogenea (è la seconda soluzione della radice doppia): dà $0$ al primo membro.
> - d) Un grado in più del necessario: $t^3 e^t$ produce $6c\,t\,e^t$, con un termine in $t e^t$ che non compare nel secondo membro.

### Domanda 7

Sia $f : [1, +\infty) \to \mathbb{R}$ continua. Quale delle seguenti affermazioni è vera?

- a) se $\int_1^{+\infty} \vert f(x)\vert\, dx$ converge, allora $\int_1^{+\infty} f(x)\, dx$ converge
- b) se $\int_1^{+\infty} f(x)\, dx$ converge, allora $\int_1^{+\infty} \vert f(x)\vert\, dx$ converge
- c) se $f(x) \to 0$ per $x \to +\infty$, allora $\int_1^{+\infty} f(x)\, dx$ converge
- d) se $\int_1^{+\infty} f(x)\, dx$ converge, allora $f(x) \to 0$ per $x \to +\infty$

> [!example]- Soluzione
> **a**. È il criterio della convergenza assoluta per gli integrali generalizzati: se $\int \vert f\vert$ converge, converge anche $\int f$, perché $0 \leq f + \vert f\vert \leq 2\vert f\vert$ e si applica il confronto a $f + \vert f\vert$.
> - b) Il viceversa è falso: $\int_1^{+\infty} \frac{\sin x}{x}\, dx$ converge, ma $\int_1^{+\infty} \frac{\vert\sin x\vert}{x}\, dx$ diverge.
> - c) $f(x) \to 0$ non basta: $f(x) = \frac1x$ tende a $0$ e $\int_1^{+\infty}\frac{dx}{x}$ diverge.
> - d) Con la sola convergenza non si ha $f \to 0$: $f(x) = \sin(x^2)$ ha integrale generalizzato convergente (integrale di Fresnel) ma oscilla fra $-1$ e $1$ e non ha limite. Il viceversa vale solo per $f$ a segno costante e monotona.

### Domanda 8

Quante soluzioni reali ha l'equazione $x^2 e^{-x} = 1$?

- a) nessuna
- b) esattamente una
- c) esattamente due
- d) esattamente tre

> [!example]- Soluzione
> **b**. Sia $g(x) = x^2 e^{-x}$. Allora $g'(x) = (2x - x^2)\,e^{-x} = x(2 - x)\,e^{-x}$:
> - $g$ decresce in $(-\infty, 0)$ da $+\infty$ a $g(0) = 0$;
> - $g$ cresce in $(0, 2)$ da $0$ a $g(2) = 4e^{-2} \approx 0{,}54$;
> - $g$ decresce in $(2, +\infty)$ da $0{,}54$ a $0$.
>
> In $(-\infty, 0)$ la funzione è continua e strettamente decrescente da $+\infty$ a $0$, quindi assume il valore $1$ esattamente una volta (valori intermedi più monotonia). Su $[0, +\infty)$ il massimo è $4e^{-2} < 1$, quindi non ci sono altre soluzioni. La soluzione è $x \approx -0{,}703$.
> - a) Esiste, per il ramo $x < 0$ dove $g \to +\infty$ per $x \to -\infty$ e $g(0) = 0 < 1$.
> - c) e d) Si arriva a $2$ o $3$ pensando alla parabola $x^2$ che incontra l'esponenziale $e^x$ come a una parabola che taglia una retta. Qui sul lato $x > 0$ vale $x^2 < e^x$ sempre, perché $\max g < 1$.

### Esercizio 1

> [!example]- Soluzione (a), 2 punti
> I termini sono positivi: $1 - \cos\frac1n \geq 0$. Da $1 - \cos t \sim \frac{t^2}2$ per $t \to 0$, con $t = \frac1n$,
> $$
> n^\alpha\left(1 - \cos\frac1n\right) \sim \frac{n^{\alpha}}{2n^2} = \frac12\, \frac{1}{n^{2 - \alpha}}.
> $$
> Per il confronto asintotico la serie ha lo stesso carattere di $\sum \frac{1}{n^{2 - \alpha}}$, che converge se e solo se $2 - \alpha > 1$.
> **Converge se e solo se $\alpha < 1$.**
> *Punteggio suggerito*: equivalenza asintotica $1$, confronto e condizione $1$.

> [!example]- Soluzione (b), 2 punti
> Si usa il criterio della radice sui valori assoluti:
> $$
> \sqrt[n]{\vert a_n\vert} = \left(\frac{n}{n+2}\right)^n \vert x\vert = \frac{\vert x\vert}{\left(1 + \frac2n\right)^n} \longrightarrow \frac{\vert x\vert}{e^2}.
> $$
> - Se $\vert x\vert < e^2$ la serie converge assolutamente.
> - Se $\vert x\vert > e^2$ il termine generale non tende a $0$ (la radice $n$-esima supera $1$ da un certo punto in poi), quindi la serie non converge.
> - Se $\vert x\vert = e^2$ il criterio non decide: si guarda $\vert a_n\vert = \left(\frac{n}{n+2}\right)^{n^2} e^{2n}$. Il logaritmo vale $2n - n^2\ln\left(1 + \frac2n\right) = 2n - n^2\left(\frac2n - \frac{2}{n^2} + \frac{8}{3n^3} + o\left(\frac1{n^3}\right)\right) = 2 - \frac{8}{3n} + o\left(\frac1n\right) \to 2$, quindi $\vert a_n\vert \to e^2 \neq 0$ e la condizione necessaria fallisce.
>
> **Converge se e solo se $\vert x\vert < e^2$.**
> *Punteggio suggerito*: radice con limite $\frac{\vert x\vert}{e^2}$ $1$, caso $\vert x\vert > e^2$ $0{,}5$, caso $\vert x\vert = e^2$ $0{,}5$.

> [!example]- Soluzione (c), 1 punto
> Sia $b_n = \arctan\frac1{\sqrt n}$. È positivo, decrescente (composizione della funzione crescente $\arctan$ con $\frac{1}{\sqrt n}$ decrescente) e tende a $\arctan 0 = 0$: per Leibniz la serie **converge semplicemente**.
> Per la convergenza assoluta, $\arctan t \sim t$ per $t \to 0$ dà $b_n \sim \frac1{\sqrt n}$, e $\sum \frac{1}{n^{1/2}}$ diverge ($\frac12 \leq 1$): per il confronto asintotico $\sum b_n$ diverge, quindi **non converge assolutamente**.
> *Punteggio suggerito*: Leibniz con le tre ipotesi $0{,}5$, mancata convergenza assoluta $0{,}5$.

### Esercizio 2

> [!example]- Soluzione
> **Dominio e parità.** Il dominio è $\mathbb{R} \setminus \{0\}$. La funzione è dispari: $\arctan$ è dispari, quindi $f(-x) = \arctan\left(-\frac1x\right) - \frac x2 = -f(x)$. Basta studiare $x > 0$ e riflettere.
>
> **Limiti e asintoti.** Per $x \to 0^+$, $\frac1x \to +\infty$ e $f \to \frac\pi2$; per $x \to 0^-$, $f \to -\frac\pi2$. In $0$ c'è una discontinuità di prima specie (salto di ampiezza $\pi$), non ci sono asintoti verticali. Per $x \to \pm\infty$, $\arctan\frac1x \to 0$, quindi $f(x) \to \pm\infty$ e $\frac{f(x)}{x} \to \frac12$, $f(x) - \frac x2 = \arctan\frac1x \to 0$: asintoto obliquo $y = \frac x2$, sia a $+\infty$ sia a $-\infty$.
>
> **Derivata e monotonia.** Per la derivata della composta, $\frac{d}{dx}\arctan\frac1x = \frac{1}{1 + 1/x^2}\cdot\left(-\frac1{x^2}\right) = -\frac{1}{1 + x^2}$, quindi
> $$
> f'(x) = \frac12 - \frac{1}{1 + x^2} = \frac{x^2 - 1}{2\,(1 + x^2)}.
> $$
> Si annulla in $x = \pm 1$ ed è positiva per $\vert x\vert > 1$:
> - $x < -1$: $f$ crescente da $-\infty$ a $f(-1)$;
> - $-1 < x < 0$: $f$ decrescente da $f(-1)$ a $-\frac\pi2$;
> - $0 < x < 1$: $f$ decrescente da $\frac\pi2$ a $f(1)$;
> - $x > 1$: $f$ crescente da $f(1)$ a $+\infty$.
>
> Con $f(1) = \frac\pi4 + \frac12 \approx 1{,}285$ e $f(-1) = -\frac\pi4 - \frac12$: $x = -1$ è un massimo relativo, $x = 1$ un minimo relativo. Nessuno dei due è assoluto, perché $f$ è illimitata sopra e sotto.
>
> **Convessità.** $f''(x) = \frac{2x}{(1 + x^2)^2}$: concava per $x < 0$, convessa per $x > 0$. In $x = 0$ il segno cambia ma $0$ non sta nel dominio, quindi non ci sono flessi.
>
> **Immagine.** Su $(0, +\infty)$ il minimo $\frac\pi4 + \frac12$ è assunto in $x = 1$, e vale meno di $\frac\pi2$ (il limite in $0^+$): l'immagine è $\left[\frac\pi4 + \frac12, +\infty\right)$, perché $f$ è continua e illimitata. Per la simmetria dispari, su $(-\infty, 0)$ l'immagine è $\left(-\infty, -\frac\pi4 - \frac12\right]$. Quindi
> $$
> \operatorname{Im} f = \left(-\infty, -\tfrac\pi4 - \tfrac12\right] \cup \left[\tfrac\pi4 + \tfrac12, +\infty\right).
> $$
>
> **Grafico.** A destra di $0$ la curva parte da $\frac\pi2$, scende fino a $\left(1, \frac\pi4 + \frac12\right)$ e poi risale seguendo $y = \frac x2$ da sopra. A sinistra è il simmetrico rispetto all'origine.
>
> *Punteggio suggerito*: dominio, parità, limiti e asintoti $1{,}5$; derivata, monotonia ed estremi $2$; convessità $0{,}5$; immagine e grafico $1$.

### Esercizio 3

> [!example]- Soluzione (a), 3 punti
> L'integranda è positiva e continua su $(0, +\infty)$; si spezza in $\int_0^1 + \int_1^{+\infty}$.
> - **In $0$.** $\ln(1 + x^2) \sim x^2$ per $x \to 0$, quindi l'integranda è asintotica a $\frac{1}{x^{\alpha - 2}}$. Per il confronto con $\int_0^1 \frac{dx}{x^{\alpha - 2}}$ converge se e solo se $\alpha - 2 < 1$, cioè $\alpha < 3$.
> - **In $+\infty$.** $\ln(1 + x^2) \sim 2\ln x$. Se $\alpha \leq 1$ l'integranda è $\geq \frac{c}{x}$ per $x$ grande e l'integrale diverge. Se $\alpha > 1$ si sceglie $\varepsilon$ con $1 < 1 + \varepsilon < \alpha$ e si usa $\ln(1 + x^2) = o(x^{\alpha - 1 - \varepsilon})$, che dà $\frac{\ln(1 + x^2)}{x^\alpha} = o\left(\frac1{x^{1 + \varepsilon}}\right)$: converge per confronto. Quindi converge in $+\infty$ se e solo se $\alpha > 1$.
>
> **Converge se e solo se $1 < \alpha < 3$.**
> *Punteggio suggerito*: spezzare $0{,}5$, condizione in $0$ $1$, condizione in $+\infty$ (anche il caso con il logaritmo) $1$, intersezione $0{,}5$.

> [!example]- Soluzione (b), 2 punti
> Si scompone in fratti semplici: $\frac{x + 2}{(x + 1)(x^2 + 1)} = \frac{A}{x + 1} + \frac{Bx + C}{x^2 + 1}$. Moltiplicando, $x + 2 = A(x^2 + 1) + (Bx + C)(x + 1)$. Con $x = -1$ si ha $1 = 2A$, quindi $A = \frac12$; il confronto dei coefficienti di $x^2$ dà $0 = A + B$, quindi $B = -\frac12$, e quello dei termini noti dà $2 = A + C$, quindi $C = \frac32$ (il coefficiente di $x$ torna: $1 = B + C$).
> $$
> \int_0^1\left[\frac{1}{2(x + 1)} - \frac{x}{2(x^2 + 1)} + \frac{3}{2(x^2 + 1)}\right]dx = \left[\frac12\ln(x + 1) - \frac14\ln(x^2 + 1) + \frac32\arctan x\right]_0^1 = \frac12\ln2 - \frac14\ln2 + \frac{3\pi}8.
> $$
> Il valore è $\frac14\ln2 + \frac{3\pi}8 \approx 1{,}352$.
> *Punteggio suggerito*: fratti semplici $1$, primitive $0{,}5$, valore $0{,}5$.

### Esercizio 4

> [!example]- Soluzione
> **Punti fissi e forma chiusa.** Un punto fisso $L$ soddisfa $L = L^2 - 2L + 2$, cioè $L^2 - 3L + 2 = 0$, quindi $L = 1$ oppure $L = 2$. Si riscrive la ricorrenza come $a_{n+1} - 1 = (a_n - 1)^2$. Posto $b_n = a_n - 1$, si ha $b_{n+1} = b_n^2$, quindi per induzione $b_n = b_0^{2^n}$ e $a_n = 1 + (a - 1)^{2^n}$.
>
> **Caso $a = \frac32$.** Allora $a_n = 1 + \left(\frac12\right)^{2^n}$: i primi termini sono $\frac32, \frac54, \frac{17}{16}, \frac{257}{256}$. La successione è decrescente: $a_{n+1} - a_n = (a_n - 1)(a_n - 2)$, e per $a_n \in (1, 2)$ il primo fattore è positivo e il secondo negativo. È limitata: $1 < a_n \leq \frac32$. Una successione monotona e limitata ha limite, e il limite è un punto fisso nell'intervallo $\left[1, \frac32\right]$: $\lim a_n = 1$. Si vede anche dalla forma chiusa, perché $\left(\frac12\right)^{2^n} \to 0$.
>
> **Caso $a = 3$.** Si ha $a_1 = 5$, $a_2 = 17$; $a_n > 2$ implica $a_{n+1} - a_n = (a_n - 1)(a_n - 2) > 0$, quindi la successione è crescente. Se avesse limite finito $L$ sarebbe un punto fisso $\geq 3$, ma i punti fissi sono $1$ e $2$: non è limitata, e $a_n \to +\infty$. Dalla forma chiusa, $a_n = 1 + 2^{2^n} \to +\infty$.
>
> **Caso generale.** Dalla forma chiusa $a_n = 1 + b^{2^n}$ con $b = a - 1$:
> - $\vert b\vert < 1$, cioè $0 < a < 2$: $b^{2^n} \to 0$ e $a_n \to 1$;
> - $b = 1$, cioè $a = 2$: $a_n = 2$ per ogni $n$, limite $2$;
> - $b = -1$, cioè $a = 0$: $a_0 = 0$ e $2^n$ è pari per $n \geq 1$, quindi $b^{2^n} = 1$ e $a_n = 2$ per $n \geq 1$, limite $2$;
> - $\vert b\vert > 1$, cioè $a < 0$ o $a > 2$: $b^{2^n} \to +\infty$ (esponente pari), quindi $a_n \to +\infty$.
>
> **La successione converge se e solo se $a \in [0, 2]$**, con limite $1$ per $a \in (0, 2)$ e limite $2$ per $a \in \{0, 2\}$.
>
> *Punteggio suggerito*: punti fissi e forma chiusa $1{,}5$; caso $\frac32$ (monotonia, limitatezza, limite) $1{,}5$; caso $3$ $0{,}5$; caso generale $1{,}5$.

### Griglia dei punti

**Parte 1.** Ogni domanda: $+1{,}5$ giusta, $-0{,}5$ sbagliata, $0$ non data. Risposte: 1 d, 2 a, 3 c, 4 b, 5 d, 6 c, 7 a, 8 b. Soglia: $5$ su $12$.

**Parte 2.** La griglia è una stima fatta per questa simulazione, non quella del prof. Ogni esercizio vale $5$ punti.

| Esercizio | Punto | Cosa si guarda | Punti |
| --- | --- | --- | --- |
| 1 | a | equivalenza asintotica $1 - \cos\frac1n \sim \frac{1}{2n^2}$ | 1 |
| 1 | a | confronto e condizione $\alpha < 1$ | 1 |
| 1 | b | radice e limite $\frac{\vert x\vert}{e^2}$ | 1 |
| 1 | b | caso $\vert x\vert > e^2$ | 0,5 |
| 1 | b | caso $\vert x\vert = e^2$ | 0,5 |
| 1 | c | Leibniz con le tre ipotesi | 0,5 |
| 1 | c | mancata convergenza assoluta | 0,5 |
| 2 | | dominio, parità, limiti, asintoto obliquo | 1,5 |
| 2 | | derivata, monotonia, estremi | 2 |
| 2 | | convessità | 0,5 |
| 2 | | immagine e grafico | 1 |
| 3 | a | spezzare, condizione in $0$ | 1,5 |
| 3 | a | condizione in $+\infty$ e intersezione | 1,5 |
| 3 | b | fratti semplici | 1 |
| 3 | b | primitive e valore | 1 |
| 4 | | punti fissi e forma chiusa | 1,5 |
| 4 | | caso $a = \frac32$ | 1,5 |
| 4 | | caso $a = 3$ | 0,5 |
| 4 | | caso generale | 1,5 |
