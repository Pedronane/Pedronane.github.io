---
title: Integrale di Riemann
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

Argomento di [Analisi Matematica 1](/uni/analisi-1/), capitolo 7, paragrafi 7.1 e 7.2, slide 2-24 di 79 (<span class="src">lezione del 24-25/11, pagine 2-27</span>). Le slide dalla 25 in poi (funzione integrale e teorema fondamentale del calcolo) sono un altro argomento. Esercizi nella pagina [Integrale di Riemann (esercizi)](/uni/analisi-1/integrale-di-riemann-esercizi/). Le sezioni marcate «libro» integrano le slide con il libro di testo (Bramanti, Pagani, Salsa, *Analisi matematica 1*, cap. 6 par. 1-3 e par. 11, p. 257-266 e 314-321): il lessico del prof resta quello delle slide.

> [!abstract] Per l'esame
> - **Saper enunciare**: somma inferiore e superiore di una suddivisione; integrale di Riemann come $\sup_D s^-(D,f) = \inf_D s^+(D,f)$; i tre criteri di integrabilità (continua, monotona e limitata, a salti); linearità, additività, positività, monotonia, valore assoluto; teorema della media.
> - **Saper fare**: calcolare le somme di una suddivisione data; capire se una funzione è integrabile con la definizione o con i criteri; usare le proprietà per stimare un integrale o per spezzarlo; trovare il punto $x_0$ del teorema della media.
> - **Dove esce**: nelle crocette su Dirichlet, sui criteri e sulle proprietà, e negli esercizi di stima di un integrale. Il prof segna in rosso con un punto esclamativo la slide delle proprietà (slide 21) e con una stella la disuguaglianza $s^-(D_1,f) \le s^+(D_2,f)$ per due suddivisioni qualsiasi (slide 11).

## Lezione

### Il metodo di esaustione di Archimede (slide 2-4)

(<span class="src">24/11, slide 2-4</span>.) Solo il filo storico: l'integrale nasce per calcolare aree. La definizione precisa comincia alla slide 7.

> [!abstract] Archimede (slide 2)
> Il segmento di parabola è equivalente ai $\frac43$ del triangolo inscritto in esso (Archimede di Siracusa, III sec. a.C.). Si applica il metodo di esaustione, approssimando il segmento parabolico con una successione di poligoni inscritti.

**Leggila così**
- Segmento di parabola: la regione tra una parabola e una sua corda $AB$. Il triangolo inscritto è $ABC$, con $C$ il punto della parabola più lontano dalla corda.
- Esaustione: si riempie la regione con poligoni sempre più grandi, $T_0 = ABC$, poi $T_1 = T_0$ più due triangoli piccoli, e così via. Ogni passo aggiunge un'area pari a $\frac14$ di quella aggiunta al passo prima.
- La tesi: l'area che manca per riempire il segmento si può rendere più piccola di qualsiasi numero positivo, e la somma delle aree aggiunte vale $\frac43 A(ABC)$.

**Esempio** (numeri veri, la formula è quella della slide 4). Se $A(ABC) = 1$:
- $A(T_0) = 1$;
- $A(T_1) = 1 + \frac14 = \frac54$;
- $A(T_2) = 1 + \frac14 + \frac1{16} = \frac{21}{16}$;
- in generale $A(T_n) = \sum_{k=0}^{n} \frac1{4^k}$, che per $n \to +\infty$ tende a $\frac43$ (il prof dice «ne riparleremo»: è la serie geometrica).

> [!question]- Prova: se il triangolo $ABC$ ha area $12$, quanto vale l'area del segmento di parabola?
> $\frac43 \cdot 12 = 16$.

### Somme inferiori e superiori (slide 7-8)

(<span class="src">24/11, slide 7-8</span>.)

> [!abstract] Somme inferiori e superiori (slide 7)
> Sia $f : [a,b] \to \mathbb{R}$ limitata. Consideriamo una qualunque suddivisione (o partizione) dell'intervallo $[a,b]$:
> $$
> D = \{x_0, x_1, \dots, x_N\}, \quad \text{dove } N \in \mathbb{N},\ a = x_0 < x_1 < \dots < x_{N-1} < x_N = b.
> $$
> Definiamo per $i = 1, \dots, N$
> $$
> m_i := \inf_{x \in [x_{i-1}, x_i]} f(x), \qquad M_i := \sup_{x \in [x_{i-1}, x_i]} f(x).
> $$
> Definiamo quindi la **somma inferiore** e la **somma superiore** di $f$, relativa alla suddivisione $D$:
> $$
> s^-(D,f) := \sum_{i=1}^{N} m_i (x_i - x_{i-1}), \qquad s^+(D,f) := \sum_{i=1}^{N} M_i (x_i - x_{i-1}).
> $$

**Leggila così**
- $f$ limitata: esistono due numeri reali, uno sotto tutti i valori di $f$ e uno sopra, quindi inf e sup su ogni pezzo sono numeri reali.
- $D$: una lista di punti che spezza $[a,b]$ in $N$ pezzi $[x_{i-1}, x_i]$.
- $m_i$ e $M_i$: il valore più basso (estremo inferiore) e il più alto (estremo superiore) di $f$ nel pezzo $i$. Non servono minimo e massimo, perché $f$ non è detta continua.
- $x_i - x_{i-1}$: la larghezza del pezzo $i$.
- $s^-$ e $s^+$: la somma delle aree dei rettangoli larghi quanto il pezzo e alti $m_i$ oppure $M_i$. Quelli bassi stanno sotto il grafico, quelli alti sopra (slide 8, per $f \ge 0$).

**Esempio** (numeri veri). $f(x) = x$ su $[0,1]$, $D = \{0, \frac12, 1\}$:
- primo pezzo $[0,\frac12]$: $m_1 = 0$, $M_1 = \frac12$, larghezza $\frac12$;
- secondo pezzo $[\frac12,1]$: $m_2 = \frac12$, $M_2 = 1$, larghezza $\frac12$;
- $s^-(D,f) = 0 \cdot \frac12 + \frac12 \cdot \frac12 = \frac14$;
- $s^+(D,f) = \frac12 \cdot \frac12 + 1 \cdot \frac12 = \frac34$.

> [!question]- Prova: con $D = \{0, \frac13, \frac23, 1\}$ e la stessa $f(x) = x$, quanto vale $s^-(D,f)$?
> $m_1 = 0$, $m_2 = \frac13$, $m_3 = \frac23$, larghezze $\frac13$: $s^- = \frac13 \cdot \frac13 + \frac23 \cdot \frac13 = \frac19 + \frac29 = \frac13$.

### Due suddivisioni qualsiasi (slide 9-12)

(<span class="src">24/11, slide 9-12</span>.) Le quattro slide sono la stessa frase con un pezzo evidenziato per volta.

> [!abstract] Confronto tra somme (slide 9-12)
> La costruzione fatta dipende dalla suddivisione $D$ scelta. Osserviamo che:
> $$
> (b-a) \cdot \inf_{[a,b]} f \le s^-(D_1,f) \le s^+(D_2,f) \le (b-a) \cdot \sup_{[a,b]} f,
> $$
> per ogni $D_1$, $D_2$ suddivisioni di $[a,b]$.

Nota a mano del prof (stella rossa, slide 11): «date due partizioni qualsiasi $D_1$ e $D_2$ di $[a,b]$, vale sempre $s^-(D_1,f) \le s^+(D_2,f)$».

**Leggila così**
- $(b-a) \inf f$: il rettangolo largo quanto tutto l'intervallo e alto quanto il valore più basso di $f$. È più piccolo di qualunque somma inferiore (slide 9).
- $s^-(D_1,f)$ e $s^+(D_2,f)$: attenzione, le due suddivisioni sono diverse e arbitrarie. Una somma inferiore non supera mai una somma superiore, anche se vengono da suddivisioni che non c'entrano l'una con l'altra (slide 10-11).
- $(b-a)\sup f$: il rettangolo alto quanto il valore più alto. È più grande di qualunque somma superiore (slide 12).
- La tesi: tutte le somme inferiori stanno sotto tutte le somme superiori, e tutte stanno tra i due rettangoli estremi.

**Esempio** (numeri veri). $f(x) = x$ su $[0,1]$, $D_1 = \{0, \frac12, 1\}$ e $D_2 = \{0, \frac13, \frac23, 1\}$:
- $s^-(D_1,f) = \frac14$ (calcolata sopra);
- $s^+(D_2,f) = \frac13 \cdot \frac13 + \frac23 \cdot \frac13 + 1 \cdot \frac13 = \frac19 + \frac29 + \frac39 = \frac23$;
- $\frac14 \le \frac23$, e i rettangoli estremi dànno $(1-0) \cdot 0 = 0 \le \frac14$ e $\frac23 \le 1 \cdot 1 = 1$.

> [!question]- Prova: è possibile che una somma inferiore di $f$ sia maggiore di una somma superiore di $f$?
> No, per nessuna coppia di suddivisioni: $s^-(D_1,f) \le s^+(D_2,f)$ sempre.

### Integrale di Riemann (slide 13-14)

(<span class="src">24/11, slide 13-14</span>.)

> [!abstract] Definizione (integrale di Riemann, slide 14)
> Sia $f : [a,b] \to \mathbb{R}$ limitata. La funzione $f$ si dice **integrabile secondo Riemann** in $[a,b]$ se
> $$
> \sup_D s^-(D,f) = \inf_D s^+(D,f).
> $$
> Il valore comune è detto **integrale di Riemann** di $f$ in $[a,b]$ e si indica con il simbolo $\displaystyle\int_a^b f(x)\,dx$.
> Nel simbolo: $a$ e $b$ si dicono estremi di integrazione, $f$ è la funzione integranda, $x$ è la variabile di integrazione.

**Leggila così**
- $\sup_D s^-(D,f)$: l'estremo superiore dell'insieme di tutti i numeri $s^-(D,f)$ al variare di $D$ tra **tutte** le suddivisioni possibili (annotazione del prof, slide 13). Si ottiene la migliore approssimazione dal basso.
- $\inf_D s^+(D,f)$: l'estremo inferiore delle somme superiori, la migliore approssimazione dall'alto.
- Per la slide 13 vale sempre $\sup_D s^- \le \inf_D s^+$, perché ogni somma inferiore sta sotto ogni somma superiore (annotazione verde del prof: «dato che per ogni $D_1, D_2$ vale $s^-(D_1,f) \le s^+(D_2,f)$»).
- Integrabile: nella disuguaglianza vale l'uguale. Dal basso e dall'alto si arriva allo stesso numero, che è l'integrale.
- $dx$ e $x$: dicono rispetto a quale variabile si integra. Il nome della variabile non conta: $\int_a^b f(x)\,dx = \int_a^b f(t)\,dt$.

**Esempio** (numeri veri, non del prof). $f(x) = x$ su $[0,1]$, con $D_N$ la suddivisione in $N$ pezzi uguali:
- $s^-(D_N,f) = \sum_{i=1}^{N} \frac{i-1}{N} \cdot \frac1N = \frac{N-1}{2N}$ e $s^+(D_N,f) = \sum_{i=1}^{N} \frac{i}{N} \cdot \frac1N = \frac{N+1}{2N}$;
- per ogni $D$ si ha $s^-(D,f) \le s^+(D_N,f)$ per ogni $N$, quindi $s^-(D,f) \le \lim_N \frac{N+1}{2N} = \frac12$, cioè $\sup_D s^- \le \frac12$;
- l'estremo superiore è almeno $\frac{N-1}{2N}$ per ogni $N$, che tende a $\frac12$: quindi $\sup_D s^- = \frac12$;
- con lo stesso ragionamento $\inf_D s^+ = \frac12$;
- i due valori coincidono: $f$ è integrabile e $\int_0^1 x\,dx = \frac12$, l'area del triangolo di base e altezza $1$.

> [!question]- Prova: che cosa serve perché $f$ limitata sia integrabile?
> Che il sup delle somme inferiori e l'inf delle somme superiori, calcolati su tutte le suddivisioni, siano uguali.

### Definizione con le somme di Cauchy-Riemann (libro, p. 258-260)

Il libro definisce l'integrale in un altro modo, più vicino all'idea di «somma di tanti rettangoli sottili». Le due definizioni danno lo stesso numero. Per lo scritto vale il lessico del prof; questa definizione serve a capire perché l'integrale è un limite di somme e a risolvere gli esercizi in cui un limite di somme va riconosciuto come integrale.

> [!abstract] Definizione (libro, def. 6.1, p. 259)
> Sia $f : [a,b] \to \mathbb{R}$ limitata. Per ogni $n \ge 1$ si divide $[a,b]$ in $n$ intervalli uguali, con $x_j = a + jh$, $h = \frac{b-a}{n}$, $j = 0, \dots, n$, e in ciascun $[x_{j-1}, x_j]$ si sceglie un punto arbitrario $\xi_j$. La **somma di Cauchy-Riemann** è
> $$
> S_n = \sum_{j=1}^{n} f(\xi_j)\,(x_j - x_{j-1}) = \frac{b-a}{n}\sum_{j=1}^{n} f(\xi_j).
> $$
> La funzione $f$ è **integrabile** in $[a,b]$ se, per ogni successione $S_n$ costruita così, il limite $\lim_{n \to +\infty} S_n$ esiste finito e non dipende da come sono scelti i punti $\xi_j$. Il valore del limite è $\int_a^b f(x)\,dx$.

**Leggila così**
- $h$: la larghezza di ogni intervallino, uguale per tutti. È la differenza principale col prof, che ammette suddivisioni qualsiasi.
- $\xi_j$: il punto in cui si legge l'altezza del rettangolo $j$. Può essere un estremo, il punto medio o qualunque altro: l'altezza $f(\xi_j)$ sta sempre tra $m_j$ e $M_j$ della definizione del prof.
- «Per ogni successione»: a ogni passo $n$ i punti si scelgono da capo e, in generale, non c'entrano coi punti scelti al passo prima (libro, p. 259).
- Il segno $\int$ è una $S$ allungata (somma), e $f(x)\,dx$ ricorda il valore di $f$ per la lunghezza di un intervallino. La $x$ è una variabile muta: $\int_a^b f(t)\,dt$ è lo stesso numero.
- Il risultato è un numero, non una funzione (libro, p. 260).

**Esempio del libro** (p. 258, Fermat). Area sotto $f(x) = x^2$ su $[0,1]$, con $\xi_j = x_{j-1} = \frac{j-1}{n}$ (estremo sinistro) e $h = \frac1n$:
- $S_n = \sum_{j=1}^{n} \frac1n \left(\frac{j-1}{n}\right)^2 = \frac{1}{n^3}\sum_{i=0}^{n-1} i^2$, con $i = j - 1$;
- la somma dei quadrati vale $\sum_{i=0}^{n-1} i^2 = \frac{(n-1)n(2n-1)}{6}$, quindi $S_n = \frac{(n-1)(2n-1)}{6n^2}$;
- per $n \to +\infty$ il rapporto tende a $\frac{2}{6} = \frac13$, quindi $\int_0^1 x^2\,dx = \frac13$.

Lo stesso conto, con somme inferiori e superiori, è l'esercizio E1 della [pagina esercizi](/uni/analisi-1/integrale-di-riemann-esercizi/).

> [!note]- Dimostrazione: la definizione del libro implica quella del prof
> Ipotesi: per ogni scelta dei punti $\xi_j$ il limite di $S_n$ esiste ed è lo stesso numero $L$. Tesi: $\sup_D s^-(D,f) = \inf_D s^+(D,f) = L$. Sia $D_n$ la suddivisione in $n$ pezzi uguali, con inf $m_j$ e sup $M_j$ su ogni pezzo.
> - Perché $M_j$ è un estremo superiore, per ogni $j$ esiste un punto $\xi_j \in [x_{j-1}, x_j]$ con $f(\xi_j) > M_j - \frac1n$.
> - Con questa scelta, $S_n > \sum_j \left(M_j - \frac1n\right) h = s^+(D_n,f) - \frac{b-a}{n}$, perché $\sum_j h = b - a$.
> - Quindi $\inf_D s^+ \le s^+(D_n,f) < S_n + \frac{b-a}{n}$. Il membro destro tende a $L$, perciò $\inf_D s^+ \le L$.
> - Allo stesso modo, scegliendo $\xi_j$ con $f(\xi_j) < m_j + \frac1n$ si ottiene $S_n < s^-(D_n,f) + \frac{b-a}{n}$, cioè $s^-(D_n,f) > S_n - \frac{b-a}{n}$, e quindi $\sup_D s^- \ge L$.
> - In sintesi $\sup_D s^- \ge L \ge \inf_D s^+$. Per la disuguaglianza della slide 11 vale anche $\sup_D s^- \le \inf_D s^+$, quindi i tre numeri coincidono.
>
> Il viceversa, dalla definizione del prof a quella del libro, è vero ma non è dimostrato né sulle slide né nel libro. Per le funzioni continue segue dal teorema di Cantor-Heine (sezione «Dal libro» in fondo): se $h < \delta$ ogni $M_j - m_j$ è minore di $\varepsilon$, quindi $s^+(D_n,f) - s^-(D_n,f) \le \varepsilon(b-a)$, e ogni $S_n$ sta in mezzo.

> [!question]- Prova: con $f(x) = x$ su $[0,1]$ e $\xi_j = x_j$ (estremo destro), quanto vale $S_n$ e a che cosa tende?
> $S_n = \sum_{j=1}^{n} \frac jn \cdot \frac1n = \frac{1}{n^2} \cdot \frac{n(n+1)}{2} = \frac{n+1}{2n} \to \frac12$, che è $\int_0^1 x\,dx$.

### Altre interpretazioni dell'integrale (libro, p. 260-262)

> [!abstract] Interpretazioni (libro, p. 260-262)
> - **Geometrica**: per $f \ge 0$ continua, ogni addendo $f(\xi_j)(x_j - x_{j-1})$ è l'area di un rettangolo e $S_n$ approssima l'area del trapezoide. Per $f$ di segno qualunque l'integrale è una somma di aree con segno: nel caso della figura 6.3 vale area$(T_1)$ meno area$(T_2)$ più area$(T_3)$, dove $T_2$ è la parte sotto l'asse. Per simmetria $\int_0^{2\pi} \sin x\,dx = 0$.
> - **Cinematica**: se un punto ha velocità $v(t)$ in $[0,T]$, lo spostamento netto è $\int_0^T v(t)\,dt$.
> - **Meccanica**: se un sistema va da $(p_A, V_A)$ a $(p_B, V_B)$ a temperatura costante, il lavoro è $\int_{V_A}^{V_B} p(V)\,dV$.

**Leggila così**
- Spostamento: in un intervallino di tempo piccolo la velocità cambia di poco, quindi lo spazio percorso è circa $v(\xi_j)(t_j - t_{j-1})$, velocità per durata. Sommando e passando al limite si ottiene l'integrale. «Netto» perché una velocità negativa riporta indietro e conta come area sotto l'asse.
- Lavoro: in una variazione piccola di volume $dV$ la pressione è circa costante e il lavoro elementare è $dL = p(V)\,dV$. Sommando i contributi da $V_A$ a $V_B$ si integra.
- $\sin x$ su $[0,2\pi]$: l'arco sopra l'asse e quello sotto hanno la stessa area, e il segno li fa compensare.

**Esempio** (numeri veri). Velocità $v(t) = 2t$ su $[0,3]$, in metri al secondo:
- il grafico di $v$ è una retta da $0$ a $6$, sotto di essa c'è un triangolo di base $3$ e altezza $6$;
- lo spostamento è $\int_0^3 2t\,dt = \frac12 \cdot 3 \cdot 6 = 9$ metri.

> [!question]- Prova: un punto ha $v(t) = 5$ per $t \in [0,4]$ e $v(t) = -5$ per $t \in (4,8]$. Quanto vale lo spostamento netto in $[0,8]$ e quanto lo spazio percorso?
> Per additività $\int_0^8 v = 5 \cdot 4 + (-5) \cdot 4 = 0$: torna al punto di partenza. Lo spazio percorso è $\int_0^8 |v| = 20 + 20 = 40$ metri.

### Una funzione non integrabile: Dirichlet (slide 15)

(<span class="src">24/11, slide 15</span>.)

> [!abstract] Esempio (funzione di Dirichlet)
> Sia $f : [0,1] \to \mathbb{R}$ la funzione di Dirichlet definita da
> $$
> f(x) = \begin{cases} 1 & \text{se } x \in [0,1] \cap \mathbb{Q}, \\ 0 & \text{se } x \in [0,1] \setminus \mathbb{Q}. \end{cases}
> $$
> È facile vedere che per ogni suddivisione $D$ dell'intervallo $[0,1]$ si ha $s^-(D,f) = 0$, $s^+(D,f) = 1$. Pertanto $f$ non è integrabile secondo Riemann in $[0,1]$.

**Leggila così**
- $\mathbb{Q}$: i numeri razionali, le frazioni. $[0,1] \setminus \mathbb{Q}$: i numeri irrazionali di $[0,1]$.
- «Per ogni suddivisione»: in ogni pezzo $[x_{i-1}, x_i]$, per quanto piccolo, cadono sia razionali sia irrazionali, quindi $f$ vale sia $1$ sia $0$.
- La tesi: $m_i = 0$ e $M_i = 1$ in ogni pezzo, perciò $\sup_D s^- = 0 \ne 1 = \inf_D s^+$.

**Esempio** (il conto della slide, passo per passo). Una suddivisione $D$ qualsiasi:
- in ogni $[x_{i-1}, x_i]$ c'è un irrazionale, dove $f = 0$, e nessun valore di $f$ è negativo: $m_i = 0$;
- in ogni $[x_{i-1}, x_i]$ c'è un razionale, dove $f = 1$, e nessun valore supera $1$: $M_i = 1$;
- $s^-(D,f) = \sum 0 \cdot (x_i - x_{i-1}) = 0$;
- $s^+(D,f) = \sum 1 \cdot (x_i - x_{i-1}) = x_N - x_0 = 1$;
- quindi $\sup_D s^- = 0$ e $\inf_D s^+ = 1$: diversi, $f$ non è integrabile.

> [!question]- Prova: la funzione di Dirichlet è limitata?
> Sì, i suoi valori sono $0$ e $1$. Quindi la limitatezza da sola non basta per l'integrabilità.

### Dirichlet con le somme di Cauchy-Riemann (libro, p. 263)

> [!abstract] Esempio (libro, p. 263)
> Sia $f : [0,1] \to \mathbb{R}$, $f(x) = 1$ se $x \in \mathbb{Q}$ e $f(x) = 0$ se $x \notin \mathbb{Q}$. Con la definizione 6.1 la funzione non è integrabile, perché il limite delle somme di Cauchy-Riemann dipende dalla scelta dei punti $\xi_j$.

**Leggila così**
- La definizione chiede che il limite esista e sia lo stesso per **ogni** scelta dei punti. Per smentirla bastano due scelte con limiti diversi.
- In ogni intervallino, per piccolo che sia, c'è sia un razionale sia un irrazionale: la scelta è libera.

**Esempio** (il conto del libro).
- Si scelgono tutti i $\xi_j$ razionali: $f(\xi_j) = 1$ e $S_n = \sum_{j=1}^{n} 1 \cdot (x_j - x_{j-1}) = x_n - x_0 = 1$, quindi $\lim S_n = 1$.
- Si scelgono tutti i $\xi_j$ irrazionali: $f(\xi_j) = 0$ e $S_n = 0$, quindi $\lim S_n = 0$.
- I due limiti sono diversi: $f$ non è integrabile. È lo stesso risultato della slide 15, dove $s^-(D,f) = 0$ e $s^+(D,f) = 1$.

> [!question]- Prova: perché per mostrare che una funzione è integrabile secondo il libro non basta calcolare il limite per una scelta sola dei punti $\xi_j$?
> Perché la definizione richiede lo stesso limite per tutte le scelte. Con i punti razionali di Dirichlet il limite esiste ed è $1$, ma con quelli irrazionali è $0$.

### Significato geometrico (slide 16-17)

(<span class="src">24/11, slide 16-17</span>.)

> [!abstract] Significato geometrico (slide 16-17)
> Se $f \ge 0$, l'integrale $\int_a^b f(x)\,dx$ rappresenta l'area della regione piana compresa tra il grafico di $f$ e l'asse $x$: $R = \{(x,y) : x \in [a,b],\ 0 \le y \le f(x)\}$.
> Se $f \le 0$, l'integrale è un numero negativo e rappresenta l'opposto dell'area della regione $R = \{(x,y) : x \in [a,b],\ f(x) \le y \le 0\}$.
> Se $f$ ha segno qualunque, l'integrale rappresenta l'**area con segno** della regione tra il grafico e l'asse $x$, ovvero la differenza tra l'area della parte sopra l'asse delle ascisse e l'area della parte sotto.
> L'integrale del valore assoluto $\int_a^b |f(x)|\,dx$ rappresenta invece la somma delle aree sopra e sotto l'asse: il valore assoluto ribalta la parte di grafico che sta sotto l'asse $x$.

Nota della slide 16: qui l'area della regione curvilinea è **definita** così, come l'unico numero reale maggiore di tutte le somme inferiori e minore di tutte le somme superiori.

**Leggila così**
- Sottografico: la regione tra il grafico e l'asse $x$, per $x$ da $a$ a $b$.
- Area con segno: le parti sopra l'asse contano più, quelle sotto contano meno, perché in quelle $f$ è negativa e i rettangoli di $s^-$ e $s^+$ hanno altezza negativa.
- $|f|$: rende positiva anche la parte sotto, quindi $\int |f|$ somma le due aree senza sottrarre.

**Esempio** (numeri veri). $f(x) = x - \frac12$ su $[0,1]$:
- sopra l'asse, per $x \in [\frac12,1]$, c'è un triangolo di base $\frac12$ e altezza $\frac12$, area $\frac18$;
- sotto l'asse, per $x \in [0,\frac12]$, c'è un triangolo uguale, area $\frac18$;
- $\int_0^1 f = \frac18 - \frac18 = 0$ e $\int_0^1 |f| = \frac18 + \frac18 = \frac14$.

> [!question]- Prova: se $\int_a^b f(x)\,dx = 0$, $f$ è la funzione nulla?
> No. Può avere area sopra e sotto l'asse che si compensano, come $x - \frac12$ su $[0,1]$.

### Esempio: la funzione costante (slide 18)

(<span class="src">24/11, slide 18</span> e <span class="src">pagina 19</span>, svolto a mano dal prof.)

> [!abstract] Esempio (slide 18)
> $f(x) = c$ ($c \in \mathbb{R}$ costante). Comunque si prenda una suddivisione $D$ di $[a,b]$, si ha che $s^+(D,f) = s^-(D,f) = c \cdot (b-a)$, e quindi $\int_a^b c\,dx = c \cdot (b-a)$.

Il prof lo lascia «per casa» sulla slide e lo svolge a mano alla pagina successiva. La slide aggiunge che la definizione non è operativa: anche per funzioni semplicissime verificare l'integrabilità o calcolare l'integrale con la definizione è molto complicato, e quindi servono criteri di integrabilità e metodi di calcolo.

**Leggila così**
- $c$: un numero fissato, il valore che $f$ assume in ogni punto.
- $c \cdot (b-a)$: il rettangolo di altezza $c$ e base $b-a$.
- La tesi: somme inferiori e superiori valgono sempre quanto il rettangolo, quindi coincidono e l'integrale è l'area del rettangolo.

**Esempio del prof** (a mano, pagina 19). Sia $D = \{a = x_0, x_1, \dots, x_N = b\}$ una partizione qualsiasi:
- $f$ è costante su $[a,b]$, quindi $\inf_{[x_{i-1},x_i]} f = \sup_{[x_{i-1},x_i]} f = c$;
- $s^-(D,f) = \sum_{i=1}^{N} c\,(x_i - x_{i-1}) = c \sum_{i=1}^{N} (x_i - x_{i-1}) = c\,(b-a)$;
- $s^+(D,f) = \sum_{i=1}^{N} c\,(x_i - x_{i-1}) = c\,(b-a)$;
- «siccome questo vale per ogni partizione, la funzione è integrabile».

Il passaggio $\sum (x_i - x_{i-1}) = b - a$ è una somma telescopica: tutti i termini intermedi si cancellano e restano $x_N - x_0$.

> [!question]- Prova: quanto vale $\int_1^4 5\,dx$?
> $5 \cdot (4-1) = 15$.

### Criteri di integrabilità (slide 20)

(<span class="src">25/11, slide 20</span>.)

> [!abstract] Teorema (criteri di integrabilità)
> 1. Se $f : [a,b] \to \mathbb{R}$ è continua, allora è integrabile.
> 2. Se $f : [a,b] \to \mathbb{R}$ è monotona e limitata, allora è integrabile.
> 3. Se $f_1 : [a,b] \to \mathbb{R}$ e $f_2 : [b,c] \to \mathbb{R}$ sono integrabili, allora la funzione
> $$
> f(x) = \begin{cases} f_1(x) & x \in [a,b] \\ f_2(x) & x \in (b,c] \end{cases}
> $$
> è integrabile. In particolare, ogni funzione limitata con un numero finito di discontinuità a salto è integrabile.

La dimostrazione è omessa. Il prof sottolinea in blu che l'intervallo di partenza è **chiuso e limitato**.

**Leggila così**
- Continua: nessun salto né buco. Su un intervallo chiuso e limitato è anche limitata (Weierstrass), quindi la definizione ha senso.
- Monotona e limitata: sempre crescente o sempre decrescente, e con valori in un intervallo finito. Può avere infiniti salti ed è integrabile lo stesso. Il caso del punto 2 su $[a,b]$ chiuso e limitato ha già la limitatezza, perché i valori stanno tra $f(a)$ e $f(b)$.
- Punto 3: si incollano due pezzi integrabili. Il valore in $b$ lo decide $f_1$, quello di $f_2$ in $b$ viene ignorato.
- Salto: un punto dove esistono i limiti destro e sinistro, finiti e diversi tra loro. «Limitata con un numero finito di discontinuità a salto» va letto come «continua dappertutto tranne che in quei punti» (formulazione del libro, p. 262): vedi la sezione dal libro più sotto.
- La tesi: la maggior parte delle funzioni che si incontrano, continue o con pochi salti, si integra senza verificare la definizione.

**Esempio** (numeri veri). $f(x) = \lfloor x \rfloor$ su $[0,3]$, cioè $0$ su $[0,1)$, $1$ su $[1,2)$, $2$ su $[2,3)$ e $3$ in $x = 3$:
- è monotona crescente e limitata (valori tra $0$ e $3$), quindi integrabile per il punto 2;
- oppure ha tre salti e basta, quindi è integrabile per il punto 3;
- per la slide 18 su ogni pezzo vale un'area di base $1$ e altezza $0$, $1$, $2$: $\int_0^3 \lfloor x \rfloor\,dx = 0 + 1 + 2 = 3$.

> [!question]- Prova: la funzione di Dirichlet viola quale dei tre criteri?
> Tutti: non è continua, non è monotona e ha infiniti punti di discontinuità, che non sono a salto finito in numero finito.

### Funzioni con discontinuità a salto (libro, p. 262 e 287)

> [!abstract] Funzioni continue a tratti (libro, teorema 6.3 e par. 5.6)
> Se $f : [a,b] \to \mathbb{R}$ è limitata e continua salvo un numero finito di punti $r_1 < \dots < r_k$ di discontinuità a salto, allora $f$ è integrabile in $[a,b]$ e
> $$
> \int_a^b f(x)\,dx = \int_a^{r_1} f(x)\,dx + \int_{r_1}^{r_2} f(x)\,dx + \dots + \int_{r_k}^{b} f(x)\,dx.
> $$
> Il valore di $f$ nei punti $r_i$ è irrilevante: alterare $f$ in un numero finito di punti non cambia né l'integrabilità né il valore dell'integrale.

**Leggila così**
- Su ogni intervallino $[r_{i-1}, r_i]$ la funzione è continua, oppure continua dopo aver ridefinito il valore agli estremi con i limiti, che esistono finiti perché i salti sono finiti. Quindi è integrabile (criterio 1) e il teorema 6.3 (criterio 3 della slide 20) incolla i pezzi, uno alla volta.
- L'uguaglianza della somma di integrali è l'additività della slide 21 applicata $k$ volte.
- Il valore negli estremi non conta: geometricamente, se si toglie un segmento a un rettangolo e se ne mette un altro di lunghezza diversa, l'area non cambia, perché un punto ha larghezza zero.
- Il punto $r_i$ deve essere un salto vero, cioè con limiti destro e sinistro finiti. Altrimenti, per esempio se $f \to +\infty$, $f$ non è limitata e la definizione non si applica.

**Esempio del libro** (es. 5.10, p. 287). Queste funzioni sono integrabili:
- $\frac{\sin x}{x}$ su $[-1,1]$: non è definita in $0$, ma il limite notevole $\lim_{x \to 0}\frac{\sin x}{x} = 1$ dice che si prolunga con continuità. Con $f(0) = 1$ la funzione è continua su tutto $[-1,1]$; un altro valore in $0$ non cambierebbe l'integrale;
- $\frac{x}{|x|}$ su $[-1,2]$: vale $-1$ per $x < 0$ e $1$ per $x > 0$, un solo salto in $0$ di ampiezza $2$. Per l'additività $\int_{-1}^{2} \frac{x}{|x|}\,dx = \int_{-1}^{0} (-1)\,dx + \int_0^2 1\,dx = -1 + 2 = 1$;
- $\arctan\frac1x$ su $[-2,3]$: i limiti in $0$ sono $+\frac\pi2$ da destra e $-\frac\pi2$ da sinistra, un salto di ampiezza $\pi$;
- $e^{-1/x}$ su $[0,1]$: per $x \to 0^+$ si ha $-\frac1x \to -\infty$ e $e^{-1/x} \to 0$, quindi si prolunga con continuità ponendo $f(0) = 0$.

> [!question]- Prova: perché $e^{-1/x}$ non è integrabile su $[-1,0]$ (il libro lo segnala con il punto esclamativo)?
> Per $x \to 0^-$ si ha $-\frac1x \to +\infty$ e $e^{-1/x} \to +\infty$: la funzione non è limitata, e la definizione di integrale vale solo per funzioni limitate.

### Linearità e additività (slide 21)

(<span class="src">25/11, slide 21</span>.)

> [!abstract] Proprietà dell'integrale (slide 21, punti 1 e 2)
> Siano $f, g : [a,b] \to \mathbb{R}$ funzioni integrabili in $[a,b]$. Valgono le seguenti proprietà:
> 1. **Linearità**: per ogni $\alpha, \beta \in \mathbb{R}$, $\alpha f + \beta g$ è integrabile in $[a,b]$ e
> $$
> \int_a^b \big(\alpha f(x) + \beta g(x)\big)\,dx = \alpha \int_a^b f(x)\,dx + \beta \int_a^b g(x)\,dx.
> $$
> 2. **Additività rispetto al dominio di integrazione**: se $r \in (a,b)$, allora $f$ è integrabile in $[a,r]$ e in $[r,b]$ e
> $$
> \int_a^b f(x)\,dx = \int_a^r f(x)\,dx + \int_r^b f(x)\,dx.
> $$

**Leggila così**
- $\alpha, \beta$: due numeri fissi che moltiplicano le funzioni. Linearità: l'integrale di una combinazione è la combinazione degli integrali, con gli stessi numeri davanti.
- $r$: un punto intermedio scelto a piacere in $(a,b)$.
- Additività: l'area su tutto $[a,b]$ è l'area su $[a,r]$ più l'area su $[r,b]$. Nel disegno del prof a mano: tratteggio blu da $a$ a $r$, verde da $r$ a $b$.
- Le ipotesi: $f$ e $g$ integrabili. Nella linearità la tesi dice anche che la combinazione è integrabile; nell'additività, che $f$ resta integrabile sui due pezzi.

**Esempio** (numeri veri, non del prof). Da $\int_0^1 x\,dx = \frac12$ e $\int_0^1 1\,dx = 1$:
- linearità, con $\alpha = 2$, $f(x) = x$, $\beta = 3$, $g(x) = 1$: $\int_0^1 (2x + 3)\,dx = 2 \cdot \frac12 + 3 \cdot 1 = 4$;
- additività con $r = \frac12$: $\int_0^{1/2} x\,dx + \int_{1/2}^1 x\,dx = \frac18 + \frac38 = \frac12$, che è $\int_0^1 x\,dx$ (area del triangolo piccolo, poi del trapezio).

> [!question]- Prova: sapendo che $\int_0^3 f = 5$ e $\int_0^1 f = 2$, quanto vale $\int_1^3 f$?
> Per l'additività con $r = 1$: $\int_1^3 f = 5 - 2 = 3$.

### Positività (slide 21)

(<span class="src">25/11, slide 21</span>.)

> [!abstract] Proprietà dell'integrale (slide 21, punto 3)
> **Positività**: se $f \ge 0$ in $[a,b]$, allora $\displaystyle\int_a^b f(x)\,dx \ge 0$.

**Leggila così**
- $f \ge 0$ in $[a,b]$: il grafico non scende mai sotto l'asse $x$.
- La tesi: l'area con segno di una regione tutta sopra l'asse non può essere negativa. In termini della definizione, ogni $m_i \ge 0$, quindi ogni $s^-(D,f) \ge 0$ e anche il suo estremo superiore.

**Esempio** (numeri veri). $f(x) = x^2 + 1$ su $[0,2]$:
- $x^2 + 1 \ge 1 > 0$ per ogni $x$, quindi $f \ge 0$ su $[0,2]$;
- per la positività $\int_0^2 (x^2+1)\,dx \ge 0$, senza calcolarlo.

> [!question]- Prova: se $\int_a^b f \ge 0$, si può dire che $f \ge 0$?
> No, il viceversa non vale. Controesempio: $f(x) = x - \frac14$ su $[0,1]$ ha $\int_0^1 f = \frac12 - \frac14 = \frac14 \ge 0$, ma $f(0) = -\frac14 < 0$.

### Monotonia e valore assoluto (slide 22)

(<span class="src">25/11, slide 22</span>.)

> [!abstract] Proprietà dell'integrale (slide 22, punti 4 e 5)
> 4. **Monotonia**: se $f \ge g$ in $[a,b]$, allora $\displaystyle\int_a^b f(x)\,dx \ge \int_a^b g(x)\,dx$.
> 5. $\displaystyle\left|\int_a^b f(x)\,dx\right| \le \int_a^b |f(x)|\,dx$.
>
> N.B. se $a < b$, poniamo $\displaystyle\int_b^a f(x)\,dx := -\int_a^b f(x)\,dx$ e $\displaystyle\int_a^a f(x)\,dx = 0$.

**Leggila così**
- $f \ge g$: il grafico di $f$ sta sopra quello di $g$ in ogni punto di $[a,b]$.
- Monotonia: se una funzione è più grande dell'altra punto per punto, lo è anche il suo integrale.
- Punto 5: il valore assoluto dell'integrale non supera l'integrale del valore assoluto. Le parti sopra e sotto l'asse, quando si sommano con segno, si compensano, e con $|f|$ no.
- N.B.: se si scambiano gli estremi cambia il segno. Con estremi uguali l'integrale è nullo, perché l'intervallo non ha larghezza.

> [!note]- Dimostrazione (prof, slide 22 a mano)
> Monotonia. Si pone $h(x) = f(x) - g(x)$, con $h(x) \ge 0$ su $[a,b]$.
> - Per la proprietà 3 (positività): $\int_a^b h(x)\,dx \ge 0$.
> - Per la proprietà 1 (linearità): $\int_a^b h = \int_a^b f - \int_a^b g$.
> - Quindi $\int_a^b f - \int_a^b g \ge 0$, cioè $\int_a^b f \ge \int_a^b g$.
>
> Valore assoluto. «Noto che $-|f(x)| \le f(x) \le |f(x)|$.» Per la monotonia
> $$
> -\int_a^b |f(x)|\,dx \le \int_a^b f(x)\,dx \le \int_a^b |f(x)|\,dx,
> $$
> e questa doppia disuguaglianza è proprio $\left|\int_a^b f\right| \le \int_a^b |f|$ (cerchiata dal prof). La proprietà 1 con $\alpha = -1$ serve per portare il segno meno fuori dall'integrale. Il passaggio usa anche che $|f|$ è integrabile quando lo è $f$, fatto che la slide non enuncia.

**Esempio** (numeri veri). Sia $f(x) = x - \frac12$ su $[0,1]$, come nella slide 16-17:
- $\int_0^1 f = 0$ e $\int_0^1 |f| = \frac14$;
- il punto 5 dà $|0| = 0 \le \frac14$;
- con $g(x) = 0$, $f \ge g$ non vale su tutto $[0,1]$, quindi la monotonia non si applica. Con $h(x) = 1$ invece sì: $x \le 1$ su $[0,1]$ dà $\int_0^1 x\,dx = \frac12 \le 1 = \int_0^1 1\,dx$.

> [!question]- Prova: quanto vale $\int_3^1 2\,dx$?
> Per la convenzione, $\int_3^1 2\,dx = -\int_1^3 2\,dx = -2 \cdot 2 = -4$.

### Le proprietà nel libro: estremi in ordine qualsiasi e dimostrazioni (libro, p. 263-265)

> [!abstract] Teorema 6.4 (libro, p. 263-264)
> Con $f, g$ integrabili in $[a,b]$ valgono linearità, additività, positività e monotonia come alla slide 21-22. Il libro precisa due cose.
> 1. Con la convenzione $\int_b^a f := -\int_a^b f$, l'additività $\int_a^b f = \int_a^r f + \int_r^b f$ vale **qualunque sia l'ordine dei punti** $a, b, r$, anche con $r$ fuori da $[a,b]$.
> 2. La positività, la monotonia e $\left|\int_a^b f\right| \le \int_a^b |f|$ sono enunciate per $a < b$.

**Leggila così**
- Punto 1: $r$ può stare a destra di $b$ o a sinistra di $a$, purché $f$ sia integrabile su tutti gli intervalli che compaiono.
- Punto 2: la condizione $a < b$ conta. Scambiando gli estremi l'integrale cambia segno, e con esso il verso delle disuguaglianze.

**Esempio** (numeri veri). Sia $f(x) = x$.
- Additività con $r = 5$ fuori da $[0,2]$: $\int_0^2 x\,dx = \int_0^5 x\,dx + \int_5^2 x\,dx = \frac{25}{2} - \frac{21}{2} = 2$, perché $\int_5^2 x\,dx = -\int_2^5 x\,dx = -\frac{21}{2}$ (trapezio di basi $2$ e $5$ e altezza $3$);
- monotonia con estremi scambiati: $1 \ge 0$ su $[0,1]$ ma $\int_1^0 1\,dx = -1 \le 0 = \int_1^0 0\,dx$, verso invertito;
- valore assoluto con estremi scambiati: $\left|\int_1^0 x\,dx\right| = \frac12$ e $\int_1^0 |x|\,dx = -\frac12$, e $\frac12 \le -\frac12$ è falso.

La funzione $|f|$ è integrabile quando $f$ lo è. Il libro e le slide lo usano senza dimostrarlo. Per $f$ continua è immediato: $|f|$ è continua, quindi integrabile per il criterio 1.

> [!note]- Dimostrazione della linearità (libro, p. 264, con la definizione del libro)
> Sia $S_n$ una somma di Cauchy-Riemann di $\alpha f + \beta g$, con punti $\xi_j$ qualsiasi. Si indichino con $S_n^f$ e $S_n^g$ le somme di $f$ e di $g$ costruite con gli stessi punti $\xi_j$.
> - $S_n = \sum_j [\alpha f(\xi_j) + \beta g(\xi_j)](x_j - x_{j-1}) = \alpha S_n^f + \beta S_n^g$, perché il segno di somma è lineare.
> - Per ipotesi $f$ e $g$ sono integrabili: $S_n^f \to \int_a^b f$ e $S_n^g \to \int_a^b g$, per qualunque scelta dei punti.
> - Quindi $S_n \to \alpha \int_a^b f + \beta \int_a^b g$, limite che non dipende dai $\xi_j$.
> - Per definizione questo dice che $\alpha f + \beta g$ è integrabile, e che il suo integrale è $\alpha \int_a^b f + \beta \int_a^b g$.
>
> L'idea: l'integrale è un limite di somme, la somma è lineare e il limite è lineare.

> [!note]- Dimostrazione della positività (libro, p. 264)
> Sia $f \ge 0$ su $[a,b]$ con $a < b$.
> - Ogni $f(\xi_j) \ge 0$ e ogni $x_j - x_{j-1} > 0$, quindi $S_n \ge 0$ per ogni $n$.
> - Per il teorema della permanenza del segno per le successioni, se $S_n \ge 0$ per ogni $n$ e $S_n \to L$, allora $L \ge 0$.
> - Il limite $L$ è $\int_a^b f$: quindi $\int_a^b f \ge 0$.
>
> La monotonia e il valore assoluto si deducono come alla slide 22. L'additività il libro non la dimostra e segnala solo che, per $f \ge 0$ continua, è l'additività dell'area (figura 6.6).

> [!question]- Prova: se $f \ge g$ su $[0,1]$, che confronto c'è tra $\int_1^0 f$ e $\int_1^0 g$?
> $\int_1^0 f = -\int_0^1 f \le -\int_0^1 g = \int_1^0 g$: il verso si inverte, perché gli estremi sono scambiati.

### Teorema della media: la stima (slide 23)

(<span class="src">25/11, slide 23</span>.)

> [!abstract] Stima dell'integrale (slide 23)
> Sia $f : [a,b] \to \mathbb{R}$ limitata. Poniamo $m := \inf_{x \in [a,b]} f(x)$, $M := \sup_{x \in [a,b]} f(x)$. Per ogni suddivisione $D$ dell'intervallo $[a,b]$ sappiamo che
> $$
> m \cdot (b-a) \le s^-(D,f) \le s^+(D,f) \le M \cdot (b-a).
> $$
> Perciò, se $f$ è integrabile in $[a,b]$ si ha
> $$
> m \cdot (b-a) \le \int_a^b f(x)\,dx \le M \cdot (b-a).
> $$

**Leggila così**
- $m$ e $M$: il valore più basso e il più alto di $f$ su tutto l'intervallo.
- $m(b-a)$ e $M(b-a)$: i due rettangoli estremi, uno sotto e uno sopra il grafico.
- La tesi: l'integrale sta tra l'area del rettangolo basso e quella del rettangolo alto.
- Passaggio dalla prima alla seconda formula (a mano, slide 23): vale per ogni $D$, e $f$ è integrabile, quindi $m(b-a) \le s^-(D,f) \le \sup_D s^- = \int_a^b f = \inf_D s^+ \le s^+(D,f) \le M(b-a)$.

**Esempio** (numeri veri). $f(x) = 2x + 3$ su $[0,1]$: $m = 3$ (in $x = 0$), $M = 5$ (in $x = 1$), $b - a = 1$.
- la stima dice $3 \le \int_0^1 (2x+3)\,dx \le 5$;
- il valore esatto, calcolato con la linearità, è $4$, dentro l'intervallo.

> [!question]- Prova: stimare $\int_0^2 e^{-x^2}\,dx$ senza calcolarlo.
> Su $[0,2]$ la funzione decresce da $1$ a $e^{-4}$: $m = e^{-4}$, $M = 1$, $b-a = 2$. Quindi $2e^{-4} \le \int_0^2 e^{-x^2}\,dx \le 2$.

### Teorema della media (slide 24)

(<span class="src">25/11, slide 24</span>, con il controesempio a mano alle <span class="src">pagine 26 e 27</span>.)

> [!abstract] Teorema (della media)
> Sia $f : [a,b] \to \mathbb{R}$ una funzione **continua**. Allora esiste $x_0 \in [a,b]$ tale che
> $$
> \frac{1}{b-a} \int_a^b f(x)\,dx = f(x_0).
> $$

**Leggila così**
- $f$ continua su $[a,b]$: l'ipotesi che serve, e che i criteri della slide 20 rendono sufficiente per l'integrabilità.
- $\frac{1}{b-a}\int_a^b f$: il valore medio di $f$ su $[a,b]$. L'area divisa per la base dà l'altezza del rettangolo con la stessa area.
- La tesi: quel valore medio è un valore che $f$ assume davvero, in un punto $x_0$ dell'intervallo. A mano il prof disegna $m$ e $M$ sul grafico e il punto $x_0$ dove la funzione tocca l'altezza media.

> [!note]- Dimostrazione (slide 24)
> - Per il teorema di Weierstrass esistono $M = \max_{[a,b]} f$ e $m = \min_{[a,b]} f$.
> - Dalla slide 23 (prof: $(b-a)m \le \int_a^b f \le M(b-a)$) si ha $m \le \frac{1}{b-a}\int_a^b f(x)\,dx \le M$.
> - Il valore medio sta tra il minimo e il massimo. Per il teorema dei valori intermedi $f$ assume tutti i valori compresi tra il suo minimo e il suo massimo, quindi anche il valore medio, in un certo $x_0$.

**Esempio** (numeri veri, non del prof). $f(x) = x$ su $[0,1]$:
- valore medio $\frac{1}{1-0} \cdot \frac12 = \frac12$;
- $f(x_0) = x_0 = \frac12$ per $x_0 = \frac12 \in [0,1]$.

**Esempio del prof: senza continuità la tesi cade.** Controesempio con $f$ integrabile ma non continua. Sia $f : [0,a] \to \mathbb{R}$ con $a > 1$, $f(x) = 0$ per $x \in [0,1)$ e $f(x) = 1$ per $x \ge 1$:
- $f$ ha un solo salto, quindi è integrabile (criterio 3);
- per l'additività, $\int_0^a f = \int_0^1 0\,dx + \int_1^a 1\,dx = 0 + (a-1) = a - 1$;
- il valore medio è $\frac{1}{a-0}\int_0^a f = \frac{a-1}{a} = 1 - \frac1a$;
- per ogni $a > 1$ si ha $0 < 1 - \frac1a < 1$, quindi il valore medio non è né $0$ né $1$, che sono gli unici valori assunti da $f$;
- quindi nessun $x_0$ risolve la tesi: l'ipotesi «continua» non si può togliere.

> [!question]- Prova: il teorema della media vale per una funzione monotona e limitata su $[a,b]$?
> No. Una funzione a gradino come quella del prof è monotona, limitata e integrabile, ma il suo valor medio non è un valore assunto. Serve la continuità.

### Valor medio e valore efficace (libro, p. 265-266)

> [!abstract] Valor medio e valore efficace (libro, p. 266)
> Sia $f$ integrabile in $[a,b]$. Si chiamano
> $$
> f_M = \frac{1}{b-a}\int_a^b f(x)\,dx \quad \text{(valor medio)}, \qquad f_E = \left(\frac{1}{b-a}\int_a^b [f(x)]^2\,dx\right)^{1/2} \quad \text{(valore efficace)}.
> $$

**Leggila così**
- $f_M$: l'altezza del rettangolo di base $b-a$ con la stessa area del grafico. Il teorema della media dice che, se $f$ è continua, $f_M$ è un valore assunto da $f$.
- Perché «medio»: da $\int_a^b f = \lim_n S_n$ si ha $f_M = \lim_{n \to +\infty} \frac1n \sum_{j=1}^{n} f(\xi_j)$, il limite della media aritmetica di $n$ valori di $f$. È la media aritmetica estesa a infiniti valori.
- $f_E$: la radice quadrata del valor medio di $f^2$. Serve dove conta il quadrato di una grandezza, per esempio nei circuiti elettrici, perché la potenza dipende dal quadrato della corrente.
- La dimostrazione del teorema della media nel libro (p. 265) è quella del prof: monotonia con le costanti $m$ e $M$ (cioè $\frac{1}{b-a}\int_a^b m\,dx = m$), poi il teorema dei valori intermedi. Il punto trovato è in $[a,b]$.

**Esempio del libro** (p. 266). Corrente sinusoidale $I(t) = I\sin\omega t$, con $\omega = \frac{2\pi}{T}$, su un periodo $[0,T]$:
- $I_E^2 = \frac1T\int_0^T I^2 \sin^2\omega t\,dt$;
- si usa $\sin^2 x = \frac{1 - \cos 2x}{2}$, quindi $I_E^2 = \frac{I^2}{T}\int_0^T \left[\frac12 - \frac12\cos 2\omega t\right] dt = \frac{I^2}{T}\left\{\frac T2 - \frac12\int_0^T \cos 2\omega t\,dt\right\}$;
- $\cos 2\omega t$ ha periodo $\frac T2$, quindi su $[0,T]$ fa due oscillazioni complete e le aree sopra e sotto l'asse si compensano: $\int_0^T \cos 2\omega t\,dt = 0$ (figura 6.7 del libro);
- $I_E^2 = \frac{I^2}{T} \cdot \frac T2 = \frac{I^2}{2}$, cioè $I_E = \frac{I}{\sqrt2}$.

> [!question]- Prova: una corrente $I\sin\omega t$ con $I = 10$ ampere ha quale valore efficace?
> $I_E = \frac{10}{\sqrt2} = 5\sqrt2 \approx 7{,}07$ ampere.

## Dal libro

Le slide enunciano il criterio 1 (le funzioni continue su $[a,b]$ sono integrabili, slide 20) senza dimostrarlo. Il libro lo dimostra nel paragrafo 11 (p. 314-321), con una catena di risultati: il teorema di Bolzano-Weierstrass dà due conseguenze, cioè che una successione di Cauchy converge e che le funzioni continue su $[a,b]$ sono uniformemente continue (Cantor-Heine); questi due fatti insieme dimostrano l'integrabilità delle continue. Per lo scritto servono le definizioni e gli enunciati; le dimostrazioni, chiuse, servono a capire dove entra ogni ipotesi.

### Sottosuccessioni e teorema di Bolzano-Weierstrass (libro, p. 314-315)

> [!abstract] Definizione e teorema (libro, def. 6.6 e teorema 6.11)
> Data una successione $\{a_n\}$, una **sottosuccessione** è una successione del tipo $\{a_{n_k}\}_{k \ge 1}$ con $n_1 < n_2 < n_3 < \dots$ indici interi strettamente crescenti.
> **Teorema di Bolzano-Weierstrass.** Ogni successione di numeri reali contenuta in un intervallo limitato $[a,b]$ possiede una sottosuccessione convergente, con limite in $[a,b]$.

**Leggila così**
- Sottosuccessione: si tengono solo alcuni termini, nell'ordine originale, scartando gli altri. Esempio: da $a_n = (-1)^n$ si estrae $a_{2n} = 1$ per ogni $n$, costante e quindi convergente.
- Se $a_n \to \ell$ (finito o infinito), ogni sottosuccessione tende allo stesso $\ell$. Il viceversa è falso: una sottosuccessione convergente non basta per la convergenza di tutta la successione, come mostra $(-1)^n$, che oscilla.
- Il teorema: una successione limitata può non convergere, ma ha sempre almeno una sottosuccessione convergente. L'ipotesi «contenuta in $[a,b]$» è essenziale: la successione $a_n = n$ non ha sottosuccessioni convergenti.
- Esempio del libro: $\{\sin n\}$ è limitata (sta in $[-1,1]$) e molto irregolare, ma il teorema garantisce una sottosuccessione convergente, anche se non è facile scriverla.

> [!note]- Dimostrazione (libro, p. 315)
> Sia $\{x_n\}$ contenuta in $[a,b]$. Si usa la dicotomia, cioè si dimezza l'intervallo più volte.
> - Si divide $[a,b]$ in due metà uguali. Gli indici $n$ sono infiniti e ogni $x_n$ sta in almeno una metà: se ciascuna metà contenesse $x_n$ solo per un numero finito di indici, il totale sarebbe finito. Quindi almeno una metà, che si chiama $[a_1, b_1]$, contiene $x_n$ per infiniti indici. Si sceglie un indice $n_1$ con $x_{n_1} \in [a_1, b_1]$.
> - Si ripete con $[a_1, b_1]$: si ottiene una metà $[a_2, b_2]$ con $x_n$ per infiniti indici. Poiché gli indici sono infiniti, ne esiste uno $n_2 > n_1$ con $x_{n_2} \in [a_2, b_2]$.
> - Procedendo si costruiscono intervalli $[a_k, b_k]$ e indici $n_1 < n_2 < \dots$ con quattro proprietà: $a_k$ è crescente e limitata da $b$; $b_k$ è decrescente e limitata da sotto da $a$; $b_k - a_k = \frac{b-a}{2^k}$; $x_{n_k} \in [a_k, b_k]$.
> - Per il teorema delle successioni monotone, $a_k$ e $b_k$ convergono. Poiché $b_k - a_k \to 0$, hanno lo stesso limite $c$.
> - Da $a_k \le x_{n_k} \le b_k$ e dal teorema del confronto, $x_{n_k} \to c$.
> - Da $a \le x_{n_k} \le b$ e dalla permanenza del segno, $c \in [a,b]$. $\blacksquare$

> [!question]- Prova: la successione $a_n = (-1)^n + \frac1n$ ha una sottosuccessione convergente? A che cosa tende?
> Sì, è limitata. Per gli indici pari $a_{2k} = 1 + \frac{1}{2k} \to 1$; per i dispari $a_{2k+1} = -1 + \frac{1}{2k+1} \to -1$. La successione intera non converge.

### Successioni di Cauchy (libro, p. 315-316)

> [!abstract] Definizione e teoremi (libro, def. 6.7, teoremi 6.12 e 6.13)
> Una successione $\{a_n\}$ è **di Cauchy** se
> $$
> \forall \varepsilon > 0 \ \exists n_0 : \forall n, m \ge n_0 \text{ si ha } |a_n - a_m| < \varepsilon.
> $$
> **Teorema 6.12.** (i) Se $\{a_n\}$ converge, allora è di Cauchy. (ii) Se $\{a_n\}$ è di Cauchy, allora è limitata.
> **Teorema 6.13.** Se $\{a_n\}$ è di Cauchy, allora converge a un limite finito.

**Leggila così**
- Cauchy: da un certo indice in poi i termini sono tutti vicini **tra loro**, a meno di $\varepsilon$. La convergenza dice invece che sono vicini a un numero $\ell$ dato.
- Il punto del teorema 6.13: per provare che una successione converge basta la condizione di Cauchy, che non richiede di conoscere il limite in anticipo.
- Questo è vero in $\mathbb{R}$ e falso in $\mathbb{Q}$ (libro, p. 316): $a_n = \left(1 + \frac1n\right)^n$ è una successione di numeri razionali, converge in $\mathbb{R}$ al numero $e$, quindi è di Cauchy, ma non converge in $\mathbb{Q}$ perché $e$ è irrazionale.

> [!note]- Dimostrazione (teorema 6.12 lasciato al lettore dal libro, teorema 6.13 libro p. 316)
> **6.12 (i).** Sia $a_n \to \ell$ e sia $\varepsilon > 0$. Esiste $n_0$ con $|a_n - \ell| < \frac\varepsilon2$ per $n \ge n_0$. Per $n, m \ge n_0$: $|a_n - a_m| \le |a_n - \ell| + |\ell - a_m| < \varepsilon$.
> **6.12 (ii).** Con $\varepsilon = 1$ esiste $n_0$ tale che $|a_n - a_{n_0}| < 1$ per $n \ge n_0$, quindi $|a_n| < |a_{n_0}| + 1$. I termini prima di $n_0$ sono in numero finito. Quindi $|a_n| \le \max\{|a_1|, \dots, |a_{n_0 - 1}|, |a_{n_0}| + 1\}$ per ogni $n$.
> **6.13.** Sia $\{a_n\}$ di Cauchy.
> - Per 6.12 (ii) è limitata, quindi sta in un intervallo $[-K, K]$.
> - Per Bolzano-Weierstrass esiste una sottosuccessione $a_{n_k} \to \ell$.
> - Fissato $\varepsilon > 0$: esiste $k_0$ con $|a_{n_k} - \ell| < \varepsilon$ per $k \ge k_0$, ed esiste $n_0$ con $|a_n - a_m| < \varepsilon$ per $n, m \ge n_0$.
> - Si prenda $n \ge n_0$ e si scelga $k \ge k_0$ con $n_k \ge n_0$ (possibile perché $n_k \to +\infty$). Allora $|a_n - \ell| \le |a_n - a_{n_k}| + |a_{n_k} - \ell| < 2\varepsilon$.
> - Poiché $\varepsilon$ è arbitrario, $a_n \to \ell$. $\blacksquare$

> [!question]- Prova: dire se $a_n = (-1)^n$ è di Cauchy.
> No: per $n$ pari e $m = n+1$ dispari, $|a_n - a_m| = 2$ per ogni $n$, quindi non è minore di $\varepsilon = 1$ da nessun indice in poi.

### Continuità uniforme (libro, p. 316-317)

> [!abstract] Definizione (libro, def. 6.8)
> Una funzione $f : I \to \mathbb{R}$ è **uniformemente continua** in $I$ se
> $$
> \forall \varepsilon > 0 \ \exists \delta > 0 \text{ tale che } \forall x_1, x_2 \in I, \ |x_1 - x_2| < \delta \implies |f(x_1) - f(x_2)| < \varepsilon.
> $$

**Leggila così**
- Confronto con la continuità in $I$: $\forall x_1 \in I,\ \forall \varepsilon > 0,\ \exists \delta > 0$ tale che $\forall x_2 \in I$, se $|x_1 - x_2| < \delta$ allora $|f(x_1) - f(x_2)| < \varepsilon$.
- La differenza sta nell'ordine dei quantificatori. Nella continuità $\delta$ può dipendere da $\varepsilon$ e anche da $x_1$. Nella continuità uniforme $\delta$ dipende solo da $\varepsilon$: lo stesso $\delta$ vale in tutto l'intervallo.
- Detto a parole: la differenza $|f(x_1) - f(x_2)|$ si controlla conoscendo solo quanto sono vicini $x_1$ e $x_2$, senza sapere dove si trovano.
- La continuità uniforme implica la continuità. Il viceversa è falso in generale.

**Esempio del libro** (es. 11.1, p. 317). $f(x) = x^2$ è uniformemente continua su $[0,1]$ ma non su $\mathbb{R}$.
- Su $[0,1]$: $|x_1^2 - x_2^2| = |x_1 - x_2|\,|x_1 + x_2| \le 2|x_1 - x_2|$, perché $|x_1 + x_2| \le 2$. Fissato $\varepsilon$, basta $\delta = \frac\varepsilon2$: se $|x_1 - x_2| < \frac\varepsilon2$ allora $|x_1^2 - x_2^2| < \varepsilon$.
- Su $\mathbb{R}$ si nega la definizione con $\varepsilon = 1$: per ogni $\delta > 0$ si scelgono $x_1 = n$ e $x_2 = n + \frac\delta2$, con $n$ intero e $n \ge \frac1\delta$. Si ha $|x_1 - x_2| = \frac\delta2 < \delta$, ma $|x_1^2 - x_2^2| = \frac\delta2\left(2n + \frac\delta2\right) > n\delta \ge 1$. Nessun $\delta$ funziona.
- Il libro scrive $|x_1^2 - x_2^2| = \left|\frac\delta2(n+\delta)\right| > \frac{n\delta}{2}$: il fattore corretto è $x_1 + x_2 = 2n + \frac\delta2$, ma la disuguaglianza finale che serve è vera lo stesso.

> [!question]- Prova: $f(x) = \frac1x$ è uniformemente continua su $(0,1]$?
> No. Con $\varepsilon = 1$ e per ogni $\delta > 0$ si prenda $n$ con $\frac{1}{2n} < \delta$ e $x_1 = \frac1n$, $x_2 = \frac{1}{2n}$: $|x_1 - x_2| = \frac{1}{2n} < \delta$ ma $|f(x_1) - f(x_2)| = |n - 2n| = n \ge 1$. È continua su $(0,1]$, ma l'intervallo non è chiuso.

### Teorema di Cantor-Heine (libro, p. 317-318)

> [!abstract] Teorema 6.14 (Cantor-Heine)
> Se $f : [a,b] \to \mathbb{R}$ è continua, allora è uniformemente continua in $[a,b]$.

**Leggila così**
- Ipotesi: $f$ continua e intervallo **chiuso e limitato**. Tutte e due le condizioni servono.
- Una funzione continua può non essere uniformemente continua solo se l'intervallo non è limitato (come $x^2$ su $\mathbb{R}$) o non è chiuso (come $\frac1x$ su $(0,1]$).
- La tesi dà un unico $\delta$ per tutto $[a,b]$: è lo strumento che serve per dimostrare l'integrabilità delle continue.

> [!note]- Dimostrazione (libro, p. 317-318)
> Per assurdo: $f$ continua in $[a,b]$ ma non uniformemente continua.
> - La negazione della definizione dice: esiste $\varepsilon > 0$ tale che per ogni $\delta > 0$ esistono $x_1, x_2 \in [a,b]$ con $|x_1 - x_2| < \delta$ e $|f(x_1) - f(x_2)| \ge \varepsilon$.
> - Con $\delta = \frac1n$ per $n = 1, 2, 3, \dots$ si ottengono due successioni $\{x_n\}, \{y_n\}$ in $[a,b]$ con $|x_n - y_n| < \frac1n$ e $|f(x_n) - f(y_n)| \ge \varepsilon$.
> - $\{x_n\}$ è limitata: per Bolzano-Weierstrass ha una sottosuccessione $\{x_{n_k}\}$ convergente a un $c \in [a,b]$.
> - La successione $\{y_{n_k}\}$ è limitata: ha una sottosuccessione $\{y_{n_{k_h}}\}$ convergente. Anche $\{x_{n_{k_h}}\}$ tende a $c$, essendo una sottosuccessione di $\{x_{n_k}\}$.
> - Poiché $|x_{n_{k_h}} - y_{n_{k_h}}| < \frac{1}{n_{k_h}} \to 0$, anche $y_{n_{k_h}} \to c$.
> - $f$ è continua in $c$: $f(x_{n_{k_h}}) \to f(c)$ e $f(y_{n_{k_h}}) \to f(c)$, quindi $|f(x_{n_{k_h}}) - f(y_{n_{k_h}})| \to 0$.
> - Ma ogni termine di questa differenza vale almeno $\varepsilon$: assurdo. $\blacksquare$

> [!question]- Prova: $f(x) = \sqrt x$ è continua su $[0,1]$. Che cosa se ne deduce per la continuità uniforme?
> Per Cantor-Heine è uniformemente continua su $[0,1]$, intervallo chiuso e limitato, anche se la derivata non è limitata vicino a $0$.

### Integrabilità delle funzioni continue (libro, p. 318-321)

> [!abstract] Teorema 6.15
> Se $f : [a,b] \to \mathbb{R}$ è continua, allora è integrabile.

**Leggila così**
- È il criterio 1 della slide 20, dimostrato con la definizione del libro (somme di Cauchy-Riemann).
- Passo 1: ogni successione di somme di Cauchy-Riemann è di Cauchy, quindi converge (teorema 6.13). Qui entra Cantor-Heine.
- Passo 2: due successioni di somme, con punti diversi, hanno lo stesso limite. Così il limite non dipende dalla scelta dei punti.
- Per Weierstrass $f$ è limitata, come la definizione richiede.

> [!note]- Dimostrazione (libro, p. 318-321, con una correzione)
> Sia $h_n = \frac{b-a}{n}$ la larghezza degli intervallini a passo $n$. Sia $\varepsilon > 0$. Per Cantor-Heine esiste $\delta > 0$ tale che $|s - t| < \delta$ implica $|f(s) - f(t)| < \varepsilon$.
>
> **Passo 1: ogni $\{S_n\}$ è di Cauchy.** Si fissano $n < m$ con $\frac{2(b-a)}{n} < \delta$. Siano $x_0, \dots, x_n$ e $y_0, \dots, y_m$ i punti equispaziati dei due passi, e
> $$
> S_n = \sum_{i=1}^{n} f(\xi_i)(x_i - x_{i-1}), \qquad S_m = \sum_{j=1}^{m} f(\eta_j)(y_j - y_{j-1}),
> $$
> con $\xi_i \in [x_{i-1}, x_i]$ e $\eta_j \in [y_{j-1}, y_j]$.
> - Si ordinano in modo crescente tutti i punti $x_i$ e $y_j$ (togliendo i ripetuti): $a = z_0 < z_1 < \dots < z_k = b$.
> - Ogni $[z_{l-1}, z_l]$ è contenuto in un solo intervallino $[x_{i-1}, x_i]$ e in un solo intervallino $[y_{j-1}, y_j]$, perché nessun $x_i$ né $y_j$ cade al suo interno.
> - Ogni $[x_{i-1}, x_i]$ è unione dei $[z_{l-1}, z_l]$ che contiene, e le lunghezze di questi sommano a $x_i - x_{i-1}$. Perciò si può riscrivere $S_n = \sum_{l=1}^{k} f(\xi_l^*)(z_l - z_{l-1})$, dove $\xi_l^*$ è il punto $\xi_i$ dell'intervallino $[x_{i-1}, x_i]$ che contiene $[z_{l-1}, z_l]$.
> - Allo stesso modo $S_m = \sum_{l=1}^{k} f(\eta_l^*)(z_l - z_{l-1})$.
> - Quindi $S_n - S_m = \sum_{l=1}^{k} [f(\xi_l^*) - f(\eta_l^*)](z_l - z_{l-1})$.
> - I punti $\xi_l^*$ e $\eta_l^*$ stanno in due intervallini che hanno in comune $[z_{l-1}, z_l]$, di lunghezze $h_n$ e $h_m \le h_n$. Preso un punto $w$ comune, $|\xi_l^* - \eta_l^*| \le |\xi_l^* - w| + |w - \eta_l^*| \le h_n + h_m \le 2h_n < \delta$.
> - Allora $|f(\xi_l^*) - f(\eta_l^*)| < \varepsilon$ e $|S_n - S_m| \le \varepsilon \sum_l (z_l - z_{l-1}) = \varepsilon(b-a)$.
> - Poiché $\varepsilon(b-a)$ è piccolo a piacere, $\{S_n\}$ è di Cauchy e per il teorema 6.13 converge.
>
> **Passo 2: il limite non dipende dai punti.** Siano $S_n = \sum_i f(t_i)(x_i - x_{i-1})$ e $S_n' = \sum_i f(t_i')(x_i - x_{i-1})$, con $t_i, t_i' \in [x_{i-1}, x_i]$, quindi $|t_i - t_i'| \le h_n$.
> - Per $n$ grande $h_n < \delta$, quindi $|f(t_i) - f(t_i')| < \varepsilon$.
> - $|S_n - S_n'| \le \sum_i |f(t_i) - f(t_i')|(x_i - x_{i-1}) \le \varepsilon(b-a)$.
> - Quindi $S_n - S_n' \to 0$ e le due successioni hanno lo stesso limite.
>
> Il limite esiste ed è indipendente dalla scelta dei punti: $f$ è integrabile per la definizione 6.1. $\blacksquare$
>
> Correzione: il libro scrive che $\xi_l^*$ e $\eta_l^*$ distano al più $\frac{b-a}{n}$, ma sono in due intervallini diversi, quindi il bound corretto è $h_n + h_m \le \frac{2(b-a)}{n}$. La dimostrazione resta valida con la condizione $\frac{2(b-a)}{n} < \delta$ al posto di $\frac{b-a}{n} < \delta$.

> [!question]- Prova: dove entra la continuità uniforme nella dimostrazione, e perché la sola continuità non basterebbe?
> Serve un $\delta$ unico per tutti i punti di $[a,b]$, in modo che la stessa soglia $n$ valga per tutti gli intervallini della somma. Con la sola continuità $\delta$ dipenderebbe dal punto e non si potrebbe sommare l'errore su tutto $[a,b]$.

## Esercizi tipo esame

In una pagina a parte, dal più facile al livello del 30: [Integrale di Riemann (esercizi)](/uni/analisi-1/integrale-di-riemann-esercizi/).

## Errori tipici

- Confondere $s^-(D,f)$ con $\sup_D s^-(D,f)$: la prima dipende da una suddivisione, la seconda è un numero che le riguarda tutte.
- Dire che $f$ limitata è integrabile. Dirichlet è limitata e non lo è.
- Dire $s^-(D,f) \le s^+(D,f)$ solo per la stessa $D$. Vale per ogni coppia $D_1$, $D_2$, e la slide 13 si basa su questo.
- Dire $\int_a^b f \ge 0$ implica $f \ge 0$. Il verso utile è solo la positività: $f \ge 0$ implica $\int_a^b f \ge 0$.
- Scrivere $\int_a^b |f| = |\int_a^b f|$. In generale vale solo $\le$.
- Applicare il teorema della media a una funzione integrabile ma non continua. Il controesempio del prof è il gradino $0$ e $1$.
- Estremi scambiati: $\int_b^a f = -\int_a^b f$.
- Prendere come estremi inferiore e superiore valori che non sono $\inf$ e $\sup$ su ogni pezzo: i $m_i$ e gli $M_i$ si calcolano pezzo per pezzo, non su tutto $[a,b]$.

## Domande

- Date $f$ limitata su $[a,b]$ e una suddivisione $D$, come sono definite $m_i$, $M_i$, $s^-(D,f)$ e $s^+(D,f)$?

- Che relazione c'è tra $s^-(D_1,f)$ e $s^+(D_2,f)$ per due suddivisioni qualsiasi, e che cosa ne segue per $\sup_D s^-$ e $\inf_D s^+$?

- Quando una funzione $f : [a,b] \to \mathbb{R}$ si dice integrabile secondo Riemann? Come si chiama il valore comune e come si scrive?

- Perché la funzione di Dirichlet su $[0,1]$ non è integrabile? Quanto valgono $s^-(D,f)$ e $s^+(D,f)$ per ogni $D$?

- Per $f \ge 0$, per $f \le 0$ e per $f$ di segno qualunque, che cosa rappresenta $\int_a^b f$? E $\int_a^b |f|$?

- Enuncia i tre criteri di integrabilità. Quale ipotesi sul dominio serve?

- Fai un esempio di funzione limitata non integrabile e uno di funzione integrabile ma non continua.

- Enuncia linearità e additività dell'integrale. Che ipotesi servono su $f$ e $g$?

- Enuncia positività, monotonia e la disuguaglianza $\left|\int_a^b f\right| \le \int_a^b |f|$. Il viceversa della positività vale?

- Che cosa significano $\int_b^a f$ e $\int_a^a f$, per $a < b$?

- Se $f$ è integrabile su $[a,b]$ con $m = \inf f$ e $M = \sup f$, tra quali due numeri sta $\int_a^b f$?

- Enuncia il teorema della media. Che cosa succede se togli l'ipotesi di continuità?

- Come si imposta un esercizio che chiede se una funzione data è integrabile secondo Riemann?

- Come definisce l'integrale il libro? Che cos'è una somma di Cauchy-Riemann e che cosa si richiede al suo limite?

- In che cosa la definizione del libro (somme di Cauchy-Riemann) differisce da quella del prof, per suddivisioni e per altezze dei rettangoli?

- Come si riconosce che un limite del tipo $\lim_n \sum_{k=1}^n \frac1n g\!\left(\frac kn\right)$ è un integrale, e di quale funzione e su quale intervallo?

- Come si mostra con le somme di Cauchy-Riemann che la funzione di Dirichlet non è integrabile?

- Che cosa rappresentano $\int_0^T v(t)\,dt$ per una velocità $v$ e $\int_{V_A}^{V_B} p(V)\,dV$ per una pressione $p$?

- Una funzione limitata con un numero finito di discontinuità a salto è integrabile? Che ipotesi serve sui punti dove non salta? Che cosa succede all'integrale se si cambia il valore in un punto?

- $\frac{\sin x}{x}$ su $[-1,1]$, $\frac{x}{|x|}$ su $[-1,2]$ e $e^{-1/x}$ su $[-1,0]$ sono integrabili? Perché?

- L'additività $\int_a^b f = \int_a^r f + \int_r^b f$ vale anche con $r$ fuori da $[a,b]$? Che ipotesi serve su $f$ negli intervalli coinvolti?

- Se $a > b$ e $f \ge g$, che disuguaglianza c'è tra $\int_a^b f$ e $\int_a^b g$? E tra $\left|\int_a^b f\right|$ e $\int_a^b |f|$?

- Che cosa sono il valor medio $f_M$ e il valore efficace $f_E$ di $f$ su $[a,b]$? Quanto vale $f_E$ per $f(t) = I\sin\omega t$ su un periodo?

- Che cosa è una sottosuccessione? Enuncia il teorema di Bolzano-Weierstrass e dì a che cosa serve l'ipotesi «in un intervallo limitato».

- Una sottosuccessione convergente basta per la convergenza della successione? Se $a_n \to \ell$, che limite hanno le sottosuccessioni?

- Quando una successione è di Cauchy? Che legame c'è con la convergenza in $\mathbb{R}$ e perché in $\mathbb{Q}$ non vale?

- Definisci la continuità uniforme con i quantificatori. Qual è la differenza con la continuità in $I$ riguardo a $\delta$?

- Enuncia il teorema di Cantor-Heine. Fai un esempio di funzione continua non uniformemente continua e dì quale ipotesi del teorema manca.

- Come si mostra che $x^2$ è uniformemente continua su $[0,1]$ e non su $\mathbb{R}$? Che $\delta$ si sceglie su $[0,1]$?
