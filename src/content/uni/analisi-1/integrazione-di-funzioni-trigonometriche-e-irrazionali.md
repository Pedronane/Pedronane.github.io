---
title: Integrazione di funzioni trigonometriche e irrazionali
materia: analisi-1
materiaNome: Analisi Matematica 1
materiaBreve: Analisi 1
cfu: 12
hub: false
tipo: teoria
stato: in corso
data: 2026-12-02
lezioni: []
ordine: 999
---

Argomento di [Analisi Matematica 1](/uni/analisi-1/), capitolo 7 «Integrali», paragrafo 7.5 (calcolo di integrali indefiniti). Viene dopo [Integrazione di funzioni razionali](/uni/analisi-1/integrazione-di-funzioni-razionali/) e [Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/): serve la scomposizione in fratti semplici, perché molte sostituzioni di questa nota portano a una funzione razionale.

> [!warning] Nota scritta dal libro, non dalle slide
> Il prof non ha ancora fatto questo argomento a lezione (ultima lezione: 1/12, ferma all'integrazione per parti). Tutto quello che segue viene dal libro (Bramanti-Pagani-Salsa, *Analisi matematica 1*, cap. 6, par. 5.4, 5.5, 5.6, p. 281-289), citato come «libro, p. N». Quando arrivano le slide si integra: il lessico e la notazione del prof hanno la precedenza, e i suoi esempi si aggiungono a quelli del libro. Il libro scrive $\text{Sh}$, $\text{Ch}$, $\text{SettCh}$, $\text{tg}$, $\text{arctg}$; qui si usano $\sinh$, $\cosh$, $\cosh^{-1}$, $\tan$, $\arctan$, come nelle altre note del vault.

> [!abstract] Per l'esame
> - **Saper enunciare**: le sostituzioni $\sin x = t$ e $\cos x = t$; le formule di abbassamento del grado; il valore $\int_0^{k\pi/2} \sin^2 x\,dx = \frac{k\pi}{4}$; la sostituzione $t = \tan\frac x2$ con le tre formule; la sostituzione giusta per $\sqrt{a^2 - x^2}$, $\sqrt{a^2 + x^2}$, $\sqrt{x^2 - a^2}$; $x = t^n$ per le potenze frazionarie; quando una funzione con salti è integrabile.
> - **Saper fare**: scegliere il metodo guardando gli esponenti di $\sin$ e $\cos$; ridurre le potenze pari; spezzare un integrale con una funzione definita a tratti.
> - **Dove esce**: integrali definiti con seno e coseno, con una radice, crocette sulla sostituzione giusta.

## Lezione

### Integrali del tipo $f(\sin x)\cos x$ e $f(\cos x)\sin x$ (libro, p. 281)

> [!abstract] Le due sostituzioni (libro, p. 281)
> $$
> \int f(\sin x)\cos x\,dx:\ \text{si pone } \sin x = t,\ \cos x\,dx = dt;\qquad \int f(\cos x)\sin x\,dx:\ \text{si pone } \cos x = t,\ -\sin x\,dx = dt.
> $$

**Leggila così**
- $f$ è una funzione di una sola variabile (per esempio un polinomio o una frazione), e dentro compare solo $\sin x$ (nel primo caso) oppure solo $\cos x$ (nel secondo).
- Il fattore $\cos x\,dx$ è proprio $d(\sin x)$: la sostituzione lo consuma, e resta un integrale in $t$.
- Nel secondo caso il segno meno viene dalla derivata $(\cos x)' = -\sin x$.

**Esempio del libro (5.21, p. 281).** $\int_0^{\pi/3} \sin^3 x\,\cos^2 x\,dx$.
- Si scrive $\sin^3 x = \sin x\,(1 - \cos^2 x)$, quindi l'integranda è $\sin x\,(1 - \cos^2 x)\cos^2 x$, del tipo $f(\cos x)\sin x$.
- Si pone $t = \cos x$, $dt = -\sin x\,dx$. Gli estremi diventano: $x = 0 \Rightarrow t = 1$, $x = \frac\pi3 \Rightarrow t = \frac12$.
- L'integrale è $\int_1^{1/2} -(1 - t^2)t^2\,dt = \int_{1/2}^1 (t^2 - t^4)\,dt = \left[\frac{t^3}{3} - \frac{t^5}{5}\right]_{1/2}^{1} = \left(\frac13 - \frac15\right) - \left(\frac1{24} - \frac1{160}\right) = \frac{47}{480}$.

**Altro esempio.** $\int \frac{\cos x}{1 + \sin^2 x}\,dx$: con $t = \sin x$ diventa $\int \frac{dt}{1 + t^2} = \arctan t$, cioè $\arctan(\sin x) + c$.

> [!note]- Dimostrazione
> È la sostituzione dell'integrale indefinito (nota [Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/)). Se $F$ è una primitiva di $f$, la regola della catena dà $\frac{d}{dx}F(\sin x) = f(\sin x)\cos x$. Quindi $F(\sin x)$ è una primitiva di $f(\sin x)\cos x$, e $F(t)$ con $t = \sin x$ è quanto si ottiene integrando in $t$. Per il caso con il coseno vale $\frac{d}{dx}F(\cos x) = -f(\cos x)\sin x$, da cui il segno meno.

> [!question]- Prova: $\int \sin^2 x\,\cos x\,dx$?
> $t = \sin x$: $\int t^2\,dt = \frac{\sin^3 x}{3} + c$.

### Potenze di $\sin$ e $\cos$ con un esponente dispari (libro, p. 281)

> [!abstract] Regola (libro, p. 281)
> Per $\int \sin^n x\,\cos^m x\,dx$ con **almeno un esponente dispari** ($n, m$ interi non negativi): si tiene un fattore della potenza dispari come $\sin x\,dx$ o $\cos x\,dx$ e si riscrive il resto con $\sin^2 x + \cos^2 x = 1$. Si ottiene una delle due forme della sezione precedente.

**Leggila così**
- Se è dispari l'esponente di $\sin$ (cioè $n = 2k + 1$), si scrive $\sin^{2k+1} x = \sin x\,(1 - \cos^2 x)^k$ e si pone $t = \cos x$.
- Se è dispari l'esponente di $\cos$, simmetricamente si pone $t = \sin x$.
- Se sono dispari entrambi, va bene uno qualsiasi.

**Esempio.** $\int \cos^3 x\,dx$: $\cos^3 x = \cos x\,(1 - \sin^2 x)$, $t = \sin x$, e si integra $\int (1 - t^2)\,dt = t - \frac{t^3}{3}$. Risultato: $\sin x - \frac{\sin^3 x}{3} + c$.

**Esempio del libro (es. 42, p. 284).** $\int \sin^3 x\,dx = \int \sin x\,(1 - \cos^2 x)\,dx$, $t = \cos x$: $-\int (1 - t^2)\,dt = -\cos x + \frac{\cos^3 x}{3} + c$.

> [!question]- Prova: con quale sostituzione si integra $\int \sin^4 x\,\cos^3 x\,dx$?
> L'esponente dispari è quello del coseno: si tiene $\cos x\,dx = dt$ con $t = \sin x$, e $\cos^2 x = 1 - t^2$.

### Esponenti entrambi pari: abbassamento del grado (libro, p. 282)

> [!abstract] Formule di abbassamento del grado (libro, p. 282)
> $$
> \cos^2 x = \frac12(1 + \cos 2x), \qquad \sin^2 x = \frac12(1 - \cos 2x).
> $$

**Leggila così**
- Nascono dalla formula di duplicazione $\cos 2x = \cos^2 x - \sin^2 x$ insieme a $\cos^2 x + \sin^2 x = 1$: sommando le due si ha $2\cos^2 x = 1 + \cos 2x$, sottraendo $2\sin^2 x = 1 - \cos 2x$.
- Una potenza pari di seno e coseno diventa una potenza più bassa di $\cos 2x$, che si può ripetere se serve.

**Esempio del libro (5.22, p. 282).** $\int \sin^2 x\,\cos^4 x\,dx$.
- $\sin^2 x\,\cos^4 x = \frac{1 - \cos 2x}{2}\cdot\left(\frac{1 + \cos 2x}{2}\right)^2 = \frac18(1 - \cos 2x)(1 + \cos 2x)^2 = \frac18\left(1 + \cos 2x - \cos^2 2x - \cos^3 2x\right)$.
- $1$ e $\cos 2x$ hanno integrale immediato, $\cos^2 2x$ si abbassa ancora con $\cos^2 2x = \frac{1 + \cos 4x}{2}$, e $\cos^3 2x = \cos 2x\,(1 - \sin^2 2x)$ si integra con $t = \sin 2x$ (attenzione al fattore $\frac12$ dovuto a $2x$).
- Si trova $\frac{x}{16} - \frac{\sin 4x}{64} + \frac{\sin^3 2x}{48} + c$. Il libro dà l'espressione equivalente $\frac{12x + 3\sin 2x - 3\sin 4x - \sin 6x}{192}$: le due differiscono per identità trigonometriche.

> [!question]- Prova: scrivi $\int \sin^2 x\,dx$ con l'abbassamento del grado.
> $\frac12\int (1 - \cos 2x)\,dx = \frac x2 - \frac{\sin 2x}{4} + c$.

### I due integrali notevoli $\sin^2$ e $\cos^2$ (libro, p. 282-283)

> [!abstract] Integrali notevoli (libro, p. 282-283, formula 5.8)
> $$
> \int \sin^2 x\,dx = \frac{x - \sin x\cos x}{2} + c, \qquad \int \cos^2 x\,dx = \frac{x + \sin x\cos x}{2} + c,
> $$
> $$
> \int_0^{k\pi/2} \sin^2 x\,dx = \int_0^{k\pi/2} \cos^2 x\,dx = \frac{k\pi}{4}\quad (k \text{ intero positivo}).
> $$

**Leggila così**
- $k$ è il numero di quarti di giro: per $k = 1$ l'intervallo è $[0, \frac\pi2]$, per $k = 4$ è $[0, 2\pi]$ (un periodo intero).
- Il valore $\frac{k\pi}{4}$ è la metà dell'area del rettangolo di base $\frac{k\pi}2$ e altezza $1$: su quell'intervallo la media di $\sin^2$ e di $\cos^2$ è $\frac12$.

**Esempio.** $\int_0^{2\pi} \sin^2 x\,dx = \pi$ (per $k = 4$); $\int_0^{\pi} \cos^2 x\,dx = \frac\pi2$ (per $k = 2$).

> [!note]- Dimostrazione
> Dall'abbassamento del grado: $\int \sin^2 x\,dx = \frac12\left(x - \frac{\sin 2x}{2}\right) + c$, e $\sin 2x = 2\sin x\cos x$ dà la prima formula (la seconda è identica con il segno più). Sugli estremi: $\left[\frac x2 - \frac{\sin 2x}{4}\right]_0^{k\pi/2} = \frac{k\pi}{4} - \frac{\sin k\pi}{4} - 0 = \frac{k\pi}{4}$, perché $\sin k\pi = 0$ per ogni intero $k$. Per $\cos^2$ vale lo stesso con $+\frac{\sin 2x}{4}$. Il libro lo spiega anche a figura: $\cos^2 x = 1 - \sin^2 x$ e i due grafici su $[0, \frac\pi2]$ racchiudono la stessa area, quindi ognuna è metà del rettangolo $\frac\pi2\times 1$.

> [!question]- Prova: $\int_0^{3\pi}\cos^2 x\,dx$? (Indizio: $3\pi = 6\cdot\frac\pi2$.)
> $k = 6$, quindi $\frac{6\pi}{4} = \frac{3\pi}{2}$.

### Prostaferesi e ortogonalità (libro, p. 283)

> [!abstract] Prodotti di seno e coseno con frequenze diverse (libro, p. 283)
> Per $\int \cos\alpha x\,\sin\beta x\,dx$, $\int \cos\alpha x\,\cos\beta x\,dx$, $\int \sin\alpha x\,\sin\beta x\,dx$ si usano le formule di prostaferesi: il prodotto diventa una somma di due funzioni a frequenza singola, con integrale immediato. Per esempio $\sin a\cos b = \frac12\left[\sin(a + b) + \sin(a - b)\right]$.

**Leggila così**
- $\alpha, \beta$ sono le due frequenze (numeri fissi).
- La formula di partenza si ricava sommando $\sin(a + b) = \sin a\cos b + \cos a\sin b$ e $\sin(a - b) = \sin a\cos b - \cos a\sin b$.

**Esempio del libro (es. 46, p. 284).** $\int \sin 2x\cos 3x\,dx$. Con $a = 2x$, $b = 3x$: $\frac12\left[\sin 5x + \sin(-x)\right] = \frac12(\sin 5x - \sin x)$. La primitiva è $-\frac{\cos 5x}{10} + \frac{\cos x}{2} + c$.

**Ortogonalità (libro, p. 283).** Per $n, m$ interi:
- $\int_0^{2\pi} \cos nx\,\sin mx\,dx = 0$ per ogni $n, m$;
- $\int_0^{2\pi} \sin nx\,\sin mx\,dx = 0$ e $\int_0^{2\pi} \cos nx\,\cos mx\,dx = 0$ se $n \ne m$;
- $\int_0^{2\pi} \sin^2 nx\,dx = \int_0^{2\pi}\cos^2 nx\,dx = \pi$ per $n$ intero positivo (si pone $nx = t$ e si usa 5.8).

Sono la base delle serie di Fourier (secondo volume del libro). Per esempio $\int_0^{2\pi}\sin x\,\sin 2x\,dx = 0$ e $\int_0^{2\pi}\sin^2 3x\,dx = \pi$.

> [!question]- Prova: dopo la prostaferesi, perché $\int_0^{2\pi}\sin x\sin 2x\,dx = 0$?
> $\sin x\sin 2x = \frac12(\cos x - \cos 3x)$, e $\cos x$ e $\cos 3x$ hanno integrale nullo su un periodo intero.

### Funzioni razionali di $\sin x$ e $\cos x$: la sostituzione $t = \tan\frac x2$ (libro, p. 283-284)

> [!abstract] Sostituzione universale (libro, p. 283)
> Un integrale di una funzione razionale di $\sin x$, $\cos x$ si riconduce a una funzione razionale di $t$ con
> $$
> t = \tan\frac x2,\qquad x = 2\arctan t,\qquad dx = \frac{2}{1 + t^2}\,dt,\qquad \sin x = \frac{2t}{1 + t^2},\qquad \cos x = \frac{1 - t^2}{1 + t^2}.
> $$

**Leggila così**
- «Razionale di $\sin x$, $\cos x$» vuol dire un quoziente di polinomi in $\sin x$ e $\cos x$, per esempio $\frac{1}{3 + \sin x}$.
- La sostituzione vale su ogni intervallo $(-\pi + 2k\pi,\ \pi + 2k\pi)$ in cui $\tan\frac x2$ è definita e invertibile. Fuori, in $x = \pi + 2k\pi$, la primitiva trovata va raccordata a mano.
- Il libro avverte (p. 284) che i calcoli sono laboriosi: va usata solo quando non c'è una via più semplice.

**Esempio del libro (5.26, p. 284).** $\int \frac{\sin x - 5\cos x}{3 + \sin x}\,dx$.
- Si spezza: $\int \frac{\sin x}{3 + \sin x}\,dx - 5\int \frac{\cos x}{3 + \sin x}\,dx$. Il secondo è del tipo $f(\sin x)\cos x$: $\log(3 + \sin x)$.
- Nel primo, $\frac{\sin x}{3 + \sin x} = 1 - \frac{3}{3 + \sin x}$, quindi serve $\int \frac{dx}{3 + \sin x}$.
- Con $t = \tan\frac x2$: $\int \frac{2\,dt}{3t^2 + 2t + 3}$. Il denominatore ha $\Delta < 0$: si completa il quadrato, $3t^2 + 2t + 3 = 3\left[\left(t + \frac13\right)^2 + \frac89\right]$, e si ottiene $\frac{1}{\sqrt2}\arctan\frac{3t + 1}{2\sqrt2}$.
- In totale: $\int = x - \frac{3}{\sqrt2}\arctan\left(\frac{3\tan\frac x2 + 1}{2\sqrt2}\right) - 5\log(3 + \sin x) + c$ (verificato derivando).

**Altri esempi.** $\int \frac{dx}{\sin x} = \int \frac{1 + t^2}{2t}\cdot\frac{2}{1 + t^2}\,dt = \int \frac{dt}{t} = \log|\tan\frac x2| + c$. E $\int \frac{dx}{2 + \cos x} = \frac{2}{\sqrt3}\arctan\left(\frac{\tan\frac x2}{\sqrt3}\right) + c$.

> [!note]- Dimostrazione
> Si pone $t = \tan\frac x2$. Con $\cos^2\frac x2 = \frac{1}{1 + t^2}$ (da $1 + \tan^2 = \frac1{\cos^2}$) e le formule di duplicazione:
> $$
> \sin x = 2\sin\tfrac x2\cos\tfrac x2 = 2\tan\tfrac x2\,\cos^2\tfrac x2 = \frac{2t}{1 + t^2},\qquad \cos x = \cos^2\tfrac x2 - \sin^2\tfrac x2 = \cos^2\tfrac x2\,(1 - t^2) = \frac{1 - t^2}{1 + t^2}.
> $$
> Da $x = 2\arctan t$ si ha $dx = \frac{2}{1 + t^2}\,dt$. Sostituendo, ogni $\sin x$, $\cos x$ diventa una frazione razionale in $t$, e il prodotto con $\frac{2}{1 + t^2}$ resta razionale.

> [!question]- Prova: scrivi $\cos x$ e $dx$ in funzione di $t = \tan\frac x2$.
> $\cos x = \frac{1 - t^2}{1 + t^2}$, $dx = \frac{2}{1 + t^2}\,dt$.

### Funzioni irrazionali con una radice quadrata (libro, p. 285)

Una funzione razionale di $x$ e di **una sola** delle radici $\sqrt{a^2 - x^2}$, $\sqrt{a^2 + x^2}$, $\sqrt{x^2 - a^2}$ (con $a > 0$ costante) si tratta con una sostituzione fissa, scelta in modo da far sparire la radice.

> [!abstract] Le tre sostituzioni (libro, p. 285)
> | Radice | Sostituzione | La radice diventa | Perché funziona |
> | --- | --- | --- | --- |
> | $\sqrt{a^2 - x^2}$ | $x = a\sin t$, $dx = a\cos t\,dt$ | $a\vert\cos t\vert$ | $1 - \sin^2 t = \cos^2 t$ |
> | $\sqrt{a^2 + x^2}$ | $x = a\sinh t$, $dx = a\cosh t\,dt$ | $a\cosh t$ | $1 + \sinh^2 t = \cosh^2 t$, sempre positivo |
> | $\sqrt{x^2 - a^2}$ | $x = a\cosh t$, $dx = a\sinh t\,dt$ | $a\vert\sinh t\vert$ | $\cosh^2 t - 1 = \sinh^2 t$ |

**Leggila così**
- Nel caso $a^2 - x^2$ si lavora per $\vert x\vert \le a$, cioè $t \in [-\frac\pi2, \frac\pi2]$, dove $\cos t \ge 0$ e il modulo cade. Nell'integrale definito si sa dove varia $t$ e si toglie il modulo col segno giusto.
- Dopo la sostituzione resta una funzione razionale di $\sin t, \cos t$ (primo caso) o di $\sinh t, \cosh t$ (altri due). Nel primo si usano le sezioni precedenti; negli altri si pone $e^t = u$ e si cade in una funzione razionale.
- Per tornare a $x$: $t = \arcsin\frac xa$, $t = \sinh^{-1}\frac xa$, $t = \cosh^{-1}\frac xa$, dove $\sinh^{-1}x = \log\left(x + \sqrt{x^2 + 1}\right)$ e $\cosh^{-1}x = \log\left(x + \sqrt{x^2 - 1}\right)$ (per $x \ge 1$).

**Esempio del libro (5.27, p. 286): area dell'ellisse** $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$.
- Per simmetria l'area è quattro volte quella nel primo quadrante: $4\int_0^a b\sqrt{1 - \frac{x^2}{a^2}}\,dx = \frac{4b}{a}\int_0^a \sqrt{a^2 - x^2}\,dx$.
- Con $x = a\sin t$, $t \in [0, \frac\pi2]$: $\sqrt{a^2 - x^2} = a\cos t$ e $dx = a\cos t\,dt$, quindi $\frac{4b}{a}\cdot a^2\int_0^{\pi/2}\cos^2 t\,dt = 4ab\cdot\frac\pi4 = \pi ab$ (formula 5.8 con $k = 1$). Per $a = b = r$ è l'area del cerchio $\pi r^2$.

**Esempio del libro (5.28, p. 286).** $\int_{\sqrt2}^{2}\frac{dx}{x^2\sqrt{x^2 - 1}}$.
- $x = \cosh t$, $dx = \sinh t\,dt$, $\sqrt{x^2 - 1} = \sinh t$ (qui $t > 0$). Gli estremi: $t = \cosh^{-1}\sqrt2$ e $t = \cosh^{-1}2$.
- L'integrale diventa $\int \frac{dt}{\cosh^2 t} = \tanh t = \frac{\sinh t}{\cosh t}$.
- Su $x = 2$: $\sinh t = \sqrt{x^2 - 1} = \sqrt3$, quindi $\frac{\sqrt3}{2}$. Su $x = \sqrt2$: $\frac{1}{\sqrt2}$. Il valore è $\frac{\sqrt3}{2} - \frac1{\sqrt2}$.

**Un altro esempio, con $\sinh$.** $\int \sqrt{1 + x^2}\,dx$: $x = \sinh t$ dà $\int \cosh^2 t\,dt = \frac t2 + \frac{\sinh t\cosh t}{2}$, cioè $\frac12\left(x\sqrt{1 + x^2} + \sinh^{-1}x\right) + c$.

> [!note]- Dimostrazione
> Il caso $x = a\sin t$ è il cambio di variabile degli integrali definiti con $t \mapsto a\sin t$ derivabile e invertibile su $[-\frac\pi2,\frac\pi2]$, con derivata $a\cos t$. Per la radice: $\sqrt{a^2 - a^2\sin^2 t} = a\sqrt{\cos^2 t} = a\vert\cos t\vert = a\cos t$ perché su quell'intervallo $\cos t \ge 0$. Gli altri due casi sono identici con $\cosh^2 t - \sinh^2 t = 1$: $\sqrt{a^2 + a^2\sinh^2 t} = a\cosh t$ e $\sqrt{a^2\cosh^2 t - a^2} = a\vert\sinh t\vert$.

> [!question]- Prova: quale sostituzione per $\sqrt{x^2 + 9}$? E per $\sqrt{4 - x^2}$?
> $x = 3\sinh t$ nel primo caso, $x = 2\sin t$ nel secondo.

### Potenze frazionarie di $x$ (libro, p. 286)

> [!abstract] Sostituzione $x = t^n$ (libro, p. 286)
> Se l'integranda è razionale in $x$ e in potenze $x^{m_1/n_1}, x^{m_2/n_2}, \dots$, si pone $x = t^n$ con $n$ il minimo comune multiplo dei denominatori $n_1, n_2, \dots$, e $dx = n t^{n-1}\,dt$. Ogni potenza diventa una potenza intera di $t$.

**Esempio del libro (5.29, p. 286).** $\int \frac{dx}{\sqrt x\,(2\sqrt[3]{x} + 3)}$.
- Gli esponenti sono $\frac12$ e $\frac13$: il minimo comune multiplo dei denominatori è $6$. Si pone $x = t^6$, $dx = 6t^5\,dt$, $\sqrt x = t^3$, $\sqrt[3]x = t^2$.
- L'integrale è $\int \frac{6t^5}{t^3(2t^2 + 3)}\,dt = \int \frac{6t^2}{2t^2 + 3}\,dt$. Si divide: $\frac{6t^2}{2t^2 + 3} = 3 - \frac{9}{2t^2 + 3}$.
- $\int \frac{9}{2t^2 + 3}\,dt = \frac{9}{\sqrt6}\arctan\left(\sqrt{\tfrac23}\,t\right)$ (con $a = \sqrt{3/2}$ nella formula del caso C).
- Con $t = x^{1/6}$: $3x^{1/6} - \frac{3\sqrt6}{2}\arctan\left(\sqrt{\tfrac23}\,x^{1/6}\right) + c$.

**Altro esempio.** $\int \frac{dx}{1 + \sqrt x}$: $x = t^2$, $dx = 2t\,dt$, $\int \frac{2t}{1 + t}\,dt = 2\int\left(1 - \frac{1}{1 + t}\right)dt = 2t - 2\log(1 + t)$, cioè $2\sqrt x - 2\log(1 + \sqrt x) + c$.

> [!question]- Prova: quale $n$ per $\sqrt x$ e $\sqrt[4]{x}$ insieme? E per $\sqrt[3]{x}$ e $\sqrt[4]x$?
> $n = 4$ (il minimo comune multiplo di $2$ e $4$) nel primo caso; $n = 12$ nel secondo.

### Funzioni discontinue (libro, p. 287)

> [!abstract] Integrabilità con salti (libro, p. 287)
> Se $f:[a, b] \to \mathbb R$ è **limitata** e continua tranne in un numero finito di punti $r_1 < \dots < r_k$ di **discontinuità a salto**, allora è integrabile su $[a, b]$ e
> $$
> \int_a^b f(x)\,dx = \int_a^{r_1} f + \int_{r_1}^{r_2} f + \dots + \int_{r_k}^b f.
> $$

**Leggila così**
- Discontinuità a salto: in $r_i$ esistono finiti i limiti da destra e da sinistra, ma sono diversi (o diversi dal valore).
- Su ogni intervallino $(r_{i-1}, r_i)$ la funzione è continua e ha limiti finiti agli estremi: si prolunga con continuità e si integra come funzione continua, con la sua primitiva.
- Il valore di $f$ nei punti $r_i$ non conta. Cambiare $f$ in un numero finito di punti non cambia l'integrale (geometricamente, togliere un segmento a un'area non ne cambia la misura).

**Le quattro funzioni del libro (p. 287)** sono integrabili: $\frac{\sin x}{x}$ su $[-1, 1]$ (si prolunga con $1$ in $0$); $\frac{x}{\vert x\vert}$ su $[-1, 2]$ (salto in $0$); $\arctan\frac1x$ su $[-2, 3]$ (salto in $0$, perché i limiti sono $\pm\frac\pi2$); $e^{-1/x}$ su $[0, 1]$ (limite $0$ per $x \to 0^+$). **Non** è integrabile $e^{-1/x}$ su $[-1, 0]$: per $x \to 0^-$ tende a $+\infty$, quindi non è limitata.

**Esempio.** $\int_{-1}^{2}\frac{x}{\vert x\vert}\,dx = \int_{-1}^0 (-1)\,dx + \int_0^2 1\,dx = -1 + 2 = 1$.

> [!note]- Dimostrazione
> Il libro la affida al teorema 6.3 del par. 2.2: una funzione continua su $[r_{i-1}, r_i]$ (dopo il prolungamento) è integrabile, e l'additività dell'integrale sugli intervalli mette insieme i pezzi. Il fatto che i valori nei punti $r_i$ non contino segue dal fatto che un punto ha misura nulla: un'alterazione in un punto cambia l'area di un segmento di spessore zero.

> [!question]- Prova: $\int_0^3 \lfloor x\rfloor\,dx$ (parte intera)? Si può calcolare con la primitiva?
> No, la funzione ha salti in $1$ e $2$: si spezza. $\int_0^1 0 + \int_1^2 1 + \int_2^3 2 = 3$.

## Esercizi tipo esame

In una pagina a parte, per ogni metodo: [Integrazione di funzioni trigonometriche e irrazionali (esercizi)](/uni/analisi-1/integrazione-di-funzioni-trigonometriche-e-irrazionali-esercizi/).

## Errori tipici

- Usare $t = \tan\frac x2$ quando basta una sostituzione semplice (per esempio $\int \frac{\cos x}{3 + \sin x}\,dx$ si fa con $t = \sin x$): i calcoli diventano molto più lunghi.
- Scambiare le sostituzioni: $\sqrt{x^2 - a^2}$ vuole $x = a\cosh t$, non $\sinh t$; con $a\sinh t$ la radice non sparisce.
- Dimenticare il fattore $\frac12$ nell'integrale di $\cos^n 2x$: la derivata di $2x$ è $2$.
- Nell'integrale definito con una radice, tenere gli estremi di $x$ dopo la sostituzione: vanno ricalcolati in $t$ (o si torna a $x$ prima di valutare).
- Scrivere $\sqrt{\cos^2 t} = \cos t$ dove $\cos t < 0$: il segno giusto dipende da dove varia $t$.
- Usare $t = \tan\frac x2$ attraverso $x = \pi + 2k\pi$ senza raccordare le primitive: sul punto la sostituzione non vale.
- Applicare l'additività a una funzione che ha una discontinuità infinita (non a salto): per esempio $e^{-1/x}$ su $[-1, 0]$ non è integrabile.

## Domande

- Con quale sostituzione si integra $\int f(\sin x)\cos x\,dx$? E $\int f(\cos x)\sin x\,dx$? Da dove viene il segno meno?

- Per $\int \sin^n x\cos^m x\,dx$, come cambia il metodo se un esponente è dispari o se sono entrambi pari?

- Scrivi le due formule di abbassamento del grado e da quale identità nascono.

- Quanto vale $\int_0^{k\pi/2}\sin^2 x\,dx$ e perché lo stesso numero vale per $\cos^2$?

- Quando si usano le formule di prostaferesi, e quali integrali su $[0, 2\pi]$ sono nulli?

- Scrivi la sostituzione $t = \tan\frac x2$ con le formule per $\sin x$, $\cos x$, $dx$. Su che intervalli vale?

- Quale sostituzione per ognuna delle radici $\sqrt{a^2 - x^2}$, $\sqrt{a^2 + x^2}$, $\sqrt{x^2 - a^2}$, e quale identità la giustifica?

- Come si sceglie $n$ nella sostituzione $x = t^n$ per un integrale con $\sqrt x$ e $\sqrt[3]x$? Quanto vale $dx$?

- Che ipotesi servono perché una funzione con salti sia integrabile? Cambia qualcosa se si modifica il valore in un punto?

- Perché $e^{-1/x}$ è integrabile su $[0, 1]$ ma non su $[-1, 0]$?
