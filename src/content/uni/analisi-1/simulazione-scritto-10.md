---
title: Simulazione scritto 10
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

Decima simulazione dello scritto integrale di [Analisi Matematica 1](/uni/analisi-1/), nella forma della prova vera: 8 crocette e 4 esercizi da 5 punti, totale 32. Copre tutto il programma. Le crocette sono quasi tutte a enunciato: si sceglie l'affermazione vera fra ipotesi incomplete e controesempi. Gli esercizi cadono su serie, studio di una funzione con radice cubica e punti a tangente verticale, integrali generalizzati e, in chiusura, integrale definito, area e volume di rotazione.

> [!info] Regole
> - **150 minuti**, niente calcolatrice, formulario A4 ammesso. Fai partire il cronometro e non guardare la correzione prima della fine.
> - **Test**: ogni risposta corretta vale $1{,}5$ punti, ogni risposta non data vale $0$ punti, ogni risposta sbagliata vale $-0{,}5$ punti. Il test è superato con almeno $5$ punti su $12$.
> - **Esercizi con svolgimento**: $4$ esercizi da $5$ punti, massimo $20$ punti. Scrivere in modo sintetico lo svolgimento.

## Testo

### Parte 1 · crocette

### Domanda 1

Sia $(a_n)_{n \geq 1}$ una successione decrescente di termini $a_n \geq 0$. Quale delle seguenti affermazioni è vera?

- a) la serie $\sum (-1)^n a_n$ converge
- b) se $a_n \to 0$ allora la serie $\sum (-1)^n a_n$ converge
- c) se $\sum (-1)^n a_n$ converge allora $\sum a_n$ converge
- d) se $a_n \to 0$ allora la serie $\sum a_n$ converge

### Domanda 2

Quante sono le soluzioni complesse dell'equazione $\bar z^{\,2} = 4z$?

- a) $3$
- b) $5$
- c) $4$
- d) $6$

### Domanda 3

Sia $f : [0, 1] \to \mathbb{R}$ continua con $f(x) > 0$ per ogni $x \in [0, 1]$. Quale delle seguenti affermazioni è vera?

- a) esiste $m > 0$ tale che $f(x) \geq m$ per ogni $x \in [0, 1]$
- b) $\inf_{[0,1]} f = 0$
- c) la funzione $\frac{1}{f}$ è illimitata
- d) $f$ è strettamente monotona

### Domanda 4

Siano $f, g : \mathbb{R} \to \mathbb{R}$ derivabili con $g'(x) \neq 0$ per ogni $x \neq 0$ e $\lim_{x \to 0}\frac{f'(x)}{g'(x)} = 2$. Quale delle seguenti affermazioni è vera?

- a) $\lim_{x \to 0}\frac{f(x)}{g(x)} = 2$
- b) se $\lim_{x \to 0}\frac{f(x)}{g(x)}$ esiste, allora vale $2$
- c) se $\lim_{x \to 0}\frac{f(x)}{g(x)} = 2$, allora $\lim_{x \to 0}\frac{f'(x)}{g'(x)} = 2$
- d) se inoltre $f(0) = g(0) = 0$, allora $\lim_{x \to 0}\frac{f(x)}{g(x)} = 2$

### Domanda 5

Per $x \to 0$, quale delle seguenti relazioni asintotiche è vera?

- a) $\sin x - x \sim \frac{x^3}{6}$
- b) $\cos x - 1 \sim \frac{x^2}{2}$
- c) $e^x - 1 - x \sim \frac{x^2}{2}$
- d) $\tan x - x \sim \frac{x^3}{6}$

### Domanda 6

Quale delle seguenti è la soluzione generale dell'equazione $y'' + 2y' + 5y = 0$, con $c_1, c_2 \in \mathbb{R}$?

- a) $y(t) = e^{-t}\left(c_1\cos 2t + c_2\sin 2t\right)$
- b) $y(t) = e^{-t}\left(c_1\cos t + c_2\sin t\right)$
- c) $y(t) = e^{-2t}\left(c_1\cos t + c_2\sin t\right)$
- d) $y(t) = c_1 e^{-t} + c_2 e^{-5t}$

### Domanda 7

Sia $F(x) = \displaystyle\int_0^{x^2} e^{-t^2}\,dt$. Allora $F'(x)$ vale:

- a) $e^{-x^4}$
- b) $2x\,e^{-x^2}$
- c) $x^2 e^{-x^4}$
- d) $2x\,e^{-x^4}$

### Domanda 8

Sia $A \subseteq \mathbb{R}$. Quale delle seguenti proposizioni equivale alla negazione di “$\forall x \in A\ \exists y \in A : y > x$"?

- a) $A$ è limitato superiormente
- b) $A$ ha massimo
- c) $A$ è illimitato superiormente
- d) $A$ è vuoto

### Parte 2 · esercizi

### Esercizio 1 · 5 punti

Si studi il carattere delle seguenti serie.

**(a)** (2 punti) $\displaystyle\sum_{n=1}^{\infty}\sqrt n\left(1 - \cos\frac{1}{n^{\alpha}}\right)$, al variare di $\alpha > 0$.

**(b)** (1,5 punti) $\displaystyle\sum_{n=1}^{\infty}\frac{(3n)!}{(n!)^3\,30^n}$.

**(c)** (1,5 punti) $\displaystyle\sum_{n=1}^{\infty}\frac{(-1)^n n + \cos n}{n^2}$. Dire se converge semplicemente e se converge assolutamente.

### Esercizio 2 · 5 punti

Si consideri la funzione
$$
f(x) = \sqrt[3]{x^3 - 3x^2}
$$
**(a)** Determinare il dominio, i limiti agli estremi e gli eventuali asintoti, anche obliqui.

**(b)** Calcolare $f'$, dire dove $f$ è derivabile e studiare la monotonia. Determinare estremi relativi e assoluti e classificare i punti a tangente verticale.

**(c)** Determinare l'immagine di $f$.

**(d)** Studiare la convessità e determinare gli eventuali flessi.

### Esercizio 3 · 5 punti

**(a)** (3 punti) Determinare per quali $\alpha \in \mathbb{R}$ converge
$$
\int_0^{+\infty}\frac{x^{\alpha}}{\sqrt{x^3 + x}}\,dx
$$

**(b)** (2 punti) Calcolare
$$
\int_1^4\frac{dx}{x + \sqrt x}
$$

### Esercizio 4 · 5 punti

**(a)** (1,5 punti) Calcolare
$$
\int_0^1 x\,e^{2x}\,dx
$$

**(b)** (1,5 punti) Sia $D$ la regione limitata del piano compresa fra i grafici di $y = x^2$ e $y = 2 - x^2$. Determinare le intersezioni dei due grafici e calcolare l'area di $D$.

**(c)** (2 punti) Calcolare il volume del solido ottenuto ruotando $D$ di un giro completo attorno all'asse $x$.

## Correzione

### Parte 1

### Domanda 1

Sia $(a_n)_{n \geq 1}$ una successione decrescente di termini $a_n \geq 0$. Quale delle seguenti affermazioni è vera?

- a) la serie $\sum (-1)^n a_n$ converge
- b) se $a_n \to 0$ allora la serie $\sum (-1)^n a_n$ converge
- c) se $\sum (-1)^n a_n$ converge allora $\sum a_n$ converge
- d) se $a_n \to 0$ allora la serie $\sum a_n$ converge

> [!example]- Soluzione
> **b**. È il **criterio di Leibniz**: se $a_n \geq 0$, $a_n$ è decrescente e $a_n \to 0$, la serie a segni alterni $\sum (-1)^n a_n$ converge. Le prime due ipotesi sono date, la terza è quella dell'enunciato.
> - a) manca l'ipotesi $a_n \to 0$: per $a_n = 1$ costante (decrescente, non negativa) i termini $(-1)^n$ non tendono a $0$ e la serie non converge.
> - c) scambia la convergenza semplice con quella assoluta: per $a_n = \frac1n$ la serie $\sum \frac{(-1)^n}{n}$ converge e $\sum \frac1n$ diverge.
> - d) è lo stesso errore di $a_n \to 0 \Rightarrow \sum a_n$ converge: la serie armonica $a_n = \frac1n$ lo smentisce.

### Domanda 2

Quante sono le soluzioni complesse dell'equazione $\bar z^{\,2} = 4z$?

- a) $3$
- b) $5$
- c) $4$
- d) $6$

> [!example]- Soluzione
> **c**. $z = 0$ è soluzione. Per $z = \rho e^{i\theta} \neq 0$, $\bar z^{\,2} = \rho^2 e^{-2i\theta}$ e l'equazione diventa $\rho^2 e^{-2i\theta} = 4\rho e^{i\theta}$. Moduli: $\rho = 4$. Argomenti: $-2\theta = \theta + 2k\pi$, cioè $\theta = -\frac{2k\pi}{3}$, con tre valori distinti $k = 0, 1, 2$. Le soluzioni sono $0$, $4$, $4e^{\pm 2\pi i/3} = -2 \pm 2\sqrt3\,i$: quattro.
> - a) dimentica $z = 0$.
> - b) è il numero di soluzioni di $z^3 = \bar z$, un'altra equazione: qui gli argomenti distinti sono tre, non quattro.
> - d) non corrisponde a nessun conteggio corretto: il modulo è unico e gli argomenti distinti sono tre.

### Domanda 3

Sia $f : [0, 1] \to \mathbb{R}$ continua con $f(x) > 0$ per ogni $x \in [0, 1]$. Quale delle seguenti affermazioni è vera?

- a) esiste $m > 0$ tale che $f(x) \geq m$ per ogni $x \in [0, 1]$
- b) $\inf_{[0,1]} f = 0$
- c) la funzione $\frac{1}{f}$ è illimitata
- d) $f$ è strettamente monotona

> [!example]- Soluzione
> **a**. Per il **teorema di Weierstrass**, $f$ continua sull'intervallo chiuso e limitato $[0, 1]$ ha un minimo $m = f(x_0)$ in qualche $x_0 \in [0, 1]$. Poiché $f > 0$ ovunque, $m = f(x_0) > 0$ e $f(x) \geq m$ per ogni $x$.
> - b) cade con $f \equiv 1$.
> - c) è la negazione di a): da $f \geq m > 0$ segue $0 < \frac1f \leq \frac1m$, quindi $\frac1f$ è limitata.
> - d) cade con $f \equiv 1$, che è continua e positiva e non è strettamente monotona.
>
> L'ipotesi dell'intervallo **chiuso** serve: su $(0, 1]$ la funzione $f(x) = x$ è continua e positiva ma $\inf f = 0$ e non esiste $m > 0$.

### Domanda 4

Siano $f, g : \mathbb{R} \to \mathbb{R}$ derivabili con $g'(x) \neq 0$ per ogni $x \neq 0$ e $\lim_{x \to 0}\frac{f'(x)}{g'(x)} = 2$. Quale delle seguenti affermazioni è vera?

- a) $\lim_{x \to 0}\frac{f(x)}{g(x)} = 2$
- b) se $\lim_{x \to 0}\frac{f(x)}{g(x)}$ esiste, allora vale $2$
- c) se $\lim_{x \to 0}\frac{f(x)}{g(x)} = 2$, allora $\lim_{x \to 0}\frac{f'(x)}{g'(x)} = 2$
- d) se inoltre $f(0) = g(0) = 0$, allora $\lim_{x \to 0}\frac{f(x)}{g(x)} = 2$

> [!example]- Soluzione
> **d**. È il **teorema di De L'Hospital** nella forma $\frac00$: $f$ e $g$ derivabili vicino a $0$ con $f(0) = g(0) = 0$, $g' \neq 0$ in un intorno bucato di $0$, e $\lim \frac{f'}{g'}$ esistente. Allora $\lim \frac fg$ esiste ed è uguale a $\lim\frac{f'}{g'}$.
> - a) manca l'ipotesi $f(0) = g(0) = 0$ (la forma indeterminata): per $f(x) = 2x + 1$ e $g(x) = x$ si ha $\frac{f'}{g'} = 2$ e $\frac fg = \frac{2x + 1}{x} \to \infty$ in $0$.
> - b) cade con $f(x) = 2x + 1$ e $g(x) = x + 1$: $\frac{f'}{g'} = 2$, ma $\frac{f}{g} \to 1$.
> - c) è l'inverso di De L'Hospital, che non vale. Per $f(x) = 2x^2 + x^3\sin\frac1x$ (con $f(0) = 0$) e $g(x) = x^2$ si ha $\frac fg = 2 + x\sin\frac1x \to 2$, ma $\frac{f'}{g'} = 2 + \frac32 x\sin\frac1x - \frac12\cos\frac1x$ non ha limite.

### Domanda 5

Per $x \to 0$, quale delle seguenti relazioni asintotiche è vera?

- a) $\sin x - x \sim \frac{x^3}{6}$
- b) $\cos x - 1 \sim \frac{x^2}{2}$
- c) $e^x - 1 - x \sim \frac{x^2}{2}$
- d) $\tan x - x \sim \frac{x^3}{6}$

> [!example]- Soluzione
> **c**. Dallo sviluppo di Taylor $e^x = 1 + x + \frac{x^2}{2} + o(x^2)$ si ha $e^x - 1 - x = \frac{x^2}{2} + o(x^2) \sim \frac{x^2}{2}$.
> - a) $\sin x = x - \frac{x^3}{6} + o(x^3)$, quindi $\sin x - x \sim -\frac{x^3}{6}$: il segno è sbagliato.
> - b) $\cos x = 1 - \frac{x^2}{2} + o(x^2)$, quindi $\cos x - 1 \sim -\frac{x^2}{2}$: di nuovo il segno.
> - d) $\tan x = x + \frac{x^3}{3} + o(x^3)$, quindi $\tan x - x \sim \frac{x^3}{3}$, e non $\frac{x^3}{6}$.

### Domanda 6

Quale delle seguenti è la soluzione generale dell'equazione $y'' + 2y' + 5y = 0$, con $c_1, c_2 \in \mathbb{R}$?

- a) $y(t) = e^{-t}\left(c_1\cos 2t + c_2\sin 2t\right)$
- b) $y(t) = e^{-t}\left(c_1\cos t + c_2\sin t\right)$
- c) $y(t) = e^{-2t}\left(c_1\cos t + c_2\sin t\right)$
- d) $y(t) = c_1 e^{-t} + c_2 e^{-5t}$

> [!example]- Soluzione
> **a**. L'equazione caratteristica $\lambda^2 + 2\lambda + 5 = 0$ ha discriminante $4 - 20 = -16 < 0$ e radici complesse coniugate $\lambda = -1 \pm 2i$. Con $\lambda = \alpha \pm i\beta$ la soluzione generale è $e^{\alpha t}(c_1\cos\beta t + c_2\sin\beta t)$, qui $\alpha = -1$ e $\beta = 2$.
> - b) sbaglia la parte immaginaria: usa $\beta = 1$ invece di $2$.
> - c) sbaglia la parte reale (usa $-2$ invece di $-\frac{b}{2} = -1$) e la parte immaginaria.
> - d) tratta l'equazione come se avesse radici reali $-1$ e $-5$, che sono le radici di $\lambda^2 + 6\lambda + 5$.

### Domanda 7

Sia $F(x) = \displaystyle\int_0^{x^2} e^{-t^2}\,dt$. Allora $F'(x)$ vale:

- a) $e^{-x^4}$
- b) $2x\,e^{-x^2}$
- c) $x^2 e^{-x^4}$
- d) $2x\,e^{-x^4}$

> [!example]- Soluzione
> **d**. $F(x) = G(x^2)$ con $G(u) = \int_0^u e^{-t^2}\,dt$. Per il **teorema fondamentale del calcolo integrale**, $G'(u) = e^{-u^2}$, perché l'integranda è continua. Per la derivata della composta, $F'(x) = G'(x^2)\cdot 2x = e^{-(x^2)^2}\cdot 2x = 2x\,e^{-x^4}$.
> - a) dimentica il fattore $2x$, derivata dell'estremo superiore.
> - b) non sostituisce $t = x^2$ nell'integranda: $e^{-x^2}$ invece di $e^{-x^4}$.
> - c) usa $x^2$ al posto di $2x$.

### Domanda 8

Sia $A \subseteq \mathbb{R}$. Quale delle seguenti proposizioni equivale alla negazione di “$\forall x \in A\ \exists y \in A : y > x$"?

- a) $A$ è limitato superiormente
- b) $A$ ha massimo
- c) $A$ è illimitato superiormente
- d) $A$ è vuoto

> [!example]- Soluzione
> **b**. Si scambiano i quantificatori e si nega la proprietà finale: $\exists x \in A\ \forall y \in A : y \leq x$. Un $x \in A$ che è maggiore o uguale di ogni elemento di $A$ è per definizione il massimo.
> - a) con $A = (0, 1)$ è limitato superiormente, ma la proposizione originale è vera (dato $x$ si trova $y \in A$ più grande) e la sua negazione è falsa.
> - c) con $A = \mathbb{N}$ è vero che $A$ è illimitato superiormente, ma $\mathbb{N}$ non ha massimo.
> - d) per $A = \emptyset$ la proposizione originale è vacuamente vera, quindi la negazione è falsa, mentre “$A$ è vuoto" è vera.

### Esercizio 1

> [!example]- Soluzione (a), 2 punti
> I termini sono positivi (per $\alpha > 0$, $\frac{1}{n^\alpha} \to 0$ e $1 - \cos$ è positivo). Con $1 - \cos t \sim \frac{t^2}{2}$ per $t \to 0$ e $t = n^{-\alpha}$:
> $$
> \sqrt n\left(1 - \cos\frac{1}{n^{\alpha}}\right) \sim \frac{\sqrt n}{2\,n^{2\alpha}} = \frac12\cdot\frac{1}{n^{2\alpha - \frac12}}
> $$
> Per il **confronto asintotico** con la serie armonica generalizzata $\sum \frac{1}{n^{s}}$, $s = 2\alpha - \frac12$, la serie converge se e solo se $2\alpha - \frac12 > 1$, cioè $\alpha > \frac34$.
>
> *Punteggio*: stima asintotica (1), serie armonica generalizzata (0,5), conclusione $\alpha > \frac34$ (0,5).

> [!example]- Soluzione (b), 1,5 punti
> Con $a_n = \frac{(3n)!}{(n!)^3\,30^n} > 0$ si usa il **criterio del rapporto**:
> $$
> \frac{a_{n+1}}{a_n} = \frac{(3n+3)!}{((n+1)!)^3\,30^{n+1}}\cdot\frac{(n!)^3\,30^n}{(3n)!} = \frac{(3n+3)(3n+2)(3n+1)}{30\,(n+1)^3} = \frac{(3n+2)(3n+1)}{10\,(n+1)^2} \to \frac{9}{10} < 1
> $$
> La serie converge.
>
> *Punteggio*: calcolo del rapporto (1), limite e conclusione (0,5).

> [!example]- Soluzione (c), 1,5 punti
> Si spezza il termine: $\frac{(-1)^n n + \cos n}{n^2} = \frac{(-1)^n}{n} + \frac{\cos n}{n^2}$.
> - $\sum \frac{(-1)^n}{n}$ converge per **Leibniz** ($\frac1n$ decrescente a $0$).
> - $\sum \frac{\cos n}{n^2}$ converge assolutamente: $\left\vert\frac{\cos n}{n^2}\right\vert \leq \frac{1}{n^2}$ e si usa il confronto con la serie armonica generalizzata di esponente $2$ e poi il criterio della convergenza assoluta.
>
> La somma di due serie convergenti converge: la serie **converge semplicemente**.
> Non converge assolutamente: per $n \geq 2$ vale $\left\vert\frac{(-1)^n n + \cos n}{n^2}\right\vert \geq \frac{n - 1}{n^2} \geq \frac{1}{2n}$, e $\sum \frac{1}{2n}$ diverge.
>
> *Punteggio*: spezzare e studiare le due serie (1), non assoluta (0,5).

### Esercizio 2

> [!example]- Soluzione
> **(a)** La radice cubica è definita su tutto $\mathbb{R}$, quindi il dominio è $\mathbb{R}$. Per $x \to \pm\infty$, $f(x) = x\left(1 - \frac3x\right)^{1/3}$, quindi $\frac{f(x)}{x} \to 1$ e, con $(1 + t)^{1/3} = 1 + \frac t3 + o(t)$,
> $$
> f(x) - x = x\left[\left(1 - \frac3x\right)^{1/3} - 1\right] = x\left(-\frac1x + o\!\left(\frac1x\right)\right) \to -1
> $$
> Asintoto obliquo $y = x - 1$, sia a $+\infty$ sia a $-\infty$. Non ci sono asintoti verticali né orizzontali.
>
> **(b)** Le potenze frazionarie sono intese con la radice cubica reale. Con $h(x) = x^3 - 3x^2$, $h'(x) = 3x^2 - 6x$ e per $x \neq 0, 3$ (dove $h \neq 0$):
> $$
> f'(x) = \frac{h'(x)}{3\,h(x)^{2/3}} = \frac{x(x - 2)}{x^{4/3}(x - 3)^{2/3}} = \frac{x - 2}{x^{1/3}\,(x - 3)^{2/3}}
> $$
> $f$ è derivabile su $\mathbb{R} \setminus \{0, 3\}$. Segno: $(x - 3)^{2/3} > 0$ sempre, quindi il segno è quello di $\frac{x - 2}{x^{1/3}}$.
> - $x < 0$: numeratore negativo, $x^{1/3}$ negativo, $f' > 0$: $f$ cresce.
> - $0 < x < 2$: numeratore negativo, $x^{1/3}$ positivo, $f' < 0$: $f$ decresce.
> - $x > 2$: $f' > 0$: $f$ cresce.
>
> Estremi: $x = 2$ è un **minimo relativo** con $f(2) = \sqrt[3]{-4} \approx -1{,}59$ (punto con $f'(2) = 0$). $x = 0$ è un **massimo relativo** con $f(0) = 0$, perché $f$ cresce a sinistra e decresce a destra. Non ci sono estremi assoluti, $f$ è illimitata in entrambe le direzioni.
> Punti a tangente verticale: in $x = 0$, $f'(x) \to +\infty$ da sinistra e $f'(x) \to -\infty$ da destra (il fattore $x^{-1/3}$ cambia segno): è un **punto di cuspide** con tangente verticale, e in effetti $f(x) \approx -\sqrt[3]{3}\,x^{2/3}$ vicino a $0$. In $x = 3$, $f(3) = 0$ e $f'(x) \to +\infty$ sia da sinistra sia da destra: la tangente verticale è un **flesso a tangente verticale**, e non è né massimo né minimo (la funzione continua a crescere).
>
> **(c)** $f$ è continua con $f \to -\infty$ in $-\infty$ e $f \to +\infty$ in $+\infty$. Per il teorema dei valori intermedi assume ogni valore: l'immagine è $\mathbb{R}$.
>
> **(d)** Con la formula $f'' = \frac{3hh'' - 2h'^2}{9\,h^{5/3}}$ e $3hh'' - 2h'^2 = -18x^2$ si ottiene
> $$
> f''(x) = -\frac{2}{x^{4/3}\,(x - 3)^{5/3}} \qquad (x \neq 0, 3)
> $$
> Con $x^{4/3} > 0$, il segno di $f''$ è l'opposto di quello di $(x - 3)^{5/3}$, cioè di $x - 3$. Quindi $f'' > 0$ per $x < 3$ e $f'' < 0$ per $x > 3$. $f$ è **convessa** su $(-\infty, 0)$ e su $(0, 3)$, **concava** su $(3, +\infty)$. In $x = 3$ cambia la concavità: **flesso**. In $x = 0$ non c'è flesso: è una cuspide con massimo relativo, e $f$ non è convessa sull'intera semiretta $(-\infty, 3)$ perché $f'$ salta da $+\infty$ a $-\infty$.
> *Controllo*: $f''(1) = -\frac{2}{1\cdot(-2)^{5/3}} > 0$ e $f''(4) = -\frac{2}{4^{4/3}\cdot 1} < 0$.
>
> *Punteggio*: dominio, limiti, asintoto obliquo (1,25), derivata, monotonia, estremi e punti a tangente verticale (1,75), immagine (0,5), convessità e flesso (1,5).

### Esercizio 3

> [!example]- Soluzione (a), 3 punti
> L'integranda è continua e positiva su $(0, +\infty)$. Due punti da studiare.
> - **In $0^+$**: $\sqrt{x^3 + x} = \sqrt x\,\sqrt{x^2 + 1} \sim \sqrt x$, quindi $f(x) \sim \frac{x^{\alpha}}{x^{1/2}} = \frac{1}{x^{\frac12 - \alpha}}$. Converge se e solo se $\frac12 - \alpha < 1$, cioè $\alpha > -\frac12$.
> - **In $+\infty$**: $\sqrt{x^3 + x} \sim x^{3/2}$, quindi $f(x) \sim \frac{1}{x^{\frac32 - \alpha}}$. Converge se e solo se $\frac32 - \alpha > 1$, cioè $\alpha < \frac12$.
> - **Conclusione**: l'integrale converge se e solo se $-\frac12 < \alpha < \frac12$.
>
> *Punteggio*: studio in $0$ (1,25), studio in $+\infty$ (1,25), conclusione (0,5).

> [!example]- Soluzione (b), 2 punti
> Si pone $t = \sqrt x$, cioè $x = t^2$ e $dx = 2t\,dt$. Gli estremi diventano $t = 1$ e $t = 2$:
> $$
> \int_1^4\frac{dx}{x + \sqrt x} = \int_1^2\frac{2t}{t^2 + t}\,dt = \int_1^2\frac{2}{t + 1}\,dt = 2\log(t + 1)\Big\vert_1^2 = 2\log 3 - 2\log 2 = 2\log\frac32
> $$
> *Controllo numerico*: $2\log\frac32 \approx 0{,}811$, e l'integrale $\int_1^4\frac{dx}{x + \sqrt x}$ ha integranda che scende da $\frac12$ a $\frac16$ su un intervallo di lunghezza $3$, compatibile.
>
> *Punteggio*: sostituzione con $dx$ e nuovi estremi (1), primitiva e valore (1).

### Esercizio 4

> [!example]- Soluzione (a), 1,5 punti
> **Per parti** con $f = x$, $g' = e^{2x}$, $f' = 1$, $g = \frac{e^{2x}}{2}$:
> $$
> \int_0^1 x\,e^{2x}\,dx = \left[\frac{x\,e^{2x}}{2}\right]_0^1 - \int_0^1\frac{e^{2x}}{2}\,dx = \frac{e^2}{2} - \left[\frac{e^{2x}}{4}\right]_0^1 = \frac{e^2}{2} - \frac{e^2 - 1}{4} = \frac{e^2 + 1}{4}
> $$
> *Controllo*: la primitiva $\frac{x\,e^{2x}}{2} - \frac{e^{2x}}{4}$ ha derivata $\frac{e^{2x}}{2} + x\,e^{2x} - \frac{e^{2x}}{2} = x\,e^{2x}$.
>
> *Punteggio*: scelta di $f$ e $g'$ (0,5), calcolo (1).

> [!example]- Soluzione (b), 1,5 punti
> **Intersezioni**: $x^2 = 2 - x^2 \iff x^2 = 1 \iff x = \pm 1$, nei punti $(-1, 1)$ e $(1, 1)$. Per $\vert x\vert < 1$ vale $x^2 < 2 - x^2$, quindi la parabola $y = 2 - x^2$ sta sopra. L'area è
> $$
> \int_{-1}^{1}\left[(2 - x^2) - x^2\right]dx = \int_{-1}^{1}(2 - 2x^2)\,dx = 2\left[2x - \frac{2x^3}{3}\right]_0^1 = 2\left(2 - \frac23\right) = \frac83
> $$
>
> *Punteggio*: intersezioni e posizione dei grafici (0,5), integrale e valore (1).

> [!example]- Soluzione (c), 2 punti
> Su $[-1, 1]$ vale $0 \leq x^2 \leq 2 - x^2$, quindi la regione sta sopra l'asse $x$ e la rotazione genera una corona circolare di raggio esterno $R(x) = 2 - x^2$ e raggio interno $r(x) = x^2$. Con il **metodo dei dischi** (sezioni perpendicolari all'asse di rotazione):
> $$
> V = \pi\int_{-1}^{1}\left[(2 - x^2)^2 - x^4\right]dx = \pi\int_{-1}^{1}(4 - 4x^2)\,dx = 2\pi\left[4x - \frac{4x^3}{3}\right]_0^1 = 2\pi\cdot\frac83 = \frac{16\pi}{3}
> $$
> Il termine $x^4$ si semplifica: $(2 - x^2)^2 - x^4 = 4 - 4x^2 + x^4 - x^4$.
>
> *Punteggio*: formula con raggio esterno e interno (1), calcolo (1).

### Griglia dei punti

**Parte 1.** Ogni domanda: $+1{,}5$ giusta, $-0{,}5$ sbagliata, $0$ non data. Risposte: 1 b, 2 c, 3 a, 4 d, 5 c, 6 a, 7 d, 8 b. Soglia: $5$ su $12$.

**Parte 2.** Ogni esercizio vale $5$ punti. La griglia è una stima fatta per questa simulazione, non quella del prof.

| Esercizio | Punto | Cosa si guarda | Punti |
| --- | --- | --- | --- |
| 1 | a | stima asintotica di $1 - \cos$ | 1 |
| 1 | a | serie armonica generalizzata e $\alpha > \frac34$ | 1 |
| 1 | b | rapporto $\frac{a_{n+1}}{a_n}$ | 1 |
| 1 | b | limite $\frac{9}{10}$ e conclusione | 0,5 |
| 1 | c | spezzare e studiare le due serie | 1 |
| 1 | c | non converge assolutamente | 0,5 |
| 2 | a | dominio, limiti, asintoto $y = x - 1$ | 1,25 |
| 2 | b | derivata e segno | 1 |
| 2 | b | minimo in $2$, massimo in $0$, cuspide e flesso verticale | 0,75 |
| 2 | c | immagine $\mathbb{R}$ | 0,5 |
| 2 | d | $f''$ e segno | 1 |
| 2 | d | convessità e flesso in $3$ | 0,5 |
| 3 | a | studio in $0$ | 1,25 |
| 3 | a | studio in $+\infty$ | 1,25 |
| 3 | a | conclusione $-\frac12 < \alpha < \frac12$ | 0,5 |
| 3 | b | sostituzione con $dx$ ed estremi | 1 |
| 3 | b | primitiva e valore | 1 |
| 4 | a | per parti | 1,5 |
| 4 | b | intersezioni e posizione dei grafici | 0,5 |
| 4 | b | area $\frac83$ | 1 |
| 4 | c | raggio esterno e interno | 1 |
| 4 | c | volume $\frac{16\pi}{3}$ | 1 |
