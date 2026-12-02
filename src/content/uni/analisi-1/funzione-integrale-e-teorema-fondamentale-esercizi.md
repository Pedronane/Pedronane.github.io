---
title: Funzione integrale e Teorema Fondamentale (esercizi)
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

Esercizi tipo esame di [Funzione integrale e Teorema Fondamentale](/uni/analisi-1/funzione-integrale-e-teorema-fondamentale/). Testo in chiaro, soluzione chiusa: prima provaci da solo. Il prof non ha lasciato esercizi per casa su questa parte. Gli esercizi 4 e 5 del Tutoraggio 9 (<span class="src">pagina 3</span>) sono svolti in [Tutoraggio 9 svolto](/uni/analisi-1/tutoraggio-9-svolto/). Dopo gli esercizi tipo esame ci sono quelli del libro (Bramanti-Pagani-Salsa, cap. 6, p. 288 e p. 310) e alcuni che il libro non ha, scritti qui e marcati come tali.

## Crocette (stile parte 1)

**C1.** Sia $f : [0,2] \to \mathbb{R}$, $f(x) = 1$ per $x \in [0,1]$ e $f(x) = 3$ per $x \in (1,2]$, e sia $F(x) = \int_0^x f(t)\,dt$. Allora:

- a) $F$ non è continua in $1$, perché $f$ non lo è
- b) $F$ è continua in $[0,2]$ ma non derivabile in $1$
- c) $F$ è derivabile in $1$ e $F'(1) = f(1) = 1$
- d) $F$ è derivabile in $[0,2]$ e $F' = f$ ovunque

> [!example]- Soluzione
> **b**. $f$ è integrabile (un salto), quindi $F$ è continua per il punto 1 del teorema. Il punto 2 non si applica in $1$, dove $f$ salta: $F(x) = x$ su $[0,1]$ e $F(x) = 1 + 3(x - 1)$ su $[1,2]$, con derivata sinistra $1$ e destra $3$ in $x = 1$. La a) confonde la continuità di $f$ con quella di $F$; la c) e la d) usano $F' = f$ dove $f$ non è continua.

**C2.** Sia $G(x) = \int_0^{x^2}\sqrt{1 + t^2}\,dt$. Allora $G'(1)$ vale:

- a) $\sqrt2$
- b) $2\sqrt2$
- c) $2$
- d) $G$ non è derivabile in $1$

> [!example]- Soluzione
> **b**. $G(x) = H(x^2)$ con $H(u) = \int_0^u\sqrt{1 + t^2}\,dt$, e $H'(u) = \sqrt{1 + u^2}$ perché l'integranda è continua. Per la regola della catena $G'(x) = \sqrt{1 + x^4}\cdot 2x$, quindi $G'(1) = 2\sqrt2$. La a) dimentica il fattore $2x$ della catena; la c) tiene solo la derivata dell'estremo, $2x = 2$ in $x = 1$, e butta via l'integranda.

**C3.** Sia $g(x) = x$ per $x \in [0,2]$, $x \neq 1$, e $g(1) = 100$. Allora:

- a) $g$ non è integrabile, perché non è continua in $1$
- b) $g$ è integrabile e $\int_0^2 g = 102$
- c) $g$ è integrabile e $\int_0^2 g = 2$
- d) $g$ è integrabile ma l'integrale non si può calcolare

> [!example]- Soluzione
> **c**. $g$ differisce da $f(x) = x$ solo in $x = 1$, quindi per il lemma è integrabile con lo stesso integrale. $\int_0^2 x\,dx$ è l'area del triangolo di base $2$ e altezza $2$, cioè $2$. La a) scambia continuità e integrabilità; la b) somma il valore anomalo come se avesse peso.

**C4.** Il limite $\displaystyle\lim_{x \to 0}\frac1x\int_0^x e^{t^2}\,dt$ vale:

- a) $0$, perché l'integrale tende a $0$
- b) $1$
- c) $e$
- d) non esiste

> [!example]- Soluzione
> **b**. Sia $F(x) = \int_0^x e^{t^2}\,dt$: $F(0) = 0$, quindi $\frac{F(x)}{x} = \frac{F(x) - F(0)}{x - 0}$ è il rapporto incrementale di $F$ in $0$. L'integranda è continua, quindi $F'(0) = e^{0} = 1$. La a) dimentica che anche il denominatore tende a $0$ (forma $\frac00$); la c) valuta l'integranda in $t = 1$.

**C5.** Sia $f(x) = 1$ per $x \neq 0$ e $f(0) = 5$ su $[-1,1]$, e $F(x) = \int_0^x f(t)\,dt$. Allora:

- a) $F$ non è derivabile in $0$, perché $f$ è discontinua in $0$
- b) $F$ è derivabile in $0$ e $F'(0) = 1$
- c) $F$ è derivabile in $0$ e $F'(0) = f(0) = 5$
- d) $F$ non è continua in $0$

> [!example]- Soluzione
> **b**. Per il lemma $f$ ha lo stesso integrale di $g(x) = 1$, quindi $F(x) = x$ per ogni $x$, derivabile con $F'(0) = 1$. La a) legge «$f$ discontinua» come «$F$ non derivabile», vero per un salto ma non per una discontinuità eliminabile; la c) applica $F' = f$ dove $f$ non è continua; la d) dimentica che $F$ è sempre continua.

## Esercizi

**E1 (7 punti).** Sia $f : [0,3] \to \mathbb{R}$ con $f(x) = 2$ per $x \in [0,1]$ e $f(x) = -1$ per $x \in (1,3]$, e sia $F$ la funzione integrale di $f$ con punto base $x_0 = 1$.
a) Scrivere $F(x)$ per $x \in [0,3]$ (3 punti).
b) Dire dove $F$ è continua e dove è derivabile, e calcolare $F'$ dove esiste (2 punti).
c) Trovare massimo e minimo di $F$ su $[0,3]$ (2 punti).

> [!example]- Soluzione
> a) $x \in [0,1]$: $F(x) = \int_1^x 2\,dt = 2(x - 1)$, per estremi scambiati. $x \in (1,3]$: $F(x) = \int_1^x(-1)\,dt = -(x - 1)$. Le due formule danno $0$ in $x = 1$ e si raccordano.
>
> b) $f$ è integrabile, quindi $F$ è continua su $[0,3]$ (punto 1). $f$ è continua fuori da $1$, quindi $F'(x) = 2$ su $(0,1)$ e $F'(x) = -1$ su $(1,3)$. In $1$ la derivata sinistra è $2$ e la destra $-1$: $F$ non è derivabile (spigolo).
>
> c) $F$ cresce su $[0,1]$ e decresce su $[1,3]$. Massimo $F(1) = 0$. Minimo tra gli estremi: $F(0) = -2$ e $F(3) = -2$, quindi il minimo è $-2$, raggiunto in $0$ e in $3$.

**E2 (7 punti).** Sia $F(x) = \int_1^x\frac{t^2 - t - 2}{t^2 + 1}\,dt$ per $x \in \mathbb{R}$.
a) Calcolare $F'$, studiare la monotonia e classificare gli estremi relativi (3 punti).
b) Calcolare $F''$ e studiare la convessità (3 punti).
c) Calcolare $\lim_{x \to 1}\frac{F(x)}{x - 1}$ (1 punto).

> [!example]- Soluzione
> a) L'integranda è continua su $\mathbb{R}$, quindi $F'(x) = \frac{x^2 - x - 2}{x^2 + 1} = \frac{(x - 2)(x + 1)}{x^2 + 1}$. Il denominatore è positivo, quindi il segno è quello di $(x - 2)(x + 1)$: $F' > 0$ per $x < -1$ e per $x > 2$, $F' < 0$ per $-1 < x < 2$. $F$ è crescente su $(-\infty,-1)$, decrescente su $(-1,2)$, crescente su $(2,+\infty)$: massimo relativo in $x = -1$, minimo relativo in $x = 2$.
>
> b) $F''(x) = \frac{(2x - 1)(x^2 + 1) - (x^2 - x - 2)\cdot 2x}{(x^2 + 1)^2} = \frac{x^2 + 6x - 1}{(x^2 + 1)^2}$. Le radici di $x^2 + 6x - 1$ sono $x = -3 \pm \sqrt{10}$. $F'' > 0$ per $x < -3 - \sqrt{10}$ e $x > -3 + \sqrt{10}$ ($F$ convessa), $F'' < 0$ in mezzo ($F$ concava). I due punti sono flessi, perché $F''$ cambia segno.
>
> c) $F(1) = 0$, quindi il limite è il rapporto incrementale di $F$ in $1$, cioè $F'(1) = \frac{(1 - 2)(1 + 1)}{1 + 1} = -1$.

## Dal libro: funzione integrale per tratti

**L1** (libro, es. 84, p. 310). Sia $f(t) = \lvert t \rvert$ e $F(x) = \int_0^x f(t)\,dt$. Calcolare esplicitamente $F(x)$ e disegnarne il grafico. Quante volte è derivabile $F$ su tutto $\mathbb{R}$?

> [!tip]- Indizio
> Per $x < 0$ gli estremi sono scambiati: $\int_0^x = -\int_x^0$, e su $[x,0]$ vale $\lvert t \rvert = -t$.

> [!example]- Soluzione
> - $x \ge 0$: su $[0,x]$ vale $\lvert t \rvert = t$, quindi $F(x) = \int_0^x t\,dt = \frac{x^2}{2}$.
> - $x < 0$: $F(x) = -\int_x^0 (-t)\,dt = -\left[-\frac{t^2}{2}\right]_x^0 = -\frac{x^2}{2}$.
>
> In breve $F(x) = \frac{x\lvert x \rvert}{2}$. Il grafico è dispari: un ramo di parabola convessa per $x \ge 0$, uno di parabola concava per $x \le 0$, con tangente orizzontale in $0$.
>
> $f$ è continua su $\mathbb{R}$, quindi $F'(x) = f(x) = \lvert x \rvert$ in ogni punto, $F \in C^1(\mathbb{R})$. Ma $F' = \lvert x \rvert$ non è derivabile in $0$ (spigolo), quindi $F$ è derivabile **una sola volta** su $\mathbb{R}$: $F''(x) = \operatorname{sgn}(x)$ per $x \neq 0$ e $F''(0)$ non esiste. Coerente con l'osservazione della slide 30: $f \in C^0$, $F \in C^1$ e non di più. Il libro non dà il risultato.

**L2** (libro, es. 85, p. 310). Sia $f(t) = e^{-t}$ per $t > 0$ e $f(t) = 0$ per $t \le 0$, e sia $F(x) = \int_0^x f(t)\,dt$. Calcolare esplicitamente $F(x)$ e tracciarne il grafico. $F$ è continua? È derivabile su tutto $\mathbb{R}$?

> [!tip]- Indizio
> Per $x \le 0$ l'intervallo di integrazione sta dove $f = 0$. Per le derivate in $0$ guarda i limiti laterali di $f$.

> [!example]- Soluzione
> - $x \le 0$: su $[x,0]$ vale $f = 0$, quindi $F(x) = 0$.
> - $x > 0$: $F(x) = \int_0^x e^{-t}\,dt = \left[-e^{-t}\right]_0^x = 1 - e^{-x}$.
>
> Grafico: la retta $y = 0$ per $x \le 0$, poi una curva crescente e concava che parte da $(0,0)$ e si avvicina alla retta $y = 1$ per $x \to +\infty$ (perché $e^{-x} \to 0$).
>
> $F$ è continua: lo dice il punto 1 del teorema (la $f$ è integrabile, con un salto), e si vede perché le due formule danno $0$ in $x = 0$. Derivabilità: $f$ è continua fuori da $0$, quindi $F' = f$ lì. In $0$ i limiti laterali di $f$ sono $f(0^-) = 0$ e $f(0^+) = 1$, diversi, quindi $F'_-(0) = 0$ e $F'_+(0) = 1$: **$F$ non è derivabile in $0$** (punto angoloso). Il libro non dà il risultato.

**L3** (libro, es. 86, p. 310). Sia $f$ la funzione periodica di periodo $2$ (cioè $f(x + 2) = f(x)$ per ogni $x$) che vale $1$ per $0 \le x < 1$ e $0$ per $1 \le x < 2$. a) Disegnare il grafico di $f$. b) Calcolare $F(x) = \int_0^x f(t)\,dt$ per $x \ge 0$. c) Disegnare il grafico di $F$ per $x \ge 0$.

> [!tip]- Indizio
> Calcola prima l'integrale su un periodo intero, poi usa l'additività su $k$ periodi e aggiungi il pezzo che resta.

> [!example]- Soluzione
> a) Il grafico è un'onda quadra: uno scalino a quota $1$ sugli intervalli $[2k, 2k+1)$ e a quota $0$ sugli intervalli $[2k+1, 2k+2)$, per $k \in \mathbb{Z}$.
>
> b) Su un periodo $\int_0^2 f = 1\cdot 1 + 0\cdot 1 = 1$. Per additività su $k$ periodi interi, $\int_0^{2k} f = k$. Sia $k = \lfloor x/2 \rfloor$, cioè $x \in [2k, 2k + 2)$:
> - se $x \in [2k, 2k+1)$: $F(x) = k + \int_{2k}^x 1\,dt = k + (x - 2k) = x - k$;
> - se $x \in [2k+1, 2k+2)$: $F(x) = k + 1$ (il pezzo a quota $0$ non aggiunge area).
>
> Controllo: $F(0{,}5) = 0{,}5$, $F(1{,}5) = 1$, $F(2{,}5) = 1{,}5$, $F(3) = 2$.
>
> c) Il grafico è una scala: tratti con pendenza $1$ su $[2k, 2k+1]$ e tratti orizzontali su $[2k+1, 2k+2]$, che sale di $1$ ogni periodo, quindi in media come $\frac x2$. $F$ è continua ovunque; non è derivabile nei punti interi $x = n$, dove $f$ salta (pendenze $0$ e $1$). I valori di $f$ nei punti di raccordo non contano, per il lemma. Il libro non dà il risultato.

## Dal libro: simmetrie e studio

**L4** (libro, es. 87, p. 310). Sia $F(x) = \int_0^x f(t)\,dt$. Provare che se $f$ è pari allora $F$ è dispari, e se $f$ è dispari allora $F$ è pari.

> [!tip]- Indizio
> Scrivi $F(-x)$ e cambia variabile nell'integrale con $t = -s$.

> [!example]- Soluzione
> Sia $f$ continua (basta anche integrabile). Con $t = -s$ si ha $dt = -ds$, e $t$ da $0$ a $-x$ diventa $s$ da $0$ a $x$:
> $$
> F(-x) = \int_0^{-x} f(t)\,dt = -\int_0^x f(-s)\,ds.
> $$
> - $f$ pari: $f(-s) = f(s)$, quindi $F(-x) = -\int_0^x f(s)\,ds = -F(x)$: $F$ è dispari.
> - $f$ dispari: $f(-s) = -f(s)$, quindi $F(-x) = \int_0^x f(s)\,ds = F(x)$: $F$ è pari.
>
> Verifica: $f = \cos$ è pari e $F = \sin$ è dispari; $f(t) = t$ è dispari e $F = \frac{x^2}{2}$ è pari. Il punto base $0$ serve: con $x_0 = 1$ e $f \equiv 1$ (pari) si ha $F(x) = x - 1$, che non è dispari.

**L5** (libro, es. 88, p. 310). Studiare la funzione integrale $F(x) = \int_0^x\frac{\sin t}{1 + t^2}\,dt$ e tracciarne un grafico plausibile. Suggerimento del libro: non cercare una primitiva elementare dell'integranda, è inutile.

> [!tip]- Indizio
> Tutto si legge da $F' = f$ e $F'' = f'$. Usa l'esercizio L4 per ridurti a $x \ge 0$.

> [!example]- Soluzione
> L'integranda $f(t) = \frac{\sin t}{1 + t^2}$ è continua su $\mathbb{R}$, quindi $F$ è derivabile con $F'(x) = \frac{\sin x}{1 + x^2}$, e $F(0) = 0$. $f$ è dispari, quindi per L4 $F$ è **pari**: basta studiare $x \ge 0$.
>
> **Monotonia.** Il denominatore è positivo, il segno di $F'$ è quello di $\sin x$: $F$ cresce su $(2k\pi, (2k+1)\pi)$ e decresce su $((2k+1)\pi, (2k+2)\pi)$. Massimi relativi in $x = (2k+1)\pi$, minimi relativi in $x = 2k\pi$ per $k \ge 1$. In $x = 0$, $F'$ passa da negativa (per $x < 0$) a positiva: minimo, con $F(0) = 0$.
>
> **Convessità.** $F''(x) = \frac{(1 + x^2)\cos x - 2x\sin x}{(1 + x^2)^2}$. I flessi sono le soluzioni di $(1 + x^2)\cos x = 2x\sin x$, equazione trascendentale senza formula chiusa. Numericamente, per $x > 0$: $x \approx 0{,}798;\ 4{,}297;\ 7{,}601;\ 10{,}814;\ \dots$ (e i simmetrici). $F$ è convessa su $(0; 0{,}798)$ ($F''(0) = 1 > 0$), concava su $(0{,}798; 4{,}297)$, convessa su $(4{,}297; 7{,}601)$, e così via. Il primo massimo, in $\pi \approx 3{,}14$, cade nel tratto concavo; il primo minimo dopo $0$, in $2\pi \approx 6{,}28$, in quello convesso.
>
> **Comportamento all'infinito.** Per $x > 0$, $\lvert\sin t\rvert \le 1$ dà $\lvert F(x)\rvert \le \int_0^x\frac{dt}{1 + t^2} = \arctan x < \frac\pi2$, e per parità lo stesso vale per $x < 0$: $F$ è limitata. I valori numerici dei massimi, $F(\pi) \approx 0{,}716$, $F(3\pi) \approx 0{,}657$, $F(5\pi) \approx 0{,}651$, e dei minimi, $F(2\pi) \approx 0{,}625$, $F(4\pi) \approx 0{,}641$, $F(6\pi) \approx 0{,}644$, si avvicinano: $F$ oscilla con ampiezza che si smorza intorno a un valore $\approx 0{,}647$ (calcolato numericamente; che il limite esista si dimostra con gli integrali generalizzati, non ancora nel corso). Il grafico è quindi pari, con un minimo in $0$, e a destra un'onda smorzata che si assesta su una retta orizzontale vicina a $0{,}65$.

**L6** (libro, es. 83, p. 310). Si considerino le funzioni di Fresnel $C(x) = c_1\int_0^x\cos(t^2)\,dt$ e $S(x) = c_2\int_0^x\sin(t^2)\,dt$, con $c_1, c_2 > 0$ (il libro non fissa le costanti: qui si assumono positive). Calcolare le derivate prima e seconda e determinare i punti di massimo, minimo e flesso.

> [!tip]- Indizio
> Le due $f$ sono pari, quindi $C$ e $S$ sono dispari (L4): basta $x \ge 0$. I punti stazionari sono gli zeri di $\cos(x^2)$ o di $\sin(x^2)$, cioè $x^2$ uguale a multipli di $\frac\pi2$.

> [!example]- Soluzione
> Per il teorema $C'(x) = c_1\cos(x^2)$ e $S'(x) = c_2\sin(x^2)$. Derivando: $C''(x) = -2c_1x\sin(x^2)$ e $S''(x) = 2c_2x\cos(x^2)$.
>
> **$C$.** $C'(x) = 0$ per $x^2 = \frac\pi2 + k\pi$, cioè $x_k = \sqrt{\frac\pi2 + k\pi}$ con $k = 0, 1, 2, \dots$ (i punti negativi $-x_k$ hanno natura opposta, perché $C$ è dispari: un massimo in $x_k$ è un minimo in $-x_k$). Qui $C''(x_k) = -2c_1x_k\sin(\frac\pi2 + k\pi) = -2c_1x_k(-1)^k$: negativa per $k$ pari, positiva per $k$ dispari. Quindi massimi in $x_0 \approx 1{,}253$, $x_2 \approx 2{,}802$, $\dots$ e minimi in $x_1 \approx 2{,}171$, $x_3 \approx 3{,}316$, $\dots$ per $x > 0$ (valori $C(x_k)/c_1$: $C(x_0)/c_1 \approx 0{,}977$, $C(x_1)/c_1 \approx 0{,}402$, $C(x_2)/c_1 \approx 0{,}803$, $C(x_3)/c_1 \approx 0{,}477$). Flessi dove $C''$ cambia segno: $C'' = 0$ per $x = 0$ e per $\sin(x^2) = 0$, cioè $x = \pm\sqrt{k\pi}$ con $k \ge 1$. In $x = 0$, $C''(x) \approx -2c_1x^3$ cambia segno: flesso.
>
> **$S$.** $S'(x) = 0$ per $\sin(x^2) = 0$: $x = 0$ e $x = \pm\sqrt{k\pi}$. In $x = 0$ $S'$ resta positiva da entrambi i lati: non è un estremo, ma $S''(0) = 0$ e $S''$ cambia segno ($S'' \approx 2c_2x$): flesso a tangente orizzontale. In $x_k = \sqrt{k\pi}$, $S''(x_k) = 2c_2x_k(-1)^k$: massimi per $k$ dispari ($x \approx 1{,}772;\ 3{,}070$), minimi per $k$ pari ($x \approx 2{,}507;\ 3{,}545$). Flessi dove $\cos(x^2) = 0$, cioè $x = \pm\sqrt{\frac\pi2 + k\pi}$, oltre a $x = 0$. Anche qui $S$ è dispari: un massimo in $x_k > 0$ è un minimo in $-x_k$ e viceversa.

## Dal libro: valor medio e valore efficace

**L7** (libro, es. 64, p. 288). Sia $f(t) = a_0 + a_1\cos\omega t + b_1\sin\omega t$. Calcolare valor medio e valore efficace di $f$ su un periodo $T = \frac{2\pi}{\omega}$. Generalizzare a $f(t) = a_0 + \sum_{k=1}^n\{a_k\cos k\omega t + b_k\sin k\omega t\}$.

> [!tip]- Indizio
> Sviluppa $f^2$ e integra termine per termine su un periodo: $\cos$ e $\sin$ valgono in media $0$, $\cos^2$ e $\sin^2$ valgono in media $\frac12$. Per la generalizzazione servono gli integrali $\int_{-\pi}^\pi \cos(nx)\cos(mx)\,dx$ del [Tutoraggio 9 svolto](/uni/analisi-1/tutoraggio-9-svolto/).

> [!example]- Soluzione
> **Valor medio.** $\int_0^T\cos\omega t\,dt = \int_0^T\sin\omega t\,dt = 0$ (periodo intero), quindi $f_M = \frac1T\int_0^T f\,dt = a_0$.
>
> **Valore efficace.** $f^2 = a_0^2 + a_1^2\cos^2\omega t + b_1^2\sin^2\omega t + 2a_0a_1\cos\omega t + 2a_0b_1\sin\omega t + 2a_1b_1\sin\omega t\cos\omega t$. Sul periodo:
> - $\frac1T\int_0^T\cos^2\omega t\,dt = \frac1T\int_0^T\sin^2\omega t\,dt = \frac12$ (da $\cos^2 = \frac{1 + \cos 2x}{2}$);
> - i termini in $\cos\omega t$ e $\sin\omega t$ valgono $0$;
> - $\sin\omega t\cos\omega t = \frac12\sin 2\omega t$ vale $0$ in media.
>
> Quindi $f_E^2 = a_0^2 + \frac{a_1^2 + b_1^2}{2}$ e $f_E = \sqrt{a_0^2 + \frac{a_1^2 + b_1^2}{2}}$.
>
> **Generalizzazione.** $f_M = a_0$ ancora. Nel quadrato i prodotti tra armoniche diverse ($\cos k\omega t\cos m\omega t$, $\sin k\omega t\cos m\omega t$, $k \neq m$) hanno integrale nullo su un periodo (ortogonalità), e restano i quadrati: $f_E^2 = a_0^2 + \frac12\sum_{k=1}^n(a_k^2 + b_k^2)$. Il libro non dà il risultato; verificato con $n = 2$.

## Fuori dal libro: estremi variabili, limiti ed equazioni

Il libro non ha esercizi su questi tipi, che escono negli scritti: gli esercizi seguenti sono scritti qui.

**X1.** Calcolare la derivata di a) $G(x) = \int_x^{x^2}\ln(1 + t^2)\,dt$ e il valore $G'(1)$; b) $H(x) = \int_0^{\sin x}\sqrt{1 - t^2}\,dt$, e i valori $H'(0)$ e $H'(\pi)$.

> [!tip]- Indizio
> Regola della sezione «Derivare una funzione integrale con estremi variabili»: integranda negli estremi per le derivate degli estremi. Occhio a $\sqrt{1 - \sin^2 x}$.

> [!example]- Soluzione
> a) $a(x) = x$, $b(x) = x^2$: $G'(x) = \ln(1 + x^4)\cdot 2x - \ln(1 + x^2)\cdot 1$. In $x = 1$: $2\ln 2 - \ln 2 = \ln 2$.
>
> b) $a(x) = 0$ (derivata $0$), $b(x) = \sin x$: $H'(x) = \sqrt{1 - \sin^2 x}\cdot\cos x = \lvert\cos x\rvert\cos x$, perché $\sqrt{u^2} = \lvert u \rvert$. In $x = 0$: $1\cdot 1 = 1$. In $x = \pi$: $\lvert -1\rvert\cdot(-1) = -1$. Scrivere $\cos^2 x$ per ogni $x$ darebbe $+1$ in $\pi$, sbagliato. (Su $(-\frac\pi2, \frac\pi2)$, dove $\cos x > 0$, $H' = \cos^2 x$.)

**X2.** Calcolare, se esistono, i limiti:
a) $\displaystyle\lim_{x \to 0}\frac{\int_0^x(e^{t^2} - 1)\,dt}{x - \sin x}$
b) $\displaystyle\lim_{x \to +\infty}\frac{\int_0^x e^{t^2}\,dt}{e^{x^2}/x}$
c) $\displaystyle\lim_{x \to 0}\frac1x\int_x^{2x}\cos(t^2)\,dt$
d) $\displaystyle\lim_{x \to 0^+}\frac{\int_0^x\sin(t^2)\,dt}{x^\alpha}$ al variare di $\alpha > 0$ (si prende $x > 0$ perché $x^\alpha$ non è definita per $x < 0$ se $\alpha$ non è intero).

> [!tip]- Indizio
> Riconosci la forma ($\frac00$ o $\frac\infty\infty$), poi De L'Hôpital: la derivata di un integrale si fa con il teorema fondamentale (e con la regola della catena se l'estremo non è $x$). Non cercare primitive di $e^{t^2}$.

> [!example]- Soluzione
> a) Numeratore e denominatore tendono a $0$ (l'integrale su $[0,0]$ vale $0$, $x - \sin x \to 0$): forma $\frac00$. Derivando: $\frac{e^{x^2} - 1}{1 - \cos x}$, ancora $\frac00$; derivando di nuovo: $\frac{2xe^{x^2}}{\sin x} \to \frac{2x}{x}\cdot 1 = 2$. Limite $2$. Controllo con Taylor: $e^{t^2} - 1 \sim t^2$ dà numeratore $\sim\frac{x^3}{3}$, e $x - \sin x \sim\frac{x^3}{6}$: rapporto $2$.
>
> b) Il numeratore tende a $+\infty$ ($e^{t^2} \ge 1$ dà $\int_0^x e^{t^2}\,dt \ge x$) e il denominatore pure: forma $\frac\infty\infty$. Numeratore derivato: $e^{x^2}$. Denominatore: $\frac{d}{dx}\frac{e^{x^2}}{x} = \frac{2x\cdot x\,e^{x^2} - e^{x^2}}{x^2} = e^{x^2}\left(2 - \frac1{x^2}\right)$. Il rapporto delle derivate è $\frac{1}{2 - 1/x^2} \to \frac12$, quindi il limite è $\frac12$.
>
> c) Forma $\frac00$ (integrale su $[x,2x]$ che si restringe, denominatore $x$). Derivando il numeratore con la regola degli estremi variabili: $\frac{d}{dx}\int_x^{2x}\cos(t^2)\,dt = \cos(4x^2)\cdot 2 - \cos(x^2)\cdot 1 \to 2 - 1 = 1$, e il denominatore diventa $1$. Limite $1$. Lo si vede anche con la media: l'integrale è $x\cdot\cos(c^2)$ con $c \in [x,2x]$, che tende a $x\cdot 1$.
>
> d) Con $\sin(t^2) \sim t^2$ si ha $\int_0^x\sin(t^2)\,dt \sim\frac{x^3}{3}$, e il rapporto è $\sim\frac{x^{3-\alpha}}{3}$. Con De L'Hôpital (forma $\frac00$ perché $\alpha > 0$) il rapporto diventa $\frac{\sin(x^2)}{\alpha x^{\alpha-1}} \sim\frac{x^{2-\alpha+1}}{\alpha} = \frac{x^{3-\alpha}}{\alpha}$, che per $\alpha = 3$ vale $\frac{x^0}{3} = \frac13$ (stesso risultato di Taylor, con un altro conto). Quindi, per $x \to 0^+$, il limite vale $0$ per $\alpha < 3$, $\frac13$ per $\alpha = 3$, $+\infty$ per $\alpha > 3$.
> Verifiche numeriche: a) $\approx 2{,}0000007$ per $x = 10^{-3}$, b) $\approx 0{,}5003$ per $x = 30$, c) $\approx 0{,}99999997$ per $x = 0{,}01$, d) $\frac13$ con $\alpha = 3$.

**X3.** Dimostrare che l'equazione $\displaystyle\int_0^x e^{-t^2}\,dt = \frac12$ ha una e una sola soluzione reale, e darne un valore approssimato.

> [!tip]- Indizio
> Monotonia di $F$ da $F' = e^{-x^2}$, poi teorema degli zeri. Per una stima di $F(1)$ usa $e^{-s} \ge 1 - s$.

> [!example]- Soluzione
> Sia $F(x) = \int_0^x e^{-t^2}\,dt$. È continua e derivabile con $F'(x) = e^{-x^2} > 0$: $F$ è strettamente crescente, quindi iniettiva, quindi l'equazione $F(x) = \frac12$ ha al più una soluzione.
> Esistenza: $F(0) = 0 < \frac12$. Da $e^{-s} \ge 1 - s$ con $s = t^2$: $F(1) \ge \int_0^1(1 - t^2)\,dt = 1 - \frac13 = \frac23 > \frac12$. Per il teorema degli zeri applicato a $F - \frac12$ su $[0,1]$ esiste una soluzione in $(0,1)$.
> Per $x < 0$, $F(x) < 0 < \frac12$ (strettamente crescente da $F(0) = 0$): nessuna soluzione. La soluzione è unica, $x \approx 0{,}551$ (calcolata numericamente; $F(1) \approx 0{,}7468$).
