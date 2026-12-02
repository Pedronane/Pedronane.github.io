---
title: Integrale di Riemann (esercizi)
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

Esercizi tipo esame di [Integrale di Riemann](/uni/analisi-1/integrale-di-riemann/). Testo in chiaro, soluzione chiusa: prima provaci da solo. Non si usano ancora le primitive: tutto si risolve con la definizione, i criteri, le proprietà e le aree di figure note. Fa eccezione la sezione «Dal libro», dove L1 e L2 chiedono di riconoscere una somma come integrale e ne danno il valore con una primitiva.

## Crocette (stile parte 1)

**C1.** Sia $f : [0,1] \to \mathbb{R}$ con $f(x) = x$ se $x \in \mathbb{Q}$ e $f(x) = 0$ se $x \notin \mathbb{Q}$. Allora:

- a) $f$ è integrabile e $\int_0^1 f = 0$
- b) $f$ è integrabile e $\int_0^1 f = \frac12$
- c) $f$ non è integrabile: $\sup_D s^- = 0$ e $\inf_D s^+ = \frac12$
- d) $f$ non è integrabile perché non è limitata

> [!example]- Soluzione
> **c**. $f$ è limitata (valori in $[0,1]$). In ogni intervallo $[x_{i-1}, x_i]$ cade un irrazionale, dove $f = 0$, e $f \ge 0$: $m_i = 0$ e $s^-(D,f) = 0$ per ogni $D$. In ogni intervallo $M_i = x_i$ (i razionali si avvicinano a $x_i$ quanto si vuole), quindi $s^+(D,f) = \sum x_i (x_i - x_{i-1})$. Con $N$ pezzi uguali vale $\frac{N+1}{2N} \to \frac12$, e ogni $s^+(D,f) \ge \int_0^1 x\,dx = \frac12$. Quindi $\inf_D s^+ = \frac12 \ne 0 = \sup_D s^-$. La a) e la b) assumono l'integrabilità, la d) dimentica che $f$ è limitata.

**C2.** Sia $f$ integrabile su $[0,1]$ con $\int_0^1 f = -3$. Allora necessariamente:

- a) $\int_0^1 |f| = 3$
- b) $\int_0^1 |f| \ge 3$
- c) $\int_0^1 |f| \le 3$
- d) $\int_0^1 |f| \le -3$

> [!example]- Soluzione
> **b**. Dalla proprietà 5, $\left|\int_0^1 f\right| \le \int_0^1 |f|$, cioè $3 \le \int_0^1 |f|$. La a) vale solo se $f \le 0$ su tutto $[0,1]$: se $f$ cambia segno, $\int |f|$ è più grande. La c) è falsa per la stessa ragione. La d) è impossibile perché $|f| \ge 0$ e per la positività $\int |f| \ge 0$.

**C3.** Sia $f : [0,2] \to \mathbb{R}$ con $f(x) = 0$ per $x \in [0,1)$ e $f(x) = 2$ per $x \in [1,2]$. Il valore medio di $f$ su $[0,2]$ è $1$, che $f$ non assume mai. Questo contraddice il teorema della media?

- a) sì, perché $f$ è integrabile
- b) no, perché $f$ non è continua
- c) no, perché $f$ è monotona
- d) no, perché $1$ è compreso tra $0$ e $2$

> [!example]- Soluzione
> **b**. Il teorema della media vale per $f$ continua; qui c'è un salto in $x = 1$. Il valore medio è $\frac{1}{2}\left(\int_0^1 0 + \int_1^2 2\right) = \frac12 \cdot 2 = 1$, e $f$ assume solo $0$ e $2$. La a) è falsa: l'integrabilità non basta per il teorema. La c) e la d) sono affermazioni vere ma non spiegano niente: una funzione monotona e un valore medio tra il minimo e il massimo ci sono anche quando il teorema non vale.

## Esercizi

**E1 (7 punti).** Sia $f(x) = x^2$ su $[0,1]$, e $D_N$ la suddivisione in $N$ pezzi uguali, $x_i = \frac iN$. Si ricorda che $\sum_{j=1}^{n} j^2 = \frac{n(n+1)(2n+1)}{6}$.
a) Scrivere $m_i$ e $M_i$ e calcolare $s^-(D_N,f)$ e $s^+(D_N,f)$ (3 punti).
b) Calcolare i limiti di $s^-(D_N,f)$ e $s^+(D_N,f)$ per $N \to +\infty$ (2 punti).
c) Concludere che $f$ è integrabile e calcolare $\int_0^1 x^2\,dx$ (2 punti).

> [!example]- Soluzione
> a) $f$ è crescente su $[0,1]$, quindi su $[x_{i-1}, x_i]$ il minimo è nell'estremo sinistro e il massimo nel destro: $m_i = \left(\frac{i-1}{N}\right)^2$, $M_i = \left(\frac iN\right)^2$. Larghezza $\frac1N$.
> $$
> s^-(D_N,f) = \frac{1}{N^3}\sum_{i=1}^{N}(i-1)^2 = \frac{1}{N^3}\sum_{j=0}^{N-1} j^2 = \frac{(N-1)N(2N-1)}{6N^3} = \frac{(N-1)(2N-1)}{6N^2},
> $$
> $$
> s^+(D_N,f) = \frac{1}{N^3}\sum_{i=1}^{N} i^2 = \frac{N(N+1)(2N+1)}{6N^3} = \frac{(N+1)(2N+1)}{6N^2}.
> $$
> b) Entrambi i rapporti hanno grado $2$ sopra e sotto, con coefficienti dominanti $\frac26$: i limiti sono $\frac13$.
> c) Per ogni suddivisione $D$ e ogni $N$, $s^-(D,f) \le s^+(D_N,f)$, quindi $s^-(D,f) \le \frac13$ al limite: $\sup_D s^- \le \frac13$. Inoltre $\sup_D s^- \ge s^-(D_N,f) \to \frac13$, quindi $\sup_D s^- = \frac13$. Allo stesso modo $\inf_D s^+ = \frac13$. I due valori coincidono: $f$ è integrabile e $\int_0^1 x^2\,dx = \frac13$.

**E2 (7 punti).** Dire se le funzioni seguenti sono integrabili secondo Riemann e, quando lo sono, calcolare l'integrale.
a) $f(x) = x$ per $x \in [0,1]$ e $f(x) = 3$ per $x \in (1,2]$, su $[0,2]$ (3 punti).
b) $g(x) = \frac1x$ per $x \in (0,1]$ e $g(0) = 0$, su $[0,1]$ (2 punti).
c) $h(x) = 2$ per $x \in [0,1] \cap \mathbb{Q}$ e $h(x) = 5$ per $x \in [0,1] \setminus \mathbb{Q}$, su $[0,1]$ (2 punti).

> [!example]- Soluzione
> a) $f_1(x) = x$ è continua su $[0,1]$ e $f_2 = 3$ è continua su $[1,2]$: sono integrabili. Per il criterio 3, $f$ è integrabile. Per l'additività, $\int_0^2 f = \int_0^1 x\,dx + \int_1^2 3\,dx = \frac12 + 3 \cdot 1 = \frac72$. Il valore di $f_2$ in $x = 1$ non conta.
> b) $g$ non è limitata (tende a $+\infty$ per $x \to 0^+$): la definizione di integrale di Riemann richiede $f$ limitata, quindi $g$ non è integrabile.
> c) In ogni pezzo $m_i = 2$ e $M_i = 5$: $s^-(D,h) = 2$ e $s^+(D,h) = 5$ per ogni $D$. $\sup_D s^- = 2 \ne 5 = \inf_D s^+$: $h$ non è integrabile, come Dirichlet.

**E3 (7 punti).** Siano $f, g$ integrabili su $[0,2]$ con $\int_0^2 f = 3$, $\int_1^2 f = 1$ e $\int_0^2 g = -2$.
a) Calcolare $\int_0^1 f$ (1 punto).
b) Calcolare $\int_0^2 (2f - 3g)$ (2 punti).
c) Calcolare $\int_2^0 g$ (1 punto).
d) Che cosa si può dire di $\int_0^2 |f|$? (1 punto)
e) Stimare dall'alto e dal basso $\int_0^2 e^{-x^2}\,dx$ (2 punti).

> [!example]- Soluzione
> a) Additività con $r = 1$: $\int_0^1 f = 3 - 1 = 2$.
> b) Linearità: $2 \cdot 3 - 3 \cdot (-2) = 6 + 6 = 12$.
> c) Convenzione sugli estremi: $\int_2^0 g = -\int_0^2 g = 2$.
> d) $\int_0^2 |f| \ge \left|\int_0^2 f\right| = 3$.
> e) $e^{-x^2}$ è decrescente su $[0,2]$: $M = e^0 = 1$ e $m = e^{-4}$. Con $b - a = 2$: $2e^{-4} \le \int_0^2 e^{-x^2}\,dx \le 2$, cioè circa $0{,}037 \le \int \le 2$.

**E4 (7 punti).** Sia $f(x) = |x|$ su $[-1,3]$.
a) Calcolare $\int_{-1}^3 |x|\,dx$ con le aree e l'additività (3 punti).
b) Calcolare il valore medio e trovare il punto $x_0$ del teorema della media (2 punti).
c) Sia $\varphi(x) = 0$ su $[-1,0)$ e $\varphi(x) = 1$ su $[0,3]$. Trovare il valore medio di $\varphi$ e dire perché non esiste $x_0$ con $\varphi(x_0) = $ valore medio (2 punti).

> [!example]- Soluzione
> a) $\int_{-1}^3 |x|\,dx = \int_{-1}^0 (-x)\,dx + \int_0^3 x\,dx$. Il primo è l'area di un triangolo di base $1$ e altezza $1$, cioè $\frac12$. Il secondo è un triangolo di base $3$ e altezza $3$, cioè $\frac92$. Totale $5$.
> b) Valore medio $\frac{1}{3-(-1)} \cdot 5 = \frac54$. $f$ è continua, quindi esiste $x_0$ con $|x_0| = \frac54$. Delle due soluzioni $\pm\frac54$ solo $x_0 = \frac54$ sta in $[-1,3]$.
> c) $\int_{-1}^3 \varphi = 0 \cdot 1 + 1 \cdot 3 = 3$, valore medio $\frac34$. $\varphi$ assume solo $0$ e $1$, quindi nessun $x_0$ dà $\frac34$. Non c'è contraddizione: $\varphi$ ha un salto in $0$ e non è continua, ipotesi del teorema della media.

## Dal libro

Esercizi tratti dal libro (Bramanti, Pagani, Salsa) o costruiti sui suoi esempi, per i tipi che le slide non allenano: limiti di somme come integrali, funzioni a salto, valor medio ed efficace, continuità uniforme, sottosuccessioni. Dove il valore di un integrale richiede una primitiva elementare (L1 e L2) è detto: il passo da allenare è riconoscere la somma.

### Crocette

**C4.** Quale delle seguenti successioni ha una sottosuccessione convergente?

- a) $a_n = n$
- b) $a_n = (-1)^n n$
- c) $a_n = (-1)^n + \frac1n$
- d) $a_n = \log n$

> [!example]- Soluzione
> **c**. È limitata (sta in $[-2, 2]$), quindi per Bolzano-Weierstrass ha una sottosuccessione convergente: per esempio $a_{2k} = 1 + \frac{1}{2k} \to 1$. Le altre non sono limitate: in a) e d) ogni sottosuccessione tende a $+\infty$, in b) ogni sottosuccessione ha $|a_{n_k}| = n_k \to +\infty$, quindi nessuna converge.

**C5.** Sia $f \ge g$ su $[0,1]$, entrambe integrabili. Allora:

- a) $\int_1^0 f \ge \int_1^0 g$
- b) $\int_1^0 f \le \int_1^0 g$
- c) $\int_1^0 f = \int_1^0 g$
- d) non si può dire nulla

> [!example]- Soluzione
> **b**. Per la convenzione sugli estremi, $\int_1^0 f = -\int_0^1 f$ e $\int_1^0 g = -\int_0^1 g$. La monotonia (estremi in ordine crescente) dà $\int_0^1 f \ge \int_0^1 g$; cambiando segno il verso si inverte (libro, p. 263-264: la monotonia è enunciata per $a < b$). Controllo con numeri: $f = 1$, $g = 0$ danno $-1 \le 0$.

**C6.** Quale affermazione è corretta?

- a) una funzione uniformemente continua in $I$ è continua in $I$
- b) una funzione continua su $(0,1]$ è uniformemente continua su $(0,1]$
- c) una funzione continua su $\mathbb{R}$ è uniformemente continua su $\mathbb{R}$
- d) una funzione uniformemente continua su $\mathbb{R}$ è limitata

> [!example]- Soluzione
> **a**. Se $\delta$ funziona per tutti i punti, funziona in particolare attorno a ogni singolo punto. La b) è falsa: $\frac1x$ è continua su $(0,1]$, non uniformemente continua. La c) è falsa: $x^2$ su $\mathbb{R}$ (libro, es. 11.1). La d) è falsa: $f(x) = x$ è uniformemente continua su $\mathbb{R}$ ($\delta = \varepsilon$) e non è limitata.

### Esercizi

**L1** (libro, es. 63, p. 288). a) Verificare che $S_n = \sum_{k=1}^{n} \frac{n}{n^2 + k^2}$ ($n \ge 1$) è una somma di Cauchy-Riemann per $f(x) = \frac{1}{1+x^2}$ su $[0,1]$. b) Calcolare $\lim_{n \to +\infty} S_n$.

> [!tip]- Indizio
> Raccogli $n^2$ al denominatore e cerca il fattore $\frac1n$, che è la larghezza $h$ degli intervallini.

> [!example]- Soluzione
> a) Su $[0,1]$ con $n$ intervallini uguali, $h = \frac1n$ e $x_k = \frac kn$. Si sceglie $\xi_k = \frac kn$, l'estremo destro di $[x_{k-1}, x_k]$. Allora
> $$
> f(\xi_k)\,(x_k - x_{k-1}) = \frac{1}{1 + \frac{k^2}{n^2}} \cdot \frac1n = \frac{n^2}{n^2 + k^2} \cdot \frac1n = \frac{n}{n^2 + k^2},
> $$
> e sommando su $k = 1, \dots, n$ si ottiene $S_n$.
> b) $f$ è continua su $[0,1]$, quindi integrabile (criterio 1). Per la definizione del libro ogni somma di Cauchy-Riemann tende all'integrale, quindi $\lim S_n = \int_0^1 \frac{dx}{1+x^2}$. Questa funzione ha primitiva $\arctan x$ (derivata $\frac{1}{1+x^2}$), quindi l'integrale vale $\arctan 1 - \arctan 0 = \frac\pi4$. Controllo numerico: per $n = 2000$, $S_n \approx 0{,}78527$ contro $\frac\pi4 \approx 0{,}78540$.

**L2** (variante di L1, sul modello del libro, es. 63). Riconoscere come integrali, e calcolare, i limiti
a) $\lim_{n \to +\infty} \sum_{k=1}^{n} \frac{1}{n+k}$;
b) $\lim_{n \to +\infty} \sum_{k=1}^{n} \frac{k}{n^2 + k^2}$.

> [!tip]- Indizio
> Metti in evidenza $\frac1n$ e scrivi il resto come funzione di $\frac kn$.

> [!example]- Soluzione
> a) $\frac{1}{n+k} = \frac1n \cdot \frac{1}{1 + \frac kn}$, quindi è la somma di Cauchy-Riemann di $f(x) = \frac{1}{1+x}$ su $[0,1]$ con $\xi_k = \frac kn$. La funzione è continua su $[0,1]$, quindi il limite è $\int_0^1 \frac{dx}{1+x} = \ln 2$ (primitiva $\ln(1+x)$). Per $n = 2000$ la somma vale circa $0{,}69302$, contro $\ln 2 \approx 0{,}69315$.
> b) $\frac{k}{n^2 + k^2} = \frac1n \cdot \frac{\frac kn}{1 + \frac{k^2}{n^2}}$ (dividendo numeratore e denominatore per $n^2$ e tirando fuori $\frac1n$). È la somma di $f(x) = \frac{x}{1+x^2}$ su $[0,1]$ con $\xi_k = \frac kn$. Il limite è $\int_0^1 \frac{x}{1+x^2}\,dx = \frac12 \ln 2$ (primitiva $\frac12\ln(1+x^2)$), circa $0{,}34657$. Per $n = 2000$ la somma vale circa $0{,}34670$.

**L3** (libro, es. 64, p. 288, e valor efficace, p. 266). Sia $f(t) = a_0 + a_1\cos\omega t + b_1\sin\omega t$, con periodo $T = \frac{2\pi}{\omega}$. Calcolare valor medio $f_M$ e valore efficace $f_E$ su $[0,T]$. Generalizzare a $f(t) = a_0 + \sum_{k=1}^{n}\{a_k\cos k\omega t + b_k\sin k\omega t\}$.

> [!tip]- Indizio
> Su un periodo $\cos m\omega t$ e $\sin m\omega t$ ($m \ge 1$ intero) fanno $m$ oscillazioni complete: le aree sopra e sotto l'asse si compensano. Usa $\cos^2 x = \frac{1+\cos 2x}{2}$.

> [!example]- Soluzione
> **Fatto di partenza.** Per ogni intero $m \ge 1$: $\int_0^T \cos m\omega t\,dt = \int_0^T \sin m\omega t\,dt = 0$ (libro, p. 266, per simmetria).
> **Valor medio.** Per la linearità, $f_M = \frac1T\left(a_0 T + a_1 \cdot 0 + b_1 \cdot 0\right) = a_0$.
> **Valore efficace.** Si sviluppa il quadrato:
> $$
> f^2 = a_0^2 + a_1^2\cos^2\omega t + b_1^2\sin^2\omega t + 2a_0a_1\cos\omega t + 2a_0b_1\sin\omega t + 2a_1b_1\cos\omega t\sin\omega t.
> $$
> - $\cos^2\omega t = \frac{1 + \cos 2\omega t}{2}$ e $\sin^2\omega t = \frac{1 - \cos 2\omega t}{2}$: su un periodo hanno valor medio $\frac12$;
> - $\cos\omega t$ e $\sin\omega t$ hanno valor medio $0$;
> - $\cos\omega t\sin\omega t = \frac12\sin 2\omega t$ ha valor medio $0$.
>
> Quindi $f_E^2 = a_0^2 + \frac{a_1^2 + b_1^2}{2}$ e $f_E = \sqrt{a_0^2 + \frac{a_1^2 + b_1^2}{2}}$.
> **Caso generale.** Per le formule di prostaferesi (prodotto in somma), per $k \ne l$:
> - $\cos k\omega t\cos l\omega t = \frac12[\cos(k-l)\omega t + \cos(k+l)\omega t]$;
> - $\sin k\omega t\sin l\omega t = \frac12[\cos(k-l)\omega t - \cos(k+l)\omega t]$;
> - $\sin k\omega t\cos l\omega t = \frac12[\sin(k+l)\omega t + \sin(k-l)\omega t]$.
>
> Tutti i secondi membri contengono solo $\cos m\omega t$ e $\sin m\omega t$ con $m \ge 1$ intero, quindi hanno integrale nullo su $[0,T]$. Anche per $k = l$ il prodotto misto $\sin k\omega t\cos k\omega t = \frac12\sin 2k\omega t$ ha valor medio nullo. Restano i quadrati, con valor medio $\frac12$ ciascuno. Quindi
> $$
> f_M = a_0, \qquad f_E^2 = a_0^2 + \frac12\sum_{k=1}^{n}(a_k^2 + b_k^2).
> $$
> Controllato simbolicamente per $n = 2$.

**L4** (sul modello del libro, es. 5.10, p. 287). Dire se le funzioni seguenti sono integrabili secondo Riemann e, dove si può, calcolare l'integrale.
a) $f(x) = \frac{x^2-1}{x-1}$ per $x \ne 1$ e $f(1) = 7$, su $[0,3]$;
b) $g(x) = \frac{1}{x^2}$ per $x \ne 0$ e $g(0) = 0$, su $[-1,1]$;
c) $h(x) = x\sin\frac1x$ per $x \ne 0$ e $h(0) = 0$, su $[0,1]$;
d) $k(x) = x^2$ per $x < 1$ e $k(x) = 3$ per $x \ge 1$, su $[0,2]$.

> [!tip]- Indizio
> Cerca i punti dove la funzione non è continua e guarda se i limiti sono finiti. Il valore assegnato in un singolo punto non conta per l'integrale.

> [!example]- Soluzione
> a) Per $x \ne 1$, $f(x) = \frac{(x-1)(x+1)}{x-1} = x + 1$. Il limite per $x \to 1$ è $2$, finito, mentre $f(1) = 7$: l'unica discontinuità è in $x = 1$ e il suo valore non conta. $f$ è integrabile e $\int_0^3 f = \int_0^3 (x+1)\,dx$, il trapezio di basi $1$ e $4$ e altezza $3$: $\frac{1+4}{2} \cdot 3 = \frac{15}{2}$.
> b) Per $x \to 0$, $g(x) \to +\infty$: $g$ non è limitata, quindi non è integrabile secondo la definizione.
> c) Per $x \ne 0$, $|h(x)| \le |x| \to 0$, quindi $\lim_{x \to 0} h(x) = 0 = h(0)$: $h$ è continua su $[0,1]$ e integrabile (criterio 1). Il valore dell'integrale non si calcola con gli strumenti di questa nota.
> d) Un solo salto in $x = 1$ (limite sinistro $1$, limite destro $3$), $k$ limitata: integrabile per il criterio 3. Per l'additività $\int_0^2 k = \int_0^1 x^2\,dx + \int_1^2 3\,dx = \frac13 + 3 = \frac{10}{3}$, usando $\int_0^1 x^2\,dx = \frac13$ (esercizio E1).

**L5** (libro, p. 263, esempio di Dirichlet). Sia $f : [0,1] \to \mathbb{R}$, $f(x) = x$ se $x \in \mathbb{Q}$ e $f(x) = 0$ se $x \notin \mathbb{Q}$. Mostrare con le somme di Cauchy-Riemann che $f$ non è integrabile.

> [!tip]- Indizio
> Prova due scelte dei punti $\xi_j$: tutti razionali, tutti irrazionali. Confronta i limiti.

> [!example]- Soluzione
> Passo $h = \frac1n$, $x_j = \frac jn$.
> - Punti razionali, $\xi_j = x_j = \frac jn$: $S_n = \sum_{j=1}^{n} \frac jn \cdot \frac1n = \frac{n+1}{2n} \to \frac12$.
> - Punti irrazionali in ogni intervallino (esistono per densità): $f(\xi_j) = 0$, quindi $S_n = 0 \to 0$.
>
> I due limiti sono diversi: il limite delle somme dipende dalla scelta dei punti, quindi $f$ non è integrabile. È coerente con la crocetta C1, dove $\sup_D s^- = 0 \ne \frac12 = \inf_D s^+$.

**L6** (sul modello del libro, es. 11.1, p. 317). Dire se sono uniformemente continue, e in caso positivo trovare $\delta$ in funzione di $\varepsilon$:
a) $x^2$ su $[0,3]$;
b) $\sqrt x$ su $[0,+\infty)$;
c) $\sin x$ su $\mathbb{R}$;
d) $\frac1x$ su $[1,+\infty)$;
e) $x^3$ su $[0,+\infty)$.

> [!tip]- Indizio
> Maggiora $|f(x_1) - f(x_2)|$ con una costante per $|x_1 - x_2|$ (oppure con una sua funzione), e cerca $\delta$ che renda il maggiorante minore di $\varepsilon$. Se non ci riesci, cerca due successioni $x_n, y_n$ con $|x_n - y_n| \to 0$ e $|f(x_n) - f(y_n)|$ che non va a $0$.

> [!example]- Soluzione
> a) Sì. Per $x_1, x_2 \in [0,3]$: $|x_1^2 - x_2^2| = |x_1 - x_2|\,|x_1 + x_2| \le 6|x_1 - x_2|$. Basta $\delta = \frac\varepsilon6$. (Anche per Cantor-Heine: continua su un intervallo chiuso e limitato.)
> b) Sì. Vale $|\sqrt{x_1} - \sqrt{x_2}| \le \sqrt{|x_1 - x_2|}$: per $x_1 \ge x_2 \ge 0$ la disuguaglianza $\sqrt{x_1} \le \sqrt{x_2} + \sqrt{x_1 - x_2}$ ha entrambi i membri positivi, e elevando al quadrato diventa $x_1 \le x_1 + 2\sqrt{x_2(x_1 - x_2)}$, vera. Quindi basta $\delta = \varepsilon^2$. L'intervallo non è limitato, ma la funzione è comunque uniformemente continua: Cantor-Heine dà una condizione sufficiente, non necessaria.
> c) Sì. $|\sin x_1 - \sin x_2| = 2\left|\sin\frac{x_1 - x_2}{2}\right|\left|\cos\frac{x_1 + x_2}{2}\right| \le |x_1 - x_2|$, usando $|\sin t| \le |t|$ e $|\cos| \le 1$. Basta $\delta = \varepsilon$.
> d) Sì. $\left|\frac{1}{x_1} - \frac{1}{x_2}\right| = \frac{|x_1 - x_2|}{x_1 x_2} \le |x_1 - x_2|$, perché $x_1, x_2 \ge 1$ dà $x_1 x_2 \ge 1$. Basta $\delta = \varepsilon$. Confronta con $\frac1x$ su $(0,1]$, dove non vale.
> e) No. Con $\varepsilon = 1$ si prendono $x_n = n$ e $y_n = n + \frac{1}{n^2}$: $|x_n - y_n| = \frac{1}{n^2} \to 0$, ma $y_n^3 - x_n^3 = 3 + \frac{3}{n^3} + \frac{1}{n^6} \ge 1$. Nessun $\delta$ funziona, perché per $n$ grande $|x_n - y_n| < \delta$.

## Per casa (lasciati dal prof)

Nelle slide 24-25/11 il prof lascia «per casa» solo l'esempio della funzione costante (slide 18), che poi svolge lui alla pagina 19: è nella sezione corrispondente della teoria. Non ci sono altri esercizi assegnati su questo argomento.
