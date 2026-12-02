---
title: Integrazione di funzioni trigonometriche e irrazionali (esercizi)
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

Esercizi di [Integrazione di funzioni trigonometriche e irrazionali](/uni/analisi-1/integrazione-di-funzioni-trigonometriche-e-irrazionali/), presi dagli elenchi del libro (p. 284, p. 287-289). Il libro dà il testo e non i procedimenti: le soluzioni sono svolte qui, ogni primitiva è verificata per derivazione e ogni integrale definito numericamente. Testo in chiaro, soluzione chiusa: prima provaci da solo. Dove il numero cerchiato del libro è poco leggibile si cita la pagina.

## Crocette (stile parte 1)

**C1.** $\int_0^\pi \sin^2 x\,dx$ vale:

- a) $\frac\pi2$
- b) $\pi$
- c) $\frac\pi4$
- d) $0$

> [!example]- Soluzione
> **a**. Con $\pi = 2\cdot\frac\pi2$ si ha $k = 2$ e $\frac{k\pi}{4} = \frac\pi2$. Con le primitive: $\left[\frac x2 - \frac{\sin 2x}{4}\right]_0^\pi = \frac\pi2$. La b) è il valore su $[0, 2\pi]$.

**C2.** Per calcolare $\int \frac{\sqrt{x^2 - 4}}{x}\,dx$ si usa la sostituzione:

- a) $x = 2\sin t$
- b) $x = 2\sinh t$
- c) $x = 2\cosh t$
- d) $x = t^2$

> [!example]- Soluzione
> **c**. La radice è del tipo $\sqrt{x^2 - a^2}$ con $a = 2$: $x = 2\cosh t$ dà $\sqrt{4\cosh^2 t - 4} = 2\sinh t$. La a) serve per $\sqrt{4 - x^2}$, la b) per $\sqrt{x^2 + 4}$.

**C3.** La funzione $e^{-1/x}$ è integrabile su:

- a) $[-1, 1]$
- b) $[-1, 0]$
- c) $[0, 1]$
- d) nessuno dei tre

> [!example]- Soluzione
> **c**. Per $x \to 0^+$ tende a $0$ e si prolunga con continuità. Per $x \to 0^-$ tende a $+\infty$: non è limitata, quindi non è integrabile su $[-1, 0]$ e nemmeno su $[-1, 1]$.

## Esercizi

**E1 (libro, es. 42, p. 284).** $\int \sin^3 x\,dx$. Tipo: esponente dispari.

> [!tip]- Indizio
> $\sin^3 x = \sin x\,(1 - \cos^2 x)$, poi $t = \cos x$.

> [!example]- Soluzione
> $\int \sin x\,(1 - \cos^2 x)\,dx$, con $t = \cos x$, $dt = -\sin x\,dx$: $-\int (1 - t^2)\,dt = -t + \frac{t^3}{3}$.
> $$
> \int \sin^3 x\,dx = -\cos x + \frac{\cos^3 x}{3} + c.
> $$

**E2 (libro, es. 43, p. 284).** $\int \sin^4 x\,dx$. Tipo: esponente pari, abbassamento due volte.

> [!example]- Soluzione
> $\sin^4 x = \left(\frac{1 - \cos 2x}{2}\right)^2 = \frac14\left(1 - 2\cos 2x + \cos^2 2x\right)$ e $\cos^2 2x = \frac{1 + \cos 4x}{2}$. Quindi $\sin^4 x = \frac14\left(\frac32 - 2\cos 2x + \frac{\cos 4x}{2}\right) = \frac38 - \frac{\cos 2x}{2} + \frac{\cos 4x}{8}$.
> $$
> \int \sin^4 x\,dx = \frac{3x}{8} - \frac{\sin 2x}{4} + \frac{\sin 4x}{32} + c.
> $$

**E3 (libro, es. 45, p. 284).** $\int_0^{\pi/8}\sin^2 x\,\cos^2 x\,dx$. Tipo: definito, esponenti pari.

> [!tip]- Indizio
> $\sin x\cos x = \frac12\sin 2x$.

> [!example]- Soluzione
> $\sin^2 x\cos^2 x = \frac14\sin^2 2x = \frac18(1 - \cos 4x)$. Una primitiva è $\frac18\left(x - \frac{\sin 4x}{4}\right)$. In $\frac\pi8$: $\frac18\left(\frac\pi8 - \frac14\right)$; in $0$: $0$.
> $$
> \frac{\pi}{64} - \frac1{32} \approx 0{,}0178.
> $$

**E4 (libro, es. 44, p. 284).** $\int \sin^2 x\,\sin 2x\,dx$. Tipo: si riconduce a $f(\sin)\cos$.

> [!example]- Soluzione
> $\sin 2x = 2\sin x\cos x$, quindi l'integranda è $2\sin^3 x\cos x$, del tipo $f(\sin x)\cos x$. Con $t = \sin x$: $2\int t^3\,dt = \frac{t^4}{2}$.
> $$
> \int \sin^2 x\sin 2x\,dx = \frac{\sin^4 x}{2} + c.
> $$

**E5 (libro, es. 46, p. 284).** $\int \sin 2x\cos 3x\,dx$. Tipo: prostaferesi.

> [!example]- Soluzione
> $\sin 2x\cos 3x = \frac12\left[\sin 5x + \sin(-x)\right] = \frac12(\sin 5x - \sin x)$. Si integra termine a termine.
> $$
> \int \sin 2x\cos 3x\,dx = -\frac{\cos 5x}{10} + \frac{\cos x}{2} + c.
> $$

**E6 (libro, p. 284, integrale con $2 + \sin x$).** $\int_0^{\pi/2}\frac{\sin x + 2\cos x}{2 + \sin x}\,dx$. Tipo: razionale di $\sin$, $\cos$, parte con $\tan\frac x2$.

> [!tip]- Indizio
> Spezza: $\frac{\sin x}{2 + \sin x} = 1 - \frac{2}{2 + \sin x}$, e $\frac{2\cos x}{2 + \sin x}$ è del tipo $f(\sin x)\cos x$.

> [!example]- Soluzione
> $\int_0^{\pi/2} 1\,dx = \frac\pi2$. Il termine $\int \frac{2\cos x}{2 + \sin x}\,dx = 2\log(2 + \sin x)$ vale $2\log 3 - 2\log 2 = 2\log\frac32$ sull'intervallo. Resta $-2\int_0^{\pi/2}\frac{dx}{2 + \sin x}$: con $t = \tan\frac x2$, $x \in [0, \frac\pi2]$ dà $t \in [0, 1]$ e $\int\frac{2\,dt/(1 + t^2)}{2 + \frac{2t}{1 + t^2}} = \int\frac{dt}{t^2 + t + 1} = \frac{2}{\sqrt3}\arctan\frac{2t + 1}{\sqrt3}$. Tra $0$ e $1$: $\frac{2}{\sqrt3}\left(\frac\pi3 - \frac\pi6\right) = \frac{\pi}{3\sqrt3}$. Il pezzo vale quindi $-\frac{2\pi}{3\sqrt3}$.
> $$
> \frac\pi2 - \frac{2\pi}{3\sqrt3} + 2\log\frac32 \approx 1{,}1725.
> $$

**E7 (libro, es. 47, p. 287).** $\int \frac{x^3}{\sqrt{2 - x^2}}\,dx$. Tipo: $\sqrt{a^2 - x^2}$.

> [!tip]- Indizio
> Con $u = 2 - x^2$ si fa prima che con $x = \sqrt2\sin t$: $x^3\,dx = x^2\cdot x\,dx$ e $x\,dx = -\frac{du}{2}$.

> [!example]- Soluzione
> $x^2 = 2 - u$, quindi $\int \frac{x^2\cdot x\,dx}{\sqrt u} = -\frac12\int\frac{2 - u}{\sqrt u}\,du = -\frac12\left(4\sqrt u - \frac23u^{3/2}\right)$. Con $u = 2 - x^2$:
> $$
> \int \frac{x^3}{\sqrt{2 - x^2}}\,dx = -\frac{(x^2 + 4)\sqrt{2 - x^2}}{3} + c.
> $$
> Con la sostituzione del libro $x = \sqrt2\sin t$ si arriva allo stesso risultato passando da $\int 2\sqrt2\sin^3 t\,dt$ (esponente dispari).

**E8 (libro, es. 48, p. 287).** $\int_0^1\frac{x^2}{\sqrt{1 + x^2}}\,dx$. Tipo: $\sqrt{a^2 + x^2}$, definito.

> [!tip]- Indizio
> $x = \sinh t$, $dx = \cosh t\,dt$, $\sqrt{1 + x^2} = \cosh t$: resta $\int\sinh^2 t\,dt$.

> [!example]- Soluzione
> $\sinh^2 t = \frac{\cosh 2t - 1}{2}$, quindi una primitiva è $\frac{\sinh 2t}{4} - \frac t2 = \frac{\sinh t\cosh t}{2} - \frac t2$. Con $\sinh t = x$, $\cosh t = \sqrt{1 + x^2}$, $t = \sinh^{-1}x$: $\frac{x\sqrt{1 + x^2} - \sinh^{-1}x}{2}$. In $1$: $\frac{\sqrt2 - \sinh^{-1}1}{2}$; in $0$: $0$. Con $\sinh^{-1}1 = \log(1 + \sqrt2)$:
> $$
> \frac{\sqrt2 - \log(1 + \sqrt2)}{2} \approx 0{,}2664.
> $$

**E9 (libro, es. 49, p. 288).** $\int \frac{\sqrt{3 + x^2}}{x^2}\,dx$. Tipo: $\sqrt{a^2 + x^2}$ con $x^2$ al denominatore, indefinito.

> [!tip]- Indizio
> Per parti con $u = \sqrt{3 + x^2}$ e $dv = \frac{dx}{x^2}$: resta $\int\frac{dx}{\sqrt{3 + x^2}}$, che è un $\sinh^{-1}$.

> [!example]- Soluzione
> Per parti: $-\frac{\sqrt{3 + x^2}}{x} + \int\frac{1}{x}\cdot\frac{x}{\sqrt{3 + x^2}}\,dx = -\frac{\sqrt{3 + x^2}}{x} + \int\frac{dx}{\sqrt{3 + x^2}}$. L'ultimo con $x = \sqrt3\sinh t$ vale $t = \sinh^{-1}\frac{x}{\sqrt3}$.
> $$
> \int\frac{\sqrt{3 + x^2}}{x^2}\,dx = -\frac{\sqrt{3 + x^2}}{x} + \sinh^{-1}\frac{x}{\sqrt3} + c.
> $$

**E10 (libro, es. 51, p. 288).** $\int\frac{x^2}{\sqrt{x^2 - 1}}\,dx$, per $x > 1$. Tipo: $\sqrt{x^2 - a^2}$.

> [!example]- Soluzione
> $x = \cosh t$, $dx = \sinh t\,dt$, $\sqrt{x^2 - 1} = \sinh t$ (con $t > 0$): resta $\int\cosh^2 t\,dt = \frac t2 + \frac{\sinh t\cosh t}{2}$. Con $\cosh t = x$, $\sinh t = \sqrt{x^2 - 1}$, $t = \cosh^{-1}x$:
> $$
> \int\frac{x^2}{\sqrt{x^2 - 1}}\,dx = \frac12\left(x\sqrt{x^2 - 1} + \cosh^{-1}x\right) + c.
> $$

**E11 (libro, es. 52, p. 288).** $\int_{\sqrt2}^2\frac{\sqrt{x^2 - 2}}{x}\,dx$. Tipo: $\sqrt{x^2 - a^2}$, definito.

> [!example]- Soluzione
> **Il libro scrive l'estremo inferiore $1$, che non è nel dominio** ($x^2 - 2 < 0$ per $x < \sqrt2$): è un refuso. Qui si prende $[\sqrt2, 2]$. Con $u = \sqrt{x^2 - 2}$, $u^2 = x^2 - 2$, $u\,du = x\,dx$: $\frac{\sqrt{x^2 - 2}}{x}\,dx = \frac{u^2}{u^2 + 2}\,du = \left(1 - \frac{2}{u^2 + 2}\right)du$, con $u$ da $0$ a $\sqrt2$. Una primitiva è $u - \sqrt2\arctan\frac{u}{\sqrt2}$, che in $\sqrt2$ vale $\sqrt2 - \sqrt2\cdot\frac\pi4$ e in $0$ vale $0$.
> $$
> \sqrt2 - \frac{\sqrt2\,\pi}{4} \approx 0{,}3035.
> $$

**E12 (libro, es. 50, p. 288).** $\int_2^3\frac{\sqrt{x^2 - 2}}{x^2}\,dx$. Tipo: $\sqrt{x^2 - a^2}$ con $x^2$ al denominatore.

> [!tip]- Indizio
> Per parti come in E9, con $\int\frac{dx}{\sqrt{x^2 - 2}} = \log\left(x + \sqrt{x^2 - 2}\right)$.

> [!example]- Soluzione
> Una primitiva è $-\frac{\sqrt{x^2 - 2}}{x} + \log\left(x + \sqrt{x^2 - 2}\right)$. In $3$: $-\frac{\sqrt7}{3} + \log(3 + \sqrt7)$; in $2$: $-\frac{\sqrt2}{2} + \log(2 + \sqrt2)$.
> $$
> \log\frac{3 + \sqrt7}{2 + \sqrt2} - \frac{\sqrt7}{3} + \frac{\sqrt2}{2} \approx 0{,}3281.
> $$

**E13 (libro, es. 55, p. 288).** $\int_0^1(1 - x^2)^{3/2}\,dx$. Tipo: potenza semintera di $\sqrt{a^2 - x^2}$.

> [!example]- Soluzione
> $x = \sin t$, $t \in [0, \frac\pi2]$, $(1 - x^2)^{3/2} = \cos^3 t$ e $dx = \cos t\,dt$: $\int_0^{\pi/2}\cos^4 t\,dt$. Si abbassa: $\cos^4 t = \frac38 + \frac{\cos 2t}{2} + \frac{\cos 4t}{8}$. Una primitiva è $\frac{3t}{8} + \frac{\sin 2t}{4} + \frac{\sin 4t}{32}$, che in $\frac\pi2$ vale $\frac{3\pi}{16}$ (i seni si annullano) e in $0$ vale $0$.
> $$
> \frac{3\pi}{16} \approx 0{,}5890.
> $$

**E14 (libro, es. 54, p. 288).** $\int\frac{\sqrt x + \sqrt[3]x + 1}{\sqrt[4]x}\,dx$. Tipo: potenze frazionarie.

> [!tip]- Indizio
> Qui basta dividere termine a termine: $x^{1/2 - 1/4}$, $x^{1/3 - 1/4}$, $x^{-1/4}$. La sostituzione $x = t^{12}$ funziona ma non serve.

> [!example]- Soluzione
> L'integranda è $x^{1/4} + x^{1/12} + x^{-1/4}$ (esponenti: $\frac12 - \frac14$, $\frac13 - \frac14$, $-\frac14$). Per la primitiva della potenza:
> $$
> \int \dots\,dx = \frac45x^{5/4} + \frac{12}{13}x^{13/12} + \frac43x^{3/4} + c.
> $$

**E15 (libro, es. 53, p. 288).** $\int\frac{1 - x}{\sqrt{1 + x}}\,dx$. Tipo: radice di un polinomio di primo grado.

> [!example]- Soluzione
> $u = 1 + x$, $1 - x = 2 - u$: $\int\frac{2 - u}{\sqrt u}\,du = 4\sqrt u - \frac23u^{3/2}$.
> $$
> \int\frac{1 - x}{\sqrt{1 + x}}\,dx = 4\sqrt{1 + x} - \frac23(1 + x)^{3/2} + c.
> $$

**E16 (libro, §5.6, p. 287).** Calcola $\int_{-1}^2\frac{x}{\vert x\vert}\,dx$ e $\int_{-2}^3\arctan\frac1x\,dx$. Tipo: funzione discontinua a salto.

> [!tip]- Indizio
> Spezza in $0$. Per il secondo, per parti: $\int\arctan\frac1x\,dx = x\arctan\frac1x + \frac12\log(1 + x^2)$ su ciascun pezzo.

> [!example]- Soluzione
> Primo: $\int_{-1}^0(-1)\,dx + \int_0^2 1\,dx = 1$.
> Secondo: la funzione è limitata ($\vert\arctan\vert\le\frac\pi2$) con un salto in $0$ (limiti $\pm\frac\pi2$), quindi integrabile. Con $F(x) = x\arctan\frac1x + \frac12\log(1 + x^2)$ (verificata derivando, per $x \ne 0$) e $F$ continua anche in $0$ con $F(0) = 0$:
> $\int_{-2}^0 = F(0) - F(-2) = -\left(-2\arctan\left(-\frac12\right) + \frac12\log5\right)$, cioè $-2\arctan\frac12 - \frac12\log5$;
> $\int_0^3 = F(3) - F(0) = 3\arctan\frac13 + \frac12\log10$. Somma:
> $$
> 3\arctan\frac13 - 2\arctan\frac12 + \frac12\log2 \approx 0{,}3845.
> $$

**E17 (libro, §5.5, esempio 5.29, p. 286).** $\int\frac{dx}{\sqrt x\,(2\sqrt[3]x + 3)}$. Tipo: potenze frazionarie con denominatore non banale; è l'esempio svolto nella nota e si può rifare senza guardarlo.

> [!example]- Soluzione
> $x = t^6$: $\int\frac{6t^2}{2t^2 + 3}\,dt = 3t - \frac{9}{\sqrt6}\arctan\left(\sqrt{\tfrac23}\,t\right)$.
> $$
> 3x^{1/6} - \frac{3\sqrt6}{2}\arctan\left(\sqrt{\tfrac23}\,x^{1/6}\right) + c.
> $$
