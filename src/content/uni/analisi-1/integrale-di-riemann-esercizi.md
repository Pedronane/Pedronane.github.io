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

Esercizi tipo esame di [Integrale di Riemann](/uni/analisi-1/integrale-di-riemann/). Testo in chiaro, soluzione chiusa: prima provaci da solo. Non si usano ancora le primitive: tutto si risolve con la definizione, i criteri, le proprietà e le aree di figure note.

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

## Per casa (lasciati dal prof)

Nelle slide 24-25/11 il prof lascia «per casa» solo l'esempio della funzione costante (slide 18), che poi svolge lui alla pagina 19: è nella sezione corrispondente della teoria. Non ci sono altri esercizi assegnati su questo argomento.
