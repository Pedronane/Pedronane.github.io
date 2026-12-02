---
title: Primitive e integrazione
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

Argomento di [Analisi Matematica 1](/uni/analisi-1/), capitolo 7 «Integrali», paragrafi 7.4, 7.5 e 7.6, slide 33-56 di 79. Lezioni del 30/11 (<span class="src">slide 33-40, pagine 11-18</span>) e dell'1/12 (<span class="src">slide 37-56, pagine 1-33</span>; le slide 37-40 sono ripetute nei due file e qui si usa l'1/12, che ha le pagine a mano). Viene dopo [Funzione integrale e Teorema Fondamentale](/uni/analisi-1/funzione-integrale-e-teorema-fondamentale/). Le slide dell'1/12 si fermano alla 56, dopo il primo esempio di integrazione per parti.

> [!abstract] Per l'esame
> - **Saper enunciare**: primitiva e integrale indefinito, i due fatti sull'insieme delle primitive, la formula fondamentale del calcolo integrale, la formula di integrazione per sostituzione (indefinita e definita, con il cambio degli estremi), quella per parti, le simmetrie di pari e dispari.
> - **Saper fare**: leggere la tabella delle primitive; calcolare un integrale definito con una primitiva; spezzare un integrale con valori assoluti o a tratti; riconoscere $f'/f$ e $f^\alpha f'$; scegliere $\varphi$ in una sostituzione e $f$, $g'$ per parti.
> - **Dove esce**: crocette su primitive, costante additiva e simmetrie; esercizi da 7 punti con integrali per sostituzione e per parti. Il prof sottolinea in rosso che il passaggio dell'integrale spezzato è lecito perché le funzioni «differiscono solo in un punto» (slide 40).

## Lezione

### Primitiva, la definizione (slide 33)

(<span class="src">30/11, slide 33</span>.) Il Teorema Fondamentale garantisce che, se $f$ è continua, la funzione integrale $F(x) = \int_{x_0}^x f(t)\,dt$ è derivabile con $F' = f$. Una funzione con questa proprietà si chiama primitiva (il prof scrive a mano: «$F$ continua e derivabile con $F'(x) = f(x)$»).

> [!abstract] Definizione (primitiva)
> Sia $I \subset \mathbb{R}$ un intervallo, e sia $f : I \to \mathbb{R}$. Si dice **primitiva** di $f$ in $I$ una qualunque funzione $G : I \to \mathbb{R}$ derivabile e tale che
> $$
> G'(x) = f(x) \quad \text{per ogni } x \in I.
> $$

**Leggila così**
- $I$: un intervallo, cioè un insieme senza buchi; l'ipotesi serve nella slide 35.
- $f$: la funzione data, quella di cui cerchiamo la primitiva.
- $G$: una funzione derivabile in tutto $I$, la candidata primitiva.
- $G'(x) = f(x)$: derivando $G$ si ritrova $f$, in ogni punto di $I$.
- La tesi non c'è, è una definizione: primitiva vuol dire «funzione che derivata dà $f$», cioè la derivazione al contrario.

**Esempio.** $f(x) = 2x$ su $\mathbb{R}$. $G(x) = x^2$ è derivabile e $G'(x) = 2x = f(x)$ per ogni $x$: è una primitiva.

> [!question]- Prova: $G(x) = x^3$ è una primitiva di $f(x) = 3x$?
> No. $G'(x) = 3x^2 \neq 3x$. Una primitiva di $3x$ è $\frac32 x^2$.

### Esempi di primitive, e una funzione senza primitiva (slide 34)

(<span class="src">30/11, slide 34</span>.)

> [!abstract] Ogni funzione continua ammette una primitiva
> Per il Teorema Fondamentale del Calcolo Integrale, ogni funzione continua ammette una primitiva.
> - $f(x) = x \;\rightsquigarrow\;$ una primitiva è $G(x) = \frac12 x^2$.
> - $f(x) = \sin x \;\rightsquigarrow\;$ una primitiva è $G(x) = -\cos x$.
> - $f(x) = 1$ per $x \ge 0$, $f(x) = 0$ per $x < 0$ $\;\rightsquigarrow\;$ non esiste alcuna primitiva di $f$!

**Leggila così**
- Prima riga: $f$ continua $\Rightarrow$ la funzione integrale è una primitiva, quindi la primitiva esiste sempre.
- Primi due esempi: si verifica derivando, $(\frac12 x^2)' = x$ e $(-\cos x)' = \sin x$.
- Terzo esempio: $f$ ha un salto in $0$ (vale $0$ a sinistra e $1$ da $0$ in poi) e non è continua, quindi il Teorema Fondamentale non dà niente. Si vede che davvero non c'è nessuna primitiva.

**Esempio del prof (la funzione a gradino).** A mano: «$\forall x_0$, la funzione integrale $\int_{x_0}^x f(t)\,dt$ non è una primitiva, in quanto non è derivabile». Con $x_0 = 0$ la funzione integrale è $F(x) = 0$ per $x < 0$ e $F(x) = x$ per $x \ge 0$, cioè $\max(x, 0)$: ha un punto angoloso in $0$.

> [!note]- Dimostrazione (perché nessuna funzione è una primitiva del gradino)
> L'annotazione del prof esclude la funzione integrale. Per escluderle tutte si usa la slide 35. Se $G$ fosse una primitiva su $\mathbb{R}$:
> - su $(-\infty, 0)$ si ha $G' = 0$, quindi $G = c_1$;
> - su $(0, +\infty)$ si ha $G' = 1$, quindi $G(x) = x + c_2$;
> - $G$ è derivabile, quindi continua in $0$, e questo dà $c_1 = G(0) = c_2$;
> - il rapporto incrementale sinistro in $0$ è $\frac{c_1 - c_1}{h} = 0$, quindi $G'(0) = 0$; ma $f(0) = 1$. Contraddizione.

> [!question]- Prova: $f(x) = \cos x$ ha una primitiva su $\mathbb{R}$? Quale?
> Sì, perché è continua. $G(x) = \sin x$, e anche $\sin x + 7$.

### L'insieme delle primitive (slide 35)

(<span class="src">30/11, slide 35</span>.)

> [!abstract] Caratterizzazione dell'insieme delle primitive
> Due fatti, conseguenze immediate della definizione di primitiva:
> 1. Se $G$ è una primitiva di $f$ in $I$, allora anche $G + c$ è una primitiva di $f$ per ogni costante $c \in \mathbb{R}$.
> 2. Se $G_1$ e $G_2$ sono primitive di $f$ in $I$, allora $G_1 - G_2 = c$ con $c \in \mathbb{R}$ costante.
>
> Perciò, data una primitiva $G$ di $f$ (stiamo supponendo che almeno una esista!), l'insieme delle primitive di $f$ è dato da tutte e sole le funzioni che si ottengono sommando a $G$ una costante.

**Leggila così**
- $c$: un numero reale fisso, lo stesso in tutti i punti di $I$.
- Fatto 1: se si somma una costante a una primitiva si resta primitiva, perché la derivata di una costante è zero.
- Fatto 2: due primitive della stessa $f$ non possono differire per altro che per una costante.
- La tesi: tutte le primitive di $f$ sono $G + c$, al variare di $c$, e nient'altro.

**Esempio.** $f(x) = 2x$ su $\mathbb{R}$. $G(x) = x^2$ è una primitiva. Anche $x^2 + 5$ e $x^2 - 3$ lo sono. La loro differenza è $(x^2 + 5) - (x^2 - 3) = 8$, una costante.

> [!note]- Dimostrazione (prof, con le sue annotazioni)
> 1. $(G(x) + c)' = G'(x) + \frac{d}{dx}(c) = G'(x) = f(x)$ per la linearità della derivata.
> 2. $(G_1(x) - G_2(x))' = G_1'(x) - G_2'(x) = f(x) - f(x) = 0$ per la linearità.
>
> Una funzione con derivata nulla su un **intervallo** è costante (conseguenza del teorema di Lagrange). È per questo che $I$ è un intervallo: su un insieme con un buco le costanti possono essere diverse da una parte e dall'altra.

> [!question]- Prova: le primitive di $f(x) = 3x^2$ su $\mathbb{R}$ sono tutte e sole le funzioni di che forma?
> $x^3 + c$ con $c \in \mathbb{R}$.

### L'integrale indefinito (slide 36)

(<span class="src">30/11, slide 36</span>.)

> [!abstract] Definizione (integrale indefinito)
> Indichiamo l'insieme di tutte le possibili primitive di $f$ con il simbolo, detto **integrale indefinito** di $f$,
> $$
> \int f(x)\,dx := \{G : G \text{ è una primitiva di } f\}.
> $$
> Se $F$ è una primitiva di $f$, allora $\int f(x)\,dx = F(x) + c$, $c \in \mathbb{R}$.
> **Nota bene**: l'integrale indefinito è un simbolo che rappresenta l'insieme di tutte le possibili primitive di $f$. Attenzione a non fare confusione con l'integrale definito $\int_a^b f(x)\,dx$, che come sappiamo è un numero reale!

**Leggila così**
- $\int f(x)\,dx$ senza estremi: non è un numero, è la famiglia di tutte le primitive di $f$.
- $:=$: lo si definisce così, per convenzione di scrittura.
- $F(x) + c$: per la slide 35 la famiglia si scrive con una sola primitiva e una costante arbitraria.
- Con gli estremi $a, b$ l'integrale è invece un numero (l'area con segno). Il legame tra i due è la formula fondamentale, nella slide dopo.

**Esempio.** $\int x\,dx = \frac{x^2}{2} + c$: tutte le funzioni $\frac{x^2}{2} + c$ con $c$ qualsiasi. Invece $\int_0^1 x\,dx = \frac12$ è un numero.

> [!question]- Prova: $\int_0^1 x\,dx$ e $\int x\,dx$ sono lo stesso oggetto?
> No. Il primo è il numero $\frac12$, il secondo è l'insieme di funzioni $\{\frac{x^2}{2} + c\}$.

### La formula fondamentale del calcolo integrale (slide 37)

(<span class="src">1/12, slide 37, dimostrazione alle pagine 1-4</span>.)

> [!abstract] Teorema (formula fondamentale del calcolo integrale)
> Sia $f : [a, b] \to \mathbb{R}$ continua. Se $G : [a, b] \to \mathbb{R}$ è una (qualunque) primitiva di $f$, allora
> $$
> \int_a^b f(x)\,dx = G(b) - G(a).
> $$

**Leggila così**
- $f$ continua su $[a, b]$: questa ipotesi garantisce che $f$ sia integrabile e che esista una primitiva.
- $G$: una primitiva qualsiasi, non importa quale, perché due primitive differiscono per una costante che nella differenza si cancella.
- $G(b) - G(a)$: il valore della primitiva nell'estremo superiore meno quello nell'estremo inferiore, che si scrive anche $[G(x)]_a^b$.
- La tesi: per calcolare l'area con segno basta trovare una primitiva e sottrarre due valori.

**Esempio.** $\int_1^3 2x\,dx$ con $G(x) = x^2$: $G(3) - G(1) = 9 - 1 = 8$. Con $G(x) = x^2 + 5$: $14 - 6 = 8$, stesso numero.

> [!note]- Dimostrazione (prof, pagine 1-4)
> Sia $P = \{a = x_0, x_1, \dots, x_N = b\}$ una partizione qualunque di $[a, b]$.
> - Si somma e si sottrae $G(x_{N-1})$, poi $G(x_{N-2})$, e così via: $G(b) - G(a) = \sum_{i=1}^N \big(G(x_i) - G(x_{i-1})\big)$ (somma telescopica).
> - $G$ è derivabile: per Lagrange, per ogni $i$ esiste $c_i \in (x_{i-1}, x_i)$ con $\frac{G(x_i) - G(x_{i-1})}{x_i - x_{i-1}} = G'(c_i) = f(c_i)$. Quindi $G(b) - G(a) = \sum_{i=1}^N f(c_i)(x_i - x_{i-1})$.
> - In ogni intervallo $\inf f \le f(c_i) \le \sup f$, quindi $s^-(P, f) \le G(b) - G(a) \le s^+(P, f)$, somma inferiore e somma superiore di $P$.
> - $P$ è qualsiasi: $\sup_P s^-(P, f) \le G(b) - G(a) \le \inf_P s^+(P, f)$. Siccome $f$ è integrabile i due estremi coincidono con $\int_a^b f(x)\,dx$, da cui la tesi.
>
> La dimostrazione usa solo che $f$ sia integrabile e che $G$ sia derivabile con $G' = f$: è l'argomento che regge l'esempio della slide 40, con la funzione a tratti.

> [!question]- Prova: $\int_0^2 3x^2\,dx$?
> $G(x) = x^3$, quindi $G(2) - G(0) = 8 - 0 = 8$.

### Esempi con la formula (slide 38)

(<span class="src">1/12, slide 38</span>.) Per calcolare un integrale definito basta **una** primitiva della funzione integranda, cioè saper calcolare l'integrale indefinito.

**Leggila così**
- Il prof scrive $f(x) = x$, $F(x) = \frac12 x^2 + c$ e poi $F(2\pi) - F(0)$: la costante $c$ compare in entrambi i termini e si cancella.
- La slide ricorda che per la maggior parte delle funzioni la primitiva non si scrive con funzioni elementari: succede per $e^{-x^2}$, $\frac{\sin x}{x}$, $\sin(x^2)$. Per queste la primitiva esiste (sono continue), ma la formula non è utilizzabile.

**Esempi del prof.**
- $\int_0^{2\pi} x\,dx$: $f(x) = x$, $F(x) = \frac12 x^2 + c$. $F(2\pi) - F(0) = \frac12(2\pi)^2 - 0 = 2\pi^2$.
- $\int_0^{2\pi} \cos x\,dx$: $f(x) = \cos x$, $F(x) = \sin x + c$. $\sin(2\pi) + c - (\sin 0 + c) = 0 - 0 = 0$. L'area sopra l'asse e quella sotto si compensano.

> [!question]- Prova: $\int_0^{\pi} \sin x\,dx$?
> $F(x) = -\cos x$, quindi $-\cos\pi - (-\cos 0) = 1 + 1 = 2$.

### La tabella delle primitive fondamentali (slide 39)

(<span class="src">1/12, slide 39</span>.) Il prof segna in rosso la riga di $\frac{1}{1+x^2}$ e $\arctan x$, senza altra annotazione.

| $f(x)$ | $\int f(x)\,dx$ | $f(x)$ | $\int f(x)\,dx$ |
| --- | --- | --- | --- |
| $\alpha$ ($\alpha \in \mathbb{R}$) | $\alpha x + c$ | $\sin x$ | $-\cos x + c$ |
| $x^n$ ($n \in \mathbb{N}$) | $\frac{x^{n+1}}{n+1} + c$ | $\cos x$ | $\sin x + c$ |
| $x^\alpha$ ($\alpha \neq -1$) | $\frac{x^{\alpha+1}}{\alpha+1} + c$ | $\frac{1}{(\cos x)^2}$ | $\tan x + c$ |
| $\frac1x$ | $\log\vert x\vert + c$ | $1 + (\tan x)^2$ | $\tan x + c$ |
| $e^x$ | $e^x + c$ | $\frac{1}{1+x^2}$ | $\arctan x + c$ |
| $a^x$ ($a > 0$, $a \neq 1$) | $\frac{a^x}{\log a} + c$ | $\frac{1}{\sqrt{1-x^2}}$ | $\arcsin x + c$ |

**Leggila così**
- Ogni riga è una derivata notevole letta al contrario: $(\arctan x)' = \frac{1}{1+x^2}$, quindi $\arctan x$ è primitiva di $\frac{1}{1+x^2}$.
- $\frac{1}{(\cos x)^2}$ e $1 + (\tan x)^2$ sono la stessa funzione, per questo hanno la stessa primitiva.
- $x^\alpha$ con $\alpha = -1$ è escluso perché darebbe un denominatore nullo: quel caso è la riga di $\frac1x$.
- $\log\vert x\vert + c$ vale su ciascun intervallo che non contiene $0$.
- Per $\alpha$ non intero $x^\alpha$ è definita solo per $x \ge 0$ (o $x > 0$ se $\alpha < 0$): la formula $\frac{x^{\alpha+1}}{\alpha+1} + c$ vale lì. Per $\alpha = -2$, cioè $\frac{1}{x^2}$, la funzione esiste su $\mathbb{R}\setminus\{0\}$ e la formula vale su ciascuna semiretta, con una costante diversa per semiretta.

**Esempi.** $\int x^5\,dx = \frac{x^6}{6} + c$ ($\alpha = 5$). $\int \frac{1}{x^2}\,dx = \int x^{-2}\,dx = \frac{x^{-1}}{-1} + c = -\frac1x + c$ ($\alpha = -2$).

> [!question]- Prova: $\int \sqrt{x}\,dx$?
> $\sqrt{x} = x^{1/2}$ con $\alpha = \frac12$, quindi $\frac{x^{3/2}}{3/2} + c = \frac23 x^{3/2} + c$.

### Esempio: un polinomio (slide 40)

(<span class="src">1/12, slide 40</span>.) Sfrutta la linearità della derivata, quindi quella dell'integrale: la primitiva di una somma è la somma delle primitive.

**Leggila così**
- $f_1, f_2, f_3$: il prof divide il polinomio nei suoi pezzi e li integra uno alla volta.
- I numeri davanti (il $-2$) escono dall'integrale.
- Le costanti $c_1, c_2, c_3$ si raccolgono in una sola $c$. La riga del prof scrive $c = c_1 + c_2 + c_3$, che con il $-2$ davanti a $f_2$ è in realtà $c_1 - 2c_2 + c_3$: è comunque una costante qualsiasi e non cambia nulla.

**Esempio del prof.** $\int_1^2 (x^3 - 2x + 1)\,dx$, con $f(x) = x^3 - 2x + 1$, $f_1 = x^3$, $f_2 = x$, $f_3 = 1$:
- $\int f(x)\,dx = \int f_1 - 2\int f_2 + \int f_3 = \left(\frac{x^4}{4} + c_1\right) - 2\left(\frac{x^2}{2} + c_2\right) + (x + c_3) = \frac{x^4}{4} - x^2 + x + c$;
- $\int_1^2 f(x)\,dx = \left[\frac{x^4}{4} - x^2 + x\right]_1^2$ (la costante si cancella);
- in $2$: $4 - 4 + 2 = 2$; in $1$: $\frac14 - 1 + 1 = \frac14$;
- il risultato è $2 - \frac14 = \frac74$.

> [!question]- Prova: $\int_0^1 (4x^3 + 2x)\,dx$?
> Primitiva $x^4 + x^2$. In $1$ vale $2$, in $0$ vale $0$: il risultato è $2$.

### Esempio: una funzione a tratti (slide 40, pagina a mano)

(<span class="src">1/12, slide 40, pagina 7</span>.)

**Leggila così**
- $f(x) = -x$ per $x < 0$ e $f(x) = e^x$ per $x > 0$. In $0$ il limite da sinistra è $0$ e quello da destra è $1$: $f$ ha un salto.
- Il prof osserva due cose: $f$ è **integrabile** in $[-1, 2]$ (ha un solo punto di discontinuità) e **non ammette primitiva** definita in $[-1, 2]$ (slide 34: un salto non può essere una derivata). Quindi non si può applicare la formula fondamentale in un colpo solo.
- Si spezza l'intervallo nel punto del salto, e su ciascun pezzo si usa la primitiva della formula che vale lì.
- Nota in rosso del prof: «questo passaggio è possibile perché la funzione $-x$ e la funzione $f(x)$, su $[-1, 0]$, differiscono solo in un punto, stesso ragionamento su $[0, 2]$». Cambiare i valori in un punto non cambia l'integrale.

**Esempio del prof.** $\int_{-1}^2 f(x)\,dx$:
- $= \int_{-1}^0 f(x)\,dx + \int_0^2 f(x)\,dx = \int_{-1}^0 -x\,dx + \int_0^2 e^x\,dx$;
- $= \left[-\frac{x^2}{2}\right]_{-1}^0 + \left[e^x\right]_0^2$;
- $= \frac12 + e^2 - 1 = e^2 - \frac12$.

> [!question]- Prova: $f(x) = 1$ per $x < 1$ e $f(x) = 3$ per $x \ge 1$. Quanto vale $\int_0^3 f(x)\,dx$?
> Si spezza in $1$: $\int_0^1 1\,dx + \int_1^3 3\,dx = 1 + 6 = 7$.

### L'area del segmento di parabola (slide 41)

(<span class="src">1/12, slide 41, soluzione a mano alla pagina 9</span>.) Con l'integrale si ritrova il risultato di Archimede. La slide lo lascia «per casa», ma il prof lo svolge alla lavagna: sta anche negli esercizi.

> [!abstract] Area del segmento di parabola
> $f(x) = -\alpha x^2 + \beta$ con $\alpha, \beta > 0$. L'area del segmento di parabola sotto il grafico e sopra l'asse $x$ è pari ai $\frac43$ del triangolo inscritto.

**Leggila così**
- $\alpha, \beta > 0$: la parabola ha la concavità verso il basso e il vertice in $(0, \beta)$.
- Il grafico taglia l'asse $x$ in $\pm\sqrt{\beta/\alpha}$: sono gli estremi dell'integrale.
- Il triangolo inscritto ha per base l'asse tra i due zeri e per vertice il vertice della parabola: base $2\sqrt{\beta/\alpha}$, altezza $\beta$, area $\beta\sqrt{\beta/\alpha}$.

**Esempio del prof.** Con $a = \sqrt{\beta/\alpha}$, quindi $\alpha a^2 = \beta$:
- una primitiva è $F(x) = -\frac{\alpha}{3}x^3 + \beta x$;
- $\int_{-a}^{a} (-\alpha x^2 + \beta)\,dx = F(a) - F(-a) = 2F(a) = 2\left(-\frac{\alpha}{3}a^3 + \beta a\right)$;
- $\alpha a^3 = \beta a$, quindi $= 2\left(-\frac{\beta a}{3} + \beta a\right) = \frac43\,\beta a = \frac43\,\beta\sqrt{\frac{\beta}{\alpha}}$;
- il triangolo vale $\beta a$, quindi il rapporto è $\frac43$.

> [!question]- Prova: per $\alpha = 1$, $\beta = 4$ quanto vale l'area?
> Gli zeri sono $\pm 2$ e l'area vale $\frac43 \cdot 4 \cdot 2 = \frac{32}{3}$. Il triangolo ha area $2 \cdot 4 = 8$ e $\frac43 \cdot 8 = \frac{32}{3}$.

### Additività e valori assoluti (slide 42)

(<span class="src">1/12, slide 42, pagine 10-11</span>.) Quando l'integranda ha un valore assoluto si usa l'additività rispetto al dominio: $\int_a^b = \int_a^c + \int_c^b$, spezzando dove il segno cambia.

**Leggila così**
- Il valore assoluto è $|p| = p$ dove $p \ge 0$ e $|p| = -p$ dove $p < 0$: per toglierlo bisogna sapere dove $p$ cambia segno.
- Si cercano le radici di $p$ e si guarda il segno nell'intervallo di integrazione.
- Si integra con il segno giusto su ciascun pezzo. Il prof nota che $f(x)$ è continua, quindi integrabile.
- Lo stesso integrale compare nel libro (p. 272) con il polinomio scomposto, $\vert(x-1)(x+3)\vert$, perché $x^2 + 2x - 3 = (x-1)(x+3)$ e i segni si leggono subito dai due fattori.

**Esempio del prof.** $\int_0^2 |x^2 + 2x - 3|\,dx$:
- $p(x) = x^2 + 2x - 3$ ha radici $-3$ e $1$; è positiva per $x < -3$ e per $x > 1$, negativa tra $-3$ e $1$;
- su $[0, 2]$: $p \le 0$ in $[0, 1]$ e $p \ge 0$ in $[1, 2]$, quindi $\int_0^2 |p| = -\int_0^1 p + \int_1^2 p$;
- una primitiva di $p$ è $G(x) = \frac{x^3}{3} + x^2 - 3x$, e l'integrale diventa $-G(1) + G(0) + G(2) - G(1)$ (riga del prof, i due segni meno cerchiati);
- $G(0) = 0$, $G(1) = \frac13 + 1 - 3 = -\frac53$, $G(2) = \frac83 + 4 - 6 = \frac23$;
- il risultato è $\frac53 + 0 + \frac23 + \frac53 = 4$.

> [!question]- Prova: come si imposta $\int_0^3 |x - 1|\,dx$?
> $x - 1$ cambia segno in $1$: $-\int_0^1 (x - 1)\,dx + \int_1^3 (x - 1)\,dx = \frac12 + 2 = \frac52$.

### Sostituzione: la formula (slide 44)

(<span class="src">1/12, slide 44, esempio a mano alla pagina 14</span>.)

> [!abstract] Formula di integrazione per sostituzione
> Sia $f : I \to \mathbb{R}$, con $I \subset \mathbb{R}$ intervallo, e sia $F$ una primitiva di $f$ in $I$. Sia poi $\varphi : [a, b] \to I$ tale che $\varphi \in C^1([a, b])$. Per la regola di derivazione delle funzioni composte, $\forall x \in [a, b]$:
> $$
> \frac{d}{dx}F(\varphi(x)) = F'(\varphi(x))\,\varphi'(x) = f(\varphi(x))\,\varphi'(x).
> $$
> Questo dice che $F$ primitiva di $f \Longrightarrow F \circ \varphi$ primitiva di $(f \circ \varphi)\,\varphi'$, cioè
> $$
> \int f(\varphi(x))\,\varphi'(x)\,dx = F(\varphi(x)) + c.
> $$

**Leggila così**
- $\varphi$: una funzione di $x$ con derivata continua, che manda $[a, b]$ dentro $I$; è la «funzione interna».
- $f$: la funzione esterna, quella con primitiva nota $F$.
- $F \circ \varphi$: la composizione, $x \mapsto F(\varphi(x))$.
- $(f \circ \varphi)\,\varphi'$: l'integranda che compare quando si deriva la composizione.
- La tesi: se l'integranda ha la forma «funzione di $\varphi$ per la derivata di $\varphi$», la primitiva è $F(\varphi(x))$. È la regola della catena letta al contrario.

**Esempio del prof (pagina 14).** $\int \cos x\, e^{\sin x}\,dx$, con $\varphi(x) = \sin x$, $\varphi'(x) = \cos x$, $f(y) = e^y$, $F(y) = e^y$:
- $\frac{d}{dx}e^{\sin x} = \frac{d}{dx}(\sin x)\,e^{\sin x} = \cos x\,e^{\sin x}$;
- quindi $e^{\sin x}$ è primitiva di $\cos x\,e^{\sin x}$ e $\int \cos x\,e^{\sin x}\,dx = e^{\sin x} + c$.

> [!question]- Prova: $\int 2x\cos(x^2)\,dx$?
> $\varphi = x^2$, $\varphi' = 2x$, $f = \cos$: la primitiva è $\sin(x^2)$, quindi $\sin(x^2) + c$.

### Sostituzione: la scrittura con $t$ (slide 45)

(<span class="src">1/12, slide 45</span>.)

> [!abstract] Riscrittura della formula
> $$
> \int f(\varphi(x))\,\varphi'(x)\,dx = \int f(t)\,dt, \qquad \varphi(x) = t.
> $$
> Per calcolare l'integrale a primo membro, bisogna integrare la funzione $f$ rispetto alla variabile $y$ e successivamente sostituire a $y$ l'espressione $\varphi(x)$. **Nota**: a livello mnemonico, si opera la sostituzione $\varphi(x) = t$; derivando si ha $\varphi'(x) = \frac{dt}{dx}$, da cui $\varphi'(x)\,dx = dt$. Il significato rigoroso di questa manipolazione puramente formale è quello ricavato in precedenza.

**Leggila così**
- A sinistra c'è la variabile $x$, a destra la variabile $t$: cambiano la variabile e la funzione, il risultato è lo stesso.
- $\varphi(x) = t$: la sostituzione, si dà un nome nuovo alla funzione interna.
- $\varphi'(x)\,dx = dt$: è una regola per ricordarsi di far sparire $\varphi'$ insieme a $dx$. Il significato vero è la formula con $F(\varphi(x))$ della slide 44.
- La slide dice «rispetto alla variabile $y$» mentre la formula usa $t$: è lo stesso, è solo il nome della variabile.
- Si procede in tre passi: si individua $\varphi$ e si controlla che $\varphi'$ sia presente; si integra $f$ in $t$; si rimette $t = \varphi(x)$.

**Esempio.** $\int 2x\cos(x^2)\,dx$: $t = x^2$, $dt = 2x\,dx$, quindi $\int \cos t\,dt = \sin t + c = \sin(x^2) + c$.

> [!question]- Prova: nella sostituzione $t = \varphi(x)$, che fine fa il fattore $\varphi'(x)$?
> Viene assorbito da $dx$: $\varphi'(x)\,dx = dt$. Se $\varphi'$ non è presente nell'integranda (a meno di una costante) la sostituzione non va.

### Esempi: $e^{3x}$ e $xe^{x^2}$ (slide 46)

(<span class="src">1/12, slide 46</span>.) Il prof scrive $F(t) = F(\varphi(x))$ in cima: dopo aver integrato in $t$ si ritorna a $x$.

**Leggila così**
- Quando manca solo una costante davanti a $\varphi'$ si aggiusta moltiplicando e dividendo per quella costante. Se mancasse una funzione di $x$ non costante, la sostituzione non basterebbe.

**Esempio del prof.** $\int e^{3x}\,dx$, con $f(y) = e^y$, $F(y) = e^y$, $\varphi(x) = 3x$, $\varphi'(x) = 3$:
- manca il fattore $3$: si moltiplica e si divide, $\int e^{3x}\,dx = \frac13\int 3e^{3x}\,dx$;
- ora l'integranda è $f(\varphi(x))\varphi'(x)$, quindi $= \frac13\int f(\varphi(x))\varphi'(x)\,dx = \frac13\int e^t\,dt$, con $t = 3x$;
- $= \frac13 e^t = \frac13 e^{3x} + c$.

**Esempio del prof.** $\int xe^{x^2}\,dx$, con $\varphi(x) = x^2$, $\varphi'(x) = 2x$:
- $\int xe^{x^2}\,dx = \frac12\int 2xe^{x^2}\,dx = \frac12\int e^t\,dt$, con $t = x^2$;
- $= \frac12 e^t = \frac12 e^{x^2} + c$.

> [!question]- Prova: $\int \sin(5x)\,dx$?
> $\varphi = 5x$, $\varphi' = 5$: $\frac15\int 5\sin(5x)\,dx = \frac15\int \sin t\,dt = -\frac15\cos(5x) + c$.

### Esempio: $\frac{1}{1+\sqrt{x}}$ (slide 47)

(<span class="src">1/12, slide 47, pagine 17, 18 e 20</span>.) Qui la derivata non è già presente: bisogna produrla.

**Leggila così**
- $\varphi(x) = \sqrt{x}$, $\varphi'(x) = \frac{1}{2\sqrt{x}}$, $f(y) = \frac{1}{1+y}$ (definito per $x > 0$).
- Si scrive $\frac{1}{1+\sqrt{x}} = \frac{1}{1+\varphi(x)}$ e si moltiplica e divide per $\varphi'(x)$, così che $\varphi'\,dx$ diventi $dt$ e rimanga solo $\frac{1}{\varphi'(x)} = 2\sqrt{x} = 2t$.

**Esempio del prof.** $\int \frac{1}{1+\sqrt{x}}\,dx$:
- $\int \frac{\varphi'(x)}{1+\varphi(x)}\cdot\frac{dx}{\varphi'(x)}$, e il prof cerchia $\varphi'(x)\,dx$ con $2\sqrt{x}$ rimasto fuori;
- con $t = \varphi(x)$: $\int \frac{1}{1+t}\,(2t)\,dt = \int \frac{2t}{1+t}\,dt$;
- si riscrive $\frac{t}{1+t} = \frac{1+t-1}{1+t} = 1 - \frac{1}{1+t}$, quindi $= 2\left(\int 1\,dt - \int \frac{1}{1+t}\,dt\right) = 2t - 2\log|1+t| + c$;
- con $t = \sqrt{x}$: $2\sqrt{x} - 2\log(1 + \sqrt{x}) + c$ (il modulo si toglie perché $1 + \sqrt{x} > 0$).

> [!question]- Prova: dopo la sostituzione $t = \sqrt{x}$, perché compare il fattore $2t$?
> Perché $dt = \frac{1}{2\sqrt{x}}\,dx$, quindi $dx = 2\sqrt{x}\,dt = 2t\,dt$.

### Esempio: $x\sqrt{2x^2 + 1}$ (slide 47)

(<span class="src">1/12, slide 47, soluzione a pagina 19</span>.) La slide stampata dice $x^3\sqrt{2x^2+1}$, ma il prof ha cancellato l'esponente e risolve $x\sqrt{2x^2+1}$, che è l'integrale che si risolve in un passo. La versione con $x^3$ è negli esercizi.

**Leggila così**
- $\varphi(x) = 2x^2 + 1$, $\varphi'(x) = 4x$, $f(y) = \sqrt{y}$, $F(y) = \frac23\sqrt{y^3}$.
- L'integranda ha $x$, e $\varphi'$ è $4x$: manca solo la costante $4$.

**Esempio del prof.** $\int x\sqrt{2x^2+1}\,dx$:
- $= \frac14\int \sqrt{2x^2+1}\,\cdot 4x\,dx$, dove $4x\,dx = dt$ e $\sqrt{2x^2+1} = f(\varphi(x))$;
- $= \frac14\int \sqrt{t}\,dt = \frac14\cdot\frac23\sqrt{t^3} + c$;
- con $t = 2x^2 + 1$: $\frac16\sqrt{(2x^2+1)^3} + c$.

> [!question]- Prova: derivando $\frac16\sqrt{(2x^2+1)^3}$ si ritrova $x\sqrt{2x^2+1}$?
> Sì: $\frac16\cdot\frac32(2x^2+1)^{1/2}\cdot 4x = x\sqrt{2x^2+1}$.

### Sostituzione negli integrali definiti (slide 48)

(<span class="src">1/12, slide 48</span>.)

> [!abstract] Sostituzione negli integrali definiti
> Vale una formula analoga per gli integrali definiti:
> $$
> \int_a^b f(\varphi(x))\,\varphi'(x)\,dx = \int_{\varphi(a)}^{\varphi(b)} f(t)\,dt.
> $$

**Leggila così**
- $a, b$: gli estremi in $x$. $\varphi(a), \varphi(b)$: gli estremi nella nuova variabile $t$, cioè dove arriva $t$ quando $x$ va da $a$ a $b$.
- La tesi: si cambiano gli estremi insieme alla variabile, e poi **non** serve tornare a $x$.

**Esempio del prof.** $\int_0^{\pi/3}\sin(3x)\,dx$, con $\varphi(x) = 3x$:
- $= \frac13\int_0^{\pi/3} 3\sin(3x)\,dx = \frac13\int_{\varphi(0)}^{\varphi(\pi/3)}\sin t\,dt$;
- $\varphi(0) = 0$ e $\varphi(\pi/3) = \pi$, quindi $\frac13\int_0^\pi \sin t\,dt = \frac13\left[-\cos t\right]_0^\pi$;
- $= \frac13(1 + 1) = \frac23$.

> [!question]- Prova: $\int_0^2 x\,e^{x^2}\,dx$, quali sono gli estremi in $t = x^2$?
> $\varphi(0) = 0$ e $\varphi(2) = 4$. Quindi $\frac12\int_0^4 e^t\,dt = \frac{e^4 - 1}{2}$. Tenere $0$ e $2$ darebbe $\frac{e^2-1}{2}$, sbagliato.

### Esempio: $\frac{1}{e^x + e^{-x}}$ (slide 48, per casa)

(<span class="src">1/12, slide 48</span>, con il suggerimento $\varphi(x) = e^x$; soluzione del prof alla <span class="src">pagina 22</span>.)

**Leggila così**
- $\varphi(x) = e^x$, $\varphi'(x) = e^x$. La derivata non si vede subito: bisogna riscrivere l'integranda.
- $e^x + e^{-x} = e^{-x}\big((e^x)^2 + 1\big)$, quindi $\frac{1}{e^x + e^{-x}} = \frac{e^x}{(e^x)^2 + 1} = \frac{\varphi'(x)}{1 + \varphi(x)^2}$.
- La primitiva in $t$ è $\arctan t$ (tabella, slide 39).

**Esempio del prof.** $\int_0^1 \frac{1}{e^x + e^{-x}}\,dx$:
- $= \int_0^1 \frac{e^x}{(e^x)^2 + 1}\,dx = \int_0^1 \frac{\varphi'(x)\,dx}{1 + \varphi(x)^2}$, con $t = \varphi(x)$ e $dt = \varphi'(x)\,dx$;
- $\varphi(0) = e^0 = 1$ e $\varphi(1) = e$, quindi $\int_1^e \frac{dt}{1+t^2} = \arctan e - \arctan 1$;
- $\arctan 1 = \frac\pi4$, quindi il risultato è $\arctan e - \frac\pi4 \approx 0{,}433$.

**Errore del prof.** Sulla pagina il prof chiude con $\arctan e - \frac\pi2$, che vale circa $-0{,}35$: negativo per un integrale di una funzione positiva. Il valore giusto di $\arctan 1$ è $\frac\pi4$. Lo stesso integrale è svolto nel libro (p. 271, con la sostituzione inversa $x = \log t$) e dà $\arctan e - \frac\pi4$.

> [!question]- Prova: perché gli estremi diventano $1$ ed $e$?
> Perché $t = \varphi(x) = e^x$: per $x = 0$ si ha $t = e^0 = 1$, per $x = 1$ si ha $t = e$.

### La derivata logaritmica: $\int \frac{f'}{f}\,dx$ (slide 49)

(<span class="src">1/12, slide 49</span>.) Il prof annota $\varphi'(x)\,dx = dt$ sopra la frazione.

> [!abstract] Caso notevole
> Nell'esempio la sostituzione funziona perché riconosciamo a numeratore la derivata del denominatore: più in generale vale
> $$
> \int \frac{f'(x)}{f(x)}\,dx = \log|f(x)| + c.
> $$
> La formula si può dimostrare operando la sostituzione $f(x) = t$.

**Leggila così**
- $f'(x)$ a numeratore, $f(x)$ a denominatore: la funzione sotto la frazione è la derivata di quella che sta sotto.
- $f$ deve essere diversa da zero, perché compare al denominatore.
- La tesi: la primitiva è il logaritmo del valore assoluto del denominatore.

**Esempio del prof.** $\int \frac{2x + \cos x}{\sin x + x^2 + 1}\,dx$, con $\varphi(x) = \sin x + x^2 + 1$, $\varphi'(x) = 2x + \cos x$, $f(y) = \frac1y$:
- $= \int \frac{\varphi'(x)\,dx}{\varphi(x)} = \int \frac1t\,dt = \log|t| + c$, con $t = \varphi(x)$;
- si ritorna a $x$: $\log|x^2 + \sin x + 1| + c$;
- il modulo si toglie perché $x^2 + \sin x + 1 > 0$: da $\sin x \ge -1$ segue $x^2 + \sin x + 1 \ge x^2 \ge 0$, e l'uguaglianza a $0$ richiederebbe insieme $x = 0$ e $\sin x = -1$, che è impossibile (in $x = 0$ la somma vale $1$). Il prof scrive $\log(x^2 + \sin x + 1) + c$.

> [!question]- Prova: $\int \frac{2x}{x^2 + 1}\,dx$?
> Il numeratore è la derivata del denominatore: $\log(x^2 + 1) + c$ (il modulo è inutile, $x^2 + 1 > 0$).

### La potenza: $\int f^\alpha f'\,dx$ (slide 50)

(<span class="src">1/12, slide 50</span>.)

> [!abstract] Caso notevole
> L'esempio precedente è un caso particolare del seguente risultato generale:
> $$
> \int \big(f(x)\big)^\alpha f'(x)\,dx = \frac{\big(f(x)\big)^{\alpha+1}}{\alpha+1} + c \qquad (\alpha \neq -1).
> $$
> La formula si può dimostrare operando la sostituzione $f(x) = t$.

**Leggila così**
- $f^\alpha$: una potenza della funzione $f$, con esponente $\alpha$ qualsiasi tranne $-1$.
- $f'$: la derivata di $f$, che deve essere presente come fattore.
- La tesi: è la regola della potenza della tabella, con $f(x)$ al posto di $x$. Il caso $\alpha = -1$ è quello della slide 49.

**Esempio del prof.** $\int \sin^2 x\cos x\,dx$, con $\varphi(x) = \sin x$, $\varphi'(x) = \cos x$, $f(y) = y^2$, $F(y) = \frac{y^3}{3}$:
- $= \int f(\varphi(x))\varphi'(x)\,dx = \int t^2\,dt = \frac{t^3}{3} + c$, con $t = \sin x$;
- $= \frac{(\sin x)^3}{3} + c$.

> [!question]- Prova: $\int \frac{\cos x}{\sin^2 x}\,dx$?
> $\frac{\cos x}{\sin^2 x} = (\sin x)^{-2}\cos x$ con $\alpha = -2$: $\frac{(\sin x)^{-1}}{-1} = -\frac{1}{\sin x} + c$.

### Esempio: $\tan x$ (slide 51)

(<span class="src">1/12, slide 51, prima parte</span>.)

**Leggila così**
- $\tan x = \frac{\sin x}{\cos x}$ e $\sin x = -\frac{d}{dx}(\cos x)$: il numeratore è la derivata del denominatore, con il segno cambiato.
- Si pone $\varphi(x) = \cos x$, quindi $\varphi'(x) = -\sin x$.

**Esempio del prof.** $\int \tan x\,dx$:
- $= \int \frac{-\varphi'(x)}{\varphi(x)}\,dx = -\int \frac{\varphi'(x)}{\varphi(x)}\,dx$ (il segno meno esce dall'integrale);
- $= -\log|\varphi(x)| + c = -\log|\cos x| + c$.

La formula vale su ogni intervallo in cui $\cos x \neq 0$.

> [!question]- Prova: $\int \tan(2x)\,dx$?
> $\varphi = \cos 2x$, $\varphi' = -2\sin 2x$: $\tan(2x) = \frac{\sin 2x}{\cos 2x} = -\frac12\cdot\frac{\varphi'}{\varphi}$, quindi $-\frac12\log|\cos 2x| + c$.

### Esempio: $\frac{1}{x\sqrt{1 - \log^2 x}}$, due tentativi (slide 51)

(<span class="src">1/12, slide 51, seconda parte, pagine 26-27</span>.) Qui la scelta di $\varphi$ conta: il prof prova prima una strada che non porta a niente e poi quella buona. Il dominio è $x > 0$ con $|\log x| < 1$, cioè $\frac1e < x < e$.

**Leggila così**
- Prima osservazione del prof: $\frac1x = \frac{d}{dx}\log x$, quindi la derivata di $\log x$ è già nell'integranda.
- Primo tentativo, $\varphi(x) = 1 - \log x$, $\varphi'(x) = -\frac1x$: $1 - \log^2 x = (1 - \log x)(1 + \log x) = \varphi(2 - \varphi)$. L'integranda è $\frac{1}{x}\cdot\frac{1}{\sqrt\varphi\,\sqrt{2-\varphi}}$ e l'integrale diventa $-\int \frac{1}{\sqrt{t}}\cdot\frac{1}{\sqrt{2-t}}\,dt$. Il prof si ferma («...»): non è una forma della tabella.
- Secondo tentativo, $\varphi(x) = \log x$, $\varphi'(x) = \frac1x$, $f(y) = \frac{1}{\sqrt{1-y^2}}$: l'integranda è proprio $f(\varphi(x))\varphi'(x)$.

**Esempio del prof (secondo tentativo).**
- $\int \frac{1}{x\sqrt{1-\log^2 x}}\,dx = \int f(\varphi(x))\varphi'(x)\,dx = \int \frac{1}{\sqrt{1-t^2}}\,dt$, con $t = \log x$;
- $= \arcsin t + c = \arcsin(\log x) + c$ (tabella, slide 39).

> [!question]- Prova: nel primo tentativo, perché ci si ferma?
> Perché $\int \frac{dt}{\sqrt{t}\sqrt{2-t}}$ non compare nella tabella e non ha una forma $f'/f$ o $f^\alpha f'$ riconoscibile. Quando una sostituzione porta a un integrale peggiore o non riconoscibile, si cambia $\varphi$.

### Simmetrie negli integrali (slide 52)

(<span class="src">1/12, slide 52</span>.)

> [!abstract] Simmetrie negli integrali
> Sia $f : [-a, a] \to \mathbb{R}$ definita in un intervallo simmetrico rispetto all'origine.
> - Se $f$ è **pari**, cioè $f(-x) = f(x)$, allora $\int_{-a}^a f(x)\,dx = 2\int_0^a f(x)\,dx$.
> - Se $f$ è **dispari**, cioè $f(-x) = -f(x)$, allora $\int_{-a}^a f(x)\,dx = 0$.

**Leggila così**
- Intervallo simmetrico: $[-a, a]$, con lo stesso $a$ a destra e a sinistra dell'origine.
- Pari: il grafico è simmetrico rispetto all'asse $y$, quindi l'area a sinistra è uguale a quella a destra e si raddoppia quella da $0$ a $a$.
- Dispari: il grafico è simmetrico rispetto all'origine, quindi l'area a sinistra ha il segno opposto a quella a destra e si cancellano.
- La slide dice solo «definita»: serve anche che $f$ sia integrabile.

**Esempio.** $\int_{-2}^2 x^2\,dx$: $x^2$ è pari, quindi $2\int_0^2 x^2\,dx = 2\cdot\frac83 = \frac{16}{3}$. $\int_{-1}^1 x^3\,dx$: $x^3$ è dispari, quindi $0$ senza calcoli.

> [!note]- Dimostrazione (slide)
> $\int_{-a}^a f = \int_{-a}^0 f + \int_0^a f$. Nel primo pezzo si sostituisce $x = -t$: $\int_{-a}^0 f(x)\,dx = -\int_a^0 f(-t)\,dt = \int_0^a f(-t)\,dt$. Quindi $\int_{-a}^a f(x)\,dx = \int_0^a f(-t)\,dt + \int_0^a f(t)\,dt$. Se $f$ è pari i due integrali sono uguali (si ottiene $2\int_0^a f$); se è dispari $f(-t) = -f(t)$ e si cancellano.

> [!question]- Prova: $\int_{-\pi}^{\pi} x\cos x\,dx$?
> $x\cos x$ è dispari (prodotto di dispari per pari), quindi vale $0$.

### Integrazione per parti, la formula (slide 54)

(<span class="src">1/12, slide 54</span>.) Dalla regola del prodotto. Il prof annota che $f\cdot g$ è primitiva di $(fg)'$.

> [!abstract] Formula di integrazione per parti
> Siano $f, g : [a, b] \to \mathbb{R}$ funzioni di classe $C^1$ in $[a, b]$. Integrando l'uguaglianza $(fg)' = f'g + fg'$ in $[a, b]$ otteniamo
> $$
> \int_a^b (f(x)g(x))'\,dx = \int_a^b f'(x)g(x)\,dx + \int_a^b f(x)g'(x)\,dx.
> $$
> Abbiamo ottenuto la formula di integrazione per parti:
> $$
> \int_a^b f(x)g'(x)\,dx = \big[f(x)g(x)\big]_a^b - \int_a^b g(x)f'(x)\,dx.
> $$
> Vale una formula analoga per l'integrale indefinito:
> $$
> \int f(x)g'(x)\,dx = f(x)g(x) - \int g(x)f'(x)\,dx.
> $$

**Leggila così**
- $f, g \in C^1$: derivabili con derivata continua, così $f'g$ e $fg'$ sono continue e integrabili.
- $(fg)' = f'g + fg'$: la regola di Leibniz per la derivata del prodotto.
- $[fg]_a^b$: il termine «già integrato», il prodotto delle due funzioni calcolato agli estremi: è il primo membro della prima riga, per la formula fondamentale, perché $fg$ è primitiva di $(fg)'$.
- La tesi: per integrare un prodotto $f\cdot g'$ si passa a $g\cdot f'$, in cui si è derivato $f$ e integrato $g'$: si scambia un integrale con un altro, sperando più semplice.

**Esempio.** $\int_0^1 xe^x\,dx$, con $f(x) = x$, $g'(x) = e^x$, quindi $f'(x) = 1$ e $g(x) = e^x$:
- $= [xe^x]_0^1 - \int_0^1 e^x\cdot 1\,dx$;
- $= e - 0 - (e - 1) = 1$.

> [!question]- Prova: nella formula per parti, quale tra $f$ e $g'$ si deriva e quale si integra?
> $f$ si deriva (passa a $f'$) e $g'$ si integra (passa a $g$).

### Esempio per parti: $x\sin x$ (slide 55)

(<span class="src">1/12, slide 55</span>.) Sopra la formula il prof scrive «FUNZIONE» sopra $f$ e «DERIVATA» sopra $g'$.

**Leggila così**
- $f$ è la parte che si deriva (la «funzione»), $g'$ è quella di cui si cerca una primitiva (la «derivata», perché è la derivata di $g$).
- Il prof annota la primitiva di $\sin x$: «la primitiva di $\sin x$ è $-\cos x$, cioè $g(x) = -\cos x$».
- Scelta: $f(x) = x$ e $g'(x) = \sin x$, quindi $f'(x) = 1$ e $g(x) = -\cos x$. Derivare $x$ lo semplifica ($x$ diventa $1$).

**Esempio del prof.** Una primitiva di $x\sin x$:
- $\int x\sin x\,dx = x\cdot(-\cos x) - \int(-\cos x)\cdot 1\,dx$;
- $= -x\cos x + \int\cos x\,dx$;
- $= -x\cos x + \sin x + c$.

**Verifica del prof.** $\frac{d}{dx}(-x\cos x + \sin x) = -\cos x + x\sin x + \cos x = x\sin x$. Il prof la scrive a mano sotto l'esempio.

> [!question]- Prova: $\int x\cos x\,dx$?
> $f = x$, $g' = \cos x$, $g = \sin x$: $x\sin x - \int\sin x\,dx = x\sin x + \cos x + c$.

### La scelta opposta di $f$ e $g'$, e la regola LPET (slide 56)

(<span class="src">1/12, slide 56 e pagina 33</span>.)

**Leggila così**
- La domanda della slide: se avessimo scelto $f(x) = \sin x$ e $g'(x) = x$? Allora $f'(x) = \cos x$ e $g(x) = \frac12 x^2$.
- Si applica la formula e si ottiene un integrale in cui compare $x^2\cos x$: il grado del polinomio **sale** da $1$ a $2$, e l'integrale è più difficile di quello di partenza (il prof scrive «...???»).
- Regola pratica del prof, a pagina 33: **L P E T**, con le sigle sotto le lettere: Logaritmo, Polinomio, Esponenziale, Trigonometrica, e la freccia $f \to g'$. Si legge: tra i due fattori, quello che sta prima nella lista fa da $f$ (si deriva), quello che sta dopo fa da $g'$ (si integra). È la lettura più naturale della freccia, che la pagina non spiega a parole.

**Esempio del prof.** Scelta opposta per $\int x\sin x\,dx$, con $g'(x) = x$, $g(x) = \frac12 x^2$, $f(x) = \sin x$, $f'(x) = \cos x$:
- $= \sin x\cdot\frac12 x^2 - \int\frac12 x^2\cos x\,dx$;
- $= \frac12 x^2\sin x - \frac12\int x^2\cos x\,dx = \dots\;???$ (peggio di prima).

**Applicazione di LPET.** In $x\sin x$ il polinomio $x$ (P) viene prima della trigonometrica $\sin x$ (T): $f = x$, $g' = \sin x$, come nella slide 55. In $xe^x$: P prima di E, quindi $f = x$, $g' = e^x$.

> [!question]- Prova: in $\int x e^x\,dx$ che cosa si prende come $f$ e come $g'$?
> $f = x$ (polinomio, prima nella lista, derivando scende di grado) e $g' = e^x$ (esponenziale, si integra senza fatica). Si ottiene $xe^x - e^x + c$.

## Dal libro

Integrazioni dal libro (Bramanti-Pagani-Salsa, capitolo 6, §5.1 e §5.3, tabella a p. 367-368), per ciò che le slide saltano o enunciano e basta. Il lessico è quello del prof; il libro lo completa. Le funzioni razionali, trigonometriche e irrazionali hanno una nota a parte.

### Il simbolo $\int f$ indica anche una primitiva sola (libro, p. 269)

> [!abstract] Integrale indefinito, secondo il libro
> L'insieme di tutte le primitive di $f$ si chiama integrale indefinito e si indica con $\int f(x)\,dx$. Lo stesso simbolo si usa talvolta per indicare una particolare primitiva di $f$. L'integrale definito $\int_a^b f(x)\,dx$ è invece un numero, mentre l'indefinito è un insieme di funzioni (oppure una qualunque di esse).

**Leggila così**
- Il prof definisce $\int f$ come insieme (slide 36). Il libro accetta in più un uso abbreviato: nei conti, $\int x\,dx = \frac{x^2}{2}$ può voler dire «una primitiva è $\frac{x^2}{2}$».
- Quando il risultato è la risposta a un esercizio sull'integrale indefinito, la costante $+c$ si scrive sempre.

**Esempio (libro).** $\int x^2\,dx = \frac{x^3}{3} + c$: una primitiva è $\frac{x^3}{3}$, e tutte le altre si ottengono sommando una costante.

> [!question]- Prova: in una risposta a «calcolare $\int \cos x\,dx$» basta scrivere $\sin x$?
> No: l'integrale indefinito è l'insieme delle primitive, quindi la risposta è $\sin x + c$. Senza $c$ si sta indicando una sola primitiva.

### La linearità dell'integrale indefinito (libro, p. 270)

La slide 40 la usa senza enunciarla. Il libro la chiama integrazione per scomposizione.

> [!abstract] Integrazione per scomposizione
> Se $f$ e $g$ hanno primitiva in un intervallo $I$ e $\alpha, \beta \in \mathbb{R}$, allora
> $$
> \int \big[\alpha f(x) + \beta g(x)\big]\,dx = \alpha\int f(x)\,dx + \beta\int g(x)\,dx.
> $$

**Leggila così**
- $\alpha, \beta$: due numeri fissi. Solo i numeri escono dall'integrale, non le funzioni di $x$.
- L'uguaglianza è tra insiemi di primitive: le costanti arbitrarie dei due integrali a destra si raccolgono in una sola $c$.
- La tesi: per integrare una combinazione lineare si integrano i pezzi uno alla volta. È la linearità della derivata, letta al contrario.

> [!note]- Dimostrazione
> Siano $F$ una primitiva di $f$ e $G$ una primitiva di $g$, cioè $F' = f$ e $G' = g$. Per la linearità della derivata (slide 18 della lezione sulle derivate), $(\alpha F + \beta G)' = \alpha F' + \beta G' = \alpha f + \beta g$. Quindi $\alpha F + \beta G$ è una primitiva di $\alpha f + \beta g$. Le altre primitive differiscono per una costante (slide 35), e questo è il membro di destra con le costanti raccolte.

**Esempio (libro, p. 270).** $\int (4x^2 + 5x + 1)\,dx = 4\int x^2\,dx + 5\int x\,dx + \int 1\,dx = \frac43 x^3 + \frac52 x^2 + x + c$.

> [!question]- Prova: $\int (6x^2 - 4x + 3)\,dx$?
> $6\cdot\frac{x^3}{3} - 4\cdot\frac{x^2}{2} + 3x + c = 2x^3 - 2x^2 + 3x + c$.

### Le altre righe della tabella delle primitive (libro, p. 269 e 367)

Il libro dà una tabella più lunga di quella della slide 39. Le righe in più si verificano tutte derivando. Si ricorda che $\tanh x = \frac{\sinh x}{\cosh x}$ e $\coth x = \frac{\cosh x}{\sinh x}$ (il libro scrive $\mathrm{Sh}$, $\mathrm{Ch}$, $\mathrm{Th}$, $\mathrm{Cth}$ e $\mathrm{tg}$, $\mathrm{cotg}$).

| $f(x)$ | $\int f(x)\,dx$ | dove vale |
| --- | --- | --- |
| $\tan x$ | $-\log\vert\cos x\vert + c$ | ogni intervallo con $\cos x \neq 0$ (slide 51) |
| $\cot x$ | $\log\vert\sin x\vert + c$ | ogni intervallo con $\sin x \neq 0$ |
| $\frac{1}{(\sin x)^2}$ | $-\cot x + c$ | ogni intervallo con $\sin x \neq 0$ |
| $\sinh x$ | $\cosh x + c$ | $\mathbb{R}$ |
| $\cosh x$ | $\sinh x + c$ | $\mathbb{R}$ |
| $\tanh x$ | $\log(\cosh x) + c$ | $\mathbb{R}$ |
| $\coth x$ | $\log\vert\sinh x\vert + c$ | ogni semiretta, $x \neq 0$ |
| $\frac{1}{(\cosh x)^2}$ | $\tanh x + c$ | $\mathbb{R}$ |
| $\frac{1}{(\sinh x)^2}$ | $-\coth x + c$ | ogni semiretta, $x \neq 0$ |
| $\frac{1}{1-x^2}$ | $\frac12\log\left\vert\frac{1+x}{1-x}\right\vert + c$ | ogni intervallo che non contiene $\pm 1$ |
| $\frac{1}{\sqrt{1+x^2}}$ | $\log\big(x + \sqrt{1+x^2}\big) + c$ | $\mathbb{R}$ |
| $\frac{1}{\sqrt{x^2-1}}$ | $\log\left\vert x + \sqrt{x^2-1}\right\vert + c$ | $\vert x\vert > 1$ |

**Leggila così**
- $\cosh x > 0$ sempre, quindi in $\log(\cosh x)$ il modulo non serve. Nelle righe con $\sin x$ o $\sinh x$ il modulo serve, perché il segno cambia.
- Il libro scrive $1/(1-x^2)$ con due formule, $\frac12\log\frac{1+x}{1-x}$ per $\vert x\vert < 1$ e $\frac12\log\frac{x+1}{x-1}$ per $\vert x\vert > 1$. Con il modulo si scrive una formula sola, perché $\frac{x+1}{x-1} = -\frac{1+x}{1-x}$ ha lo stesso valore assoluto.
- $\log\big(x + \sqrt{1+x^2}\big)$ è la funzione inversa di $\sinh$ (nota [Funzioni elementari](/uni/analisi-1/funzioni-elementari/)): la sua derivata è $\frac{1}{\sqrt{1+x^2}}$.
- Come si arriva alle righe con $\frac{1}{1-x^2}$ e con le radici (fratti semplici, sostituzioni) non è in questa nota.

**Errore del libro.** La tabella di p. 367 stampa $-\log\vert\sin x\vert$ per $\cot x$. Il segno è sbagliato: $\int \cot x\,dx = \int \frac{\cos x}{\sin x}\,dx = \log\vert\sin x\vert + c$, perché il numeratore è la derivata del denominatore, senza segno meno (la tabella della slide 51 ha il meno per $\tan x$, dove $(\cos x)' = -\sin x$). Verificato derivando: $(\log\vert\sin x\vert)' = \cot x$.

> [!question]- Prova: $\int \frac{1}{(\cosh x)^2}\,dx$ e $\int \tanh x\,dx$?
> $\tanh x + c$ (tabella). $\tanh x = \frac{\sinh x}{\cosh x}$ e $(\cosh x)' = \sinh x$, quindi $\log(\cosh x) + c$.

### Le due forme composte con $\arctan$ e $\arcsin$ (libro, p. 368)

Il libro riassume in una tabella le forme composte. Le prime due sono le slide 49 e 50. Le altre due seguono dalla stessa sostituzione $t = f(x)$.

> [!abstract] Forme composte
> Con $f$ derivabile (e $f'$ presente come fattore):
> - $\int f^\alpha f'\,dx = \frac{f^{\alpha+1}}{\alpha+1} + c$ per $\alpha \neq -1$; $\int \frac{f'}{f}\,dx = \log\vert f\vert + c$;
> - $\int \frac{f'}{1+f^2}\,dx = \arctan f + c$; $\int \frac{f'}{\sqrt{1-f^2}}\,dx = \arcsin f + c$.

**Leggila così**
- Le ultime due sono le righe $\frac{1}{1+t^2}$ e $\frac{1}{\sqrt{1-t^2}}$ della tabella con $t = f(x)$ e $dt = f'(x)\,dx$.
- Il fattore $f'$ deve esserci, al più a meno di una costante (che si aggiusta moltiplicando e dividendo).

**Esempio.** $\int \frac{e^x}{1 + e^{2x}}\,dx$: con $f = e^x$ e $f' = e^x$ si ha $1 + e^{2x} = 1 + f^2$, quindi la primitiva è $\arctan(e^x) + c$. È la stessa funzione di $\frac{1}{e^x + e^{-x}}$ della slide 48, che infatti vale $\frac{e^x}{e^{2x} + 1}$. Un altro: $\int \frac{2}{\sqrt{1 - 4x^2}}\,dx$ con $f = 2x$, $f' = 2$, $f^2 = 4x^2$ dà $\arcsin(2x) + c$.

> [!question]- Prova: $\int \frac{\cos x}{1 + \sin^2 x}\,dx$?
> $f = \sin x$, $f' = \cos x$: $\arctan(\sin x) + c$.

### Sostituzione negli integrali definiti: ipotesi e ordine degli estremi (libro, p. 270)

La slide 48 enuncia la formula senza ipotesi. Il libro le dà e precisa come si leggono gli estremi.

> [!abstract] Sostituzione nell'integrale definito, con le ipotesi
> Sia $G$ una primitiva di $f$ in un intervallo $I$ (si suppone $f$ continua). Sia $\varphi : [a, b] \to \mathbb{R}$ derivabile con continuità, cioè di classe $C^1$, con $\varphi([a, b]) \subset I$. Allora
> $$
> \int_a^b f(\varphi(x))\,\varphi'(x)\,dx = \int_{\varphi(a)}^{\varphi(b)} f(t)\,dt.
> $$
> Le scritture $\varphi(a)$ e $\varphi(b)$ sono, in quest'ordine, gli estremi del nuovo integrale, anche se $\varphi(a) > \varphi(b)$.

**Leggila così**
- $\varphi([a, b]) \subset I$: quando $x$ percorre $[a, b]$, la variabile $t = \varphi(x)$ resta dentro $I$, dove $f$ è definita. Senza questa condizione $f(\varphi(x))$ non ha senso.
- $\varphi \in C^1$: la derivata $\varphi'$ è continua, quindi l'integranda $f(\varphi)\varphi'$ è continua e integrabile.
- Se $\varphi$ è decrescente, il primo estremo nuovo è più grande del secondo: l'integrale si calcola lo stesso, come $G(\varphi(b)) - G(\varphi(a))$, e vale il segno che porta con sé l'ordine.

> [!note]- Dimostrazione
> Per la slide 44, $G \circ \varphi$ è una primitiva di $f(\varphi(x))\,\varphi'(x)$ in $[a, b]$. Questa funzione è continua, quindi per la formula fondamentale (slide 37) $\int_a^b f(\varphi(x))\varphi'(x)\,dx = G(\varphi(b)) - G(\varphi(a))$. Ma $G$ è anche primitiva di $f$ in $I$ e $\varphi(a), \varphi(b) \in I$, quindi sempre per la formula fondamentale $\int_{\varphi(a)}^{\varphi(b)} f(t)\,dt = G(\varphi(b)) - G(\varphi(a))$. I due numeri coincidono.

**Esempio con $\varphi$ decrescente.** $\int_0^{\pi/2} \cos^2 x\,\sin x\,dx$ con $\varphi(x) = \cos x$, $\varphi'(x) = -\sin x$:
- $\varphi(0) = 1$ e $\varphi\left(\frac\pi2\right) = 0$, quindi gli estremi in $t$ sono $1$ e $0$, in quest'ordine;
- $\sin x\,dx = -dt$, quindi l'integrale è $\int_1^0 t^2\cdot(-dt) = -\left[\frac{t^3}{3}\right]_1^0 = -\left(0 - \frac13\right) = \frac13$.

> [!question]- Prova: $\int_0^\pi \sin x\cos x\,dx$, quali sono gli estremi in $t = \sin x$ e quanto vale?
> $\varphi(0) = \sin 0 = 0$ e $\varphi(\pi) = \sin\pi = 0$: gli estremi coincidono, quindi $\int_0^0 t\,dt = 0$. Si ritrova derivando: $\frac{\sin 2x}{2}$ è una primitiva e vale $0$ in $0$ e in $\pi$.

### Sostituzione inversa $x = g(t)$: quando si può tornare a $x$ (precisazione, non dal libro)

Negli esercizi si usa spesso la sostituzione nell'altro verso, $x = g(t)$ (per esempio $x = t^2$, $x = t^6$, $x = \log t$). La formula della slide 44 non la copre direttamente, perché poi bisogna tornare dalla $t$ alla $x$.

> [!abstract] Sostituzione $x = g(t)$ nell'integrale indefinito
> Siano $J$ e $I$ intervalli e $g : J \to I$ di classe $C^1$, biiettiva, con $g'(t) \neq 0$ per ogni $t \in J$. Se $H$ è una primitiva di $f(g(t))\,g'(t)$ in $J$, allora $H \circ g^{-1}$ è una primitiva di $f$ in $I$.

**Leggila così**
- $g$ biiettiva: a ogni $x \in I$ corrisponde una sola $t \in J$, quindi si può tornare indietro con $g^{-1}$.
- $g' \neq 0$: serve perché l'inversa sia derivabile (slide sulla derivata della funzione inversa).
- La tesi: si integra in $t$ e nel risultato si sostituisce $t = g^{-1}(x)$.

> [!note]- Dimostrazione
> Per la derivata dell'inversa, $g^{-1}$ è derivabile e $(g^{-1})'(x) = \frac{1}{g'(g^{-1}(x))}$. Per la regola della catena $(H \circ g^{-1})'(x) = H'(g^{-1}(x))\cdot (g^{-1})'(x)$. Poiché $H' = f(g(t))\,g'(t)$, in $t = g^{-1}(x)$ vale $H'(g^{-1}(x)) = f(x)\,g'(g^{-1}(x))$. Quindi $(H \circ g^{-1})'(x) = f(x)\,g'(g^{-1}(x))\cdot\frac{1}{g'(g^{-1}(x))} = f(x)$.

**Esempio.** $\int \frac{1}{1 + \sqrt{x}}\,dx$ con $x = t^2$, $t > 0$: $g(t) = t^2$ è biiettiva da $(0, +\infty)$ in sé e $g'(t) = 2t \neq 0$. Allora $dx = 2t\,dt$ e $\int \frac{2t}{1+t}\,dt = 2t - 2\log(1+t)$; con $t = g^{-1}(x) = \sqrt{x}$ si ritrova $2\sqrt{x} - 2\log(1 + \sqrt{x}) + c$, il risultato della slide 47. Per gli integrali definiti non serve tornare a $x$: si cambiano gli estremi.

> [!question]- Prova: $x = t^2$ con $t \in \mathbb{R}$ va bene per tornare a $t$?
> No: $t^2$ non è iniettiva su $\mathbb{R}$ ($t$ e $-t$ danno lo stesso $x$). Si restringe a $t > 0$ (inversa $\sqrt{x}$) oppure a $t < 0$ (inversa $-\sqrt{x}$).

### Un esempio del libro per $\int f^\alpha f'\,dx$ (libro, p. 271)

**Esempio (libro).** $\int x^2\sqrt[3]{2 + x^3}\,dx$:
- $f(x) = 2 + x^3$ e $f'(x) = 3x^2$, $\alpha = \frac13$;
- manca il fattore $3$: $\int x^2(2 + x^3)^{1/3}\,dx = \frac13\int (2 + x^3)^{1/3}\cdot 3x^2\,dx$;
- la formula dà $\frac13\cdot\frac{(2+x^3)^{4/3}}{4/3} + c = \frac14(2 + x^3)^{4/3} + c$.

> [!question]- Prova: $\int x(1 + x^2)^5\,dx$?
> $f = 1 + x^2$, $f' = 2x$: $\frac12\cdot\frac{(1+x^2)^6}{6} + c = \frac{(1+x^2)^6}{12} + c$.

### Simmetrie: parità dei prodotti e un esempio con il modulo (libro, p. 271-272)

Il libro enuncia le simmetrie per $f$ **continua** su $[-k, k]$, con la stessa figura delle aree: a sinistra e a destra dell'origine, uguali per $f$ pari, opposte per $f$ dispari (slide 52 usa «definita» e basta; continua è una condizione sufficiente per essere integrabile).

**Leggila così**
- Per riconoscere la parità di un prodotto non serve riscriverlo: pari per pari è pari, dispari per dispari è pari, pari per dispari è dispari. Perché $(fg)(-x) = f(-x)g(-x)$ e i segni si moltiplicano: $(+)(+)$ e $(-)(-)$ danno $+$, $(+)(-)$ dà $-$.
- Una somma di una pari e una dispari si tratta pezzo per pezzo (slide 52 applicata ai due addendi).

**Esempio (libro).** $\int_{-1}^1 e^{-\vert x\vert}\,dx$: $e^{-\vert x\vert}$ è pari, quindi $= 2\int_0^1 e^{-\vert x\vert}\,dx$. Su $[0, 1]$ si ha $\vert x\vert = x$, quindi $2\int_0^1 e^{-x}\,dx = 2\left[-e^{-x}\right]_0^1 = 2 - \frac2e$. La simmetria ha ridotto l'integrale a $[0, 1]$ e questo ha tolto il valore assoluto, rendendo possibile la primitiva.

> [!question]- Prova: $\int_{-1}^1 (x^3 + \vert x\vert)\,dx$?
> $x^3$ è dispari e dà $0$. $\vert x\vert$ è pari e dà $2\int_0^1 x\,dx = 1$. Totale $1$.

### Più valori assoluti nello stesso integrale (libro, p. 272-273)

**Leggila così**
- Regola generale del libro: per integrare una funzione con uno o più valori assoluti si spezza l'intervallo in sottointervalli, in modo che su ciascuno l'argomento di ogni valore assoluto abbia segno costante, e quindi si possa scrivere l'integranda senza moduli.
- I punti di rottura sono le radici di tutti gli argomenti dei moduli che cadono dentro l'intervallo di integrazione.
- Il libro svolge lo stesso integrale della slide 42, $\int_0^2 \vert x^2 + 2x - 3\vert\,dx = \int_0^2\vert(x-1)(x+3)\vert\,dx$, e lo spezza in $[0, 1]$ e $[1, 2]$.

**Conflitto libro/prof.** Il libro chiude con $\frac53 + \left(\frac23 + \frac53\right) = \frac{10}{3}$. Il conto del primo pezzo, $\frac53$, è giusto; nel secondo pezzo $\frac23 + \frac53$ fa $\frac73$ e non $\frac53$, e il totale è $\frac53 + \frac73 = 4$, come nella slide 42. Il libro sbaglia l'addizione finale (verificato con sympy: $\int_0^2\vert x^2 + 2x - 3\vert\,dx = 4$).

**Esempio con due moduli.** $\int_0^3 (\vert x - 1\vert + \vert x - 2\vert)\,dx$. I punti di rottura sono $1$ e $2$:
- su $[0, 1]$: $(1 - x) + (2 - x) = 3 - 2x$, integrale $\left[3x - x^2\right]_0^1 = 2$;
- su $[1, 2]$: $(x - 1) + (2 - x) = 1$, integrale $1$;
- su $[2, 3]$: $(x - 1) + (x - 2) = 2x - 3$, integrale $\left[x^2 - 3x\right]_2^3 = 0 - (4 - 6) = 2$;
- somma: $2 + 1 + 2 = 5$.

> [!question]- Prova: $\int_0^2 (\vert x\vert + \vert x - 1\vert)\,dx$?
> Rottura in $1$ ($\vert x\vert = x$ su $[0, 2]$). Su $[0, 1]$: $x + (1 - x) = 1$, integrale $1$. Su $[1, 2]$: $x + (x - 1) = 2x - 1$, integrale $\left[x^2 - x\right]_1^2 = 2$. Totale $3$.

### Per parti: forma differenziale e ipotesi (libro, p. 277-278)

> [!abstract] Integrazione per parti (libro)
> Se $f$ e $g$ sono derivabili, vale la formula (5.5)
> $$
> \int f(x)g'(x)\,dx = f(x)g(x) - \int f'(x)g(x)\,dx.
> $$
> Con il differenziale, $dg = g'(x)\,dx$ e $df = f'(x)\,dx$, si scrive in forma più sintetica (5.6)
> $$
> \int f\,dg = fg - \int g\,df.
> $$
> In $\int f\,dg$ il libro chiama $f$ il **fattore finito** e $dg$ il **fattore differenziale**.

**Leggila così**
- Fattore finito: quello che si deriva e che esce «fuori dall'integrale» moltiplicato per $g$. Fattore differenziale: quello di cui si cerca una primitiva $g$.
- Il libro chiede solo che $f$ e $g$ siano derivabili; il prof, per essere sicuro che $f'g$ e $fg'$ siano continue e quindi integrabili, chiede $C^1$ (slide 54). Si resta con $C^1$.
- La (5.6) è la stessa (5.5): $g'(x)\,dx$ e $f'(x)\,dx$ sono solo un modo di ricordare chi si deriva e chi si integra.

> [!note]- Dimostrazione
> Per la regola di Leibniz $(fg)' = f'g + fg'$, quindi $fg' = (fg)' - f'g$. Si integra entrambi i membri. $fg$ è una primitiva di $(fg)'$, quindi $\int (fg)'\,dx = fg$. Per la linearità (sopra) si ottiene $\int fg'\,dx = fg - \int f'g\,dx$.

**Esempio.** $\int x e^x\,dx = \int x\,d(e^x) = xe^x - \int e^x\,dx = (x - 1)e^x + c$. Qui $f = x$ (finito) e $dg = e^x\,dx$ (differenziale), con $g = e^x$.

> [!question]- Prova: in $\int f\,dg = fg - \int g\,df$, quale tra $f$ e $g$ si deriva?
> $f$ (il fattore finito) passa a $df = f'\,dx$; $g'$ si integra e dà $g$.

### Per parti: un polinomio per seno, coseno, esponenziale (libro, p. 278)

> [!abstract] Regola per $\int x^n f(x)\,dx$
> Per $f(x) = \cos x$, $\sin x$, $e^x$, $\sinh x$, $\cosh x$, si integra per parti **derivando** $x^n$ (che scende di grado) e **integrando** $f$ (che dà una funzione dello stesso tipo: $\sin x$, $-\cos x$, $e^x$, $\cosh x$, $\sinh x$). Per $n = 1$ resta un integrale immediato. Per $n > 1$ si ripete il procedimento finché la derivata della potenza scompare. Per linearità vale per $\int P_n(x)f(x)\,dx$, con $P_n$ polinomio di grado $n$.

**Leggila così**
- La derivata abbassa il grado del polinomio di $1$ a ogni passo, quindi dopo $n$ passi il polinomio è una costante.
- Integrare $f$ non la complica: si resta nella stessa famiglia. È il motivo per cui P va prima di E e T in LPET (slide 56).

**Esempio.** $\int x^2\cos x\,dx$, con $f = x^2$ e $g' = \cos x$, quindi $f' = 2x$ e $g = \sin x$:
- $\int x^2\cos x\,dx = x^2\sin x - 2\int x\sin x\,dx$;
- $\int x\sin x\,dx = -x\cos x + \sin x$ (slide 55);
- quindi $\int x^2\cos x\,dx = x^2\sin x + 2x\cos x - 2\sin x + c$.

È l'integrale in cui finiva la scelta opposta della slide 56: con $f = x^2$ scende di grado, non sale.

> [!question]- Prova: $\int x\cosh x\,dx$?
> $f = x$, $g' = \cosh x$, $g = \sinh x$: $x\sinh x - \int\sinh x\,dx = x\sinh x - \cosh x + c$.

### Per parti ciclica: $e^x\sin x$ (libro, p. 278-279)

Quando il prodotto è fra funzioni che hanno derivata e primitiva ugualmente semplici ($e^x$ e $\sin x$), la scelta di chi derivare sembra indifferente, e lo è, ma dopo due passi si torna all'integrale di partenza. Si chiama $I$ l'integrale e si risolve un'equazione in $I$.

**Leggila così**
- Prima parte: $f = \sin x$ (si deriva) e $g' = e^x$ (si integra).
- Seconda parte: **scelta coerente con la prima**, cioè si deriva ancora la funzione trigonometrica e si integra ancora l'esponenziale.
- Dopo due parti compare $I$ a secondo membro con segno opposto. Si porta a sinistra e si divide per $2$. La costante $+c$ si scrive solo alla fine.

**Esempio (libro).** $I = \int e^x\sin x\,dx$:
- prima parte, $f = \sin x$, $g' = e^x$, $g = e^x$: $I = e^x\sin x - \int e^x\cos x\,dx$;
- seconda parte, $f = \cos x$, $g' = e^x$, $f' = -\sin x$: $\int e^x\cos x\,dx = e^x\cos x - \int e^x(-\sin x)\,dx = e^x\cos x + I$;
- si sostituisce: $I = e^x\sin x - e^x\cos x - I$, cioè $2I = e^x(\sin x - \cos x)$;
- $I = \frac12\,e^x(\sin x - \cos x) + c$.

Se nella seconda parte si scambiasse la scelta ($f = e^x$, $g' = \cos x$) si troverebbe $\int e^x\cos x\,dx = e^x\sin x - I$, e allora $I = e^x\sin x - (e^x\sin x - I) = I$: un'identità, che non dice niente su $I$.

> [!note]- Dimostrazione (caso generale $e^{ax}\sin(bx)$, $a \neq 0$)
> Sia $I = \int e^{ax}\sin(bx)\,dx$ e $J = \int e^{ax}\cos(bx)\,dx$. Con $f = \sin(bx)$, $g' = e^{ax}$: $I = \frac1a e^{ax}\sin(bx) - \frac ba J$. Con $f = \cos(bx)$, $g' = e^{ax}$: $J = \frac1a e^{ax}\cos(bx) + \frac ba I$. Si sostituisce $J$ nella prima: $I = \frac1a e^{ax}\sin(bx) - \frac{b}{a^2}e^{ax}\cos(bx) - \frac{b^2}{a^2}I$, quindi $\left(1 + \frac{b^2}{a^2}\right)I = \frac{e^{ax}}{a^2}\big(a\sin(bx) - b\cos(bx)\big)$. Si moltiplica per $a^2$ e si divide per $a^2 + b^2$.

Dalla dimostrazione, e verificate derivando, le due formule: $\int e^{ax}\sin(bx)\,dx = \frac{e^{ax}\big(a\sin(bx) - b\cos(bx)\big)}{a^2 + b^2} + c$ e $\int e^{ax}\cos(bx)\,dx = \frac{e^{ax}\big(a\cos(bx) + b\sin(bx)\big)}{a^2 + b^2} + c$. Il libro dice che lo stesso metodo vale per $e^{ax}$ per $\sinh(bx)$ e $\cosh(bx)$, e dà $\int\cosh^2 x\,dx = \frac12(\sinh x\cosh x + x) + c$ e $\int\sinh^2 x\,dx = \frac12(\sinh x\cosh x - x) + c$.

> [!question]- Prova: $\int e^x\cos x\,dx$?
> Dalla seconda parte dell'esempio: $\int e^x\cos x\,dx = e^x\cos x + I = e^x\cos x + \frac12 e^x(\sin x - \cos x) = \frac12\,e^x(\sin x + \cos x) + c$.

### Per parti con $g' = 1$: $\log x$ e $\arctan x$ (libro, p. 279-280)

Il logaritmo e l'arcotangente non hanno una riga nella tabella di primitive, ma hanno una derivata semplice: si prendono come fattore finito $f$ e si pone $g' = 1$, quindi $g = x$.

> [!abstract] Primitive di $\log x$ e di $\arctan x$
> $\int \log x\,dx = x\log x - x + c$ per $x > 0$. $\int \arctan x\,dx = x\arctan x - \frac12\log(1 + x^2) + c$.
> Più in generale, per $m \neq -1$ e $n \geq 1$:
> $$
> \int x^m(\log x)^n\,dx = \frac{x^{m+1}}{m+1}(\log x)^n - \frac{n}{m+1}\int x^m(\log x)^{n-1}\,dx,
> $$
> $$
> \int x^n\arctan x\,dx = \frac{x^{n+1}}{n+1}\arctan x - \frac{1}{n+1}\int\frac{x^{n+1}}{1+x^2}\,dx.
> $$

**Leggila così**
- $\log x$: $f = \log x$ e $g' = 1$. Allora $f' = \frac1x$ e $g = x$, quindi $\int\log x\,dx = x\log x - \int x\cdot\frac1x\,dx = x\log x - x$.
- Nella formula generale $f = (\log x)^n$ e $g' = x^m$: $f' = \frac{n(\log x)^{n-1}}{x}$ e $g = \frac{x^{m+1}}{m+1}$. Il prodotto $g\,f'$ è $\frac{n}{m+1}x^m(\log x)^{n-1}$: l'esponente del logaritmo è sceso di $1$. Dopo $n$ passi il logaritmo non c'è più. Per linearità si trattano anche $P_m(x)\,Q_n(\log x)$, con $P_m$ e $Q_n$ polinomi.
- $\arctan x$: $f = \arctan x$ e $g' = 1$, quindi $f' = \frac{1}{1+x^2}$ e $\int\arctan x\,dx = x\arctan x - \int\frac{x}{1+x^2}\,dx$. L'ultimo integrale ha la forma $\frac{f'}{f}$ (slide 49) con $f = 1 + x^2$, che dà $\frac12\log(1+x^2)$.
- Per $x^n\arctan x$ con $n \geq 1$ resta una funzione razionale: si divide prima $x^{n+1}$ per $1 + x^2$ e si integra il quoziente.
- Il LPET del prof non nomina le funzioni inverse: il libro le tratta come il logaritmo, cioè le deriva (così fa anche il tutoraggio 9, esercizi 1.10 e 1.14).

**Esempio.** $\int x\log x\,dx$, con $m = 1$ e $n = 1$: $\frac{x^2}{2}\log x - \frac12\int x\,dx = \frac{x^2}{2}\log x - \frac{x^2}{4} + c$.

> [!question]- Prova: in $\int x\arctan x\,dx$ che cosa si prende come $f$ e che cosa come $g'$?
> $f = \arctan x$ (si deriva e dà $\frac{1}{1+x^2}$, razionale) e $g' = x$ (si integra). Se si prendesse $f = x$ servirebbe una primitiva di $\arctan x$, che non è un integrale immediato.

## Esercizi tipo esame

In una pagina a parte, dal più facile al livello del 30: [Primitive e integrazione (esercizi)](/uni/analisi-1/primitive-e-integrazione-esercizi/).

## Errori tipici

- Scrivere $\int_a^b f(x)\,dx = F(x) + c$: l'integrale **definito** è un numero, la costante non c'è; $F(x) + c$ è l'integrale indefinito.
- Dimenticare che le primitive sono tutte e sole $F + c$: sommare due primitive non dà una primitiva ($G_1 + G_2$ ha derivata $2f$), la differenza sì, ed è costante.
- Applicare la formula fondamentale a una $f$ con un salto (slide 40): non c'è una primitiva su tutto l'intervallo. Si spezza nel punto di discontinuità.
- Togliere un valore assoluto senza guardare il segno: $\int_0^2 |x^2 + 2x - 3|\,dx$ non è $\int_0^2 (x^2 + 2x - 3)\,dx$, perché il polinomio cambia segno in $x = 1$ (il secondo integrale vale $\frac23$, il primo $4$).
- Nella sostituzione definita, lasciare gli estremi in $x$ dopo aver cambiato variabile: con $t = \varphi(x)$ gli estremi diventano $\varphi(a)$ e $\varphi(b)$.
- Usare $\varphi$ senza controllare che $\varphi'$ sia presente nell'integranda (a meno di una costante): se non c'è, la sostituzione non chiude.
- Fare uscire dall'integrale una funzione di $x$: dall'integrale escono solo le costanti. $\int x e^{x^2}\,dx$ si risolve con $t = x^2$, non portando fuori la $x$.
- Dimenticare il valore assoluto in $\log|x|$ e $\log|f(x)|$, o toglierlo senza controllare il segno.
- Scambiare le parti di $f$ e $g'$ per parti: la scelta sbagliata (slide 56) fa salire il grado del polinomio invece di abbassarlo.
- Dimenticare il segno meno quando si integra $\sin x$ ($-\cos x$) o quando si cambia $\varphi' = -\sin x$ come in $\tan x$.
- Usare $\log|x| + c$ con una sola $c$ su un dominio con un buco, come $\mathbb{R}\setminus\{0\}$: le costanti possono essere diverse sui due intervalli.
- Copiare dalla tabella del libro (p. 367) $\int\cot x\,dx = -\log\vert\sin x\vert + c$: il segno meno è un errore di stampa, la primitiva è $\log\vert\sin x\vert$. Il meno compare in $\tan x$, non in $\cot x$.
- Negli integrali definiti per sostituzione con $\varphi$ decrescente, riordinare gli estremi: restano $\varphi(a)$ e $\varphi(b)$ in quest'ordine, anche se il primo è maggiore del secondo.
- Nell'integrazione per parti ciclica ($e^x\sin x$), cambiare la scelta tra fattore finito e differenziale al secondo passo: si torna all'identità $I = I$ e non si ricava niente.
- Nell'integrale definito per parti, dimenticare il termine $[fg]_a^b$ e calcolare solo l'integrale residuo.
- Per $\int\log x\,dx$ o $\int\arctan x\,dx$, non vedere il fattore $1$: si scrive $\log x\cdot 1$ e si pone $g' = 1$.

## Domande

- Definisci primitiva di $f$ in un intervallo $I$. Perché si chiede che $I$ sia un intervallo?

- Una funzione continua ha sempre una primitiva? E una funzione con un salto? Dai un esempio per ciascun caso.

- Se $G_1$ e $G_2$ sono primitive di $f$ in $I$, che cosa si può dire di $G_1 - G_2$? Che cosa si può dire di $G_1 + G_2$?

- Definisci l'integrale indefinito. Che differenza c'è con l'integrale definito?

- Enuncia la formula fondamentale del calcolo integrale con le ipotesi. Perché non importa quale primitiva si sceglie?

- Come si calcola $\int_{-1}^2 f(x)\,dx$ se $f$ ha un salto in $0$? Perché non si può usare la formula in un colpo solo?

- Come si imposta un integrale con un valore assoluto?

- Enuncia la formula di integrazione per sostituzione per l'integrale indefinito, con le ipotesi su $f$, $F$ e $\varphi$.

- Che cosa cambia nella sostituzione negli integrali definiti? Che cosa succede agli estremi?

- Quali sono le due formule notevoli $\int \frac{f'}{f}$ e $\int f^\alpha f'$? Per quale $\alpha$ non vale la seconda e cosa si usa allora?

- Enuncia le simmetrie per funzioni pari e dispari. Su che tipo di intervallo valgono?

- Enuncia la formula di integrazione per parti, definita e indefinita. Quali ipotesi su $f$ e $g$?

- Come si sceglie $f$ e $g'$ in un integrale per parti? Che cosa vuol dire LPET e cosa succede con la scelta opposta in $x\sin x$?

- Come si riconosce che una sostituzione non porta da nessuna parte? Che si fa allora?

- Enuncia l'integrazione per scomposizione (linearità dell'integrale indefinito). Che cosa può uscire dall'integrale?

- Scrivi le primitive di $\tan x$, $\cot x$, $\tanh x$, $\coth x$ e di $\frac{1}{(\cosh x)^2}$. In quali di queste serve il valore assoluto, e perché?

- Che forma deve avere l'integranda per applicare $\int\frac{f'}{1+f^2}\,dx$ e $\int\frac{f'}{\sqrt{1-f^2}}\,dx$? Quali sono le primitive?

- Nella sostituzione negli integrali definiti, quali ipotesi si danno su $f$, $\varphi$ e $\varphi([a,b])$? Che ordine hanno i nuovi estremi se $\varphi(a) > \varphi(b)$?

- Quando la sostituzione $x = g(t)$ permette di tornare alla variabile $x$? Quali condizioni su $g$?

- Come si riconosce la parità di un prodotto di funzioni pari o dispari? Che cosa si ricava per l'integrale su $[-k, k]$?

- Come si imposta un integrale con più valori assoluti, per esempio $\int_0^3(\vert x-1\vert + \vert x-2\vert)\,dx$?

- Scrivi la formula di integrazione per parti in forma differenziale $\int f\,dg$. Quale tra $f$ e $g$ si deriva?

- Per $\int P_n(x)\,f(x)\,dx$ con $f$ seno, coseno o esponenziale, quale fattore si deriva e perché? Quanti passi servono?

- Come si imposta $\int e^x\sin x\,dx$? Che cosa significa scelta coerente al secondo passo e che cosa succede se si cambia?

- Come si integra $\int\log x\,dx$ e $\int x^m(\log x)^n\,dx$? Quale fattore si prende come $f$ e quale come $g'$?

- Come si imposta $\int x\arctan x\,dx$? Perché $\arctan x$ si prende come $f$?
