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

Argomento di [Analisi Matematica 1](/uni/analisi-1/), capitolo 7, paragrafi 7.1 e 7.2, slide 2-24 di 79 (<span class="src">lezione del 24-25/11, pagine 2-27</span>). Le slide dalla 25 in poi (funzione integrale e teorema fondamentale del calcolo) sono un altro argomento. Esercizi nella pagina [Integrale di Riemann (esercizi)](/uni/analisi-1/integrale-di-riemann-esercizi/).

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
- $f$ limitata: esistono un numero minimo e uno massimo che racchiudono i valori di $f$, quindi inf e sup su ogni pezzo sono numeri reali.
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
- Salto: un punto dove esistono i limiti destro e sinistro, finiti e diversi tra loro.
- La tesi: la maggior parte delle funzioni che si incontrano, continue o con pochi salti, si integra senza verificare la definizione.

**Esempio** (numeri veri). $f(x) = \lfloor x \rfloor$ su $[0,3]$, cioè $0$ su $[0,1)$, $1$ su $[1,2)$, $2$ su $[2,3)$ e $3$ in $x = 3$:
- è monotona crescente e limitata (valori tra $0$ e $3$), quindi integrabile per il punto 2;
- oppure ha tre salti e basta, quindi è integrabile per il punto 3;
- per la slide 18 su ogni pezzo vale un'area di base $1$ e altezza $0$, $1$, $2$: $\int_0^3 \lfloor x \rfloor\,dx = 0 + 1 + 2 = 3$.

> [!question]- Prova: la funzione di Dirichlet viola quale dei tre criteri?
> Tutti: non è continua, non è monotona e ha infiniti punti di discontinuità, che non sono a salto finito in numero finito.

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
- per $a > 1$ si ha $0 < 1 - \frac1a < 1$, quindi non esiste $a > 1$ tale che $1 - \frac1a$ sia uguale a $1$ o a $0$, che sono gli unici valori assunti da $f$;
- quindi nessun $x_0$ risolve la tesi: l'ipotesi «continua» non si può togliere.

> [!question]- Prova: il teorema della media vale per una funzione monotona e limitata su $[a,b]$?
> No. Una funzione a gradino come quella del prof è monotona, limitata e integrabile, ma il suo valor medio non è un valore assunto. Serve la continuità.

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
