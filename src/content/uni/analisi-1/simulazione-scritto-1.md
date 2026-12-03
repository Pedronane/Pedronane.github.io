---
title: Simulazione scritto 1
materia: analisi-1
materiaNome: Analisi Matematica 1
materiaBreve: Analisi 1
cfu: 12
hub: false
tipo: simulazione
stato: completa
data: 2026-12-03
lezioni: []
ordine: 999
durata: 150
---

[Analisi Matematica 1](/uni/analisi-1/)


Prima simulazione dello scritto integrale di [Analisi Matematica 1](/uni/analisi-1/). Ha la forma della prova vera: 8 crocette e 4 esercizi da 5 punti, totale 32. Le crocette sono quasi tutte del tipo «quale affermazione è vera»: servono gli enunciati esatti dei teoremi con le loro ipotesi e un controesempio pronto per ogni ipotesi tolta. Gli esercizi sono nuovi, sui tipi dei temi passati: tre serie, uno studio di funzione con esponenziale, un integrale generalizzato con parametro e un limite con parametro da risolvere con Taylor. Nella [Simulazione scritto 2](/uni/simulazioni/analisi-1/simulazione-scritto-2/) cambiano serie, integrali e funzioni.

> [!info] Regole
> - **150 minuti**, niente calcolatrice, formulario A4 ammesso. Fai partire il cronometro e non guardare la correzione prima della fine.
> - **Test**: ogni risposta corretta vale $1{,}5$ punti, ogni risposta non data vale $0$ punti, ogni risposta sbagliata vale $-0{,}5$ punti. Il test è superato con almeno $5$ punti su $12$. Nei temi passati la parte aperta si corregge solo se il test arriva a questa soglia.
> - **Esercizi con svolgimento**: quattro esercizi da $5$ punti, massimo $20$ punti. Totale $32$.

## Testo

### Parte 1 · crocette

### Domanda 1

Sia $(a_n)_{n\ge1}$ una successione di numeri reali **positivi**. Quale delle seguenti affermazioni è vera?

- a) se $a_n \to 0$ allora $\sum a_n$ converge
- b) se $\sum a_n$ converge allora $\sum \sqrt{a_n}$ converge
- c) se $\sum a_n$ converge allora $\sum a_n^2$ converge
- d) se $\dfrac{a_{n+1}}{a_n} \to 1$ allora $\sum a_n$ diverge

### Domanda 2

Il numero di soluzioni complesse dell'equazione $z^4 = \bar z$ è:

- a) $6$
- b) $5$
- c) $4$
- d) infinite

### Domanda 3

Sia $f : (0,1) \to \mathbb{R}$ continua e limitata. Quale delle seguenti affermazioni è vera?

- a) $f$ ammette massimo e minimo
- b) esiste $\lim_{x \to 0^+} f(x)$
- c) se $f(x) > 0$ per ogni $x$, allora $\inf f > 0$
- d) ogni $y$ con $\inf f < y < \sup f$ è assunto da $f$

### Domanda 4

Quale delle seguenti affermazioni è vera?

- a) se $f$ è derivabile in $(a,b)$ e $f'(x_0) = 0$ con $x_0 \in (a,b)$, allora $x_0$ è un punto di massimo o di minimo relativo
- b) se $f$ è continua in $[a,b]$ e derivabile in $(a,b)$, esiste $c \in (a,b)$ con $f'(c) = \dfrac{f(b) - f(a)}{b - a}$
- c) se $f$ è continua in $[a,b]$ e $f(a) = f(b)$, esiste $c \in (a,b)$ con $f'(c) = 0$
- d) se $f$ è derivabile in $\mathbb{R}$, allora $f'$ è continua in $\mathbb{R}$

### Domanda 5

Per $x \to 0$, quale delle seguenti affermazioni è vera?

- a) $\sin x - x \sim x^3$
- b) $\tan x - \sin x \sim x^2$
- c) $\log(1 + x^2) = o(x)$
- d) $e^x - \cos x \sim x^2$

### Domanda 6

La soluzione generale dell'equazione $y'' - 4y' + 4y = 0$ è, con $c_1, c_2 \in \mathbb{R}$:

- a) $y(t) = c_1 e^{2t} + c_2\, t\, e^{2t}$
- b) $y(t) = c_1 e^{2t} + c_2 e^{-2t}$
- c) $y(t) = c_1 \cos 2t + c_2 \sin 2t$
- d) $y(t) = c\, e^{2t}$

### Domanda 7

Sia $f : \mathbb{R} \to \mathbb{R}$ continua e sia $F(x) = \int_0^x f(t)\, dt$. Quale delle seguenti affermazioni è vera?

- a) $F$ è limitata
- b) se $f$ è pari, allora $F$ è pari
- c) $F$ è crescente
- d) $F$ è di classe $C^1$ in $\mathbb{R}$ e $F'(x) = f(x)$

### Domanda 8

Sia $f : \mathbb{R} \to \mathbb{R}$ strettamente crescente. Quale delle seguenti affermazioni è vera?

- a) $f$ è continua
- b) $f$ è iniettiva
- c) $f$ è suriettiva
- d) se $f$ è derivabile, allora $f'(x) > 0$ per ogni $x$

### Parte 2 · esercizi

### Esercizio 1 · 5 punti

Determinare il carattere delle seguenti serie.

**(a)** (1,5 punti) $\displaystyle\sum_{n=1}^{+\infty} \frac{2^n\, n!}{n^n}$

**(b)** (2 punti) al variare di $\alpha \in \mathbb{R}$: $\displaystyle\sum_{n=1}^{+\infty} n^{\alpha}\left(e^{1/n} - 1 - \frac1n\right)$

**(c)** (1,5 punti) $\displaystyle\sum_{n=2}^{+\infty} (-1)^n\,\frac{\log n}{\sqrt n}$. Dire se converge semplicemente e se converge assolutamente.

### Esercizio 2 · 5 punti

Si consideri la funzione
$$
f(x) = x\, e^{-1/x}.
$$
Determinare dominio, limiti agli estremi del dominio e asintoti (anche obliqui), derivata prima, intervalli di monotonia, punti di estremo relativo e assoluto, immagine di $f$. Studiare inoltre la convessità e gli eventuali flessi.

### Esercizio 3 · 5 punti

**(a)** (3 punti) Determinare per quali $\alpha \in \mathbb{R}$ converge l'integrale generalizzato
$$
\int_0^{+\infty} \frac{x^{\alpha}}{e^{\sqrt x} - 1}\, dx
$$

**(b)** (2 punti) Calcolare
$$
\int_1^e x\,(\log x)^2\, dx
$$

### Esercizio 4 · 5 punti

Si consideri il limite, con $\alpha \in \mathbb{R}$,
$$
L_\alpha = \lim_{x \to 0} \frac{\cos(\alpha x) - e^{-2x^2}}{x^4}
$$

**(a)** (3 punti) Usando gli sviluppi di Taylor, determinare i valori di $\alpha$ per i quali $L_\alpha$ esiste finito, e calcolarlo. Dire cosa succede per gli altri $\alpha$.

**(b)** (2 punti) Per tali $\alpha$, determinare l'ordine di infinitesimo e la parte principale per $x \to 0$ della funzione $\cos(\alpha x) - e^{-2x^2}$.

## Correzione

### Parte 1

### Domanda 1

Sia $(a_n)_{n\ge1}$ una successione di numeri reali **positivi**. Quale delle seguenti affermazioni è vera?

- a) se $a_n \to 0$ allora $\sum a_n$ converge
- b) se $\sum a_n$ converge allora $\sum \sqrt{a_n}$ converge
- c) se $\sum a_n$ converge allora $\sum a_n^2$ converge
- d) se $\dfrac{a_{n+1}}{a_n} \to 1$ allora $\sum a_n$ diverge

> [!example]- Soluzione
> **c**. Se $\sum a_n$ converge, per la condizione necessaria $a_n \to 0$, quindi definitivamente $0 < a_n < 1$ e $a_n^2 < a_n$. Per il criterio del confronto (termini non negativi) $\sum a_n^2$ converge. La positività serve: con $a_n = \frac{(-1)^n}{\sqrt n}$ la serie converge (Leibniz) ma $\sum a_n^2 = \sum \frac1n$ diverge.
> - a) cade con $a_n = \frac1n$: infinitesima, ma la serie armonica diverge. $a_n \to 0$ è condizione necessaria, non sufficiente.
> - b) cade con $a_n = \frac1{n^2}$: $\sum \frac1{n^2}$ converge, $\sum \frac1n$ no.
> - d) cade con $a_n = \frac1{n^2}$: il rapporto tende a $1$ e la serie converge. Il criterio del rapporto non decide quando $L = 1$.

### Domanda 2

Il numero di soluzioni complesse dell'equazione $z^4 = \bar z$ è:

- a) $6$
- b) $5$
- c) $4$
- d) infinite

> [!example]- Soluzione
> **a**. Con $z = \rho e^{i\theta}$ e $\rho > 0$ l'equazione diventa $\rho^4 e^{4i\theta} = \rho e^{-i\theta}$. Sui moduli $\rho^4 = \rho$, cioè $\rho = 1$. Sugli argomenti $4\theta = -\theta + 2k\pi$, cioè $\theta = \frac{2k\pi}5$, con $k = 0, \dots, 4$: cinque soluzioni distinte, le radici quinte dell'unità. Si aggiunge $z = 0$, che risolve l'equazione. In tutto $6$.
> - b) dimentica $z = 0$: si perde quando si divide per $\rho$, ma $z = 0$ verifica l'equazione.
> - c) conta le soluzioni come se fosse un'equazione di grado $4$ in $z$, ma $\bar z$ non è un polinomio in $z$ e il conto delle radici non vale.
> - d) si ferma al vincolo $\vert z\vert = 1$: l'uguaglianza sugli argomenti lascia sulla circonferenza solo cinque punti.

### Domanda 3

Sia $f : (0,1) \to \mathbb{R}$ continua e limitata. Quale delle seguenti affermazioni è vera?

- a) $f$ ammette massimo e minimo
- b) esiste $\lim_{x \to 0^+} f(x)$
- c) se $f(x) > 0$ per ogni $x$, allora $\inf f > 0$
- d) ogni $y$ con $\inf f < y < \sup f$ è assunto da $f$

> [!example]- Soluzione
> **d**. Teorema dei valori intermedi (conseguenza di Bolzano): se $f$ è continua su un intervallo, $f$ assume ogni valore compreso fra due suoi valori. Qui, se $\inf f < y < \sup f$, esistono $x_1, x_2$ con $f(x_1) < y < f(x_2)$, e $f$ è continua sull'intervallo di estremi $x_1, x_2$: quindi assume $y$.
> - a) Weierstrass chiede un intervallo chiuso e limitato, e $(0,1)$ è aperto: $f(x) = x$ è continua e limitata ma non ha né massimo né minimo.
> - b) $f(x) = \sin\frac1x$ è continua e limitata su $(0,1)$ e oscilla senza limite in $0^+$.
> - c) $f(x) = x$ è positiva, ma $\inf f = 0$.

### Domanda 4

Quale delle seguenti affermazioni è vera?

- a) se $f$ è derivabile in $(a,b)$ e $f'(x_0) = 0$ con $x_0 \in (a,b)$, allora $x_0$ è un punto di massimo o di minimo relativo
- b) se $f$ è continua in $[a,b]$ e derivabile in $(a,b)$, esiste $c \in (a,b)$ con $f'(c) = \dfrac{f(b) - f(a)}{b - a}$
- c) se $f$ è continua in $[a,b]$ e $f(a) = f(b)$, esiste $c \in (a,b)$ con $f'(c) = 0$
- d) se $f$ è derivabile in $\mathbb{R}$, allora $f'$ è continua in $\mathbb{R}$

> [!example]- Soluzione
> **b**. È il teorema di Lagrange: ipotesi $f$ continua in $[a,b]$ e derivabile in $(a,b)$, tesi l'esistenza di $c \in (a,b)$ in cui la tangente è parallela alla corda.
> - a) è il Teorema di Fermat letto al contrario. Fermat dice: estremo relativo interno e derivabile implica $f' = 0$. Il viceversa cade con $f(x) = x^3$ in $x_0 = 0$.
> - c) è il Teorema di Rolle senza l'ipotesi di derivabilità in $(a,b)$: cade con $f(x) = \vert x\vert$ su $[-1,1]$, dove $f(-1) = f(1)$ e $f'$ non si annulla mai.
> - d) cade con $f(x) = x^2 \sin\frac1x$, $f(0) = 0$: è derivabile ovunque, con $f'(0) = 0$, ma $f'(x) = 2x\sin\frac1x - \cos\frac1x$ non ha limite per $x \to 0$.

### Domanda 5

Per $x \to 0$, quale delle seguenti affermazioni è vera?

- a) $\sin x - x \sim x^3$
- b) $\tan x - \sin x \sim x^2$
- c) $\log(1 + x^2) = o(x)$
- d) $e^x - \cos x \sim x^2$

> [!example]- Soluzione
> **c**. $\log(1+t) \sim t$ per $t \to 0$, quindi con $t = x^2$ si ha $\log(1+x^2) \sim x^2$. Poiché $\frac{x^2}{x} = x \to 0$, vale $\log(1+x^2) = o(x)$.
> - a) $\sin x - x = -\frac{x^3}{6} + o(x^3)$: è asintotico a $-\frac{x^3}6$, non a $x^3$. Due funzioni sono asintotiche solo se il rapporto tende a $1$, qui tende a $-\frac16$.
> - b) $\tan x - \sin x = \frac{x^3}2 + o(x^3)$: ordine $3$, non $2$.
> - d) $e^x - \cos x = x + \frac{x^2}{2} + \frac{x^2}{2} + o(x^2) = x + x^2 + o(x^2)$: la parte principale è $x$, di ordine $1$.

### Domanda 6

La soluzione generale dell'equazione $y'' - 4y' + 4y = 0$ è, con $c_1, c_2 \in \mathbb{R}$:

- a) $y(t) = c_1 e^{2t} + c_2\, t\, e^{2t}$
- b) $y(t) = c_1 e^{2t} + c_2 e^{-2t}$
- c) $y(t) = c_1 \cos 2t + c_2 \sin 2t$
- d) $y(t) = c\, e^{2t}$

> [!example]- Soluzione
> **a**. L'equazione caratteristica è $\lambda^2 - 4\lambda + 4 = (\lambda - 2)^2 = 0$, con radice doppia $\lambda = 2$ ($\Delta = 0$). Nel caso $\Delta = 0$ la soluzione generale è $e^{\lambda t}(c_1 + c_2 t)$.
> - b) sono le soluzioni di $y'' - 4y = 0$, che ha radici $\pm 2$.
> - c) sono le soluzioni di $y'' + 4y = 0$, radici $\pm 2i$.
> - d) ha un solo parametro: lo spazio delle soluzioni di un'equazione lineare omogenea del secondo ordine ha dimensione $2$, e $t e^{2t}$ è la seconda soluzione indipendente.

### Domanda 7

Sia $f : \mathbb{R} \to \mathbb{R}$ continua e sia $F(x) = \int_0^x f(t)\, dt$. Quale delle seguenti affermazioni è vera?

- a) $F$ è limitata
- b) se $f$ è pari, allora $F$ è pari
- c) $F$ è crescente
- d) $F$ è di classe $C^1$ in $\mathbb{R}$ e $F'(x) = f(x)$

> [!example]- Soluzione
> **d**. Teorema fondamentale del calcolo integrale: se $f$ è continua su un intervallo, la funzione integrale $F$ è derivabile e $F' = f$. Poiché $f$ è continua, anche $F'$ lo è, e $F \in C^1$.
> - a) cade con $f \equiv 1$: $F(x) = x$ non è limitata.
> - b) cade con $f \equiv 1$, pari: $F(x) = x$ è dispari. In generale, se $f$ è pari, $F$ è dispari.
> - c) $F$ cresce dove $f \geq 0$. Con $f \equiv -1$, $F(x) = -x$ è decrescente.

### Domanda 8

Sia $f : \mathbb{R} \to \mathbb{R}$ strettamente crescente. Quale delle seguenti affermazioni è vera?

- a) $f$ è continua
- b) $f$ è iniettiva
- c) $f$ è suriettiva
- d) se $f$ è derivabile, allora $f'(x) > 0$ per ogni $x$

> [!example]- Soluzione
> **b**. Se $x_1 \neq x_2$, per esempio $x_1 < x_2$, la stretta crescenza dà $f(x_1) < f(x_2)$, quindi $f(x_1) \neq f(x_2)$. Una funzione strettamente monotona è iniettiva.
> - a) cade con $f(x) = x$ per $x < 0$ e $f(x) = x + 1$ per $x \geq 0$: strettamente crescente, con un salto in $0$.
> - c) cade con $f(x) = e^x$: strettamente crescente, ma l'immagine è $(0, +\infty)$. Per questo si dice che $f^{-1}$ è definita sull'immagine di $f$, non su $\mathbb{R}$.
> - d) cade con $f(x) = x^3$: strettamente crescente e derivabile, con $f'(0) = 0$. Strettamente crescente e derivabile dà soltanto $f' \geq 0$.

### Parte 2

### Esercizio 1

> [!example]- Soluzione (a)
> Termini positivi con un fattoriale e un esponenziale: criterio del rapporto. Con $a_n = \frac{2^n n!}{n^n}$:
> $$
> \frac{a_{n+1}}{a_n} = \frac{2^{n+1}(n+1)!}{(n+1)^{n+1}} \cdot \frac{n^n}{2^n\, n!} = 2\left(\frac{n}{n+1}\right)^n = \frac{2}{\left(1 + \frac1n\right)^n} \to \frac2e
> $$
> Poiché $e > 2$, vale $\frac2e < 1$ (circa $0{,}74$). La serie **converge**.
> *Controllo*: il rapporto fra il termine $n = 31$ e il termine $n = 30$ vale circa $0{,}75$.

> [!example]- Soluzione (b)
> Per $y \neq 0$ vale $e^y > 1 + y$, quindi i termini sono positivi. Taylor di $e^y$ con $y = \frac1n \to 0$:
> $$
> e^{1/n} - 1 - \frac1n = \frac{1}{2n^2} + o\!\left(\frac1{n^2}\right) \sim \frac{1}{2n^2}
> $$
> Quindi $a_n \sim \frac12\, n^{\alpha - 2}$. Per il criterio del confronto asintotico la serie ha lo stesso carattere di $\sum \frac{1}{n^{2 - \alpha}}$, che converge se e solo se $2 - \alpha > 1$. La serie **converge per $\alpha < 1$** e diverge per $\alpha \geq 1$.

> [!example]- Soluzione (c)
> **Convergenza semplice.** Con $b_n = \frac{\log n}{\sqrt n}$ la serie è $\sum (-1)^n b_n$. Vale $b_n > 0$ per $n \geq 2$ e $b_n \to 0$ (la potenza batte il logaritmo). Per la monotonia, $g(x) = \frac{\log x}{\sqrt x}$ ha $g'(x) = \frac{2 - \log x}{2x^{3/2}} < 0$ per $x > e^2 \approx 7{,}39$, quindi $b_n$ è decrescente per $n \geq 8$. Per il criterio di Leibniz (che conta solo da un certo indice in poi) la serie **converge**.
> **Convergenza assoluta.** Per $n \geq 3$ vale $\log n \geq 1$, quindi $b_n \geq \frac{1}{\sqrt n}$. Per confronto con la serie armonica generalizzata $\sum \frac{1}{n^{1/2}}$ (esponente $\frac12 \leq 1$) $\sum b_n$ **diverge**.
> La serie converge semplicemente ma non assolutamente.

### Esercizio 2

> [!example]- Soluzione
> **Dominio e segno.** $x \neq 0$. Poiché $e^{-1/x} > 0$, $f$ ha il segno di $x$.
>
> **Limiti.**
> - $x \to 0^+$: $-\frac1x \to -\infty$, $e^{-1/x} \to 0$ e $f \to 0$, valore non assunto.
> - $x \to 0^-$: con $s = -\frac1x \to +\infty$, $f = -\frac{e^s}{s} \to -\infty$. La retta $x = 0$ è asintoto verticale (da sinistra).
> - $x \to \pm\infty$: $\frac{f(x)}{x} = e^{-1/x} \to 1$ e $f(x) - x = x\left(e^{-1/x} - 1\right) \to -1$, perché $e^{-1/x} - 1 \sim -\frac1x$. Asintoto obliquo $y = x - 1$ sia a $+\infty$ sia a $-\infty$.
>
> **Derivata.** $f'(x) = e^{-1/x} + x\, e^{-1/x}\cdot\frac{1}{x^2} = e^{-1/x}\,\frac{x+1}{x}$.
> Il segno è quello di $\frac{x+1}{x}$:
> - $x < -1$: positivo, $f$ crescente;
> - $-1 < x < 0$: negativo, $f$ decrescente;
> - $x > 0$: positivo, $f$ crescente.
>
> **Estremi.** $x = -1$ è punto di massimo relativo, con $f(-1) = -e$. Non è massimo assoluto, perché $f \to +\infty$ per $x \to +\infty$. Non ci sono minimi: $\inf f = -\infty$.
>
> **Immagine.** Su $(-\infty, -1]$ $f$ cresce da $-\infty$ a $-e$. Su $[-1, 0)$ decresce da $-e$ a $-\infty$: i due rami danno $(-\infty, -e]$. Su $(0, +\infty)$ cresce da $0$ (non assunto) a $+\infty$ ed è continua: dà $(0, +\infty)$. In tutto $f(D) = (-\infty, -e] \cup (0, +\infty)$.
>
> **Convessità.** $f''(x) = e^{-1/x}\cdot\frac{1}{x^2}\cdot\frac{x+1}{x} + e^{-1/x}\cdot\left(-\frac{1}{x^2}\right) = \frac{e^{-1/x}}{x^3}$. È negativa per $x < 0$ ($f$ concava) e positiva per $x > 0$ ($f$ convessa). Il segno cambia in $x = 0$, che non appartiene al dominio: non ci sono flessi.
> *Controllo*: $f(-1) = -1 \cdot e^{1} = -e$, e il segno di $f'$ è coerente con $f(-2) = -2e^{1/2} \approx -3{,}30 < -e \approx -2{,}72$.

### Esercizio 3

> [!example]- Soluzione (a)
> La funzione è continua e positiva su $(0, +\infty)$, e può essere impropria sia in $0$ sia a $+\infty$. Si spezza l'integrale e servono entrambe le convergenze.
> - **In $0^+$**: $e^{\sqrt x} - 1 \sim \sqrt x$, quindi l'integrando è asintotico a $\frac{x^\alpha}{x^{1/2}} = \frac{1}{x^{\frac12 - \alpha}}$. Converge se e solo se $\frac12 - \alpha < 1$, cioè $\alpha > -\frac12$.
> - **A $+\infty$**: $e^{\sqrt x} - 1 \sim e^{\sqrt x}$ e l'esponenziale $e^{\sqrt x}$ batte ogni potenza: $x^{\alpha + 2}\, e^{-\sqrt x} \to 0$ per ogni $\alpha$, quindi l'integrando è $o\!\left(\frac{1}{x^2}\right)$ e converge per ogni $\alpha \in \mathbb{R}$.
>
> L'integrale **converge se e solo se $\alpha > -\frac12$**.
> *Controllo*: per $\alpha = -\frac12$ l'integrando in $0$ è asintotico a $\frac1x$, la cui primitiva $\log x$ diverge.

> [!example]- Soluzione (b)
> Due integrazioni per parti. Con $f = (\log x)^2$ e $g' = x$:
> $$
> \int x(\log x)^2\, dx = \frac{x^2}{2}(\log x)^2 - \int x \log x\, dx
> $$
> Per l'ultimo integrale, $f = \log x$ e $g' = x$:
> $$
> \int x \log x\, dx = \frac{x^2}{2}\log x - \int \frac{x}{2}\, dx = \frac{x^2}{2}\log x - \frac{x^2}{4}
> $$
> Una primitiva è $G(x) = \frac{x^2}{2}(\log x)^2 - \frac{x^2}{2}\log x + \frac{x^2}{4}$. Allora $G(e) = \frac{e^2}{2} - \frac{e^2}{2} + \frac{e^2}{4} = \frac{e^2}{4}$ e $G(1) = \frac14$:
> $$
> \int_1^e x(\log x)^2\, dx = \frac{e^2 - 1}{4}
> $$
> *Controllo*: il valore numerico è $1{,}597$, uguale a quello dell'integrale calcolato per via numerica.

### Esercizio 4

> [!example]- Soluzione (a)
> Sviluppi di MacLaurin fino all'ordine $4$, con $u = -2x^2$ per l'esponenziale:
> $$
> \cos(\alpha x) = 1 - \frac{\alpha^2 x^2}{2} + \frac{\alpha^4 x^4}{24} + o(x^4), \qquad e^{-2x^2} = 1 - 2x^2 + \frac{(-2x^2)^2}{2} + o(x^4) = 1 - 2x^2 + 2x^4 + o(x^4)
> $$
> Il numeratore è
> $$
> \left(2 - \frac{\alpha^2}{2}\right)x^2 + \left(\frac{\alpha^4}{24} - 2\right)x^4 + o(x^4)
> $$
> Dividendo per $x^4$ il termine in $x^2$ dà $\frac{2 - \alpha^2/2}{x^2}$, che esplode se il coefficiente non è nullo. Serve $2 - \frac{\alpha^2}{2} = 0$, cioè $\alpha^2 = 4$, $\alpha = \pm 2$. In quel caso
> $$
> L_{\pm 2} = \frac{16}{24} - 2 = \frac23 - 2 = -\frac43
> $$
> Per $\alpha^2 < 4$ il limite è $+\infty$, per $\alpha^2 > 4$ è $-\infty$.

> [!example]- Soluzione (b)
> Per $\alpha = \pm 2$ il numeratore vale $-\frac43 x^4 + o(x^4)$. Il termine $x^2$ è sparito e il primo non nullo è quello in $x^4$: ordine di infinitesimo $4$ e parte principale $-\frac43 x^4$. Quindi $\cos(2x) - e^{-2x^2} \sim -\frac43 x^4$ per $x \to 0$.
> *Controllo*: lo sviluppo con sympy dà $-\frac43 x^4 + \frac{56}{45}x^6 + o(x^6)$.

### Griglia dei punti

**Parte 1.** Ogni domanda: $+1{,}5$ giusta, $-0{,}5$ sbagliata, $0$ non data. Risposte: 1 c, 2 a, 3 d, 4 b, 5 c, 6 a, 7 d, 8 b. Soglia: $5$ su $12$.

**Parte 2.** La griglia è una stima fatta per questa simulazione, non quella del prof.

| Esercizio | Punto | Cosa si guarda | Punti |
| --- | --- | --- | --- |
| 1 | a | rapporto e limite $\frac{2}{e}$ | 0,5 |
| 1 | a | confronto con $1$ e convergenza | 1 |
| 1 | b | sviluppo di Taylor e parte principale | 1 |
| 1 | b | confronto asintotico e condizione su $\alpha$ | 1 |
| 1 | c | Leibniz: positività, decrescenza, infinitesima | 1 |
| 1 | c | non convergenza assoluta | 0,5 |
| 2 |  | dominio, segno e limiti, asintoto verticale e obliquo | 1,5 |
| 2 |  | derivata e monotonia | 1 |
| 2 |  | estremi relativi e assoluti | 0,5 |
| 2 |  | immagine | 1 |
| 2 |  | derivata seconda, convessità, niente flessi | 1 |
| 3 | a | studio in $0$ e a $+\infty$ separato | 1,5 |
| 3 | a | condizioni sull'esponenziale e su $\alpha > -\frac12$ | 1,5 |
| 3 | b | due integrazioni per parti | 1,5 |
| 3 | b | valore finale $\frac{e^2-1}{4}$ | 0,5 |
| 4 | a | sviluppi di $\cos$ e dell'esponenziale | 1 |
| 4 | a | $\alpha = \pm 2$ e $L = -\frac43$ | 1,5 |
| 4 | a | gli altri $\alpha$ | 0,5 |
| 4 | b | ordine e parte principale | 2 |
