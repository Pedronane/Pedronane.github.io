---
title: Applicazioni degli integrali
materia: analisi-1
materiaNome: Analisi Matematica 1
materiaBreve: Analisi 1
cfu: 12
hub: false
tipo: teoria
stato: bozza
data: 2026-12-02
lezioni: []
ordine: 999
---

> [!warning] Nota scritta dal libro, non dalle slide
> Il prof non ha ancora fatto questo argomento (ultima lezione 1/12, ferma all'integrazione per parti). Le sezioni sono prese dal libro di testo, Bramanti-Pagani-Salsa, *Analisi matematica 1*, cap. 6, e si citano «libro, p. N». Quando arrivano le slide si integrano qui il lessico, le notazioni e gli esempi del prof.
> Il libro non contiene: aree tra due grafici come sezione a parte, né i metodi dei trapezi e di Cavalieri-Simpson (nel §7 c'è solo il metodo del punto medio). L'area tra due grafici è costruita qui dall'area con segno e dalla linearità.

Argomento di [Analisi Matematica 1](/uni/analisi-1/). Viene dopo [Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/) (come si calcola una primitiva) e usa [Integrale di Riemann](/uni/analisi-1/integrale-di-riemann/) (che cos'è l'integrale e il teorema della media). Per gli integrali su intervalli illimitati o con funzioni illimitate vedi [Integrali generalizzati](/uni/analisi-1/integrali-generalizzati/).

> [!abstract] Per l'esame
> - **Saper enunciare**: area come integrale con segno e area tra due grafici $\int_a^b|f-g|$; valor medio e valor efficace; lavoro $L=\int_a^bF(x)\,dx$; lunghezza del grafico $\int_a^b\sqrt{1+f'(x)^2}\,dx$ (con l'ipotesi $f\in C^1$); volume di rotazione $\pi\int_a^bf(x)^2\,dx$; il teorema 6.7 sull'errore del punto medio, $\frac{K(b-a)^3}{24n^2}$.
> - **Saper fare**: impostare l'integrale dal problema geometrico o fisico (che funzione, quali estremi, quale asse), calcolarlo, e dare una stima a priori dell'errore del punto medio scegliendo $n$.
> - **Dove esce**: argomento non ancora fatto dal prof, quindi è una supposizione, da verificare con le slide: un esercizio di impostazione e calcolo (area, volume, lunghezza) o di stima numerica sul modello degli esercizi del libro.

## Lezione

### Area con segno e area tra due grafici (libro, p. 259-262; costruzione mia)

> [!abstract] Area e integrale
> Se $f\ge0$ su $[a,b]$, $\int_a^bf(x)\,dx$ è l'area della regione compresa tra il grafico di $f$, l'asse $x$ e le rette $x=a$, $x=b$ (libro, p. 260). Se $f$ cambia segno, l'integrale è l'area delle parti sopra l'asse **meno** l'area delle parti sotto (area con segno).
> Se $f,g$ sono continue su $[a,b]$, l'area della regione compresa tra i due grafici è
> $$
> \int_a^b|f(x)-g(x)|\,dx.
> $$
> Se $f\ge g$ su tutto $[a,b]$ il valore assoluto si toglie: l'area è $\int_a^b\big(f(x)-g(x)\big)\,dx$.

**Leggila così**
- $f-g$: l'altezza della striscia tra i due grafici in $x$ (la distanza verticale).
- $|f-g|$: serve perché l'area è sempre positiva, anche dove $g$ sta sopra $f$.
- Se i grafici si incrociano, si trovano i punti $f=g$, si spezza $[a,b]$ in intervalli dove un grafico sta sempre sopra l'altro, e su ciascuno si integra «sopra meno sotto».
- Perché vale la formula: se $f\ge g\ge0$ la regione è quella sotto $f$ privata di quella sotto $g$, quindi area $=\int f-\int g=\int(f-g)$ per la linearità dell'integrale. Se $g$ ha segno qualsiasi basta spostare entrambi i grafici verso l'alto della stessa quantità $c$ (le altezze $f-g$ non cambiano e $f+c\ge g+c\ge0$).

**Interpretazioni.** Il libro (p. 261-262) legge l'integrale anche così: lo spazio percorso in $[0,T]$ con velocità $v(t)$ è $\int_0^Tv(t)\,dt$ (spostamento netto), e il lavoro in una trasformazione a temperatura costante da $(p_A,V_A)$ a $(p_B,V_B)$ è $\int_{V_A}^{V_B}p(V)\,dV$.

**Esempio.** Area tra $y=x$ e $y=x^2$ su $[0,1]$. Si risolve $x=x^2$: $x=0$ o $x=1$. Su $(0,1)$ vale $x>x^2$ (per esempio in $x=\frac12$: $\frac12>\frac14$). Area $=\int_0^1(x-x^2)\,dx=\frac12-\frac13=\frac16$.

**Esempio.** Area tra $y=\sin x$ e $y=\cos x$ su $[0,\pi]$. Si risolve $\sin x=\cos x$ in $[0,\pi]$: $x=\frac\pi4$. Su $[0,\frac\pi4]$ vale $\cos x\ge\sin x$, su $[\frac\pi4,\pi]$ vale $\sin x\ge\cos x$. Area $=\int_0^{\pi/4}(\cos x-\sin x)\,dx+\int_{\pi/4}^\pi(\sin x-\cos x)\,dx$.
- Prima: $[\sin x+\cos x]_0^{\pi/4}=\sqrt2-1$.
- Seconda: $[-\cos x-\sin x]_{\pi/4}^\pi=(1-0)-(-\sqrt2)=1+\sqrt2$.
- Totale: $2\sqrt2$.

> [!question]- Prova: l'integrale $\int_0^{2\pi}\sin x\,dx$ vale $0$. Qual è l'area tra il grafico del seno e l'asse $x$ su $[0,2\pi]$?
> L'area è $\int_0^{2\pi}|\sin x|\,dx=2\int_0^\pi\sin x\,dx=2\cdot2=4$. L'integrale dà $0$ perché le due arcate si compensano (area con segno).

### Valor medio e valor efficace (libro, p. 266)

> [!abstract] Definizione (libro, p. 266)
> Sia $f$ continua su $[a,b]$. Si chiamano
> $$
> \text{valor medio di }f\text{ su }[a,b]=\frac{1}{b-a}\int_a^bf(x)\,dx,\qquad\text{valor efficace di }f\text{ su }[a,b]=\left(\frac{1}{b-a}\int_a^b\big[f(x)\big]^2\,dx\right)^{1/2}.
> $$

**Leggila così**
- Il valor medio è l'altezza del rettangolo di base $b-a$ che ha la stessa area con segno del grafico. È la media aritmetica di $n$ valori «fatta con infiniti valori»: con $x_j$ equidistanti, $\frac{1}{n}\sum_{j=1}^nf(\xi_j)=\frac{S_n}{b-a}$ tende al valor medio, e $S_n$ è la somma di Cauchy-Riemann.
- Il teorema della media ([Integrale di Riemann](/uni/analisi-1/integrale-di-riemann/)) dice che, per $f$ continua, il valor medio è assunto: esiste $c\in[a,b]$ con $f(c)=\frac{1}{b-a}\int_a^bf$.
- Il valor efficace è la radice della media dei quadrati. Serve quando i valori positivi e negativi si compenserebbero nella media semplice: è sempre $\ge0$, e non è mai minore del valore assoluto del valor medio.

**Esempio.** $f(x)=x^2$ su $[0,3]$: valor medio $\frac13\int_0^3x^2\,dx=\frac13\cdot9=3$.

**Esempio.** $f(x)=\sin x$ su $[0,2\pi]$. Valor medio: $\frac{1}{2\pi}\int_0^{2\pi}\sin x\,dx=0$. Valor efficace: $\int_0^{2\pi}\sin^2x\,dx=\pi$ (perché $\sin^2x=\frac{1-\cos2x}{2}$), quindi $\left(\frac{\pi}{2\pi}\right)^{1/2}=\frac{1}{\sqrt2}=\frac{\sqrt2}{2}$. In generale per $A\sin(\omega t)$ su un periodo il valor efficace è $\frac{A}{\sqrt2}$.

> [!question]- Prova: valor medio e valor efficace di $f(x)=x$ su $[0,2]$.
> Valor medio $=\frac12\int_0^2x\,dx=\frac12\cdot2=1$. Valor efficace $=\left(\frac12\int_0^2x^2\,dx\right)^{1/2}=\left(\frac12\cdot\frac83\right)^{1/2}=\frac{2}{\sqrt3}\approx1{,}155$, maggiore del valor medio.

### Lavoro di una forza ed energia di una molla (libro, p. 289-290)

> [!abstract] Lavoro di una forza (libro, p. 290)
> Una forza $F(x)$ che agisce lungo l'asse $x$ e sposta un punto materiale da $a$ a $b$ compie il lavoro
> $$
> L=\int_a^bF(x)\,dx.
> $$
> **Legge di Hooke** (libro, p. 289): una molla richiama la massa con la forza $F=-kx$, dove $x$ è lo spostamento dalla posizione di riposo e $k>0$ è la costante elastica.

**Leggila così**
- $dL=F\,dx$: su uno spostamento piccolissimo $dx$ la forza si può considerare costante, quindi il lavoro è forza per spostamento. L'integrale somma tutti questi pezzi.
- Per tenere la massa ferma contro la molla, la forza applicata è $F_{app}=-F=kx$ (uguale e contraria).
- Il lavoro che la forza applicata compie per portare la massa da $0$ a $x_f$ è $L=\int_0^{x_f}kx\,dx=\Big[\frac k2x^2\Big]_0^{x_f}=\frac12kx_f^2$. Questo lavoro si immagazzina nella molla come energia potenziale elastica.

> [!warning] Segno dell'energia potenziale: il libro sbaglia
> A p. 290 il libro conclude $E_{pot}=-\frac12kx_f^2$ (dopo aver posto $E_{pot}=-L$). Il segno non torna: $L$ è già il lavoro della forza applicata, cioè l'energia che la molla accumula, e l'energia potenziale elastica è $E_{pot}=+L=+\frac12kx_f^2$ (è sempre $\ge0$ ed è nulla nella posizione di riposo). Il lavoro della forza elastica $F=-kx$ è invece $-\frac12kx_f^2$. Qui si usa la forma corretta.

**Esempio.** Molla con $k=200$ N/m. Per allungarla di $0{,}1$ m: $L=\frac12\cdot200\cdot0{,}1^2=1$ J. Da un allungamento di $0{,}1$ m a uno di $0{,}2$ m: $L=\int_{0{,}1}^{0{,}2}200x\,dx=100\,(0{,}2^2-0{,}1^2)=3$ J. Il lavoro per spostarsi di altri $0{,}1$ m è tre volte maggiore del primo: la molla è sempre più dura.

### Lunghezza del grafico (libro, p. 290-291)

> [!abstract] Lunghezza di un grafico (libro, p. 291)
> Sia $f:[a,b]\to\mathbb R$ derivabile con derivata continua ($f\in C^1$). La lunghezza del grafico di $f$ è
> $$
> \ell=\int_a^b\sqrt{1+f'(x)^2}\,dx.
> $$

**Leggila così**
- Si approssima il grafico con la spezzata che unisce i punti $P_i=(x_i,f(x_i))$ del grafico, con $x_0=a<x_1<\dots<x_n=b$ equidistanti. La spezzata è più corta del grafico (un segmento è il cammino più breve tra due punti), quindi dà un'approssimazione per difetto.
- Si definisce $\ell$ come il limite delle lunghezze $\ell_n$ delle spezzate per $n\to\infty$, se esiste finito.
- Il teorema di Lagrange fa comparire la derivata: sul tratto $[x_{i-1},x_i]$ esiste $\xi_i$ con $f(x_i)-f(x_{i-1})=f'(\xi_i)(x_i-x_{i-1})$. L'ipotesi $f\in C^1$ garantisce che $\sqrt{1+f'^2}$ sia continua, quindi integrabile.
- La funzione $\sqrt{1+f'^2}$ vale sempre almeno $1$: la lunghezza del grafico è almeno $b-a$ (la lunghezza del segmento sull'asse $x$).

> [!note]- Dimostrazione
> Sia $h=\frac{b-a}{n}$ e $x_i=a+ih$. Il segmento tra $P_{i-1}$ e $P_i$ ha lunghezza, per il teorema di Pitagora,
> $$
> \sqrt{(x_i-x_{i-1})^2+\big(f(x_i)-f(x_{i-1})\big)^2}.
> $$
> Per Lagrange su $[x_{i-1},x_i]$ esiste $\xi_i$ con $f(x_i)-f(x_{i-1})=f'(\xi_i)(x_i-x_{i-1})$, quindi la lunghezza è
> $$
> \sqrt{(x_i-x_{i-1})^2\big(1+f'(\xi_i)^2\big)}=(x_i-x_{i-1})\sqrt{1+f'(\xi_i)^2}
> $$
> (si è estratto $(x_i-x_{i-1})>0$ dalla radice). Sommando,
> $$
> \ell_n=\sum_{i=1}^n\sqrt{1+f'(\xi_i)^2}\,(x_i-x_{i-1}).
> $$
> Questa è una somma di Cauchy-Riemann (con punti $\xi_i\in[x_{i-1},x_i]$) della funzione continua $\sqrt{1+f'(x)^2}$. Una funzione continua è integrabile e le sue somme di Cauchy-Riemann convergono all'integrale ([Integrale di Riemann](/uni/analisi-1/integrale-di-riemann/)). Quindi $\ell_n\to\int_a^b\sqrt{1+f'(x)^2}\,dx$.

**Esempio del libro (p. 291): $y=x^{3/2}$ su $[0,a]$.** $y'=\frac32\sqrt x$, quindi $1+y'^2=1+\frac94x$ e
$$
\ell=\int_0^a\sqrt{1+\tfrac94x}\,dx=\Big[\tfrac49\cdot\tfrac23\big(1+\tfrac94x\big)^{3/2}\Big]_0^a=\frac{8}{27}\Big[\big(1+\tfrac94a\big)^{3/2}-1\Big].
$$
Per $a=1$: $\frac{8}{27}\big[(\frac{13}{4})^{3/2}-1\big]=\frac{13\sqrt{13}-8}{27}\approx1{,}4397$ (verificato con sympy).

**Esempio del libro (p. 291): la parabola $y=x^2$ su $[0,a]$.** $y'=2x$, quindi $\ell=\int_0^a\sqrt{1+4x^2}\,dx$. Il libro sostituisce $2x=\operatorname{Sh}t$ (seno iperbolico: $\operatorname{Sh}t=\frac{e^t-e^{-t}}{2}$, $\operatorname{Ch}t=\frac{e^t+e^{-t}}{2}$, con $\operatorname{Ch}^2t-\operatorname{Sh}^2t=1$), cioè $dx=\frac12\operatorname{Ch}t\,dt$ e $\sqrt{1+4x^2}=\operatorname{Ch}t$:
- $\ell=\frac12\int_0^{\operatorname{SettSh}2a}\operatorname{Ch}^2t\,dt$, dove $\operatorname{SettSh}$ è l'inversa di $\operatorname{Sh}$ (il libro la scrive così; in altre notazioni $\operatorname{arcsinh}$ o $\operatorname{asinh}$);
- una primitiva di $\operatorname{Ch}^2t$ è $\frac12(\operatorname{Sh}t\operatorname{Ch}t+t)$;
- con $\operatorname{Sh}t=2a$ e $\operatorname{Ch}t=\sqrt{1+4a^2}$ si ottiene
$$
\ell=\frac14\Big(2a\sqrt{1+4a^2}+\log\big(2a+\sqrt{1+4a^2}\big)\Big).
$$
Per $a=1$: $\frac14\big(2\sqrt5+\log(2+\sqrt5)\big)\approx1{,}4789$ (verificato con sympy; $\log(2+\sqrt5)=\operatorname{SettSh}2$).
Anche per una parabola il risultato è complicato. Per un quarto di ellisse $y=b\sqrt{1-\frac{x^2}{a^2}}$ non esiste una primitiva elementare (salvo $a=b$, la circonferenza): l'integrale va calcolato numericamente (§ sul punto medio).

**Esempio mio (con la catenaria).** $y=\cosh x$ su $[0,1]$ ($\cosh x=\operatorname{Ch}x$). Qui $y'=\sinh x$ e $1+\sinh^2x=\cosh^2x$, quindi $\sqrt{1+y'^2}=\cosh x$ e $\ell=\int_0^1\cosh x\,dx=\sinh1\approx1{,}1752$. È uno dei pochi casi in cui la radice si semplifica da sola.

> [!question]- Prova: che lunghezza ha il grafico di una retta $y=mx+q$ su $[a,b]$?
> $y'=m$, $\ell=\int_a^b\sqrt{1+m^2}\,dx=(b-a)\sqrt{1+m^2}$, che è la distanza tra gli estremi per Pitagora (base $b-a$, altezza $m(b-a)$). Torna.

### Grafici di lunghezza infinita (libro, p. 292, osservazione)

> [!abstract] Osservazione (libro, p. 292)
> Per ogni $f$ continua si può costruire la successione $\ell_n$ delle lunghezze delle spezzate. Se $f\in C^1$ il limite esiste ed è l'integrale precedente. Se $f$ è continua ma non $C^1$, può accadere che $\lim\ell_n$ non esista finito: allora la curva ha lunghezza infinita.
> Esempio: $f(x)=x\sin\frac1x$ per $x\in(0,1]$, $f(0)=0$, è continua su $[0,1]$ ma il suo grafico ha lunghezza infinita.

**Leggila così**
- Continua non basta per misurare una lunghezza: il grafico può oscillare infinite volte vicino a un punto, e ogni oscillazione aggiunge un pezzo di lunghezza.
- La formula $\int\sqrt{1+f'^2}$ richiede $f'$ continua: qui $f'$ non è continua in $0$ e non è limitata.

> [!note]- Idea della dimostrazione (mia, il libro dice «si può dimostrare»)
> Qui si usa che la lunghezza di una curva è l'estremo superiore delle lunghezze di tutte le poligonali inscritte, anche con vertici non equidistanti (per le curve $C^1$ coincide con $\lim\ell_n$). Si prendono i punti $x_k=\frac{2}{(2k+1)\pi}$, per $k=0,1,2,\dots$ (decrescono verso $0$). In $x_k$ vale $\sin\frac1{x_k}=\sin\big((2k+1)\tfrac\pi2\big)=(-1)^k$, quindi $f(x_k)=(-1)^kx_k$: i valori hanno segni alterni.
> La lunghezza di qualsiasi spezzata inscritta nel grafico è almeno la somma dei salti verticali $|f(x_k)-f(x_{k+1})|$ (ogni segmento è lungo almeno il suo spostamento verticale). Per segni alterni $|f(x_k)-f(x_{k+1})|=x_k+x_{k+1}\ge x_k$.
> Perciò, per ogni $N$, $\ell\ge\sum_{k=0}^{N}x_k=\frac2\pi\sum_{k=0}^N\frac{1}{2k+1}$. Poiché $\frac{1}{2k+1}\ge\frac{1}{2(k+1)}$, la somma è $\ge\frac1\pi\sum_{k=0}^N\frac1{k+1}$, che diverge perché la serie armonica diverge ([Integrali generalizzati](/uni/analisi-1/integrali-generalizzati/), serie armonica). Quindi la lunghezza è $+\infty$.

### Volume di un solido di rotazione attorno all'asse $x$ (libro, p. 292-293)

> [!abstract] Formula (6.2) (libro, p. 293)
> Sia $f$ continua su $[a,b]$. Il solido ottenuto facendo ruotare attorno all'asse $x$ il trapezoide $\{(x,y):a\le x\le b,\ 0\le y\le f(x)\}$ ha volume
> $$
> V=\pi\int_a^bf(x)^2\,dx.
> $$

**Leggila così**
- Si taglia il solido con piani perpendicolari all'asse $x$: ogni fetta, di spessore $dx$, è un cilindretto di raggio $|f(x)|$.
- Volume del cilindretto: area della base per altezza, $\pi f(x)^2\cdot dx$. L'integrale somma tutti i cilindretti.
- Il raggio è $|f|$, quindi $f^2$ non dipende dal segno di $f$.
- Se la regione sta tra due grafici $0\le g\le f$, la fetta è una corona circolare (un anello): volume $\pi\big(f(x)^2-g(x)^2\big)\,dx$, e $V=\pi\int_a^b\big(f^2-g^2\big)\,dx$. Notare che si sottraggono i quadrati, non il quadrato della differenza.

**Esempio.** Sfera di raggio $r$: si ruota il semicerchio $f(x)=\sqrt{r^2-x^2}$ su $[-r,r]$. $V=\pi\int_{-r}^r(r^2-x^2)\,dx=\pi\Big[r^2x-\frac{x^3}{3}\Big]_{-r}^r=\pi\Big(2r^3-\frac{2r^3}{3}\Big)=\frac43\pi r^3$.

**Esempio.** Cono di raggio $R$ e altezza $H$: $f(x)=\frac RHx$ su $[0,H]$. $V=\pi\frac{R^2}{H^2}\int_0^Hx^2\,dx=\pi\frac{R^2}{H^2}\cdot\frac{H^3}{3}=\frac13\pi R^2H$.

**Esempio del libro (p. 293): ellissoide di rotazione.** Si ruota attorno all'asse $x$ la parte superiore dell'ellisse $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$, cioè $f(x)=b\sqrt{1-\frac{x^2}{a^2}}$ su $[-a,a]$. $V=\pi b^2\int_{-a}^a\Big(1-\frac{x^2}{a^2}\Big)dx=\pi b^2\Big(2a-\frac{2a}{3}\Big)=\frac43\pi ab^2$. Per $a=b=r$ si ritrova la sfera.

**Esempio mio.** Regione tra $y=x$ e $y=x^2$ su $[0,1]$ ruotata attorno all'asse $x$: $V=\pi\int_0^1(x^2-x^4)\,dx=\pi\Big(\frac13-\frac15\Big)=\frac{2\pi}{15}$.

> [!question]- Prova: volume del solido ottenuto ruotando attorno all'asse $x$ il trapezoide di $y=\sqrt x$ su $[0,4]$.
> $V=\pi\int_0^4(\sqrt x)^2\,dx=\pi\int_0^4x\,dx=\pi\cdot8=8\pi$.

### Rotazione attorno all'asse $y$ (libro, p. 293, esercizio 69)

> [!abstract] Rotazione attorno all'asse $y$
> Il libro (p. 293, esercizio 69) avverte: se l'asse di rotazione è l'asse $y$, la curva va vista come funzione $x=f(y)$. Se la regione è $\{(x,y):0\le y\le d,\ 0\le x\le f(y)\}$ (tra l'asse $y$ e la curva $x=f(y)$), il volume è
> $$
> V=\pi\int_0^df(y)^2\,dy.
> $$

**Leggila così**
- È la stessa formula (6.2) con i ruoli di $x$ e $y$ scambiati: le fette sono perpendicolari all'asse $y$ e hanno raggio $f(y)$.
- Per scrivere $f(y)$ si inverte la relazione $y=g(x)$ risolvendo rispetto a $x$ (in $[0,\infty)$ dove $g$ è invertibile).
- Prima di integrare conviene dire quale regione ruota: il solido delimitato dalla curva e da un piano $y=d$ (come nell'esercizio 69) è quello descritto qui.

**Esempio.** Si ruota attorno all'asse $y$ il tratto di parabola $y=x^2$, $x\in[0,1]$, chiudendo il solido con il piano $y=1$. Si inverte: $x=\sqrt y$, $y\in[0,1]$, quindi $V=\pi\int_0^1y\,dy=\frac\pi2$.
Controllo: la regione sotto la parabola ($0\le y\le x^2$) ruotata attorno all'asse $y$ dà un anello di raggi $\sqrt y$ e $1$, volume $\pi\int_0^1(1-y)\,dy=\frac\pi2$; i due solidi riempiono il cilindro di raggio $1$ e altezza $1$, volume $\pi=\frac\pi2+\frac\pi2$.

> [!question]- Prova: volume del solido ottenuto ruotando attorno all'asse $y$ l'arco $y=x^2$, $x\in[0,r]$, chiuso con il piano $y=r^2$ (libro, es. 69).
> $x=\sqrt y$, $y\in[0,r^2]$: $V=\pi\int_0^{r^2}y\,dy=\frac{\pi r^4}{2}$.

### Calcolo numerico: il metodo del punto medio (libro, p. 294-296)

Per funzioni anche semplici come $e^{-x^2}$ non si può scrivere una primitiva elementare (libro, p. 294): il teorema fondamentale non serve e si calcola l'integrale in modo approssimato.

> [!abstract] Teorema 6.7, metodo del punto medio (libro, p. 294, corretto)
> Sia $f:[a,b]\to\mathbb R$ due volte derivabile con continuità, e sia $K$ una costante con $|f''(x)|\le K$ per ogni $x\in[a,b]$ (esiste perché $f''$ è continua su un intervallo chiuso). Per ogni intero $n\ge1$ si divide $[a,b]$ in $n$ intervalli uguali di ampiezza $h=\frac{b-a}{n}$ e si considera la somma di Cauchy-Riemann con i punti medi $t_i$:
> $$
> s_n=h\sum_{i=1}^nf(t_i),\qquad t_i=a+\Big(i-\frac12\Big)h.
> $$
> Allora
> $$
> \left|\int_a^bf(x)\,dx-s_n\right|\le\frac{K}{24}\cdot\frac{(b-a)^3}{n^2}.
> $$

> [!warning] Errore di stampa nel libro
> Il libro scrive $\frac{K}{24}\cdot\frac{(b-a)^3}{n^4}$ (p. 294) e nell'ultimo passaggio della dimostrazione (p. 295) $\sum\frac{Kh^3}{24}=\frac K{24}\frac{h^3}{n}$. Entrambi sono sbagliati: la somma di $n$ termini uguali a $\frac{Kh^3}{24}$ vale $n\cdot\frac{Kh^3}{24}$ e con $h=\frac{b-a}{n}$ dà $\frac{K(b-a)^3}{24n^2}$. Controesempio all'esponente $4$: $f(x)=x^2$ su $[0,1]$ con $n=2$. Qui $f''=2=K$ e l'errore vero è $\frac1{48}$ (vedi esempio sotto), mentre la formula con $n^4$ darebbe $\frac{2}{24\cdot16}=\frac1{192}<\frac1{48}$, una stima falsa. Con $n^2$ la stima è $\frac1{48}$: esatta in questo caso (è un massimo raggiunto).

**Leggila così**
- $s_n$: somma di Cauchy-Riemann; si usa il valore di $f$ nel punto di mezzo di ogni intervallo, che dà un'approssimazione migliore del primo o dell'ultimo punto (un errore che va come $\frac1{n^2}$ invece che $\frac1n$).
- $K$: un maggiorante di $|f''|$. Misura quanto il grafico è curvo: se $f$ è una retta ($f''=0$, quindi $K=0$) l'errore è $0$.
- L'errore dipende da $\frac{1}{n^2}$: raddoppiando $n$ l'errore massimo si divide per $4$.
- Uso tipico: dato l'errore ammesso $\varepsilon$, si cerca il più piccolo $n$ con $\frac{K(b-a)^3}{24n^2}\le\varepsilon$. La stima è a priori, non serve calcolare $s_n$ per sapere se $n$ basta.

**Esempio.** $\int_0^1x^2\,dx=\frac13$ con $n=2$. I punti medi sono $\frac14,\frac34$, $h=\frac12$:
$s_2=\frac12\Big(\frac1{16}+\frac9{16}\Big)=\frac12\cdot\frac{10}{16}=\frac5{16}$. L'errore vero è $\frac13-\frac5{16}=\frac1{48}$ e la stima del teorema con $K=2$ è $\frac{2\cdot1}{24\cdot4}=\frac1{48}$.
Per avere errore $\le10^{-3}$: $\frac{2}{24n^2}\le10^{-3}$, cioè $n^2\ge\frac{1000}{12}\approx83{,}3$, quindi $n\ge10$.

**Esempio (calcolo di $\pi$).** $\pi=\int_0^1\frac{4}{1+x^2}\,dx$. Per $f(x)=\frac{4}{1+x^2}$ si ha $f''(x)=\frac{8(3x^2-1)}{(1+x^2)^3}$ e $|f''|\le8$ su $[0,1]$ (massimo in $x=0$, dove vale $-8$), quindi $K=8$. Con $n=4$ la stima è $\frac{8}{24\cdot16}=\frac1{48}\approx0{,}021$. Il calcolo numerico dà $s_4\approx3{,}1468$, e infatti $|s_4-\pi|\approx0{,}0052$, dentro la stima.

**Esempio mio (la gaussiana, la funzione che il libro cita come caso senza primitiva elementare).** $\int_0^1e^{-x^2}\,dx$ con errore $\le10^{-4}$. $f(x)=e^{-x^2}$, $f''(x)=(4x^2-2)e^{-x^2}$, e su $[0,1]$ vale $|f''(x)|\le2$ (massimo in $x=0$). Quindi $K=2$ e serve $\frac{2}{24n^2}\le10^{-4}$, cioè $n^2\ge\frac{10^4}{12}\approx833{,}3$, quindi $n\ge29$ (perché $28^2=784<833<841=29^2$).
Con $n=29$: $s_{29}\approx0{,}74686$; il valore vero è $0{,}746824$ (differenza $3{,}6\cdot10^{-5}$, sotto $10^{-4}$).

> [!note]- Dimostrazione
> Si fissa un intervallino $[x_{i-1},x_i]$ di ampiezza $h$ e punto medio $t_i$. Per $x\in\big[t_i-\frac h2,t_i+\frac h2\big]$ lo sviluppo di Taylor al primo ordine con resto di Lagrange centrato in $t_i$ dà
> $$
> f(x)=f(t_i)+f'(t_i)(x-t_i)+\frac12f''(\theta)(x-t_i)^2
> $$
> per un opportuno $\theta$ compreso tra $t_i$ e $x$. Poiché $|f''(\theta)|\le K$, il resto soddisfa $\left|\frac12f''(\theta)(x-t_i)^2\right|\le\frac K2(x-t_i)^2$, cioè
> $$
> f(t_i)+f'(t_i)(x-t_i)-\frac K2(x-t_i)^2\le f(x)\le f(t_i)+f'(t_i)(x-t_i)+\frac K2(x-t_i)^2.
> $$
> Si integra su $\big[t_i-\frac h2,t_i+\frac h2\big]$ con la sostituzione $u=x-t_i$ ($u\in[-\frac h2,\frac h2]$):
> - $\int f(t_i)\,dx=f(t_i)h$;
> - $\int f'(t_i)(x-t_i)\,dx=f'(t_i)\int_{-h/2}^{h/2}u\,du=0$ (funzione dispari su un intervallo simmetrico);
> - $\int\frac K2(x-t_i)^2\,dx=\frac K2\int_{-h/2}^{h/2}u^2\,du=\frac K2\cdot\frac{2}{3}\Big(\frac h2\Big)^3=\frac{Kh^3}{24}$.
> Quindi $\left|\int_{x_{i-1}}^{x_i}f\,dx-f(t_i)h\right|\le\frac{Kh^3}{24}$. Sommando su $i=1,\dots,n$ si ottiene, con la disuguaglianza triangolare,
> $$
> \left|\int_a^bf\,dx-s_n\right|\le n\cdot\frac{Kh^3}{24}=\frac{K}{24}\cdot n\cdot\frac{(b-a)^3}{n^3}=\frac{K(b-a)^3}{24n^2}.
> $$

## Esercizi tipo esame

Esercizi per ogni tipo (area tra grafici, valor medio e efficace, lavoro, lunghezza, volumi di rotazione, stima dell'errore) in [Applicazioni degli integrali (esercizi)](/uni/analisi-1/applicazioni-degli-integrali-esercizi/), con quelli del libro (68, 69, 70, p. 293).

## Errori tipici

- **Area e integrale con segno.** $\int_0^{2\pi}\sin x\,dx=0$ ma l'area è $4$. Per l'area si spezza dove $f$ cambia segno, oppure si integra $|f|$. Stesso discorso per $f-g$ quando i grafici si incrociano.
- **Dimenticare il quadrato nel volume.** $V=\pi\int f^2$, non $\pi\int f$. E per una regione tra due grafici si sottraggono i quadrati, $\pi\int(f^2-g^2)$, non il quadrato della differenza.
- **Asse sbagliato.** Con la rotazione attorno all'asse $y$ la curva va scritta come $x=f(y)$ e si integra in $dy$ (libro, es. 69).
- **Formula della lunghezza senza $f\in C^1$.** Vale per $f$ derivabile con continuità. Per $x\sin\frac1x$ su $[0,1]$ la formula non si applica e la lunghezza è infinita.
- **Dimenticare l'$1$ sotto radice.** $\ell=\int\sqrt{1+f'^2}$, non $\int|f'|$.
- **Stima dell'errore.** L'errore del punto medio è $\frac{K(b-a)^3}{24n^2}$ (non $n^4$ come nella stampa del libro): $K$ maggiora $|f''|$, la derivata seconda, non la prima, e si controlla su tutto $[a,b]$.
- **Segno dell'energia potenziale della molla.** $E_{pot}=+\frac12kx^2$.

## Domande

- Come si calcola l'area della regione compresa tra i grafici di $f$ e $g$ su $[a,b]$? Che cosa cambia se i grafici si incrociano?

- Qual è la differenza tra l'area sotto il grafico di $f$ su $[a,b]$ e $\int_a^bf(x)\,dx$ quando $f$ cambia segno?

- Definisci valor medio e valor efficace di $f$ su $[a,b]$. A che cosa serve il secondo?

- Come si calcola il lavoro di una forza $F(x)$ che sposta un punto da $a$ a $b$? Quanto vale per la forza di una molla (legge di Hooke) da $0$ a $x_f$?

- Enuncia la formula per la lunghezza del grafico di $f$ su $[a,b]$ con le ipotesi su $f$. Perché serve la derivata continua?

- Che cosa significa che una curva continua ha lunghezza infinita? Porta un esempio.

- Scrivi la formula del volume del solido ottenuto ruotando attorno all'asse $x$ il trapezoide di $f$ su $[a,b]$. Come cambia se la regione sta tra due grafici $0\le g\le f$?

- Come si imposta il volume di un solido ottenuto ruotando una curva attorno all'asse $y$?

- Enuncia il teorema sull'errore del metodo del punto medio: ipotesi su $f$, significato di $K$ e di $n$, stima dell'errore.

- Come si sceglie il numero $n$ di intervalli per avere l'errore del punto medio $\le\varepsilon$? Che cosa serve calcolare prima?

- Perché per integrare $e^{-x^2}$ su $[0,1]$ non si usa il teorema fondamentale del calcolo integrale?
