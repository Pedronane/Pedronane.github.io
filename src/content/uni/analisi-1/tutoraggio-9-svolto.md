---
title: Tutoraggio 9 svolto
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

Il tutoraggio "Calcolo di integrali" (Barbon, Favari, Bellomo: <span class="src">Tutoraggio 9 integrali</span>), svolto per intero. La teoria sta in [Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/); per l'esercizio 5 serve anche [Formula di Taylor](/uni/analisi-1/formula-di-taylor/). Argomento di [Analisi Matematica 1](/uni/analisi-1/).

Il file su Moodle si chiama "IX tutoraggio: Calcolo di integrali", ma il titolo scritto dentro il PDF è "VII tutoraggio": qui lo chiamo IX tutoraggio, come Moodle. Il foglio non ha soluzioni.

Testo in chiaro, soluzione chiusa: prima provaci. Ogni primitiva è stata derivata di nuovo con sympy e ogni integrale definito confrontato con il calcolo numerico. Nel foglio $\log$ è il logaritmo naturale e $\log^2 x$ è $(\log x)^2$.

## Cosa serve

- **Primitive immediate**: $\int f'(g(x))\,g'(x)\,dx = f(g(x)) + c$ ([Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/)). Si riconosce $g'$ accanto a una funzione di $g$.
- **Sostituzione**: $u = g(x)$, $du = g'(x)\,dx$. Negli integrali definiti si cambiano anche gli estremi.
- **Per parti**: $\int f g'\,dx = fg - \int f' g\,dx$. Si sceglie $f$ che si semplifica derivando ($\log$, $\arctan$, potenze).
- **Fratti semplici**: $\frac{P}{Q}$ con $\deg P \geq \deg Q$ si divide prima. Poi $Q$ con radici reali distinte si scompone in $\frac{A}{x - a} + \frac{B}{x - b}$; con $\Delta < 0$ si completa il quadrato e esce un $\arctan$.
- **Simmetria**: su $[-a, a]$ una funzione dispari ha integrale $0$.
- **Teorema fondamentale**: se $f$ è continua, $F(x) = \int_0^x f$ è derivabile e $F'(x) = f(x)$.

## Esercizio 1: integrali indefiniti

Calcolare i seguenti integrali indefiniti. (<span class="src">p. 1</span>, <span class="src">p. 2</span>)

**1.1** $\displaystyle\int \sqrt[3]{2x + 1}\,dx$

> [!tip]- Indizio
> Manca solo il fattore $2$, che è la derivata di $2x + 1$.

> [!example]- Soluzione
> Con $u = 2x + 1$, $du = 2\,dx$:
> $$
> \int (2x + 1)^{1/3}\,dx = \frac12\int u^{1/3}\,du = \frac12 \cdot \frac34\,u^{4/3} + c = \frac38\,(2x + 1)^{4/3} + c.
> $$

**1.2** $\displaystyle\int \frac{3 - 4x}{1 + x^2}\,dx$

> [!tip]- Indizio
> Spezza in due: un pezzo è la derivata di $\arctan$, l'altro ha $2x$ al numeratore.

> [!example]- Soluzione
> $$
> \int \frac{3 - 4x}{1 + x^2}\,dx = 3\int \frac{dx}{1 + x^2} - 2\int \frac{2x}{1 + x^2}\,dx = 3\arctan x - 2\log(1 + x^2) + c.
> $$
> Il secondo pezzo è del tipo $\int \frac{g'}{g} = \log\vert g\vert$ con $g = 1 + x^2 > 0$.

**1.3** $\displaystyle\int \frac{1 - \sin x}{x + \cos x}\,dx$

> [!tip]- Indizio
> Che cosa è $D[x + \cos x]$?

> [!example]- Soluzione
> $D[x + \cos x] = 1 - \sin x$: il numeratore è la derivata del denominatore.
> $$
> \int \frac{1 - \sin x}{x + \cos x}\,dx = \log\vert x + \cos x\vert + c
> $$
> su ciascun intervallo dove $x + \cos x \neq 0$. Poiché la derivata $1 - \sin x \geq 0$, $x + \cos x$ è crescente e si annulla in un solo punto.

**1.4** $\displaystyle\int x^2(3 + x^3)^{-1/5}\,dx$

> [!tip]- Indizio
> $D[3 + x^3] = 3x^2$.

> [!example]- Soluzione
> Con $u = 3 + x^3$, $du = 3x^2\,dx$:
> $$
> \frac13\int u^{-1/5}\,du = \frac13 \cdot \frac54\,u^{4/5} + c = \frac{5}{12}\,(3 + x^3)^{4/5} + c.
> $$

**1.5** $\displaystyle\int \frac{-1}{x\sqrt{1 - \log^2 x}}\,dx$

> [!tip]- Indizio
> $D[\log x] = \frac1x$ e riconosci la derivata di $\arcsin$.

> [!example]- Soluzione
> Dominio: $x > 0$ e $\vert\log x\vert < 1$, cioè $x \in \left(\frac1e, e\right)$. Con $u = \log x$, $du = \frac{dx}{x}$:
> $$
> -\int \frac{du}{\sqrt{1 - u^2}} = -\arcsin u + c = -\arcsin(\log x) + c.
> $$
> Si può scrivere anche $\arccos(\log x) + c'$, perché $\arcsin + \arccos = \frac\pi2$ è costante.

**1.6** $\displaystyle\int 4x\,e^{-x^2}\,dx$

> [!tip]- Indizio
> $D[-x^2] = -2x$.

> [!example]- Soluzione
> Con $u = -x^2$, $du = -2x\,dx$, quindi $4x\,dx = -2\,du$:
> $$
> -2\int e^u\,du = -2e^{-x^2} + c.
> $$

**1.7** $\displaystyle\int (\cos x)^{1/3}\sin x\,dx$

> [!tip]- Indizio
> $D[\cos x] = -\sin x$.

> [!example]- Soluzione
> Con $u = \cos x$, $du = -\sin x\,dx$ (definita dove $\cos x \geq 0$):
> $$
> -\int u^{1/3}\,du = -\frac34\,u^{4/3} + c = -\frac34\,(\cos x)^{4/3} + c.
> $$

**1.8** $\displaystyle\int \frac{1}{\tan(2x)}\,dx$

> [!tip]- Indizio
> $\frac{1}{\tan} = \frac{\cos}{\sin}$.

> [!example]- Soluzione
> $\frac{1}{\tan 2x} = \frac{\cos 2x}{\sin 2x}$, e $D[\sin 2x] = 2\cos 2x$:
> $$
> \int \frac{\cos 2x}{\sin 2x}\,dx = \frac12\log\vert\sin 2x\vert + c.
> $$

**1.9** $\displaystyle\int \frac{1}{3x^2 + 2}\,dx$

> [!tip]- Indizio
> Porta il denominatore nella forma $2\left(1 + \square^2\right)$.

> [!example]- Soluzione
> $3x^2 + 2 = 2\left(1 + \frac32x^2\right)$. Con $u = \sqrt{\frac32}\,x$, $dx = \sqrt{\frac23}\,du$:
> $$
> \int \frac{dx}{3x^2 + 2} = \frac12\sqrt{\frac23}\int\frac{du}{1 + u^2} = \frac{1}{\sqrt6}\arctan\left(\sqrt{\tfrac32}\,x\right) + c.
> $$
> Infatti $\frac12\sqrt{\frac23} = \frac{1}{\sqrt6}$.

**1.10** $\displaystyle\int x^3\log^2 x\,dx$

> [!tip]- Indizio
> Per parti due volte, derivando la potenza di $\log$.

> [!example]- Soluzione
> Prima volta: $f = \log^2 x$, $g' = x^3$, quindi $f' = \frac{2\log x}{x}$, $g = \frac{x^4}{4}$:
> $$
> \int x^3\log^2 x\,dx = \frac{x^4}{4}\log^2 x - \frac12\int x^3\log x\,dx.
> $$
> Seconda volta: $f = \log x$, $g' = x^3$:
> $$
> \int x^3\log x\,dx = \frac{x^4}{4}\log x - \int\frac{x^3}{4}\,dx = \frac{x^4}{4}\log x - \frac{x^4}{16}.
> $$
> Insieme:
> $$
> \int x^3\log^2 x\,dx = \frac{x^4}{4}\log^2 x - \frac{x^4}{8}\log x + \frac{x^4}{32} + c, \qquad x > 0.
> $$

**1.11** $\displaystyle\int x^3\sqrt{2 - x^2}\,dx$

> [!tip]- Indizio
> Scrivi $x^3 = x^2 \cdot x$ e poni $t = 2 - x^2$.

> [!example]- Soluzione
> Con $t = 2 - x^2$: $x^2 = 2 - t$ e $x\,dx = -\frac{dt}{2}$.
> $$
> \int x^2\sqrt{2 - x^2}\,x\,dx = -\frac12\int(2 - t)\sqrt t\,dt = -\frac12\left(\frac43\,t^{3/2} - \frac25\,t^{5/2}\right) + c.
> $$
> $$
> = -\frac23\,(2 - x^2)^{3/2} + \frac15\,(2 - x^2)^{5/2} + c.
> $$

**1.12** $\displaystyle\int \frac{x}{\cos^2 x}\,dx$

> [!tip]- Indizio
> $\frac{1}{\cos^2 x} = D[\tan x]$: per parti con $f = x$.

> [!example]- Soluzione
> $f = x$, $g' = \frac{1}{\cos^2 x}$, quindi $f' = 1$, $g = \tan x$:
> $$
> \int \frac{x}{\cos^2 x}\,dx = x\tan x - \int\tan x\,dx = x\tan x + \log\vert\cos x\vert + c.
> $$
> L'ultimo passo: $\int\tan x\,dx = -\int\frac{-\sin x}{\cos x}\,dx = -\log\vert\cos x\vert$.

**1.13** $\displaystyle\int x^2e^x\,dx$

> [!tip]- Indizio
> Per parti due volte: ogni volta scende il grado della potenza.

> [!example]- Soluzione
> $f = x^2$, $g' = e^x$:
> $$
> \int x^2e^x\,dx = x^2e^x - 2\int xe^x\,dx.
> $$
> $f = x$, $g' = e^x$: $\int xe^x\,dx = xe^x - e^x$. Quindi
> $$
> \int x^2e^x\,dx = e^x\left(x^2 - 2x + 2\right) + c.
> $$

**1.14** $\displaystyle\int 3x\arctan x\,dx$

> [!tip]- Indizio
> Per parti con $f = \arctan x$, $g' = x$. Poi $\frac{x^2}{1 + x^2} = 1 - \frac{1}{1 + x^2}$.

> [!example]- Soluzione
> $\int x\arctan x\,dx$ con $f = \arctan x$, $g' = x$, $f' = \frac{1}{1 + x^2}$, $g = \frac{x^2}{2}$:
> $$
> \int x\arctan x\,dx = \frac{x^2}{2}\arctan x - \frac12\int\frac{x^2}{1 + x^2}\,dx = \frac{x^2}{2}\arctan x - \frac12\left(x - \arctan x\right).
> $$
> Raccolgo $\arctan x$ e moltiplico per $3$:
> $$
> \int 3x\arctan x\,dx = \frac32\left[(x^2 + 1)\arctan x - x\right] + c.
> $$

**1.15** $\displaystyle\int x\cos^2x\,dx$

> [!tip]- Indizio
> $\cos^2 x = \frac{1 + \cos 2x}{2}$, poi per parti sul pezzo con $\cos 2x$.

> [!example]- Soluzione
> $$
> \int x\cos^2x\,dx = \frac12\int x\,dx + \frac12\int x\cos 2x\,dx.
> $$
> Per parti, $f = x$, $g' = \cos 2x$, $g = \frac{\sin 2x}{2}$:
> $$
> \int x\cos 2x\,dx = \frac{x\sin 2x}{2} - \int\frac{\sin 2x}{2}\,dx = \frac{x\sin 2x}{2} + \frac{\cos 2x}{4}.
> $$
> $$
> \int x\cos^2x\,dx = \frac{x^2}{4} + \frac{x\sin 2x}{4} + \frac{\cos 2x}{8} + c.
> $$

**1.16** $\displaystyle\int \cos\left(\sqrt x\right)dx$

> [!tip]- Indizio
> Prima $t = \sqrt x$, poi per parti.

> [!example]- Soluzione
> Con $t = \sqrt x$, $x = t^2$, $dx = 2t\,dt$ (per $x > 0$):
> $$
> \int\cos\left(\sqrt x\right)dx = 2\int t\cos t\,dt = 2\left(t\sin t - \int\sin t\,dt\right) = 2\left(t\sin t + \cos t\right).
> $$
> $$
> \int\cos\left(\sqrt x\right)dx = 2\sqrt x\sin\sqrt x + 2\cos\sqrt x + c.
> $$

**1.17** $\displaystyle\int \frac{\log(\log x)}{x}\,dx$

> [!tip]- Indizio
> $u = \log x$, poi l'integrale di $\log$.

> [!example]- Soluzione
> Dominio $x > 1$. Con $u = \log x$, $du = \frac{dx}{x}$:
> $$
> \int\log u\,du = u\log u - u
> $$
> (per parti con $f = \log u$, $g' = 1$). Quindi
> $$
> \int\frac{\log(\log x)}{x}\,dx = \log x\cdot\log(\log x) - \log x + c.
> $$

**1.18** $\displaystyle\int \frac{1}{e^x\left(3e^{-2x} + 2\right)}\,dx$

> [!tip]- Indizio
> Sviluppa il denominatore, poi moltiplica sopra e sotto per $e^x$.

> [!example]- Soluzione
> $e^x(3e^{-2x} + 2) = 3e^{-x} + 2e^x$. Moltiplico sopra e sotto per $e^x$:
> $$
> \frac{1}{3e^{-x} + 2e^x} = \frac{e^x}{3 + 2e^{2x}}.
> $$
> Con $t = e^x$, $dt = e^x\,dx$:
> $$
> \int\frac{dt}{3 + 2t^2} = \frac13\int\frac{dt}{1 + \frac23t^2} = \frac13\sqrt{\frac32}\arctan\left(\sqrt{\tfrac23}\,t\right) = \frac{1}{\sqrt6}\arctan\left(\sqrt{\tfrac23}\,t\right).
> $$
> $$
> \int\frac{dx}{e^x(3e^{-2x} + 2)} = \frac{1}{\sqrt6}\arctan\left(\sqrt{\tfrac23}\,e^x\right) + c.
> $$

**1.19** $\displaystyle\int \frac{2x + 1}{x^2 - 6x + 8}\,dx$

> [!tip]- Indizio
> $x^2 - 6x + 8 = (x - 2)(x - 4)$: fratti semplici.

> [!example]- Soluzione
> $$
> \frac{2x + 1}{(x - 2)(x - 4)} = \frac{A}{x - 2} + \frac{B}{x - 4}.
> $$
> Coprendo ciascun fattore: $A = \frac{2\cdot2 + 1}{2 - 4} = -\frac52$ e $B = \frac{2\cdot4 + 1}{4 - 2} = \frac92$. Controllo: $A + B = 2$ e $-4A - 2B = 10 - 9 = 1$, che sono i coefficienti di $2x + 1$.
> $$
> \int\frac{2x + 1}{x^2 - 6x + 8}\,dx = -\frac52\log\vert x - 2\vert + \frac92\log\vert x - 4\vert + c.
> $$

**1.20** $\displaystyle\int \frac{x^2}{x^2 - 3x - 4}\,dx$

> [!tip]- Indizio
> Numeratore e denominatore hanno lo stesso grado: dividi prima.

> [!example]- Soluzione
> $x^2 = (x^2 - 3x - 4) + (3x + 4)$, quindi
> $$
> \frac{x^2}{x^2 - 3x - 4} = 1 + \frac{3x + 4}{(x - 4)(x + 1)}, \qquad \frac{3x + 4}{(x - 4)(x + 1)} = \frac{A}{x - 4} + \frac{B}{x + 1}.
> $$
> $A = \frac{3\cdot4 + 4}{4 + 1} = \frac{16}{5}$, $B = \frac{3\cdot(-1) + 4}{-1 - 4} = -\frac15$.
> $$
> \int\frac{x^2}{x^2 - 3x - 4}\,dx = x + \frac{16}{5}\log\vert x - 4\vert - \frac15\log\vert x + 1\vert + c.
> $$

**1.21** $\displaystyle\int \frac{x^3 - 2x^2 - x + 3}{x^2 + x + 1}\,dx$

> [!tip]- Indizio
> Divisione fra polinomi. Il resto $x + 6$ si spezza in derivata del denominatore più una costante. Il denominatore ha $\Delta < 0$.

> [!example]- Soluzione
> Divisione: $x^3 - 2x^2 - x + 3 = (x - 3)(x^2 + x + 1) + (x + 6)$. Infatti $(x - 3)(x^2 + x + 1) = x^3 - 2x^2 - 2x - 3$, e per tornare a $-x + 3$ serve $x + 6$.
> $$
> \int\frac{x^3 - 2x^2 - x + 3}{x^2 + x + 1}\,dx = \int(x - 3)\,dx + \int\frac{x + 6}{x^2 + x + 1}\,dx.
> $$
> $D[x^2 + x + 1] = 2x + 1$, e $x + 6 = \frac12(2x + 1) + \frac{11}{2}$:
> $$
> \int\frac{x + 6}{x^2 + x + 1}\,dx = \frac12\log(x^2 + x + 1) + \frac{11}{2}\int\frac{dx}{x^2 + x + 1}.
> $$
> Completo il quadrato: $x^2 + x + 1 = \left(x + \frac12\right)^2 + \frac34 = \frac34\left[1 + \left(\frac{2x + 1}{\sqrt3}\right)^2\right]$. Con $u = \frac{2x + 1}{\sqrt3}$, $dx = \frac{\sqrt3}{2}\,du$:
> $$
> \int\frac{dx}{x^2 + x + 1} = \frac43\cdot\frac{\sqrt3}{2}\arctan u = \frac{2}{\sqrt3}\arctan\frac{2x + 1}{\sqrt3}.
> $$
> $$
> \int\frac{x^3 - 2x^2 - x + 3}{x^2 + x + 1}\,dx = \frac{x^2}{2} - 3x + \frac12\log(x^2 + x + 1) + \frac{11}{\sqrt3}\arctan\frac{2x + 1}{\sqrt3} + c.
> $$

## Esercizio 2: integrali definiti

Calcolare i seguenti integrali definiti. (<span class="src">p. 2</span>, <span class="src">p. 3</span>)

**2.1** $\displaystyle\int_1^2\frac{\log(1 + 2x)}{x^2}\,dx$

> [!tip]- Indizio
> Per parti con $f = \log(1 + 2x)$, $g' = \frac{1}{x^2}$. Poi fratti semplici.

> [!example]- Soluzione
> $f' = \frac{2}{1 + 2x}$, $g = -\frac1x$:
> $$
> \int\frac{\log(1 + 2x)}{x^2}\,dx = -\frac{\log(1 + 2x)}{x} + \int\frac{2}{x(1 + 2x)}\,dx.
> $$
> $\frac{2}{x(1 + 2x)} = \frac2x - \frac{4}{1 + 2x}$, con primitiva $2\log x - 2\log(1 + 2x)$. Una primitiva è
> $$
> F(x) = -\frac{\log(1 + 2x)}{x} + 2\log x - 2\log(1 + 2x).
> $$
> $F(2) = -\frac{\log 5}{2} + 2\log 2 - 2\log 5$ e $F(1) = -\log 3 - 2\log 3 = -3\log 3$.
> $$
> \int_1^2\frac{\log(1 + 2x)}{x^2}\,dx = 2\log 2 + 3\log 3 - \frac52\log 5 \approx 0{,}6585.
> $$

**2.2** $\displaystyle\int_0^1x\sin\left(x^2 - 5\right)dx$

> [!tip]- Indizio
> $D[x^2 - 5] = 2x$.

> [!example]- Soluzione
> Una primitiva è $-\frac12\cos(x^2 - 5)$:
> $$
> \int_0^1x\sin(x^2 - 5)\,dx = \left[-\frac12\cos(x^2 - 5)\right]_0^1 = -\frac12\cos(-4) + \frac12\cos(-5) = \frac{\cos 5 - \cos 4}{2} \approx 0{,}4687.
> $$

**2.3** $\displaystyle\int_1^8\frac{1}{\sqrt x + \sqrt[3]x}\,dx$

> [!tip]- Indizio
> Le radici hanno indice $2$ e $3$: poni $x = t^6$.

> [!example]- Soluzione
> Con $x = t^6$: $\sqrt x = t^3$, $\sqrt[3]x = t^2$, $dx = 6t^5\,dt$; gli estremi diventano $t = 1$ e $t = 8^{1/6} = \sqrt2$.
> $$
> \frac{6t^5}{t^3 + t^2} = \frac{6t^3}{t + 1} = 6\left(t^2 - t + 1 - \frac{1}{t + 1}\right),
> $$
> perché $t^3 = (t + 1)(t^2 - t + 1) - 1$.
> $$
> 6\left[\frac{t^3}{3} - \frac{t^2}{2} + t - \log(t + 1)\right]_1^{\sqrt2}.
> $$
> In $\sqrt2$: $\frac{2\sqrt2}{3} - 1 + \sqrt2 - \log(\sqrt2 + 1)$. In $1$: $\frac56 - \log 2$. La differenza, moltiplicata per $6$:
> $$
> \int_1^8\frac{dx}{\sqrt x + \sqrt[3]x} = 10\sqrt2 - 11 + 6\log\left(2(\sqrt2 - 1)\right) \approx 2{,}0128.
> $$
> (Uso $\frac{2}{\sqrt2 + 1} = 2(\sqrt2 - 1)$.)

**2.4** $\displaystyle\int_{-1}^1x^{2n+1}e^{x^2}\,dx$, $n \in \mathbb{N}$

> [!tip]- Indizio
> Guarda la parità dell'integrando.

> [!example]- Soluzione
> Sia $g(x) = x^{2n+1}e^{x^2}$. Allora $g(-x) = (-x)^{2n+1}e^{x^2} = -g(x)$: $g$ è dispari e continua su $[-1, 1]$, intervallo simmetrico.
> $$
> \int_{-1}^1g(x)\,dx = 0 \quad \text{per ogni } n.
> $$
> (Spezzando in $\int_{-1}^0 + \int_0^1$ e ponendo $x \to -x$ nel primo pezzo, i due integrali si cancellano.)

**2.5** $\displaystyle\int_0^{\pi/2}\frac{1}{\cos x + 2}\,dx$

> [!tip]- Indizio
> Sostituzione $t = \tan\frac x2$.

> [!example]- Soluzione
> Con $t = \tan\frac x2$: $\cos x = \frac{1 - t^2}{1 + t^2}$, $dx = \frac{2\,dt}{1 + t^2}$; per $x \in \left[0, \frac\pi2\right]$, $t \in [0, 1]$.
> $$
> \frac{1}{\cos x + 2}\,dx = \frac{1 + t^2}{(1 - t^2) + 2(1 + t^2)}\cdot\frac{2\,dt}{1 + t^2} = \frac{2\,dt}{3 + t^2}.
> $$
> $$
> \int_0^1\frac{2\,dt}{3 + t^2} = \frac{2}{3}\int_0^1\frac{dt}{1 + \frac{t^2}{3}} = \frac{2}{\sqrt3}\left[\arctan\frac{t}{\sqrt3}\right]_0^1 = \frac{2}{\sqrt3}\cdot\frac\pi6 = \frac{\pi}{3\sqrt3} \approx 0{,}6046.
> $$

**2.6** $\displaystyle\int_0^\pi\frac{\sin x}{\cos x + 2}\,dx$

> [!tip]- Indizio
> $D[\cos x + 2] = -\sin x$.

> [!example]- Soluzione
> Il denominatore è sempre $\geq 1$. Una primitiva è $-\log(\cos x + 2)$:
> $$
> \int_0^\pi\frac{\sin x}{\cos x + 2}\,dx = \left[-\log(\cos x + 2)\right]_0^\pi = -\log 1 + \log 3 = \log 3 \approx 1{,}0986.
> $$
> Nel foglio, sopra il testo dell'integrale, compare un $2$ che è solo il numero di pagina.

**2.7** $\displaystyle\int_{-\pi}^\pi\frac{\sin x}{(\cos x)^4 + (\cos x)^2 + 2}\,dx$

> [!tip]- Indizio
> Non serve nessuna primitiva: guarda la parità.

> [!example]- Soluzione
> Il denominatore è $\geq 2$, quindi l'integrando è continuo. $\sin x$ è dispari e $\cos x$ è pari, quindi il denominatore è pari e l'integrando è dispari su $[-\pi, \pi]$:
> $$
> \int_{-\pi}^\pi\frac{\sin x}{(\cos x)^4 + (\cos x)^2 + 2}\,dx = 0.
> $$

**2.8** $\displaystyle\int_0^{\pi/2}\frac{1}{\sin x + 1}\,dx$

> [!tip]- Indizio
> Moltiplica sopra e sotto per $1 - \sin x$.

> [!example]- Soluzione
> $$
> \frac{1}{1 + \sin x} = \frac{1 - \sin x}{1 - \sin^2x} = \frac{1}{\cos^2x} - \frac{\sin x}{\cos^2x}.
> $$
> Una primitiva su $\left[0, \frac\pi2\right)$ è $G(x) = \tan x - \frac{1}{\cos x} = \frac{\sin x - 1}{\cos x}$. Si semplifica ancora: $G(x) = -\frac{\cos x}{1 + \sin x}$, continua anche in $\frac\pi2$ (il numeratore e il denominatore non si annullano insieme lì).
> $$
> \int_0^{\pi/2}\frac{dx}{\sin x + 1} = G\left(\tfrac\pi2\right) - G(0) = 0 - (-1) = 1.
> $$

**2.9** $\displaystyle\int_{\log 2}^{\log 3}\frac{e^{6x}}{e^{4x} - 1}\,dx$

> [!tip]- Indizio
> $t = e^{2x}$, poi dividi il polinomio nel numeratore.

> [!example]- Soluzione
> Con $t = e^{2x}$: $dt = 2t\,dx$, $e^{6x} = t^3$, $e^{4x} = t^2$; gli estremi diventano $t = 4$ e $t = 9$.
> $$
> \frac{e^{6x}}{e^{4x} - 1}\,dx = \frac{t^3}{t^2 - 1}\cdot\frac{dt}{2t} = \frac12\cdot\frac{t^2}{t^2 - 1}\,dt = \frac12\left(1 + \frac{1}{t^2 - 1}\right)dt.
> $$
> $\frac{1}{t^2 - 1} = \frac12\left(\frac{1}{t - 1} - \frac{1}{t + 1}\right)$, quindi
> $$
> \frac12\left[t + \frac12\log\frac{t - 1}{t + 1}\right]_4^9 = \frac12\left[5 + \frac12\left(\log\frac45 - \log\frac35\right)\right] = \frac52 + \frac14\log\frac43 \approx 2{,}5719.
> $$

**2.10** $\displaystyle\int_{\pi/4}^{\pi/2}\frac{\cos^5x\sin x}{1 - \cos^4x}\,dx$

> [!tip]- Indizio
> $u = \cos x$, poi $v = u^2$.

> [!example]- Soluzione
> Con $u = \cos x$, $du = -\sin x\,dx$; gli estremi diventano $u = \frac{\sqrt2}{2}$ (per $x = \frac\pi4$) e $u = 0$ (per $x = \frac\pi2$):
> $$
> \int_0^{\sqrt2/2}\frac{u^5}{1 - u^4}\,du.
> $$
> Con $v = u^2$, $dv = 2u\,du$, estremi $0$ e $\frac12$:
> $$
> \frac12\int_0^{1/2}\frac{v^2}{1 - v^2}\,dv = \frac12\int_0^{1/2}\left(-1 + \frac{1}{1 - v^2}\right)dv = \frac12\left[-v + \frac12\log\frac{1 + v}{1 - v}\right]_0^{1/2}.
> $$
> In $\frac12$: $-\frac12 + \frac12\log 3$.
> $$
> \int_{\pi/4}^{\pi/2}\frac{\cos^5x\sin x}{1 - \cos^4x}\,dx = \frac12\left(-\frac12 + \frac12\log 3\right) = \frac{\log 3 - 1}{4} \approx 0{,}0247.
> $$

## Esercizio 3: integrali trigonometrici con parametri

Calcolare, al variare dei parametri interi positivi $m$ ed $n$, i seguenti integrali definiti. (<span class="src">p. 3</span>) Due fatti: le formule di prostaferesi
$$
\sin a\sin b = \tfrac12\left[\cos(a - b) - \cos(a + b)\right], \qquad \cos a\cos b = \tfrac12\left[\cos(a - b) + \cos(a + b)\right],
$$
e, per $k \in \mathbb{Z}$,
$$
\int_{-\pi}^\pi\cos(kx)\,dx = \begin{cases}2\pi & k = 0\\ \frac{2\sin(k\pi)}{k} = 0 & k \neq 0.\end{cases}
$$

**3.1** $\displaystyle\int_{-\pi}^\pi\sin(nx)\cos(mx)\,dx$

> [!tip]- Indizio
> Parità dell'integrando.

> [!example]- Soluzione
> $\sin(nx)$ è dispari e $\cos(mx)$ è pari: il prodotto è dispari, su un intervallo simmetrico.
> $$
> \int_{-\pi}^\pi\sin(nx)\cos(mx)\,dx = 0 \quad \text{per ogni } m, n.
> $$

**3.2** $\displaystyle\int_{-\pi}^\pi\sin(nx)\sin(mx)\,dx$

> [!tip]- Indizio
> Prostaferesi, poi distingui $n = m$ e $n \neq m$.

> [!example]- Soluzione
> $$
> \int_{-\pi}^\pi\sin(nx)\sin(mx)\,dx = \frac12\int_{-\pi}^\pi\cos((n - m)x)\,dx - \frac12\int_{-\pi}^\pi\cos((n + m)x)\,dx.
> $$
> Il secondo integrale è $0$: $n + m \geq 2$ è un intero diverso da $0$. Il primo vale $2\pi$ se $n = m$, $0$ altrimenti.
> $$
> \int_{-\pi}^\pi\sin(nx)\sin(mx)\,dx = \begin{cases}\pi & n = m\\ 0 & n \neq m.\end{cases}
> $$

**3.3** $\displaystyle\int_{-\pi}^\pi\cos(nx)\cos(mx)\,dx$

> [!tip]- Indizio
> Come il 3.2, con il segno $+$ nella prostaferesi.

> [!example]- Soluzione
> $$
> \int_{-\pi}^\pi\cos(nx)\cos(mx)\,dx = \frac12\int_{-\pi}^\pi\cos((n - m)x)\,dx + \frac12\int_{-\pi}^\pi\cos((n + m)x)\,dx.
> $$
> Il secondo è $0$ come sopra, il primo $2\pi$ se $n = m$ e $0$ altrimenti.
> $$
> \int_{-\pi}^\pi\cos(nx)\cos(mx)\,dx = \begin{cases}\pi & n = m\\ 0 & n \neq m.\end{cases}
> $$
> Con $m, n$ interi positivi il caso $n = m$ non cambia fra seni e coseni: è l'ortogonalità che sta dietro la serie di Fourier.

## Esercizio 4: derivabilità di una funzione integrale

Determinare per quali valori dei parametri reali positivi $\alpha$ e $\beta$ la funzione
$$
f(x) = \begin{cases}\displaystyle\int_0^x(t^2 + 2)\,dt & x > 0\\ \alpha^2x + \beta & x \leq 0\end{cases}
$$
è derivabile su tutto $\mathbb{R}$. (<span class="src">p. 3</span>)

> [!tip]- Indizio
> Fuori da $0$ non c'è niente da fare. In $0$: continuità, poi le due derivate laterali. Per la destra, il teorema fondamentale.

> [!example]- Soluzione
> Sia $F(x) = \int_0^x(t^2 + 2)\,dt = \frac{x^3}{3} + 2x$. Per $x > 0$, $f = F$ è derivabile; per $x < 0$, $f$ è una retta. Resta $x_0 = 0$.
> 1. **Continuità**: $f(0) = \beta$ e $\lim_{x \to 0^+}F(x) = F(0) = 0$. Serve $\beta = 0$.
> 2. **Destra**: $F' = t^2 + 2$ è continua (teorema fondamentale), quindi $f'_+(0) = F'(0) = 2$.
> 3. **Sinistra**: $f'_-(0) = \alpha^2$.
>
> Serve $\alpha^2 = 2$ e, con $\alpha > 0$, $\alpha = \sqrt2$. Derivabile se e solo se $\alpha = \sqrt2$, $\beta = 0$.
>
> Nota: il testo chiede $\beta$ reale positivo, ma la continuità impone $\beta = 0$, che non è positivo. Quindi con $\beta > 0$ stretto non esiste nessuna coppia; la risposta attesa è $\alpha = \sqrt2$, $\beta = 0$, e la parola «positivi» vale solo per $\alpha$.

## Esercizio 5: limite con integrale

Calcolare il seguente limite, se esiste; altrimenti dimostrare che non esiste. (<span class="src">p. 3</span>)
$$
\lim_{x \to 0}\frac{\displaystyle\int_0^{x^2}\cos(2t)\,dt - x^2}{x^6}
$$

> [!tip]- Indizio
> L'integrale si calcola: una primitiva di $\cos 2t$ la conosci. Poi serve $\sin v$ con tre termini, da [Formula di Taylor](/uni/analisi-1/formula-di-taylor/).

> [!example]- Soluzione
> $$
> \int_0^{x^2}\cos(2t)\,dt = \left[\frac{\sin 2t}{2}\right]_0^{x^2} = \frac{\sin(2x^2)}{2}.
> $$
> Con $\sin v = v - \frac{v^3}{6} + o(v^3)$ per $v \to 0$, e $v = 2x^2$:
> $$
> \frac{\sin(2x^2)}{2} = x^2 - \frac{(2x^2)^3}{12} + o(x^6) = x^2 - \frac23x^6 + o(x^6).
> $$
> Il numeratore è $-\frac23x^6 + o(x^6)$, quindi
> $$
> \lim_{x \to 0}\frac{\int_0^{x^2}\cos(2t)\,dt - x^2}{x^6} = -\frac23.
> $$
> Controllo numerico: per $x = 0{,}1$ il rapporto vale $\approx -0{,}66665$.
