---
title: Banco crocette 2 Taylor integrali serie EDO
materia: analisi-1
materiaNome: Analisi Matematica 1
materiaBreve: Analisi 1
cfu: 12
hub: false
tipo: ripasso
stato: completa
data: 2026-12-03
lezioni: []
ordine: 999
---

Secondo banco di allenamento per le crocette dello scritto integrale di [Analisi Matematica 1](/uni/analisi-1/). Come il primo banco è costruito sul tipo di domanda che fa perdere punti: «quale affermazione è vera», con ipotesi tolte da un teorema, controesempi e implicazioni scambiate. Sette argomenti, dieci crocette ciascuno, settanta in tutto. I quesiti sono nuovi, sugli stessi tipi dei temi veri.

Come usarlo: prima si legge il riquadro degli enunciati, poi si fanno le dieci crocette a penna con il punteggio della prova (giusta $+1{,}5$, non data $0$, sbagliata $-0{,}5$, soglia $5/12$), poi si apre la correzione. Su ogni crocetta vale lo stesso esercizio: dire a voce quale ipotesi o quale controesempio butta via le altre tre opzioni. Le crocette di calcolo sono verificate con un programma di calcolo simbolico; i controesempi sono scritti per intero nella correzione.

## Formula di Taylor e Peano

> [!abstract] Enunciati da sapere
> - **Taylor con resto di Peano.** Se $f$ è derivabile $n$ volte in $x_0$ (esiste $f^{(n)}(x_0)$), allora per $x \to x_0$
>   $$
>   f(x) = \sum_{k=0}^{n} \frac{f^{(k)}(x_0)}{k!}(x-x_0)^k + o\big((x-x_0)^n\big).
>   $$
> - **Resto.** $o((x-x_0)^n)$ è una funzione che divisa per $(x-x_0)^n$ tende a $0$: vale solo vicino a $x_0$, non su tutto il dominio, e non dice che il resto sia nullo.
> - **Unicità.** Se $f(x) = P(x) + o((x-x_0)^n)$ con $P$ polinomio di grado $\le n$, allora $P$ è il polinomio di Taylor di $f$. Questo non garantisce che le derivate di $f$ esistano: il verso utile è «derivate $\Rightarrow$ Taylor», e l'unicità dice che qualunque sviluppo trovato con i limiti notevoli è quello giusto.
> - **Coefficienti.** Se $f(x) = a_0 + a_1 x + \dots + a_n x^n + o(x^n)$ e $f^{(n)}(0)$ esiste, allora $f^{(k)}(0) = k!\, a_k$.
> - **Parità.** $f$ pari ha solo potenze pari, $f$ dispari ha solo potenze dispari (per unicità).
> - **Algebra degli $o$ in $0$.** $x^m \cdot o(x^n) = o(x^{m+n})$; $o(x^n) \cdot o(x^m) = o(x^{n+m})$; $o(x^n) \pm o(x^m) = o(x^{\min(n,m)})$; $o(x^n) - o(x^n) \neq 0$ in generale.
> - **Fermat al secondo ordine.** $f$ due volte derivabile in $x_0$, $f'(x_0)=0$, $f''(x_0)>0$ $\Rightarrow$ minimo relativo (stretto); con $f''(x_0)<0$ massimo. Se $f''(x_0)=0$ non si conclude.

### Domanda 1

Sia $f$ derivabile $3$ volte in $x_0 = 0$ (esiste $f'''(0)$). Quale affermazione è vera?

- a) $f(x) = f(0) + f'(0)x + f''(0)x^2 + f'''(0)x^3 + o(x^3)$ per $x \to 0$
- b) $f(x) = f(0) + f'(0)x + \frac{f''(0)}{2}x^2 + \frac{f'''(0)}{6}x^3 + o(x^4)$ per $x \to 0$
- c) $f(x) = f(0) + f'(0)x + \frac{f''(0)}{2}x^2 + \frac{f'''(0)}{6}x^3 + o(x^3)$ per $x \to 0$
- d) $f(x) = f(0) + f'(0)x + \frac{f''(0)}{2}x^2 + \frac{f'''(0)}{6}x^3$ per ogni $x$ in un intorno di $0$

### Domanda 2

Sia $f : \mathbb{R} \to \mathbb{R}$ tale che $f(x) = 1 + 2x + 3x^2 + o(x^2)$ per $x \to 0$. Quale affermazione è vera?

- a) $f''(0) = 6$
- b) $f''(0) = 3$
- c) $f(0) = 1$ e $f'(0) = 2$
- d) $f(0) = 2$ e $f'(0) = 1$

### Domanda 3

Sia $f(x) = x e^{x^2}$. Quanto vale $f^{(5)}(0)$?

- a) $\frac12$
- b) $60$
- c) $120$
- d) $0$

### Domanda 4

Sia $f$ una funzione pari, derivabile $4$ volte in $0$, con sviluppo $f(x) = a_0 + a_1 x + a_2 x^2 + a_3 x^3 + a_4 x^4 + o(x^4)$. Quale affermazione è vera?

- a) $a_1 = a_3 = 0$
- b) $a_0 = a_2 = 0$
- c) $a_2 = a_4 = 0$
- d) $a_0 = 0$

### Domanda 5

Per $x \to 0$ si intendono le uguaglianze tra $o$ nel senso «ogni funzione del primo membro sta nel secondo». Quale è vera?

- a) $o(x^2) + o(x^3) = o(x^3)$
- b) $o(x^2) - o(x^2) = 0$
- c) $o(x^2) = o(x^3)$
- d) $x^2 \cdot o(x^3) = o(x^5)$

### Domanda 6

Il polinomio di Taylor di grado $3$ in $x_0=0$ di $f(x) = (1+x)e^{-x}$ è:

- a) $1 - x + \frac{x^2}{2} - \frac{x^3}{6}$
- b) $1 - \frac{x^2}{2} + \frac{x^3}{3}$
- c) $1 + \frac{x^2}{2} - \frac{x^3}{3}$
- d) $1 - \frac{x^2}{2} - \frac{x^3}{6}$

### Domanda 7

Il limite $\displaystyle\lim_{x \to 0} \frac{\cos x - 1 + \frac{x^2}{2}}{x^4}$ vale:

- a) $0$
- b) $-\frac{1}{24}$
- c) $\frac{1}{24}$
- d) $\frac12$

### Domanda 8

Per $x \to 0$ la funzione $\ln(1+x^2) - x^2$ è asintotica a:

- a) $\frac{x^4}{2}$
- b) $-\frac{x^4}{2}$
- c) $-x^2$
- d) $-x^4$

### Domanda 9

Sia $f$ derivabile $n$ volte in $0$ e $P_n$ il suo polinomio di Taylor di grado $n$ in $0$. Quale affermazione è vera?

- a) se tutti i polinomi di Taylor di $f$ in $0$ sono nulli, allora $f$ è nulla in un intorno di $0$
- b) $f(x) - P_n(x) = 0$ per $\vert x\vert$ abbastanza piccolo
- c) $P_n$ è l'unico polinomio $P$ di grado $\le n$ tale che $f(x) - P(x) = o(x^n)$
- d) $f(x) - P_n(x) = o(x^{n+1})$ per $x \to 0$

### Domanda 10

Sia $f$ due volte derivabile in $0$. Quale affermazione è vera?

- a) se $f'(0) = 0$, allora $0$ è un punto di massimo o di minimo relativo
- b) se $f''(0) > 0$, allora $0$ è un punto di minimo relativo
- c) se $f'(0) = 0$ e $f''(0) = 0$, allora $0$ è un punto di flesso
- d) se $f'(0) = 0$ e $f''(0) > 0$, allora $0$ è un punto di minimo relativo

> [!example]- Correzione
> **1. c).** Teorema di Taylor con resto di Peano: serve $f^{(3)}(0)$ e il resto è $o(x^3)$, con i coefficienti divisi per $k!$.
> - a) manca il fattore $\frac1{k!}$ (qui $\frac12$ e $\frac16$).
> - b) il resto $o(x^4)$ richiederebbe la derivata quarta; con $f'''(0)$ soltanto si arriva a $o(x^3)$.
> - d) il resto non è nullo: per $f = \sin$ e $x$ piccolo, $\sin x \neq x - x^3/6$.
>
> **2. c).** Da $f(x) = 1 + 2x + 3x^2 + o(x^2)$ segue $f(x) \to 1$ e $\frac{f(x)-1}{x} = 2 + 3x + o(x) \to 2$, quindi $f(0)=1$ (continuità) e $f'(0) = 2$. Il polinomio dato è unico, ma l'esistenza di $f''(0)$ non segue.
> - a) e b) false: $f(x) = 1 + 2x + 3x^2 + x^3\sin\frac1x$ verifica l'ipotesi, perché $x^3\sin\frac1x = o(x^2)$, ma $f'(x) = 2 + 6x + 3x^2\sin\frac1x - x\cos\frac1x$ e il rapporto incrementale $\frac{f'(x)-f'(0)}{x}$ contiene $-\cos\frac1x$, senza limite: $f''(0)$ non esiste.
> - d) scambia i due valori.
>
> **3. b).** $x e^{x^2} = x(1 + x^2 + \frac{x^4}{2} + o(x^4)) = x + x^3 + \frac12 x^5 + o(x^5)$, dunque $a_5 = \frac12$ e $f^{(5)}(0) = 5!\cdot\frac12 = 60$.
> - a) è il coefficiente, non la derivata (manca $5!$).
> - c) è $5!$ per un coefficiente $1$, che è quello di $x^3$.
> - d) $f$ è dispari, ma una funzione dispari ha nulle le derivate di ordine pari, non quelle di ordine dispari.
>
> **4. a).** Per unicità, $f(-x) = f(x)$ dà $a_k(-1)^k = a_k$ per ogni $k$, quindi $a_1 = a_3 = 0$ (Taylor di una funzione pari).
> - b), c), d): i coefficienti pari non sono nulli in generale ($f = 1 + x^2 + x^4$ è pari con $a_0, a_2, a_4 \neq 0$).
>
> **5. d).** $o(x^3)$ è una funzione $g$ con $g/x^3 \to 0$; moltiplicata per $x^2$ dà $x^2 g/x^5 = g/x^3 \to 0$.
> - a) $o(x^2) + o(x^3) = o(x^2)$: la somma si comporta come il termine peggiore, che qui è $o(x^2)$ (esempio $x^{5/2}$).
> - b) $o(x^2) - o(x^2)$ è ancora un $o(x^2)$, non zero: i due $o$ sono funzioni diverse (esempio $x^3 - x^4$).
> - c) l'inclusione vale al contrario: $o(x^3) \subset o(x^2)$, ma $x^{5/2}$ è $o(x^2)$ e non è $o(x^3)$.
>
> **6. b).** $(1+x)\left(1 - x + \frac{x^2}{2} - \frac{x^3}{6}\right) = 1 + 0\cdot x + \left(\frac12 - 1\right)x^2 + \left(-\frac16 + \frac12\right)x^3 + o(x^3) = 1 - \frac{x^2}{2} + \frac{x^3}{3} + o(x^3)$.
> - a) è lo sviluppo di $e^{-x}$ da solo.
> - c) segni sbagliati sugli ultimi due termini.
> - d) dimentica il prodotto $x \cdot \frac{x^2}{2}$ che contribuisce a $x^3$.
>
> **7. c).** $\cos x = 1 - \frac{x^2}{2} + \frac{x^4}{24} + o(x^4)$, quindi il numeratore è $\frac{x^4}{24} + o(x^4)$ e il limite è $\frac1{24}$.
> - a) fermarsi all'ordine $2$ lascia un resto $o(x^2)$, che non permette di concludere su $x^4$: serve lo sviluppo fino a $x^4$.
> - b) segno sbagliato. d) è il coefficiente di $x^2$ in valore assoluto.
>
> **8. b).** $\ln(1+t) = t - \frac{t^2}{2} + o(t^2)$ con $t = x^2$ dà $\ln(1+x^2) = x^2 - \frac{x^4}{2} + o(x^4)$; sottraendo $x^2$ resta $-\frac{x^4}{2} + o(x^4) \sim -\frac{x^4}{2}$.
> - a) segno. c) il termine $x^2$ si cancella. d) manca il fattore $\frac12$.
>
> **9. c).** Unicità del polinomio di Taylor con resto di Peano.
> - a) falsa: $f(x) = e^{-1/x^2}$ per $x \neq 0$, $f(0)=0$, ha tutte le derivate nulle in $0$ ma non è nulla vicino a $0$ (Taylor non è convergenza).
> - b) stessa $f$: $f - P_n = f \neq 0$. Il resto non si annulla, è solo trascurabile.
> - d) il resto è $o(x^n)$ e in generale non meglio: $f(x) = \vert x\vert^{5/2}$ è derivabile due volte in $0$ con $P_2 = 0$ e $f - P_2 = \vert x\vert^{5/2}$ è $o(x^2)$ ma non $o(x^3)$.
>
> **10. d).** Dalla formula di Taylor: $f(x) = f(0) + \frac{f''(0)}{2}x^2 + o(x^2)$, quindi $f(x) - f(0) = x^2\left(\frac{f''(0)}{2} + o(1)\right) > 0$ vicino a $0$, $x \neq 0$.
> - a) $f(x) = x^3$ ha $f'(0)=0$ e non ha estremo.
> - b) $f(x) = x + x^2$ ha $f''(0) = 2 > 0$ ma $f'(0)=1$: non è un punto stazionario.
> - c) $f(x) = x^4$ ha $f'(0)=f''(0)=0$ e un minimo, non un flesso.

## Integrale di Riemann

> [!abstract] Enunciati da sapere
> - **Definizione.** $f$ limitata su $[a,b]$ è integrabile se $\sup_P s(f,P) = \inf_P S(f,P)$ (somme inferiori e superiori). Equivalente: $\forall \varepsilon > 0\ \exists P$ con $S(f,P) - s(f,P) < \varepsilon$.
> - **Integrabile $\Rightarrow$ limitata.** Una $f$ non limitata non è integrabile secondo Riemann.
> - **Continua $\Rightarrow$ integrabile.** $f \in C([a,b])$ è integrabile. Non vale il viceversa.
> - **Monotona $\Rightarrow$ integrabile.** $f$ monotona su $[a,b]$ è integrabile, anche con infiniti salti.
> - **Limitata con un numero finito di discontinuità $\Rightarrow$ integrabile.** Cambiare il valore in un numero finito di punti non cambia integrale e integrabilità.
> - **Operazioni.** $f,g$ integrabili $\Rightarrow$ $f+g$, $cf$, $fg$, $\vert f\vert$ integrabili e $\left\vert\int f\right\vert \le \int\vert f\vert$. Non vale che $\vert f\vert$ integrabile $\Rightarrow$ $f$ integrabile.
> - **Monotonia.** $f \le g$ $\Rightarrow$ $\int f \le \int g$. L'integrale del prodotto non è il prodotto degli integrali.
> - **Additività.** $\int_a^b f = \int_a^c f + \int_c^b f$ per $c \in [a,b]$; $\int_b^a f = -\int_a^b f$.
> - **Teorema della media.** $f$ continua su $[a,b]$ $\Rightarrow$ esiste $c \in [a,b]$ con $\int_a^b f = f(c)(b-a)$.
> - **Positività.** $f \ge 0$ continua con $\int f = 0$ $\Rightarrow$ $f \equiv 0$. Senza continuità è falso.

### Domanda 11

Sia $f : [a,b] \to \mathbb{R}$. Quale affermazione è vera?

- a) se $f$ è continua, allora $f$ è integrabile
- b) se $f$ è limitata, allora $f$ è integrabile
- c) se $f$ è integrabile, allora $f$ è continua
- d) se $f$ è integrabile, allora $f$ è monotona

### Domanda 12

Sia $f : [0,1] \to \mathbb{R}$, $f(x) = \frac1x$ per $x \in (0,1]$ e $f(0) = 0$. Quale affermazione è vera?

- a) $f$ è integrabile perché ha un solo punto di discontinuità
- b) $f$ non è integrabile secondo Riemann perché non è limitata
- c) $f$ è integrabile perché è monotona su $(0,1]$
- d) $f$ è integrabile e il suo integrale vale $+\infty$

### Domanda 13

Sia $f : [a,b] \to \mathbb{R}$. Quale affermazione è vera?

- a) se $\vert f\vert$ è integrabile, allora $f$ è integrabile
- b) se $f^2$ è integrabile, allora $f$ è integrabile
- c) se $f$ è integrabile, allora $f$ ha un numero finito di punti di discontinuità
- d) se $f$ è integrabile, allora $\vert f\vert$ è integrabile e $\left\vert \int_a^b f\right\vert \le \int_a^b \vert f\vert$

### Domanda 14

Sia $f : [0,2] \to \mathbb{R}$ integrabile, con $f \ge 0$ e $\int_0^2 f(x)\,dx = 0$. Quale affermazione è vera?

- a) $f(x) = 0$ per ogni $x \in [0,2]$
- b) $f$ è continua
- c) se $f$ è anche continua, allora $f \equiv 0$
- d) esiste $x$ con $f(x) > 0$

### Domanda 15

Quanto vale $\displaystyle\int_{-1}^{1} (x^5 + 3x^2)\,dx$?

- a) $0$
- b) $2$
- c) $4$
- d) $6$

### Domanda 16

Quale affermazione sul teorema della media integrale è vera?

- a) se $f$ è continua su $[a,b]$, esiste $c \in [a,b]$ con $\int_a^b f = f(c)(b-a)$
- b) per ogni $f$ integrabile su $[a,b]$ esiste $c \in [a,b]$ con $\int_a^b f = f(c)(b-a)$
- c) se $f$ è continua, il punto $c$ è unico
- d) se $f$ è continua, si può sempre prendere $c = \frac{a+b}{2}$

### Domanda 17

Siano $f, g$ integrabili su $[0,1]$. Quale affermazione è vera?

- a) se $\int_0^1 f \le \int_0^1 g$, allora $f(x) \le g(x)$ per ogni $x$
- b) $\int_0^1 fg = \int_0^1 f \cdot \int_0^1 g$
- c) $\int_0^1 \frac{f}{g} = \frac{\int_0^1 f}{\int_0^1 g}$ (se $g \neq 0$)
- d) se $f(x) \le g(x)$ per ogni $x$, allora $\int_0^1 f \le \int_0^1 g$

### Domanda 18

Sia $f$ integrabile su $[0,2]$. Quale affermazione è vera?

- a) $\int_0^2 \vert f\vert = \left\vert \int_0^2 f\right\vert$
- b) $\int_0^2 f = \int_0^1 f + \int_1^2 f$
- c) $\int_2^0 f = \int_0^2 f$
- d) $\int_0^2 f^2 = \left(\int_0^2 f\right)^2$

### Domanda 19

Sia $f : [0,2] \to \mathbb{R}$, $f(x) = x^2$ per $x \neq 1$ e $f(1) = 5$. Allora $\int_0^2 f(x)\,dx$ vale:

- a) $\frac{23}{3}$
- b) non esiste, perché $f$ non è continua in $1$
- c) $5$
- d) $\frac83$

### Domanda 20

Sia $f : [a,b] \to \mathbb{R}$ limitata, con somme inferiori $s(f,P)$ e superiori $S(f,P)$. Quale caratterizzazione è corretta?

- a) $f$ è integrabile se e solo se $\forall \varepsilon > 0\ \exists P : S(f,P) - s(f,P) < \varepsilon$
- b) $f$ è integrabile se e solo se esiste una partizione $P$ con $S(f,P) = s(f,P)$
- c) $f$ è integrabile se e solo se $\sup_P S(f,P) = \inf_P s(f,P)$
- d) $f$ è integrabile se e solo se $\exists \varepsilon > 0\ \exists P : S(f,P) - s(f,P) < \varepsilon$

> [!example]- Correzione
> **11. a).** Teorema: continua su un intervallo chiuso e limitato $\Rightarrow$ integrabile.
> - b) la funzione di Dirichlet ($1$ sui razionali, $0$ sugli irrazionali) è limitata e non è integrabile: $s = 0$, $S = 1$ per ogni partizione.
> - c) $f = \operatorname{sgn}$ su $[-1,1]$ è integrabile e discontinua in $0$.
> - d) $f(x) = x^2$ su $[-1,1]$ è integrabile e non monotona.
>
> **12. b).** Un'integrabile è limitata (l'ipotesi del teorema sulle discontinuità finite richiede $f$ limitata): $\frac1x$ non lo è su $(0,1]$.
> - a) il teorema «finite discontinuità» vale solo per $f$ limitata.
> - c) $f$ non è monotona su $[0,1]$ (vale $0$ in $0$ e poi diventa enorme) e comunque la monotonia da sola non salva una funzione non limitata.
> - d) $+\infty$ è il valore di un integrale improprio, non di Riemann; la sezione sugli integrali generalizzati ne discute la convergenza.
>
> **13. d).** Se $f$ è integrabile, lo sono $\vert f\vert$ e vale $-\vert f\vert \le f \le \vert f\vert$, da cui la disuguaglianza.
> - a) e b) falsi con $g = 1$ sui razionali e $g = -1$ sugli irrazionali in $[0,1]$: $\vert g\vert = g^2 = 1$ è integrabile, $g$ no ($s = -1$, $S = 1$).
> - c) falsa: $f(x) = \frac1n$ su $\left(\frac{1}{n+1}, \frac1n\right]$, $f(0)=0$, è monotona (quindi integrabile) con infiniti salti nei punti $\frac1n$.
>
> **14. c).** Con $f$ continua, $f \ge 0$ e $\int f = 0$ si ha $f \equiv 0$ (se $f(x_0) > 0$ per continuità sarebbe $> \delta$ in un intorno e l'integrale positivo).
> - a) falsa: $f(1) = 1$, $f = 0$ altrove ha integrale $0$ ed è integrabile (un punto non cambia l'integrale).
> - b) la stessa $f$ non è continua.
> - d) è falsa per $f \equiv 0$, che soddisfa le ipotesi.
>
> **15. b).** $x^5$ è dispari: integrale $0$ su $[-1,1]$. $\int_{-1}^1 3x^2 = [x^3]_{-1}^1 = 2$.
> - a) tratta anche $3x^2$ come dispari. c) raddoppia due volte. d) dimentica il $\frac13$ della primitiva di $x^2$: $[3x^3]_{-1}^1 = 6$.
>
> **16. a).** Teorema della media: richiede $f$ continua; segue dai teoremi di Weierstrass e dei valori intermedi.
> - b) $f = 0$ su $[0,1)$ e $f = 1$ su $[1,2]$ è integrabile con $\int_0^2 f = 1$, ma $f(c)\cdot 2 = 1$ non ha soluzioni.
> - c) per $f$ costante ogni $c$ va bene.
> - d) per $f(x) = x^2$ su $[0,1]$ il punto è $c = \frac{1}{\sqrt3} \neq \frac12$.
>
> **17. d).** Monotonia dell'integrale: da $g - f \ge 0$ segue $\int (g-f) \ge 0$.
> - a) l'inverso non vale: $f(x) = x$ e $g = \frac12$ su $[0,1]$ hanno lo stesso integrale $\frac12$, ma $f(1) > g(1)$.
> - b) con $f = g = x$ si ha $\int x^2 = \frac13 \neq \frac14$.
> - c) con $f = 1$, $g = 1 + x$ si ha $\int \frac1{1+x} = \ln 2 \neq \frac23$.
>
> **18. b).** Additività rispetto all'intervallo.
> - a) con $f(x) = x - 1$ si ha $\int_0^2 \vert f\vert = 1$ e $\left\vert\int_0^2 f\right\vert = 0$.
> - c) scambiare gli estremi cambia il segno.
> - d) con $f(x) = x$: $\int_0^2 x^2 = \frac83$, $\left(\int_0^2 x\right)^2 = 4$.
>
> **19. d).** Modificare $f$ in un punto non cambia integrabilità né valore: $\int_0^2 x^2 = \frac83$.
> - a) somma il valore $5$ come se fosse un'area. b) il teorema sulle discontinuità finite la rende integrabile. c) è il valore nel punto.
>
> **20. a).** Criterio di integrabilità.
> - b) $S = s$ per una sola partizione accade solo per $f$ costante.
> - c) l'ordine è invertito: l'integrabilità richiede $\sup_P s = \inf_P S$.
> - d) con $\varepsilon$ grande il quantificatore è sempre soddisfatto, la condizione va chiesta per ogni $\varepsilon$.

## Funzione integrale e Teorema Fondamentale

> [!abstract] Enunciati da sapere
> - **Funzione integrale.** Se $f$ è integrabile su $[a,b]$ e $x_0 \in [a,b]$, $F(x) = \int_{x_0}^x f(t)\,dt$ è continua su $[a,b]$ (anzi lipschitziana).
> - **Teorema fondamentale del calcolo integrale (primo).** Se $f$ è continua in $x_1$ (e integrabile), $F$ è derivabile in $x_1$ e $F'(x_1) = f(x_1)$. Se $f$ è continua su $[a,b]$, $F' = f$ ovunque: $F$ è una primitiva di $f$.
> - **Conseguenza.** Ogni funzione continua su un intervallo ha primitive; se $f$ è continua, $F \in C^1$.
> - **Formula fondamentale (secondo).** $f$ continua su $[a,b]$ e $G$ primitiva di $f$ $\Rightarrow$ $\int_a^b f = G(b) - G(a)$. Richiede $f$ limitata e $G$ derivabile con $G' = f$ su tutto $[a,b]$.
> - **Derivata con estremo variabile.** $f$ continua, $g$ derivabile: $\dfrac{d}{dx}\displaystyle\int_{x_0}^{g(x)} f(t)\,dt = f(g(x))\,g'(x)$.
> - **Primitive su un intervallo.** Due primitive di $f$ sullo stesso intervallo differiscono per una costante. Su un insieme non connesso non è vero.
> - **Parità.** $f$ pari $\Rightarrow$ $\int_0^x f$ dispari; $f$ dispari $\Rightarrow$ $\int_0^x f$ pari.

### Domanda 21

Sia $f$ integrabile su $[-1,1]$ e discontinua in $0$, e $F(x) = \int_0^x f(t)\,dt$. Quale affermazione è vera per ogni $f$ di questo tipo?

- a) $F$ è continua su $[-1,1]$, ma non è detto che sia derivabile in $0$
- b) $F$ è derivabile in $0$ con $F'(0) = f(0)$
- c) $F$ è discontinua in $0$
- d) $F$ non è derivabile in $0$, mai

### Domanda 22

Sia $f$ continua su $[a,b]$ e $F(x) = \int_a^x f(t)\,dt$. Quale affermazione è vera?

- a) $F'(x) = f(x) - f(a)$ per ogni $x \in [a,b]$
- b) $F'(x) = f(x)$ per ogni $x \in [a,b]$
- c) $F(x) = f(x)(x-a)$
- d) $F$ è derivabile solo se $f$ è derivabile

### Domanda 23

Sia $F(x) = \displaystyle\int_0^{x^2} e^{-t^2}\,dt$. Allora $F'(x)$ vale:

- a) $e^{-x^4}$
- b) $2x\,e^{-x^2}$
- c) $2x\,e^{-x^4}$
- d) $-2x\,e^{-x^4}$

### Domanda 24

Sia $F(x) = \displaystyle\int_x^{2x} \cos(t^2)\,dt$. Allora $F'(x)$ vale:

- a) $2\cos(4x^2) - \cos(x^2)$
- b) $\cos(4x^2) - \cos(x^2)$
- c) $2\cos(4x^2) + \cos(x^2)$
- d) $2\cos(x^2) - \cos(4x^2)$

### Domanda 25

Quale affermazione sull'integrale $\displaystyle\int_{-1}^{1} \frac{1}{x^2}\,dx$ è vera?

- a) vale $-2$, perché $-\frac1x$ è una primitiva di $\frac1{x^2}$
- b) vale $2$, perché $\frac1{x^2}$ è pari
- c) vale $0$
- d) non è un integrale di Riemann (la funzione non è limitata) e la formula fondamentale non si applica

### Domanda 26

Sia $f : [-1,1] \to \mathbb{R}$, $f(x) = 0$ per $x \neq 0$ e $f(0) = 1$, e $F(x) = \int_0^x f(t)\,dt$. Quale affermazione è vera?

- a) $F(x) = x$
- b) $F'(0) = f(0) = 1$
- c) $F \equiv 0$, quindi $F'(0) = 0 \neq f(0)$
- d) $F$ non è derivabile in $0$

### Domanda 27

Sia $f$ continua su $\mathbb{R}$ e $F(x) = \int_0^x f(t)\,dt$. Quale affermazione è vera?

- a) se $F$ è strettamente crescente, allora $f(x) > 0$ per ogni $x$
- b) se $F$ ha un estremo relativo in un punto interno $x_0$, allora $f(x_0) = 0$
- c) se $f(x_0) = 0$, allora $F$ ha un estremo relativo in $x_0$
- d) se $f$ è limitata, allora $F$ è limitata su $\mathbb{R}$

### Domanda 28

Sia $F(x) = \displaystyle\int_0^x (t^2 - 1)e^{t^2}\,dt$. Quale affermazione è vera?

- a) $x = -1$ è un punto di minimo relativo e $x = 1$ di massimo relativo
- b) $F$ è crescente su $\mathbb{R}$
- c) $x = 0$ è un punto di minimo relativo
- d) $x = -1$ è un punto di massimo relativo e $x = 1$ di minimo relativo

### Domanda 29

Sia $f$ continua su $\mathbb{R}$ e $F(x) = \int_0^x f(t)\,dt$. Quale affermazione è vera?

- a) se $f$ è pari, allora $F$ è dispari
- b) se $f$ è pari, allora $F$ è pari
- c) se $f$ è dispari, allora $F$ è dispari
- d) se $f$ è periodica, allora $F$ è periodica

### Domanda 30

Quale affermazione è vera?

- a) su $(-\infty, 0) \cup (0, +\infty)$ due primitive di $\frac1x$ differiscono sempre per una costante
- b) ogni primitiva di una funzione continua $f$ è della forma $\int_a^x f(t)\,dt$ per qualche $a$
- c) su un intervallo due primitive della stessa funzione differiscono per una costante
- d) due primitive della stessa funzione differiscono per un fattore moltiplicativo

> [!example]- Correzione
> **21. a).** Una funzione integrale è sempre continua (lipschitziana se $f$ è limitata), ma la derivabilità in $x_1$ richiede la continuità di $f$ in $x_1$.
> - b) e d) falsi in senso opposto: con $f = \mathbf 1_{[0,1]}$ (cioè $1$ per $x \ge 0$, $0$ per $x < 0$) $F(x) = \max(x,0)$ ha derivate laterali $0$ e $1$ (non derivabile); con $f(x) = \sin\frac1x$, $f(0)=0$, si ha $F'(0)=0=f(0)$ pur con $f$ discontinua: la derivabilità può esserci o no.
> - c) $F$ è continua.
>
> **22. b).** Primo teorema fondamentale: $f$ continua $\Rightarrow$ $F' = f$ su tutto $[a,b]$ (derivate unilaterali agli estremi).
> - a) si confonde con $F(x) - F(a)$. c) è vero solo per $f$ costante. d) $F$ è derivabile per ogni $f$ continua, anche non derivabile (es. $f = \vert x\vert$).
>
> **23. c).** Regola della catena sul teorema fondamentale: $F'(x) = e^{-(x^2)^2}\cdot 2x = 2x\,e^{-x^4}$.
> - a) dimentica $g'(x) = 2x$. b) non sostituisce $t = x^2$ nell'integranda. d) segno sbagliato.
>
> **24. a).** $F(x) = G(2x) - G(x)$ con $G' = \cos(t^2)$, quindi $F' = 2\cos(4x^2) - \cos(x^2)$.
> - b) dimentica $g'(x) = 2$ per l'estremo $2x$. c) segno di $G(x)$. d) scambia i due termini.
>
> **25. d).** L'integranda non è limitata vicino a $0$, quindi $\int_{-1}^{1}\frac1{x^2}$ non esiste come integrale di Riemann, e il TFC richiede una primitiva derivabile su tutto $[a,b]$: $-\frac1x$ non è definita in $0$. Come integrale generalizzato diverge a $+\infty$.
> - a) un risultato negativo per un integranda positiva è già un segnale d'errore. b) la parità dà $2\int_0^1 \frac{1}{x^2}$, che diverge. c) vale per funzioni dispari.
>
> **26. c).** Il valore in un punto non influenza l'integrale: $F \equiv 0$ e $F'(0) = 0 \neq f(0) = 1$. Il teorema richiede $f$ continua in $0$, che qui manca.
> - a) sarebbe l'integrale di $1$. b) è la tesi del teorema, che non si applica. d) $F \equiv 0$ è derivabile.
>
> **27. b).** Se $F$ ha un estremo relativo interno in $x_0$, per Fermat $F'(x_0) = 0$, e $F' = f$ per il TFC.
> - a) $f = x^2$ dà $F = x^3/3$, strettamente crescente con $f(0) = 0$.
> - c) con $f = x^2$ e $x_0 = 0$, $F(x) = x^3/3$ non ha estremo in $0$.
> - d) con $f = 1$, $F = x$ è illimitata.
>
> **28. d).** $F'(x) = (x^2-1)e^{x^2}$ è positiva per $x < -1$, negativa in $(-1,1)$, positiva per $x > 1$: $F$ cresce, decresce, cresce, quindi massimo relativo in $-1$ e minimo relativo in $1$.
> - a) scambia massimo e minimo. b) $F'(0) = -1 < 0$. c) in $0$ la derivata è $-1$, $0$ non è stazionario.
>
> **29. a).** Se $f$ è pari, con la sostituzione $t = -s$ si ha $F(-x) = \int_0^{-x} f(t)\,dt = -\int_0^{x} f(-s)\,ds = -\int_0^x f(s)\,ds = -F(x)$.
> - b) è l'errore speculare. c) se $f$ è dispari $F$ è pari (es. $f = x$, $F = x^2/2$). d) $f = 1 + \cos x$ è periodica e $F = x + \sin x$ non lo è.
>
> **30. c).** Se $G_1' = G_2' = f$ su un intervallo, $(G_1 - G_2)' = 0$ e per Lagrange $G_1 - G_2$ è costante.
> - a) le primitive $\ln\vert x\vert$ e $\ln\vert x\vert + \mathbf 1_{x>0}$ di $\frac1x$ su $\mathbb R\setminus\{0\}$ differiscono per costanti diverse sui due intervalli.
> - b) $G(x) = e^x$ primitiva di $e^x$ non è $\int_a^x e^t\,dt = e^x - e^a$ per nessun $a$ reale.
> - d) due primitive differiscono per una costante additiva, non moltiplicativa.

## Primitive e integrazione

> [!abstract] Enunciati da sapere
> - **Primitiva.** $G$ è primitiva di $f$ su un intervallo $I$ se $G$ è derivabile e $G' = f$ su $I$. L'integrale indefinito è l'insieme $G + c$. Se $f$ è continua su un intervallo, la primitiva esiste; non tutte le funzioni integrabili hanno primitiva (una $f$ con un salto non l'ha, perché le derivate hanno la proprietà dei valori intermedi); non tutte le primitive di funzioni elementari sono elementari ($e^{-x^2}$).
> - **Sostituzione.** Se $g \in C^1([a,b])$ e $f$ è continua su $g([a,b])$: $\int_a^b f(g(x))\,g'(x)\,dx = \int_{g(a)}^{g(b)} f(t)\,dt$. Gli estremi cambiano.
> - **Parti.** Se $f, g \in C^1$: $\int f g' = fg - \int f' g$; sul definito $\int_a^b fg' = [fg]_a^b - \int_a^b f'g$.
> - **Razionali** $\frac{P}{Q}$: se $\deg P \ge \deg Q$ si divide. Fratti semplici: ogni radice reale semplice $x_i$ dà $\frac{A}{x - x_i}$; ogni radice con molteplicità $m$ dà $\frac{A_1}{x-x_i} + \dots + \frac{A_m}{(x-x_i)^m}$; ogni fattore quadratico irriducibile ($\Delta<0$) dà $\frac{Bx+C}{x^2+px+q}$.
> - **Integrali base.** $\int \frac1x = \ln\vert x\vert + c$ su ogni intervallo che non contiene $0$; $\int \frac{1}{x^2 + a^2} = \frac1a\arctan\frac xa + c$; $\int x^\alpha = \frac{x^{\alpha+1}}{\alpha+1} + c$ per $\alpha \neq -1$; $\int \tan x = -\ln\vert\cos x\vert + c$.
> - **Quadratico con $\Delta < 0$.** Si scrive il numeratore come multiplo della derivata del denominatore più una costante: la prima parte dà un logaritmo, la seconda un arcotangente.

### Domanda 31

Quale affermazione è vera?

- a) ogni funzione integrabile secondo Riemann su un intervallo ha una primitiva
- b) una funzione continua ha un'unica primitiva
- c) la primitiva di una funzione elementare è sempre elementare
- d) ogni funzione continua su un intervallo ammette una primitiva

### Domanda 32

Una primitiva di $\dfrac{3}{x^2+9}$ è:

- a) $\frac13\arctan\frac x3$
- b) $\arctan\frac x3$
- c) $3\arctan(3x)$
- d) $\ln(x^2+9)$

### Domanda 33

Sia $g \in C^1([a,b])$ e $f$ continua sull'immagine di $g$. Quale uguaglianza è corretta?

- a) $\int_a^b f(g(x))g'(x)\,dx = \int_a^b f(t)\,dt$
- b) $\int_a^b f(g(x))g'(x)\,dx = \int_{g(a)}^{g(b)} f(t)g'(t)\,dt$
- c) $\int_a^b f(g(x))g'(x)\,dx = \int_{g(a)}^{g(b)} f(t)\,dt$
- d) $\int_a^b f(g(x))g'(x)\,dx = \int_{g(a)}^{g(b)} \frac{f(t)}{g'(t)}\,dt$

### Domanda 34

Per $f,g \in C^1$ l'integrazione per parti afferma che $\int f(x)g'(x)\,dx$ è uguale a:

- a) $f(x)g(x) - \int f'(x)g(x)\,dx$
- b) $f(x)g(x) - \int f(x)g'(x)\,dx$
- c) $f'(x)g(x) - \int f(x)g'(x)\,dx$
- d) $f(x)g(x) + \int f'(x)g(x)\,dx$

### Domanda 35

Quanto vale $\displaystyle\int_1^e \ln x\,dx$?

- a) $e - 1$
- b) $0$
- c) $-1$
- d) $1$

### Domanda 36

Sia $P(x) = ax + b$ con $a \neq 0$ e $Q(x) = x^2 + px + q$ con $\Delta < 0$. Le primitive di $\dfrac{P}{Q}$ sono in generale:

- a) combinazioni di logaritmi di fattori lineari reali
- b) una combinazione del logaritmo del denominatore e di un arcotangente
- c) solo funzioni arcotangente
- d) funzioni razionali

### Domanda 37

La decomposizione in fratti semplici di $\dfrac{x+3}{(x-1)^2(x^2+1)}$ ha la forma:

- a) $\frac{A}{x-1} + \frac{B}{(x-1)^2} + \frac{Cx+D}{x^2+1}$
- b) $\frac{A}{(x-1)^2} + \frac{Cx+D}{x^2+1}$
- c) $\frac{A}{x-1} + \frac{B}{(x-1)^2} + \frac{C}{x^2+1}$
- d) $\frac{A}{x-1} + \frac{B}{x^2+1} + \frac{C}{(x^2+1)^2}$

### Domanda 38

Una primitiva di $\dfrac{x^2}{x^2+1}$ è:

- a) $\arctan x$
- b) $x - \arctan x$
- c) $x + \arctan x$
- d) $\frac12\ln(x^2+1)$

### Domanda 39

Le primitive di $\dfrac1x$ su $(-\infty, 0)$ sono:

- a) $\ln x + c$
- b) $-\ln\vert x\vert + c$
- c) $-\dfrac1{x^2} + c$
- d) $\ln\vert x\vert + c$

### Domanda 40

Le primitive di $\tan x$ su $\left(-\frac\pi2, \frac\pi2\right)$ sono:

- a) $-\ln\vert\cos x\vert + c$
- b) $\ln\vert\cos x\vert + c$
- c) $\ln\vert\sin x\vert + c$
- d) $\dfrac1{\cos^2 x} + c$

> [!example]- Correzione
> **31. d).** Teorema: $f$ continua su un intervallo ha primitive (la funzione integrale).
> - a) una funzione con un salto è integrabile e non ha primitive: una derivata non può avere discontinuità di salto (proprietà dei valori intermedi di Darboux).
> - b) se $G$ è primitiva lo è anche $G + 1$.
> - c) $e^{-x^2}$ è continua e una sua primitiva non è esprimibile con funzioni elementari.
>
> **32. b).** $\int \frac{3}{x^2+9}\,dx = 3\cdot\frac13\arctan\frac x3 = \arctan\frac x3$, perché $\int\frac{dx}{x^2+a^2} = \frac1a\arctan\frac xa$ con $a=3$; derivando $\arctan\frac x3$ si ottiene $\frac{1/3}{1+x^2/9} = \frac{3}{9+x^2}$.
> - a) dimentica il $3$ al numeratore. c) derivando si ottiene $\frac{9}{1+9x^2}$. d) è la primitiva di $\frac{2x}{x^2+9}$.
>
> **33. c).** Sostituzione $t = g(x)$, $dt = g'(x)\,dx$, con estremi cambiati.
> - a) gli estremi non cambiano. b) $g'$ è già assorbita nel differenziale. d) non si divide per $g'$.
>
> **34. a).** Regola di Leibniz $(fg)' = f'g + fg'$ integrata.
> - b) non sposta la derivata. c) manca il termine $fg$ come prodotto e il segno non torna. d) segno sbagliato.
>
> **35. d).** Per parti con $f = \ln x$, $g' = 1$: $\int\ln x = x\ln x - x$, quindi $[x\ln x - x]_1^e = (e - e) - (0 - 1) = 1$.
> - a) è il risultato di $\int_1^e 1\,dx$. b) e c): l'integranda è positiva su $[1,e]$, quindi il risultato è positivo.
>
> **36. b).** Si riscrive $ax + b = \frac a2(2x + p) + \left(b - \frac{ap}{2}\right)$: il primo pezzo dà $\frac a2\ln(x^2+px+q)$, il secondo, con $\Delta<0$, dà un arcotangente.
> - a) servono radici reali ($\Delta > 0$). c) con $a \neq 0$ resta il termine logaritmico. d) il logaritmo non è razionale.
>
> **37. a).** Radice $1$ doppia: due termini $\frac{A}{x-1} + \frac{B}{(x-1)^2}$; fattore irriducibile di grado $2$: numeratore di grado $1$, cioè $Cx+D$. Il calcolo dà $-\frac{3}{2(x-1)} + \frac{2}{(x-1)^2} + \frac{3x-1}{2(x^2+1)}$.
> - b) manca il termine in $(x-1)$ e $A \neq 0$ qui.
> - c) il fratto su $x^2+1$ richiede $Cx+D$.
> - d) $(x^2+1)^2$ non divide il denominatore.
>
> **38. b).** Si divide: $\frac{x^2}{x^2+1} = 1 - \frac{1}{x^2+1}$, quindi la primitiva è $x - \arctan x$.
> - a) e c) hanno derivata $\frac1{1+x^2}$ e $\frac{x^2+2}{1+x^2}$. d) ha derivata $\frac{x}{x^2+1}$.
>
> **39. d).** $\frac{d}{dx}\ln\vert x\vert = \frac1x$ per ogni $x\neq0$.
> - a) $\ln x$ non è definita per $x<0$. b) segno. c) è la primitiva di $\frac{2}{x^3}$.
>
> **40. a).** $\tan x = \frac{\sin x}{\cos x}$ e $\frac{d}{dx}(-\ln\vert\cos x\vert) = \frac{\sin x}{\cos x}$.
> - b) segno. c) ha derivata $\cot x$. d) $\frac1{\cos^2x}$ è la derivata di $\tan x$, non una sua primitiva.

## Integrali generalizzati

> [!abstract] Enunciati da sapere
> - **Definizione.** Per $f$ continua su $[a, +\infty)$: $\int_a^{+\infty} f = \lim_{R\to+\infty}\int_a^R f$. Si dice convergente se il limite è finito, divergente se è $\pm\infty$, indeterminato se non esiste. Lo stesso per $f$ continua su $[a,b)$ non limitata in $b$. Con una singolarità interna $c$ si spezza in $c$ e **entrambi** i pezzi devono convergere.
> - **Confronto.** $0 \le f \le g$ su $[a,b)$: se $\int g$ converge allora $\int f$ converge; se $\int f$ diverge allora $\int g$ diverge.
> - **Confronto asintotico.** $f,g \ge 0$ (segno costante) con $f \sim g$ (o $f/g \to \ell \in (0,+\infty)$) $\Rightarrow$ $\int f$ e $\int g$ hanno lo stesso carattere. Senza segno costante è falso.
> - **Assoluta convergenza.** $\int\vert f\vert$ converge $\Rightarrow$ $\int f$ converge. Il viceversa è falso ($\sin x/x$ su $[1,+\infty)$).
> - **Potenze.** $\int_1^{+\infty}\frac{dx}{x^\alpha}$ converge $\iff \alpha > 1$; $\int_0^1\frac{dx}{x^\alpha}$ converge $\iff \alpha < 1$.
> - **Condizione necessaria** non esiste: $\int_a^{+\infty} f$ convergente non implica $f \to 0$ né $f$ limitata (picchi sempre più alti e sottili). Se $f \ge 0$ e $\lim f = \ell > 0$ l'integrale diverge.

### Domanda 41

Quali affermazioni sulle potenze sono corrette?

- a) $\int_0^1 \frac1{x^\alpha}dx$ e $\int_1^{+\infty}\frac1{x^\alpha}dx$ convergono entrambi se e solo se $\alpha > 1$
- b) $\int_0^1 \frac1{x^\alpha}dx$ e $\int_1^{+\infty}\frac1{x^\alpha}dx$ convergono entrambi se e solo se $\alpha < 1$
- c) $\int_0^1 \frac1{x^\alpha}dx$ converge se e solo se $\alpha < 1$, e $\int_1^{+\infty}\frac1{x^\alpha}dx$ converge se e solo se $\alpha > 1$
- d) $\int_0^1 \frac1{x^\alpha}dx$ converge se e solo se $\alpha > 1$, e $\int_1^{+\infty}\frac1{x^\alpha}dx$ converge se e solo se $\alpha < 1$

### Domanda 42

Sia $f$ continua su $[1,+\infty)$ con $\int_1^{+\infty} f(x)\,dx$ convergente. Quale affermazione è vera?

- a) $f(x) \to 0$ per $x \to +\infty$
- b) esiste finito $\lim_{R\to+\infty}\int_1^R f(x)\,dx$
- c) $\int_1^{+\infty}\vert f(x)\vert\,dx$ converge
- d) $f$ è limitata

### Domanda 43

Sia $f$ continua su $[1,+\infty)$. Quale affermazione è vera?

- a) se $\int_1^{+\infty}\vert f\vert$ converge, allora $\int_1^{+\infty} f$ converge
- b) se $\int_1^{+\infty} f$ converge, allora $\int_1^{+\infty}\vert f\vert$ converge
- c) se $\int_1^{+\infty} f^2$ converge, allora $\int_1^{+\infty}\vert f\vert$ converge
- d) se $\int_1^{+\infty}\vert f\vert$ diverge, allora $\int_1^{+\infty} f$ diverge

### Domanda 44

Siano $f,g$ continue su $[1,+\infty)$ con $\vert f(x)\vert \le g(x)$ per ogni $x$. Quale affermazione è vera?

- a) se $\int_1^{+\infty} f$ converge, allora $\int_1^{+\infty} g$ converge
- b) se $\int_1^{+\infty} g$ diverge, allora $\int_1^{+\infty} f$ diverge
- c) se $\int_1^{+\infty}\vert f\vert$ converge, allora $\int_1^{+\infty} g$ converge
- d) se $\int_1^{+\infty} g$ converge, allora $\int_1^{+\infty} f$ converge

### Domanda 45

Quale affermazione sul confronto asintotico è vera?

- a) se $f \sim g$ per $x\to+\infty$, allora $\int_1^{+\infty} f$ e $\int_1^{+\infty} g$ hanno lo stesso carattere, qualunque sia il segno
- b) se $f, g > 0$ e $f \sim g$ per $x \to +\infty$, allora $\int_1^{+\infty} f$ e $\int_1^{+\infty} g$ hanno lo stesso carattere
- c) se $f \le g$ definitivamente, allora $\int f$ e $\int g$ hanno lo stesso carattere
- d) se $f, g > 0$ e $f = o(g)$, allora $\int f$ e $\int g$ hanno lo stesso carattere

### Domanda 46

Per quali $\alpha \in \mathbb{R}$ converge $\displaystyle\int_0^{+\infty}\frac{dx}{x^\alpha(1+x)}$?

- a) $0 < \alpha < 1$
- b) $\alpha > 1$
- c) $\alpha < 1$
- d) $\alpha > 0$

### Domanda 47

Quanto vale $\displaystyle\int_0^{+\infty} x\,e^{-x^2}\,dx$?

- a) $\frac14$
- b) $1$
- c) diverge
- d) $\frac12$

### Domanda 48

Quale affermazione su $\displaystyle\int_{-1}^{1}\frac{1}{x}\,dx$ è vera?

- a) vale $0$, perché $\frac1x$ è dispari
- b) non converge, perché $\int_{-1}^{0}\frac1x$ e $\int_0^1\frac1x$ divergono entrambi
- c) diverge a $+\infty$
- d) vale $2$

### Domanda 49

Sia $f > 0$ continua su $(0,+\infty)$ con $f(x) \sim \dfrac{1}{x^{3/2}}$ per $x \to 0^+$ e per $x \to +\infty$. Quale affermazione è vera per $\int_0^{+\infty} f$?

- a) diverge, perché in $0$ vale $\alpha = \frac32 \ge 1$
- b) converge, perché a $+\infty$ vale $\alpha = \frac32 > 1$
- c) diverge, perché a $+\infty$ vale $\alpha = \frac32 \le 1$
- d) il carattere dipende da come è fatta $f$ lontano dagli estremi

### Domanda 50

Quanto vale $\displaystyle\int_0^1 \ln x\,dx$?

- a) $-\infty$
- b) $0$
- c) $-1$
- d) $1$

> [!example]- Correzione
> **41. c).** Vicino a $0$ l'esponente $\alpha$ deve essere minore di $1$ perché $x^{-\alpha}$ sia integrabile ($\int_0^1 x^{-\alpha} = \frac{1}{1-\alpha}$ per $\alpha<1$); all'infinito serve $\alpha > 1$ ($\int_1^{+\infty} x^{-\alpha} = \frac{1}{\alpha-1}$).
> - a) e b) confondono i due estremi: nessun $\alpha$ fa convergere entrambi.
> - d) è l'inversione.
>
> **42. b).** È la definizione di convergenza.
> - a) e d) falsi: una $f$ che vale $n$ nei punti interi, con picchi triangolari di base $\frac1{n^3}$, ha area $\frac{1}{2n^2}$ per picco: l'integrale converge, ma $f$ non tende a $0$ e non è limitata.
> - c) $\frac{\sin x}{x}$ converge (non assolutamente) su $[1,+\infty)$ ma $\int\frac{\vert\sin x\vert}{x}$ diverge.
>
> **43. a).** Criterio di assoluta convergenza: $0 \le f + \vert f\vert \le 2\vert f\vert$ e il confronto danno la convergenza di $\int(f+\vert f\vert)$, poi si sottrae $\int\vert f\vert$.
> - b) e d) falsi con $\frac{\sin x}{x}$, come sopra.
> - c) $f = \frac1x$: $\int f^2$ converge e $\int f$ diverge.
>
> **44. d).** Da $\vert f\vert \le g$ e $\int g$ convergente segue che $\int\vert f\vert$ converge (confronto), quindi $\int f$ converge (assoluta convergenza).
> - a), b), c): con $f \equiv 0$ e $g = \frac1x$ le ipotesi valgono, $\int f = 0$ converge, $\int g$ diverge: la convergenza del più piccolo non dice nulla sul più grande.
>
> **45. b).** Il confronto asintotico richiede segno costante.
> - a) falso: $f(x) = \frac{\sin x}{\sqrt x}$ e $g(x) = \frac{\sin x}{\sqrt x} + \frac{\sin^2x}{x}$ hanno $g/f \to 1$; $\int f$ converge (Dirichlet), $\int g$ diverge perché $\int\frac{\sin^2 x}{x}$ diverge.
> - c) $f = 0$, $g = \frac1x$.
> - d) $f = \frac1{x^2} = o\!\left(\frac1x\right)$: converge uno e diverge l'altro.
>
> **46. a).** In $0$ l'integranda è $\sim x^{-\alpha}$: converge se $\alpha < 1$. A $+\infty$ è $\sim x^{-\alpha-1}$: converge se $\alpha + 1 > 1$, cioè $\alpha > 0$. Servono entrambe. Con $\alpha = \frac12$ il valore è $\pi$.
> - b) e c) tengono una sola delle due condizioni. d) manca la condizione in $0$.
>
> **47. d).** Primitiva $-\frac12 e^{-x^2}$: $\left[-\frac12e^{-x^2}\right]_0^{+\infty} = 0 + \frac12 = \frac12$.
> - a) e b) sbagliano il fattore. c) $e^{-x^2}$ decade più veloce di ogni potenza.
>
> **48. b).** Singolarità interna: si spezza in $0$ e ciascun pezzo deve convergere: $\int_0^1\frac1x = +\infty$, $\int_{-1}^0\frac1x = -\infty$. La somma $\infty - \infty$ non ha senso; il valore principale $0$ non è l'integrale.
> - a) usa la parità, che vale solo se i pezzi esistono. c) i due pezzi hanno segni opposti. d) non ha riscontro.
>
> **49. a).** Un integrale improprio con due estremi singolari converge solo se convergono entrambi i pezzi: in $0$ con $\alpha = \frac32 \ge 1$ diverge.
> - b) e c) guardano un estremo solo; c) inoltre sbaglia il verso: a $+\infty$ converge per $\alpha > 1$.
> - d) il confronto asintotico basta, perché la funzione è continua e positiva nel mezzo.
>
> **50. c).** Per parti $\int\ln x = x\ln x - x$; in $0^+$ $x\ln x \to 0$, quindi $[x\ln x - x]_0^1 = -1 - 0 = -1$.
> - a) il logaritmo diverge in $0$ ma è integrabile ($\ln x = o(x^{-\varepsilon})$ per ogni $\varepsilon$). b) l'integranda è negativa. d) segno.

## Serie numeriche

> [!abstract] Enunciati da sapere
> - **Definizione.** $\sum a_n$ converge se le somme parziali $S_N = \sum_{n\le N} a_n$ hanno limite finito.
> - **Condizione necessaria.** $\sum a_n$ converge $\Rightarrow$ $a_n \to 0$. Non è sufficiente ($\sum\frac1n$). Se $a_n \not\to 0$ la serie non converge, ma può essere indeterminata e non divergere a $\pm\infty$ ($a_n = (-1)^n$).
> - **Geometrica.** $\sum_{n\ge0}q^n$ converge $\iff \vert q\vert < 1$, con somma $\frac{1}{1-q}$; $\sum_{n\ge k}q^n = \frac{q^k}{1-q}$.
> - **Armonica generalizzata.** $\sum\frac1{n^\alpha}$ converge $\iff \alpha > 1$.
> - **Confronto.** $0 \le a_n \le b_n$ definitivamente: $\sum b_n$ converge $\Rightarrow$ $\sum a_n$ converge; $\sum a_n$ diverge $\Rightarrow$ $\sum b_n$ diverge.
> - **Confronto asintotico.** $a_n, b_n > 0$ e $\frac{a_n}{b_n} \to \ell \in (0,+\infty)$ $\Rightarrow$ stesso carattere.
> - **Rapporto.** $a_n > 0$, $\frac{a_{n+1}}{a_n} \to \ell$: $\ell<1$ converge, $\ell>1$ diverge, $\ell=1$ non decide.
> - **Radice.** $a_n \ge 0$, $\sqrt[n]{a_n} \to \ell$: stesse tre conclusioni.
> - **Leibnitz.** $a_n = (-1)^n b_n$ con $b_n \ge 0$ decrescente (almeno definitivamente) e $b_n \to 0$ $\Rightarrow$ la serie converge.
> - **Assoluta convergenza.** $\sum\vert a_n\vert$ converge $\Rightarrow$ $\sum a_n$ converge. Non vale il viceversa.

### Domanda 51

Sia $(a_n)$ una successione reale. Quale affermazione è vera?

- a) se $a_n \to 0$, allora $\sum a_n$ converge
- b) se $\sum a_n$ converge, allora $a_n \to 0$
- c) se $\sum a_n$ converge, allora $\sum a_n^2$ converge
- d) se $a_n \not\to 0$, allora $\sum a_n$ diverge a $+\infty$ o a $-\infty$

### Domanda 52

La somma della serie $\displaystyle\sum_{n=1}^{\infty}\frac{5\cdot 2^n}{7^{n+1}}$ è:

- a) $1$
- b) $\frac57$
- c) $\frac25$
- d) $\frac27$

### Domanda 53

Quale delle seguenti serie converge?

- a) $\displaystyle\sum_{n\ge1}\frac1{\sqrt n}$
- b) $\displaystyle\sum_{n\ge1}\frac1{n^{1+1/n}}$
- c) $\displaystyle\sum_{n\ge1}\frac{n+1}{n^3+2}$
- d) $\displaystyle\sum_{n\ge1}\frac{n}{n^2+n+1}$

### Domanda 54

Quale affermazione sul criterio del confronto è vera?

- a) se $0 \le a_n \le b_n$ e $\sum b_n$ converge, allora $\sum a_n$ converge
- b) se $a_n \le b_n$ e $\sum b_n$ converge, allora $\sum a_n$ converge
- c) se $0 \le a_n \le b_n$ e $\sum a_n$ converge, allora $\sum b_n$ converge
- d) se $0 \le a_n \le b_n$ e $\sum b_n$ diverge, allora $\sum a_n$ diverge

### Domanda 55

Quale affermazione sul confronto asintotico è vera?

- a) se $a_n \sim b_n$, allora $\sum a_n$ e $\sum b_n$ hanno lo stesso carattere, qualunque sia il segno
- b) se $a_n, b_n > 0$ e $\frac{a_n}{b_n} \to 0$, allora $\sum a_n$ e $\sum b_n$ hanno lo stesso carattere
- c) se $a_n, b_n > 0$ e $\frac{a_n}{b_n} \to \ell \in (0,+\infty)$, allora $\sum a_n$ e $\sum b_n$ hanno lo stesso carattere
- d) se $a_n, b_n > 0$, $\frac{a_n}{b_n} \to +\infty$ e $\sum b_n$ converge, allora $\sum a_n$ converge

### Domanda 56

Sia $a_n > 0$ con $\displaystyle\lim_{n\to\infty}\frac{a_{n+1}}{a_n} = 1$. Quale affermazione è vera?

- a) $\sum a_n$ converge
- b) $\sum a_n$ diverge
- c) $\sum a_n$ converge se e solo se $(a_n)$ è decrescente
- d) il criterio del rapporto non permette di concludere

### Domanda 57

La serie $\displaystyle\sum_{n\ge1}\frac{3^n\,n!}{n^n}$:

- a) diverge, perché il rapporto $\frac{a_{n+1}}{a_n}$ tende a $\frac3e > 1$
- b) converge, perché il rapporto $\frac{a_{n+1}}{a_n}$ tende a $\frac3e < 1$
- c) converge, perché il rapporto $\frac{a_{n+1}}{a_n}$ tende a $\frac1e$
- d) ha rapporto $\frac{a_{n+1}}{a_n} \to 1$, quindi il criterio non decide

### Domanda 58

La serie $\displaystyle\sum_{n\ge1}\frac{(1+\frac1n)^{n^2}}{3^n}$:

- a) diverge, perché $(1+\frac1n)^{n^2} \to +\infty$
- b) diverge, perché $\sqrt[n]{a_n} \to e > 1$
- c) converge, perché $\sqrt[n]{a_n} \to \frac e3 < 1$
- d) ha $\sqrt[n]{a_n} \to 1$, quindi il criterio non decide

### Domanda 59

Sia $b_n > 0$ con $b_n \to 0$. Quale affermazione sulla serie $\sum (-1)^n b_n$ è vera?

- a) converge sempre
- b) converge se $(b_n)$ è decrescente almeno definitivamente
- c) converge sempre assolutamente
- d) converge se e solo se $\sum b_n$ converge

### Domanda 60

Sia $(a_n)$ una successione reale. Quale affermazione è vera?

- a) se $\sum\vert a_n\vert$ converge, allora $\sum a_n$ converge
- b) se $\sum a_n$ converge, allora $\sum\vert a_n\vert$ converge
- c) se $\sum a_n$ converge, allora $\sum a_n^2$ converge
- d) se $\sum\vert a_n\vert$ diverge, allora $\sum a_n$ diverge

> [!example]- Correzione
> **51. b).** Condizione necessaria: $a_n = S_n - S_{n-1} \to L - L = 0$.
> - a) $\sum\frac1n$ diverge pur con $\frac1n \to 0$.
> - c) $a_n = \frac{(-1)^n}{\sqrt n}$ converge (Leibnitz), $a_n^2 = \frac1n$ no.
> - d) $a_n = (-1)^n$ non tende a $0$ e la serie è indeterminata ($S_N$ oscilla tra $-1$ e $0$), non diverge a $\pm\infty$.
>
> **52. d).** $\sum_{n\ge1}\frac{5\cdot2^n}{7^{n+1}} = \frac57\sum_{n\ge1}\left(\frac27\right)^n = \frac57\cdot\frac{2/7}{1-2/7} = \frac57\cdot\frac25 = \frac27$.
> - a) è la somma partendo da $n=0$: $\frac57\cdot\frac{1}{1-2/7} = 1$. b) tratta $\frac57$ come somma. c) è $\sum_{n\ge1}(\frac27)^n$ senza il fattore $\frac57$.
>
> **53. c).** Confronto asintotico: $\frac{n+1}{n^3+2} \sim \frac1{n^2}$, armonica generalizzata con $\alpha=2>1$.
> - a) $\alpha = \frac12 \le 1$. b) $n^{1/n} \to 1$, quindi $\frac{1}{n^{1+1/n}} \sim \frac1n$: diverge. d) $\sim\frac1n$.
>
> **54. a).** Il confronto richiede $a_n \ge 0$ e verso giusto.
> - b) senza $a_n \ge 0$: $a_n = -1$, $b_n = 0$ ha $\sum b_n$ convergente e $\sum a_n$ divergente.
> - c) $a_n = \frac1{n^2}$, $b_n = \frac1n$.
> - d) $a_n = 0$, $b_n = 1$.
>
> **55. c).** È il confronto asintotico con le ipotesi complete.
> - a) $a_n = \frac{(-1)^n}{\sqrt n}$ e $b_n = \frac{(-1)^n}{\sqrt n} + \frac1n$ hanno $\frac{a_n}{b_n} \to 1$; $\sum a_n$ converge (Leibnitz) e $\sum b_n$ diverge (convergente più armonica).
> - b) $a_n = \frac1{n^2}$, $b_n = \frac1n$.
> - d) $a_n = \frac1n$, $b_n = \frac1{n^2}$: $\frac{a_n}{b_n} = n \to +\infty$.
>
> **56. d).** Con $\ell = 1$ il criterio non decide: $\frac1n$ e $\frac1{n^2}$ hanno entrambe rapporto $\to 1$, una diverge e l'altra converge.
> - a) e b) sono contraddette da quegli esempi.
> - c) $a_n = \frac1{n^2}$ è decrescente e converge, $a_n = \frac1n$ è decrescente e diverge: la monotonia non decide.
>
> **57. a).** $\frac{a_{n+1}}{a_n} = 3\frac{(n+1)\,n^n}{(n+1)^{n+1}} = 3\left(\frac{n}{n+1}\right)^n \to \frac3e \approx 1{,}104 > 1$, quindi diverge.
> - b) $e \approx 2{,}718 < 3$, quindi $\frac3e > 1$. c) dimentica il $3$. d) il limite non è $1$.
>
> **58. c).** $\sqrt[n]{a_n} = \frac{(1+1/n)^n}{3} \to \frac e3 \approx 0{,}906 < 1$, quindi converge per il criterio della radice.
> - a) il numeratore cresce ma il denominatore $3^n$ lo schiaccia: $a_n \to 0$. b) dimentica il $3$. d) il limite è $\frac e3$.
>
> **59. b).** Criterio di Leibnitz: servono $b_n \ge 0$, $b_n \to 0$ e $b_n$ decrescente.
> - a) falso senza monotonia: $a_{2k} = \frac1k$, $a_{2k+1} = -\frac1{k^2}$ (tende a $0$ in modulo, segni alterni) ha somme parziali $\sum\left(\frac1k - \frac1{k^2}\right)$ divergenti.
> - c) e d) $\sum\frac{(-1)^n}{n}$ converge (Leibnitz) ma non assolutamente, e $\sum\frac1n$ diverge.
>
> **60. a).** Criterio di assoluta convergenza.
> - b) e d) $a_n = \frac{(-1)^n}{n}$.
> - c) $a_n = \frac{(-1)^n}{\sqrt n}$.

## Equazioni differenziali

> [!abstract] Enunciati da sapere
> - **Lineare del primo ordine** $y' + a(t)y = b(t)$, con $a,b$ continue su un intervallo $I$: se $A$ è primitiva di $a$, la soluzione generale è $y(t) = e^{-A(t)}\left(\int e^{A(t)}b(t)\,dt + c\right)$, un parametro libero $c$. Il problema di Cauchy $y(t_0)=y_0$ ha **un'unica** soluzione, definita su tutto $I$.
> - **Struttura.** Soluzione generale = soluzione particolare + soluzione generale dell'omogenea. La differenza di due soluzioni risolve l'omogenea; la somma di due soluzioni di una non omogenea non è soluzione.
> - **Esistenza e unicità (Cauchy).** Per $y' = f(t,y)$ con $f$ e $\partial_y f$ continue, esiste un'unica soluzione locale per ogni dato iniziale. Senza la regolarità in $y$ l'unicità può cadere; per equazioni non lineari la soluzione può essere definita solo localmente ($y' = y^2$).
> - **Secondo ordine a coefficienti costanti** $y'' + ay' + by = 0$, equazione caratteristica $\lambda^2 + a\lambda + b = 0$: $\Delta>0$: $c_1e^{\lambda_1t} + c_2e^{\lambda_2t}$; $\Delta=0$: $(c_1 + c_2t)e^{\lambda t}$; $\Delta<0$, $\lambda = \alpha\pm i\beta$: $e^{\alpha t}(c_1\cos\beta t + c_2\sin\beta t)$. L'insieme delle soluzioni ha dimensione $2$; il Cauchy richiede $y(t_0)$ e $y'(t_0)$.
> - **Soluzione particolare di** $y'' + ay' + by = P_m(t)e^{\mu t}$: $y_p = t^k Q_m(t)e^{\mu t}$ con $Q_m$ di grado $m$ (tutti i coefficienti incogniti) e $k$ la molteplicità di $\mu$ come radice dell'equazione caratteristica ($k=0$ se non lo è). Per $e^{\alpha t}\cos\beta t$ o $e^{\alpha t}\sin\beta t$: $y_p = t^k e^{\alpha t}(A\cos\beta t + B\sin\beta t)$, con $k=1$ se $\alpha \pm i\beta$ sono radici (risonanza).

### Domanda 61

Le soluzioni di $y' + 2y = e^t$ sono:

- a) $y = \frac13e^t + c\,e^{2t}$
- b) $y = e^t + c\,e^{-2t}$
- c) $y = \frac12e^t + c\,e^{-2t}$
- d) $y = \frac13e^t + c\,e^{-2t}$

### Domanda 62

Sia $y' + a(t)y = b(t)$ con $a,b$ continue e $b \not\equiv 0$. Quale affermazione è vera?

- a) la somma di due soluzioni è ancora una soluzione
- b) la differenza di due soluzioni risolve l'equazione omogenea $y' + a(t)y = 0$
- c) l'equazione ha una sola soluzione
- d) tutte le soluzioni si ottengono moltiplicando una di esse per una costante

### Domanda 63

Si consideri il problema $y' = 3y^{2/3}$, $y(0) = 0$. Quale affermazione è vera?

- a) $y \equiv 0$ e $y(t) = t^3$ sono soluzioni distinte: il teorema di unicità non si applica perché $f(y) = 3y^{2/3}$ non è derivabile in $y=0$
- b) $y \equiv 0$ è l'unica soluzione
- c) il problema non ha soluzioni
- d) $y = t^3$ è l'unica soluzione

### Domanda 64

Quale affermazione è vera?

- a) il problema $y' = y^2$, $y(0) = 1$ ha una soluzione definita su tutto $\mathbb{R}$
- b) il problema $y' = y^2$, $y(0) = 1$ ha infinite soluzioni
- c) il problema di Cauchy per $y' + a(t)y = b(t)$ con $a,b$ continue su un intervallo $I$ ha un'unica soluzione definita su tutto $I$
- d) le soluzioni di un'equazione lineare del primo ordine sono sempre definite solo localmente

### Domanda 65

Le soluzioni di $y'' - 2y' + 5y = 0$ sono:

- a) $e^{2t}(c_1\cos t + c_2\sin t)$
- b) $e^{t}(c_1\cos2t + c_2\sin2t)$
- c) $e^{-t}(c_1\cos2t + c_2\sin2t)$
- d) $c_1e^{t} + c_2e^{5t}$

### Domanda 66

Per l'equazione $y'' - 6y' + 9y = 0$, quale coppia è una base dello spazio delle soluzioni?

- a) $e^{3t}$ e $e^{-3t}$
- b) $e^{3t}$ e $3e^{3t}$
- c) $e^{3t}$ e $t\,e^{3t}$
- d) $e^{3t}$ e $e^{9t}$

### Domanda 67

Per $y'' + 4y = \sin 2t$ una soluzione particolare ha la forma:

- a) $A\sin 2t$
- b) $A\sin 2t + B\cos 2t$
- c) $t^2(A\sin 2t + B\cos 2t)$
- d) $t(A\sin 2t + B\cos 2t)$

### Domanda 68

Per $y'' - 3y' + 2y = t\,e^{t}$ una soluzione particolare ha la forma:

- a) $(At + B)e^{t}$
- b) $t(At + B)e^{t}$
- c) $t^2(At + B)e^{t}$
- d) $A\,t\,e^{t}$

### Domanda 69

Sia $y$ la soluzione di $y'' = 9y$ con $y(0) = 1$ e $y'(0) = 3$. Allora $y\!\left(\frac13\right)$ vale:

- a) $e$
- b) $\frac{e + e^{-1}}{2}$
- c) $e^{-1}$
- d) $e^2$

### Domanda 70

Sia $y'' + ay' + by = 0$ con $a,b$ costanti. Quale affermazione è vera?

- a) lo spazio delle soluzioni ha dimensione $2$ e il problema di Cauchy con $y(t_0)$ e $y'(t_0)$ assegnati ha una sola soluzione
- b) basta assegnare $y(t_0)$ per avere una sola soluzione
- c) se $\Delta < 0$ tutte le soluzioni sono limitate su $[0,+\infty)$
- d) se $\Delta > 0$ ogni soluzione non nulla ha infiniti zeri

> [!example]- Correzione
> **61. d).** Omogenea $y_o = c\,e^{-2t}$. Particolare $y_p = Ae^t$: $A + 2A = 1$, $A = \frac13$.
> - a) esponente di segno sbagliato nell'omogenea. b) $y_p = e^t$ non risolve ($y' + 2y = 3e^t$). c) $A = \frac12$ viene dal trattare $y' + y$.
>
> **62. b).** Se $y_1, y_2$ risolvono $y' + ay = b$, allora $(y_1 - y_2)' + a(y_1-y_2) = b - b = 0$.
> - a) la somma dà $2b$, non $b$. c) le soluzioni sono infinite, una per ogni costante. d) è vero per l'omogenea, ma la non omogenea ha $y_p$ non nulla.
>
> **63. a).** $y = t^3$: $y' = 3t^2 = 3(t^3)^{2/3}$ e $y(0) = 0$; anche $y \equiv 0$ lo risolve. La derivata di $f(y) = 3y^{2/3}$ è $2y^{-1/3}$, non continua in $0$: manca l'ipotesi del teorema di unicità. Sono soluzioni anche $y = (t-c)^3$ per $t\ge c$ e $0$ prima.
> - b) e d) sono ciascuna falsa a causa dell'altra soluzione. c) esistono soluzioni (basta $f$ continua).
>
> **64. c).** Per le lineari con coefficienti continui su $I$ la formula esplicita è definita su tutto $I$.
> - a) $y = \frac{1}{1-t}$ risolve il problema ed esplode in $t = 1$: la soluzione massimale è su $(-\infty, 1)$.
> - b) $f(y) = y^2$ è regolare, quindi la soluzione è unica.
> - d) vale per le non lineari, non per le lineari.
>
> **65. b).** $\lambda^2 - 2\lambda + 5 = 0$ ha $\lambda = 1 \pm 2i$, quindi $e^t(c_1\cos2t + c_2\sin2t)$.
> - a) e c) scambiano parte reale e immaginaria o il segno. d) sarebbe vera con radici reali $1$ e $5$, ma $\Delta = 4 - 20 < 0$.
>
> **66. c).** $\lambda^2 - 6\lambda + 9 = (\lambda-3)^2$: radice doppia, soluzioni $e^{3t}$ e $t\,e^{3t}$.
> - a) $e^{-3t}$ non è soluzione. b) $3e^{3t}$ è multiplo di $e^{3t}$: non indipendenti, non generano. d) $e^{9t}$ non è soluzione.
>
> **67. d).** $\mu = 2i$ è radice di $\lambda^2 + 4 = 0$ con molteplicità $1$: risonanza, $k = 1$. Si ottiene $y_p = -\frac14 t\cos 2t$.
> - a) e b) risolvono l'omogenea, quindi non possono dare $\sin2t$ a destra. c) $k=2$ è troppo alto.
>
> **68. b).** $\mu = 1$ è radice semplice di $\lambda^2 - 3\lambda + 2 = (\lambda-1)(\lambda-2)$ e il termine noto è $t\cdot e^t$ (grado $1$): $y_p = t(At+B)e^t$. Una soluzione è $-(\frac{t^2}{2} + t)e^t$.
> - a) $k=0$ ignora la radice. c) $k = 2$ è troppo alto. d) il polinomio ha grado $1$ e va completo ($At+B$).
>
> **69. a).** $\lambda = \pm3$: $y = c_1e^{3t} + c_2e^{-3t}$; $y(0) = c_1 + c_2 = 1$ e $y'(0) = 3c_1 - 3c_2 = 3$ danno $c_1 = 1$, $c_2 = 0$, cioè $y = e^{3t}$ e $y(\frac13) = e$.
> - b) ignora $y'(0)$ ($y = \cosh3t$). c) segno. d) è $y(\frac23)$.
>
> **70. a).** Spazio di dimensione $2$, due condizioni iniziali per l'unicità.
> - b) con $y(0)=0$ restano infinite soluzioni (un parametro libero).
> - c) con $a<0$ la parte reale $\alpha = -\frac a2$ è positiva e le soluzioni crescono.
> - d) con $\Delta>0$ ogni soluzione è $c_1e^{\lambda_1t} + c_2e^{\lambda_2t}$, che ha al più uno zero.

## Errori tipici sugli enunciati

Gli otto scambi che costano più crocette, ognuno con il controesempio da avere in testa.

1. **Continua e integrabile.** «Integrabile $\Rightarrow$ continua» è falso: $\operatorname{sgn}$ su $[-1,1]$ è integrabile e discontinua. Vale «continua $\Rightarrow$ integrabile» e «monotona $\Rightarrow$ integrabile».
2. **Modulo e funzione.** «$\vert f\vert$ integrabile $\Rightarrow$ $f$ integrabile» è falso: $1$ sui razionali e $-1$ sugli irrazionali. Vale il verso opposto.
3. **Derivata della funzione integrale.** «$F' = f$» richiede $f$ continua nel punto: con $f = 0$ tranne $f(0)=1$ si ha $F \equiv 0$ e $F'(0) = 0 \neq f(0)$. $F$ è sempre continua, non sempre derivabile.
4. **Termine generale e serie.** «$a_n \to 0 \Rightarrow \sum a_n$ converge» è falso: $\sum\frac1n$. Vale «$\sum a_n$ converge $\Rightarrow$ $a_n\to0$», e «$a_n \not\to 0$» non significa divergenza: $(-1)^n$ è indeterminata.
5. **Confronto asintotico senza segno.** $a_n \sim b_n$ dà lo stesso carattere solo con segno costante: $\frac{(-1)^n}{\sqrt n}$ converge e $\frac{(-1)^n}{\sqrt n} + \frac1n$ diverge, pur con rapporto $\to 1$. Lo stesso vale per gli integrali con $\frac{\sin x}{\sqrt x}$.
6. **Semplice e assoluta convergenza.** «Converge $\Rightarrow$ converge assolutamente» è falso: $\sum\frac{(-1)^n}{n}$ e $\int_1^{+\infty}\frac{\sin x}{x}dx$. Vale «assolutamente $\Rightarrow$ semplicemente». E un integrale generalizzato convergente non implica $f \to 0$ né $f$ limitata.
7. **Taylor e derivate.** Lo sviluppo $f = P + o(x^n)$ non dà $f^{(n)}(0)$: $1 + 2x + 3x^2 + x^3\sin\frac1x$ non ha derivata seconda in $0$. E $f''(0) > 0$ da sola non dà minimo: serve $f'(0)=0$ (si veda $f = x + x^2$). Il polinomio di Taylor non è la funzione: $e^{-1/x^2}$ ha polinomio nullo.
8. **Cauchy e unicità.** La soluzione unica richiede $f$ regolare in $y$: $y' = 3y^{2/3}$, $y(0)=0$ ha $y\equiv0$ e $y=t^3$. E per equazioni non lineari non c'è soluzione globale: $y' = y^2$, $y(0)=1$ ha soluzione $\frac1{1-t}$ solo su $(-\infty,1)$. Solo le lineari con coefficienti continui hanno soluzione su tutto l'intervallo.
