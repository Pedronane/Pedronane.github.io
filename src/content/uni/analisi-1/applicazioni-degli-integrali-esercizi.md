---
title: Applicazioni degli integrali (esercizi)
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

Esercizi di [Applicazioni degli integrali](/uni/analisi-1/applicazioni-degli-integrali/). Testo in chiaro, soluzione chiusa: prima provaci da solo. Gli esercizi 68, 69, 70 sono del libro (p. 293; la numerazione è letta dalle bollicine grigie della pagina scansionata, quindi il numero è una lettura mia, il testo no). Il libro non dà i risultati: i conti sono miei, verificati con sympy.

## Crocette (stile parte 1)

**C1.** L'area della regione compresa tra il grafico di $y=\sin x$ e l'asse $x$, per $x\in[0,2\pi]$, vale:

- a) $0$
- b) $2$
- c) $4$
- d) $2\pi$

> [!example]- Soluzione
> **c**. L'area è $\int_0^{2\pi}|\sin x|\,dx=2\int_0^\pi\sin x\,dx=4$. La a) è il valore di $\int_0^{2\pi}\sin x\,dx$, area con segno (le due arcate si compensano). La b) è l'area di una sola arcata. La d) non c'entra.

**C2.** Il trapezoide di $y=f(x)\ge0$ su $[a,b]$ ruota attorno all'asse $x$. Il volume del solido è:

- a) $\pi\int_a^bf(x)\,dx$
- b) $\pi\int_a^bf(x)^2\,dx$
- c) $\pi\Big(\int_a^bf(x)\,dx\Big)^2$
- d) $2\pi\int_a^bf(x)^2\,dx$

> [!example]- Soluzione
> **b**. Ogni fetta di spessore $dx$ è un cilindretto di raggio $f(x)$, volume $\pi f(x)^2\,dx$ (formula (6.2)). La a) dimentica il quadrato del raggio. La c) fa il quadrato dell'integrale invece dell'integrale del quadrato. La d) ha un fattore $2$ che qui non c'è.

**C3.** Si approssima $\int_a^bf$ con il metodo del punto medio e si raddoppia $n$. La stima dell'errore $\frac{K(b-a)^3}{24n^2}$ diventa:

- a) la metà
- b) un quarto
- c) un ottavo
- d) invariata

> [!example]- Soluzione
> **b**. La stima va come $\frac1{n^2}$: sostituendo $n\to2n$ si divide per $4$. La a) vale per un metodo con errore $\frac1n$ (come il rettangolo con estremo sinistro). L'esponente $4$ di una stampa sbagliata del libro darebbe $\frac1{16}$. Notare che è l'errore **massimo garantito** a dividersi per $4$, non l'errore vero in ogni caso.

## Esercizi

**E1 (7 punti).** Area tra due grafici che non si incrociano (impostazione). Calcolare l'area della regione compresa tra la parabola $y=x^2$ e la retta $y=2-x$.

> [!tip]- Indizio
> Gli estremi di integrazione sono i punti dove i due grafici si incontrano: $x^2=2-x$. Poi si decide quale sta sopra.

> [!example]- Soluzione
> $x^2=2-x\iff x^2+x-2=0\iff(x+2)(x-1)=0$, quindi $x=-2$ e $x=1$.
> Su $(-2,1)$ la retta sta sopra la parabola: in $x=0$, $2>0$. Area $=\int_{-2}^1(2-x-x^2)\,dx=\Big[2x-\frac{x^2}2-\frac{x^3}3\Big]_{-2}^1=\Big(2-\frac12-\frac13\Big)-\Big(-4-2+\frac83\Big)=\frac76+\frac{10}3=\frac92$.

**E2 (7 punti).** Area con grafici che si incrociano. Area compresa tra il grafico di $y=x^3-x$ e l'asse $x$ per $x\in[-1,1]$.

> [!tip]- Indizio
> Studia il segno di $x^3-x=x(x-1)(x+1)$ su $[-1,1]$. L'area usa $|x^3-x|$.

> [!example]- Soluzione
> Su $[-1,0]$ vale $x^3-x\ge0$ (per esempio in $x=-\frac12$: $-\frac18+\frac12>0$). Su $[0,1]$ vale $x^3-x\le0$. La funzione è dispari, quindi le due arcate hanno la stessa area e $\int_{-1}^1(x^3-x)\,dx=0$: l'integrale con segno non serve.
> Area $=2\int_0^1(x-x^3)\,dx=2\Big(\frac12-\frac14\Big)=\frac12$.

**E3 (7 punti).** Valor medio e valor efficace. Calcolarli per $f(x)=x^2$ su $[0,2]$, e confrontarli.

> [!example]- Soluzione
> Valor medio $=\frac12\int_0^2x^2\,dx=\frac12\cdot\frac83=\frac43$.
> Valor efficace $=\Big(\frac12\int_0^2x^4\,dx\Big)^{1/2}=\Big(\frac12\cdot\frac{32}5\Big)^{1/2}=\sqrt{\frac{16}5}=\frac4{\sqrt5}\approx1{,}789$.
> Il valor efficace è maggiore del valor medio, come deve essere: la media dei quadrati supera il quadrato della media.

**E4 (7 punti).** Lavoro di una forza (libro, es. 68, p. 293). Calcolare il lavoro della forza $F(x)=\frac kx$ nello spostare un punto da $a$ a $b$, con $0<a<b$.

> [!tip]- Indizio
> Per definizione $L=\int_a^bF(x)\,dx$. La primitiva di $\frac1x$ è $\log x$ (per $x>0$).

> [!example]- Soluzione
> $L=\int_a^b\frac kx\,dx=k\big[\log x\big]_a^b=k\log\frac ba$.
> La funzione è continua su $[a,b]$ perché $a>0$: l'integrale non è improprio. Per $a\to0^+$ il lavoro tende a $+\infty$ (vedi [Integrali generalizzati](/uni/analisi-1/integrali-generalizzati/), $\int_0\frac{dx}{x}$ diverge).

**E5 (7 punti).** Molla (Hooke). Una molla ha costante elastica $k=500$ N/m. Calcolare il lavoro della forza applicata per allungarla da $0{,}02$ m a $0{,}05$ m rispetto alla posizione di riposo.

> [!tip]- Indizio
> La forza applicata è $F_{app}=kx$. Integra da $x_1=0{,}02$ a $x_2=0{,}05$.

> [!example]- Soluzione
> $L=\int_{0{,}02}^{0{,}05}500x\,dx=250\big(0{,}05^2-0{,}02^2\big)=250\,(0{,}0025-0{,}0004)=250\cdot0{,}0021=0{,}525$ J.
> Equivale alla differenza di energia potenziale $\frac12kx_2^2-\frac12kx_1^2$.

**E6 (7 punti).** Lunghezza di un grafico (tre casi).

- a) $y=\frac23x^{3/2}$ su $[0,3]$ (2 punti)
- b) $y=\log\cos x$ su $\big[0,\frac\pi4\big]$ (2 punti)
- c) $y=x^{3/2}$ su $[0,1]$ (libro, p. 291) (3 punti)

> [!tip]- Indizio
> Calcola $y'$ e guarda se $1+y'^2$ è un quadrato perfetto o una quantità che si integra subito. In b) usa $1+\tan^2x=\frac1{\cos^2x}$.

> [!example]- Soluzione
> a) $y'=\sqrt x$, $1+y'^2=1+x$, $\ell=\int_0^3\sqrt{1+x}\,dx=\frac23\big[(1+x)^{3/2}\big]_0^3=\frac23(8-1)=\frac{14}3$. La derivata $y'=\sqrt x$ è continua su $[0,3]$, quindi la formula si applica.
>
> b) $y'=-\tan x$, $1+y'^2=1+\tan^2x=\frac1{\cos^2x}$, $\sqrt{\cdot}=\frac1{\cos x}$ (positivo su $[0,\frac\pi4]$). $\ell=\int_0^{\pi/4}\frac{dx}{\cos x}=\big[\log(\tan x+\sec x)\big]_0^{\pi/4}=\log(1+\sqrt2)\approx0{,}8814$ (una primitiva di $\frac1{\cos x}$ è $\log\big(\frac1{\cos x}+\tan x\big)$; si verifica derivando).
>
> c) Come nel libro: $y'=\frac32\sqrt x$, $\ell=\int_0^1\sqrt{1+\frac94x}\,dx=\frac8{27}\Big[\big(\frac{13}4\big)^{3/2}-1\Big]=\frac{13\sqrt{13}-8}{27}\approx1{,}4397$.

**E7 (7 punti).** Volume attorno all'asse $x$, regione tra due grafici. Calcolare il volume del solido che si ottiene ruotando attorno all'asse $x$ la regione compresa tra $y=\sqrt x$ e $y=x^2$, per $x\in[0,1]$.

> [!tip]- Indizio
> Su $[0,1]$ vale $x^2\le\sqrt x$. La fetta è una corona circolare con raggio esterno $\sqrt x$ e raggio interno $x^2$: area $\pi(R^2-r^2)$.

> [!example]- Soluzione
> $V=\pi\int_0^1\big((\sqrt x)^2-(x^2)^2\big)\,dx=\pi\int_0^1(x-x^4)\,dx=\pi\Big(\frac12-\frac15\Big)=\frac{3\pi}{10}$.
> L'errore tipico è $\pi\int(\sqrt x-x^2)^2$, che non è la formula (si sottraggono i quadrati dei raggi, non i raggi).

**E8 (7 punti).** Volume attorno all'asse $y$ (libro, es. 69, p. 293). Calcolare il volume del solido che si ottiene ruotando attorno all'asse $y$ l'arco di parabola $y=x^2$, $x\in[0,r]$, e chiudendo la figura con il piano $y=r^2$.

> [!tip]- Indizio
> L'asse è $y$: scrivi la curva come $x=f(y)$ con $y\in[0,r^2]$. La fetta a quota $y$ è un cerchio di raggio $f(y)$.

> [!example]- Soluzione
> Da $y=x^2$ con $x\ge0$ si ha $x=\sqrt y$, $y\in[0,r^2]$. Il solido è il «paraboloide pieno» delimitato dalla curva e dal piano $y=r^2$: a quota $y$ la fetta è un cerchio di raggio $\sqrt y$.
> $V=\pi\int_0^{r^2}(\sqrt y)^2\,dy=\pi\int_0^{r^2}y\,dy=\frac{\pi r^4}2$.

**E9 (7 punti).** Volume attorno a entrambi gli assi (libro, es. 70, p. 293). Calcolare il volume dei solidi ottenuti ruotando la curva $y=\sqrt[3]x$, $0\le x\le1$, attorno all'asse $x$ e attorno all'asse $y$.

> [!tip]- Indizio
> Il testo non dice quale regione ruota. Attorno all'asse $x$ si prende la regione sotto la curva. Attorno all'asse $y$ si prende, come in E8, il solido chiuso dal piano $y=1$, e la curva si scrive $x=y^3$.

> [!example]- Soluzione
> **Assunzione dichiarata**: attorno all'asse $x$ ruota la regione $0\le y\le\sqrt[3]x$; attorno all'asse $y$ si chiude con il piano $y=1$ e il solido contiene l'asse (regione tra l'asse $y$ e la curva).
> - Asse $x$: $V_x=\pi\int_0^1\big(x^{1/3}\big)^2\,dx=\pi\int_0^1x^{2/3}\,dx=\pi\cdot\frac35=\frac{3\pi}5$.
> - Asse $y$: da $y=x^{1/3}$ si ha $x=y^3$, $y\in[0,1]$. $V_y=\pi\int_0^1(y^3)^2\,dy=\pi\int_0^1y^6\,dy=\frac\pi7$.

**E10 (7 punti).** Ellissoide (libro, p. 293). Calcolare il volume dell'ellissoide di rotazione ottenuto ruotando attorno all'asse $x$ la parte superiore dell'ellisse $\frac{x^2}9+\frac{y^2}4=1$.

> [!tip]- Indizio
> Qui $a=3$ (semiasse lungo $x$) e $b=2$. Ricava $y=f(x)\ge0$ e integra $\pi f^2$ su $[-a,a]$. Usa il risultato generale del libro, ma controllalo.

> [!example]- Soluzione
> $f(x)=2\sqrt{1-\frac{x^2}9}$ su $[-3,3]$, quindi $f^2=4\Big(1-\frac{x^2}9\Big)$.
> $V=\pi\int_{-3}^34\Big(1-\frac{x^2}9\Big)\,dx=4\pi\Big[x-\frac{x^3}{27}\Big]_{-3}^3=4\pi\big(2\cdot3-2\cdot1\big)=16\pi$.
> Controllo con la formula del libro, $V=\frac43\pi ab^2=\frac43\pi\cdot3\cdot4=16\pi$.

**E11 (7 punti).** Calcolo numerico. Con il metodo del punto medio e $n=4$ approssimare $\ln2=\int_1^2\frac{dx}x$ e dare la stima dell'errore.

> [!tip]- Indizio
> Servono i punti medi dei 4 intervalli di ampiezza $\frac14$ e un maggiorante di $|f''|$ su $[1,2]$, con $f(x)=\frac1x$.

> [!example]- Soluzione
> $h=\frac14$, punti medi $1{,}125;\ 1{,}375;\ 1{,}625;\ 1{,}875$ (cioè $1+\frac{2i-1}8$).
> $s_4=\frac14\Big(\frac1{1{,}125}+\frac1{1{,}375}+\frac1{1{,}625}+\frac1{1{,}875}\Big)=\frac{4448}{6435}\approx0{,}69122$ (verificato con sympy).
> $f''(x)=\frac2{x^3}$, decrescente e positiva su $[1,2]$: $|f''|\le2$ (massimo in $x=1$), $K=2$.
> Stima: $\frac{K(b-a)^3}{24n^2}=\frac{2\cdot1}{24\cdot16}=\frac1{192}\approx0{,}0052$.
> Errore vero: $\ln2-s_4\approx0{,}69315-0{,}69122=0{,}0019$, dentro la stima.

**E12 (7 punti).** Scegliere $n$. Quanti intervalli servono per calcolare $\int_0^\pi\sin x\,dx$ con il metodo del punto medio con errore $\le10^{-3}$? Calcolare poi l'integrale con $n=4$ e confrontare con la stima.

> [!tip]- Indizio
> $f=\sin x$, $f''=-\sin x$, quindi $|f''|\le1$: $K=1$, $b-a=\pi$. Impone $\frac{K(b-a)^3}{24n^2}\le10^{-3}$ e ricava $n$.

> [!example]- Soluzione
> $\frac{\pi^3}{24n^2}\le10^{-3}\iff n^2\ge\frac{10^3\pi^3}{24}\approx1291{,}9\iff n\ge35{,}94$, quindi $n=36$ (con $n=35$, $35^2=1225<1292$, non basta).
> Verifica: con $n=36$ il punto medio dà $2{,}00063$, errore $6{,}3\cdot10^{-4}\le10^{-3}$.
> Con $n=4$: $s_4=\frac\pi4\Big(\sin\frac\pi8+\sin\frac{3\pi}8+\sin\frac{5\pi}8+\sin\frac{7\pi}8\Big)\approx2{,}0523$, errore $0{,}0523$, e la stima dà $\frac{\pi^3}{24\cdot16}\approx0{,}0807$: l'errore vero sta sotto la stima, che è prudente.

**E13 (7 punti).** Scelta di $K$ e di $n$ (funzione senza primitiva elementare, che il libro cita a p. 294). Ricavare $K$ e il numero $n$ per approssimare $\int_0^1e^{-x^2}\,dx$ con errore $\le10^{-4}$.

> [!tip]- Indizio
> $f''(x)=(4x^2-2)e^{-x^2}$. Maggiora separatamente i due fattori su $[0,1]$: quanto vale al massimo $|4x^2-2|$, e quanto $e^{-x^2}$?

> [!example]- Soluzione
> $f'(x)=-2xe^{-x^2}$, $f''(x)=(4x^2-2)e^{-x^2}$. Per $x\in[0,1]$ si ha $4x^2-2\in[-2,2]$, quindi $|4x^2-2|\le2$, e $0<e^{-x^2}\le1$. Quindi $|f''|\le2$ e $K=2$. Un $K$ più piccolo darebbe un $n$ minore, ma bisognerebbe studiare il massimo di $|f''|$ con più fatica.
> $\frac{2}{24n^2}\le10^{-4}\iff n^2\ge\frac{10^4}{12}\approx833{,}3\iff n\ge28{,}9\iff n=29$.
> Verifica: $s_{29}\approx0{,}746861$, il valore vero è $0{,}746824$: errore $3{,}6\cdot10^{-5}\le10^{-4}$.
