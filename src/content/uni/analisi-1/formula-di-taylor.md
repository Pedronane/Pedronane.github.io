---
title: Formula di Taylor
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

Argomento di [Analisi Matematica 1](/uni/analisi-1/), capitolo 6, slide 4-41 di 41. Lezioni del 17/11 (<span class="src">slide annotate</span>), del 18/11 (<span class="src">slide annotate</span>) e del 23/11 (<span class="src">slide annotate</span>). Viene dopo [Regole di derivazione](/uni/analisi-1/regole-di-derivazione/).

> [!abstract] Per l'esame
> - **Saper enunciare**: o(1) e $o(f(x))$ con il punto del limite sempre dichiarato; il polinomio di Taylor e di MacLaurin; la formula con resto di Peano (ipotesi: derivabile $n$ volte in $x_0$) e quella con resto di Lagrange ($n+1$ volte in $(a,b)$); gli sviluppi di MacLaurin di $e^x$, $\log(1+x)$, $\sin x$, $\cos x$, $(1+x)^\alpha$, $\arctan x$.
> - **Saper fare**: calcolare un limite sviluppando fino all'ordine del termine più basso del denominatore (il prof lo scrive sulla slide 34 e segna con un punto interrogativo rosso il limite sbagliato della slide 35); fare sostituzioni $y = g(x)$ solo se $g(x_0)$ è il centro dello sviluppo; sviluppare composizioni ($\log\cos x$, $\log(1+\sin x)$); scrivere il polinomio di Taylor in un punto $x_0 \neq 0$.
> - **Dove esce**: ogni scritto ha un limite con forma indeterminata da risolvere con Taylor; crocette sul significato di $o(\cdot)$ e sull'ordine di infinitesimo.

## Lezione

### Funzione infinitesima e o(1) (slide 4)

(<span class="src">17/11, slide 4</span>.)

> [!abstract] Definizione (funzione infinitesima)
> Sia $f : D \to \mathbb{R}$ e sia $x_0$ un punto di accumulazione per $D$ (o $x_0 = \pm\infty$). Si dice che $f$ è **infinitesima** per $x \to x_0$ se
> $$
> \lim_{x \to x_0} f(x) = 0.
> $$
> Per indicare una generica funzione infinitesima si scrive $f(x) = o(1)$ per $x \to x_0$.

**Leggila così**
- $x_0$ punto di accumulazione: un punto vicino al quale $D$ ha altri punti, così il limite ha senso; può essere anche $+\infty$ o $-\infty$.
- Infinitesima: una funzione il cui limite in $x_0$ è $0$.
- $o(1)$: non è un numero né una funzione precisa, è il nome di «una qualunque funzione infinitesima».
- Il punto $x_0$ va sempre dichiarato: $x^2 = o(1)$ per $x \to 0$ è vero, per $x \to +\infty$ è falso.

**Esempio.** $f(x) = x^2$ per $x \to 0$: $\lim_{x \to 0} x^2 = 0$, quindi $x^2 = o(1)$ per $x \to 0$.

> [!question]- Prova: vale $x^2 = o(1)$ per $x \to +\infty$?
> No. $\lim_{x \to +\infty} x^2 = +\infty \neq 0$, quindi non è infinitesima in quel punto.

### Esempi di o(1) e limite finito (slide 5)

(<span class="src">17/11, slide 5</span>.)

> [!abstract] Esempi e riscrittura del limite
> $x^2 = o(1)$ per $x \to 0$; $1 - \cos(x-3) = o(1)$ per $x \to 3$; $\frac1n = o(1)$ per $n \to +\infty$.
> $$
> \lim_{x \to x_0} f(x) = \ell \iff \lim_{x \to x_0}\bigl(f(x) - \ell\bigr) = 0 \iff f(x) - \ell = o(1) \iff f(x) = \ell + o(1) \text{ per } x \to x_0.
> $$

**Leggila così**
- $\ell$: il limite, un numero reale.
- $f(x) - \ell$: la distanza (con segno) tra $f$ e il suo limite; se $f \to \ell$ questa distanza è infinitesima.
- La tesi: avere limite $\ell$ vuol dire essere uguale a $\ell$ più un infinitesimo.

**Esempi del prof.**
- $1 - \cos(x-3)$ per $x \to 3$: posto $t = x - 3$, $t \to 0$ e $1 - \cos t \to 0$.
- $\frac1n$ per $n \to +\infty$: $\lim \frac1n = 0$.

> [!question]- Prova: scrivi $\lim_{x \to 2}(x+1) = 3$ con il simbolo o(1)
> $x + 1 = 3 + o(1)$ per $x \to 2$, perché $(x+1) - 3 = x - 2 \to 0$.

### o(1) per alleggerire un limite (slide 6)

(<span class="src">17/11, slide 6</span>.)

> [!abstract] Esempio
> $$
> \lim_{x \to 0}\frac{x^3 - 4x^2 + x}{x^4 + 2x^2 + x} = \lim_{x \to 0}\frac{x\bigl(1 + x^2 - 4x\bigr)}{x\bigl(1 + x^3 + 2x\bigr)} = \lim_{x \to 0}\frac{x(1 + o(1))}{x(1 + o(1))} = 1.
> $$

**Leggila così**
- Si raccoglie la potenza più bassa, $x$, sopra e sotto.
- Quello che resta dentro la parentesi è $1$ più un termine che va a $0$, cioè $1 + o(1)$.
- La tesi: il simbolo permette di scrivere solo il pezzo che conta e di nascondere il resto.

**Esempio del prof.** Numeratore: $x^3 - 4x^2 + x = x(x^2 - 4x + 1) = x(1 + o(1))$ perché $x^2 - 4x \to 0$. Denominatore: $x^4 + 2x^2 + x = x(x^3 + 2x + 1) = x(1 + o(1))$. Si semplifica $x$ e resta $\frac{1 + o(1)}{1 + o(1)} \to 1$.

> [!question]- Prova: calcola $\lim_{x \to 0}\frac{x^2 + 3x}{x^3 + x}$ raccogliendo
> $\frac{x(3 + x)}{x(1 + x^2)} = \frac{3 + o(1)}{1 + o(1)} \to 3$.

### Esercizio 1 della slide 6: limite a più infinito (slide 6)

(<span class="src">17/11, slide 6, pag. 7</span>.)

> [!abstract] Esercizio (1)
> $$
> \lim_{x \to +\infty}\sin\left(\frac{\pi x^4 - 3x^3 - \frac1x}{x^3\log_2\left(1 + 4^x\right)}\right)
> $$

**Leggila così**
- Prima il $\log_2$ del denominatore: $\log_2(1 + 4^x) = \log_2\bigl(4^x(1 + 4^{-x})\bigr) = 2x + \log_2(1 + 4^{-x})$, perché $\log_2 4^x = 2x$.
- Poi si raccoglie $x^4$ sopra e sotto.
- La tesi: la frazione dentro il seno tende a $\frac\pi2$ e $\sin\frac\pi2 = 1$.

**Esempio del prof.**
- Numeratore: $\pi x^4 - 3x^3 - \frac1x = x^4\left(\pi - \frac3x - \frac1{x^5}\right) = x^4(\pi + o(1))$ per $x \to +\infty$.
- Denominatore: $x^3\bigl(2x + \log_2(1 + 4^{-x})\bigr) = x^4\left(2 + \frac1x\log_2(1+4^{-x})\right) = x^4(2 + o(1))$, perché $4^{-x} \to 0$, quindi $\log_2(1 + 4^{-x}) \to 0$ e il fattore $\frac1x$ lo schiaccia ancora di più.
- Si semplifica $x^4$: il limite è $\sin\frac{\pi + o(1)}{2 + o(1)} = \sin\frac\pi2 = 1$, per la continuità del seno.

> [!question]- Prova: perché si può scambiare il limite con il seno?
> Il seno è una funzione continua, quindi $\lim \sin(g(x)) = \sin(\lim g(x))$ quando $\lim g(x)$ è un numero.

### Esercizio 2 della slide 6: limite di successione (slide 6)

(<span class="src">17/11, slide 6, pag. 8</span>.)

> [!abstract] Esercizio (2)
> $$
> \lim_{n \to +\infty}\frac{2^{1-n} + n\sqrt{n^2 + 1} - \log n^4}{n^3\sin\frac2n + n\cos n}
> $$

**Leggila così**
- Si raccoglie $n^2$ sopra e sotto e si riconosce ogni pezzo come $1 + o(1)$ o $2 + o(1)$.
- Il passo non ovvio è $n\sin\frac2n \to 2$, che viene dal limite notevole $\frac{\sin t}{t} \to 1$ con $t = \frac2n$.
- La tesi: il limite vale $\frac12$.

**Esempio del prof.**
- $n\sqrt{n^2+1} = n^2\sqrt{1 + \frac1{n^2}}$ e $\log n^4 = 4\log n$.
- Numeratore: $n^2\left(\frac{2^{1-n}}{n^2} + \sqrt{1 + \frac1{n^2}} - \frac{4\log n}{n^2}\right)$. Il primo e l'ultimo pezzo sono $o(1)$ (gerarchia degli infiniti), la radice è $1 + o(1)$: in tutto $n^2(1 + o(1))$.
- Denominatore: $n^3\sin\frac2n + n\cos n = n^2\left(n\sin\frac2n + \frac1n\cos n\right)$. Il primo pezzo tende a $2$; il secondo è una funzione limitata per un infinitesimo, quindi $o(1)$: in tutto $n^2(2 + o(1))$.
- Il limite è $\frac{1 + o(1)}{2 + o(1)} \to \frac12$.

> [!question]- Prova: perché $\frac1n\cos n = o(1)$?
> $\cos n$ è limitato tra $-1$ e $1$ e $\frac1n \to 0$: limitata per infinitesima è infinitesima.

### Algebra degli o piccoli (slide 7)

(<span class="src">17/11, slide 7</span>.)

> [!abstract] «Algebra degli o piccoli»
> Per $x \to x_0$ vale: $o(1) + o(1) = o(1)$; $o(1) \cdot o(1) = o(1)$; $\ell \cdot o(1) = o(1)$ (se $\ell \in \mathbb{R}$).

**Leggila così**
- Il segno $=$ qui non è un'uguaglianza tra numeri: vuol dire «la cosa a sinistra è una funzione del tipo scritto a destra».
- $\ell$: un numero fisso, non una funzione che cresce.
- La tesi: somma, prodotto e multiplo costante di infinitesimi sono ancora infinitesimi, perché è l'algebra dei limiti.

**Esempio.** Per $x \to 0$: $x^2 + \sin x$ è somma di due infinitesimi, quindi tende a $0 + 0 = 0$. E $5x$ è $\ell \cdot o(1)$ con $\ell = 5$.

> [!question]- Prova: $o(1)/o(1)$ è $o(1)$?
> No, non si può dire niente. Per $x \to 0$, $\frac{x}{x^2} = \frac1x$ tende a $\infty$, mentre $\frac{x^2}{x} = x$ tende a $0$: entrambi sono rapporti di infinitesimi.

### Riassumendo e confronto tra infinitesimi (slide 8)

(<span class="src">17/11, slide 8</span>.)

> [!abstract] Riassunto e confronto
> $\lim_{x \to x_0} f(x) = 0 \iff f(x) = o(1)$ e $\lim_{x \to x_0} f(x) = \ell \iff f(x) = \ell + o(1)$.
> Se $f$ e $g$ sono infinitesime per $x \to x_0$ (confronto tra infinitesimi):
> $$
> \lim_{x \to x_0}\frac{f(x)}{g(x)} = \begin{cases} 0 & f \text{ tende a zero più velocemente di } g\\ \infty & g \text{ tende a zero più velocemente di } f\\ \ell \in \mathbb{R},\ \ell \neq 0 & \text{stessa velocità.}\end{cases}
> $$

**Leggila così**
- $\frac fg$: il rapporto dice chi dei due arriva a $0$ prima.
- Se il rapporto va a $0$, il numeratore è molto più piccolo del denominatore.
- La tesi: tre casi, e il terzo (limite finito non nullo) è quello che si userà per l'ordine di infinitesimo.

**Esempio.** Per $x \to 0$, con $g(x) = x$: $f = x^2$ dà $\frac{x^2}{x} = x \to 0$ (più veloce); $f = 2x$ dà $2$ (stessa velocità); $f = \sqrt x$ dà $\frac{1}{\sqrt x} \to +\infty$ (più lenta).

> [!question]- Prova: $f = x^3$ e $g = x$ per $x \to 0$, chi va a zero più in fretta?
> $\frac{x^3}{x} = x^2 \to 0$: $f$ è più veloce.

### Il simbolo o(f(x)) (slide 9)

(<span class="src">17/11, slide 9</span>.)

> [!abstract] Definizione
> $$
> o\bigl(f(x)\bigr) = f(x) \cdot o(1) \quad \text{per } x \to x_0.
> $$
> Quindi $g(x) = o(f(x))$ per $x \to x_0$ $\iff$ $g(x) = f(x) \cdot o(1)$ $\iff$ $\frac{g(x)}{f(x)} = o(1)$ $\iff$ $\lim_{x \to x_0}\frac{g(x)}{f(x)} = 0$.

**Leggila così**
- $o(f(x))$: una qualunque funzione che si scrive come $f(x)$ per un infinitesimo.
- $g = o(f)$: il rapporto $\frac gf$ tende a $0$, cioè $g$ è trascurabile rispetto a $f$.
- Se $f$ e $g$ sono entrambe infinitesime, $g = o(f)$ vuol dire che $g$ tende a zero più velocemente di $f$.
- La tesi: «$g = o(f)$» è un modo corto di scrivere $\lim \frac gf = 0$.

**Esempio.** Per $x \to 0$: $x^3 = x^2 \cdot x = x^2 \cdot o(1) = o(x^2)$, e infatti $\lim_{x \to 0}\frac{x^3}{x^2} = 0$.

> [!question]- Prova: per $x \to 0$ vale $x = o(x^2)$?
> No: $\frac{x}{x^2} = \frac1x$ non tende a $0$. Vale il contrario, $x^2 = o(x)$.

### Esempi con o(f(x)) (slide 10)

(<span class="src">17/11, slide 10</span>.)

> [!abstract] Esempi
> Per $x \to 0$: $x^3 = o(x^2)$ e $x^n = o(x^{n-1})$; $\lim_{x \to 0}\frac{1 - \cos x}{x} = 0 \implies 1 - \cos x = o(x)$; $\lim_{x \to +\infty}x^n e^{-x} = 0$ per ogni $n \in \mathbb{N} \implies e^{-x} = o\left(\frac1{x^n}\right)$.
> Per $x \to +\infty$: $x^2 = x^3 \cdot \frac1x = x^3 \cdot o(1) = o(x^3)$ e $x^n = o(x^{n+1})$.

**Leggila così**
- Per $x \to 0$ la potenza più alta è la più piccola: $x^n$ è trascurabile rispetto a $x^{n-1}$.
- Per $x \to +\infty$ è il contrario: la potenza più alta è la più grande, quindi $x^n$ è trascurabile rispetto a $x^{n+1}$.
- $e^{-x} = o(x^{-n})$: l'esponenziale che decade batte ogni potenza.
- La tesi: per sapere chi è $o$ di chi si guarda sempre il limite del rapporto, e il verso dipende dal punto.

**Esempio del prof.** $1 - \cos x = o(x)$ per $x \to 0$: il limite $\lim_{x \to 0}\frac{1-\cos x}{x} = \lim_{x \to 0}\frac{1-\cos x}{x^2} \cdot x = \frac12 \cdot 0 = 0$.

> [!question]- Prova: per $x \to +\infty$ vale $x^5 = o(x^4)$?
> No: $\frac{x^5}{x^4} = x \to +\infty$. Vale $x^4 = o(x^5)$.

### Derivabilità riscritta con o piccolo (slide 12-14)

(<span class="src">17/11, slide 12</span>, <span class="src">slide 13</span>, <span class="src">slide 14</span>.)

> [!abstract] Definizione equivalente di derivabile
> Sia $f : (a,b) \to \mathbb{R}$ e $x_0 \in (a,b)$. $f$ è derivabile in $x_0$ se e solo se
> $$
> f(x) = f(x_0) + f'(x_0)(x - x_0) + o(x - x_0) \quad \text{per } x \to x_0.
> $$
> $T_1(x) = f(x_0) + f'(x_0)(x - x_0)$ è la retta tangente, la miglior approssimazione affine di $f$ vicino a $x_0$: l'errore $f(x) - T_1(x)$ è un infinitesimo di ordine superiore a $x - x_0$.

**Leggila così**
- $f'(x_0)$: la derivata, un numero.
- $T_1$: il polinomio di grado al più $1$ che ha lo stesso valore e la stessa derivata di $f$ in $x_0$.
- $o(x - x_0)$: l'errore, che tende a zero più velocemente di $x - x_0$.
- La tesi: avere la derivata e potersi approssimare con la tangente a meno di un errore trascurabile sono la stessa cosa.

**Esempio.** Se $f(x) = x^2$ e $x_0 = 1$: $f(1) = 1$, $f'(1) = 2$, quindi $x^2 = 1 + 2(x-1) + o(x-1)$. Infatti $x^2 - 1 - 2(x-1) = (x-1)^2 = o(x-1)$.

> [!note]- Dimostrazione
> Slide 12: $f$ derivabile in $x_0$ significa $\lim_{x \to x_0}\frac{f(x) - f(x_0)}{x - x_0} = f'(x_0)$. Si sposta $f'(x_0)$ a sinistra: $\lim\left(\frac{f(x) - f(x_0)}{x - x_0} - f'(x_0)\right) = 0$. Si porta tutto sotto lo stesso denominatore: $\lim\frac{f(x) - [f(x_0) + f'(x_0)(x-x_0)]}{x - x_0} = 0$. Con la definizione di $o(1)$ questo dice $\frac{f(x) - [f(x_0) + f'(x_0)(x - x_0)]}{x - x_0} = o(1)$, cioè la differenza tra $f$ e la tangente è $(x - x_0) \cdot o(1) = o(x - x_0)$.

> [!question]- Prova: scrivi $e^x$ come tangente più errore in $x_0 = 0$
> $f(0) = f'(0) = 1$, quindi $e^x = 1 + x + o(x)$ per $x \to 0$.

### Esempi con la tangente: seno e radice (slide 15)

(<span class="src">17/11, slide 15</span>.)

> [!abstract] Esempi
> $f(x) = \sin x$, $x_0 = 0$: $f(0) = 0$, $f'(x) = \cos x$, $f'(0) = 1$, quindi $\sin x = x + o(x)$ per $x \to 0$. Questo significa $\lim_{x \to 0}\frac{\sin x - x}{x} = 0$, cioè $\lim_{x \to 0}\frac{\sin x}{x} = 1$.
> $f(x) = \sqrt{1+x}$, $x_0 = 0$: $f(0) = 1$, $f'(x) = \frac1{2\sqrt{1+x}}$, $f'(0) = \frac12$, quindi $\sqrt{1+x} = 1 + \frac12 x + o(x)$.

**Leggila così**
- Si scrive sempre la stessa formula $f(x) = f(x_0) + f'(x_0)(x-x_0) + o(x-x_0)$ e si riempiono i numeri.
- La tesi: il limite notevole $\frac{\sin x}{x} \to 1$ è solo la derivata del seno in $0$.

**Esempio del prof.** Per $\sqrt{1+x}$ il conto è $f(0) = \sqrt1 = 1$; $f'(x) = \frac{1}{2\sqrt{1+x}}$; $f'(0) = \frac12$. Si inserisce in $T_1(x) = 1 + \frac12 x$.

> [!question]- Prova: scrivi $\log(1+x) = \ldots + o(x)$ per $x \to 0$
> $f(0) = 0$, $f'(x) = \frac1{1+x}$, $f'(0) = 1$: $\log(1+x) = x + o(x)$.

### Il coseno: due approssimazioni (slide 16)

(<span class="src">17/11, slide 16</span>.)

> [!abstract] Esempio
> $f(x) = \cos x$, $x_0 = 0$: $\cos x = 1 + o(x)$ per $x \to 0$. Dal limite notevole $\lim_{x \to 0}\frac{1 - \cos x}{x^2} = \frac12$ si ottiene anche
> $$
> \frac{\cos x - 1}{x^2} + \frac12 = o(1) \implies \cos x = 1 - \frac12 x^2 + o(x^2).
> $$
> La seconda approssimazione è migliore: $o(x^2)$ tende a zero più velocemente di $o(x)$.

**Leggila così**
- $\cos x = 1 + o(x)$: è la tangente, che è piatta perché $\cos'(0) = 0$.
- Dal limite notevole il rapporto $\frac{\cos x - 1}{x^2}$ tende a $-\frac12$, quindi differisce da $-\frac12$ per un infinitesimo.
- Moltiplicando per $x^2$ l'infinitesimo diventa $x^2 \cdot o(1) = o(x^2)$.
- La tesi: con un termine di grado $2$ in più l'errore è più piccolo.

**Esempio.** Per $x = 0.1$: $\cos 0.1 = 0.995004\ldots$; $1 + o(x)$ dà $1$, errore $5 \cdot 10^{-3}$; $1 - \frac12(0.1)^2 = 0.995$, errore $4 \cdot 10^{-6}$.

> [!question]- Prova: perché $\cos x = 1 + o(x)$ è meno informativa?
> Perché l'errore è solo trascurabile rispetto a $x$, mentre il termine mancante $-\frac12 x^2$ è già di ordine $2$: la stima con il termine in più è più precisa.

### Il problema: polinomi di grado n (slide 17)

(<span class="src">17/11, slide 17</span>.)

> [!abstract] Problema
> Data $f : (a,b) \to \mathbb{R}$ e $x_0 \in (a,b)$, si può approssimare $f$ vicino a $x_0$ con un polinomio $T_n(x)$ di grado $\le n$? Per $n=1$, $T_1$ ha le proprietà $T_1(x_0) = f(x_0)$ e $T_1'(x_0) = f'(x_0)$. Se $f$ è derivabile $n$ volte in $x_0$, il candidato $T_n$ deve avere
> $$
> T_n(x_0) = f(x_0),\ T_n'(x_0) = f'(x_0),\ \ldots,\ T_n^{(n)}(x_0) = f^{(n)}(x_0).
> $$

**Leggila così**
- $T_n$: il polinomio cercato, di grado al più $n$.
- $T_n^{(k)}(x_0)$: la derivata $k$-esima del polinomio calcolata in $x_0$.
- La tesi: il polinomio deve avere in $x_0$ lo stesso valore e le stesse prime $n$ derivate di $f$.

**Esempio (nostro).** Per $\cos x$ in $x_0 = 0$ con $n = 2$: servono $T_2(0) = 1$, $T_2'(0) = 0$, $T_2''(0) = -1$. Il polinomio $1 - \frac12 x^2$ le soddisfa: $T_2' = -x$ vale $0$ in $0$, $T_2'' = -1$.

> [!question]- Prova: quante condizioni servono per fissare un polinomio di grado $\le n$?
> $n + 1$: i coefficienti $a_0, \ldots, a_n$ sono $n + 1$ e ogni derivata da $0$ a $n$ ne fissa uno.

### Come si trovano i coefficienti (slide 18-19)

(<span class="src">17/11, slide 18</span>, <span class="src">slide 19</span>.)

> [!abstract] Calcolo dei coefficienti
> Si cerca $T_n(x) = \sum_{k=0}^n a_k(x - x_0)^k$ imponendo $T_n^{(m)}(x_0) = f^{(m)}(x_0)$. Per $1 \le m \le n$
> $$
> T_n^{(m)}(x) = \sum_{k=m}^n k(k-1)\cdots(k-m+1)\,a_k(x-x_0)^{k-m} \implies T_n^{(m)}(x_0) = m!\,a_m = f^{(m)}(x_0).
> $$
> L'unico polinomio di grado $\le n$ con tutte le derivate fino all'ordine $n$ uguali a quelle di $f$ in $x_0$ ha $a_k = \frac{f^{(k)}(x_0)}{k!}$.

**Leggila così**
- $(x - x_0)^k$: potenze della distanza da $x_0$, così il valore in $x_0$ le azzera tutte tranne la costante.
- Derivando $m$ volte il termine $a_k(x-x_0)^k$ si ottiene $k(k-1)\cdots(k-m+1)a_k(x-x_0)^{k-m}$.
- In $x = x_0$ sopravvive solo il termine con $k = m$, perché gli altri hanno ancora una potenza positiva di $(x-x_0)$; per $k = m$ il fattore è $m!$.
- La tesi: $a_m = \frac{f^{(m)}(x_0)}{m!}$, e non ci sono altri polinomi che vanno bene.

**Esempio del prof ($n = 4$).** $T_4(x) = a_0 + a_1(x-x_0) + a_2(x-x_0)^2 + a_3(x-x_0)^3 + a_4(x-x_0)^4$.
- $T_4(x_0) = a_0$, quindi $a_0 = f(x_0)$.
- $T_4'(x) = a_1 + 2a_2(x-x_0) + 3a_3(x-x_0)^2 + 4a_4(x-x_0)^3$, quindi $T_4'(x_0) = a_1 = f'(x_0)$.
- $T_4''(x) = 2a_2 + 6a_3(x-x_0) + 12a_4(x-x_0)^2$, quindi $2a_2 = f''(x_0)$ e $a_2 = \frac12 f''(x_0)$.
- $T_4'''(x_0) = 6a_3 = f'''(x_0)$, quindi $a_3 = \frac16 f'''(x_0)$.

> [!question]- Prova: coefficienti di $T_3$ con $f(1) = 2$, $f'(1) = 3$, $f''(1) = 4$, $f'''(1) = 12$
> $a_0 = 2$, $a_1 = 3$, $a_2 = \frac42 = 2$, $a_3 = \frac{12}{6} = 2$.

### Polinomio di Taylor e di MacLaurin (slide 20)

(<span class="src">17/11, slide 20</span>.)

> [!abstract] Definizione (polinomio di Taylor)
> Sia $f : (a,b) \to \mathbb{R}$ derivabile $n$ volte in un punto $x_0$. Il polinomio
> $$
> T_n(x) = \sum_{k=0}^n \frac{f^{(k)}(x_0)}{k!}(x - x_0)^k
> $$
> si dice **polinomio di Taylor di ordine $n$** di $f$ di **centro** $x_0$. Se $x_0 = 0$ si dice **polinomio di MacLaurin**.
> Esplicitamente: $T_n(x) = f(x_0) + f'(x_0)(x-x_0) + \frac12 f''(x_0)(x-x_0)^2 + \frac16 f'''(x_0)(x-x_0)^3 + \ldots + \frac{f^{(n)}(x_0)}{n!}(x-x_0)^n$.

**Leggila così**
- $f^{(k)}(x_0)$: la derivata $k$-esima di $f$ in $x_0$ (con $f^{(0)} = f$).
- $k!$: il fattoriale, $k! = 1\cdot 2\cdots k$ e $0! = 1$.
- Ordine $n$: la massima potenza che compare; il grado effettivo può essere minore se qualche coefficiente è $0$.
- Centro $x_0$: il punto attorno a cui si sviluppa e che compare in $(x - x_0)$.
- La tesi: Taylor è la somma dei coefficienti trovati sopra; MacLaurin è il caso con centro $0$.

**Esempio.** $f(x) = e^{2x}$ in $x_0 = 0$ con $n = 2$: $f(0) = 1$, $f'(0) = 2$, $f''(0) = 4$, quindi $T_2(x) = 1 + 2x + 2x^2$.

> [!question]- Prova: il polinomio di Taylor di ordine $3$ può avere grado $2$?
> Sì, se $f'''(x_0) = 0$: il termine di grado $3$ sparisce. Per $\sin x$ in $0$ con $n=2$ si ha $T_2 = x$, di grado $1$.

### MacLaurin di e^x (slide 21)

(<span class="src">17/11, slide 21</span>.)

> [!abstract] Polinomio di MacLaurin di $e^x$
> $f(x) = e^x$, $x_0 = 0$: $f(0) = 1$, $f'(0) = 1$, $f''(0) = 1$, $\ldots$, $f^{(n)}(0) = 1$ per ogni $n$.
> $$
> T_n(x) = 1 + x + \frac12 x^2 + \frac{1}{3!}x^3 + \frac1{4!}x^4 + \ldots + \frac1{n!}x^n.
> $$

**Leggila così**
- $e^x$ coincide con tutte le sue derivate, quindi ogni derivata in $0$ vale $e^0 = 1$.
- Il coefficiente di $x^k$ è $\frac{1}{k!}$.
- La tesi: il polinomio di $e^x$ è la somma delle potenze di $x$ divise per il fattoriale.

**Esempio del prof.** $a_k = \frac{f^{(k)}(0)}{k!} = \frac1{k!}$: $a_0 = 1$, $a_1 = 1$, $a_2 = \frac12$, $a_3 = \frac16$, $a_4 = \frac1{24}$.

> [!question]- Prova: scrivi $T_3$ di $e^x$ in $0$
> $T_3(x) = 1 + x + \frac12 x^2 + \frac16 x^3$.

### MacLaurin di log(1+x) (slide 21)

(<span class="src">17/11, slide 21</span>, <span class="src">pag. 25</span>.)

> [!abstract] Polinomio di MacLaurin di $\log(1+x)$
> $f(x) = \log(1+x)$, $x_0 = 0$: $f'(x) = \frac1{1+x}$, $f''(x) = -\frac1{(1+x)^2}$, $f'''(x) = \frac2{(1+x)^3}$, $f^{(n)}(x) = \frac{(n-1)!\,(-1)^{n+1}}{(1+x)^n}$.
> In $0$: $f(0) = 0$, $f'(0) = 1$, $f''(0) = -1$, $f'''(0) = 2$, $\ldots$, $f^{(n)}(0) = (n-1)!\,(-1)^{n+1}$.

**Leggila così**
- $f(0) = \log 1 = 0$: per questo manca il termine costante.
- Il fattore $(n-1)!$ cresce con $n$ ma nel coefficiente si divide per $n!$.
- La tesi: i coefficienti sono $a_k = \frac{(-1)^{k+1}}{k}$, con segni alternati.

**Esempio del prof.** $a_0 = 0$, $a_1 = 1$, $a_2 = -\frac12$, $a_3 = \frac{2}{3!} = \frac{2}{3\cdot2} = \frac13$, $a_4 = \frac{-3!}{4!} = -\frac{3!}{4\cdot 3!} = -\frac14$, e in generale $a_k = \frac{(-1)^{k+1}}{k}$. Quindi
$$
T_n(x) = x - \frac12 x^2 + \frac13 x^3 - \frac14 x^4 + \frac15 x^5 + \ldots + \frac{(-1)^{n+1}}{n}x^n.
$$

> [!question]- Prova: scrivi $T_3$ di $\log(1+x)$ in $0$
> $T_3(x) = x - \frac12 x^2 + \frac13 x^3$.

### MacLaurin di sin x e cos x (slide 22)

(<span class="src">18/11, slide 22</span>, <span class="src">pag. 4</span>.)

> [!abstract] Polinomio di MacLaurin di $\sin x$
> $f(x) = \sin x$, $x_0 = 0$: $f(0) = 0$, $f'(x) = \cos x$ con $f'(0) = 1$, $f''(x) = -\sin x$ con $f''(0) = 0$, $f'''(x) = -\cos x$ con $f'''(0) = -1$, e $f^{(n)}(x) = f^{(n-4)}(x)$ per $n \ge 4$.
> $$
> a_k = \begin{cases}0 & k \text{ pari}\\ \dfrac{(-1)^m}{(2m+1)!} & k = 2m+1 \text{ dispari}\end{cases} \qquad T_n(x) = x - \frac1{3!}x^3 + \frac1{5!}x^5 - \frac1{7!}x^7 + \ldots
> $$

**Leggila così**
- Le derivate del seno si ripetono ogni $4$: $\sin,\ \cos,\ -\sin,\ -\cos$.
- In $0$ i valori sono $0, 1, 0, -1$ e poi ricominciano, quindi i coefficienti di grado pari sono $0$.
- $k = 2m + 1$: i gradi dispari scritti con un indice $m = 0, 1, 2, \ldots$; il segno $(-1)^m$ alterna.
- La tesi: il seno ha solo potenze dispari, con segni alternati e fattoriali al denominatore.

**Esempio del prof (ricapitolando).** Per $n$ dispari $T_n(x) = x - \frac{1}{3!}x^3 + \frac1{5!}x^5 + \ldots = \sum_{k=0}^{(n-1)/2}\frac{(-1)^k}{(2k+1)!}x^{2k+1}$. Il coseno ($x_0 = 0$) il prof lo lascia da verificare a casa: $T_n(x) = 1 - \frac1{2!}x^2 + \frac1{4!}x^4 - \frac1{6!}x^6 + \ldots = \sum_{k=0}^{n/2}\frac{(-1)^k}{(2k)!}x^{2k}$ per $n$ pari.

> [!question]- Prova: verifica il coefficiente di $x^4$ nel coseno
> $f^{(4)}(x) = \cos x$, $f^{(4)}(0) = 1$, quindi $a_4 = \frac1{4!} = \frac1{24}$.

### Esercizio: Taylor di log x centrato in 2 (slide 23)

(<span class="src">18/11, slide 23</span>.)

> [!abstract] Esercizio
> Calcolare il polinomio di Taylor delle seguenti funzioni: 1) $f(x) = \frac1{1+e^x}$, ordine $3$, centro $x_0 = 0$ (per casa, la soluzione è nella pagina degli esercizi); 2) $f(x) = \log x$, ordine $3$, centro $x_0 = 2$.

**Leggila così**
- Centro $2$: le potenze sono di $(x-2)$, non di $x$.
- Per $f(x) = \log x$ non basta la tabella di $\log(1+x)$: bisogna derivare di nuovo e valutare in $2$.
- La tesi: si derivano fino a $f'''$ e si usa $a_k = \frac{f^{(k)}(2)}{k!}$.

**Esempio del prof.**
- $f(2) = \log 2$, $f'(x) = \frac1x$, $f'(2) = \frac12$.
- $f''(x) = -\frac1{x^2}$, $f''(2) = -\frac14$.
- $f'''(x) = \frac{2}{x^3}$, $f'''(2) = \frac28 = \frac14$.
- $a_0 = \log 2$, $a_1 = \frac12$, $a_2 = -\frac14 \cdot \frac12 = -\frac18$, $a_3 = \frac14 \cdot \frac16 = \frac1{24}$.
- $T_3(x) = \log 2 + \frac12(x-2) - \frac18(x-2)^2 + \frac1{24}(x-2)^3$.

> [!question]- Prova: scrivi $T_1$ di $\log x$ in $x_0 = 2$ e dì cosa rappresenta
> $T_1(x) = \log 2 + \frac12(x-2)$: è la retta tangente al grafico di $\log x$ nel punto $(2, \log 2)$.

### Formula di Taylor con resto di Peano (slide 25-26)

(<span class="src">18/11, slide 25</span>, <span class="src">slide 26</span>.)

> [!abstract] Teorema (formula di Taylor con resto di Peano)
> Sia $f : (a,b) \to \mathbb{R}$ derivabile $n$ volte ($n \ge 1$) in un punto $x_0 \in (a,b)$. Allora
> $$
> f(x) = \sum_{k=0}^n \frac{f^{(k)}(x_0)}{k!}(x-x_0)^k + o\bigl((x-x_0)^n\bigr) \quad \text{per } x \to x_0.
> $$

**Leggila così**
- La somma è $T_n(x)$, il polinomio di Taylor.
- $o((x-x_0)^n)$: l'errore, che tende a zero più velocemente di $(x-x_0)^n$ per $x \to x_0$.
- «Derivabile $n$ volte in $x_0$»: basta questo, non serve che le derivate siano continue.
- Attenzione (prof): il resto di Peano non dà una stima quantitativa dell'errore in un punto $x \neq x_0$, per quanto vicino a $x_0$. Dà solo l'ordine con cui l'errore va a zero.
- La tesi: $f(x) = T_n(x) + o((x - x_0)^n)$.

**Esempio.** Per $n=1$ è la definizione di derivata: $f(x) = f(x_0) + f'(x_0)(x - x_0) + o(x - x_0)$, già vista alla slide 12.

> [!question]- Prova: cosa non permette di dire il resto di Peano?
> Non permette di dire quanto vale l'errore in un punto fissato $x \neq x_0$, per esempio con quante cifre decimali è corretto $T_n(0.1)$: dice solo come l'errore tende a $0$ per $x \to x_0$.

### Dimostrazione del resto di Peano per n = 2 (slide 27)

(<span class="src">18/11, slide 27</span>.)

> [!abstract] Dimostrazione (slide 27)
> Il caso $n = 1$ è equivalente alla definizione di funzione derivabile in $x_0$. Dimostriamo soltanto il caso $n = 2$.

**Leggila così**
- Il caso $n = 2$ da dimostrare: se $f$ è derivabile due volte in $x_0$, allora $f(x) = f(x_0) + f'(x_0)(x-x_0) + \frac12 f''(x_0)(x-x_0)^2 + o((x-x_0)^2)$.
- La pagina del PDF è vuota: la dimostrazione del prof non è nelle slide. Quella sotto è la nostra, con De L'Hôpital.

> [!note]- Dimostrazione
> Sia $N(x) = f(x) - f(x_0) - f'(x_0)(x-x_0) - \frac12 f''(x_0)(x-x_0)^2$. Bisogna provare $\lim_{x \to x_0}\frac{N(x)}{(x-x_0)^2} = 0$. Numeratore e denominatore tendono a $0$ e sono derivabili vicino a $x_0$ (esiste $f''(x_0)$, quindi $f'$ è definita in un intorno). Per De L'Hôpital basta il limite del rapporto delle derivate: $\frac{N'(x)}{2(x-x_0)} = \frac12\cdot\frac{f'(x) - f'(x_0) - f''(x_0)(x-x_0)}{x - x_0} = \frac12\left(\frac{f'(x) - f'(x_0)}{x-x_0} - f''(x_0)\right)$. Per definizione di $f''(x_0)$ il rapporto incrementale tende a $f''(x_0)$, quindi il limite vale $0$. Dunque $\lim \frac{N(x)}{(x-x_0)^2} = 0$, cioè $N(x) = o((x-x_0)^2)$.

> [!question]- Prova: quale ipotesi su $f$ serve per il caso $n = 2$?
> $f$ derivabile due volte in $x_0$: esiste $f''(x_0)$, quindi $f'$ esiste in un intorno di $x_0$ ed è derivabile in $x_0$.

### Esempio: il seno e i suoi polinomi (slide 28)

(<span class="src">18/11, slide 28</span>.)

> [!abstract] Esempio: $f(x) = \sin x$
> $$
> \sin x = \sum_{k=0}^n \frac{(-1)^k}{(2k+1)!}x^{2k+1} + o\bigl(x^{2n+2}\bigr) \quad \text{per } x \to 0.
> $$
> I grafici mostrano $\sin x \approx x$ ($n=0$), $x - \frac{x^3}{6}$ ($n=1$), $x - \frac{x^3}6 + \frac{x^5}{120}$ ($n=2$), $x - \frac{x^3}6 + \frac{x^5}{120} - \frac{x^7}{5040}$ ($n=3$).

**Leggila così**
- $n$: quanti termini si tengono; ogni $n$ in più aggiunge due gradi.
- $o(x^{2n+2})$: il resto, con un grado in più di quello che dice Peano: il termine successivo ha grado $2n+3$ e il termine di grado $2n+2$ vale $0$.
- La tesi: più termini si tengono, più il polinomio aderisce al seno vicino a $0$ (i grafici si schiacciano sul seno).

**Esempio (nostro).** In $x = 0.5$: $\sin 0.5 = 0.479426$; $T_1 = 0.5$ (errore $2 \cdot 10^{-2}$); $T_3 = 0.479167$ (errore $3 \cdot 10^{-4}$); $T_5 = 0.479427$ (errore $2 \cdot 10^{-6}$).

> [!question]- Prova: quale polinomio ha $\sin x \approx x - \frac{x^3}6$?
> Quello con $n=1$ nella formula della slide, cioè $T_3$.

### Formula di Taylor con resto di Lagrange (slide 29)

(<span class="src">18/11, slide 29</span>.)

> [!abstract] Teorema (formula di Taylor con resto di Lagrange)
> Sia $f : (a,b) \to \mathbb{R}$, $x_0 \in (a,b)$, $f$ derivabile $n+1$ volte in $(a,b)$. Allora per ogni $x \in (a,b)$, $x \neq x_0$ esiste un punto $\xi$ compreso tra $x_0$ e $x$ tale che
> $$
> f(x) = \sum_{k=0}^n\frac{f^{(k)}(x_0)}{k!}(x-x_0)^k + \frac{f^{(n+1)}(\xi)}{(n+1)!}(x-x_0)^{n+1}.
> $$
> Il punto $\xi$ dipende da $x$, $x_0$ e $n$. Per $n = 0$ si ottiene $f(x) = f(x_0) + f'(\xi)(x-x_0)$, il teorema di Lagrange.

**Leggila così**
- «Fissato $x$», poi esiste $\xi$: il punto $\xi$ cambia con $x$ (prof, a voce sulla slide: «ξ dipende da x»).
- $\frac{f^{(n+1)}(\xi)}{(n+1)!}(x-x_0)^{n+1}$: l'errore esatto, con una derivata di ordine $n+1$ calcolata in un punto sconosciuto.
- Differenza con Peano: qui l'ipotesi è più forte ($n+1$ volte in tutto $(a,b)$), la tesi è un'uguaglianza esatta.
- La tesi: l'errore è espresso con $f^{(n+1)}$ in un punto intermedio.

**Esempio.** Con $n = 0$ e $f(x) = x^2$, $x_0 = 0$, $x = 2$: $4 = 0 + f'(\xi)\cdot2 = 2\xi \cdot 2$, quindi $\xi = 1$, compreso tra $0$ e $2$.

> [!question]- Prova: cosa si ottiene da Lagrange con $n = 0$?
> $f(x) = f(x_0) + f'(\xi)(x - x_0)$ per un $\xi$ tra $x_0$ e $x$: è il teorema di Lagrange sul valor medio.

### Stima dell'errore e calcolo di √e (slide 30)

(<span class="src">18/11, slide 30</span>.)

> [!abstract] Stima quantitativa dell'errore
> Dal resto di Lagrange: $f(x) = T_n(x) + \frac{f^{(n+1)}(\xi)}{(n+1)!}(x-x_0)^{n+1}$, quindi
> $$
> |f(x) - T_n(x)| \le \frac1{(n+1)!}\sup_{t \in [a,b]}\left|f^{(n+1)}(t)\right|\,|x-x_0|^{n+1}.
> $$
> **Esempio.** Calcolare il valore approssimato di $\sqrt e$ con un errore di ordine $10^{-3}$.

**Leggila così**
- $\sup|f^{(n+1)}|$: il massimo valore possibile della derivata $(n+1)$-esima, che sostituisce il punto sconosciuto $\xi$.
- L'intervallo del sup è quello tra $x_0$ e $x$ (la slide scrive $[a,b]$, il prof nell'esempio usa $[0,\frac12]$).
- La tesi: Lagrange permette di dire quante cifre sono giuste.

**Esempio del prof.** $\sqrt e = e^{1/2}$, $f(x) = e^x$, $x_0 = 0$, $x = \frac12$, $T_n(x) = 1 + x + \frac{x^2}2 + \ldots + \frac{x^n}{n!}$.
- Si cerca $n$ con $\sup_{t \in [0,\frac12]}\frac{e^t}{(n+1)!}\left(\frac12\right)^{n+1} \le 10^{-3}$, perché $f^{(n+1)} = f = e^t$.
- Per monotonia dell'esponenziale $\sup_{[0,\frac12]}e^t \le e^1 \le 3$: basta $\frac{3}{(n+1)!}\left(\frac12\right)^{n+1} \le 10^{-3}$.
- Il prof prova $n = 5$ e trova $\frac1{6!}\left(\frac12\right)^6\cdot 3 \le 10^{-3}$, e quindi $|\sqrt e - T_5(\frac12)| \le 10^{-3}$ con $T_5(\frac12) = 1 + \frac12 + \frac18 + \frac1{3!}\frac18 + \frac1{4!}\frac1{16} + \frac1{5!}\frac1{32} = \frac{6331}{3840} \approx 1.64870$.
- **Correzione**: il prof scrive $\frac{3}{4200}$, ma $\frac{3}{6!\cdot2^6} = \frac{3}{46080} = \frac1{15360} \approx 6.5\cdot10^{-5}$. Inoltre $n = 5$ non è il più piccolo: per $n = 4$ si ha $\frac{3}{5!\cdot2^5} = \frac1{1280} \approx 7.8\cdot10^{-4} < 10^{-3}$, mentre per $n = 3$ si ha $\frac1{128} \approx 7.8\cdot10^{-3}$. Con $n = 4$, $T_4(\frac12) = \frac{211}{128} \approx 1.64844$ (vero valore $\sqrt e \approx 1.64872$).

> [!question]- Prova: perché si maggiora $e^t$ con $3$?
> Si vuole un numero che non dipende da $t$: $e^t \le e^{1/2} \le e < 3$ per $t \in [0, \frac12]$, e il numero $3$ è comodo per i conti.

### Gli sviluppi di MacLaurin fondamentali (slide 32)

(<span class="src">18/11, slide 32</span>.)

> [!abstract] Sviluppi di MacLaurin fondamentali
> Per $x \to 0$ valgono gli sviluppi delle funzioni elementari:
> $$
> e^x = \sum_{k=0}^n\frac{x^k}{k!} + o(x^n), \qquad \log(1+x) = \sum_{k=1}^n\frac{(-1)^{k-1}}{k}x^k + o(x^n),
> $$
> $$
> \sin x = \sum_{k=0}^n\frac{(-1)^k}{(2k+1)!}x^{2k+1} + o(x^{2n+2}), \qquad \cos x = \sum_{k=0}^n\frac{(-1)^k}{(2k)!}x^{2k} + o(x^{2n+1}),
> $$
> $$
> (1+x)^\alpha = \sum_{k=0}^n\binom\alpha k x^k + o(x^n), \qquad \arctan x = \sum_{k=0}^n\frac{(-1)^k}{2k+1}x^{2k+1} + o(x^{2n+1}).
> $$

**Leggila così**
- Sono le formule di Peano con centro $0$, scritte per le funzioni elementari.
- Il resto cambia: per $\sin$ e $\cos$ si può scrivere un grado in più perché il termine successivo è nullo.
- La tesi: da qui in poi si usano queste formule senza ricalcolare le derivate.

| funzione | sviluppo fino al grado 4 o 5 (per $x \to 0$) |
|---|---|
| $e^x$ | $1 + x + \frac{x^2}{2} + \frac{x^3}{6} + \frac{x^4}{24} + o(x^4)$ |
| $\log(1+x)$ | $x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} + o(x^4)$ |
| $\sin x$ | $x - \frac{x^3}{6} + \frac{x^5}{120} + o(x^6)$ |
| $\cos x$ | $1 - \frac{x^2}{2} + \frac{x^4}{24} + o(x^5)$ |
| $\arctan x$ | $x - \frac{x^3}{3} + \frac{x^5}{5} + o(x^6)$ |
| $(1+x)^\alpha$ | $1 + \alpha x + \frac{\alpha(\alpha-1)}{2}x^2 + \frac{\alpha(\alpha-1)(\alpha-2)}{6}x^3 + o(x^3)$ |
| $\tan x$ | $x + \frac{x^3}{3} + o(x^4)$ |

> [!question]- Prova: scrivi $\sin x$ fino a $o(x^4)$
> $\sin x = x - \frac{x^3}{6} + o(x^4)$, perché il termine di grado $4$ è nullo.

### Il binomio (1+x)^α e i casi particolari (slide 33)

(<span class="src">18/11, slide 33</span>.)

> [!abstract] Sviluppo del binomio e casi particolari
> $$
> (1+x)^\alpha = \sum_{k=0}^n\binom\alpha k x^k + o(x^n), \qquad \binom\alpha k = \frac{\alpha(\alpha-1)(\alpha-2)\cdots(\alpha-k+1)}{k!}.
> $$
> Casi particolari: $(1+x)^{-1} = \frac1{1+x} = 1 - x + x^2 - x^3 + x^4 + \ldots + (-1)^nx^n + o(x^n)$ e $\sqrt{1+x} = 1 + \frac12 x - \frac18 x^2 + \frac1{16}x^3 + o(x^3)$.

**Leggila così**
- $\alpha$: un esponente reale qualunque, anche negativo o frazionario.
- $\binom\alpha k$: il coefficiente binomiale generalizzato, un prodotto di $k$ fattori che scendono da $\alpha$, diviso $k!$.
- La tesi: per $\alpha \in \mathbb{N}$ il prodotto si ferma e dà il binomio di Newton; per gli altri $\alpha$ la somma non termina.

**Esempio del prof ($\sqrt{1+x}$, $\alpha = \frac12$).**
- $\binom{1/2}{1} = \frac12$.
- $\binom{1/2}{2} = \frac{\frac12\cdot\left(-\frac12\right)}{2} = -\frac18$.
- $\binom{1/2}{3} = \frac{\frac12\cdot\left(-\frac12\right)\cdot\left(-\frac32\right)}{6} = \frac{3/8}{6} = \frac1{16}$.

> [!question]- Prova: sviluppa $\frac1{\sqrt{1+x}}$ fino a $x^2$
> $\alpha = -\frac12$: $\binom{-1/2}{1} = -\frac12$ e $\binom{-1/2}{2} = \frac{(-\frac12)(-\frac32)}{2} = \frac38$. Quindi $1 - \frac12 x + \frac38 x^2 + o(x^2)$.

### Esercizio: polinomio di MacLaurin di tan x (slide 33)

(<span class="src">18/11, slide 33, pag. 22</span>.)

> [!abstract] Esercizio
> Calcolare il polinomio di MacLaurin di ordine $n = 3$ della funzione $f(x) = \tan x$.

**Leggila così**
- Si calcolano le derivate fino alla terza e si valutano in $0$.
- La derivata di $\tan$ è $\frac1{\cos^2x}$; poi si usa la regola del quoziente.
- La tesi: $T_3(x) = x + \frac13x^3$.

**Esempio del prof.**
- $f(0) = 0$; $f'(x) = \frac1{\cos^2x}$, $f'(0) = 1$.
- $f''(x) = \frac{2\sin x}{\cos^3x}$, $f''(0) = 0$.
- $f'''(x) = \frac{2\cos^4x + 6\sin^2x\cos^2x}{\cos^6x}$, e il prof scrive $\frac{2\cos^4x - 2\sin x(-3\sin x\cos^2x)}{\cos^6x}$: $f'''(0) = 2$.
- $T_3(x) = 0 + x + 0 + \frac26x^3 = x + \frac13x^3$.
- **Correzione**: il prof scrive $T_3(x) = x - \frac13x^3$. Il coefficiente $\frac{f'''(0)}{3!} = +\frac13$, quindi il segno è $+$.

> [!question]- Prova: perché in $\tan x$ mancano i termini di grado pari?
> Perché $\tan$ è dispari: $f(-x) = -f(x)$, e i coefficienti dei gradi pari devono essere $0$ ($f''(0) = 0$ lo conferma).

### Limite con Taylor: (sin x − x)/x³ (slide 34)

(<span class="src">23/11, slide 34</span>.)

> [!abstract] Esempio
> $$
> \lim_{x \to 0}\frac{\sin x - x}{x^3}.
> $$

**Leggila così**
- Il denominatore è $x^3$: bisogna che il numeratore sia sviluppato fino all'ordine $3$ (prof: «siccome al denominatore c'è $x^3$, sarà sufficiente sviluppare il numeratore fino all'ordine 3»).
- Il numeratore è $\sin x - x$ e lo sviluppo del seno fino a $x^3$ è noto.
- La tesi: il limite vale $-\frac16$.

**Esempio del prof.**
- $\sin x = x - \frac{x^3}{3!} + o(x^3)$.
- Quindi $\sin x - x = -\frac{x^3}{3!} + o(x^3)$.
- $\lim_{x \to 0}\frac{-\frac{x^3}{3!} + o(x^3)}{x^3} = \lim\left(-\frac16 + o(1)\right) = -\frac16$.

> [!question]- Prova: calcola $\lim_{x \to 0}\frac{e^x - 1 - x}{x^2}$
> $e^x - 1 - x = \frac{x^2}{2} + o(x^2)$, quindi il limite vale $\frac12$.

### Come sbagliare i limiti (slide 35)

(<span class="src">23/11, slide 35</span>.)

> [!abstract] Esempio: come sbagliare i limiti
> Calcolare il limite $\displaystyle\lim_{x \to 0}\frac{x^3 + \sin x - x}{2x^3 + x^4}$. Poiché $\sin x = x + o(x)$ per $x \to 0$, abbiamo
> $$
> \lim_{x \to 0}\frac{x^3 + x - x}{2x^3 + x^4} = \lim_{x \to 0}\frac{x^3}{2x^3 + x^4} = \frac12.
> $$

**Leggila così**
- Il calcolo della slide è **sbagliato** e il prof lo segna con un punto interrogativo rosso: lo sviluppo $\sin x = x + o(x)$ nasconde il termine $x^3$.
- $o(x)$ è trascurabile rispetto a $x$, ma non rispetto a $x^3$: qui il denominatore è di ordine $3$, quindi l'errore $o(x)$ può valere tanto quanto $x^3$.
- La tesi: lo sviluppo va tenuto fino all'ordine del termine più basso del denominatore.

**Esempio del prof (giusto).**
- $\sin x = x - \frac{x^3}{6} + o(x^3)$.
- Numeratore: $x^3 + x - \frac{x^3}6 - x + o(x^3) = \frac56x^3 + o(x^3)$.
- Denominatore: $2x^3 + x^4 = 2x^3(1 + o(1))$.
- Limite: $\frac{\frac56x^3 + o(x^3)}{2x^3(1+o(1))} \to \frac56\cdot\frac12 = \frac5{12}$.

> [!question]- Prova: perché $\frac12$ è sbagliato?
> Perché $o(x)$ nel numeratore non è piccolo rispetto a $x^3$ al denominatore: lo sviluppo andava portato a $o(x^3)$, e il termine $-\frac{x^3}6$ cambia il risultato da $\frac12$ a $\frac5{12}$.

### Sostituzioni: lo sviluppo di e^(x²) (slide 36)

(<span class="src">18/11, slide 36, pag. 26</span>.)

> [!abstract] Sostituzioni nella formula di Taylor
> Conoscendo gli sviluppi di Taylor delle funzioni elementari, è possibile ricavare altri sviluppi con opportune sostituzioni. Ricordando $e^x = 1 + x + \frac{x^2}2 + \frac{x^3}6 + \ldots + \frac{x^n}{n!} + o(x^n)$ per $x \to 0$, ricaviamo gli sviluppi per $x \to 0$ di $e^{x^2}$, $e^{2x+3}$.

**Leggila così**
- Posto $y = x^2$ si sviluppa $e^y$ attorno a $y = 0$.
- Si può fare perché se $x = 0$ allora $y = 0$: il punto $y_0$ è il centro dello sviluppo noto.
- La tesi: nello sviluppo di $e^y$ si sostituisce $y$ con $x^2$.

**Esempio del prof.**
- $y = x^2$: $e^y = 1 + y + \frac12y^2 + \frac1{3!}y^3 + o(y^3)$.
- Sostituendo: $e^{x^2} = 1 + x^2 + \frac12x^4 + \frac1{3!}x^6 + o(x^6)$.

> [!question]- Prova: sviluppa $e^{-x}$ fino a $x^3$
> $y = -x$: $e^{-x} = 1 - x + \frac{x^2}2 - \frac{x^3}6 + o(x^3)$.

### Sostituzioni: e^(2x+3) e il centro (slide 36)

(<span class="src">18/11, slide 36, pag. 27</span>.)

> [!abstract] Caso $e^{2x+3}$
> $e^{2x+3} = e^3 e^{2x}$, con $e^3$ costante. Il prof avverte: se si pone $y = 2x+3$ per $x = 0$ si ha $y_0 = 3$, e bisognerebbe sviluppare $e^y$ attorno a $y_0 = 3$, non attorno a $0$. Il polinomio di Taylor di $e^{2x+3}$ centrato in $x = 0$ è $e^3$ per il polinomio di Taylor di $e^{2x}$ centrato in $x = 0$.

**Leggila così**
- Lo sviluppo di $e^y$ che si conosce è centrato in $y = 0$.
- Con $y = 2x + 3$ il centro $x_0 = 0$ corrisponde a $y_0 = 3 \neq 0$: la sostituzione diretta non è lecita.
- Si separa la costante, $e^{2x+3} = e^3\cdot e^{2x}$, e poi si pone $y = 2x$, che vale $0$ per $x=0$.
- La tesi: la sostituzione si fa solo quando $g(x_0)$ è il centro dello sviluppo.

**Esempio del prof.** $y = 2x$:
$$
e^{2x+3} = e^3\left(1 + 2x + \frac12(2x)^2 + \frac16(2x)^3 + \ldots\right) = e^3 + 2e^3x + 2e^3x^2 + \frac{8e^3}{6}x^3 + \ldots
$$
Il coefficiente di $x^3$ è $\frac{4e^3}{3}$.

> [!question]- Prova: come si sviluppa $e^{x+1}$ in $x_0 = 0$?
> $e^{x+1} = e\cdot e^x = e\left(1 + x + \frac{x^2}2 + \ldots\right)$: si separa la costante $e$ e si sviluppa $e^x$.

### Sostituzioni: e^(sin x) (slide 36)

(<span class="src">18/11, slide 36, pag. 29</span>.)

> [!abstract] Domanda del prof
> Come si calcola lo sviluppo di $e^{\sin x}$ centrato in $x = 0$?

**Leggila così**
- $y = \sin x$ è una sostituzione lecita (prof: «legittima»), perché $\sin 0 = 0$, cioè $y_0 = 0$.
- Il prof imposta lo sviluppo del tipo $1 + \sin x + \frac12(\sin x)^2 + \frac16(\sin x)^3 + \ldots$ e si ferma lì.
- La tesi: dentro lo sviluppo di $e^y$ si sostituisce $y$ con lo sviluppo del seno.

**Esempio (completato da noi, ordine 3).**
- $y = \sin x = x - \frac{x^3}6 + o(x^3)$.
- $y^2 = x^2 + o(x^3)$ e $y^3 = x^3 + o(x^3)$.
- $e^{\sin x} = 1 + y + \frac12y^2 + \frac16y^3 + o(y^3) = 1 + x - \frac{x^3}6 + \frac{x^2}2 + \frac{x^3}6 + o(x^3) = 1 + x + \frac{x^2}2 + o(x^3)$.

> [!question]- Prova: quanto vale il coefficiente di $x^3$ in $e^{\sin x}$?
> $0$: i contributi $-\frac16$ (da $y$) e $+\frac16$ (da $\frac16y^3$) si annullano.

### Regole di calcolo degli o piccoli: ordine delle potenze (slide 37)

(<span class="src">23/11, slide 37</span>.)

> [!abstract] Reminder: regole di calcolo degli o piccoli
> Se $\lim_{x \to x_0}f(x) = \lim_{x \to x_0}g(x) = 0$, allora $f(x) = o(g(x))$ per $x \to x_0$ $\iff$ $\lim\frac{f(x)}{g(x)} = 0$. In particolare
> $$
> x^\alpha = o(x^\beta) \quad \text{per } x \to 0 \text{ se } \alpha > \beta.
> $$

**Leggila così**
- $x^\alpha$ con $\alpha$ più grande è più piccola vicino a $0$.
- Il resto di Peano $o(x^n)$ nella formula di Taylor è tanto più piccolo quanto più grande è $n$.
- La tesi: tenere più termini dà un errore più piccolo.

**Esempio.** $x^5 = o(x^2)$ per $x \to 0$, perché $\frac{x^5}{x^2} = x^3 \to 0$.

> [!question]- Prova: per $x \to 0$ vale $o(x^4) = o(x^2)$?
> Sì: un errore trascurabile rispetto a $x^4$ lo è anche rispetto a $x^2$. Il verso inverso non vale.

### Come si sommano e si moltiplicano gli o piccoli (slide 38)

(<span class="src">23/11, slide 38</span>.)

> [!abstract] Operazioni sugli o piccoli per $x \to 0$
> $o(x) + o(x) = o(x)$; $o(x) + o(x^2) - o(x^5) = o(x)$ (in una somma di o piccoli di potenze di $x$ si tiene solo quello con la potenza più bassa, che corrisponde all'errore più grosso); $o(c\cdot x^\alpha) = o(x^\alpha)$; $x^\alpha\cdot o(x^\beta) = o(x^{\alpha+\beta})$; $\bigl(o(x^\alpha)\bigr)^\beta = o(x^{\alpha\beta})$ (con $\alpha, \beta > 0$, $c \in \mathbb{R}$).

**Leggila così**
- Prof a voce: sommando una cosa che va a zero più velocemente di $x$ e una cosa che va a zero più velocemente di $x$ si ottiene una cosa che va a zero più velocemente di $x$.
- Nelle somme vince il termine peggiore, cioè la potenza più bassa.
- Nei prodotti gli esponenti si sommano; nelle potenze si moltiplicano.
- Nota: $o(c\cdot x^\alpha) = o(x^\alpha)$ vale per $c \neq 0$; per $c = 0$ il primo membro è la funzione nulla.
- La tesi: con queste regole si porta ogni errore alla forma $o(x^k)$.

**Esempio.** $x^2\cdot o(x^3) = o(x^5)$ e $\bigl(o(x^2)\bigr)^3 = o(x^6)$ per $x \to 0$.

> [!question]- Prova: semplifica $o(x^2) + x\cdot o(x) - o(x^3)$ per $x \to 0$
> $x\cdot o(x) = o(x^2)$; la somma è $o(x^2) + o(x^2) - o(x^3) = o(x^2)$, tenendo la potenza più bassa.

### Esercizio 1 della slide 39: e^(x³) − 1 − sin(x³) (slide 39)

(<span class="src">23/11, slide 39</span>, <span class="src">pag. 12</span>, <span class="src">pag. 14</span>.)

> [!abstract] Esercizi
> Calcolare lo sviluppo di Taylor delle seguenti funzioni, in $x_0 = 0$: 1) $e^{x^3} - 1 - \sin(x^3)$, ordine $n = 12$; 2) $(e^{3x} - 1)\sin(2x)$, ordine $n = 4$; 3) $(e^{-x} - 1)^3$, ordine $n = 4$; 4) $\log(1 + \sin x)$, ordine $n = 3$; 5) $\log(\cos x)$, ordine $n = 4$.

**Leggila così**
- Lo sviluppo va portato a $o(x^{12})$: si cambia variabile $y = x^3$ e si usano gli sviluppi di $e^y$ e $\sin y$ attorno a $y_0 = 0$ (vale perché $x = 0$ dà $y = 0$).
- Per le combinazioni lineari, prof: si calcolano separatamente i polinomi di $e^{x^3}$, $1$ e $\sin x^3$ e poi si sommano.
- Per $\sin y$ bastano due termini: il successivo è $\frac{y^5}{5!} = \frac{x^{15}}{5!}$, che è $o(x^{12})$. Per $e^y$ servono i termini fino a $y^4 = x^{12}$.
- La tesi: $\frac12x^6 + \frac13x^9 + \frac1{4!}x^{12} + o(x^{12})$.

**Esempio del prof.**
- $e^{x^3} = 1 + x^3 + \frac12x^6 + \frac1{3!}x^9 + \frac1{4!}x^{12} + o(x^{12})$.
- $\sin x^3 = x^3 - \frac1{3!}x^9 + \frac1{5!}x^{15} + o(x^{15}) = x^3 - \frac1{3!}x^9 + o(x^{12})$, perché $x^{15} = o(x^{12})$.
- $e^{x^3} - 1 - \sin x^3 = (1 - 1) + (x^3 - x^3) + \frac12x^6 + \left(\frac1{3!} + \frac1{3!}\right)x^9 + \frac1{4!}x^{12} + o(x^{12}) = \frac12x^6 + \frac13x^9 + \frac1{24}x^{12} + o(x^{12})$.

> [!question]- Prova: perché nello sviluppo di $e^y$ ci si ferma a $y^4$?
> Perché $y^4 = x^{12}$ e l'errore richiesto è $o(x^{12})$: il termine $y^5 = x^{15}$ è già trascurabile.

### Esercizio 2 della slide 39: (e^(3x) − 1)·sin(2x) (slide 39)

(<span class="src">23/11, slide 39, pag. 16</span>, <span class="src">pag. 17</span>.)

> [!abstract] Esercizio 2
> $(e^{3x} - 1)\sin(2x)$, ordine $n = 4$, $x_0 = 0$.

**Leggila così**
- Il prodotto di due fattori che valgono circa $x$ ha ordine $2$: per arrivare all'ordine $4$ nel prodotto basta sviluppare ogni fattore fino all'ordine $4$.
- Si moltiplicano i polinomi e si tengono i termini fino a $x^4$; il resto è $o(x^4)$.
- La tesi: il prodotto è $6x^2 + 9x^3 + 5x^4 + o(x^4)$.

**Esempio del prof.**
- $e^{3x} - 1 = 3x + \frac{9}{2}x^2 + \frac92x^3 + \frac{27}8x^4 + o(x^4)$, perché $\frac{(3x)^3}{3!} = \frac{27}6x^3$ e $\frac{(3x)^4}{4!} = \frac{81}{24}x^4$.
- $\sin 2x = 2x - \frac{(2x)^3}{3!} + o(x^4) = 2x - \frac43x^3 + o(x^4)$.
- Prodotto: $3x\cdot2x = 6x^2$; $\frac92x^2\cdot2x = 9x^3$; $\frac92x^3\cdot2x = 9x^4$ e $3x\cdot\left(-\frac43x^3\right) = -4x^4$.
- Somma dei termini in $x^4$: $9 - 4 = 5$. Risultato: $6x^2 + 9x^3 + 5x^4 + o(x^4)$.

> [!question]- Prova: perché il prof ferma ogni fattore all'ordine $4$ e non a $3$?
> Perché moltiplicare per $x$ alza di uno l'ordine: un errore $o(x^3)$ in un fattore diventerebbe $o(x^4)$ nel prodotto, ma qui si vuole anche il coefficiente di $x^4$, che richiede il termine di grado $3$ di un fattore per $x$ dell'altro.

### Esercizio 3 della slide 39: (e^(−x) − 1)³ (slide 39)

(<span class="src">23/11, slide 39, pag. 17</span>.)

> [!abstract] Esercizio 3
> $(e^{-x} - 1)^3$, ordine $n = 4$, $x_0 = 0$.

**Leggila così**
- $e^{-x} - 1 = -x + \frac{x^2}2 - \ldots$ parte da $-x$: elevato al cubo parte da $-x^3$.
- Si usa $(a+b+c)^3$ con $a = -x$, $b = \frac12x^2$, $c = -\frac16x^3 + \ldots$; i termini $b^3, c^3, a^2c, \ldots$ hanno ordine $> 4$ (prof a voce).
- La tesi: $-x^3 + \frac32x^4 + o(x^4)$.

**Esempio del prof.**
- $e^{-x} - 1 = -x + \frac12x^2 - \frac16x^3 + \frac1{4!}x^4 + o(x^4)$.
- $a^3 = -x^3$.
- $3a^2b = 3x^2\cdot\frac12x^2 = \frac32x^4$.
- Gli altri termini hanno ordine almeno $5$: sono $o(x^4)$.
- Risultato: $-x^3 + \frac32x^4 + o(x^4)$.

> [!question]- Prova: qual è il primo termine non nullo di $(e^{-x} - 1)^3$ e di che ordine è?
> $-x^3$, ordine $3$: la funzione è un infinitesimo di ordine $3$ per $x \to 0$.

### Esercizio 4 della slide 39: log(1 + sin x) (slide 39)

(<span class="src">23/11, slide 39, pag. 18</span>.)

> [!abstract] Esercizio 4
> $\log(1 + \sin x)$, ordine $n = 3$, $x_0 = 0$.

**Leggila così**
- La sostituzione è $y = \sin x$, lecita perché $\sin 0 = 0$.
- Si usa $\log(1+y) = y - \frac12y^2 + \frac13y^3 + o(y^3)$ e si inserisce $y = x - \frac{x^3}6 + o(x^3)$.
- Si fermano i conti all'ordine $3$ in $x$: $y^2$ e $y^3$ si calcolano solo fino a quell'ordine.
- La tesi: $x - \frac12x^2 + \frac16x^3 + o(x^3)$.

**Esempio del prof.**
- $y = x - \frac{x^3}6 + o(x^3)$.
- $y^2 = x^2 + 2x\left(-\frac{x^3}6\right) + o(x^3) = x^2 + o(x^3)$.
- $y^3 = x^3 + o(x^3)$.
- $\log(1 + \sin x) = x - \frac{x^3}6 - \frac12x^2 + \frac13x^3 + o(x^3) = x - \frac12x^2 + \frac16x^3 + o(x^3)$.

> [!question]- Prova: perché in $y^2$ il termine $2x\left(-\frac{x^3}6\right)$ si butta?
> Vale $-\frac13x^4$, che è $o(x^3)$: l'errore richiesto è $o(x^3)$, quindi non serve.

### Esercizio 5 della slide 39: log(cos x) (slide 39)

(<span class="src">23/11, slide 39, pag. 14</span>, <span class="src">pag. 15</span>.)

> [!abstract] Esercizio 5
> $\log(\cos x)$, ordine $n = 4$, $x_0 = 0$.

**Leggila così**
- Si scrive $\cos x = 1 + (\cos x - 1)$ e si pone $y = \cos x - 1$: lecito perché $y = 0$ per $x = 0$.
- Si sfrutta $\log(1+y)$ per $y_0 = 0$ e lo sviluppo di $\cos x - 1$ per $x_0 = 0$.
- Servono $y$ fino all'ordine $4$ e $y^2$ fino all'ordine $4$; $y^3$ e $y^4$ hanno ordine $6$ e $8$ e si buttano.
- La tesi: $-\frac{x^2}2 - \frac{x^4}{12} + o(x^4)$.

**Esempio del prof.**
- $y = \cos x - 1 = -\frac{x^2}2 + \frac{x^4}{4!} + o(x^4)$.
- $y^2 = \frac{x^4}4 - \frac{x^6}{4!} + o(x^6) = \frac{x^4}{4} + o(x^4)$.
- $\log(\cos x) = y - \frac12y^2 + \frac13y^3 - \frac14y^4 + o(y^4) = -\frac{x^2}2 + \frac{x^4}{24} - \frac12\cdot\frac{x^4}4 + o(x^4)$.
- Il coefficiente di $x^4$ è $\frac1{24} - \frac18 = -\frac1{12}$.
- **Correzione**: il prof annota «$\left(-\frac{x^2}2 + o(x^2)\right)^3 = \frac{x^6}{8} + o(x^6)$», ma il segno giusto è $-\frac{x^6}8$. Non cambia il risultato perché il termine è $o(x^4)$.

> [!question]- Prova: dallo sviluppo di $\log(\cos x)$ deduci $\lim_{x \to 0}\frac{\log(\cos x)}{x^2}$
> $\frac{-\frac{x^2}2 + o(x^2)}{x^2} \to -\frac12$ (è l'esercizio (5) della slide 40).

### Limite (2) della slide 40: radici e cambio di variabile (slide 40)

(<span class="src">23/11, slide 40</span>, <span class="src">pag. 20</span>, <span class="src">pag. 21</span>.)

> [!abstract] Esercizio (2)
> $$
> \lim_{x \to 0^+}\frac{e^{\sqrt x} + \cos\sqrt[4]{4x} - 2}{\sin x}
> $$

**Leggila così**
- Per togliere le radici si pone $y = \sqrt[4]{x}$, con $y \to 0^+$ per $x \to 0^+$: $\sqrt x = y^2$, $\sqrt[4]{4x} = \sqrt2\,y$, $\sin x = \sin y^4$.
- Il denominatore è $y^4 + o(y^4)$, quindi si sviluppa il numeratore fino all'ordine $4$ in $y$.
- La tesi: il limite vale $\frac12 + \frac{(\sqrt2)^4}{4!} = \frac23$.

**Esempio del prof.**
- $\sin y^4 = y^4 - \frac1{3!}y^{12} + o(y^{12}) = y^4 + o(y^4)$.
- $e^{y^2} = 1 + y^2 + \frac12y^4 + \frac16y^6 + o(y^6)$.
- $\cos(\sqrt2y) = 1 - \frac{(\sqrt2y)^2}{2} + \frac{(\sqrt2y)^4}{4!} - \ldots = 1 - y^2 + \frac{(\sqrt2)^4}{4!}y^4 + o(y^4)$.
- Numeratore: $1 + y^2 + \frac12y^4 + 1 - y^2 + \frac{(\sqrt2)^4}{4!}y^4 - 2 + o(y^4) = y^4\left(\frac12 + \frac{(\sqrt2)^4}{4!} + o(1)\right)$.
- Il limite è $\frac{\frac12 + \frac4{24}}{1} = \frac12 + \frac16 = \frac23$.

> [!question]- Prova: perché serve proprio l'ordine $4$ nel numeratore?
> Perché il denominatore è di ordine $4$ in $y$: i termini di grado minore si cancellano (i termini in $y^2$ si elidono), e quello di grado $4$ è il primo che sopravvive.

### Limite (3) della slide 40: forma indeterminata 1^∞ (slide 40)

(<span class="src">23/11, slide 40, pag. 22</span>, <span class="src">pag. 23</span>.)

> [!abstract] Esercizio (3)
> $$
> \lim_{x \to 0}\left(\frac{1 + \tan(x^4)}{\cos x + \frac12\sin^2x}\right)^{\frac1{\sqrt[9]{1+x^4} - 1}}
> $$

**Leggila così**
- È una forma $1^\infty$: la base tende a $1$ e l'esponente a $\infty$.
- Si sviluppano base ed esponente all'ordine $4$, poi si porta la base nella forma $1 + \frac{9}{8}x^4 \cdot (\ldots)$ per riconoscere il limite notevole $(1 + \frac1t)^t \to e$.
- La tesi: il limite vale $e^{81/8}$.

**Esempio del prof.**
- Esponente: $(1 + x^4)^{1/9} - 1 = \frac19x^4 + o(x^4)$.
- Base, numeratore: $1 + \tan(x^4) = 1 + x^4 + o(x^4)$.
- Base, denominatore: $\cos x + \frac12\sin^2x = 1 - \frac{x^2}2 + \frac{x^4}{24} + \frac12\left(x - \frac{x^3}6\right)^2 + o(x^4) = 1 - \frac18x^4 + o(x^4)$, perché $\frac12\left(x^2 - \frac{x^4}3\right) = \frac{x^2}2 - \frac{x^4}6$ e $\frac1{24} - \frac16 = -\frac18$.
- Base: $\frac{1 + x^4 + o(x^4)}{1 - \frac18x^4 + o(x^4)} = 1 + \frac{\frac98x^4 + o(x^4)}{1 - \frac18x^4 + o(x^4)}$.
- Si pone $y = \frac1{x^4}$, con $y \to +\infty$: l'esponente è $\frac{9y}{1 + o(1)}$ e la base $1 + \frac{\frac98 + o(1)}{y - \frac18 + o(1)}$.
- Secondo cambio $z = y - \frac18$: la base è $\left(1 + \frac{\frac98 + o(1)}{z + o(1)}\right)^{9z + \frac98 + o(1)}$. Per il limite notevole la parte con esponente $9z$ tende a $e^{\frac98\cdot9} = e^{81/8}$, e la parte con esponente $\frac98 + o(1)$ tende a $1$.
- Il limite è $e^{81/8}$.

> [!question]- Prova: perché serve il secondo cambio di variabile?
> Perché nel limite notevole $\left(1 + \frac{a}{z}\right)^z$ base ed esponente devono usare la stessa variabile: il denominatore della frazione è $y - \frac18$ e va chiamato $z$ per riconoscere la forma.

### Limite (4) della slide 40: limite a più infinito (slide 40)

(<span class="src">23/11, slide 40, pag. 24</span>.)

> [!abstract] Esercizio (4)
> $$
> \lim_{x \to +\infty}\frac{\log(x+3) - \log x - 3\sin\frac1x}{\cos\frac1x - 1}
> $$

**Leggila così**
- Per $x \to +\infty$ gli sviluppi in $x$ non servono: si pone $y = \frac1x$, con $y \to 0^+$.
- $\log(x+3) - \log x = \log\frac{x+3}{x} = \log\left(1 + \frac3x\right) = \log(1 + 3y)$.
- La tesi: il limite vale $9$.

**Esempio del prof.**
- Dopo il cambio $y = \frac1x$: $\lim_{y \to 0^+}\frac{\log(1+3y) - 3\sin y}{\cos y - 1}$.
- $\log(1 + 3y) = 3y - \frac12(3y)^2 + o(y^2)$ e $3\sin y = 3y + o(y^2)$; il numeratore è $-\frac92y^2 + o(y^2)$.
- $\cos y - 1 = -\frac{y^2}2 + o(y^2)$.
- Il limite è $\frac{-\frac92}{-\frac12} = 9$.

> [!question]- Prova: per $x \to +\infty$ come si riporta un limite a $x \to 0$?
> Si pone $y = \frac1x$: se $x \to +\infty$ allora $y \to 0^+$, e funzioni di $\frac1x$ si sviluppano attorno a $y = 0$.

### Limiti (1), (5), (6) della slide 40 (slide 40)

(<span class="src">23/11, slide 40</span>.)

> [!abstract] Esercizi lasciati
> (1) $\lim_{x \to 0}\frac{\sin x - xe^x + x^2\cos x}{x^3}$; (5) $\lim_{x \to 0}\frac{\log(\cos x)}{x^2}$; (6) $\lim_{n \to +\infty}n^6\log\left(\frac{3n^2 + n^5}{n^5}\right) - 3n^3$.

**Leggila così**
- Il prof non li svolge sul quaderno: il (5) segue dallo sviluppo di $\log\cos x$ dell'esercizio 5 della slide 39.
- Soluzioni: (1) $-\frac23$, (5) $-\frac12$, (6) $-\frac92$.
- I conti completi di (1) e (6) sono nella pagina degli esercizi, sezione dei lasciati per casa.

> [!question]- Prova: quanto vale (5)?
> $\log\cos x = -\frac{x^2}2 + o(x^2)$, quindi $\frac{\log\cos x}{x^2} \to -\frac12$.

### Esercizio teorico 1: f(x) = 3x² + o(x²) (slide 41)

(<span class="src">23/11, slide 41</span>, <span class="src">pag. 26</span>, <span class="src">pag. 28</span>.)

> [!abstract] Qualche esercizio più teorico (1)
> Sia $f : (-1,1) \to \mathbb{R}$ una funzione continua tale che $f(x) = 3x^2 + o(x^2)$ per $x \to 0$. Cosa potete dedurre sul comportamento di $f$ vicino al punto $x = 0$?

**Leggila così**
- La scrittura è un'informazione sul limite per $x \to 0$: non dice niente sul valore in $0$ da sola, per questo si specifica che $f$ è **continua**.
- Da $f(x) = 3x^2 + o(x^2)$ e dalla continuità in $0$ si ha $f(0) = \lim f(x) = 0$.
- Il rapporto incrementale in $0$ è $\frac{f(x) - f(0)}{x} = \frac{3x^2 + o(x^2)}{x} = 3x + o(x) \to 0$.
- La tesi: $f(0) = 0$ e $f$ è derivabile in $0$ con $f'(0) = 0$.

**Esempio del prof (cosa non si può dedurre).** Non si sa se esiste $f'(x)$ per $x \neq 0$, quindi nemmeno se esistono le derivate successive: non si può concludere $f''(0) = 6$. La condizione $o(x^2)$ da sola non regge nulla fuori da $0$: la funzione $g(x) = 0$ per $x \in \mathbb{Q}$ e $g(x) = x^3$ per $x \in \mathbb{R}\setminus\mathbb{Q}$ soddisfa $g(x) = o(x^2)$ per $x \to 0$ ma è discontinua in ogni $x_0 \neq 0$ (vicino a $x_0$ ci sono razionali dove $g = 0$ e irrazionali dove $g \approx x_0^3 \neq 0$).

> [!question]- Prova: perché serve l'ipotesi di continuità in $0$?
> Perché $f(x) = 3x^2 + o(x^2)$ riguarda solo il limite per $x \to 0$ e non il valore $f(0)$: cambiando $f(0)$ la scrittura resta vera. La continuità fissa $f(0) = 0$.

### Esercizio teorico 2: f(x) = 2 + 3(x−1) + o((x−1)²) (slide 41)

(<span class="src">23/11, slide 41</span>, <span class="src">pag. 29</span>, <span class="src">pag. 30</span>, <span class="src">pag. 31</span>.)

> [!abstract] Qualche esercizio più teorico (2)
> Sia $f : \mathbb{R} \to \mathbb{R}$ continua e tale che $f(x) = 2 + 3(x-1) + o\bigl((x-1)^2\bigr)$ per $x \to 1$. Allora: la retta tangente al grafico di $f$ in $x = 1$ è ...; $f''(1) = \ldots$; $\lim_{x \to 1}\frac{f(x) - 2e^{x-1} - \sin(x-1)}{(x-1)^2} = \ldots$; dimostrate che, se $f(0) = 3$, allora esiste un punto $x_0 \in (0,1)$ tale che $f(x_0) = 2$.

**Leggila così**
- Come nell'esercizio 1: $f(1) = 2$ e $f'(1) = \lim\frac{f(x) - f(1)}{x - 1} = \lim\frac{2 + 3(x-1) + o((x-1)^2) - 2}{x-1} = 3$.
- Retta tangente: $y = 2 + 3(x-1)$.
- $f''(1)$: non si sa se esista (prof: «non sappiamo se $f''(1)$ esiste»). Se esistesse, per l'unicità dello sviluppo varrebbe $\frac{f''(1)}2 = 0$.
- Limite: con $y = x - 1$ il numeratore è $2 + 3y + o(y^2) - 2\left(1 + y + \frac{y^2}2 + o(y^2)\right) - (y + o(y^2)) = -y^2 + o(y^2)$ e il limite vale $-1$.
- Ultimo punto, per assurdo: se $f(x) > 2$ per ogni $x \in (0,1)$ allora $3(x-1) + o((x-1)^2) > 0$, cioè $3(1-x) + o((x-1)^2) < 0$, ma $\frac{3(1-x) + o((x-1)^2)}{1-x} \to 3 > 0$ e $1 - x > 0$ conserva il segno: assurdo.

**Esempio (la dimostrazione in due righe).** Il prof procede per assurdo; per ridurre la negazione a «$f > 2$ su tutto $(0,1)$» serve il teorema dei valori intermedi: $f$ è continua, $f(0) = 3 > 2$ e se $f$ non vale $2$ in $(0,1)$ non può cambiare segno rispetto a $f - 2$.

> [!note]- Dimostrazione
> Vicino a $x = 1^-$: $f(x) - 2 = 3(x-1) + o((x-1)^2)$. Il rapporto $\frac{f(x) - 2}{x - 1} \to 3 > 0$ e per $x < 1$ il denominatore è negativo, quindi $f(x) - 2 < 0$ per $x$ vicino a $1$, $x < 1$. Allora esiste $b \in (0,1)$ con $f(b) < 2 < 3 = f(0)$. Per il teorema dei valori intermedi $f$ assume il valore $2$ in un punto $x_0 \in (0, b) \subset (0,1)$.

> [!question]- Prova: quanto vale la retta tangente in $x = 1$?
> $y = 2 + 3(x - 1)$, cioè $y = 3x - 1$.

## Dal libro

Integrazioni dal testo di Bramanti, Pagani, Salsa, *Analisi matematica 1*, cap. 4, §7. Il lessico del prof resta quello delle sezioni sopra; qui c'è ciò che le slide non dicono o dicono senza prova.

### Il differenziale (libro, p. 208-210)

> [!abstract] Definizione (differenziale)
> Sia $f$ derivabile in $x_0$ e sia $dx$ un incremento piccolo di $x_0$. L'incremento della funzione è $\Delta f = f(x_0 + dx) - f(x_0)$. Il **differenziale** di $f$ in $x_0$ è
> $$
> df(x_0) = f'(x_0)\,dx,
> $$
> cioè la variazione calcolata lungo la retta tangente al posto di quella lungo il grafico. Vale
> $$
> \Delta f = df(x_0) + o(dx) \quad \text{per } dx \to 0.
> $$
> Le regole di calcolo sono quelle della derivata: $d(f \pm g) = df \pm dg$, $d(fg) = g\,df + f\,dg$, $d\!\left(\dfrac fg\right) = \dfrac{g\,df - f\,dg}{g^2}$. Inoltre $\dfrac{df}{f} = d\log\vert f\vert$ si chiama differenziale logaritmico di $f$.

**Leggila così**
- $dx$ è un numero piccolo, positivo o negativo: è lo spostamento orizzontale da $x_0$. $\Delta f$ è la variazione vera di $f$, $df$ è quella che si avrebbe se il grafico fosse la tangente.
- La scrittura $\Delta f = df + o(dx)$ è la derivabilità riscritta (slide 12): se si divide per $dx$ si ritrova $\frac{\Delta f}{dx} \to f'(x_0)$. Il libro ci arriva scrivendo $\frac{\Delta f}{dx} = f'(x_0) + \varepsilon(dx)$ con $\varepsilon(dx) \to 0$ e poi moltiplicando per $dx$: l'errore è $dx\cdot\varepsilon(dx)$, che è $o(dx)$.
- Si dice anche «$\Delta f \approx df$ al primo ordine, vicino a $x_0$». Primo ordine vuol dire che l'errore è trascurabile rispetto a $dx$.
- Il simbolo $o(\cdot)$ è quello della slide 9: $f = o(g)$ per $x \to x_0$ se $\frac fg \to 0$. Per $g$ infinitesima significa che $f$ è un infinitesimo di ordine superiore.

**Esempio (libro, p. 210).** $f(x) = \sqrt{1+x}$ con $x_0 = 0$, quindi $dx = x$: $f'(x) = \frac{1}{2\sqrt{1+x}}$ e $f'(0) = \frac12$, da cui $\sqrt{1+x} - 1 \approx \frac12 x$, cioè $\sqrt{1+x} = 1 + \frac12 x + o(x)$. In generale, per $f(x) = (1+x)^\alpha$ si ha $f'(0) = \alpha$ e quindi $(1+x)^\alpha - 1 \approx \alpha x$ al primo ordine.

**Applicazioni (libro, p. 211-212).**
- Piccole oscillazioni del pendolo: l'equazione $\theta'' = -\frac gl\sin\theta$ è difficile; per $\theta$ piccolo si usa $\sin\theta \approx \theta$ e si studia $\theta'' = -\frac gl\theta$, che ha soluzioni $\theta(t) = A\cos(\omega t + \theta_0)$ con $\omega^2 = \frac gl$.
- Energia relativistica: l'energia di una particella di massa a riposo $m_0$ e velocità $v$ è $E = \dfrac{m_0c^2}{\sqrt{1 - v^2/c^2}}$, con $c$ velocità della luce. Per $\frac vc$ piccolo si applica $(1+x)^\alpha \approx 1 + \alpha x$ con $x = -\frac{v^2}{c^2}$ e $\alpha = -\frac12$: $E \approx m_0c^2\left(1 + \frac{v^2}{2c^2}\right) = m_0c^2 + \frac12 m_0v^2$. Il primo addendo è l'energia a riposo, il secondo l'energia cinetica classica.

> [!question]- Prova: cosa dice $\Delta f = df + o(dx)$ e come si legge in termini di rapporto incrementale?
> Dividendo per $dx$: $\frac{\Delta f}{dx} = f'(x_0) + o(1)$, cioè il rapporto incrementale tende alla derivata. È la derivabilità in $x_0$.

### Asintotico e o piccolo (libro, Teor. 4.15, p. 212-213)

> [!abstract] Teorema (libro)
> Sia $g$ non nulla in un intorno di $x_0$ (escluso al più $x_0$). Per $x \to x_0$:
> $$
> f(x) \sim g(x) \iff f(x) = g(x) + o(g(x)).
> $$

> [!note]- Dimostrazione (libro, p. 212, lasciata come esercizio)
> Per definizione $f \sim g$ vuol dire $\frac{f(x)}{g(x)} \to 1$. Sottraendo $1$, questo equivale a $\frac{f(x)}{g(x)} - 1 \to 0$, cioè $\frac{f(x) - g(x)}{g(x)} \to 0$. Per la definizione di $o$ questa è esattamente $f(x) - g(x) = o(g(x))$, cioè $f = g + o(g)$. Ogni passaggio è un'equivalenza, quindi vale in entrambi i versi.

**Leggila così**
- Il limite notevole $\sin x \sim x$ si legge $\sin x = x + o(x)$, che è la forma della slide 15; $1 - \cos x \sim \frac12 x^2$ si legge $1 - \cos x = \frac12x^2 + o(x^2)$, cioè $\cos x = 1 - \frac12 x^2 + o(x^2)$.
- L'uguaglianza con $o$ si può ordinare e riscrivere a piacere, spostando termini da un membro all'altro. La relazione asintotica no.

**Avvertenza (libro, p. 213).** Da $1 - \cos x \sim \frac12 x^2$ non segue $\cos x \sim 1 - \frac12 x^2$ come informazione utile. Per $x \to 0$ si ha $1 - \frac12x^2 \sim 1$, quindi $\cos x \sim 1 - \frac12x^2$ dice solo $\cos x \to 1$, ed è vera anche $\cos x \sim 1 + 40x^{13}$. Per questo nei conti si usa lo sviluppo con $o$, non la stima asintotica.

> [!question]- Prova: da $1 - \cos x \sim \frac12 x^2$ si può scrivere $\cos x \sim 1 - \frac12 x^2$ e dedurne qualcosa di nuovo?
> Si può scrivere, ma non dice niente più di $\cos x \to 1$, perché per $x \to 0$ anche $1 - \frac12x^2 \sim 1$.

### Il polinomio di MacLaurin: grado e coerenza (libro, Teor. 4.16, p. 214)

> [!abstract] Teorema (libro, polinomio di MacLaurin)
> Se $f$ è derivabile $n$ volte in $0$, esiste uno e un solo polinomio $T_n$ di grado $\le n$ con $T_n^{(k)}(0) = f^{(k)}(0)$ per $k = 0, \ldots, n$, ed è $T_n(x) = \sum_{k=0}^n \frac{f^{(k)}(0)}{k!}x^k$.

**Leggila così**
- Perché il grado deve essere almeno $n$: la derivata $n$-esima di un polinomio di grado minore di $n$ è identicamente nulla, quindi non potrebbe essere uguale a $f^{(n)}(0)$ in generale. Per questo si cerca un polinomio di grado $\le n$ con $n + 1$ coefficienti liberi.
- Il grado di $T_n$ è $n$ solo se $f^{(n)}(0) \neq 0$ (stessa osservazione della slide 20).
- Controllo dimensionale: se $f$ è una lunghezza e $x$ un tempo, $f^{(k)}$ è lunghezza diviso tempo alla $k$, quindi ogni termine $\frac{f^{(k)}(0)}{k!}x^k$ è una lunghezza. È un buon modo per accorgersi di un termine scritto male.

**Unicità dello sviluppo (complemento mio, il libro la usa senza enunciarla).** Se $f$ è derivabile $n$ volte in $x_0$ e $f(x) = P(x) + o((x-x_0)^n)$ con $P$ polinomio di grado $\le n$, allora $P = T_n$. Quindi il polinomio di un'uguaglianza con resto $o((x-x_0)^n)$ è sempre il polinomio di Taylor, e i suoi coefficienti si possono leggere direttamente. Per la prova si sottrae la formula di Peano: $P - T_n = o((x-x_0)^n)$; un polinomio $Q$ di grado $\le n$ con $Q(x) = o((x - x_0)^n)$ è nullo, perché se $c_m(x-x_0)^m$ fosse il suo termine non nullo di grado minimo ($m \le n$) il rapporto $\frac{Q(x)}{(x-x_0)^m}$ tenderebbe a $c_m \neq 0$ e non a $0$.

> [!question]- Prova: perché un polinomio di grado $< n$ non può avere derivata $n$-esima uguale a $f^{(n)}(0) \neq 0$?
> Perché la sua derivata $n$-esima è la funzione nulla: derivando un polinomio di grado $d$ si arriva al grado $d - 1$ e poi a una costante, e alla derivata successiva a $0$.

### Peano per ogni $n$ (libro, p. 215-216)

> [!abstract] Teorema (libro, Teor. 4.17-4.18)
> Se $f : (a,b) \to \mathbb{R}$ è derivabile $n$ volte in $x_0$, allora $f(x) = T_n(x) + o((x-x_0)^n)$ per $x \to x_0$. Per $x_0 = 0$ è la formula di MacLaurin (Teor. 4.17), per $x_0$ qualunque quella di Taylor (Teor. 4.18).

**Leggila così**
- La slide 27 dimostra solo $n = 2$ e il caso generale non c'è. Qui sotto c'è l'induzione del libro.
- Serve la relazione tra i polinomi di $f$ e di $f'$: derivando $T_{n,f}(x) = \sum_{k=0}^n\frac{f^{(k)}(0)}{k!}x^k$ si ottiene $\sum_{k=1}^n\frac{f^{(k)}(0)}{(k-1)!}x^{k-1}$, che con $j = k - 1$ è $\sum_{j=0}^{n-1}\frac{(f')^{(j)}(0)}{j!}x^j = T_{n-1,f'}(x)$. Il polinomio derivato è il polinomio della derivata, di un ordine in meno.

> [!note]- Dimostrazione (libro, p. 215-216)
> Si lavora con centro $0$; il caso generale si ottiene traslando.
>
> Base: $n = 1$ è la definizione di derivata (slide 12).
>
> Passo: si suppone vera la formula per ogni funzione derivabile $n - 1$ volte in $0$ e sia $f$ derivabile $n$ volte in $0$. Bisogna provare
> $$
> \lim_{x \to 0}\frac{f(x) - T_{n,f}(x)}{x^n} = 0.
> $$
> Numeratore e denominatore tendono a $0$ ($f$ è continua in $0$ e $T_{n,f}(0) = f(0)$) e sono derivabili in un intorno di $0$ (esiste $f^{(n)}(0)$, quindi $f'$ esiste attorno a $0$), con derivata del denominatore $nx^{n-1} \neq 0$ per $x \neq 0$. Per De L'Hôpital basta calcolare
> $$
> \lim_{x \to 0}\frac{f'(x) - T_{n,f}'(x)}{nx^{n-1}} = \frac1n\lim_{x \to 0}\frac{f'(x) - T_{n-1,f'}(x)}{x^{n-1}}.
> $$
> La funzione $f'$ è derivabile $n - 1$ volte in $0$, quindi per l'ipotesi di induzione $f'(x) = T_{n-1,f'}(x) + o(x^{n-1})$, cioè l'ultimo limite vale $0$. Per De L'Hôpital anche il limite di partenza vale $0$.

> [!question]- Prova: perché la formula di Peano vale per $n$ se $f$ è derivabile $n$ volte in $0$, anche senza continuità delle derivate?
> Nella prova si usa solo che $f'$ è derivabile $n-1$ volte in $0$ e che $f$ è derivabile in un intorno; la continuità di $f^{(n)}$ non entra mai.

### Sinh e cosh, e il quadro completo (libro, p. 216)

> [!abstract] Sviluppi aggiuntivi (libro)
> Per $x \to 0$, con $\operatorname{Sh} x = \frac{e^x - e^{-x}}2$ e $\operatorname{Ch} x = \frac{e^x + e^{-x}}2$ (seno e coseno iperbolico):
> $$
> \operatorname{Sh} x = x + \frac{x^3}{3!} + \frac{x^5}{5!} + \ldots + \frac{x^{2n+1}}{(2n+1)!} + o(x^{2n+1}),
> $$
> $$
> \operatorname{Ch} x = 1 + \frac{x^2}{2!} + \frac{x^4}{4!} + \ldots + \frac{x^{2n}}{(2n)!} + o(x^{2n}).
> $$

**Leggila così**
- Sono quelli di $\sin$ e $\cos$ senza l'alternanza dei segni: i coefficienti sono tutti positivi, perché le derivate di $\operatorname{Sh}$ e $\operatorname{Ch}$ in $0$ valgono $0$ o $1$, mai $-1$.
- Si ottengono anche da quello di $e^x$: i termini di grado pari di $e^x$ e $e^{-x}$ si sommano e quelli di grado dispari si cancellano in $\operatorname{Ch}$, il contrario in $\operatorname{Sh}$.
- Verifica: $\operatorname{Sh} x = x + \frac{x^3}6 + \frac{x^5}{120} + o(x^5)$ e $\operatorname{Ch} x = 1 + \frac{x^2}2 + \frac{x^4}{24} + o(x^4)$ (controllati con sympy).

> [!question]- Prova: lo sviluppo di $\operatorname{Ch} x$ fino a $x^2$?
> $\operatorname{Ch} x = 1 + \frac{x^2}{2} + o(x^2)$.

### Lagrange: dimostrazione (libro, p. 220)

> [!abstract] Teorema (libro, Teor. 4.19)
> Sia $f$ derivabile $n+1$ volte e $x_0$ un punto del dominio. Per ogni $x$ esiste $\xi$ compreso tra $x_0$ e $x$ con
> $$
> f(x) = T_{n,x_0}(x) + \frac{f^{(n+1)}(\xi)}{(n+1)!}(x - x_0)^{n+1}.
> $$
> Il libro lo enuncia su $[a,b]$ con $f$ derivabile $n+1$ volte in $[a,b]$; la slide 29 su $(a,b)$. Cambia solo il trattamento degli estremi.

> [!note]- Dimostrazione per $n = 1$ (libro, p. 220)
> Si pone $x_0 = a$ e $x = b$ per comodità. Si cerca $\xi \in (a,b)$ con $f(b) = f(a) + f'(a)(b-a) + \frac12f''(\xi)(b-a)^2$.
> Si definisce il numero $k$ da $f(b) - \{f(a) + f'(a)(b-a)\} = k(b-a)^2$ (il resto, diviso per $(b-a)^2$) e la funzione
> $$
> g(x) = f(b) - f(x) - f'(x)(b - x) - k(b-x)^2.
> $$
> Si ha $g(b) = f(b) - f(b) - 0 - 0 = 0$ e $g(a) = f(b) - f(a) - f'(a)(b-a) - k(b-a)^2 = 0$ per la definizione di $k$. Per il teorema di Rolle esiste $\xi \in (a,b)$ con $g'(\xi) = 0$. Derivando,
> $$
> g'(x) = -f'(x) - f''(x)(b-x) + f'(x) + 2k(b-x) = (b-x)\bigl[2k - f''(x)\bigr].
> $$
> Da $g'(\xi) = 0$ e $\xi \neq b$ segue $k = \frac12f''(\xi)$, e sostituendo nella definizione di $k$ si ottiene la tesi.

> [!note]- Dimostrazione per $n$ qualunque (libro, p. 220)
> Stesso schema. Con $x_0 = a$, $x = b$, si definisce $k$ da $f(b) - T_{n,a}(b) = k(b-a)^{n+1}$ e
> $$
> g(x) = f(b) - \sum_{j=0}^n\frac{f^{(j)}(x)}{j!}(b-x)^j - k(b-x)^{n+1}.
> $$
> Anche qui $g(b) = f(b) - f(b) = 0$ (tutti i termini della somma e quello con $k$ si annullano per $x = b$, tranne $j = 0$, che vale $f(b)$) e $g(a) = f(b) - T_{n,a}(b) - k(b-a)^{n+1} = 0$ per la definizione di $k$. Per il teorema di Rolle esiste $\xi \in (a,b)$ con $g'(\xi) = 0$.
> Si deriva $g$. Il termine $j$ della somma ha derivata $\frac{f^{(j+1)}(x)}{j!}(b-x)^j - \frac{f^{(j)}(x)}{(j-1)!}(b-x)^{j-1}$ per $j \ge 1$ (regola del prodotto, la derivata di $(b-x)^j$ è $-j(b-x)^{j-1}$), e $f'(x)$ per $j = 0$. Chiamando $A_j = \frac{f^{(j+1)}(x)}{j!}(b-x)^j$, la derivata della somma è $f'(x) + \sum_{j=1}^n (A_j - A_{j-1})$ con $A_0 = f'(x)$: la somma è telescopica e vale $A_n$. Con il segno meno in testa,
> $$
> g'(x) = -\frac{f^{(n+1)}(x)}{n!}(b-x)^n + k(n+1)(b-x)^n.
> $$
> L'ultimo addendo viene da $-k(b-x)^{n+1}$. Da $g'(\xi) = 0$ e $\xi \neq b$ si ricava $k = \frac{f^{(n+1)}(\xi)}{(n+1)!}$, che inserito nella definizione di $k$ dà la tesi. (Controllato con sympy per $n = 2$: $g'(x) = \frac12(b-x)^2\bigl[6k - f'''(x)\bigr]$.)

**Leggila così**
- Rolle serve al posto di Lagrange perché $g$ vale $0$ in $a$ e in $b$: è la stessa tecnica con cui si prova il teorema del valor medio.
- $g$ è definita facendo muovere il punto $x_0$ lungo l'intervallo: al posto del centro fisso compare $x$ nelle derivate, e il resto $k(b-x)^{n+1}$ è costruito per far tornare $g(a) = 0$.
- Per $n = 0$ la formula diventa $f(b) = f(a) + f'(\xi)(b-a)$: è il teorema di Lagrange, e la dimostrazione ricalca quella.

### Stima dell'errore: il circolo vizioso di $\sqrt e$ (libro, p. 218-219)

> [!abstract] Stima dell'errore (libro)
> Se $\vert f^{(n+1)}(t)\vert \le M$ per ogni $t$ tra $x_0$ e $x$, allora
> $$
> \vert f(x) - T_{n,x_0}(x)\vert \le \frac{M}{(n+1)!}\,\vert x - x_0\vert^{n+1}.
> $$

**Esempio (libro, p. 218-219).** Si approssima $\sqrt e = e^{1/2}$ con $T_3\!\left(\frac12\right) = 1 + \frac12 + \frac18 + \frac1{48} = \frac{79}{48}$. L'errore è $\frac{e^\xi}{4!}\left(\frac12\right)^4$ con $\xi \in \left(0, \frac12\right)$. Per stimarlo non si può usare $e^\xi \le \sqrt e$, perché è proprio il numero che si vuole calcolare: sarebbe circolare. Si usa un numero più grande e noto: $e^\xi \le e^{1/2} < \sqrt3$ (perché $e < 3$). Allora
$$
\left\vert\sqrt e - \frac{79}{48}\right\vert \le \frac{\sqrt3}{4!\cdot2^4} \approx 0.0045.
$$
Il valore vero dell'errore è $1.64872 - 1.64583 = 0.00289$, quindi la stima è corretta e non fortissima. Il prof, nella slide 30, maggiora con $e^t \le 3$ senza passare da $\sqrt e$: è lo stesso accorgimento.

> [!question]- Prova: perché per stimare $\sqrt e$ con Lagrange non si maggiora $e^\xi$ con $\sqrt e$?
> Perché si userebbe il valore che si sta cercando di approssimare: serve un maggiorante noto, come $3$ o $\sqrt3$.

### Taylor e convessità (libro, p. 221)

> [!abstract] Proposizione (libro, 7.12)
> Se $f$ è derivabile due volte in $(a,b)$ e $f''(x) \ge 0$ per ogni $x \in (a,b)$, allora per ogni $x_0, x \in (a,b)$
> $$
> f(x) \ge f(x_0) + f'(x_0)(x - x_0).
> $$
> Se $f'' \le 0$ vale $\le$.

**Leggila così**
- Si usa Lagrange con $n = 1$: $f(x) = f(x_0) + f'(x_0)(x-x_0) + \frac12f''(\xi)(x-x_0)^2$.
- L'ultimo termine è $\ge 0$ perché $f''(\xi) \ge 0$ e il quadrato è non negativo. Quindi togliendolo resta la disuguaglianza.
- È un'altra prova che una funzione convessa sta sopra le sue tangenti (slide 64, 65): qui per via del resto di Lagrange, anziché dalla monotonia di $f'$. Si veda [Convessità](/uni/analisi-1/convessita/).

> [!question]- Prova: come si ricava $e^x \ge 1 + x$ con Lagrange?
> Con $n = 1$, $x_0 = 0$: $e^x = 1 + x + \frac12e^\xi x^2 \ge 1 + x$ perché $e^\xi > 0$.

### Criterio dei punti stazionari con le derivate successive (libro, complemento 8, p. 228)

> [!abstract] Teorema (libro)
> Sia $f$ derivabile quante volte serve in $x_0$, con $f'(x_0) = 0$, e sia $n$ il più piccolo intero con $f^{(n)}(x_0) \neq 0$ (il primo indice con derivata non nulla, $n \ge 2$).
> - Se $n$ è pari, $x_0$ è un estremo relativo: un massimo se $f^{(n)}(x_0) < 0$, un minimo se $f^{(n)}(x_0) > 0$.
> - Se $n$ è dispari, $x_0$ non è un estremo.

> [!note]- Dimostrazione
> Per Peano, con le derivate da $1$ a $n-1$ nulle in $x_0$: $f(x) - f(x_0) = \frac{f^{(n)}(x_0)}{n!}(x-x_0)^n + o((x-x_0)^n) = (x-x_0)^n\left[\frac{f^{(n)}(x_0)}{n!} + o(1)\right]$. Il termine tra parentesi quadre tende a $\frac{f^{(n)}(x_0)}{n!} \neq 0$, quindi vicino a $x_0$ ha il segno di $f^{(n)}(x_0)$. Se $n$ è pari, $(x-x_0)^n \ge 0$ da entrambi i lati: $f(x) - f(x_0)$ ha segno costante, uguale a quello di $f^{(n)}(x_0)$, quindi minimo se positivo e massimo se negativo. Se $n$ è dispari, $(x-x_0)^n$ cambia segno attraversando $x_0$ e quindi anche $f(x) - f(x_0)$: non c'è estremo.

**Leggila così**
- È il criterio $f'' > 0 \Rightarrow$ minimo, $f'' < 0 \Rightarrow$ massimo, esteso al caso $f''(x_0) = 0$ in cui il criterio normale tace.
- $n = 3$ è il flesso a tangente orizzontale come $x^3$.

**Esempio.** $f(x) = \cos x - 1 + \frac{x^2}2$ in $x_0 = 0$. Si ha $f'(0) = f''(0) = f'''(0) = 0$ e $f^{(4)}(0) = 1 > 0$. Il primo indice è $n = 4$, pari, con derivata positiva: minimo relativo (lo sviluppo è $f(x) = \frac{x^4}{24} + o(x^4)$). Con $f(x) = x^4$ è $n = 4$, minimo; con $f(x) = x^3$ è $n = 3$, nessun estremo.

> [!question]- Prova: $f'(x_0) = f''(x_0) = 0$ e $f'''(x_0) = 5$. Che punto è $x_0$?
> Il primo indice non nullo è $n = 3$, dispari: $x_0$ non è un estremo (è un flesso a tangente orizzontale).

### Il metodo di Newton (libro, p. 221-225)

> [!abstract] Metodo di Newton
> Per risolvere $f(x) = 0$ in $[a,b]$ si costruisce una successione per ricorrenza: si fissa $x_0$ e poi
> $$
> x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}.
> $$
> Idea: al posto di $f$ si prende la retta tangente al grafico in $(x_n, f(x_n))$, di equazione $y = f(x_n) + f'(x_n)(x - x_n)$, e si risolve $y = 0$; la soluzione è $x_{n+1}$. In pratica si «linearizza» l'equazione, come nel differenziale.

> [!abstract] Teorema (libro, Teor. 4.20)
> Sia $f : [a,b] \to \mathbb{R}$ derivabile due volte e valga:
> 1. $f(a)\,f(b) < 0$;
> 2. $f'$ e $f''$ hanno segno costante in $[a,b]$ ($f'$ mai nulla);
> 3. $f(a)\,f''(a) > 0$.
>
> Allora esiste un solo $c \in (a,b)$ con $f(c) = 0$, e la successione $x_0 = a$, $x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$ converge a $c$ per difetto (crescendo, $x_n < c$). Se invece vale $f(b)\,f''(b) > 0$, la successione con $x_0 = b$ converge a $c$ per eccesso (decrescendo).

**Leggila così**
- Condizione 1: $f$ cambia segno, quindi per il teorema degli zeri c'è almeno una radice in $(a,b)$.
- Condizione 2: $f$ è strettamente monotona (quindi la radice è una sola) e di concavità costante (il grafico non ha flessi in $[a,b]$).
- Condizione 3: serve a scegliere da quale estremo partire. Il punto di partenza giusto è quello in cui $f$ e $f''$ hanno lo stesso segno: la tangente in quel punto taglia l'asse $x$ senza scavalcare la radice.
- Le condizioni 1 e 2 implicano già la 3 oppure la 3'. $f''$ ha lo stesso segno in $a$ e in $b$ per la 2, mentre $f$ ha segni opposti per la 1: quindi $f(a)f''(a) > 0$ oppure $f(b)f''(b) > 0$. Il metodo si può usare tutte le volte che valgono 1 e 2: si sceglie solo da quale estremo partire. La 2 è meno restrittiva di quanto sembri: basta prendere $[a,b]$ abbastanza piccolo.
- Se si parte dall'estremo sbagliato il teorema non garantisce niente: la tangente può mandare $x_1$ fuori da $[a,b]$.

> [!note]- Dimostrazione (libro, p. 223-224)
> Esistenza e unicità dello zero: $f$ è continua e per la 1 cambia segno, quindi per il teorema degli zeri ha uno zero $c \in (a,b)$. Poiché $f'$ ha segno costante e non nullo, $f$ è strettamente monotona, quindi non può annullarsi in due punti: $c$ è unico.
>
> Se $x_n$ converge, converge a $c$: se $x_n \to \beta \in [a,b]$, passando al limite in $x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$, con $f$ e $f'$ continue ($f'$ è derivabile perché esiste $f''$) e $f'(\beta) \neq 0$, si ottiene $\beta = \beta - \frac{f(\beta)}{f'(\beta)}$, quindi $f(\beta) = 0$ e $\beta = c$.
>
> Monotonia. Si tratta il caso $f(a) < 0$ (l'altro è simmetrico). Allora $f(b) > 0$ per la 1; poiché $f'$ ha segno costante e $f(a) < 0 < f(b)$, è $f' > 0$ in $[a,b]$. Dalla 3, $f''(a) < 0$, e per la 2 $f'' < 0$ in tutto $[a,b]$. Si considera
> $$
> g(x) = x - \frac{f(x)}{f'(x)},\qquad x_{n+1} = g(x_n),\quad g(c) = c.
> $$
> Si ha $g'(x) = 1 - \frac{f'(x)^2 - f(x)f''(x)}{f'(x)^2} = \frac{f(x)f''(x)}{f'(x)^2}$. Per $x < c$ si ha $f(x) < 0$ (f crescente e $f(c) = 0$) e $f''(x) < 0$, quindi $g'(x) > 0$. In $x = c$ è $g'(c) = 0$. Dunque $g$ è strettamente crescente su $[a,c]$, perché la derivata è positiva e si annulla solo nell'estremo $c$. (Il libro scrive $g' > 0$ anche in $c$, che non è esatto, ma la conclusione non cambia.)
>
> Prova di $x_n < x_{n+1} < c$ per ogni $n$, per induzione. Per $n = 0$: $x_1 = a - \frac{f(a)}{f'(a)} > a = x_0$, perché $f(a) < 0$ e $f'(a) > 0$. Inoltre $a < c$ e $g$ è strettamente crescente su $[a,c]$, quindi $g(a) < g(c)$, cioè $x_1 < c$. Quindi $x_0 < x_1 < c$. Applicando $g$ a questa catena (i tre punti sono in $[a,c]$ dove $g$ conserva le disuguaglianze) si ottiene $g(x_0) < g(x_1) < g(c)$, cioè $x_1 < x_2 < c$, e così via.
>
> Quindi $x_n$ è monotona crescente e limitata superiormente da $c$, quindi convergente, e per quanto visto il limite è $c$.

**Esempio (libro, p. 224-225).** Si risolve $e^{-x} = x$, cioè $f(x) = e^{-x} - x = 0$ su $[0,1]$. Si ha $f'(x) = -e^{-x} - 1 < 0$, $f''(x) = e^{-x} > 0$, $f(0) = 1 > 0$ e $f(1) = e^{-1} - 1 < 0$. Le condizioni 1 e 2 valgono e $f(0)f''(0) > 0$, quindi si parte da $x_0 = 0$ (qui $f$ è decrescente e convessa, e $x_n$ cresce). La ricorrenza è
$$
x_{n+1} = x_n + \frac{e^{-x_n} - x_n}{e^{-x_n} + 1} = \frac{x_n + 1}{1 + e^{x_n}}.
$$
I valori sono $x_1 = 0.5$, $x_2 = 0.566311$, $x_3 = 0.567143165$, $x_4 = 0.567143290$ (calcolati con sympy): già alla terza iterazione le prime sei cifre decimali sono stabili e la radice è $c = 0.5671432904\ldots$. Il libro scrive $e^{-x_4} - x_4 \approx 4.55\cdot10^{-7}$: il mio calcolo dà un residuo di circa $2\cdot10^{-7}$ per $x_3$ e circa $4\cdot10^{-15}$ per $x_4$: il numero del libro è dell'ordine di $x_3$ ma non coincide, quindi non l'ho riportato come valore vero.

> [!question]- Prova: da quale estremo si parte con il metodo di Newton?
> Dall'estremo in cui $f$ e $f''$ hanno lo stesso segno, cioè $f(x_0)f''(x_0) > 0$. Se valgono le ipotesi 1 e 2 uno dei due estremi va sempre bene.

## Esercizi tipo esame

In una pagina a parte, dal più facile al livello del 30: [Formula di Taylor (esercizi)](/uni/analisi-1/formula-di-taylor-esercizi/).

## Errori tipici

- Fermare lo sviluppo troppo presto: $\sin x = x + o(x)$ in un limite con $x^3$ al denominatore dà un risultato sbagliato ($\frac12$ invece di $\frac5{12}$, slide 35). Si sviluppa fino all'ordine del termine più basso del denominatore.
- Dimenticare il punto del limite: $x^2 = o(x)$ vale per $x \to 0$ e non per $x \to +\infty$, dove vale $x = o(x^2)$.
- Sommare o piccoli con ordini diversi tenendo il più alto: $o(x) + o(x^2) = o(x)$, non $o(x^2)$.
- Concludere $\frac{o(1)}{o(1)} = o(1)$: il rapporto di due infinitesimi non è determinato (si può avere $0$, $\ell$ o $\infty$).
- Sviluppare attorno a un punto sbagliato: $e^{2x+3}$ in $x_0 = 0$ non si ottiene sostituendo $y = 2x+3$ nello sviluppo di $e^y$ attorno a $0$, perché per $x = 0$ si ha $y = 3$.
- Usare Peano per stimare un errore numerico in un punto: $o((x-x_0)^n)$ dice solo come l'errore va a zero, non quanto vale. Per la stima serve Lagrange.
- Scrivere un polinomio di Taylor con centro $x_0 \neq 0$ in potenze di $x$ invece che di $(x - x_0)$.
- Maggiorare l'errore di Lagrange con il valore che si vuole approssimare (per $\sqrt e$ con $e^\xi \le \sqrt e$): serve un maggiorante noto, come $3$ o $\sqrt3$ (libro, p. 219).
- Con $f'(x_0) = 0$ e $f''(x_0) = 0$ concludere che non c'è estremo: va guardata la prima derivata non nulla, pari dà estremo e dispari no (libro, complemento 8).
- Applicare Newton partendo dall'estremo sbagliato: si parte dove $f$ e $f''$ hanno lo stesso segno.
- Errori del prof: il segno di $T_3$ di $\tan x$ ($+\frac13x^3$, non $-\frac13x^3$), la cifra $\frac3{4200}$ che va corretta con $\frac1{15360}$, il segno $-\frac{x^6}8$ nel cubo di $-\frac{x^2}2$ nel conto di $\log\cos x$.

## Domande

- Definisci $f(x) = o(1)$ per $x \to x_0$. Perché va sempre specificato il punto $x_0$? Fai un esempio che vale in un punto e non in un altro.

- Scrivi $\lim_{x \to x_0}f(x) = \ell$ con il simbolo $o(1)$. Come si scrive la derivabilità in $x_0$ con $o(x - x_0)$?

- Definisci $g(x) = o(f(x))$ per $x \to x_0$ e scrivi le tre equivalenze della slide. Per $x \to 0$ chi è $o$ di chi tra $x^2$ e $x^3$? E per $x \to +\infty$?

- Date due funzioni infinitesime $f, g$ per $x \to x_0$, come si confrontano? Cosa vuol dire che $f$ è più veloce di $g$?

- Scrivi le regole per $o(x) + o(x^2)$, $x^\alpha\cdot o(x^\beta)$ e $\bigl(o(x^\alpha)\bigr)^\beta$ per $x \to 0$. Perché in una somma si tiene la potenza più bassa?

- Dai la definizione di polinomio di Taylor di ordine $n$ e centro $x_0$ di $f$. Con quali ipotesi su $f$ è definito? Cosa cambia per il polinomio di MacLaurin?

- Enuncia la formula di Taylor con resto di Peano: ipotesi, tesi, significato del resto. Cosa non permette di stimare?

- Enuncia la formula di Taylor con resto di Lagrange. Quali ipotesi servono in più rispetto a Peano? Da dove dipende il punto $\xi$? Che teorema si ottiene per $n = 0$?

- Scrivi gli sviluppi di MacLaurin di $e^x$, $\log(1+x)$, $\sin x$, $\cos x$, $(1+x)^\alpha$ e $\arctan x$, con il resto. Quali hanno solo potenze pari, quali solo dispari?

- Come si imposta un limite $\frac{N(x)}{D(x)}$ per $x \to 0$ con Taylor? Fino a che ordine si sviluppano numeratore e denominatore? Perché $\sin x = x + o(x)$ non basta in $\lim\frac{x^3 + \sin x - x}{2x^3 + x^4}$ e che valore dà quello giusto?

- Quando si può sostituire $y = g(x)$ in uno sviluppo noto di centro $0$? Spiega con $e^{x^2}$, $e^{\sin x}$ e $e^{2x+3}$ quale sostituzione è lecita e quale va corretta.

- Come si calcola un limite per $x \to +\infty$ con Taylor? Come si riconosce una forma $1^\infty$ e come si imposta?

- Come si scrive il polinomio di Taylor di $\log x$ di ordine $3$ in $x_0 = 2$? Come si imposta lo sviluppo di una composizione come $\log(\cos x)$ e a che ordine si fermano i conti?

- Se $f$ è continua e $f(x) = 3x^2 + o(x^2)$ per $x \to 0$, cosa si può dedurre su $f(0)$, $f'(0)$ e $f''(0)$? Cosa non si può dire e perché serve la continuità?

- Cos'è il differenziale $df(x_0)$ di una funzione derivabile? Che relazione c'è con $\Delta f$ e con la retta tangente?

- Enuncia il teorema sul legame tra $f \sim g$ e $f = g + o(g)$. Perché dallo sviluppo con $o$ si può passare a una stima asintotica ma non conviene fare il contrario?

- Qual è lo sviluppo di MacLaurin di $\operatorname{Sh} x$ e di $\operatorname{Ch} x$? Che differenza c'è con quelli di $\sin$ e $\cos$?

- Con quali ipotesi vale la formula di Taylor con resto di Peano di ordine $n$ e con quali quella di Lagrange? Cosa cambia nella tesi (dove sta $\xi$, cosa si sa dell'errore)?

- Come si stima l'errore di $T_n(x)$ con Lagrange? Perché nel calcolo di $\sqrt e$ non si può maggiorare $e^\xi$ con $\sqrt e$?

- Se $f'(x_0) = 0$ e la prima derivata non nulla in $x_0$ è quella di ordine $n$, che cosa si può dire di $x_0$ nei casi $n$ pari e $n$ dispari?

- Qual è la ricorrenza del metodo di Newton e che interpretazione geometrica ha? Quali sono le ipotesi del teorema 4.20 e da quale estremo dell'intervallo si parte?
