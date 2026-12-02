---
title: Integrali generalizzati (esercizi)
materia: analisi-1
materiaNome: Analisi Matematica 1
materiaBreve: Analisi 1
cfu: 12
hub: false
tipo: esercizi
stato: bozza
data: 2026-12-02
lezioni: []
ordine: 999
---

Esercizi di [Integrali generalizzati](/uni/analisi-1/integrali-generalizzati/). Testo in chiaro, soluzione chiusa: prima provaci da solo. Gli esercizi del libro sono citati «libro, es. N, p. 304» (la numerazione 71-82 è letta dalle bollicine grigie del margine della pagina scansionata). Il libro dà solo il testo, senza risultati: soluzioni e conti sono miei, verificati con sympy. In ogni esercizio sul carattere va scritto il criterio usato.

## Crocette (stile parte 1)

**C1.** L'integrale $\displaystyle\int_1^{+\infty}\frac{dx}{x^\alpha}$ converge se e solo se:

- a) $\alpha > 1$
- b) $\alpha \ge 1$
- c) $\alpha < 1$
- d) $\alpha > 0$

> [!example]- Soluzione
> **a**. Per la formula (8.5): converge a $\frac{1}{\alpha-1}$ se $\alpha > 1$, diverge a $+\infty$ se $\alpha \le 1$. La b) include $\alpha=1$, dove $\int_1^w\frac{dx}{x} = \log w \to +\infty$. La c) è la condizione per $\int_0^1\frac{dx}{x^\alpha}$, cioè per il punto cattivo in $0$. La d) confonde la convergenza con la positività dell'esponente.

**C2.** Siano $f, g : [1, +\infty) \to \mathbb{R}$ continue con $0 \le f \le g$ e $\displaystyle\int_1^{+\infty} f(x)\,dx = +\infty$. Allora $\displaystyle\int_1^{+\infty} g(x)\,dx$:

- a) diverge a $+\infty$
- b) converge
- c) non si può dire
- d) non esiste

> [!example]- Soluzione
> **a**. Criterio del confronto: $f$ non integrabile $\Rightarrow$ $g$ non integrabile. Per monotonia $\int_1^w g \ge \int_1^w f \to +\infty$. La b) è il verso che non vale (se $g$ converge allora converge $f$, non il contrario). La c) sarebbe giusta se $\int f$ convergesse. La d) è esclusa perché $g \ge 0$: l'integrale esiste sempre, finito o $+\infty$.

**C3.** L'integrale $\displaystyle\int_{-\infty}^{+\infty} x\,dx$:

- a) vale $0$ per simmetria
- b) diverge a $+\infty$
- c) non esiste
- d) converge a $1$

> [!example]- Soluzione
> **c**. Per definizione si spezza in un punto $c$: $\int_0^{+\infty}x\,dx = +\infty$ e $\int_{-\infty}^0 x\,dx = -\infty$, somma del tipo $\infty-\infty$. La a) usa $\lim_{w\to+\infty}\int_{-w}^w x\,dx = 0$, un limite diverso da quello della definizione. La b) ignora il pezzo negativo. La d) è un valore inventato.

## Esercizi

**E1 (7 punti).** Calcolare, se esistono, gli integrali con punto cattivo in $0$ (libro, es. 71, 79, 81, p. 304).

- a) $\displaystyle\int_0^1 x\log x\,dx$ (2 punti)
- b) $\displaystyle\int_0^{1/2}\frac{dx}{x\log x}$ (3 punti)
- c) $\displaystyle\int_0^{1/2}\frac{dx}{x(\log x)^2}$ (2 punti)

> [!tip]- Indizio
> In b) e c) la derivata di $\log x$ è $\frac1x$: sono i casi $\int\frac{f'}{f}$ e $\int f^\alpha f'$ con $f = \log x$ ([Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/)). Poi si fa il limite dell'estremo vicino a $0$.

> [!example]- Soluzione
> a) Su $(0,1]$ la funzione è continua e per $x\to0^+$ si ha $x\log x \to 0$ (limite notevole): è limitata, quindi in realtà non c'è niente di improprio. Si calcola comunque con la definizione. Una primitiva è $\frac{x^2}{2}\log x - \frac{x^2}{4}$ (per parti con $f=\log x$, $g'=x$).
> $\int_\varepsilon^1 x\log x\,dx = \Big[\frac{x^2}{2}\log x - \frac{x^2}{4}\Big]_\varepsilon^1 = -\frac14 - \frac{\varepsilon^2}{2}\log\varepsilon + \frac{\varepsilon^2}{4} \to -\frac14$.
> Converge, vale $-\frac14$.
>
> b) Il punto cattivo è $0$: $\log x \to -\infty$, quindi $\frac{1}{x\log x} \to -\infty$ (negativa su $(0,\frac12]$ perché $\log x<0$). Primitiva: $\log|\log x|$ (è $\int\frac{f'}{f}$ con $f=\log x$).
> $\int_\varepsilon^{1/2}\frac{dx}{x\log x} = \log|\log\tfrac12| - \log|\log\varepsilon| = \log(\log 2) - \log(-\log\varepsilon)$.
> Per $\varepsilon\to0^+$, $-\log\varepsilon\to+\infty$ e quindi $\log(-\log\varepsilon)\to+\infty$. L'integrale **diverge a $-\infty$** (il segno è $-$ perché l'integrando è negativo).
>
> c) Primitiva: $-\frac{1}{\log x}$ (è $\int f^{-2}f'$ con $f = \log x$).
> $\int_\varepsilon^{1/2}\frac{dx}{x(\log x)^2} = \Big[-\frac{1}{\log x}\Big]_\varepsilon^{1/2} = \frac{1}{\log 2} + \frac{1}{\log\varepsilon}$, perché $-\frac{1}{\log(1/2)} = \frac{1}{\log 2}$.
> Per $\varepsilon\to0^+$, $\log\varepsilon\to-\infty$, quindi $\frac{1}{\log\varepsilon}\to0$. Converge e vale $\frac{1}{\log 2}$.

**E2 (7 punti).** Calcolare, se esistono, gli integrali su intervalli illimitati (libro, es. 76, 78, 80, p. 304).

- a) $\displaystyle\int_2^{+\infty}\frac{dx}{x\log x}$ (2 punti)
- b) $\displaystyle\int_2^{+\infty}\frac{dx}{x(\log x)^2}$ (2 punti)
- c) $\displaystyle\int_0^{+\infty}\frac{x}{(1+x^2)^2}\,dx$ (3 punti)

> [!example]- Soluzione
> a) Primitiva $\log\log x$. $\int_2^w\frac{dx}{x\log x} = \log\log w - \log\log 2 \to +\infty$ per $w\to+\infty$. **Diverge a $+\infty$.**
>
> b) Primitiva $-\frac{1}{\log x}$. $\int_2^w = -\frac{1}{\log w} + \frac{1}{\log 2} \to \frac{1}{\log 2}$ perché $\log w\to+\infty$. **Converge**, vale $\frac{1}{\log 2}$.
>
> c) La funzione è continua su $[0,+\infty)$, il solo punto cattivo è $+\infty$. Con $t = 1+x^2$, $dt = 2x\,dx$, l'integrando è $\frac{1}{2}\cdot t^{-2}\,dt$, quindi una primitiva è $-\frac{1}{2(1+x^2)}$.
> $\int_0^w\frac{x\,dx}{(1+x^2)^2} = \Big[-\frac{1}{2(1+x^2)}\Big]_0^w = \frac12 - \frac{1}{2(1+w^2)} \to \frac12$. **Converge**, vale $\frac12$.

**E3 (7 punti).** Due punti critici (libro, es. 72, p. 304). Calcolare $\displaystyle\int_0^{+\infty}\frac{1}{\sqrt x}\,e^{-\sqrt x}\,dx$.

> [!tip]- Indizio
> La funzione esplode in $0$ e l'intervallo è illimitato: due punti critici. La derivata di $\sqrt x$ è $\frac{1}{2\sqrt x}$.

> [!example]- Soluzione
> I punti critici sono $0$ (la funzione tende a $+\infty$) e $+\infty$. Si spezza in $c=1$: $\int_0^1+\int_1^{+\infty}$, e servono entrambi i pezzi convergenti.
> Una primitiva è $-2e^{-\sqrt x}$: derivando, $-2e^{-\sqrt x}\cdot\big(-\frac{1}{2\sqrt x}\big) = \frac{e^{-\sqrt x}}{\sqrt x}$. Si può anche vedere come sostituzione $t = \sqrt x$, $dx = 2t\,dt$.
> - Primo pezzo: $\int_\varepsilon^1 = -2e^{-1} + 2e^{-\sqrt\varepsilon} \to 2 - \frac2e$.
> - Secondo pezzo: $\int_1^w = -2e^{-\sqrt w} + 2e^{-1} \to \frac2e$.
> - Somma: $2$. **Converge**, vale $2$.

**E4 (7 punti).** Calcolare $\displaystyle\int_0^{+\infty}e^{-2x}\sin\big(e^{-x}\big)\,dx$ (libro, es. 74, p. 304).

> [!tip]- Indizio
> Con $t = e^{-x}$ l'integrale improprio in $x$ diventa un integrale su un intervallo limitato. Ricorda come cambiano gli estremi.

> [!example]- Soluzione
> L'integrando è continuo su $[0,+\infty)$: il solo punto cattivo è $+\infty$. Si calcola $\int_0^w$ e poi $w\to+\infty$.
> Sostituzione $t = e^{-x}$: $dt = -e^{-x}\,dx = -t\,dx$, quindi $dx = -\frac{dt}{t}$, e $e^{-2x} = t^2$. Gli estremi: $x=0\to t=1$, $x=w\to t=e^{-w}$.
> $\int_0^w e^{-2x}\sin(e^{-x})\,dx = \int_1^{e^{-w}} t^2\sin t\cdot\Big(-\frac{dt}{t}\Big) = \int_{e^{-w}}^1 t\sin t\,dt$.
> Per parti ($f=t$, $g'=\sin t$): $\int t\sin t\,dt = -t\cos t + \sin t$. Quindi
> $\int_{e^{-w}}^1 t\sin t\,dt = \big[-t\cos t + \sin t\big]_{e^{-w}}^1 = (\sin 1 - \cos 1) - \big(-e^{-w}\cos e^{-w} + \sin e^{-w}\big)$.
> Per $w\to+\infty$, $e^{-w}\to0$ e il secondo gruppo tende a $0$. **Converge**, vale $\sin 1 - \cos 1 \approx 0{,}301$.

**E5 (7 punti).** Carattere, con il criterio usato (libro, es. 73 e 77, p. 304).

- a) $\displaystyle\int_0^1\frac{\sin x}{x^2}\,dx$ (3 punti)
- b) $\displaystyle\int_0^1\frac{1-e^{-x}}{x^{3/2}}\,dx$ (4 punti)

> [!tip]- Indizio
> Vicino a $0$ si sostituisce ogni funzione con la sua parte principale (limiti notevoli: $\sin x\sim x$, $1-e^{-x}\sim x$) e si confronta con $\frac{1}{x^\alpha}$.

> [!example]- Soluzione
> a) Punto cattivo: $0$. Su $(0,1]$ la funzione è positiva ($\sin x > 0$). Per $x\to0^+$, $\sin x\sim x$, quindi $\frac{\sin x}{x^2}\sim\frac1x$. Criterio: **confronto asintotico**. $\int_0^1\frac{dx}{x}$ diverge ($\alpha = 1\ge1$), quindi l'integrale **diverge a $+\infty$**.
>
> b) Punto cattivo: $0$. La funzione è continua e positiva su $(0,1]$ ($e^{-x}<1$). Per $x\to0^+$, $1-e^{-x}\sim x$, quindi $\frac{1-e^{-x}}{x^{3/2}}\sim\frac{x}{x^{3/2}} = \frac{1}{x^{1/2}}$. Criterio: **confronto asintotico**. $\int_0^1\frac{dx}{\sqrt x}$ converge ($\alpha=\frac12<1$): l'integrale **converge**. Il valore (circa $1{,}72$, calcolato numericamente) non si può dare in forma chiusa elementare: la primitiva non è elementare. Per la domanda sul carattere basta il confronto.

**E6 (7 punti).** L'integrale è davvero improprio? (libro, es. 75, p. 304). Dire se esiste $\displaystyle\int_2^4\arctan\!\Big(\frac{x}{x-3}\Big)dx$ e calcolarlo se possibile.

> [!tip]- Indizio
> Il rapporto $\frac{x}{x-3}$ esplode in $x=3$. Ma $\arctan$ è limitata: calcola $\lim_{x\to3^\pm}$ dell'intera funzione.

> [!example]- Soluzione
> In $x=3$ l'argomento $\frac{x}{x-3}$ tende a $-\infty$ da sinistra e a $+\infty$ da destra. Quindi $\arctan\to-\frac\pi2$ da sinistra e $+\frac\pi2$ da destra: la funzione è **limitata** ($|f|<\frac\pi2$) e ha in $x=3$ un salto, non un'esplosione.
> Una funzione limitata e continua a tratti è integrabile secondo Riemann ([Integrale di Riemann](/uni/analisi-1/integrale-di-riemann/)): l'integrale esiste **come integrale ordinario**, non è generalizzato. Non serve nessun limite.
> Il valore (si spezza in $3$ e si usa una primitiva per parti, $\frac{d}{dx}\arctan\frac{x}{x-3} = -\frac{3}{2x^2-6x+9}$) è
> $\displaystyle -\frac{3\pi}{2}+\frac12\arctan2+\frac52\arctan4+\frac34\log\frac{17}{5}\approx0{,}0736$, verificato con sympy e con un calcolo numerico.

**E7 (7 punti).** Integrale di Fresnel (libro, es. 82, p. 304). Dimostrare che $\displaystyle\int_0^{+\infty}\sin(x^2)\,dx$ converge.

> [!tip]- Indizio (dal libro)
> Su $[0,1]$ è un normale integrale. Su $[1,a]$ sostituisci $x^2=t$ e poi integra per parti, chiedendoti cosa succede per $a\to+\infty$. Per il pezzo che resta usa l'assoluta integrabilità.

> [!example]- Soluzione
> Su $[0,1]$ la funzione è continua: integrale ordinario. Resta $\int_1^{+\infty}$.
> Con $t = x^2$, $x=\sqrt t$, $dx = \frac{dt}{2\sqrt t}$: $\displaystyle\int_1^a\sin(x^2)\,dx = \int_1^{a^2}\frac{\sin t}{2\sqrt t}\,dt$.
> Per parti con $f = \frac{1}{2\sqrt t}$, $g' = \sin t$, $g=-\cos t$, $f' = -\frac{1}{4t^{3/2}}$:
> $\displaystyle\int_1^{a^2}\frac{\sin t}{2\sqrt t}\,dt = \Big[-\frac{\cos t}{2\sqrt t}\Big]_1^{a^2} - \int_1^{a^2}\frac{\cos t}{4t^{3/2}}\,dt = \frac{\cos1}{2} - \frac{\cos(a^2)}{2a} - \int_1^{a^2}\frac{\cos t}{4t^{3/2}}\,dt.$
> Per $a\to+\infty$:
> - $\frac{\cos(a^2)}{2a}\to0$ perché $\left|\frac{\cos(a^2)}{2a}\right|\le\frac{1}{2a}$;
> - $\int_1^{+\infty}\frac{\cos t}{4t^{3/2}}dt$ converge: $\left|\frac{\cos t}{4t^{3/2}}\right|\le\frac{1}{4t^{3/2}}$, che ha integrale convergente ($\alpha=\frac32>1$); per il confronto converge l'integrale del valore assoluto, e per il Teorema 6.9 quello di partenza.
> Il limite esiste finito: **converge** (vale $\frac12\sqrt{\frac\pi2}\approx0{,}627$ su $[0,+\infty)$).
> Attenzione: $\sin(x^2)$ **non** tende a $0$ (vale $1$ in $x=\sqrt{\frac\pi2+2k\pi}$ per ogni intero $k$) e l'integrale converge lo stesso. L'integrale **non** converge assolutamente: $|\sin t|\ge\sin^2t=\frac{1-\cos2t}{2}$, e $\int^{+\infty}\frac{1}{4\sqrt t}dt$ diverge mentre $\int^{+\infty}\frac{\cos 2t}{4\sqrt t}dt$ converge (stesso argomento di sopra per parti), quindi $\int^{+\infty}\frac{|\sin t|}{2\sqrt t}dt$ diverge.

**E8 (7 punti).** Integrale con parametro (tipo d'esame). Per quali $\alpha\in\mathbb{R}$ converge $\displaystyle\int_0^{+\infty}\frac{dx}{x^\alpha(1+x)}$?

> [!tip]- Indizio
> Due punti cattivi: $0$ e $+\infty$. Si spezza in $1$, per ogni pezzo si trova a che $\frac{1}{x^\beta}$ somiglia l'integrando e si scrive la condizione su $\alpha$. Alla fine si intersecano le condizioni.

> [!example]- Soluzione
> L'integrando è continuo e positivo su $(0,+\infty)$. Si spezza in $\int_0^1+\int_1^{+\infty}$; servono entrambi convergenti.
> - **In $0$.** $1+x\to1$, quindi $\frac{1}{x^\alpha(1+x)}\sim\frac{1}{x^\alpha}$. Per il confronto asintotico e la (8.3) con $b=1$: converge se e solo se $\alpha<1$. (Per $\alpha\le0$ la funzione è limitata in $0$ e non c'è niente di improprio.)
> - **In $+\infty$.** $1+x\sim x$, quindi $\frac{1}{x^\alpha(1+x)}\sim\frac{1}{x^{\alpha+1}}$. Per il confronto asintotico e la (8.5): converge se e solo se $\alpha+1>1$, cioè $\alpha>0$.
> Condizioni insieme: $0<\alpha<1$. L'integrale **converge se e solo se $0<\alpha<1$**; negli altri casi diverge a $+\infty$. Per $\alpha=\frac12$ vale $\pi$ (in generale $\frac{\pi}{\sin\pi\alpha}$, verificato numericamente, non richiesto).

**E9 (7 punti).** Confronto all'infinito. Studiare il carattere, nominando il criterio.

- a) $\displaystyle\int_1^{+\infty}\frac{2+\sin x}{x^2}\,dx$ (2 punti)
- b) $\displaystyle\int_1^{+\infty}\frac{3+\sin x}{x}\,dx$ (2 punti)
- c) $\displaystyle\int_1^{+\infty}\frac{\log x}{x^2}\,dx$ (3 punti)

> [!tip]- Indizio
> Qui non c'è equivalenza asintotica con una potenza: si maggiora o si minora con funzioni più semplici. In c) serve una disuguaglianza per $\log x$.

> [!example]- Soluzione
> a) $\frac{2+\sin x}{x^2}>0$ perché $2+\sin x\ge1$. Inoltre $2+\sin x\le3$, quindi $0<\frac{2+\sin x}{x^2}\le\frac{3}{x^2}$. $\int_1^{+\infty}\frac{3}{x^2}dx=3$ converge ($\alpha=2$). **Converge** (criterio del confronto: $g$ integrabile $\Rightarrow$ $f$ integrabile).
>
> b) $3+\sin x\ge2$, quindi $\frac{3+\sin x}{x}\ge\frac2x>0$. $\int_1^{+\infty}\frac2x\,dx$ diverge ($\alpha=1$). **Diverge a $+\infty$** (confronto: la minorante non è integrabile).
>
> c) Si usa $\log x\le\sqrt x$ per $x>0$. Perché: $h(x)=\sqrt x-\log x$ ha $h'(x)=\frac{1}{2\sqrt x}-\frac1x=\frac{\sqrt x-2}{2x}$, che è $<0$ per $x<4$ e $>0$ per $x>4$: il minimo è $h(4)=2-\log4\approx0{,}61>0$, quindi $h>0$ ovunque.
> Allora $0\le\frac{\log x}{x^2}\le\frac{\sqrt x}{x^2}=\frac{1}{x^{3/2}}$ su $[1,+\infty)$, e $\int_1^{+\infty}\frac{dx}{x^{3/2}}$ converge ($\alpha=\frac32>1$). **Converge** (confronto). Vale $1$ (si calcola per parti: $\int\frac{\log x}{x^2}=-\frac{\log x}{x}-\frac1x$).

**E10 (7 punti).** Punto cattivo dentro l'intervallo. Per ciascuno dire se esiste e calcolarlo quando possibile.

- a) $\displaystyle\int_{-1}^{1}\frac{dx}{\sqrt[3]{x^2}}$ (2 punti)
- b) $\displaystyle\int_{-1}^{1}\frac{dx}{x}$ (2 punti)
- c) $\displaystyle\int_{-1}^{1}\frac{dx}{x^2}$ (3 punti)

> [!tip]- Indizio
> In tutti e tre il punto cattivo è $0$, interno. Si spezza in $\int_{-1}^0+\int_0^1$ e ogni pezzo si valuta con la sua definizione. Non si applica mai la formula fondamentale in un colpo solo.

> [!example]- Soluzione
> a) $\frac{1}{\sqrt[3]{x^2}}=\frac{1}{|x|^{2/3}}$ è pari e positiva. $\int_0^1x^{-2/3}dx$ converge per (8.3) con $\alpha=\frac23<1$ e vale $\frac{1}{1/3}=3$. Per simmetria $\int_{-1}^0=3$. **Converge**, vale $6$.
>
> b) $\int_0^1\frac{dx}{x}=+\infty$ ($\alpha=1$) e $\int_{-1}^0\frac{dx}{x}=-\infty$ (per $\varepsilon\to0^+$, $\int_{-1}^{-\varepsilon}\frac{dx}{x}=\log\varepsilon-\log1=\log\varepsilon\to-\infty$). Somma $\infty-\infty$: **non esiste**.
>
> c) $\int_0^1\frac{dx}{x^2}=+\infty$ ($\alpha=2\ge1$) e per simmetria $\int_{-1}^0\frac{dx}{x^2}=+\infty$. **Diverge a $+\infty$**. Il calcolo «$[-\frac1x]_{-1}^1=-2$» è sbagliato: integrando positivo, valore negativo, e $-\frac1x$ non è continua in $0$.

**E11 (7 punti).** Assoluta integrabilità. Dire se esistono, con il criterio.

- a) $\displaystyle\int_1^{+\infty}\frac{\sin x}{x^2}\,dx$ (2 punti)
- b) $\displaystyle\int_1^{+\infty}\frac{\cos x}{x^{3/2}}\,dx$ (2 punti)
- c) $\displaystyle\int_0^1\frac{\cos(1/x)}{x^{1/3}}\,dx$ (3 punti)

> [!tip]- Indizio
> Il segno cambia di continuo e non c'è un segno costante da confrontare. Si passa al valore assoluto e si usa $|\sin|\le1$, $|\cos|\le1$.

> [!example]- Soluzione
> a) $\left|\frac{\sin x}{x^2}\right|\le\frac{1}{x^2}$; $\int_1^{+\infty}\frac{dx}{x^2}$ converge. Per il confronto converge l'integrale del valore assoluto, per il Teorema 6.9 converge $\int_1^{+\infty}\frac{\sin x}{x^2}dx$. **Converge.**
>
> b) $\left|\frac{\cos x}{x^{3/2}}\right|\le\frac{1}{x^{3/2}}$, $\alpha=\frac32>1$: stesso argomento, **converge**.
>
> c) Punto cattivo: $0$ ($\cos(1/x)$ non ha limite, la funzione è illimitata perché $x^{-1/3}\to+\infty$). $\left|\frac{\cos(1/x)}{x^{1/3}}\right|\le\frac{1}{x^{1/3}}$ e $\int_0^1\frac{dx}{x^{1/3}}$ converge ($\alpha=\frac13<1$). Per il confronto e il Teorema 6.8, **converge**.

**E12 (7 punti).** Dagli integrali alle serie (libro, p. 302-303). Usando un integrale, dimostrare che le somme parziali $S_N=\sum_{n=1}^N\frac{1}{n^2}$ sono tutte $\le 2$ e che quindi la serie $\sum\frac1{n^2}$ converge.

> [!tip]- Indizio
> Su $[n-1,n]$ la funzione $\frac1{x^2}$ è decrescente: il suo valore più piccolo è $\frac1{n^2}$, in $x=n$. Il rettangolo di base $1$ e altezza $\frac1{n^2}$ sta sotto il grafico.

> [!example]- Soluzione
> Per $n\ge2$ e $x\in[n-1,n]$ si ha $x\le n$, quindi $\frac1{x^2}\ge\frac1{n^2}$. Integrando su $[n-1,n]$, di lunghezza $1$: $\int_{n-1}^n\frac{dx}{x^2}\ge\frac{1}{n^2}$.
> Sommando per $n=2,\dots,N$: $\displaystyle\sum_{n=2}^N\frac1{n^2}\le\int_1^N\frac{dx}{x^2}=1-\frac1N<1$.
> Quindi $S_N=1+\sum_{n=2}^N\frac1{n^2}<2$. Le somme parziali sono crescenti (addendi positivi) e limitate da $2$: la serie converge. L'integrale $\int_1^{+\infty}\frac{dx}{x^2}=1$ (formula (8.5), $\alpha=2$) dà la stessa maggiorazione uniforme.
