---
title: Formula di Taylor (esercizi)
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

Teoria in [Formula di Taylor](/uni/analisi-1/formula-di-taylor/). Prima le crocette, poi quattro esercizi da 7 punti, poi i limiti lasciati per casa dal prof.

## Crocette

**1.** Il valore di $\displaystyle\lim_{x \to 0}\frac{\tan x - x}{x^3}$ è:

- a) $0$
- b) $\frac13$
- c) $1$
- d) $-\frac13$

> [!example]- Soluzione
> **b)**. $\tan x = x + \frac{x^3}3 + o(x^3)$, quindi $\tan x - x = \frac{x^3}3 + o(x^3)$ e il rapporto tende a $\frac13$. La d) nasce dal segno sbagliato di $T_3$ di $\tan x$ scritto a lezione.

**2.** Per $x \to 0$ quale affermazione è vera?

- a) $x = o(x^2)$
- b) $x^3 = o(x^2)$
- c) $o(x) + o(x^2) = o(x^2)$
- d) $\frac1x = o(1)$

> [!example]- Soluzione
> **b)**. $\frac{x^3}{x^2} = x \to 0$. La a) è falsa perché $\frac{x}{x^2} = \frac1x$ non tende a $0$. La c) è falsa: in una somma si tiene la potenza più bassa, quindi $o(x) + o(x^2) = o(x)$. La d) è falsa perché $\frac1x$ non è infinitesima.

**3.** Sia $f$ derivabile due volte in $0$ con $f(x) = 2x + 5x^2 + o(x^2)$ per $x \to 0$. Allora $f''(0)$ vale:

- a) $5$
- b) $10$
- c) $2$
- d) non si può dire

> [!example]- Soluzione
> **b)**. Lo sviluppo con resto di Peano di ordine $2$ ha coefficiente $\frac{f''(0)}{2!}$ davanti a $x^2$, e il polinomio di Taylor è l'unico che soddisfa quella formula: $\frac{f''(0)}2 = 5$, quindi $f''(0) = 10$. Qui l'ipotesi di derivabilità due volte in $0$ è data: senza di essa la risposta sarebbe d).

## Esercizi

### Esercizio 1 (7 punti)

Calcolare
$$
\lim_{x \to 0}\frac{e^{x^2} - \cos x - \frac32x^2}{x^4}.
$$

> [!example]- Soluzione
> Il denominatore è di ordine $4$: si sviluppa il numeratore fino a $o(x^4)$.
> - $e^{x^2} = 1 + x^2 + \frac12x^4 + o(x^4)$, con la sostituzione $y = x^2$ (lecita, $y = 0$ per $x = 0$).
> - $\cos x = 1 - \frac{x^2}2 + \frac{x^4}{24} + o(x^4)$.
> - Numeratore: $1 + x^2 + \frac12x^4 - 1 + \frac{x^2}2 - \frac{x^4}{24} - \frac32x^2 + o(x^4) = \left(\frac12 - \frac1{24}\right)x^4 + o(x^4) = \frac{11}{24}x^4 + o(x^4)$.
> - Il limite è $\frac{11}{24}$.

### Esercizio 2 (7 punti)

Per $x \to 0$ determinare l'ordine di infinitesimo e la parte principale di
$$
f(x) = \log(1 + \sin x) - x + \frac{x^2}2.
$$

> [!example]- Soluzione
> Si usa lo sviluppo di $\log(1+y)$ con $y = \sin x = x - \frac{x^3}6 + o(x^3)$.
> - $y^2 = x^2 + o(x^3)$ e $y^3 = x^3 + o(x^3)$.
> - $\log(1 + \sin x) = x - \frac{x^3}6 - \frac12x^2 + \frac13x^3 + o(x^3) = x - \frac12x^2 + \frac16x^3 + o(x^3)$.
> - $f(x) = \frac16x^3 + o(x^3)$.
> - Quindi $\lim_{x \to 0}\frac{f(x)}{x^3} = \frac16 \neq 0$: $f$ è un infinitesimo di ordine $3$ rispetto a $x$, con parte principale $\frac{x^3}6$ (definizione della slide 8: stessa velocità, limite finito non nullo).

### Esercizio 3 (7 punti)

Calcolare il polinomio di Taylor di ordine $3$ di $f(x) = \sqrt x$ di centro $x_0 = 4$.

> [!example]- Soluzione
> - $f(4) = 2$.
> - $f'(x) = \frac1{2\sqrt x}$, $f'(4) = \frac14$.
> - $f''(x) = -\frac1{4x^{3/2}}$, $f''(4) = -\frac1{32}$.
> - $f'''(x) = \frac3{8x^{5/2}}$, $f'''(4) = \frac3{256}$.
> - Coefficienti $\frac{f^{(k)}(4)}{k!}$: $2,\ \frac14,\ -\frac1{64},\ \frac{3}{256\cdot6} = \frac1{512}$.
> - $T_3(x) = 2 + \frac14(x-4) - \frac1{64}(x-4)^2 + \frac1{512}(x-4)^3$.

### Esercizio 4 (7 punti)

Calcolare
$$
\lim_{x \to +\infty}x^3\left(\arctan\frac1x - \sin\frac1x\right).
$$

> [!example]- Soluzione
> Si pone $y = \frac1x$, con $y \to 0^+$: il limite diventa $\lim_{y \to 0^+}\frac{\arctan y - \sin y}{y^3}$.
> - $\arctan y = y - \frac{y^3}3 + o(y^3)$.
> - $\sin y = y - \frac{y^3}6 + o(y^3)$.
> - $\arctan y - \sin y = \left(-\frac13 + \frac16\right)y^3 + o(y^3) = -\frac16y^3 + o(y^3)$.
> - Il limite è $-\frac16$.

## Lasciati per casa dal prof

### Limite (1) della slide 40

Calcolare $\displaystyle\lim_{x \to 0}\frac{\sin x - xe^x + x^2\cos x}{x^3}$.

> [!example]- Soluzione
> - $\sin x = x - \frac{x^3}6 + o(x^3)$.
> - $xe^x = x + x^2 + \frac{x^3}2 + o(x^3)$.
> - $x^2\cos x = x^2 + o(x^3)$.
> - Numeratore: $x - \frac{x^3}6 - x - x^2 - \frac{x^3}2 + x^2 + o(x^3) = -\frac23x^3 + o(x^3)$.
> - Il limite è $-\frac23$.

### Limite (6) della slide 40

Calcolare $\displaystyle\lim_{n \to +\infty}\left[n^6\log\left(\frac{3n^2 + n^5}{n^5}\right) - 3n^3\right]$.

> [!example]- Soluzione
> - $\frac{3n^2 + n^5}{n^5} = 1 + \frac3{n^3}$; con $y = \frac1{n^3} \to 0$: $\log(1 + 3y) = 3y - \frac92y^2 + o(y^2)$.
> - $n^6\log\left(1 + \frac3{n^3}\right) = n^6\left(\frac3{n^3} - \frac92\cdot\frac1{n^6} + o\left(\frac1{n^6}\right)\right) = 3n^3 - \frac92 + o(1)$.
> - Sottraendo $3n^3$ resta $-\frac92 + o(1)$: il limite è $-\frac92$.

### Polinomio di Taylor di 1/(1+e^x) (slide 23)

Calcolare il polinomio di MacLaurin di ordine $3$ di $f(x) = \frac1{1+e^x}$.

> [!example]- Soluzione
> - $e^x = 1 + x + \frac{x^2}2 + \frac{x^3}6 + o(x^3)$, quindi $1 + e^x = 2\left(1 + \frac x2 + \frac{x^2}4 + \frac{x^3}{12} + o(x^3)\right)$.
> - Con $t = \frac x2 + \frac{x^2}4 + \frac{x^3}{12}$: $\frac1{1+t} = 1 - t + t^2 - t^3 + o(x^3)$.
> - $t^2 = \frac{x^2}4 + \frac{x^3}4 + o(x^3)$ e $t^3 = \frac{x^3}8 + o(x^3)$.
> - $\frac1{1+t} = 1 - \frac x2 - \frac{x^2}4 - \frac{x^3}{12} + \frac{x^2}4 + \frac{x^3}4 - \frac{x^3}8 + o(x^3) = 1 - \frac x2 + 0\cdot x^2 + \frac1{24}x^3 + o(x^3)$.
> - Dividendo per $2$: $T_3(x) = \frac12 - \frac x4 + \frac1{48}x^3$.

## Dal libro

Esercizi di fine capitolo 4 (Bramanti, Pagani, Salsa). I numeri sono quelli stampati nel libro; sul raster i bollini sono sfocati e li ho letti dall'ordine in pagina.

### Linearizzare e confrontare (libro, es. 97, p. 225)

La velocità di un corpo di massa $m$ che cade nell'aria è $v(t) = \frac{mg}h\left(1 - e^{-\frac hm t}\right)$, con $g$ accelerazione di gravità e $h > 0$ coefficiente di attrito. Approssimare $v(t)$ per $t \to 0$ al primo ordine e al secondo ordine, e dire se l'approssimazione lineare è per eccesso o per difetto.

> [!tip]- Indizio
> Sviluppa $e^{-\frac hm t}$ con $u = -\frac hm t$ fino a $u^2$ e moltiplica per $\frac{mg}h$.

> [!example]- Soluzione
> - $e^u = 1 + u + \frac{u^2}2 + o(u^2)$ con $u = -\frac hmt$, quindi $1 - e^u = \frac hmt - \frac{h^2}{2m^2}t^2 + o(t^2)$.
> - Moltiplicando per $\frac{mg}h$: $v(t) = gt - \frac{gh}{2m}t^2 + o(t^2)$.
> - Primo ordine: $v(t) \approx gt$, cioè all'inizio il corpo cade con accelerazione $g$, come senza aria.
> - Secondo ordine: il termine aggiuntivo $-\frac{gh}{2m}t^2$ è negativo per ogni $t \neq 0$, quindi $v(t) < gt$ vicino a $0$: l'approssimazione lineare è per eccesso (l'attrito frena).
> - Controllato con sympy.

### Attrito quadratico (libro, es. 98, p. 225)

Con la forza di attrito proporzionale al quadrato della velocità, $v(t) = \sqrt{\frac{mg}h}\cdot\frac{e^{2\sqrt{gh/m}\,t} - 1}{e^{2\sqrt{gh/m}\,t} + 1}$. Linearizzare per $t \to 0$.

> [!tip]- Indizio
> Il rapporto è $\tanh\left(\sqrt{\frac{gh}m}\,t\right)$: usa $\tanh u = u - \frac{u^3}3 + o(u^3)$.

> [!example]- Soluzione
> - Con $u = \sqrt{\frac{gh}m}\,t$ si ha $\frac{e^{2u} - 1}{e^{2u} + 1} = \tanh u$ (dividi numeratore e denominatore per $e^u$).
> - $\tanh u = u + o(u)$, quindi $v(t) = \sqrt{\frac{mg}h}\sqrt{\frac{gh}m}\,t + o(t) = gt + o(t)$.
> - Stessa linearizzazione dell'esercizio 97: per $t$ piccolo l'attrito non si sente, qualunque sia la sua legge.
> - Al terzo ordine (sympy): $v(t) = gt - \frac{g^2h}{3m}t^3 + o(t^3)$, ancora per eccesso, ma il termine correttivo parte da $t^3$ invece di $t^2$.

### Oscillazione smorzata (libro, es. 99, p. 225)

La posizione di una pallina su una molla è $x(t) = Ae^{-kt}\cos(\omega t)$, con $A, k, \omega > 0$. Linearizzare per $t \to 0$ e dire se l'approssimazione è per eccesso o per difetto.

> [!tip]- Indizio
> Il secondo ordine dipende da $k^2 - \omega^2$: la risposta ha due casi.

> [!example]- Soluzione
> - $e^{-kt} = 1 - kt + \frac{k^2t^2}2 + o(t^2)$ e $\cos\omega t = 1 - \frac{\omega^2t^2}2 + o(t^2)$.
> - Il prodotto fino a $t^2$ è $1 - kt + \frac{k^2 - \omega^2}2t^2 + o(t^2)$ (il termine $-kt\cdot\left(-\frac{\omega^2t^2}2\right)$ è di ordine $3$).
> - Primo ordine: $x(t) \approx A(1 - kt)$.
> - Secondo ordine: $x(t) = A(1 - kt) + \frac A2(k^2 - \omega^2)t^2 + o(t^2)$.
> - Se $k < \omega$ (smorzamento debole) l'ultimo termine è positivo, quindi $x(t) > A(1-kt)$ e l'approssimazione lineare è per difetto. Se $k > \omega$ il termine è negativo e l'approssimazione è per eccesso. Se $k = \omega$ il secondo ordine si annulla e serve il terzo.
> - Il libro non specifica: la risposta dipende dal confronto tra $k$ e $\omega$.

### Errore di $\sin x \approx x$ con Lagrange (libro, es. 100, p. 225)

Con la formula di Taylor al secondo ordine con resto di Lagrange, maggiorare l'errore che si commette approssimando $\sin x$ con $x$ per $0 \le x \le \frac\pi6$, dire se è per eccesso o per difetto, poi calcolare l'errore in $x = \frac\pi6$ e confrontarlo con la stima.

> [!tip]- Indizio
> Il polinomio di ordine $2$ di $\sin x$ in $0$ è $x$ (il termine in $x^2$ è nullo); il resto è quello con $f'''$.

> [!example]- Soluzione
> - $f(x) = \sin x$, $f(0) = 0$, $f'(0) = 1$, $f''(0) = 0$: $T_2(x) = x$.
> - Lagrange: $\sin x = x + \frac{f'''(\xi)}{3!}x^3$ con $\xi \in (0,x)$ e $f'''(\xi) = -\cos\xi$, quindi $\sin x - x = -\frac{\cos\xi}6x^3$.
> - Poiché $0 < \cos\xi \le 1$ e $x^3 \ge 0$: $0 \le x - \sin x \le \frac{x^3}6 \le \frac16\left(\frac\pi6\right)^3 \approx 0.0239$.
> - $x - \sin x \ge 0$: $x$ è un'approssimazione per eccesso.
> - Il massimo errore è in $x = \frac\pi6$, dove $x - \sin x$ è crescente: vale $\frac\pi6 - \frac12 \approx 0.0236$. È minore di $0.0239$, quindi coerente con la stima.
> - Controllato con sympy.

### Errore di $\sqrt{1+x} \approx 1 + \frac x2$ (libro, es. 101, p. 226)

Stessa richiesta per $\sqrt{1+x}$ approssimata con $1 + \frac x2$ su $0 \le x \le \frac12$.

> [!tip]- Indizio
> Qui $n = 1$: il resto è quello con $f''(\xi) = -\frac14(1+\xi)^{-3/2}$.

> [!example]- Soluzione
> - $T_1(x) = 1 + \frac x2$ e $f''(\xi) = -\frac14(1+\xi)^{-3/2}$, quindi $\sqrt{1+x} - \left(1 + \frac x2\right) = -\frac18(1+\xi)^{-3/2}x^2$.
> - Con $\xi \in (0,x)$ si ha $0 < (1+\xi)^{-3/2} < 1$, quindi l'errore in valore assoluto è al più $\frac{x^2}8 \le \frac1{32} = 0.03125$.
> - Il resto è negativo: $\sqrt{1+x} < 1 + \frac x2$, per eccesso.
> - Il massimo errore è in $x = \frac12$: $1.25 - \sqrt{1.5} \approx 0.02526 < 0.03125$, coerente.
> - Controllato con sympy.

### Newton su $x^2 + 1 = \frac1x$ (libro, es. 104, p. 226)

Trovare l'unica soluzione reale di $x^2 + 1 = \frac1x$. a. Mostrare che Newton è applicabile su $\left[\frac12, 1\right]$; b. scrivere l'algoritmo; c. calcolare le iterate finché le prime due cifre decimali si stabilizzano.

> [!tip]- Indizio
> Prendi $f(x) = x^2 + 1 - \frac1x$ e controlla le tre ipotesi del teorema 4.20, compreso da quale estremo partire.

> [!example]- Soluzione
> - a. $f\left(\frac12\right) = \frac14 + 1 - 2 = -\frac34 < 0$ e $f(1) = 1 > 0$: segni opposti. $f'(x) = 2x + \frac1{x^2} > 0$ in tutto $\left[\frac12,1\right]$. $f''(x) = 2 - \frac2{x^3} = 2\left(1 - \frac1{x^3}\right) \le 0$ perché $x \le 1$ (si annulla solo in $x = 1$): ha segno costante. Newton è applicabile.
> - Punto di partenza: $f\left(\frac12\right)f''\left(\frac12\right) = \left(-\frac34\right)(-14) > 0$, quindi $x_0 = \frac12$ (la successione cresce verso la radice).
> - b. $x_{n+1} = x_n - \dfrac{x_n^2 + 1 - \frac1{x_n}}{2x_n + \frac1{x_n^2}}$.
> - c. $x_1 = 0.65$, $x_2 = 0.68162\ldots$, $x_3 = 0.682327\ldots$, $x_4 = 0.6823278038\ldots$. Le prime due cifre ($0.68$) sono stabili già da $x_2$.
> - La radice è $0.682327803828\ldots$, quella di $x^3 + x - 1 = 0$ (stessa equazione moltiplicata per $x$). Controllato con sympy.

### Newton su $\log x = \frac1x$ (libro, es. 105, p. 226)

Stesso schema per $\log x = \frac1x$ su $[1,2]$.

> [!example]- Soluzione
> - $f(x) = \log x - \frac1x$: $f(1) = -1 < 0$, $f(2) = \log 2 - \frac12 \approx 0.193 > 0$.
> - $f'(x) = \frac1x + \frac1{x^2} > 0$ e $f''(x) = -\frac1{x^2} - \frac2{x^3} < 0$: segno costante.
> - $f(1)f''(1) = (-1)(-3) > 0$: si parte da $x_0 = 1$.
> - $x_{n+1} = x_n - \dfrac{\log x_n - \frac1{x_n}}{\frac1{x_n} + \frac1{x_n^2}}$.
> - $x_1 = 1.5$, $x_2 = 1.7351\ldots$, $x_3 = 1.76292\ldots$, $x_4 = 1.763223\ldots$. Le prime due cifre decimali ($1.76$) sono stabili da $x_3$; la radice è $1.76322283\ldots$ (sympy).

### Limiti all'infinito con Taylor (libro, es. 107-109, p. 226)

Calcolare (a) $\displaystyle\lim_{x \to +\infty}\frac{\log\sqrt{1+x^2}}{\sqrt[4]x}$; (b) $\displaystyle\lim_{x \to +\infty}x^\alpha\left(\sqrt{x^2+2x+3} - x - 1\right)$ al variare di $\alpha > 0$; (c) $\displaystyle\lim_{x \to +\infty}\left(\sqrt{x^2+x+1} - x\right)$.

> [!tip]- Indizio
> Raccogli $x$ (o $x^2$) per avere un infinitesimo $y = \frac1x$ e usa gli sviluppi in $y$. Nel punto (a) basta la gerarchia degli infiniti.

> [!example]- Soluzione
> - (a) $\log\sqrt{1+x^2} = \frac12\log(1+x^2) = \log x + o(1)$ (perché $\log(1+x^2) = 2\log x + \log\left(1+\frac1{x^2}\right)$). Dato che $\log x = o(x^{1/4})$, il limite è $0$.
> - (b) $\sqrt{x^2+2x+3} = \sqrt{(x+1)^2 + 2} = (x+1)\sqrt{1 + \frac2{(x+1)^2}}$. Con $y = \frac2{(x+1)^2} \to 0$: $\sqrt{1+y} = 1 + \frac y2 + o(y)$, quindi la differenza vale $(x+1)\cdot\frac1{(x+1)^2} + o\left(\frac1x\right) = \frac1{x+1} + o\left(\frac1x\right) \sim \frac1x$. Allora $x^\alpha\cdot\frac1x$: il limite è $0$ se $\alpha < 1$, $1$ se $\alpha = 1$, $+\infty$ se $\alpha > 1$.
> - (c) $\sqrt{x^2 + x + 1} = x\sqrt{1 + \frac1x + \frac1{x^2}} = x\left(1 + \frac1{2x} + O\left(\frac1{x^2}\right)\right) = x + \frac12 + O\left(\frac1x\right)$. Il limite è $\frac12$.
> - Valori controllati con sympy ($0$, $1$ per $\alpha = 1$, $\frac12$).

### Sviluppi fino all'ordine 5 (libro, es. 110, p. 227)

Sviluppare in $x = 0$ fino all'ordine $5$: $\frac{\sin x}x$, $\log(1+\cos x)$, $\frac1{\cos x}$, $\frac1{\sqrt{3+x}}$.

> [!tip]- Indizio
> Per $\frac{\sin x}x$ dividi termine a termine. Per $\log(1+\cos x)$ scrivi $1 + \cos x = 2\left(1 - \frac{x^2}4 + \frac{x^4}{48}\right)$ e togli $\log 2$. Per $\frac1{\cos x}$ usa $\frac1{1-t}$ con $t = \frac{x^2}2 - \frac{x^4}{24}$. Per l'ultimo raccogli $3$.

> [!example]- Soluzione
> - $\dfrac{\sin x}x = 1 - \dfrac{x^2}6 + \dfrac{x^4}{120} + o(x^5)$ (pari: il termine in $x^5$ è nullo).
> - $\log(1+\cos x) = \log 2 + \log(1 - t)$ con $t = \frac{x^2}4 - \frac{x^4}{48}$; $\log(1-t) = -t - \frac{t^2}2 = -\frac{x^2}4 + \frac{x^4}{48} - \frac{x^4}{32} + o(x^5) = -\frac{x^2}4 - \frac{x^4}{96} + o(x^5)$. Quindi $\log(1+\cos x) = \log 2 - \frac{x^2}4 - \frac{x^4}{96} + o(x^5)$.
> - $\dfrac1{\cos x} = 1 + t + t^2 + o(x^5)$ con $t = \frac{x^2}2 - \frac{x^4}{24}$: $= 1 + \frac{x^2}2 - \frac{x^4}{24} + \frac{x^4}4 = 1 + \frac{x^2}2 + \frac{5x^4}{24} + o(x^5)$.
> - $\dfrac1{\sqrt{3+x}} = \dfrac1{\sqrt3}\left(1 + \frac x3\right)^{-1/2}$ e con $\binom{-1/2}{k}$ si ottiene $\dfrac{\sqrt3}3 - \dfrac{\sqrt3}{18}x + \dfrac{\sqrt3}{72}x^2 - \dfrac{5\sqrt3}{1296}x^3 + \dfrac{35\sqrt3}{31104}x^4 - \dfrac{7\sqrt3}{20736}x^5 + o(x^5)$.
> - Tutto controllato con sympy.

### Ordine di infinitesimo (libro, es. 111, p. 227)

Determinare l'ordine di infinitesimo per $x \to 0$ (rispetto a $x$) di: i) $\sin x - x$; ii) $(\sin x)^2 - x^2$; iii) $\cos(2\sqrt x) - e^{-2x}$ (per $x \to 0^+$).

> [!tip]- Indizio
> Sviluppa fino al primo termine non nullo: il suo esponente è l'ordine (definizione della slide 8).

> [!example]- Soluzione
> - i) $\sin x - x = -\frac{x^3}6 + o(x^3)$: ordine $3$, parte principale $-\frac{x^3}6$.
> - ii) $\sin^2x = x^2 - \frac{x^4}3 + o(x^4)$, quindi $\sin^2x - x^2 = -\frac{x^4}3 + o(x^4)$: ordine $4$.
> - iii) $\cos(2\sqrt x) = 1 - 2x + \frac23x^2 + o(x^2)$ e $e^{-2x} = 1 - 2x + 2x^2 + o(x^2)$: la differenza è $-\frac43x^2 + o(x^2)$, ordine $2$.
> - Controllati con sympy.
