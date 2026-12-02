---
title: Primitive e integrazione (esercizi)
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

Esercizi tipo esame di [Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/). Testo in chiaro, soluzione chiusa: prima provaci da solo.

## Crocette (stile parte 1)

**C1.** Siano $G_1$ e $G_2$ due primitive di $f$ su un intervallo $I$. Allora:

- a) $G_1 + G_2$ è una primitiva di $f$
- b) $G_1 - G_2$ è una funzione costante
- c) $\frac{G_1}{G_2}$ è una funzione costante
- d) $G_1 = G_2$

> [!example]- Soluzione
> **b**. $(G_1 - G_2)' = f - f = 0$ su un intervallo, quindi la differenza è costante (slide 35). La a) è falsa: $(G_1 + G_2)' = 2f$. La d) è falsa: $x^2$ e $x^2 + 1$ sono entrambe primitive di $2x$. La c) è falsa: $\frac{x^2}{x^2+1}$ non è costante.

**C2.** $\int_{-2}^2 (x^3 + x^2)\,dx$ vale:

- a) $0$
- b) $\frac{16}{3}$
- c) $\frac{40}{3}$
- d) $\frac{8}{3}$

> [!example]- Soluzione
> **b**. $x^3$ è dispari e il suo integrale su $[-2, 2]$ è $0$; $x^2$ è pari e dà $2\int_0^2 x^2\,dx = 2\cdot\frac83 = \frac{16}{3}$ (slide 52). La a) tratta anche $x^2$ come dispari. La c) tratta tutto come pari, $2\int_0^2(x^3 + x^2)\,dx = 2\left(4 + \frac83\right) = \frac{40}{3}$. La d) dimentica il fattore $2$ del pari.

**C3.** $\int_0^2 xe^{x^2}\,dx$ vale:

- a) $\frac{e^2 - 1}{2}$
- b) $e^4 - 1$
- c) $\frac{e^4 - 1}{2}$
- d) $\frac{e^4 - 1}{4}$

> [!example]- Soluzione
> **c**. Con $t = x^2$ si ha $dt = 2x\,dx$, quindi $\int_0^2 xe^{x^2}\,dx = \frac12\int_0^4 e^t\,dt = \frac{e^4 - 1}{2}$, perché gli estremi diventano $\varphi(0) = 0$ e $\varphi(2) = 4$ (slide 48). La a) tiene gli estremi in $x$, la b) dimentica il fattore $\frac12$, la d) lo scambia con $\frac14$.

## Esercizi

**E1 (7 punti).** Calcolare gli integrali indefiniti.

- a) $\int e^{5x}\,dx$ (1 punto)
- b) $\int \frac{x}{x^2 + 4}\,dx$ (1 punto)
- c) $\int \cos x\,\sin^3 x\,dx$ (1 punto)
- d) $\int \frac{1}{1 + 9x^2}\,dx$ (1 punto)
- e) $\int x^3\sqrt{2x^2 + 1}\,dx$ (3 punti)

> [!example]- Soluzione
> a) $\varphi = 5x$: $\frac15\int 5e^{5x}\,dx = \frac15 e^{5x} + c$.
>
> b) Il numeratore è la derivata di $x^2 + 4$ a meno del fattore $2$: $\frac12\int\frac{2x}{x^2+4}\,dx = \frac12\log(x^2 + 4) + c$ (il modulo non serve, $x^2 + 4 > 0$).
>
> c) $\varphi = \sin x$, $\alpha = 3$: $\frac{\sin^4 x}{4} + c$.
>
> d) $\varphi = 3x$, $\varphi' = 3$, $\frac{1}{1+9x^2} = \frac{1}{1+\varphi^2}$: $\frac13\int\frac{3}{1+(3x)^2}\,dx = \frac13\arctan(3x) + c$.
>
> e) Con $t = 2x^2 + 1$ si ha $x^2 = \frac{t-1}{2}$ e $x\,dx = \frac{dt}{4}$. Allora $x^3\sqrt{2x^2+1}\,dx = x^2\cdot\sqrt{t}\cdot x\,dx = \frac{t-1}{2}\sqrt{t}\,\frac{dt}{4}$. L'integrale è $\frac18\int (t^{3/2} - t^{1/2})\,dt = \frac18\left(\frac25 t^{5/2} - \frac23 t^{3/2}\right) + c = \frac{t^{5/2}}{20} - \frac{t^{3/2}}{12} + c$, cioè $\frac{(2x^2+1)^{5/2}}{20} - \frac{(2x^2+1)^{3/2}}{12} + c$. È la versione con $x^3$ stampata sulla slide 47 (il prof risolve quella con $x$).

**E2 (7 punti).** Integrali definiti.

- a) Calcolare $\int_{-1}^3 |x^2 - 2x|\,dx$ (4 punti).
- b) Sia $f(x) = x^2$ per $x < 1$ e $f(x) = 2$ per $x \ge 1$. Calcolare $\int_0^3 f(x)\,dx$ e dire se $f$ ha una primitiva su $[0, 3]$ (3 punti).

> [!example]- Soluzione
> a) $x^2 - 2x = x(x-2)$ è positiva per $x < 0$ e per $x > 2$, negativa in $(0, 2)$. Una primitiva è $G(x) = \frac{x^3}{3} - x^2$, con $G(-1) = -\frac43$, $G(0) = 0$, $G(2) = -\frac43$, $G(3) = 0$.
> $\int_{-1}^3 |x^2 - 2x|\,dx = (G(0) - G(-1)) - (G(2) - G(0)) + (G(3) - G(2)) = \frac43 + \frac43 + \frac43 = 4$.
>
> b) Si spezza in $1$: $\int_0^1 x^2\,dx + \int_1^3 2\,dx = \frac13 + 4 = \frac{13}{3}$. In $x = 1$ il limite da sinistra è $1$ e da destra è $2$: $f$ ha un salto, quindi non ha una primitiva su $[0, 3]$ (slide 34 e 40). È integrabile perché continua a tratti.

**E3 (7 punti).** Integrazione per parti.

- a) $\int xe^x\,dx$ (2 punti)
- b) $\int \log x\,dx$ (2 punti)
- c) $\int x^2 e^x\,dx$ (3 punti)

> [!example]- Soluzione
> a) $f = x$, $g' = e^x$: $xe^x - \int e^x\,dx = (x - 1)e^x + c$.
>
> b) Si scrive $\log x = \log x\cdot 1$ con $f = \log x$ e $g' = 1$, quindi $f' = \frac1x$ e $g = x$: $x\log x - \int x\cdot\frac1x\,dx = x\log x - x + c$ (per $x > 0$).
>
> c) $f = x^2$, $g' = e^x$: $x^2e^x - \int 2xe^x\,dx$. Il secondo integrale è il doppio di quello del punto a): $x^2e^x - 2(x - 1)e^x + c = (x^2 - 2x + 2)e^x + c$. Il grado del polinomio scende a ogni passo.

**E4 (7 punti).** Sia $f(x) = |x|$ su $\mathbb{R}$.

- a) Trovare la primitiva $G$ di $f$ con $G(0) = 1$ e verificare che $G' = f$ anche in $0$ (3 punti).
- b) Dire se $g(x) = 0$ per $x < 0$ e $g(x) = 2$ per $x \ge 0$ ha una primitiva su $\mathbb{R}$ (2 punti).
- c) Calcolare $\int_{-2}^3 |x|\,dx$ con la formula fondamentale (2 punti).

> [!example]- Soluzione
> a) Per $x \ge 0$ una primitiva è $\frac{x^2}{2}$, per $x < 0$ è $-\frac{x^2}{2}$: insieme $\frac{x|x|}{2}$. Tutte le primitive sono $\frac{x|x|}{2} + c$ e $G(0) = c = 1$, quindi $G(x) = \frac{x|x|}{2} + 1$. In $0$ il rapporto incrementale è $\frac{h|h|/2}{h} = \frac{|h|}{2} \to 0 = f(0)$, quindi $G'(0) = 0$.
>
> b) No. Sarebbe $G = c_1$ su $(-\infty, 0)$ e $G = 2x + c_2$ su $(0, +\infty)$, con $c_1 = c_2$ per la continuità. Allora $G'(0^-) = 0$ e $G'(0^+) = 2$: $G$ non è derivabile in $0$ (slide 34).
>
> c) $G(x) = \frac{x|x|}{2}$: $G(3) - G(-2) = \frac92 - \left(-\frac42\right) = \frac92 + 2 = \frac{13}{2}$.

## Per casa del prof

**P1 (slide 41).** Con $f(x) = -\alpha x^2 + \beta$, $\alpha, \beta > 0$, calcolare l'area del segmento di parabola e confrontarla con il triangolo inscritto.

> [!example]- Soluzione
> Con $a = \sqrt{\beta/\alpha}$: $\int_{-a}^a (-\alpha x^2 + \beta)\,dx = 2\left(-\frac\alpha3 a^3 + \beta a\right) = 2\left(-\frac{\beta a}{3} + \beta a\right) = \frac43\beta a$, perché $\alpha a^2 = \beta$. Il triangolo con base $2a$ e altezza $\beta$ ha area $\beta a$. Il rapporto è $\frac43$.

**P2 (slide 48).** Calcolare $\int_0^1 \frac{1}{e^x + e^{-x}}\,dx$ con $\varphi(x) = e^x$.

> [!example]- Soluzione
> $\frac{1}{e^x + e^{-x}} = \frac{e^x}{e^{2x} + 1}$, quindi con $t = e^x$, $dt = e^x\,dx$ e gli estremi $\varphi(0) = 1$, $\varphi(1) = e$: $\int_1^e \frac{dt}{1 + t^2} = \arctan e - \frac\pi4 \approx 0{,}433$. Il prof sulla pagina scrive $\frac\pi2$ al posto di $\frac\pi4$ (errore di conto).

## Dal libro (cap. 6, §5.1 e §5.3)

Esercizi di fine paragrafo, raggruppati per tipo. Le soluzioni sono svolte qui (il libro non le dà) e ogni primitiva è stata verificata derivando. Le razionali, trigonometriche e irrazionali (libro, es. 17, 19, 36, 37, 40, 41) sono nelle note a parte.

### Integrali immediati e per scomposizione

**L1 (libro, es. 16, p. 280).** $\int \left(x^{5/6} + 2x^{-2} - 3x^{-1} + 2\right)dx$, per $x > 0$.

> [!tip]- Indizio
> Linearità, poi una riga della tabella per ogni addendo. Occhio a $x^{-1}$.

> [!example]- Soluzione
> Si integra termine a termine (linearità, nota teorica).
> - $\int x^{5/6}\,dx = \frac{x^{11/6}}{11/6} = \frac{6}{11}x^{11/6}$;
> - $\int 2x^{-2}\,dx = 2\cdot\frac{x^{-1}}{-1} = -\frac2x$;
> - $\int -3x^{-1}\,dx = -3\log x$ (qui $\alpha = -1$: la formula con $\alpha + 1$ non vale, serve $\log$);
> - $\int 2\,dx = 2x$.
>
> Risultato: $\frac{6}{11}x^{11/6} - \frac2x - 3\log x + 2x + c$.

**L2 (libro, es. 20, p. 280).** $\int \left(\sqrt{x} + \sqrt[3]{x+2} + \frac{1}{x^2}\right)dx$, per $x > 0$.

> [!tip]- Indizio
> Il secondo addendo non è una potenza di $x$ ma di $x + 2$: la sua derivata è $1$, quindi la formula di $x^\alpha$ funziona lo stesso.

> [!example]- Soluzione
> - $\int x^{1/2}\,dx = \frac23x^{3/2}$;
> - $\int (x+2)^{1/3}\,dx$: con $f = x + 2$, $f' = 1$ si usa $\int f^\alpha f'$, quindi $\frac{(x+2)^{4/3}}{4/3} = \frac34(x+2)^{4/3}$;
> - $\int x^{-2}\,dx = -\frac1x$.
>
> Risultato: $\frac23x^{3/2} + \frac34(x+2)^{4/3} - \frac1x + c$.

**L3 (libro, es. 26, p. 280).** $\int \frac{e^{2x} - e^{-x}}{3}\,dx$.

> [!example]- Soluzione
> Si porta fuori $\frac13$ e si integra a pezzi: $\int e^{2x}\,dx = \frac{e^{2x}}{2}$ (con $f = 2x$, $f' = 2$) e $\int e^{-x}\,dx = -e^{-x}$. Quindi $\frac13\left(\frac{e^{2x}}{2} + e^{-x}\right) + c = \frac{e^{2x}}{6} + \frac{e^{-x}}{3} + c$.

**L4 (libro, es. 38, p. 281).** $\int \frac{1}{(x+1)^2}\,dx$.

> [!example]- Soluzione
> $\frac{1}{(x+1)^2} = (x+1)^{-2}$, con $f = x + 1$, $f' = 1$, $\alpha = -2$: $\frac{(x+1)^{-1}}{-1} = -\frac{1}{x+1} + c$, su ciascun intervallo che non contiene $-1$.

**L5 (libro, es. 24, p. 280).** $\int (\tan x)^2\,dx$ e $\int (\tanh x)^2\,dx$.

> [!tip]- Indizio
> Nessuna delle due ha una riga in tabella. Riscrivi il quadrato con una relazione che ti riporti a $\frac{1}{(\cos x)^2}$ e $\frac{1}{(\cosh x)^2}$.

> [!example]- Soluzione
> Da $(\cos x)^2 + (\sin x)^2 = 1$ si ha $(\tan x)^2 = \frac{1}{(\cos x)^2} - 1$. Quindi $\int (\tan x)^2\,dx = \tan x - x + c$.
> Da $(\cosh x)^2 - (\sinh x)^2 = 1$ si ha $(\tanh x)^2 = 1 - \frac{1}{(\cosh x)^2}$. Quindi $\int (\tanh x)^2\,dx = x - \tanh x + c$.

### Forme composte $\int f^\alpha f'$, $\frac{f'}{f}$, $\frac{f'}{1+f^2}$

**L6 (libro, es. 15, p. 280).** In quali casi conviene sostituire? Calcolare $\int (3x+1)^3\,dx$, $\int (3x^2+1)^3\,dx$, $\int x(3x^2+1)^3\,dx$.

> [!tip]- Indizio
> Chiediti, per ciascuno, se all'interno della potenza la derivata della base compare come fattore (a meno di una costante).

> [!example]- Soluzione
> - $(3x+1)^3$: $f = 3x + 1$, $f' = 3$. Manca il $3$: $\frac13\int (3x+1)^3\cdot 3\,dx = \frac13\cdot\frac{(3x+1)^4}{4} = \frac{(3x+1)^4}{12} + c$.
> - $(3x^2+1)^3$: $f = 3x^2 + 1$, $f' = 6x$, ma $6x$ non compare. La sostituzione non chiude, quindi si sviluppa: $(3x^2+1)^3 = 27x^6 + 27x^4 + 9x^2 + 1$ e $\int = \frac{27}{7}x^7 + \frac{27}{5}x^5 + 3x^3 + x + c$.
> - $x(3x^2+1)^3$: qui $f' = 6x$ compare, a meno di $6$: $\frac16\int (3x^2+1)^3\cdot6x\,dx = \frac16\cdot\frac{(3x^2+1)^4}{4} = \frac{(3x^2+1)^4}{24} + c$.

**L7 (libro, es. 22, p. 280).** $\int \left(1 + (\sin x)^2\right)^3\sin 2x\,dx$.

> [!tip]- Indizio
> $\sin 2x = 2\sin x\cos x$. Che cosa è $\left((\sin x)^2\right)'$?

> [!example]- Soluzione
> $\left((\sin x)^2\right)' = 2\sin x\cos x = \sin 2x$. Con $f = 1 + (\sin x)^2$ si ha $f' = \sin 2x$ e l'integrale è $\int f^3f'\,dx = \frac{f^4}{4} = \frac{\left(1 + (\sin x)^2\right)^4}{4} + c$.

**L8 (libro, es. 32, p. 281).** $\int \sqrt{2 + \sin x}\,\cos x\,dx$.

> [!example]- Soluzione
> $f = 2 + \sin x$, $f' = \cos x$, $\alpha = \frac12$: $\int f^{1/2}f'\,dx = \frac{f^{3/2}}{3/2} = \frac23(2+\sin x)^{3/2} + c$. Qui $2 + \sin x \ge 1 > 0$, quindi la radice è definita.

**L9 (libro, es. 18, p. 280).** $\int \cot x\,dx$ e $\int \tanh x\,dx$.

> [!tip]- Indizio
> Scrivi $\cot x = \frac{\cos x}{\sin x}$ e $\tanh x = \frac{\sinh x}{\cosh x}$. Guarda il numeratore rispetto alla derivata del denominatore.

> [!example]- Soluzione
> $\cot x = \frac{\cos x}{\sin x}$ e $(\sin x)' = \cos x$: forma $\frac{f'}{f}$, quindi $\log\vert\sin x\vert + c$.
> $\tanh x = \frac{\sinh x}{\cosh x}$ e $(\cosh x)' = \sinh x$: $\log(\cosh x) + c$ (senza modulo, $\cosh x > 0$).
> Il libro nel testo scrive «cotg gx», che è un errore di stampa per $\cot x$; la tabella del libro a p. 367 dà per $\cot x$ il segno sbagliato (vedi la nota teorica).

**L10 (libro, es. 30, p. 281).** $\int \frac{dx}{x\log x}$.

> [!example]- Soluzione
> $\frac{1}{x\log x} = \frac{1/x}{\log x}$ e $(\log x)' = \frac1x$: forma $\frac{f'}{f}$ con $f = \log x$. Risultato $\log\vert\log x\vert + c$, sui domini con $x > 0$ e $\log x \ne 0$ (cioè $x \ne 1$).

**L11 (libro, es. 34, p. 281).** $\int \frac{1}{x\left(1 + (\log x)^2\right)}\,dx$.

> [!example]- Soluzione
> $f = \log x$, $f' = \frac1x$: $\int \frac{f'}{1 + f^2}\,dx = \arctan f$. Risultato $\arctan(\log x) + c$ per $x > 0$.

**L12 (libro, es. 28, p. 281).** $\int e^{-x^2}x\,dx$.

> [!example]- Soluzione
> $f = -x^2$, $f' = -2x$. Manca il fattore $-2$: $x\,dx = -\frac12\,df$. $\int e^{f}\left(-\frac12 f'\right)dx = -\frac12e^{f} = -\frac12e^{-x^2} + c$.

### Integrali definiti: sostituzione e simmetria

**L13 (libro, es. 21, p. 280).** $\int_0^1 (3x^3 + 1)^2x^2\,dx$.

> [!tip]- Indizio
> Con $\varphi(x) = 3x^3 + 1$ compare $x^2$ come $\varphi'$ a meno di una costante. Non dimenticare di cambiare gli estremi.

> [!example]- Soluzione
> $t = \varphi(x) = 3x^3 + 1$, $dt = 9x^2\,dx$, quindi $x^2\,dx = \frac{dt}{9}$. Gli estremi: $\varphi(0) = 1$ e $\varphi(1) = 4$. Allora $\int_1^4 t^2\frac{dt}{9} = \frac19\left[\frac{t^3}{3}\right]_1^4 = \frac{64 - 1}{27} = \frac{63}{27} = \frac73$.

**L14 (libro, es. 23, p. 280).** $\int_e^{e^2}\frac{1}{x(\log x)^2}\,dx$.

> [!example]- Soluzione
> $\frac{1}{x(\log x)^2} = (\log x)^{-2}\cdot\frac1x$: $f = \log x$, $f' = \frac1x$, $\alpha = -2$. Una primitiva è $-\frac{1}{\log x}$. Allora $\left[-\frac{1}{\log x}\right]_e^{e^2} = -\frac12 + 1 = \frac12$ (si usano $\log e = 1$ e $\log e^2 = 2$).

**L15 (libro, es. 25, p. 280).** $\int_{-1}^1 \frac{x}{1+x^2}\,dx$.

> [!tip]- Indizio
> Guarda la parità dell'integranda prima di cercare una primitiva.

> [!example]- Soluzione
> $\frac{x}{1+x^2}$ è dispari (numeratore dispari, denominatore pari) e continua, l'intervallo $[-1, 1]$ è simmetrico: l'integrale è $0$ per la simmetria (slide 52). Conferma con la primitiva $\frac12\log(1+x^2)$: $\frac12\log2 - \frac12\log2 = 0$.

**L16 (libro, es. 27, p. 280).** $\int_{-1}^1 e^{-\vert x\vert}\,dx$.

> [!example]- Soluzione
> L'integranda è pari: $2\int_0^1e^{-\vert x\vert}\,dx$. Su $[0, 1]$, $\vert x\vert = x$: $2\left[-e^{-x}\right]_0^1 = 2\left(1 - \frac1e\right) = 2 - \frac2e$.

### Integrazione per parti

**L17 (libro, es. 29, p. 281).** $\int (x^2 + 5x + 4)e^x\,dx$.

> [!tip]- Indizio
> Polinomio per $e^x$: si deriva il polinomio. Quanti passi? Il grado è $2$.

> [!example]- Soluzione
> $f = x^2 + 5x + 4$, $g' = e^x$: $\int = (x^2 + 5x + 4)e^x - \int (2x + 5)e^x\,dx$.
> Di nuovo con $f = 2x + 5$: $\int (2x+5)e^x\,dx = (2x + 5)e^x - \int 2e^x\,dx = (2x + 5)e^x - 2e^x = (2x + 3)e^x$.
> Totale: $(x^2 + 5x + 4)e^x - (2x + 3)e^x = (x^2 + 3x + 1)e^x + c$.

**L18 (libro, es. 31, p. 281).** $\int_0^1 xe^{3x}\,dx$.

> [!example]- Soluzione
> Per parti definita: $\int_a^b fg' = [fg]_a^b - \int_a^b f'g$. Con $f = x$, $g' = e^{3x}$, $g = \frac{e^{3x}}{3}$:
> $\int_0^1 xe^{3x}\,dx = \left[\frac{xe^{3x}}{3}\right]_0^1 - \frac13\int_0^1 e^{3x}\,dx = \frac{e^3}{3} - \frac13\left[\frac{e^{3x}}{3}\right]_0^1 = \frac{e^3}{3} - \frac{e^3 - 1}{9} = \frac{2e^3 + 1}{9}\approx 4{,}57$.

**L19 (libro, es. 33, p. 281).** $\int_1^3 x^2\log x\,dx$.

> [!tip]- Indizio
> Per i logaritmi il fattore che si deriva è $\log x$, non la potenza.

> [!example]- Soluzione
> $f = \log x$, $g' = x^2$, $g = \frac{x^3}{3}$:
> $\left[\frac{x^3}{3}\log x\right]_1^3 - \int_1^3\frac{x^3}{3}\cdot\frac1x\,dx = 9\log3 - 0 - \frac13\left[\frac{x^3}{3}\right]_1^3 = 9\log 3 - \frac13\cdot\frac{26}{3} = 9\log3 - \frac{26}{9}$.

**L20 (libro, es. 35, p. 281).** $\int_0^\pi x\cos x\,dx$.

> [!example]- Soluzione
> $f = x$, $g' = \cos x$, $g = \sin x$: $[x\sin x]_0^\pi - \int_0^\pi\sin x\,dx = 0 - [-\cos x]_0^\pi = -(1 + 1) = -2$.

**L21 (libro, es. 39, p. 281).** $\int e^{-x^2}x^3\,dx$.

> [!tip]- Indizio
> Spezza $x^3 = x^2\cdot x$ e usa $e^{-x^2}x$ come il fattore differenziale (L12).

> [!example]- Soluzione
> $f = x^2$, $g' = xe^{-x^2}$, $g = -\frac12e^{-x^2}$ (L12):
> $\int = -\frac12x^2e^{-x^2} + \frac12\int 2x\,e^{-x^2}\,dx = -\frac12x^2e^{-x^2} - \frac12e^{-x^2} = -\frac12(x^2 + 1)e^{-x^2} + c$.

**L22 (variante dell'esempio del libro, p. 278, non è un esercizio del libro).** $\int e^{2x}\cos x\,dx$.

> [!tip]- Indizio
> Prodotto ciclico: due parti con scelta coerente, poi un'equazione in $I$.

> [!example]- Soluzione
> $I = \int e^{2x}\cos x\,dx$. Prima parte: $f = \cos x$, $g' = e^{2x}$, $g = \frac{e^{2x}}{2}$: $I = \frac{e^{2x}\cos x}{2} + \frac12\int e^{2x}\sin x\,dx$.
> Seconda parte con la stessa scelta (si deriva la trigonometrica): $f = \sin x$: $\int e^{2x}\sin x\,dx = \frac{e^{2x}\sin x}{2} - \frac12\int e^{2x}\cos x\,dx = \frac{e^{2x}\sin x}{2} - \frac12I$.
> Allora $I = \frac{e^{2x}\cos x}{2} + \frac{e^{2x}\sin x}{4} - \frac14I$, cioè $\frac54I = \frac{e^{2x}(2\cos x + \sin x)}{4}$, quindi $I = \frac{e^{2x}(2\cos x + \sin x)}{5} + c$.
> Coincide con la formula generale $\frac{e^{ax}(a\cos bx + b\sin bx)}{a^2 + b^2}$ con $a = 2$, $b = 1$.

**L23 (variante, non è un esercizio del libro).** $\int (\log x)^2\,dx$.

> [!example]- Soluzione
> Formula generale con $m = 0$, $n = 2$: $\int (\log x)^2\,dx = x(\log x)^2 - 2\int\log x\,dx = x(\log x)^2 - 2(x\log x - x) = x(\log x)^2 - 2x\log x + 2x + c$.
