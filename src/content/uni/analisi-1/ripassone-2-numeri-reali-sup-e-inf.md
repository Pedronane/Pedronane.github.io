---
title: Ripassone 2 · Numeri reali, sup e inf
materia: analisi-1
materiaNome: Analisi Matematica 1
materiaBreve: Analisi 1
cfu: 12
hub: false
tipo: riferimento
stato: completa
data: 2026-11-05
lezioni: []
ordine: 999
---

Parte di [Ripassone finale](/uni/analisi-1/ripassone-finale/). Testi delle slide, annotazioni del prof e provette vere: le righe in corsivo tra parentesi segnalano una fonte corretta o uno svolgimento che non viene dalla fonte.

## Alla lettera dalle slide

> [!abstract] Definizione (insiemi numerici) · slide 24
> $\mathbb{N} = \{0, 1, 2, 3, \dots\}$ insieme dei numeri naturali
> $\mathbb{Z} = \{0, 1, -1, 2, -2, 3, -3, \dots\}$ insieme dei numeri interi
> $\mathbb{Q} = \left\{\frac{p}{q} : p, q \in \mathbb{Z},\ q \neq 0\right\}$ insieme dei numeri razionali
>
> Si noti che $\frac{p_1}{q_1} = \frac{p_2}{q_2}$ se $p_1 q_2 = p_2 q_1$, cioè la rappresentazione dei numeri razionali con le frazioni non è unica (esempio: $\frac23 = \frac46 = \frac{10}{15} = \dots$)

> [!abstract] Insiemi numerici (inclusioni, operazioni, ordinamento) · slide 25
> Valgono le inclusioni $\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q}$ (tutte le inclusioni sono strette!)
> Su questi insiemi sono definite le operazioni di somma e di prodotto.
> Inoltre, abbiamo un ordinamento totale, ovvero la relazione $\leq$ (per ogni coppia di numeri $a, b \in \mathbb{Q}$ si ha $a \leq b$ oppure $b \leq a$).
> Ci sono punti della retta che non possono essere rappresentati da nessun numero razionale. Ad esempio, la lunghezza della diagonale di un quadrato di lato $1$ non è espressa da alcun numero razionale!

> [!abstract] Teorema ($\sqrt2$ non è un numero razionale) · slide 26, a mano
> $\sqrt2$ non è un numero razionale. Con $\sqrt2$ intendiamo la soluzione positiva dell'equazione $x^2 = 2$.

> [!abstract] Rappresentazione decimale · slide 27
> Ogni numero razionale si può rappresentare in forma decimale: ad esempio $\frac12 = 0{,}5$, $\frac34 = 0{,}75$, $\frac13 = 0{,}3333\ldots = 0{,}\overline{3}$, $\frac17 = 0{,}\overline{142857}$.
> In generale, ogni numero razionale $x \in \mathbb{Q}$ si può rappresentare con un allineamento decimale limitato o periodico
> $$
> x = \pm\, p{,}\alpha_1 \alpha_2 \ldots \alpha_n \ldots \qquad \text{cioè} \qquad x = \pm \left(p + \frac{\alpha_1}{10} + \frac{\alpha_2}{10^2} + \ldots + \frac{\alpha_n}{10^n} + \ldots\right)
> $$
> dove o solo un numero finito di cifre decimali $\alpha_i$ è diverso da zero, oppure da un certo punto in poi un blocco di un numero finito di cifre decimali è ripetuto indefinitamente.
> Viceversa, ogni allineamento decimale limitato o periodico individua un numero razionale.
> Possiamo però costruire allineamenti decimali che non sono né limitati, né periodici: $0{,}10110111011110111110\ldots$

> [!abstract] Definizione (numeri reali) · slide 28
> Definiamo l'insieme $\mathbb{R}$ dei numeri reali come l'insieme di tutti i possibili allineamenti decimali.
> $\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R}$
> Sull'insieme dei numeri reali $\mathbb{R}$ si possono estendere le operazioni di somma e di prodotto che avevamo in $\mathbb{Q}$, così come l'ordinamento totale $\leq$.
> Un numero reale si rappresenta come allineamento decimale del tipo
> $$
> x = \pm\, p{,}\alpha_1 \alpha_2 \alpha_3 \ldots \alpha_n \ldots \qquad \text{con } p \in \mathbb{N},\ \alpha_1, \alpha_2, \ldots \in \mathbb{N},\ 0 \leq \alpha_i \leq 9.
> $$
> Il significato di questa scrittura è il seguente: nel caso $x > 0$, si ha che
> $$
> p{,}\alpha_1 \alpha_2 \ldots \alpha_n \leq x < p{,}\alpha_1 \alpha_2 \ldots \alpha_n + \frac{1}{10^n} \qquad \text{per ogni } n \in \mathbb{N}.
> $$
>
> *(precisazione: «tutti i possibili allineamenti decimali» va completato dicendo che due allineamenti diversi possono dare lo stesso numero, come $0{,}999\ldots = 1$, già annotato dal prof a slide 27. Il libro evita il problema definendo $\mathbb{R}$ per assiomi: vedi «Dal libro»)*

> [!abstract] Definizione (intervalli) · slide 29
> Dati due numeri reali $a, b \in \mathbb{R}$, con $a < b$, si pone:
> $(a, b) = \{x \in \mathbb{R} : a < x < b\}$ intervallo aperto
> $[a, b] = \{x \in \mathbb{R} : a \leq x \leq b\}$ intervallo chiuso
> $(a, b] = \{x \in \mathbb{R} : a < x \leq b\}$ aperto in $a$, chiuso in $b$
> $[a, b) = \{x \in \mathbb{R} : a \leq x < b\}$ aperto in $b$, chiuso in $a$
>
> Gli intervalli precedenti sono intervalli limitati. Introduciamo una notazione anche per gli intervalli illimitati (cioè le semirette):
> $(-\infty, a) = \{x \in \mathbb{R} : x < a\}$
> $(-\infty, a] = \{x \in \mathbb{R} : x \leq a\}$
> $(a, +\infty) = \{x \in \mathbb{R} : x > a\}$
> $[a, +\infty) = \{x \in \mathbb{R} : x \geq a\}$

> [!abstract] Definizione (maggiorante/minorante) · slide 30
> Sia $A \subset \mathbb{R}$, $A \neq \emptyset$.
> Un elemento $M \in \mathbb{R}$ si dice **maggiorante** per $A$ se $x \leq M\ \ \forall x \in A$.
> Un elemento $m \in \mathbb{R}$ si dice **minorante** per $A$ se $x \geq m\ \ \forall x \in A$.

> [!abstract] Definizione (insieme limitato/illimitato) · slide 30
> $A$ si dice **limitato superiormente** se ammette almeno un maggiorante.
> $A$ si dice **limitato inferiormente** se ammette almeno un minorante.
> $A$ si dice **limitato** se è limitato sia superiormente che inferiormente.

> [!abstract] Definizione (massimo/minimo) · slide 32
> Sia $A \subset \mathbb{R}$, $A \neq \emptyset$.
> Un elemento $M \in \mathbb{R}$ si dice **massimo** per $A$ se
> - $M$ è un maggiorante per $A$ (cioè $x \leq M$ per ogni $x \in A$);
> - $M \in A$.
>
> Un elemento $m \in \mathbb{R}$ si dice **minimo** per $A$ se
> - $m$ è un minorante per $A$ (cioè $x \geq m$ per ogni $x \in A$);
> - $m \in A$.
>
> Anche se un insieme è limitato superiormente (inferiormente), il massimo (minimo) può non esistere.
> Massimo e minimo, se esistono, sono unici (dimostratelo!).

> [!abstract] Definizione (estremo superiore/inferiore) · slide 33
> Sia $A \subset \mathbb{R}$, $A \neq \emptyset$.
> Un elemento $\bar{x} \in \mathbb{R}$ si dice **estremo superiore** di $A$ (in simboli $\bar{x} = \sup A$) se $\bar{x}$ è il più piccolo dei maggioranti di $A$:
> $$
> \sup A = \min\{M \in \mathbb{R} : M \text{ è maggiorante di } A\}.
> $$
> Un elemento $\underline{x} \in \mathbb{R}$ si dice **estremo inferiore** di $A$ (in simboli $\underline{x} = \inf A$) se $\underline{x}$ è il più grande dei minoranti di $A$:
> $$
> \inf A = \max\{m \in \mathbb{R} : m \text{ è minorante di } A\}.
> $$
>
> Nota bene: la definizione di estremo superiore ha senso se esiste almeno un maggiorante, cioè se l'insieme $A$ è limitato superiormente. Poniamo allora:
> se $A$ non è limitato superiormente $\implies$ $\sup A = +\infty$
> se $A$ non è limitato inferiormente $\implies$ $\inf A = -\infty$

> [!abstract] Proprietà di estremo superiore/inferiore · slide 34
> Alcune proprietà di estremo superiore/inferiore:
> - Se esiste il massimo $M = \max A$ di un insieme $A$, allora $\sup A = M$.
> - Se esiste l'estremo superiore $\sup A$ di un insieme $A$, non è detto che esista il massimo di $A$; se però $\sup A \in A$, allora esiste il massimo di $A$ e $\sup A = \max A$.
>
> Similmente per estremo inferiore e minimo:
> - Se esiste il minimo $m = \min A$ di un insieme $A$, allora $\inf A = m$.
> - Se esiste l'estremo inferiore $\inf A$ di un insieme $A$, non è detto che esista il minimo di $A$; se però $\inf A \in A$, allora esiste il minimo di $A$ e $\inf A = \min A$.
>
> Esempio: $A = [-1, 2)$, $A = (0, +\infty)$, $A = \left\{1, \frac12, \frac13, \frac14, \dots, \frac1n, \dots\right\}$

> [!abstract] Assioma di completezza di $\mathbb{R}$ · slide 35
> Sia $A \subset \mathbb{R}$, $A \neq \emptyset$. Se $A$ è limitato superiormente, allora
> $$
> \exists \sup A \in \mathbb{R}.
> $$
>
> Questa è la proprietà fondamentale che differenzia $\mathbb{R}$ da $\mathbb{Q}$: l'assioma di completezza non vale nell'insieme dei numeri razionali $\mathbb{Q}$!
> Per capirne il significato, consideriamo l'insieme $A = \{x \in \mathbb{R} : x \geq 0,\ x^2 < 2\}$.
> L'assioma di completezza ci dice che esiste un numero reale $\bar{x} \in \mathbb{R}$ tale che $\bar{x} = \sup A$. Ma chi è $\bar{x}$? Usando le proprietà di $\mathbb{R}$, si può far vedere che:
> - non può essere $\bar{x}^2 < 2$, o $\bar{x}$ non sarebbe un maggiorante;
> - non può essere $\bar{x}^2 > 2$, o ci sarebbe un maggiorante più piccolo di $\bar{x}$.

> [!abstract] Assioma di completezza dei numeri reali (conseguenza) · slide 36
> Rivediamo cosa abbiamo ottenuto: per l'assioma di completezza, esiste $\bar{x} \in \mathbb{R}$ tale che $\bar{x}^2 = 2$!
> Questa proprietà non vale in $\mathbb{Q}$: abbiamo visto che non esiste alcun numero razionale $x \in \mathbb{Q}$ tale che $x^2 = 2$. Tale numero è ottenuto come l'estremo superiore dell'insieme $A = \{x \in \mathbb{R} : x \geq 0,\ x^2 < 2\}$, cioè $\sqrt2 := \sup A$.
> Dal punto di vista geometrico, l'assioma di completezza corrisponde al fatto che ogni punto della retta reale corrisponde ad un numero reale.

> [!abstract] Definizione (parte intera) · slide 36
> Dato un numero reale $x \in \mathbb{R}$, definiamo la sua parte intera come
> $$
> \lfloor x \rfloor := \sup\{y \in \mathbb{Z} : y \leq x\}.
> $$

> [!abstract] Proprietà di Archimede · slide 37
> L'insieme dei numeri naturali $\mathbb{N}$ non è superiormente limitato:
> $$
> \sup \mathbb{N} = +\infty.
> $$
> L'enunciato è equivalente a
> $$
> \forall x \in \mathbb{R}\quad \exists n \in \mathbb{N} \quad \text{tale che} \quad n > x.
> $$

> [!abstract] Proprietà di densità di $\mathbb{Q}$ in $\mathbb{R}$ · slide 39
> Dati $a, b \in \mathbb{R}$ con $a < b$, esiste un numero razionale $q \in \mathbb{Q}$ tale che $a < q < b$.

> [!abstract] Esercizi su estremo superiore/inferiore · slide 40
> Per verificare che un numero $\bar{x}$ è l'estremo superiore di un insieme $A$, si tratta di verificare due condizioni:
> - a) $\bar{x}$ è un maggiorante di $A$;
> - b) ogni altro numero $x < \bar{x}$ non è un maggiorante di $A$.

> [!abstract] Gli assiomi dei numeri reali · slide 42, lezione del 16/9
> Esiste l'insieme $\mathbb{R}$ dei numeri reali ed esistono due operazioni $+, \cdot : \mathbb{R} \times \mathbb{R} \to \mathbb{R}$ ed una relazione d'ordine totale “$\leq$" su $\mathbb{R}$, verificanti i seguenti assiomi:
>
> Assiomi delle operazioni.
> (1) Associativa: $(a + b) + c = a + (b + c)$; $a \cdot (b \cdot c) = (a \cdot b) \cdot c$.
> (2) Commutativa: $a + b = b + a$; $a \cdot b = b \cdot a$.
> (3) Distributiva: $a \cdot (b + c) = (a \cdot b) + (a \cdot c)$.
> (4) Esistenza degli elementi neutri: esistono $0, 1 \in \mathbb{R}$ tali che, per ogni $a \in \mathbb{R}$ vale $a + 0 = a$, $a \cdot 1 = a$.
> (5) Esistenza di opposti e inversi:
> - per ogni $a \in \mathbb{R}$ esiste $-a \in \mathbb{R}$ tale che $a + (-a) = 0$;
> - per ogni $a \in \mathbb{R} \setminus \{0\}$ esiste $a^{-1} \in \mathbb{R}$ tale che $a \cdot a^{-1} = 1$.

> [!abstract] Gli assiomi dei numeri reali (ordinamento e completezza) · slide 43
> Assiomi dell'ordinamento. Per ogni $a, b, c \in \mathbb{R}$
> (6) Dicotomia: $a \leq b$ oppure $b \leq a$.
> (7) Antisimmetrica: se $a \leq b$ e $b \leq a$ allora $a = b$.
> (8) Se $a \leq b$ allora $a + c \leq b + c$.
> (9) Se $0 \leq a$ e $0 \leq b$ allora $0 \leq a + b$ e $0 \leq a \cdot b$.
>
> Assioma di completezza.
> (10) Ogni insieme superiormente limitato ammette estremo superiore.
>
> *(la proprietà transitiva, scritta a mano dal prof a slide 25, non compare nell'elenco perché segue da (8) e (9): dimostrazione in «Dal libro»)*

> [!abstract] Gli assiomi dei numeri reali (nota bene) · slide 44
> Nota bene: le altre regole algebriche per le operazioni oppure per le disuguaglianze sono in realtà dei **teoremi**, ovvero si possono dimostrare combinando opportunamente i precedenti assiomi. Alcuni esempi di regole dimostrabili a partire dagli assiomi sopra elencati sono:
> - l'unicità dell'opposto e dell'inverso;
> - il fatto (apparentemente ovvio!) che $a \cdot 0 = 0$;
> - la regola "più per meno fa meno": $a \cdot (-b) = -(a \cdot b)$.
> - La legge di annullamento del prodotto: se $a \cdot b = 0$ allora $a = 0$ oppure $b = 0$.
> - $\ldots$

## Il prof ha scritto

- slide 25, a mano: «PROPR. TRANSITIVA: $a \leq b$, $b \leq c \Rightarrow a \leq c$»
- slide 26, a mano: «PER ASSURDO $\sqrt2 = \frac{m}{n}$ con $m \in \mathbb{Z}$, $n \in \mathbb{Z} \setminus \{0\}$» e, sotto, «DIFFERENZA INSIEMISTICA» con «$\{1, 2, 3, \dots\}$»; «Poniamo che $m$ e $n$ siano COPRIMI (ovvero non hanno nessun fattore in comune nella fattorizzazione in primi)»
- slide 27, a mano: «$0{,}99999\ldots$ è equivalente a $1$» e, sotto $0{,}10110111011110111110\ldots$, «QUESTA RAPPRESENTA UN NUMERO IN $\mathbb{R} \setminus \mathbb{Q}$»
- slide 28, a mano, sotto le due approssimazioni, con la cifra $\alpha_n$ cerchiata: «$0{,}57431\ldots$ $\leq$ $0{,}57432\ldots$»
- slide 30, a mano: «$M \in \mathbb{R}$» riquadrato; disegno sulla retta con «$A$» e «$M$»
- slide 31, a mano: «maggioranti per $A$: $[2, +\infty)$. minoranti: $(-\infty, -1]$ $\Rightarrow$ $A$ è limitato»
- slide 31, a mano, sotto l'esercizio «scrivere in simboli matematici la definizione di insieme illimitato superiormente, negando la condizione di limitatezza»: «$A$ limitato superiormente $\Leftrightarrow$ $\exists M \in \mathbb{R}:\ (\forall x \in A,\ x \leq M)$» e «$A$ illimitato superiormente $\Leftrightarrow$ $\forall M \in \mathbb{R},\ (\exists x \in A : x > M)$»
- slide 31, a mano, nella pagina del disegno: «$\forall M$», «esiste $x$»
- slide 32, a mano: «(il più grande tra gli elem. di $A$)», «(il più piccolo tra gli elem. di $A$)», «(PER ASSURDO)»
- slide 33, a mano: «(MINIMO)» sotto la definizione di sup, «(MASSIMO)» sotto la definizione di inf
- dopo slide 33, a mano: «CHE PROPRIETÀ HA L'ESTREMO SUPERIORE $M$ DI UN INSIEME $A$?» «è un maggiorante» «(1) $\forall x \in A,\ x \leq M$» «nessun elemento strettamente più piccolo di $M$ può essere un maggiorante» «(2) $\forall N < M,\ \exists x \in A : x > N$»
- dopo slide 33, a mano: «CHE PROPRIETÀ HA L'ESTREMO INFERIORE $m$ DI UN INSIEME $A$?» «è un minorante» «(3) $\forall x \in A,\ x \geq m$» «nessun elemento strettamente più grande di $M$ può essere un minorante» *(correzione: il prof scrive $M$, ma qui l'estremo inferiore è $m$: nessun elemento strettamente più grande di $m$ può essere un minorante)* «(4) $\forall n > m,\ \exists x \in A : x < n$»
- slide 34, a mano, sotto l'esempio $\left\{1, \frac12, \frac13, \dots\right\}$: «$\sup(A) = \max(A) = 1$; $\inf(A) = 0$ $\Rightarrow$ MOSTRARE (3) e (4)»
- slide 35, a mano: disegno sulla retta con «$A \cap \mathbb{Q}$», «$\mathbb{Q}$» e «$\sqrt2$»
- slide 36, a mano: «$x = 7{,}312 \Rightarrow \lfloor x \rfloor = 7$», «$x = -7{,}312 \Rightarrow \lfloor x \rfloor = -8$»; nella pagina dopo, disegno sulla retta con le tacche degli interi, «$\lfloor x \rfloor$» e «$x$»
- slide 38, a mano: «OVVERO SIA $x$ UN MINORANTE DELL'INS. $A = \left\{1, \frac12, \frac13, \frac14, \dots\right\}$» e, nel testo, «$\mathbb{N} \setminus \{0\}$»; «Qui abbiamo usato $x > 0$»
- slide 39, a mano: disegno con $a < q < b$ sulla retta, «$\in \mathbb{Q}$» e «$\in \mathbb{R}$»
- slide 41, a mano: «CHI È L'ESTREMO SUPERIORE $M$ DI $C$?» «VOGLIAMO MOSTRARE CHE $M = 2$»; accanto all'insieme $D$: «(PROSSIMO FOGLIO)»
- slide 43, a mano, sotto l'assioma (10): «$\hookrightarrow$ EQUIVALENTEMENTE: AMMETTE UN MAGGIORANTE»

## Svolti a lezione

### $A = [-1, 2]$: maggioranti e minoranti (slide 31)

maggioranti per $A$: $[2, +\infty)$. minoranti: $(-\infty, -1]$ $\Rightarrow$ $A$ è limitato

### Esercizio: $x \leq \frac1n\ \ \forall n \in \mathbb{N} \setminus \{0\}$, dimostrare che $x \leq 0$ (slide 38)

Testo: sia $x \in \mathbb{R}$ un numero reale tale che $x \leq \frac1n\ \ \forall n \in \mathbb{N} \setminus \{0\}$. Dimostrare, usando la proprietà di Archimede, che allora $x \leq 0$. «ovvero sia $x$ un minorante dell'ins. $A = \left\{1, \frac12, \frac13, \frac14, \dots\right\}$»

> [!example]- Svolgimento del prof
> p.a. (per assurdo): supponiamo $x > 0$.
> Siccome $x \leq \frac1n\ \ \forall n \in \mathbb{N}$, $\frac1x \geq n\ \ \forall n \in \mathbb{N}$, ovvero $\frac1x$ è maggiorante per $\mathbb{N}$.
> Questo contraddice la propr. Archimede. $\square$
> «Qui abbiamo usato $x > 0$»
>
> *(precisazione: «$\forall n \in \mathbb{N}$» nel passaggio centrale va letto $\forall n \geq 1$, come nel testo dell'esercizio con $\mathbb{N} \setminus \{0\}$: con $n = 0$ la frazione $\frac1n$ non esiste. Da $x \leq \frac1n$ si passa a $n \leq \frac1x$ moltiplicando per il numero positivo $\frac{n}{x}$, ed è qui che serve $x > 0$)*

### $C = \left\{\frac{2n+1}{n+1} : n \in \mathbb{N}\right\}$: chi è l'estremo superiore $M$ di $C$? (slide 41)

$C = \left\{1, \frac32, \frac53, \frac74, \frac95, \dots\right\}$. Chi è l'estremo superiore $M$ di $C$? Vogliamo mostrare che $M = 2$.

> [!example]- Svolgimento del prof
> - $2$ è maggiorante per $C$
>
> Vogliamo mostrare $2 \geq \frac{2n+1}{n+1}\ \ \forall n \in \mathbb{N}$
> $$
> \frac{2n+1}{n+1} = \frac{(2n+2) - 1}{n+1} = \frac{2(n+1)}{n+1} - \frac{1}{n+1} = 2 - \frac{1}{n+1} \leq 2
> $$
> («$> 0$» sotto $\frac{1}{n+1}$)
>
> - $2$ è il più piccolo dei maggioranti
>
> Sia $M < 2$. Sia $a := 2 - M > 0$.
> $\Rightarrow$ (propr. Archim.) $\exists n \in \mathbb{N}$ t.c. $n > \frac1a$
> $\Rightarrow n + 1 > \frac1a \Rightarrow \frac{1}{n+1} < a$
> $$
> \Rightarrow\ \frac{2n+1}{n+1} = 2 - \frac{1}{n+1} > 2 - a = M
> $$
> («EC», slide precedente)
> $\Rightarrow$ $M$ non è maggiorante

### Esercitazione 3, esercizio 4.1: $A = \left\{x_n = \frac{5n-2}{2n+1},\ n \in \mathbb{N}\right\}$

Dall'esercitazione 3 del tutor, «4. ESERCIZI SULLE SUCCESSIONI». Prima dell'esercizio il tutor scrive: caratterizzazione del sup: $A \subseteq \mathbb{R}$ limitato superiormente $\Rightarrow$ $\exists s = \sup(A)$ [assioma di completezza] ($A \neq \emptyset$); $s = \sup(A)$ se e solo se: i) $s \geq a\ \ \forall a \in A$ ($s$ è maggiorante); ii) $\forall \varepsilon > 0\ \ \exists a \in A$ t.c. $s - \varepsilon < a$ ($s$ è il più piccolo dei maggioranti). Caratterizzazione dell'inf: $i = \inf(A)$ se e solo se: i) $i \leq a\ \ \forall a \in A$ ($i$ è minorante); ii) $\forall \varepsilon > 0\ \ \exists a \in A$ t.c. $i + \varepsilon > a$ ($i$ è il più grande dei minoranti). Proprietà di Archimede: $\forall x, y > 0\ \ \exists n \in \mathbb{N}$ t.c. $xn > y$.

> [!example]- Svolgimento del tutor
> $A$ è una f. omografica.
> $n = 0$: $x_0 = -2$; $n = 1$: $x_1 = \frac33 = 1$; $n = 2$: $x_2 = \frac85$; $n = 3$: $x_3 = \frac{13}{7}$; $\ldots$
> $$
> A = \left\{x_n = \frac{\frac52(2n+1) - \frac92}{2n+1},\ n \in \mathbb{N}\right\} = \left\{x_n = \frac52 - \frac{9}{4n+2},\ n \in \mathbb{N}\right\}
> $$
> *(a lato il tutor fa la divisione: $5n - 2 = \frac52 (2n + 1) - \frac92$)*
>
> CLAIM 1: $\min(A) = -2$.
> PROOF. $x_0 = -2$ $\checkmark$
> $-2 \leq \frac{5n-2}{2n+1}\ \ \forall n \in \mathbb{N}$?
> $-2(2n+1) \leq 5n - 2$
> $-4n - 2 \leq 5n - 2$
> $9n \geq 0$
> $n \geq 0$ $\checkmark$
>
> CLAIM 2: $\sup(A) = \frac52$.
> - $\frac52 \geq \frac{5n-2}{2n+1}\ \ \forall n \in \mathbb{N}$?
> $5(2n+1) \geq (5n-2) \cdot 2$
> $10n + 5 \geq 10n - 4$
> $5 \geq -4$ $\checkmark$
> - $\forall \varepsilon > 0\ \ \exists a \in A$ t.c. $a > \frac52 - \varepsilon$?
> $\exists \bar{n} \in \mathbb{N}$ t.c. $\frac{5\bar{n} - 2}{2\bar{n} + 1} > \frac52 - \varepsilon \to \frac52 - \frac{9}{4\bar{n} + 2} > \frac52 - \varepsilon \to \varepsilon > \frac{9}{4\bar{n} + 2} \to \varepsilon(4\bar{n} + 2) > 9$
> P. ARCH. $\exists k \in \mathbb{N}$ t.c. $\varepsilon k > 9 \to \varepsilon(4k + 2) > 9$
> quindi basta prendere $\bar{n} = k$ $\checkmark$

### Esercitazione 4, esercizio 1.1: $B = \left\{\frac{2n}{n^2+1} : n \in \mathbb{Z}\right\}$ (tutoraggio del 13/10)

> [!example]- Svolgimento del tutor
> Sia $b_n = \frac{2n}{n^2+1}$.
>
> OSSERVAZIONE 1. $b_{-n} = -b_n$. Infatti $b_{-n} = \frac{2(-n)}{(-n)^2+1} = -\frac{2n}{n^2+1} = -b_n$.
>
> OSSERVAZIONE 2. $b_0 = 0$.
> $$
> \vert b_n\vert = \left\vert\frac{2n}{n^2+1}\right\vert = \frac{2\vert n\vert}{n^2+1} < \frac{2\vert n\vert}{n^2} = \frac{2}{\vert n\vert} < 2\quad \forall n \neq 0
> $$
> *(il foglio dice $\frac{2}{\vert n\vert} < 2$, corretto: $\frac{2}{\vert n\vert} \leq 2$, con uguaglianza per $\vert n\vert = 1$; la conclusione $\vert b_n\vert < 2$ resta vera per il primo $<$)*
> È LIMITATA $\to$ ammette sup e inf.
>
> STUDIAMO $n \geq 0$: $n = 0$: $b_0 = 0$; $b_1 = \frac22 = 1$; $b_2 = \frac45$; $b_3 = \frac{6}{10} = \frac35$; $b_4 = \frac{8}{17}$.
>
> CLAIM 1. $\frac{2n}{n^2+1}$, $n \geq 1$, è DECRESCENTE.
> PROOF. $\frac{2(n+1)}{(n+1)^2+1} < \frac{2n}{n^2+1}$
> $(2n+2)(n^2+1) < 2n(n^2 + 2n + 2)$
> $2n^3 + 2n^2 + 2n + 2 < 2n^3 + 4n^2 + 4n$
> $2n^2 + 2n - 2 > 0$
> $n^2 + n - 1 > 0$
> $n_{1,2} = \frac{-1 \pm \sqrt5}{2}$, $n_1 = \frac{-1+\sqrt5}{2}$, $n_2 = \frac{-1-\sqrt5}{2}$; la parabola è positiva fuori dalle radici: vera $\forall n \geq 1$. $\blacksquare$
>
> TEOREMA SUCCESSIONI MONOTONE. $\{a_n\}$ successione monotona decrescente (crescente) $\to$ allora esiste $\lim_{n \to +\infty} a_n$ e $\inf\{a_n\} = \lim_{n \to +\infty} a_n$ ($\sup\{a_n\} = \lim_{n \to +\infty} a_n$).
> Quindi per $n \geq 1$: $\inf\left\{\frac{2n}{n^2+1}\right\}_{n \geq 1} = \lim_{n \to +\infty} \frac{2n}{n^2+1} = 0$
>
> CLAIM: $\max(B) = 1$, $\min(B) = -1$.
> DIM. $\max(B) = 1$:
> - $1 \in B$: $b_1 = \frac22 = 1$ $\checkmark$
> - $1 \geq b\ \ \forall b \in B$: $1 > 0 \geq \frac{2n}{n^2+1}$ per $n \leq 0$; $1 \geq \frac{2n}{n^2+1}$ $\forall n \geq 0$?
> $n^2 + 1 \geq 2n$
> $n^2 + 1 - 2n \geq 0$
> $(n-1)^2 \geq 0$ vero $\forall n$
>
> MODO 2. Potevamo osservare che $\left\vert\frac{2n}{n^2+1}\right\vert \leq 1$; infatti $2\vert n\vert \leq n^2 + 1$, $n^2 + 1 - 2\vert n\vert \geq 0$, $(\vert n\vert - 1)^2 \geq 0$ vero $\forall n$.
> $-1 \leq \frac{2n}{n^2+1} \leq 1$
> $b_1 = 1$, $b_{-1} = -1$ $\to$ $\max(B) = 1$, $\min(B) = -1$

### Esercitazione 4, esercizio 1.2: $E = \left\{\sin\left(\frac\pi2 \frac{n^4}{n^4+1}\right) : n \in \mathbb{N}\right\}$ (tutoraggio del 13/10)

> [!example]- Svolgimento del tutor
> OSSERVAZIONE. $\frac{n^4}{n^4+1} = \frac{n^4+1-1}{n^4+1} = 1 - \frac{1}{n^4+1}$
> $0 \leq \frac{n^4}{n^4+1} < 1 \to 0 \leq \frac\pi2\left(\frac{n^4}{n^4+1}\right) < \frac\pi2$
>
> $y = \sin x$, $x \in \left[0, \frac\pi2\right]$ è monotona crescente (e continua)
> $\to \sup\left\{\sin\left(\frac\pi2 \frac{n^4}{n^4+1}\right)\right\} = \sin\left(\frac\pi2 \sup\left\{\frac{n^4}{n^4+1}\right\}_{n \in \mathbb{N}}\right)$
> $\to \inf\left\{\sin\left(\frac\pi2 \frac{n^4}{n^4+1}\right)\right\} = \sin\left(\frac\pi2 \inf\left\{\frac{n^4}{n^4+1}\right\}\right)$
>
> MORALE: studiamo $A = \left\{\frac{n^4}{n^4+1} : n \in \mathbb{N}\right\} = \left\{1 - \frac{1}{n^4+1} : n \in \mathbb{N}\right\}$
>
> CLAIM 1. $\min(A) = 0$.
> PROOF. $a_0 = 0$. $0 \leq 1 - \frac{1}{n^4+1}\ \ \forall n \in \mathbb{N}$?
> $\frac{1}{n^4+1} \leq 1 \to 1 \leq n^4 + 1$, $n^4 \geq 0$ vero $\forall n$
>
> CLAIM 2. $\sup(A) = 1$.
> PROOF. i) $1$ è maggiorante: $1 \geq a\ \ \forall a \in A$.
> DIM. $1 \geq 1 - \frac{1}{n^4+1}$, $\frac{1}{n^4+1} > 0\ \ \forall n$
> ii) È IL PIÙ PICCOLO DEI MAGGIORANTI: $\forall \varepsilon > 0\ \ \exists a \in A$ t.c. $1 - \varepsilon < a$
> $\exists \bar{n} \in \mathbb{N}$ t.c. $1 - \varepsilon < 1 - \frac{1}{\bar{n}^4+1}$
> DIM. $1 - \varepsilon < 1 - \frac{1}{\bar{n}^4+1} \Leftrightarrow (\bar{n}^4 + 1)\varepsilon > 1$
> VERO per P. ARCH.: infatti $\exists k \in \mathbb{N}$ t.c. $k\varepsilon > 1 \to (k^4 + 1)\varepsilon > 1$, quindi prendo $\bar{n} = k$
> (P. ARCHIMEDEA: $x, y > 0$ allora $\exists n \in \mathbb{N}$ t.c. $nx > y$)

> [!example]- Condizione (2) direttamente su $E$
> 1. Sia $\varepsilon \in (0, 1)$ (per $\varepsilon \geq 1$ va bene qualunque elemento, perché $\sin t_n \geq 0 > 1 - \varepsilon$). Con $t_n = \frac\pi2 \frac{n^4}{n^4+1}$, sia $t^* = \arcsin(1 - \varepsilon) \in \left[0, \frac\pi2\right)$.
> 2. Il seno è crescente su $\left[0, \frac\pi2\right]$: $\sin t_n > 1 - \varepsilon = \sin t^* \Leftrightarrow t_n > t^*$.
> 3. $t_n > t^* \Leftrightarrow 1 - \frac{1}{n^4+1} > \frac{2t^*}{\pi} \Leftrightarrow \frac{1}{n^4+1} < \eta$, con $\eta = 1 - \frac{2t^*}{\pi} > 0$.
> 4. Per Archimede $\exists k \in \mathbb{N} : k > \frac1\eta$. Con $n = k$: $n^4 + 1 > k > \frac1\eta$, quindi $\frac{1}{n^4+1} < \eta$ e $\sin t_n > 1 - \varepsilon$.
> 5. $\sin t_n < \sin\frac\pi2 = 1$ per ogni $n$: $1$ non è un massimo. $\min E = \inf E = 0$ perché $\sin t_0 = 0 \in E$ e $\sin t_n \geq 0$.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Esercitazione 4, esercizio 1.3: $A = \left\{\frac{3n\cos((n+1)\pi) - 1}{2n} : n \geq 1,\ n \in \mathbb{N}\right\}$ (tutoraggio del 13/10)

> [!example]- Svolgimento del tutor
> $$
> A = \left\{\frac{3n\,(-1)^{n+1} - 1}{2n} : n \geq 1,\ n \in \mathbb{N}\right\}
> $$
> (disegno sul cerchio: $n = 1, 3$ a destra, $n = 2, 4$ a sinistra)
>
> $n$ PARI, $n = 2m$, $m \geq 1$:
> $$
> P = \left\{\frac{3(2m)\cdot(-1) - 1}{2(2m)} : m \geq 1\right\} = \left\{\frac{-6m - 1}{4m} : m \geq 1\right\}
> $$
> $n$ DISPARI, $n = 2m - 1$, $m \geq 1$:
> $$
> D = \left\{\frac{3(2m-1) - 1}{2(2m-1)} : m \geq 1\right\} = \left\{\frac{6m - 4}{4m - 2} : m \geq 1\right\}
> $$

> [!example]- Conclusione, $\sup A$ e $\inf A$ (dalle note, il tutor si ferma alla divisione in $P$ e $D$)
> 1. $n$ dispari: $x_n = \frac{3n-1}{2n} = \frac32 - \frac{1}{2n}$. $n$ pari: $x_n = \frac{-3n-1}{2n} = -\frac32 - \frac{1}{2n}$.
> 2. $\sup A = \frac32$. (1): sui dispari $x_n = \frac32 - \frac{1}{2n} < \frac32$, sui pari $x_n < 0 < \frac32$.
> 3. (2): sia $\varepsilon > 0$. Cerco $n$ dispari con $\frac32 - \frac{1}{2n} > \frac32 - \varepsilon \Leftrightarrow \frac{1}{2n} < \varepsilon \Leftrightarrow n > \frac{1}{2\varepsilon}$. Per Archimede $\exists k \in \mathbb{N} : k > \frac1\varepsilon$; con $n = 2k + 1$, dispari, $n > 2k > \frac2\varepsilon > \frac{1}{2\varepsilon}$, quindi $x_n > \frac32 - \varepsilon$.
> 4. $x_n = \frac32$ richiederebbe $\frac{1}{2n} = 0$: niente massimo.
> 5. $\inf A = \min A = -\frac74$: $x_2 = \frac{-6-1}{4} = -\frac74 \in A$. (3) sui pari: $n \geq 2$ dà $\frac{1}{2n} \leq \frac14$, quindi $x_n = -\frac32 - \frac{1}{2n} \geq -\frac74$; sui dispari $x_n \geq 1 > -\frac74$.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Esercitazione 4, esercizio 1.4: $C = \left\{\log\left(4 + \frac{3n\cos((n+1)\pi) - 1}{2n}\right) : n \geq 1,\ n \in \mathbb{N}\right\}$ (tutoraggio del 13/10)

Il tutor lo segna: «ESERCIZIO NON SVOLTO A LEZIONE».

> [!example]- Svolgimento del tutor
> Consideriamo prima l'argomento: $4 + \frac{3n\cos((n+1)\pi) - 1}{2n}$.
> $n = 1$: $4 + \frac{3 \cdot 1 - 1}{2 \cdot 1} = 4 - \frac22 = 3$ *(il foglio dice $4 - \frac22 = 3$, corretto: $4 + \frac22 = 5$)*
> $n = 2$: $4 + \frac{3 \cdot 2 \cdot (-1) - 1}{4} = 4 - \frac74 = \frac94$
> $n = 3$: $4 + \frac{3 \cdot 3 - 1}{6} = 4 + \frac43 = \frac{16}{3}$
> $n = 4$: $4 + \frac{3 \cdot 4 \cdot (-1) - 1}{8} = 4 - \frac{13}{8} = \frac{19}{8}$
> $\ldots$
> In generale, per $n$ pari l'argomento diventa: $4 + \frac{-3n-1}{2n} = 4 - \frac{3n+1}{2n}$, mentre per $n$ dispari: $4 + \frac{3n-1}{2n}$.
>
> Studiamo la successione per $n$ pari. Consideriamo prima l'argomento: $n = 2m$, $m \geq 1$.
> $$
> 4 - \frac{3n+1}{2n} = 4 - \frac{6m+1}{4m} = 4 - \left(\frac64 + \frac{1}{4m}\right) = 4 - \frac64 - \frac{1}{4m} = \frac52 - \frac{1}{4m}
> $$
> CLAIM 1. $\left\{\log\left(\frac52 - \frac{1}{4m}\right)\right\}_{m \geq 1}$ è monotona strettamente crescente.
> PROOF. $\log\left(\frac52 - \frac{1}{4(m+1)}\right) > \log\left(\frac52 - \frac{1}{4m}\right) \Leftrightarrow \frac52 - \frac{1}{4(m+1)} > \frac52 - \frac{1}{4m} \Leftrightarrow 4m < 4m + 4$ vero $\forall m \geq 1$. $\blacksquare$
> Quindi, per il teorema sulle successioni monotone: $P = \left\{\log\left(\frac52 - \frac{1}{4m}\right)\right\}_{m \geq 1}$
> $\inf(P) = \min(P) = \log\left(\frac52 - \frac14\right) = \log\frac94$
> $\sup(P) = \lim_{m \to +\infty} \log\left(\frac52 - \frac{1}{4m}\right) = \log\frac52$
>
> Analogamente, procediamo per $n$ dispari: $n = 2m - 1$, $m \geq 1$.
> $$
> 4 + \frac{3n-1}{2n} = 4 + \frac{3(2m-1) - 1}{2(2m-1)} = 4 + \frac{6m-4}{4m-2} = 4 + \frac{3m-2}{2m-1} = 4 + \frac{\frac32(2m-1) - \frac12}{2m-1} = 4 + \frac32 - \frac{1}{2(2m-1)} = \frac{11}{2} - \frac{1}{4m-2}
> $$
> *(a lato il tutor fa la divisione: $3m - 2 = \frac32(2m-1) - \frac12$)*
> CLAIM 2. $\left\{\log\left(\frac{11}{2} - \frac{1}{4m-2}\right)\right\}_{m \geq 1}$ è monotona strettamente crescente.
> PROOF. $\log\left(\frac{11}{2} - \frac{1}{4(m+1)-2}\right) > \log\left(\frac{11}{2} - \frac{1}{4m-2}\right) \Leftrightarrow \frac{11}{2} - \frac{1}{4(m+1)-2} > \frac{11}{2} - \frac{1}{4m-2} \Leftrightarrow 4m - 2 < 4(m+1) - 2 \Leftrightarrow 0 < 4$ vero $\forall m \geq 1$. $\blacksquare$
> Quindi, per il teorema sulle successioni monotone: $D = \left\{\log\left(\frac{11}{2} - \frac{1}{4m-2}\right)\right\}_{m \geq 1}$
> $\min(D) = \inf(D) = \log\left(\frac{11}{2} - \frac{1}{4 \cdot 1 - 2}\right) = \log 5$
> $\sup(D) = \lim_{m \to +\infty} \log\left(\frac{11}{2} - \frac{1}{4m-2}\right) = \log\left(\frac{11}{2}\right)$
>
> Da cui si ha:
> $$
> \sup(C) = \max\{\sup(P), \sup(D)\} = \max\left\{\log\frac52, \log\frac{11}{2}\right\} = \log\frac{11}{2}
> $$
> $$
> \inf(C) = \min\{\inf(P), \inf(D)\} = \min\left\{\log\frac94, \log 5\right\} = \log\frac94
> $$

> [!example]- Condizioni (1) e (2) su $C$ (dalle note)
> 1. $\min C = \inf C = \log\frac94$: per l'esercizio 1.3 $x_n \geq -\frac74$ con $x_2 = -\frac74$, quindi $4 + x_n \geq \frac94$ con uguaglianza per $n = 2$; $\log$ è crescente e $\log\frac94 = \log(4 + x_2) \in C$.
> 2. (1): $x_n < \frac32$, quindi $4 + x_n < \frac{11}{2}$ e, con $\log$ strettamente crescente, $\log(4 + x_n) < \log\frac{11}{2}$. L'uguaglianza non vale mai: niente massimo.
> 3. (2): sia $\varepsilon > 0$. Cerco $n$ dispari con $\log\left(\frac{11}{2} - \frac{1}{2n}\right) > \log\frac{11}{2} - \varepsilon$.
> 4. Applico $e^{(\cdot)}$, crescente: $\frac{11}{2} - \frac{1}{2n} > \frac{11}{2}e^{-\varepsilon} \Leftrightarrow \frac{1}{2n} < \frac{11}{2}\left(1 - e^{-\varepsilon}\right) =: \eta$, con $\eta > 0$ perché $e^{-\varepsilon} < 1$.
> 5. Per Archimede $\exists k \in \mathbb{N} : k > \frac1\eta$. Con $n = 2k + 1$, dispari: $2n > n > k > \frac1\eta$, quindi $\frac{1}{2n} < \eta$ e vale la (2).
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

## Crocette delle provette

### simulazione, domanda 1

La negazione della proposizione “$x_0 \in \mathbb{R}$ è punto di accumulazione per l'insieme $A$” equivale a

- a) esiste $r > 0$ tale che $A \cap (x_0 - r, x_0 + r)$ è vuoto.
- b) per ogni $r > 0$, per ogni $x \in A$, vale $\vert x - x_0\vert \ge r$.
- c) per ogni $r > 0$ esiste $x \in A$ tale che $\vert x - x_0\vert \ge r$.
- d) $\exists r > 0$ tale che per ogni $x \in A \setminus \{x_0\}$ vale $\vert x - x_0\vert \ge r$.

> [!example]- Soluzione
> **d**. $x_0$ è di accumulazione per $A$ se $\forall r > 0$ $\exists x \in A \setminus \{x_0\}$ con $\vert x - x_0\vert < r$; la negazione scambia i quantificatori e inverte la disuguaglianza. *(conto mio, la chiave dà solo la risposta)*

## Esercizi delle provette

### 2025, esercizio 2 (a), 12 punti in tutto

Si consideri l'insieme
$$
A := \left\{x \in \mathbb{R} : x = \frac{n}{n+1} + (-1)^n,\ n \in \mathbb{N}\right\}.
$$
Determinare l'estremo superiore e l'estremo inferiore di $A$ e dire se $A$ ammette massimo e/o minimo.

> [!example]- Soluzione
> $$
> P = \left\{x \in \mathbb{R} : x = \frac{n}{n+1} + (-1)^n,\ n \in \mathbb{N},\ n \text{ pari}\right\} = \left\{x \in \mathbb{R} : x = 1 - \frac{1}{2k+1} + 1,\ k \in \mathbb{N}\right\} = \left\{x \in \mathbb{R} : x = 2 - \frac{1}{2k+1},\ k \in \mathbb{N}\right\}
> $$
> $x_{2k} = \left\{2 - \frac{1}{2k+1}\right\}_{k\in\mathbb{N}}$ è una successione monotona crescente. Quindi
> $$
> \min\{x_{2k}\}_{k\in\mathbb{N}} = x_0 = 2 - 1 = 1
> $$
> $$
> \sup\{x_{2k}\}_{k\in\mathbb{N}} = \lim_{k\to+\infty} x_{2k} = \lim_{k\to+\infty} 2 - \frac{1}{2k+1} = 2
> $$
> Analogamente
> $$
> D = \left\{x \in \mathbb{R} : x = \frac{n}{n+1} + (-1)^n,\ n \in \mathbb{N},\ n \text{ dispari}\right\} = \left\{x \in \mathbb{R} : x = 1 - \frac{1}{2k+2} - 1,\ k \in \mathbb{N}\right\} = \left\{x \in \mathbb{R} : x = 0 - \frac{1}{2k+2},\ k \in \mathbb{N}\right\}
> $$
> $x_{2k+1} = \left\{-\frac{1}{2k+2}\right\}_{k\in\mathbb{N}}$ è una successione monotona crescente. Quindi
> $$
> \min\{x_{2k+1}\}_{k\in\mathbb{N}} = x_1 \underset{(k=0)}{=} -\frac{1}{2}
> $$
> $$
> \sup\{x_{2k+1}\}_{k\in\mathbb{N}} = \lim_{k\to+\infty} x_{2k+1} = \lim_{k\to+\infty} -\frac{1}{2k+2} = 0
> $$
> Poiché $A = P \cup D$, si ha che
> $$
> \min A = \min\left\{1, -\frac{1}{2}\right\} = -\frac{1}{2}
> $$
> $$
> \sup A = \max\{0, 2\} = 2.
> $$
> Per verificare che $2$ non è massimo per $A$ basta mostrare che:
> i) $2 \notin D$: vero perché $2 > 0 = \sup(D)$
> ii) $2 \notin P$: infatti $2 - \frac{1}{2k+1} = 2 \Leftrightarrow \frac{1}{2k+1} = 0$, assurdo.

### 2022 A, esercizio 2, 6 punti

Calcolare estremo superiore ed inferiore del seguente insieme

$$
A := \left\{\frac{n}{2n - 1} \;\Big\vert\; n \in \mathbb{N} \setminus \{0\}\right\}.
$$

Si determinino inoltre se esistono massimo e minimo di $A$ e in tal caso, calcolarli.

> [!example]- Soluzione
> $$
> A = \left\{\frac{n}{2n - 1} \;\Big\vert\; n \in \mathbb{N} \setminus \{0\}\right\} = \left\{\frac{1}{2} \cdot \frac{2n}{2n - 1} \;\Big\vert\; n \in \mathbb{N} \setminus \{0\}\right\}
> $$
> $$
> = \left\{\frac{1}{2} \cdot \frac{2n - 1 + 1}{2n - 1} \;\Big\vert\; n \in \mathbb{N} \setminus \{0\}\right\} = \left\{\frac{1}{2}\left(1 + \frac{1}{2n - 1}\right) \;\Big\vert\; n \in \mathbb{N} \setminus \{0\}\right\}
> $$
> CLAIM 1: $a_n = \left\{\frac{1}{2}\left(1 + \frac{1}{2n - 1}\right)\right\}_{n \in \mathbb{N} \setminus \{0\}}$ è successione monotona strettamente DECRESCENTE.
> PROOF. Verifichiamo per quali $n \in \mathbb{N} \setminus \{0\}$ vale $a_{n+1} < a_n$:
> $$
> \frac{1}{2}\left(1 + \frac{1}{2(n + 1) - 1}\right) < \frac{1}{2}\left(1 + \frac{1}{2n - 1}\right)
> $$
> $$
> \iff \frac{1}{2(n + 1) - 1} < \frac{1}{2n - 1}
> $$
> $$
> \iff \frac{1}{2n + 1} < \frac{1}{2n - 1} \iff 2n - 1 < 2n + 1 \iff -1 < 1
> $$
> Quindi $\forall n \in \mathbb{N} \setminus \{0\}$ $a_{n+1} < a_n \to a_n = \left\{\frac{1}{2}\left(1 + \frac{1}{2n - 1}\right)\right\}_{n \in \mathbb{N} \setminus \{0\}}$ è monotona strettamente decrescente.
> Quindi:
> $$
> \max(A) = a_1 = \frac{1}{2 \cdot 1 - 1} = \frac{1}{1} = 1
> $$
> $$
> \inf(A) = \lim_{n \to +\infty} \frac{n}{2n - 1} = \frac{1}{2}
> $$
> Chiediamoci se $\frac{1}{2}$ è anche minimo di $A$: $\frac{1}{2} \overset{?}{=} \min(A)$.
> Ciò equivale a chiedersi se $\exists n \in \mathbb{N} \setminus \{0\}$ t.c. $\frac{1}{2} = \frac{n}{2n - 1}$?
> $$
> \frac{1}{2} = \frac{n}{2n - 1} \iff 2n - 1 = 2n \iff -1 = 0 \quad \text{(Falso)}
> $$
> Quindi $\frac{1}{2} \notin A$ e $\frac{1}{2}$ non è minimo di $A$.
> $$
> \max(A) = \sup(A) = 1, \quad \inf(A) = \frac{1}{2}, \quad \nexists \min(A)
> $$

## Esercizi dei fogli e delle esercitazioni

Consegna del III tutoraggio (Barbon, Favari, Bellomo), «Estremo Superiore e Inferiore con Massimi e Minimi»: «Determinare estremo superiore e inferiore dei seguenti insiemi, specificando se coincidono con, rispettivamente, il massimo e il minimo. Giustificare ogni affermazione! (gli esercizi con (*) sono quelli più difficili).»

### Tutoraggio 3 complementi, esercizio 1

$A = (0, 1)$

> [!example]- Soluzione
> **$\sup A = 1$.**
> 1. (1): ogni $x \in (0, 1)$ ha $x < 1$.
> 2. (2): sia $\varepsilon > 0$. Se $\varepsilon \leq 1$ prendo $x = 1 - \frac\varepsilon2$: sta in $(0, 1)$ perché $0 < \frac\varepsilon2 \leq \frac12$ dà $\frac12 \leq x < 1$, ed è $> 1 - \varepsilon$ perché $\frac\varepsilon2 < \varepsilon$. Se $\varepsilon > 1$ va bene $x = \frac12$.
>
> **$\inf A = 0$.**
> 1. (3): ogni $x \in A$ ha $x > 0$.
> 2. (4): sia $\varepsilon > 0$. Se $\varepsilon \leq 1$ prendo $x = \frac\varepsilon2 \in \left(0, \frac12\right] \subset A$, con $x < \varepsilon$. Se $\varepsilon > 1$ va bene $x = \frac12 < \varepsilon$.
>
> **Max e min.** $1 \notin A$ e $0 \notin A$: niente massimo, niente minimo.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Tutoraggio 3 complementi, esercizio 2

$A = (0, 1]$

> [!example]- Soluzione
> **$\max A = \sup A = 1$.** $1 \in A$ e $x \leq 1$ per ogni $x \in A$: un maggiorante che sta in $A$ è il massimo, quindi anche il sup. La (2) vale con $x = 1$: $1 > 1 - \varepsilon$ per ogni $\varepsilon > 0$.
>
> **$\inf A = 0$.**
> 1. (3): $x > 0$ per ogni $x \in A$.
> 2. (4): sia $\varepsilon > 0$. Se $\varepsilon \leq 2$ prendo $x = \frac\varepsilon2 \in (0, 1] = A$, con $\frac\varepsilon2 < \varepsilon$. Se $\varepsilon > 2$ va bene $x = 1 < \varepsilon$.
>
> **Min?** $0 \notin A$: il minimo non esiste.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Tutoraggio 3 complementi, esercizio 3

$A = \left\{\frac{1}{n+1} : n \in \mathbb{N}\right\}$

> [!example]- Soluzione
> $A = \left\{1, \frac12, \frac13, \frac14, \dots\right\}$.
>
> **$\max A = \sup A = 1$.**
> 1. Con $n = 0$: $\frac{1}{0+1} = 1 \in A$.
> 2. (1): $n + 1 \geq 1$, quindi $\frac{1}{n+1} \leq 1$ per ogni $n$.
> 3. Maggiorante che sta in $A$: è il massimo.
>
> **$\inf A = 0$.**
> 1. (3): $\frac{1}{n+1} > 0$ per ogni $n$.
> 2. (4): sia $\varepsilon > 0$. Voglio $\frac{1}{n+1} < \varepsilon$.
> 3. $\frac{1}{n+1} < \varepsilon \Leftrightarrow n + 1 > \frac1\varepsilon$.
> 4. Per Archimede $\exists \bar{n} \in \mathbb{N} : \bar{n} > \frac1\varepsilon$. Allora $\bar{n} + 1 > \bar{n} > \frac1\varepsilon$.
> 5. Rileggendo il passo 3 all'indietro: $x_{\bar{n}} = \frac{1}{\bar{n}+1} < \varepsilon$.
>
> **Min?** $\frac{1}{n+1} = 0$ non ha soluzioni: $0 \notin A$, il minimo non esiste.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Tutoraggio 3 complementi, esercizio 4

$A = \left\{\frac{(-1)^n n}{n+1} : n \in \mathbb{N}\right\}$

> [!example]- Soluzione
> Primi termini: $0, -\frac12, \frac23, -\frac34, \frac45, \dots$ Poiché $\frac{n}{n+1} = 1 - \frac{1}{n+1}$:
> - $n$ pari: $x_n = 1 - \frac{1}{n+1}$, cioè $0, \frac23, \frac45, \frac67, \dots$, che crescono verso $1$;
> - $n$ dispari: $x_n = -1 + \frac{1}{n+1}$, cioè $-\frac12, -\frac34, -\frac56, \dots$, che scendono verso $-1$.
>
> **$\sup A = 1$.**
> 1. (1): sui pari $x_n = 1 - \frac{1}{n+1} < 1$; sui dispari $x_n < 0 < 1$.
> 2. (2): sia $\varepsilon > 0$. Cerco $n$ pari con $1 - \frac{1}{n+1} > 1 - \varepsilon$, cioè $\frac{1}{n+1} < \varepsilon$, cioè $n + 1 > \frac1\varepsilon$.
> 3. Scrivo $n = 2k$: serve $2k + 1 > \frac1\varepsilon$. Per Archimede $\exists k \in \mathbb{N} : k > \frac1\varepsilon$, quindi $2k + 1 > k > \frac1\varepsilon$.
> 4. Con $\bar{n} = 2k$, pari, rileggendo all'indietro $x_{\bar{n}} > 1 - \varepsilon$.
>
> **$\inf A = -1$.**
> 1. (3): sui dispari $x_n = -1 + \frac{1}{n+1} > -1$; sui pari $x_n \geq 0 > -1$.
> 2. (4): sia $\varepsilon > 0$. Cerco $n$ dispari, $n = 2k + 1$, con $-1 + \frac{1}{2k+2} < -1 + \varepsilon$, cioè $2k + 2 > \frac1\varepsilon$. Per Archimede $\exists k \in \mathbb{N} : k > \frac1\varepsilon$, quindi $2k + 2 > k > \frac1\varepsilon$ e $\bar{n} = 2k + 1$ va bene.
>
> **Max e min.** $x_n = 1$ o $x_n = -1$ richiederebbe $\frac{1}{n+1} = 0$: niente massimo, niente minimo.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Tutoraggio 3 complementi, esercizio 5

$A = \left\{\frac{1}{2^n} : n \in \mathbb{N}\right\}$

> [!example]- Soluzione
> **$\max A = \sup A = 1$.** Con $n = 0$, $\frac{1}{2^0} = 1 \in A$; (1): $2^n \geq 1$ per ogni $n$, quindi $\frac{1}{2^n} \leq 1$.
>
> **$\inf A = 0$.**
> 1. (3): $\frac{1}{2^n} > 0$ per ogni $n$.
> 2. $2^n \geq n + 1$ per ogni $n \in \mathbb{N}$: per induzione, con $n = 0$ è $1 \geq 1$; se $2^n \geq n + 1$, allora $2^{n+1} = 2 \cdot 2^n \geq 2(n+1) = 2n + 2 \geq n + 2$.
> 3. Passando ai reciproci: $\frac{1}{2^n} \leq \frac{1}{n+1}$.
> 4. (4): sia $\varepsilon > 0$. Per Archimede $\exists \bar{n} \in \mathbb{N} : \bar{n} > \frac1\varepsilon$, quindi $\frac{1}{\bar{n}+1} < \varepsilon$ e $\frac{1}{2^{\bar{n}}} \leq \frac{1}{\bar{n}+1} < \varepsilon$.
>
> **Min?** $\frac{1}{2^n} = 0$ non ha soluzioni: niente minimo.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Tutoraggio 3 complementi, esercizio 6

$A = \left\{n + \frac{5}{n+1} : n \in \mathbb{N}\right\}$

> [!example]- Soluzione
> | $n$ | 0 | 1 | 2 | 3 | 4 |
> | --- | --- | --- | --- | --- | --- |
> | $x_n$ | $5$ | $\frac72$ | $\frac{11}{3}$ | $\frac{17}{4}$ | $5$ |
>
> **$\min A = \inf A = \frac72$.**
> 1. $\frac72 = x_1 \in A$.
> 2. (3): $n + \frac{5}{n+1} \geq \frac72$; moltiplico per $2(n+1) > 0$: $2n(n+1) + 10 \geq 7(n+1)$, cioè $2n^2 - 5n + 3 \geq 0$.
> 3. $2n^2 - 5n + 3 = (n-1)(2n-3)$, negativo solo per $1 < n < \frac32$, dove non c'è nessun naturale. Quindi la disuguaglianza vale per ogni $n \in \mathbb{N}$, con l'uguale in $n = 1$.
> 4. Un minorante che sta in $A$ è il minimo, quindi anche l'inf.
>
> **$\sup A = +\infty$.**
> 1. $\frac{5}{n+1} > 0$, quindi $x_n > n$.
> 2. Sia $M \in \mathbb{R}$. Per Archimede $\exists \bar{n} \in \mathbb{N} : \bar{n} > M$. Allora $x_{\bar{n}} > \bar{n} > M$: nessun $M$ è un maggiorante. Niente massimo.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Tutoraggio 3 complementi, esercizio 7

$A = \left\{n + \frac{2026}{n+1} : n \in \mathbb{N}\right\}$

> [!example]- Soluzione
> **$\sup A = +\infty$**, come nell'esercizio 6: $x_n > n$, e dato $M$, per Archimede $\exists \bar{n} \in \mathbb{N} : \bar{n} > M$, quindi $x_{\bar{n}} > \bar{n} > M$. Niente massimo.
>
> **Dove cambia segno la differenza dei termini consecutivi.**
> 1. $x_{n+1} - x_n = 1 + \frac{2026}{n+2} - \frac{2026}{n+1} = 1 - \frac{2026}{(n+1)(n+2)}$.
> 2. $x_{n+1} > x_n \Leftrightarrow (n+1)(n+2) > 2026$.
> 3. Con $n = 43$: $44 \cdot 45 = 1980 < 2026$, quindi $x_{44} < x_{43}$. Con $n = 44$: $45 \cdot 46 = 2070 > 2026$, quindi $x_{45} > x_{44}$.
> 4. Per $n \leq 43$ la successione scende, da $n = 44$ in poi sale.
>
> **$\min A = \inf A = x_{44} = 44 + \frac{2026}{45} = \frac{4006}{45}$.** Ogni termine è $\geq x_{44}$, e $x_{44} \in A$.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Tutoraggio 3 complementi, esercizio 8

$A = \left\{x + \frac1x : x \in \mathbb{R},\ x > 0\right\}$

> [!example]- Soluzione
> Prove: $x = \frac12$ dà $\frac52$, $x = 1$ dà $2$, $x = 2$ dà $\frac52$.
>
> **$\min A = \inf A = 2$.**
> 1. $(x-1)^2 \geq 0$ per ogni $x$, cioè $x^2 + 1 \geq 2x$.
> 2. Divido per $x > 0$: $x + \frac1x \geq 2$.
> 3. Con $x = 1$ si ottiene $2$, quindi $2 \in A$: è il minimo e l'inf.
>
> **$\sup A = +\infty$.**
> 1. $\frac1x > 0$, quindi $x + \frac1x > x$.
> 2. Dato $M \in \mathbb{R}$, prendo $x = \vert M\vert + 1 > 0$: allora $x + \frac1x > \vert M\vert + 1 > M$. Niente massimo.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Tutoraggio 3 complementi, esercizio 9 (*)

$A = \left\{\sqrt{n} - \lfloor\sqrt{n}\rfloor : n \in \mathbb{N}\right\}$

> [!example]- Soluzione
> **$\min A = \inf A = 0$.** Per definizione di parte intera $\lfloor\sqrt n\rfloor \leq \sqrt n$, quindi ogni elemento è $\geq 0$; e $0 \in A$ (con $n = 0$, o qualunque quadrato perfetto).
>
> **$\sup A = 1$.**
> 1. (1): $\sqrt n < \lfloor \sqrt n \rfloor + 1$, quindi $\sqrt n - \lfloor\sqrt n\rfloor < 1$.
> 2. (2): per $k \geq 1$ prendo $n = k^2 + 2k$. Siccome $k^2 \leq k^2 + 2k < (k+1)^2$, vale $k \leq \sqrt n < k + 1$, cioè $\lfloor\sqrt n\rfloor = k$.
> 3. Razionalizzo: $\sqrt{k^2 + 2k} - k = \frac{(k^2 + 2k) - k^2}{\sqrt{k^2 + 2k} + k} = \frac{2k}{\sqrt{k^2 + 2k} + k}$.
> 4. Il denominatore è $< (k+1) + k = 2k + 1$, quindi l'elemento è $> \frac{2k}{2k+1} = 1 - \frac{1}{2k+1}$.
> 5. Sia $\varepsilon > 0$. Per Archimede $\exists k \in \mathbb{N} : k > \frac1\varepsilon$, con $k \geq 1$ perché $\frac1\varepsilon > 0$; allora $2k + 1 > k > \frac1\varepsilon$, cioè $1 - \frac{1}{2k+1} > 1 - \varepsilon$.
> 6. Con $\bar{n} = k^2 + 2k$ l'elemento è $> 1 - \varepsilon$.
>
> **Max?** Ogni elemento è $< 1$: $1 \notin A$, niente massimo.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Tutoraggio 3 (Successioni e loro limiti), esercizio 1

Determinare l'estremo superiore e inferiore del seguente insieme, specificando se coincidono, rispettivamente, con il massimo e il minimo.
$$
A = \left\{\ln\left(1 + (-1)^n \frac{n}{n+1}\right) : n \in \mathbb{N}\right\}
$$
Ogni affermazione deve essere giustificata.

> [!example]- Soluzione
> **Pari**, $n = 2k$: l'argomento è $1 + \frac{n}{n+1} = \frac{2n+1}{n+1} = 2 - \frac{1}{n+1}$. Per $n = 0$ vale $1$ (elemento $\ln 1 = 0$), poi cresce verso $2$.
> **Dispari**, $n = 2k + 1$: l'argomento è $1 - \frac{n}{n+1} = \frac{1}{n+1}$. L'elemento è $\ln\frac{1}{n+1} = -\ln(n+1)$.
>
> **$\sup A = \ln 2$.**
> 1. (1) sui pari: l'argomento è $< 2$ e $\ln$ è crescente, quindi l'elemento è $< \ln 2$. Sui dispari: $n + 1 \geq 2$, quindi $-\ln(n+1) \leq -\ln 2 < 0 < \ln 2$.
> 2. (2): sia $\varepsilon > 0$. Cerco $n$ pari con $\ln\left(2 - \frac{1}{n+1}\right) > \ln 2 - \varepsilon$.
> 3. Applico $e^x$, crescente: $2 - \frac{1}{n+1} > e^{\ln 2 - \varepsilon} = 2e^{-\varepsilon} \Leftrightarrow \frac{1}{n+1} < 2\left(1 - e^{-\varepsilon}\right)$, positivo perché $e^{-\varepsilon} < 1$.
> 4. $\Leftrightarrow n + 1 > c$, con $c = \frac{1}{2(1 - e^{-\varepsilon})}$.
> 5. Per Archimede $\exists k \in \mathbb{N} : k > c$; con $n = 2k$ si ha $n + 1 = 2k + 1 > k > c$, e l'elemento è $> \ln 2 - \varepsilon$.
>
> **Max?** $\ln 2$ richiederebbe $\frac{1}{n+1} = 0$: niente massimo.
>
> **$\inf A = -\infty$.**
> 1. Dato $M \in \mathbb{R}$, cerco $n$ dispari con $-\ln(n+1) < M \Leftrightarrow \ln(n+1) > -M \Leftrightarrow n + 1 > e^{-M}$.
> 2. Per Archimede $\exists k \in \mathbb{N} : k > e^{-M}$. Con $n = 2k + 1$: $n + 1 = 2k + 2 > k > e^{-M}$, e l'elemento è $< M$.
> 3. Nessun $M$ è un minorante: niente minimo.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Foglio 1 (2015-2016), esercizio 1

Dite se i seguenti insiemi sono limitati inferiormente/superiormente, limitati. In caso affermativo, determinate l'estremo superiore e l'estremo inferiore. Dite se sono massimo e/o minimo, rispettivamente.

### Foglio 1, esercizio 1 i)

$A = \left\{x_n = \frac{n^2 + 3n + 2}{n^2},\ n \in \mathbb{N},\ n \geq 1\right\}$

> [!example]- Soluzione
> $x_n = 1 + \frac3n + \frac{2}{n^2}$. Primi elementi: $x_1 = 6$, $x_2 = 3$, $x_3 = \frac{20}{9}$, $x_4 = \frac{15}{8}$: decrescente.
>
> **$\max A = \sup A = 6$.** $x_n \leq x_1 = 6$ per ogni $n$, e $6 \in A$.
>
> **$\inf A = 1$.**
> 1. (3): $\frac3n + \frac{2}{n^2} > 0$, quindi $x_n > 1$.
> 2. (4): sia $\eta > 1$, cioè $\eta = 1 + \varepsilon$ con $\varepsilon > 0$. Siccome $\frac{2}{n^2} \leq \frac2n$ per $n \geq 1$, basta $\frac5n < \varepsilon$, cioè $n > \frac5\varepsilon$, che esiste per Archimede. Per quell'$n$, $x_n \leq 1 + \frac5n < 1 + \varepsilon = \eta$.
>
> **Min?** $x_n = 1$ richiederebbe $\frac3n + \frac{2}{n^2} = 0$: impossibile. Il minimo non esiste. $A$ è limitato: $1 < x_n \leq 6$.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Foglio 1, esercizio 1 ii)

$A = \left\{x_n = \frac{3n - 2}{n},\ n \in \mathbb{N},\ n \geq 1\right\}$

> [!example]- Soluzione
> $x_n = 3 - \frac2n$. Primi termini: $x_1 = 1$, $x_2 = 2$, $x_3 = \frac73$, $x_4 = \frac52$.
>
> **$\min A = \inf A = 1$.** $x_1 = 1 \in A$; (3): $n \geq 1$ dà $\frac2n \leq 2$, quindi $x_n \geq 3 - 2 = 1$.
>
> **$\sup A = 3$.**
> 1. (1): $\frac2n > 0$, quindi $x_n < 3$.
> 2. (2): sia $\varepsilon > 0$. $3 - \frac2n > 3 - \varepsilon \Leftrightarrow \frac2n < \varepsilon \Leftrightarrow n > \frac2\varepsilon$.
> 3. Per Archimede $\exists \bar{n} \in \mathbb{N} : \bar{n} > \frac2\varepsilon$, e $\bar{n} \geq 1$ perché $\frac2\varepsilon > 0$. Rileggendo all'indietro, $x_{\bar{n}} > 3 - \varepsilon$.
>
> **Max?** $x_n = 3$ richiederebbe $\frac2n = 0$: niente massimo. $1 \leq x_n < 3$.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Foglio 1, esercizio 1 iii)

$A = \{x_n = n^2 - 2n - 3,\ n \in \mathbb{N},\ n \geq 1\}$

> [!example]- Soluzione
> $n^2 - 2n - 3 = (n-1)^2 - 4$.
>
> **$\min A = \inf A = -4$.** $(n-1)^2 \geq 0$, quindi $x_n \geq -4$; $x_1 = -4 \in A$.
>
> **$\sup A = +\infty$.**
> 1. Per $n \geq 1$, $k = n - 1$ è un naturale e $k^2 \geq k$.
> 2. Quindi $x_n = (n-1)^2 - 4 \geq (n-1) - 4 = n - 5$.
> 3. Dato $M \in \mathbb{R}$, per Archimede $\exists k \in \mathbb{N} : k > M$. Con $\bar{n} = k + 5 \geq 1$: $x_{\bar{n}} \geq \bar{n} - 5 = k > M$.
> 4. Nessun maggiorante: illimitato superiormente, niente massimo.
>
> $A$ è limitato inferiormente ma non superiormente.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Foglio 1, esercizio 1 iv)

$A = \left\{x_n = (-1)^n \frac{3n - 1}{n},\ n \in \mathbb{N},\ n \geq 1\right\}$

> [!example]- Soluzione
> $\frac{3n-1}{n} = 3 - \frac1n$, quindi $x_n = (-1)^n\left(3 - \frac1n\right)$.
> - $n$ pari: $x_n = 3 - \frac1n$, cioè $\frac52, \frac{11}{4}, \frac{17}{6}, \dots$, crescenti verso $3$;
> - $n$ dispari: $x_n = -\left(3 - \frac1n\right)$, cioè $-2, -\frac83, -\frac{14}{5}, \dots$, decrescenti verso $-3$.
>
> **Limitato.** $0 < 3 - \frac1n < 3$, quindi $-3 < x_n < 3$.
>
> **$\sup A = 3$.** (1): $x_n < 3$ per ogni $n$. (2): sia $N < 3$ e $\varepsilon = 3 - N > 0$. Per Archimede esiste $k \geq 1$ con $k > \frac1\varepsilon$; prendo $n = 2k$, pari, con $\frac1n \leq \frac1k < \varepsilon$. Allora $x_n = 3 - \frac1n > 3 - \varepsilon = N$.
>
> **$\inf A = -3$.** Stesso ragionamento con $n = 2k + 1$ dispari: $\frac1n < \frac1k < \varepsilon$, quindi $x_n = -3 + \frac1n < -3 + \varepsilon$.
>
> **Max e min.** $x_n = \pm 3$ richiederebbe $\frac1n = 0$: né $3$ né $-3$ stanno in $A$. Niente massimo, niente minimo.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Foglio 1, esercizio 1 v)

$A = \left\{x_n = (-1)^n \frac{3n + 1}{n},\ n \in \mathbb{N},\ n \geq 1\right\}$

> [!example]- Soluzione
> $\frac{3n+1}{n} = 3 + \frac1n$.
> - $n$ pari ($n \geq 2$): $x_n = 3 + \frac1n$, cioè $\frac72, \frac{13}{4}, \frac{19}{6}, \dots$, che scendono verso $3$;
> - $n$ dispari: $x_n = -3 - \frac1n$, cioè $-4, -\frac{10}{3}, -\frac{16}{5}, \dots$, che salgono verso $-3$.
>
> **$\max A = \sup A = \frac72$.** $x_2 = \frac72 \in A$. (1) pari: $n \geq 2$ dà $\frac1n \leq \frac12$, quindi $x_n \leq \frac72$; dispari: $x_n < 0 < \frac72$.
>
> **$\min A = \inf A = -4$.** $x_1 = -4 \in A$. (3) dispari: $n \geq 1$ dà $\frac1n \leq 1$, quindi $x_n = -3 - \frac1n \geq -4$; pari: $x_n > 0 > -4$.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Foglio 1, esercizio 1 vi)

$A = \{x \in \mathbb{R} : -6x^2 - \vert x\vert + 1 > 0\}$

> [!example]- Soluzione
> 1. Siccome $x^2 = \vert x\vert^2$, pongo $t = \vert x\vert \geq 0$: $-6t^2 - t + 1 > 0$, cioè $6t^2 + t - 1 < 0$.
> 2. Le radici di $6t^2 + t - 1$ sono $t = \frac{-1 \pm 5}{12}$, cioè $t = \frac13$ e $t = -\frac12$. La parabola è negativa fra le radici: $-\frac12 < t < \frac13$.
> 3. Con $t = \vert x\vert \geq 0$ resta $\vert x\vert < \frac13$, cioè
> $$
> A = \left(-\tfrac13, \tfrac13\right)
> $$
>
> **Sup e inf.** Intervallo aperto: $\sup A = \frac13$, $\inf A = -\frac13$; gli estremi non appartengono ad $A$, quindi niente massimo e niente minimo. (2): se $N < \frac13$, il punto medio fra $\max(N, 0)$ e $\frac13$ sta in $\left[0, \frac13\right) \subset A$ ed è maggiore di $N$.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Foglio 1, esercizio 1 vii)

$A = \left\{x_n = (1 - \cos n\pi)\,n + \frac1n,\ n \in \mathbb{N},\ n \geq 1\right\}$

> [!example]- Soluzione
> $\cos n\pi = (-1)^n$.
> - $n$ pari: $1 - \cos n\pi = 0$, quindi $x_n = \frac1n$: $\frac12, \frac14, \frac16, \dots$
> - $n$ dispari: $1 - \cos n\pi = 2$, quindi $x_n = 2n + \frac1n$: $3, \frac{19}{3}, \frac{51}{5}, \dots$
>
> **$\inf A = 0$.**
> 1. (3): sui pari $\frac1n > 0$, sui dispari $2n + \frac1n > 0$.
> 2. (4): sia $\varepsilon > 0$. Cerco $n$ pari con $\frac1n < \varepsilon$, cioè $n > \frac1\varepsilon$. Per Archimede $\exists k \in \mathbb{N} : k > \frac1\varepsilon$, con $k \geq 1$ perché $\frac1\varepsilon > 0$. Con $n = 2k$: $2k > k > \frac1\varepsilon$, quindi $x_{2k} = \frac{1}{2k} < \varepsilon$.
>
> **Min?** $x_n = 0$ non succede mai: niente minimo.
>
> **$\sup A = +\infty$.**
> 1. Sui dispari $x_n = 2n + \frac1n > 2n > n$.
> 2. Dato $M \in \mathbb{R}$, per Archimede $\exists k \in \mathbb{N} : k > M$. Con $n = 2k + 1$, dispari: $n > k > M$, e $x_n > n > M$.
> 3. Illimitato superiormente, niente massimo.
>
> $A$ è limitato inferiormente, non superiormente.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Foglio 1, esercizio 1 viii)

$A = \left\{x_n = \cos\frac{n\pi}{6},\ n \in \mathbb{N},\ n \geq 1\right\}$

> [!example]- Soluzione
> L'angolo $\frac{n\pi}{6}$ avanza di $30°$ alla volta e dopo $n = 12$ ha fatto un giro: i valori si ripetono con periodo $12$. Calcolo $n = 1, \dots, 12$:
>
> | $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | $x_n$ | $\frac{\sqrt3}{2}$ | $\frac12$ | $0$ | $-\frac12$ | $-\frac{\sqrt3}{2}$ | $-1$ | $-\frac{\sqrt3}{2}$ | $-\frac12$ | $0$ | $\frac12$ | $\frac{\sqrt3}2$ | $1$ |
>
> $A = \left\{-1, -\frac{\sqrt3}{2}, -\frac12, 0, \frac12, \frac{\sqrt3}{2}, 1\right\}$ è un insieme finito, quindi ha massimo e minimo: $\max A = \sup A = 1$ (per $n = 12$) e $\min A = \inf A = -1$ (per $n = 6$).
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Foglio 1, esercizio 1 ix)

$A = \{\vert x\vert : x^2 < -2x + 3\}$

> [!example]- Soluzione
> **La disequazione.**
> 1. $x^2 < -2x + 3 \Leftrightarrow x^2 + 2x - 3 < 0$.
> 2. $x^2 + 2x - 3 = (x+3)(x-1)$, radici $-3$ e $1$; parabola verso l'alto, negativa fra le radici: $-3 < x < 1$.
>
> **L'immagine.**
> 1. Per $x \in (-3, 0]$: $\vert x\vert = -x$, che prende tutti i valori in $[0, 3)$.
> 2. Per $x \in [0, 1)$: $\vert x\vert = x$, valori in $[0, 1)$, già contenuti.
> 3. Quindi $A = [0, 3)$.
>
> **$\min A = \inf A = 0$:** $0 = \vert 0\vert \in A$ e ogni modulo è $\geq 0$.
>
> **$\sup A = 3$.**
> 1. (1): ogni $y \in A$ è $< 3$.
> 2. (2): sia $0 < \varepsilon \leq 3$. Prendo $x = -\left(3 - \frac\varepsilon2\right) \in \left(-3, -\frac32\right]$, che risolve la disequazione. Il suo modulo è $y = 3 - \frac\varepsilon2 \in A$, e $y > 3 - \varepsilon$. Per $\varepsilon > 3$ basta lo stesso elemento costruito per $\varepsilon = 3$.
>
> **Max?** $3 \notin A$: servirebbe $x = 3$ o $x = -3$, e nessuno dei due sta in $(-3, 1)$. Niente massimo.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

### Foglio 1, esercizio 1 x)

$A = \{x : \vert x - 1\vert \leq \vert\,\vert x - 1\vert - 2\,\vert\}$

> [!example]- Soluzione
> 1. Con $t = \vert x - 1\vert \geq 0$: $t \leq \vert t - 2\vert$.
> 2. Caso $t \geq 2$: $\vert t - 2\vert = t - 2$, e $t \leq t - 2 \Leftrightarrow 0 \leq -2$, falso. Nessuna soluzione.
> 3. Caso $0 \leq t < 2$: $\vert t - 2\vert = 2 - t$, e $t \leq 2 - t \Leftrightarrow t \leq 1$.
> 4. Quindi $0 \leq \vert x - 1\vert \leq 1 \Leftrightarrow -1 \leq x - 1 \leq 1 \Leftrightarrow 0 \leq x \leq 2$.
> 5. $A = [0, 2]$.
>
> **$\max A = \sup A = 2$, $\min A = \inf A = 0$:** intervallo chiuso, gli estremi stanno in $A$.
>
> *(svolgimento dalle note, il foglio dà solo il risultato)*

## Dal libro

Integrazioni da Bramanti-Pagani-Salsa, cap. 1 (p.13-35). Il lessico e la notazione del prof restano quelli della sezione «Alla lettera dalle slide»: qui c'è ciò che il libro aggiunge. I numeri di pagina sono quelli stampati nel libro. Il libro non tratta la caratterizzazione con $\varepsilon$, la proprietà di Archimede, la parte intera e la densità di $\mathbb{Q}$: quelle dimostrazioni le ho scritte io a partire dall'assioma di completezza, e lo segnalo nei punti in cui compaiono.

### Sommatorie, fattoriale, coefficienti binomiali (libro, §2, p.13-17)

Qui c'è solo ciò che serve alle dimostrazioni per induzione di sotto e agli esercizi sulle somme.

> [!abstract] Sommatoria (libro, Def. 1.1, p.13)
> Dati $n$ numeri reali $a_1, \dots, a_n$, la loro somma $a_1 + a_2 + \dots + a_n$ si scrive $\sum_{i=1}^{n} a_i$. Il simbolo $i$ è l'**indice**; è **muto**: si può rinominare in $j$ o $k$ (in tutte le sue occorrenze) senza cambiare la somma. Cambiano invece i limiti: $\sum_{i=1}^{n} i^2 \neq \sum_{i=1}^{m} i^2$ se $n \neq m$.

> [!abstract] Proprietà formali (libro, Prop. 1.1, p.14)
> 1. Costante moltiplicativa: $\sum_{k=1}^{n} c\, a_k = c \sum_{k=1}^{n} a_k$.
> 2. Termine costante: $\sum_{k=1}^{n} c = c \cdot n$.
> 3. Somma: $\sum_{k=1}^{n} a_k + \sum_{k=1}^{n} b_k = \sum_{k=1}^{n} (a_k + b_k)$.
> 4. Scomposizione: $\sum_{k=1}^{n+m} a_k = \sum_{k=1}^{n} a_k + \sum_{k=n+1}^{n+m} a_k$.
> 5. Traslazione: $\sum_{k=1}^{n} a_k = \sum_{k=1+m}^{n+m} a_{k-m}$.
> 6. Riflessione: $\sum_{k=1}^{n} a_k = \sum_{k=1}^{n} a_{n-k+1} = \sum_{k=0}^{n-1} a_{n-k}$.

Il libro dice che si verificano scrivendo le somme per esteso. Un esempio della 5: $\sum_{k=1}^{3} a_k = a_1 + a_2 + a_3$ e, con $m = 2$, $\sum_{k=3}^{5} a_{k-2} = a_1 + a_2 + a_3$.

> [!abstract] Somma geometrica (libro, Prop. 1.2, formula 2.1, p.15)
> Per $q \neq 1$ e $n \in \mathbb{N}$: $\displaystyle\sum_{k=0}^{n} q^k = \frac{1 - q^{n+1}}{1 - q}$. Per $q = 1$ la somma vale $n + 1$.

> [!note]- Dimostrazione
> Si prova l'identità equivalente $(1 - q)\sum_{k=0}^{n} q^k = 1 - q^{n+1}$ (si può dividere per $1 - q$ perché $q \neq 1$).
>
> 1. Si distribuisce: $(1 - q)\sum_{k=0}^{n} q^k = \sum_{k=0}^{n} q^k - \sum_{k=0}^{n} q^{k+1}$ (proprietà 1 e 3).
> 2. Nella seconda somma si trasla l'indice (proprietà 5): $\sum_{k=0}^{n} q^{k+1} = \sum_{j=1}^{n+1} q^j$.
> 3. Le due somme hanno gli stessi termini da $q^1$ a $q^n$. Resta solo il termine $q^0 = 1$ della prima e il termine $q^{n+1}$ della seconda: la differenza è $1 - q^{n+1}$. $\square$

**Fattoriale** (libro, p.15). $n! = 1 \cdot 2 \cdots n$ per $n \geq 1$, e per definizione $0! = 1$. Vale $n! = n\,(n-1)!$. Per $0 < k < n$: $\frac{n!}{(n-k)!} = n(n-1)\cdots(n-k+1)$ (prodotto di $k$ fattori che scendono da $n$). Esempio: $\frac{100!}{95!} = 100 \cdot 99 \cdot 98 \cdot 97 \cdot 96$. Il numero di modi di ordinare $n$ oggetti distinti è $n!$.

**Coefficienti binomiali** (libro, p.16-17). Per $0 \leq k \leq n$:

$$
\binom{n}{k} = \frac{n!}{k!\,(n-k)!} = \frac{n(n-1)\cdots(n-k+1)}{k!}.
$$

Sono i coefficienti dello sviluppo di $(a+b)^n$ (formula di Newton, più sotto). Proprietà (libro, 2.3): $\binom{n}{0} = \binom{n}{n} = 1$ e, per $1 \leq k \leq n$, la **regola di Pascal**

$$
\binom{n+1}{k} = \binom{n}{k-1} + \binom{n}{k}.
$$

La regola di Pascal permette di costruire il **triangolo di Tartaglia**: riga $n = 0$ è $1$; ogni riga inizia e finisce con $1$, e ogni numero interno è la somma dei due numeri sopra di lui nella riga precedente. Le prime righe sono $1$; $1, 1$; $1, 2, 1$; $1, 3, 3, 1$; $1, 4, 6, 4, 1$; $1, 5, 10, 10, 5, 1$. Esempio del libro (p.17): $(a+b)^5 = a^5 + 5a^4 b + 10a^3 b^2 + 10a^2 b^3 + 5ab^4 + b^5$.

> [!note]- Dimostrazione
> Dimostrazione diretta della regola di Pascal (libro, Complementi es. 3 e §7 es. 13), per $1 \leq k \leq n$.
>
> 1. Per definizione $\binom{n}{k-1} = \frac{n!}{(k-1)!\,(n-k+1)!}$ e $\binom{n}{k} = \frac{n!}{k!\,(n-k)!}$.
> 2. Si porta tutto a denominatore comune $k!\,(n-k+1)!$. Nel primo addendo mancano il fattore $k$ (perché $k! = k\,(k-1)!$), nel secondo il fattore $n - k + 1$ (perché $(n-k+1)! = (n-k+1)\,(n-k)!$):
>
> $$
> \binom{n}{k-1} + \binom{n}{k} = \frac{n!\,\big(k + (n-k+1)\big)}{k!\,(n-k+1)!} = \frac{n!\,(n+1)}{k!\,(n+1-k)!}.
> $$
> 3. Poiché $n!\,(n+1) = (n+1)!$ e $n + 1 - k = (n+1) - k$, il membro destro è $\frac{(n+1)!}{k!\,((n+1)-k)!} = \binom{n+1}{k}$. $\square$

### Campi ordinati e confronto con gli assiomi del prof (libro, §3, p.18-20)

Il libro presenta $\mathbb{Q}$ e $\mathbb{R}$ con quattro gruppi di proprietà. Gli stessi fatti sono negli assiomi (1)-(10) del prof (slide 42-43), raggruppati in modo diverso.

| Libro | Contenuto | Assiomi del prof |
| --- | --- | --- |
| $R_1$ | somma commutativa, associativa, con zero e opposto | (1), (2), (4), (5) per la somma |
| $R_2$ | prodotto commutativo, associativo, con unità e reciproco di $a \neq 0$, e distributiva | (1), (2), (4), (5) per il prodotto, (3) |
| $R_3$ | $\leq$ è un ordine totale compatibile con somma e prodotto | (6), (7), (8), (9) (e la transitività, vedi sotto) |
| $R_4$ | ogni sottoinsieme non vuoto e limitato superiormente ha estremo superiore | (10) |

**Definizioni (libro, Def. 1.2 e 1.4, p.20 e 22).**
- Un **campo** è un insieme con due operazioni che soddisfano $R_1$ e $R_2$.
- Un **campo ordinato** soddisfa anche $R_3$.
- $\mathbb{R}$ si definisce **assiomaticamente** come un campo ordinato che soddisfa $R_4$. Il libro (p.22) osserva che l'esistenza di $\mathbb{R}$ con $R_4$ non si può ricavare dalla «definizione ingenua» con gli allineamenti decimali: per questo $R_4$ viene assunta come parte della definizione, esattamente come fa il prof con l'assioma (10).
- $\mathbb{Q}$ è un campo ordinato ma **non** soddisfa $R_4$.

**Relazione d'ordine (libro, p.19).** $\leq$ è una relazione d'ordine se per ogni $a, b, c$ valgono:
- riflessiva: $a \leq a$;
- antisimmetrica: $a \leq b$ e $b \leq a$ implicano $a = b$;
- transitiva: $a \leq b$ e $b \leq c$ implicano $a \leq c$.

L'ordine è **totale** se due elementi qualsiasi sono sempre confrontabili: $a \leq b$ oppure $b \leq a$ (è l'assioma (6), «dicotomia», del prof).

> [!warning] Ordinato non vuol dire totalmente ordinato (libro, p.19)
> L'insieme $\mathcal{P}(X)$ delle parti di $X$ con la relazione $\subseteq$ è ordinato (riflessiva: $A \subseteq A$; antisimmetrica: $A \subseteq B$ e $B \subseteq A$ implicano $A = B$; transitiva: $A \subseteq B \subseteq C$ implica $A \subseteq C$), ma non totalmente ordinato. Esempio: in $\mathcal{P}(\{1,2\})$, i due insiemi $\{1\}$ e $\{2\}$ non sono confrontabili, perché né $\{1\} \subseteq \{2\}$ né $\{2\} \subseteq \{1\}$. Quindi, nel parlare di «maggiorante» e «massimo» in un insieme ordinato, la totalità non è un dettaglio.

**La transitività c'è anche negli assiomi del prof.** Nell'elenco delle slide 42-43 la proprietà transitiva non compare, ma il prof la scrive a mano a slide 25. Non serve metterla fra gli assiomi perché si ricava da (8) e (9). Anche la riflessiva si ricava da (6): applicando la dicotomia con $b = a$ si ottiene $a \leq a$ oppure $a \leq a$, cioè $a \leq a$.

> [!note]- Dimostrazione
> Si dimostra: se $a \leq b$ e $b \leq c$ allora $a \leq c$, usando solo (8) e (9) e le regole su somma e opposto.
>
> 1. Da $a \leq b$, per (8) con $c := -a$ si ha $a + (-a) \leq b + (-a)$, cioè $0 \leq b - a$. Analogamente da $b \leq c$, con $-b$, si ha $0 \leq c - b$.
> 2. Per (9), la somma di due numeri $\geq 0$ è $\geq 0$: $0 \leq (b - a) + (c - b)$.
> 3. Per commutatività e associatività della somma, $(b - a) + (c - b) = c - a$, quindi $0 \leq c - a$.
> 4. Per (8) con $+a$: $0 + a \leq (c - a) + a$, cioè $a \leq c$. $\square$
>
> Dalla stessa costruzione si ottiene anche la compatibilità con il prodotto del libro ($R_3$, p.20): se $a \leq b$ e $c \geq 0$, allora $0 \leq b - a$ e $0 \leq c$, quindi per (9) $0 \leq (b - a)c = bc - ac$, cioè $ac \leq bc$.

### Il caso $\mathbb{Q}$: perché non vale l'assioma di completezza (libro, §4.2, p.21-22)

Il libro definisce estremo superiore come il **minimo dei maggioranti** (Def. 1.3), come fa il prof, e ricorda che, se esiste il massimo (minimo), questo coincide con l'estremo superiore (inferiore). Fa poi una tabella di sei insiemi, ripresa negli esercizi di sotto («Esercizi dal libro»). L'ultimo, $E = \{x \in \mathbb{Q} : x \geq 0,\ x^2 < 2\}$, mostra che $\mathbb{Q}$ non soddisfa $R_4$. Il prof lo accenna a slide 35-36 (con $x \in \mathbb{R}$); qui si vede perché in $\mathbb{Q}$ fallisce.

> [!abstract] Proposizione (libro, Esempio VI, p.21-22)
> L'insieme $E = \{x \in \mathbb{Q} : x \geq 0,\ x^2 < 2\}$ è non vuoto e limitato superiormente (da $2$), ma non ha estremo superiore in $\mathbb{Q}$.

> [!note]- Dimostrazione
> Il libro dice «si intuisce che il sup dovrebbe essere un numero il cui quadrato è $2$; ma in $\mathbb{Q}$ tale numero non esiste» e non dà i passaggi. Li scrivo io. Sia $q \in \mathbb{Q}$ un maggiorante di $E$; si fa vedere che esiste un maggiorante razionale più piccolo di $q$, quindi nessun razionale è il minimo dei maggioranti.
>
> 1. $E$ contiene $1$, quindi $q \geq 1 > 0$. Per il Teorema 1.2 (dimostrato in [Ripassone 1 Insiemi e logica](/uni/analisi-1/ripassone-1-insiemi-e-logica/)) $q^2 \neq 2$.
> 2. Se fosse $q^2 < 2$, allora $q \in E$. Il numero $q'' := \frac{2q + 2}{q + 2}$ è razionale, e $q'' - q = \frac{2 - q^2}{q + 2} > 0$, mentre $q''^2 - 2 = \frac{2(q^2 - 2)}{(q+2)^2} < 0$. Quindi $q'' \in E$ e $q'' > q$: $q$ non sarebbe un maggiorante. Dunque $q^2 > 2$.
> 3. Con $q^2 > 2$ si pone $q' := \frac{q^2 + 2}{2q}$, razionale e positivo. Si ha $q' - q = \frac{2 - q^2}{2q} < 0$, quindi $q' < q$, e $q'^2 - 2 = \frac{(q^2 - 2)^2}{4q^2} > 0$.
> 4. $q'$ è un maggiorante di $E$: se $x \in E$ e per assurdo $x \geq q'$, allora $x^2 \geq q'^2 > 2$ (si può elevare al quadrato perché $x, q' \geq 0$), contro $x^2 < 2$.
> 5. Quindi ogni maggiorante razionale $q$ ha un maggiorante razionale $q' < q$: nessuno è minimo. $\square$
>
> Le tre identità usate (differenze e quadrati di $q''$ e $q'$) sono state verificate con sympy.

Questo è anche il motivo per cui il prof definisce $\sqrt{2} := \sup\{x \in \mathbb{R} : x \geq 0,\ x^2 < 2\}$ (slide 36): il $\sup$ esiste in $\mathbb{R}$ per l'assioma (10), e non può essere razionale.

### Elemento separatore, forma di Dedekind dell'assioma (libro, $R_4'$, p.22-23)

Una **sezione** di $\mathbb{R}$ è una coppia $\{A, B\}$ di insiemi non vuoti e disgiunti con unione $\mathbb{R}$ tali che $a < b$ per ogni $a \in A$ e $b \in B$. L'assioma di completezza ha una forma equivalente.

> [!abstract] $R_4'$ (assioma di Dedekind, libro p.23)
> Per ogni sezione $\{A, B\}$ di $\mathbb{R}$ esiste un unico numero reale $s$ (l'**elemento separatore**) tale che $a \leq s \leq b$ per ogni $a \in A$, $b \in B$. L'elemento separatore è $\sup A = \inf B$.

Geometricamente (libro, p.23): la diagonale di un quadrato di lato $1$, riportata sulla retta con il compasso, divide i punti della retta in due parti $A$ e $B$; l'assioma dice che c'è un numero che misura esattamente quel taglio. L'assioma è stato messo in luce da Dedekind nel 1872. In $\mathbb{Q}$ la sezione $A = \{x \in \mathbb{Q} : x \leq 0 \text{ oppure } x^2 < 2\}$, $B = \{x \in \mathbb{Q} : x > 0,\ x^2 > 2\}$ non ha nessun elemento separatore razionale: è lo stesso fenomeno di sopra.

### Massimo e minimo sono unici; $\sup$ e $\inf$ sono unici (dimostrazioni lasciate dal prof a slide 32)

Il prof scrive «Massimo e minimo, se esistono, sono unici (dimostratelo!)».

> [!note]- Dimostrazione
> Sia $A \neq \emptyset$ e siano $M$ e $M'$ due massimi di $A$.
>
> 1. $M'$ è un massimo, quindi $M' \in A$. $M$ è un maggiorante di $A$, quindi $M' \leq M$.
> 2. Scambiando i ruoli (cioè usando $M \in A$ e che $M'$ è maggiorante) si ottiene $M \leq M'$.
> 3. Per l'antisimmetria (assioma (7)) $M = M'$. $\square$
>
> Per il minimo si ragiona allo stesso modo con le disuguaglianze rovesciate. Poiché $\sup A$ è il **minimo** dell'insieme dei maggioranti e $\inf A$ è il **massimo** dell'insieme dei minoranti, anche $\sup$ e $\inf$, se esistono, sono unici.

**Massimo e sup (libro, p.22, e slide 34).** Se $M = \max A$ allora $M = \sup A$; se $\sup A \in A$ allora $\sup A = \max A$. Il prof lo enuncia a slide 34.

> [!note]- Dimostrazione
> 1. Sia $M = \max A$. $M$ è un maggiorante di $A$. Se $M'$ è un altro maggiorante, poiché $M \in A$ si ha $M \leq M'$. Quindi $M$ è il più piccolo dei maggioranti: $M = \sup A$.
> 2. Sia $s = \sup A$ con $s \in A$. $s$ è un maggiorante e sta in $A$: soddisfa le due condizioni di massimo. Quindi $s = \max A$. $\square$

### Dall'assioma per $\sup$ all'esistenza di $\inf$ (libro, p.22)

Il libro scrive solo che se vale $R_4$ «si prova facilmente» che ogni sottoinsieme non vuoto e inferiormente limitato ha estremo inferiore. La prova è la seguente. Si definisce $-A := \{-x : x \in A\}$.

> [!note]- Dimostrazione
> Sia $A \neq \emptyset$ limitato inferiormente. Si usa che $a \leq b \Leftrightarrow -b \leq -a$ (si somma $-a - b$ a entrambi i membri, assioma (8)).
>
> 1. $A$ ha un minorante $m$: $x \geq m$ per ogni $x \in A$. Allora $-x \leq -m$ per ogni $x \in A$: $-m$ è un maggiorante di $-A$. Inoltre $-A \neq \emptyset$.
> 2. Per $R_4$ esiste $s = \sup(-A)$.
> 3. $-s$ è un minorante di $A$: per ogni $x \in A$, $-x \in -A$, quindi $-x \leq s$, cioè $x \geq -s$.
> 4. $-s$ è il più grande dei minoranti: se $m$ è un minorante di $A$, per il punto 1 $-m$ è un maggiorante di $-A$, e $s$ è il minimo dei maggioranti, quindi $s \leq -m$, cioè $m \leq -s$.
> 5. Dunque $-s = \inf A$. $\square$

### Caratterizzazione di $\sup$ e $\inf$ con $\varepsilon$ (non nel libro: dimostrazione mia)

Il prof scrive a mano le condizioni (1)-(4) (dopo slide 33) e il tutor le riscrive con $\varepsilon$. Sono la stessa cosa, e il passaggio dall'una all'altra è quello che si usa in ogni esercizio. Il libro non lo enuncia: lo dimostro qui.

> [!abstract] Teorema (caratterizzazione di $\sup$ e $\inf$)
> Sia $A \subseteq \mathbb{R}$ non vuoto e sia $s \in \mathbb{R}$. Allora $s = \sup A$ se e solo se valgono
> - (i) $x \leq s$ per ogni $x \in A$ ($s$ è un maggiorante);
> - (ii) per ogni $\varepsilon > 0$ esiste $x \in A$ con $x > s - \varepsilon$.
>
> Analogamente $i = \inf A$ se e solo se (i') $x \geq i$ per ogni $x \in A$ e (ii') per ogni $\varepsilon > 0$ esiste $x \in A$ con $x < i + \varepsilon$.
>
> Inoltre $\sup A = +\infty$ se e solo se per ogni $M \in \mathbb{R}$ esiste $x \in A$ con $x > M$ ($A$ è illimitato superiormente).

La condizione (ii) è la (2) del prof: scrivendo $N = s - \varepsilon$ la (2) dice «per ogni $N < s$ esiste $x \in A$ con $x > N$». La lettera $\varepsilon$ è un numero positivo qualsiasi, pensato piccolo: si legge «anche se $s - \varepsilon$ è molto vicino a $s$, c'è un elemento di $A$ sopra».

> [!note]- Dimostrazione
> Si dimostra la parte su $\sup$. La parte su $\inf$ si ottiene allo stesso modo con le disuguaglianze rovesciate.
>
> **($\Rightarrow$)** Sia $s = \sup A$.
> 1. $s$ è un maggiorante di $A$ per definizione: vale (i).
> 2. Sia $\varepsilon > 0$. Allora $s - \varepsilon < s$. Poiché $s$ è il **minimo** dei maggioranti, $s - \varepsilon$ non è un maggiorante di $A$. Non essere maggiorante vuol dire: non vale «$x \leq s - \varepsilon$ per ogni $x \in A$», cioè esiste $x \in A$ con $x > s - \varepsilon$. Vale (ii).
>
> **($\Leftarrow$)** Valgano (i) e (ii).
> 3. Per (i), $s$ è un maggiorante di $A$.
> 4. Sia $M'$ un altro maggiorante, e si supponga per assurdo $M' < s$. Con $\varepsilon := s - M' > 0$, la (ii) dà $x \in A$ con $x > s - \varepsilon = M'$. Ma $M'$ è un maggiorante, quindi $x \leq M'$: contraddizione.
> 5. Quindi ogni maggiorante $M'$ soddisfa $M' \geq s$: $s$ è il minimo dei maggioranti, cioè $s = \sup A$.
>
> **Caso $\sup A = +\infty$.** Per la convenzione del prof (slide 33), $\sup A = +\infty$ vuol dire che $A$ non è limitato superiormente, cioè che nessun $M \in \mathbb{R}$ è un maggiorante, cioè che per ogni $M$ esiste $x \in A$ con $x > M$ (negazione di «$x \leq M$ per ogni $x$»). $\square$

**Come si usa.** Per dimostrare che un numero $s$ è l'estremo superiore di un insieme $A$ si fanno due cose: si mostra che $s$ è un maggiorante, e si mostra che per ogni $\varepsilon > 0$ si trova un elemento di $A$ maggiore di $s - \varepsilon$ (se $s \in A$ la seconda condizione è automatica: basta prendere $x = s$). È il metodo degli esercizi di slide 41 e delle esercitazioni, riportati più sotto nella nota.

### Proprietà di Archimede e parte intera (non nel libro: dimostrazione mia)

Il prof enuncia la proprietà di Archimede a slide 37, la usa a slide 38 e 41, e definisce la parte intera a slide 36. Le tre cose non sono dimostrate nelle slide.

> [!abstract] Proprietà di Archimede
> Le seguenti affermazioni sono equivalenti, e vere in $\mathbb{R}$:
> - (a) $\mathbb{N}$ non è limitato superiormente.
> - (b) Per ogni $x \in \mathbb{R}$ esiste $n \in \mathbb{N}$ con $n > x$ (la forma del prof).
> - (c) Per ogni $\varepsilon > 0$ esiste $n \in \mathbb{N}$, $n \geq 1$, con $\frac{1}{n} < \varepsilon$.
> - (d) Per ogni $x, y > 0$ esiste $n \in \mathbb{N}$ con $n x > y$ (la forma scritta dal tutor).

> [!note]- Dimostrazione
> **(a) è vera.** Si suppone per assurdo che $\mathbb{N}$ sia limitato superiormente. $\mathbb{N}$ non è vuoto, quindi per l'assioma di completezza esiste $s = \sup \mathbb{N} \in \mathbb{R}$.
> 1. $s - 1 < s$ e $s$ è il minimo dei maggioranti, quindi $s - 1$ non è un maggiorante di $\mathbb{N}$: esiste $n \in \mathbb{N}$ con $n > s - 1$.
> 2. Allora $n + 1 > s$, ma $n + 1 \in \mathbb{N}$ e $s$ è un maggiorante di $\mathbb{N}$: $n + 1 \leq s$. Contraddizione.
>
> **(a) $\Leftrightarrow$ (b).** (b) dice che nessun $x$ è un maggiorante di $\mathbb{N}$, che è (a).
>
> **(b) $\Rightarrow$ (c).** Dato $\varepsilon > 0$, si applica (b) a $x = \frac1\varepsilon$: esiste $n \in \mathbb{N}$ con $n > \frac1\varepsilon > 0$. Quindi $n \geq 1$ e, moltiplicando per il numero positivo $\frac{\varepsilon}{n}$, $\varepsilon > \frac{1}{n}$.
>
> **(b) $\Rightarrow$ (d).** Dati $x, y > 0$, si applica (b) a $\frac{y}{x}$: esiste $n$ con $n > \frac{y}{x}$, e moltiplicando per $x > 0$ si ottiene $nx > y$.
>
> **(c) $\Rightarrow$ (b)** (per completezza). Dato $x$, se $x \leq 0$ basta $n = 1$. Se $x > 0$ si applica (c) con $\varepsilon = \frac1x$: esiste $n \geq 1$ con $\frac1n < \frac1x$, cioè $n > x$. $\square$

Nell'esercizio di slide 38 il prof ottiene $\frac1x \geq n$ per ogni $n \geq 1$: il numero $\frac1x$ sarebbe un maggiorante di $\mathbb{N} \setminus \{0\}$, e questo contraddice (a).

> [!abstract] Parte intera (slide 36 del prof)
> Per ogni $x \in \mathbb{R}$ l'insieme $S = \{y \in \mathbb{Z} : y \leq x\}$ ha un massimo, e quindi $\lfloor x \rfloor := \sup S$ è un intero, l'unico intero $k$ con $k \leq x < k + 1$.

La definizione del prof è un $\sup$: bisogna sapere che esiste e che è un intero. Esempi del prof: $\lfloor 7{,}312 \rfloor = 7$, $\lfloor -7{,}312 \rfloor = -8$ (non $-7$: bisogna prendere l'intero più grande che **non supera** $x$).

> [!note]- Dimostrazione
> 1. $S$ non è vuoto: per Archimede (b) esiste $n \in \mathbb{N}$ con $n > -x$, quindi $-n < x$ e $-n \in S$.
> 2. $S$ è limitato superiormente da $x$ (per definizione ogni $y \in S$ è $\leq x$). Per l'assioma di completezza esiste $s = \sup S$.
> 3. Poiché $s - 1 < s$, $s - 1$ non è un maggiorante di $S$: esiste $k \in S$ con $k > s - 1$. Allora $k \leq s$ (perché $s$ è maggiorante) e $k + 1 > s$.
> 4. $s = k$. Se fosse $s > k$, con $\varepsilon = s - k > 0$ la caratterizzazione con $\varepsilon$ darebbe $z \in S$ con $z > s - \varepsilon = k$. Ma $z$ e $k$ sono interi, quindi $z \geq k + 1 > s$, contro $z \leq s$. Dunque $s = k \in \mathbb{Z}$, e $s = k \in S$ vuol dire $k \leq x$.
> 5. $k + 1 \notin S$: altrimenti sarebbe $k + 1 \leq s = k$, assurdo. Quindi $k + 1 > x$ (essendo $k + 1$ intero, non stare in $S$ vuol dire superare $x$).
> 6. Si è mostrato $k \leq x < k + 1$ con $k \in \mathbb{Z}$. L'unicità segue da quella del $\sup$. $\square$

### Densità di $\mathbb{Q}$ in $\mathbb{R}$ (non nel libro: dimostrazione mia)

Il prof enuncia a slide 39: se $a < b$ reali esiste $q \in \mathbb{Q}$ con $a < q < b$. Disegna solo la figura.

> [!note]- Dimostrazione
> Siano $a < b$ reali. La differenza $b - a$ è positiva.
> 1. Per Archimede (c) esiste $n \geq 1$ con $\frac1n < b - a$.
> 2. Si pone $m := \lfloor na \rfloor + 1$ (intero). Per la parte intera, $\lfloor na \rfloor \leq na < \lfloor na \rfloor + 1$, quindi $m > na$ e $m \leq na + 1$.
> 3. Dividendo per $n > 0$: $\frac{m}{n} > a$ e $\frac{m}{n} \leq a + \frac1n < a + (b - a) = b$.
> 4. Dunque $q = \frac mn \in \mathbb{Q}$ soddisfa $a < q < b$. $\square$

**Conseguenza.** Anche gli irrazionali sono densi. Dati $a < b$ reali, i numeri $a - \sqrt2 < b - \sqrt2$ hanno un razionale $q$ in mezzo; allora $q + \sqrt2$ sta tra $a$ e $b$ ed è irrazionale (somma di un razionale e un irrazionale: se fosse razionale lo sarebbe anche $\sqrt2 = (q + \sqrt2) - q$, contro il Teorema 1.2).

### Valore assoluto e disuguaglianza triangolare (libro, §4.3, p.23-24)

Le slide non riportano il valore assoluto (compare solo negli esercizi): il libro lo definisce e ne ricava le proprietà.

> [!abstract] Definizione (libro, 4.1, p.23)
> Il **valore assoluto** (o **modulo**) di $a \in \mathbb{R}$ è il numero non negativo $\vert a \vert = a$ se $a \geq 0$, $\vert a \vert = -a$ se $a < 0$.

Geometricamente $\vert a - b \vert$ è la distanza tra i punti $a$ e $b$ della retta.

> [!abstract] Proprietà (libro, 4.2-4.7)
> - (4.2) Per ogni $a \geq 0$: $\vert x \vert \leq a \Leftrightarrow -a \leq x \leq a$. Vale lo stesso con $<$: $\vert x \vert < a \Leftrightarrow -a < x < a$. Quindi $\vert x - c \vert < r \Leftrightarrow c - r < x < c + r$ (l'intervallo di centro $c$ e raggio $r$).
> - (4.3) Disuguaglianza triangolare: $\vert x + y \vert \leq \vert x \vert + \vert y \vert$ per ogni $x, y \in \mathbb{R}$.
> - (4.4) $\vert a - b \vert \leq \vert a - c \vert + \vert c - b \vert$ per ogni $a, b, c$.
> - (4.5) $\big\vert \vert a \vert - \vert b \vert \big\vert \leq \vert a - b \vert$.
> - (4.6) $\left\vert \sum_{k=1}^{n} a_k \right\vert \leq \sum_{k=1}^{n} \vert a_k \vert$.
> - (4.7) $\vert ab \vert = \vert a \vert \vert b \vert$, $\left\vert \frac ab \right\vert = \frac{\vert a \vert}{\vert b \vert}$ (con $b \neq 0$), $\vert -a \vert = \vert a \vert$.

La negazione di (4.2) è la forma che serve per le disequazioni «$\geq$»: per $a > 0$, $\vert x \vert \geq a \Leftrightarrow x \leq -a$ oppure $x \geq a$.

**Attenzione.** $\vert x + y \vert = \vert x \vert + \vert y \vert$ vale solo se $x$ e $y$ hanno lo stesso segno (o uno è nullo). Con $x = 1$, $y = -1$: $\vert x + y \vert = 0 < 2 = \vert x \vert + \vert y \vert$. Quindi il segno $\leq$ in (4.3) non si può sostituire con $=$.

> [!note]- Dimostrazione
> **(4.2).** Sia $a \geq 0$. Si distinguono due casi su $x$.
> 1. Se $x \geq 0$: $\vert x \vert = x$, quindi $\vert x \vert \leq a$ equivale a $x \leq a$. D'altra parte $-a \leq 0 \leq x$, quindi $-a \leq x$ è sempre vera, e $-a \leq x \leq a$ equivale a $x \leq a$. Le due condizioni coincidono.
> 2. Se $x < 0$: $\vert x \vert = -x$, quindi $\vert x \vert \leq a$ equivale a $-x \leq a$, cioè $x \geq -a$. D'altra parte $x < 0 \leq a$, quindi $x \leq a$ è sempre vera, e $-a \leq x \leq a$ equivale a $-a \leq x$. Coincidono.
>
> Con $<$ al posto di $\leq$ il ragionamento è identico.
>
> **(4.3).** Dalla definizione e da (4.2) con $a = \vert x \vert$ e $a = \vert y \vert$ (che sono $\geq 0$): $-\vert x \vert \leq x \leq \vert x \vert$ e $-\vert y \vert \leq y \leq \vert y \vert$. Sommando membro a membro (assioma (8) due volte): $-(\vert x \vert + \vert y \vert) \leq x + y \leq \vert x \vert + \vert y \vert$. Per (4.2) con $a = \vert x \vert + \vert y \vert \geq 0$ questo dice $\vert x + y \vert \leq \vert x \vert + \vert y \vert$. $\square$
>
> **(4.4).** Si pone nella (4.3) $x = a - c$ e $y = c - b$: $x + y = a - b$, quindi $\vert a - b \vert \leq \vert a - c \vert + \vert c - b \vert$.
>
> **(4.5).** Si pone nella (4.3) $x = a - b$ e $y = b$: $\vert a \vert \leq \vert a - b \vert + \vert b \vert$, cioè $\vert a \vert - \vert b \vert \leq \vert a - b \vert$. Scambiando $a$ e $b$: $\vert b \vert - \vert a \vert \leq \vert b - a \vert = \vert a - b \vert$. Per (4.2) applicata con $\vert a - b \vert \geq 0$ al posto di $a$, le due disuguaglianze dicono $-\vert a - b \vert \leq \vert a \vert - \vert b \vert \leq \vert a - b \vert$, cioè $\big\vert \vert a \vert - \vert b \vert \big\vert \leq \vert a - b \vert$.
>
> **(4.6).** Per induzione su $n$. Per $n = 1$ è $\vert a_1 \vert \leq \vert a_1 \vert$. Se vale per $n$, allora $\left\vert \sum_{k=1}^{n+1} a_k \right\vert = \left\vert \sum_{k=1}^{n} a_k + a_{n+1} \right\vert \leq \left\vert \sum_{k=1}^{n} a_k \right\vert + \vert a_{n+1} \vert \leq \sum_{k=1}^{n} \vert a_k \vert + \vert a_{n+1} \vert$ (prima (4.3), poi l'ipotesi induttiva).
>
> **(4.7).** $\vert -a \vert = \vert a \vert$: se $a > 0$ allora $-a < 0$ e $\vert -a \vert = -(-a) = a$; se $a < 0$ allora $-a > 0$ e $\vert -a \vert = -a = \vert a \vert$; se $a = 0$ entrambi i membri valgono $0$. Per il prodotto: si scrive $a = \pm\vert a \vert$ e $b = \pm\vert b \vert$, quindi $ab = \pm \vert a \vert \vert b \vert$ con $\vert a \vert \vert b \vert \geq 0$: il modulo è $\vert a \vert \vert b \vert$. Per il quoziente: da $\vert b \vert \cdot \left\vert \frac1b \right\vert = \left\vert b \cdot \frac1b \right\vert = 1$ si ricava $\left\vert \frac1b \right\vert = \frac{1}{\vert b \vert}$, e poi $\left\vert \frac ab \right\vert = \vert a \vert \left\vert \frac1b \right\vert$.

**Esempio.** Si risolve $\vert x - 3 \vert < 2$. Nella versione stretta di (4.2), con $c = 3$, $r = 2$: $-2 < x - 3 < 2$, cioè $1 < x < 5$: l'intervallo aperto $(1, 5)$. Il suo estremo inferiore è $1$ e il suo estremo superiore è $5$, nessuno dei due nell'insieme.

### Intervalli e connessione (libro, §4.4, p.24-25)

Le notazioni $[a,b]$, $[a,b)$, $(a,b]$, $(a,b)$ e le semirette sono quelle di slide 29. Il libro aggiunge due cose.

- Gli intervalli $[a, b]$ si dicono **chiusi** e gli intervalli $(a, b)$ **aperti**. Tutti quelli con due estremi finiti sono limitati; sono intervalli (illimitati) anche le semirette e l'intera retta $\mathbb{R} = (-\infty, +\infty)$.
- Gli intervalli sono **tutti e soli** i sottoinsiemi $I \subseteq \mathbb{R}$ con la proprietà di **connessione**: per ogni $x_1 < x_2 < x_3$, se $x_1, x_3 \in I$ allora $x_2 \in I$ (il libro lo afferma senza dimostrarlo). Per esempio $[0,1] \cup [2,3]$ non è un intervallo: $0.5$ e $2.5$ sono nell'insieme ma $1.5$ no.

Il libro osserva infine che il prodotto cartesiano di due intervalli è un rettangolo e quello di tre è un parallelepipedo; con $A = [0,1]$ e $B = [1,2]$, $A \times B$ è il quadrato di vertici $(0,1), (1,1), (1,2), (0,2)$.

### Radici, potenze, logaritmi (libro, §5, p.25-27)

**Radice $n$-esima aritmetica.**

> [!abstract] Teorema 1.3 (libro, p.25)
> Siano $y \in \mathbb{R}$, $y > 0$ e $n \geq 1$ intero. Esiste **un unico** numero reale positivo $x$ tale che $x^n = y$. Si chiama radice $n$-esima aritmetica di $y$ e si indica $\sqrt[n]{y}$ oppure $y^{1/n}$.

Il libro non dimostra l'esistenza qui: rimanda al cap. 3, §4.1, dove segue dalle funzioni continue. L'unicità invece è breve.

> [!note]- Dimostrazione
> Unicità. Se $0 < x < x'$ allora $x^n < x'^n$ (si moltiplicano $n$ disuguaglianze tra numeri positivi: la compatibilità del prodotto, $R_3$). Quindi due numeri positivi diversi hanno potenze $n$-esime diverse: se $x^n = x'^n$ allora $x = x'$.

La radice aritmetica è sempre $\geq 0$: $\sqrt4 = 2$ e non $\pm 2$. Per questo, per **ogni** $x \in \mathbb{R}$,

$$
\sqrt{x^2} = \vert x \vert.
$$

Si noti che $\sqrt{x^2} = x$ è falso per $x < 0$: $\sqrt{(-3)^2} = \sqrt 9 = 3 \neq -3$. La ragione: $\vert x \vert \geq 0$ e $\vert x \vert^2 = x^2$, quindi, per l'unicità del Teorema 1.3, $\vert x \vert$ è la radice positiva di $x^2$ (se $x = 0$ la radice è $0$).

**Costruzione di $\sqrt2$ (libro, p.25-26).** Il libro costruisce una classe $E_-$ di razionali con questa regola: per ogni numero di cifre decimali, il più grande razionale con quel numero di decimali il cui quadrato è $< 2$. I primi elementi sono $1, 1{,}4, 1{,}41, \dots$ Il numero $\sqrt2$ si **definisce** come $\sup E_-$, che esiste per $R_4$ perché $E_-$ è limitato superiormente. Si può anche costruire la classe $E_+$ (per ciascun numero di decimali, il più piccolo razionale con quadrato $> 2$: $2, 1{,}5, 1{,}42, \dots$), limitata inferiormente, con $\inf E_+ = \sup E_-$. I numeri di $E_-$ approssimano $\sqrt2$ per difetto, quelli di $E_+$ per eccesso. È la costruzione concreta dell'idea di slide 35-36.

**Potenze a esponente reale.** Per base $a > 0$ ed esponente razionale $r = \frac mn$ ($m \in \mathbb{Z}$, $n \geq 1$): $a^r := (a^m)^{1/n} = \sqrt[n]{a^m}$. Per esponente reale $b = b_0{,}b_1 b_2 \ldots$ il numero $a^b$ è individuato dalla classe dei numeri $a^{b_0}, a^{b_0{,}b_1}, a^{b_0{,}b_1 b_2}, \dots$, in modo simile alla radice.

**Base negativa.** Se $a < 0$ la potenza $a^b$ è definita solo per $b$ intero, oppure per $b = \frac nm$ razionale purché **non** con $n$ dispari e $m$ pari. Si pone $a^{n/m} = \sqrt[m]{a^n}$ e, se $c < 0$ e $m$ è dispari, $\sqrt[m]{c} = -\sqrt[m]{-c}$. Esempi del libro:
- $(-2)^{3/5} = \sqrt[5]{-8} = -\sqrt[5]{8}$;
- $(-2)^{2/5} = \sqrt[5]{4}$;
- $(-2)^{3/4} = \sqrt[4]{-8}$ **non esiste nel campo reale** (la radice di indice pari di un numero negativo non è definita).

Dire «non esiste in $\mathbb{R}$» vuol dire che non si può definire l'operazione mantenendo valide le usuali regole di calcolo; il libro rimanda al §8 (numeri complessi).

**Proprietà delle potenze** (libro, p.27), per $a, b > 0$ e $c, d$ reali qualsiasi:

| | Proprietà |
| --- | --- |
| $E_0$ | $a^0 = 1$ per $a \neq 0$; $1^c = 1$ |
| $E_1$ | $a^c > 0$; se $c > 0$: $a \leq 1 \Rightarrow a^c \leq 1$ e $a \geq 1 \Rightarrow a^c \geq 1$ |
| $E_2$ | $a^{c+d} = a^c \cdot a^d$ |
| $E_3$ | $(ab)^c = a^c \cdot b^c$ |
| $E_4$ | $(a^b)^c = a^{bc}$ |
| $E_5$ | se $c < d$: $a^c \leq a^d$ per $a \geq 1$, e $a^c \geq a^d$ per $a \leq 1$ |
| $E_6$ | se $0 < a \leq b$: $a^c \leq b^c$ per ogni $c > 0$ |

**Logaritmi (libro, §5.3, p.27).** Si considera l'equazione $a^x = y$ con $a > 0$ e $y$ assegnato. Se $a = 1$ è risolubile solo per $y = 1$, e allora ogni $x$ è soluzione. Se $a \neq 1$ e $y \leq 0$ non ha soluzioni (per $E_1$, $a^x > 0$).

> [!abstract] Teorema 1.4 (libro, p.27)
> Siano $a > 0$, $a \neq 1$, $y > 0$. Esiste un unico $x \in \mathbb{R}$ con $a^x = y$. Si chiama **logaritmo in base $a$ di $y$**, $\log_a y$. Per definizione $a^{\log_a y} = y$.

Proprietà, per $x, y, a$ positivi con $a \neq 1$ (libro $L_1$-$L_5$):

| | Proprietà |
| --- | --- |
| $L_1$ | $\log_a(xy) = \log_a x + \log_a y$ |
| $L_2$ | $\log_a \frac xy = \log_a x - \log_a y$ |
| $L_3$ | $\log_a x^\alpha = \alpha \log_a x$ per ogni $\alpha \in \mathbb{R}$ |
| $L_4$ | $\log_a x = \frac{1}{\log_x a} = -\log_{1/a} x$ (con $x \neq 1$) |
| $L_5$ | $\log_b x = \frac{\log_a x}{\log_a b}$ per $b > 0$, $b \neq 1$ (cambio di base) |

> [!note]- Dimostrazione
> Il libro dice che le $L_i$ «si deducono da quelle degli esponenziali». Si vede per $L_1$ e $L_3$. Si pone $u = \log_a x$ e $v = \log_a y$, cioè $x = a^u$ e $y = a^v$.
>
> **$L_1$.** $xy = a^u a^v = a^{u+v}$ per $E_2$. Per l'unicità del Teorema 1.4, $\log_a(xy) = u + v$.
>
> **$L_3$.** $x^\alpha = (a^u)^\alpha = a^{u\alpha}$ per $E_4$. Per unicità, $\log_a x^\alpha = \alpha u = \alpha \log_a x$.
>
> **$L_5$.** Con $w = \log_b x$, cioè $x = b^w$, si prende $\log_a$ di entrambi i membri e si usa $L_3$: $\log_a x = w \log_a b$, da cui $w = \frac{\log_a x}{\log_a b}$ (si può dividere perché $b \neq 1$, quindi $\log_a b \neq 0$).

### Insiemi infiniti e cardinalità (libro, §6, p.28-32)

Il libro avverte (p.28-29) che questo paragrafo non sarà usato direttamente nel seguito del corso: è cultura generale, e l'argomento diagonale è una tecnica che torna.

> [!abstract] Definizioni (libro, Def. 1.5 e 1.6, p.29)
> - Due insiemi $A$ e $B$ hanno **la stessa cardinalità** (sono **equipotenti**) se esiste una corrispondenza biunivoca tra loro: una legge che associa a ogni elemento di $A$ uno e un solo elemento di $B$, e viceversa.
> - Un insieme è **numerabile** se ha la stessa cardinalità di $\mathbb{N}$: i suoi elementi si possono disporre in un elenco numerato (posto 1, 2, 3, ...).

**$\mathbb{Z}$ è numerabile.** Nonostante $\mathbb{N} \subsetneq \mathbb{Z}$, la legge $0 \mapsto 0$, $1 \mapsto 1$, $-1 \mapsto 2$, $2 \mapsto 3$, $-2 \mapsto 4$, ..., cioè $n \mapsto 2n - 1$ per $n \geq 1$ e $-n \mapsto 2n$ per $n \geq 1$, è biunivoca tra $\mathbb{Z}$ e $\mathbb{N}$. Quindi un insieme infinito può avere la stessa cardinalità di un suo sottoinsieme proprio, cosa impossibile per gli insiemi finiti.

> [!abstract] Teorema 1.5 (libro, p.29-30)
> $\mathbb{Q}$ è numerabile.

> [!note]- Dimostrazione
> 1. Si considerano prima i razionali positivi, scritti come frazioni $\frac nm$ con $n, m$ interi positivi. Si dispongono in una tabella triangolare: la riga $k$ contiene tutte le frazioni con $n + m = k + 1$, cioè $\frac{1}{k}, \frac{2}{k-1}, \dots, \frac{k}{1}$. Ogni riga è finita e ogni razionale positivo compare almeno una volta (alcuni più volte, come $\frac11 = \frac22$).
> 2. Si percorre la tabella riga dopo riga, saltando una frazione quando vale lo stesso numero di una già incontrata (si salta $\frac22$ perché già c'è $\frac11$). Si ottiene un elenco $q_1, q_2, q_3, \dots$ in cui ogni razionale positivo compare una volta sola: $\mathbb{Q}_{>0}$ è numerabile.
> 3. Per $\mathbb{Q}$ si procede come per $\mathbb{Z}$: si mette $0$ in posizione $0$ e si alternano i razionali positivi e i loro opposti, $0, q_1, -q_1, q_2, -q_2, \dots$ $\square$

> [!abstract] Teorema 1.6 (libro, p.30-31)
> $\mathbb{R}$ non è numerabile. Più precisamente non è numerabile l'intervallo $[0, 1]$.

> [!note]- Dimostrazione
> È il **procedimento diagonale di Cantor**. Si suppone per assurdo che $[0,1]$ sia numerabile e si mettono i suoi elementi in un elenco $r_1, r_2, r_3, \dots$ Ognuno si scrive in forma decimale $r_i = 0{,}a_{i1} a_{i2} a_{i3} \dots$ con cifre $a_{ij} \in \{0, \dots, 9\}$.
>
> 1. Si costruisce il numero $r = 0{,}b_1 b_2 b_3 \dots$ con questa regola sulla diagonale della tabella: $b_i = 5$ se $a_{ii} \in \{0,1,2,3,4\}$, e $b_i = 4$ se $a_{ii} \in \{5,6,7,8,9\}$. In ogni caso $b_i \neq a_{ii}$.
> 2. $r \in [0,1]$, perché ha la forma $0{,}b_1 b_2 \dots$
> 3. $r \neq r_i$ per ogni $i$: la cifra $i$-esima di $r$ è $b_i$, diversa dalla cifra $i$-esima di $r_i$, che è $a_{ii}$. La scelta di usare solo le cifre $4$ e $5$ evita il problema delle doppie rappresentazioni ($0{,}999\ldots = 1$): un numero con tutte le cifre $4$ o $5$ ha una rappresentazione sola.
> 4. Ma l'elenco avrebbe dovuto contenere tutti i numeri di $[0,1]$: contraddizione. Quindi $[0,1]$ non è numerabile, e a maggior ragione non lo è $\mathbb{R}$ (che lo contiene). $\square$

**Conseguenze.** $\mathbb{N}$ ha cardinalità minore di $\mathbb{R}$ (si mette in corrispondenza con un sottoinsieme proprio di $\mathbb{R}$, e non con $\mathbb{R}$ intero). Ogni intervallo di $\mathbb{R}$ (aperto o chiuso, limitato o no) ha la stessa cardinalità di $\mathbb{R}$, per esempio con la costruzione geometrica di fig. 1.7 del libro. La cardinalità di $\mathbb{R}$ è detta **potenza del continuo**. Il piano e lo spazio hanno la stessa potenza del continuo.

> [!abstract] Teorema 1.7 (libro, p.32)
> Per ogni insieme $A$ (finito o infinito) l'insieme delle parti $\mathcal{P}(A)$ ha cardinalità maggiore di quella di $A$.

Quindi i livelli di cardinalità infinita sono infiniti. La dimostrazione è nel Complemento 7 del libro (p.48).

> [!note]- Dimostrazione
> Si nota subito che $a \mapsto \{a\}$ è una corrispondenza biunivoca tra $A$ e un sottoinsieme di $\mathcal{P}(A)$, quindi $\mathcal{P}(A)$ non ha meno elementi di $A$. Resta da vedere che non hanno la stessa cardinalità.
>
> 1. Per assurdo esiste una corrispondenza biunivoca $f$ tra $A$ e $\mathcal{P}(A)$. Per ogni $a \in A$, $f(a)$ è un sottoinsieme di $A$ (il libro scrive «elemento di $A$», ma è un elemento di $\mathcal{P}(A)$).
> 2. Si definisce $X = \{a \in A : a \notin f(a)\} \subseteq A$, cioè $X \in \mathcal{P}(A)$.
> 3. Poiché $f$ è biunivoca, esiste $x \in A$ con $f(x) = X$.
> 4. Si chiede se $x \in X$. Per la definizione di $X$, $x \in X \Leftrightarrow x \notin f(x)$. Ma $f(x) = X$, quindi $x \in X \Leftrightarrow x \notin X$. È assurdo. $\square$

### Principio di induzione (libro, §7, p.32-35)

Si applica a teoremi della forma «per ogni $n \in \mathbb{N}$ con $n \geq n_0$ vale la proprietà $p(n)$», dove $n_0$ è il più piccolo intero per cui la si vuole (se $n_0 = 0$ il teorema vale per tutti i naturali).

> [!abstract] Dimostrazione per induzione (libro, p.32)
> 1. **Passo base**: si dimostra direttamente $p(n_0)$.
> 2. **Passo induttivo**: si dimostra che per ogni $n \geq n_0$, **se** $p(n)$ è vera (**ipotesi induttiva**) **allora** $p(n+1)$ è vera.
>
> Si conclude che $p(n)$ è vera per ogni $n \geq n_0$.

Perché funziona (intuitivamente): $p(n_0)$ è vera per il passo base; per il passo induttivo $p(n_0 + 1)$, poi $p(n_0 + 2)$, e così via.

> [!warning] L'errore concettuale tipico (libro, p.32)
> Nel passo induttivo non si assume la tesi. Quello che si dimostra è
> «per ogni $n \geq n_0$, se $p(n)$ è vera allora è vera $p(n+1)$»
> e **non** «se per ogni $n$ è vera $p(n)$, allora è vera $p(n+1)$». Nella seconda frase l'ipotesi è già la tesi della dimostrazione; nella prima si fissa un $n$ qualsiasi e si assume vera la proprietà solo per quell'$n$. Il libro dice che la sottigliezza dell'induzione sta tutta qui.

**Forma insiemistica (libro, p.34).** Sia $S \subseteq \mathbb{N}$. Se $0 \in S$ e, per ogni $n \in \mathbb{N}$, $n \in S$ implica $n + 1 \in S$, allora $S = \mathbb{N}$. Scritto così il principio di induzione è uno degli **assiomi** dei numeri naturali, cioè fa parte della definizione di $\mathbb{N}$, come l'assioma di completezza fa parte della definizione di $\mathbb{R}$. Per applicarlo a una proprietà $p$ si pone $S = \{n : p(n) \text{ è vera}\}$.

> [!abstract] Teorema 1.8, disuguaglianza di Bernoulli (libro, p.33)
> Per ogni intero $n \geq 0$ e ogni $x \in \mathbb{R}$ con $x \geq -1$:
> $$
> (1 + x)^n \geq 1 + nx.
> $$

L'ipotesi $x \geq -1$ non è decorativa: serve a sapere che $1 + x \geq 0$ nel passo induttivo.

> [!note]- Dimostrazione
> Per induzione su $n$, con $x \geq -1$ fissato.
>
> 1. **Base** $n = 0$. L'asserto è $(1+x)^0 \geq 1 + 0 \cdot x$, cioè $1 \geq 1$: vero.
> 2. **Passo.** Si suppone vero per $n$: $(1+x)^n \geq 1 + nx$. Si vuole $(1+x)^{n+1} \geq 1 + (n+1)x$.
> 3. Si scrive $(1+x)^{n+1} = (1+x)(1+x)^n$.
> 4. Si moltiplica la disuguaglianza dell'ipotesi induttiva per $1 + x$. Per $x \geq -1$ si ha $1 + x \geq 0$, quindi il verso si conserva: $(1+x)(1+x)^n \geq (1+x)(1+nx)$.
> 5. Si sviluppa: $(1+x)(1+nx) = 1 + nx + x + nx^2 = 1 + (n+1)x + nx^2$.
> 6. Poiché $n x^2 \geq 0$ (un quadrato per $n \geq 0$), $1 + (n+1)x + nx^2 \geq 1 + (n+1)x$.
> 7. Mettendo insieme le tre catene, $(1+x)^{n+1} \geq 1 + (n+1)x$: è l'asserto per $n+1$. $\square$

**Se $x < -1$ la disuguaglianza può fallire.** Con $x = -4$ e $n = 3$: $(1 + x)^3 = (-3)^3 = -27$, mentre $1 + nx = 1 - 12 = -11$, e $-27 < -11$. Il punto della dimostrazione che cade è il punto 4: con $1 + x < 0$ moltiplicare per $1+x$ rovescia il verso. (Verificato: con $x = -4$ la disuguaglianza vale per $n = 0, 1, 2, 4$ e fallisce per $n = 3, 5$.)

> [!abstract] Teorema 1.9, formula del binomio di Newton (libro, p.33-34)
> Per ogni intero $n \geq 0$ e $a, b \in \mathbb{R}$:
> $$
> (a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^k b^{n-k}.
> $$

Esempi: $(a+b)^2 = a^2 + 2ab + b^2$, $(a+b)^3 = a^3 + 3a^2 b + 3ab^2 + b^3$, e per $n = 4$ i coefficienti sono $1, 4, 6, 4, 1$ (verificato con sympy), cioè la riga del triangolo di Tartaglia.

> [!note]- Dimostrazione
> Per induzione su $n$, usando la regola di Pascal $\binom{n+1}{k} = \binom{n}{k-1} + \binom{n}{k}$ (per $1 \leq k \leq n$) e $\binom{m}{0} = \binom{m}{m} = 1$.
>
> 1. **Base** $n = 0$. $(a+b)^0 = 1$ e $\binom00 a^0 b^0 = 1$: vero.
> 2. **Passo.** Si suppone la formula vera per $n$. Allora, scrivendo $(a+b)^{n+1} = (a+b)(a+b)^n$ e usando l'ipotesi induttiva,
> $$
> (a+b)^{n+1} = (a + b)\sum_{k=0}^{n} \binom nk a^k b^{n-k} = \sum_{k=0}^{n} \binom nk a^{k+1} b^{n-k} + \sum_{k=0}^{n} \binom nk a^k b^{n+1-k}.
> $$
> 3. Nella prima somma si trasla l'indice ($j = k + 1$): diventa $\sum_{j=1}^{n+1} \binom{n}{j-1} a^j b^{n+1-j}$.
> 4. Si separa il termine $j = n + 1$ dalla prima somma, che vale $\binom nn a^{n+1} = a^{n+1}$, e il termine $k = 0$ dalla seconda, che vale $\binom n0 b^{n+1} = b^{n+1}$. Restano due somme sugli stessi indici $k = 1, \dots, n$.
> 5. Le due somme residue si sommano termine a termine con Pascal: $\binom{n}{k-1} + \binom nk = \binom{n+1}{k}$. Quindi
> $$
> (a+b)^{n+1} = a^{n+1} + \sum_{k=1}^{n} \binom{n+1}{k} a^k b^{n+1-k} + b^{n+1}.
> $$
> 6. Poiché $\binom{n+1}{0} = \binom{n+1}{n+1} = 1$, i due termini isolati sono quelli per $k = 0$ e $k = n+1$ della somma, e il risultato è $\sum_{k=0}^{n+1} \binom{n+1}{k} a^k b^{n+1-k}$: la formula per $n + 1$. $\square$

## Esercizi dal libro

Esercizi del cap. 1 del libro, scelti per coprire i tipi che servono: estremi di un insieme (libro, Esempi 4.1), sommatorie e binomiali (§2), induzione (§7), irrazionalità e Bernoulli (Complementi). Ogni conto numerico è stato verificato con sympy. I Complementi 5 e 6 del libro (cardinalità di $[0,1]$ e del quadrato, di $\mathcal{P}(\mathbb{N})$ e di $[0,1]$) non sono sviluppati qui.

### Estremi di un insieme (libro, Esempi 4.1, p.21)

**Esercizio 1.** Per ciascun insieme si dica se hanno senso massimo, minimo, estremo superiore, estremo inferiore, e si dimostri ogni affermazione.
- a) $A = \left\{ \frac1n : n \in \mathbb{N}, n \geq 1 \right\}$
- b) $B = \left\{ \frac{n-1}{n+1} : n \in \mathbb{N} \right\}$ (con $n = 0$ incluso)
- c) $C = \{x \in \mathbb{R} : x^3 \geq 27\}$
- d) $D = \{x \in \mathbb{Q} : x \geq 0, \ x^2 < 2\}$

Libro, Esempi 4.1, p.21 (tabella). La notazione del libro per b) è poco precisa: l'insieme è quello dei valori di $\frac{n-1}{n+1}$ al variare di $n \in \mathbb{N}$.

> [!tip]- Indizio
> Per un massimo o minimo che c'è, basta indicare l'elemento e mostrare che è un maggiorante o minorante. Per un estremo che non appartiene all'insieme usa la caratterizzazione con $\varepsilon$ e la proprietà di Archimede (non la parte intera). Per b) scrivi $\frac{n-1}{n+1} = 1 - \frac{2}{n+1}$. Per d) ricorda la sezione «Il caso $\mathbb{Q}$».

> [!example]- Soluzione
> **a)** $\max A = 1$, $\inf A = 0$, nessun minimo.
> 1. Per $n \geq 1$ si ha $\frac1n \leq 1$ e $1 = \frac11 \in A$: quindi $1$ è maggiorante ed è un elemento, dunque $\max A = \sup A = 1$.
> 2. Per ogni $n$, $\frac1n > 0$: $0$ è un minorante.
> 3. Sia $\varepsilon > 0$. Per Archimede esiste $n \in \mathbb{N}$ con $n > \frac1\varepsilon$, cioè $\frac1n < \varepsilon$. Quindi nessun $\varepsilon > 0$ è un minorante, e $\inf A = 0$ per la caratterizzazione con $\varepsilon$.
> 4. $0 \notin A$ (nessun $\frac1n$ è nullo): non c'è minimo.
>
> **b)** $\min B = -1$, $\sup B = 1$, nessun massimo.
> 1. Per $n = 0$ il valore è $\frac{-1}{1} = -1$. Poiché $\frac{2}{n+1} > 0$ decresce al crescere di $n$, i valori $1 - \frac{2}{n+1}$ crescono con $n$: il più piccolo è quello per $n = 0$. Quindi $\min B = \inf B = -1$.
> 2. Ogni elemento è $1 - \frac{2}{n+1} < 1$: $1$ è un maggiorante.
> 3. Sia $\varepsilon > 0$. Per Archimede esiste $n$ con $n + 1 > \frac2\varepsilon$, cioè $\frac{2}{n+1} < \varepsilon$, e allora $1 - \frac{2}{n+1} > 1 - \varepsilon$. Quindi $1 - \varepsilon$ non è un maggiorante e $\sup B = 1$.
> 4. $1 \notin B$ (ogni elemento è strettamente minore di $1$): non c'è massimo.
>
> **c)** $\min C = 3$, nessun massimo, $\sup C = +\infty$.
> 1. La funzione $x \mapsto x^3$ è strettamente crescente: $x^3 \geq 27 = 3^3 \Leftrightarrow x \geq 3$. Quindi $C = [3, +\infty)$.
> 2. $3 \in C$ e ogni elemento è $\geq 3$: $\min C = \inf C = 3$.
> 3. $C$ non è limitato superiormente: dato $M \in \mathbb{R}$, $\max\{M, 3\} + 1 \in C$ e supera $M$. Quindi $\sup C = +\infty$ e non esiste il massimo.
>
> **d)** $\min D = 0$, nessun massimo, e in $\mathbb{Q}$ nessun estremo superiore (invece $\sup D = \sqrt2$ se si lavora in $\mathbb{R}$).
> 1. $0 \in D$ perché $0 \geq 0$ e $0^2 = 0 < 2$; ogni elemento è $\geq 0$. Quindi $\min D = 0$.
> 2. $D$ è limitato superiormente in $\mathbb{Q}$ (per esempio da $2$) ma non ha massimo: per ogni $q \in D$ il razionale $q'' = \frac{2q + 2}{q + 2}$ sta ancora in $D$ ed è maggiore di $q$ (si ha $q'' - q = \frac{2 - q^2}{q + 2} > 0$ e $q''^2 - 2 = \frac{2(q^2 - 2)}{(q+2)^2} < 0$). È lo stesso ragionamento della sezione «Il caso $\mathbb{Q}$», che mostra che nessun razionale è l'estremo superiore. In $\mathbb{R}$ invece $\sup D = \sqrt 2$ per l'assioma di completezza.

### Sommatorie e coefficienti binomiali (libro, §2, p.17-18)

**Esercizio 2** (libro, es. 1, p.17). Si sviluppino $(1 + a)^8$ e $(2a - 3b)^7$.

> [!tip]- Indizio
> Per la prima usa la riga $n = 8$ del triangolo di Tartaglia. Per la seconda applica il binomio di Newton con $a \to 2a$ e $b \to -3b$.

> [!example]- Soluzione
> Con Newton, $(1 + a)^8 = \sum_{k=0}^{8} \binom 8k a^k$, e i coefficienti $\binom 8k$ sono $1, 8, 28, 56, 70, 56, 28, 8, 1$:
> $$
> (1+a)^8 = 1 + 8a + 28a^2 + 56a^3 + 70a^4 + 56a^5 + 28a^6 + 8a^7 + a^8.
> $$
> Per la seconda $(2a - 3b)^7 = \sum_{k=0}^{7} \binom 7k (2a)^k (-3b)^{7-k}$. I coefficienti $\binom 7k$ sono $1, 7, 21, 35, 35, 21, 7, 1$. Il termine con $a^k$ vale $\binom 7k 2^k (-3)^{7-k} a^k b^{7-k}$, quindi:
> $$
> 128a^7 - 1344a^6 b + 6048a^5 b^2 - 15120a^4 b^3 + 22680a^3 b^4 - 20412a^2 b^5 + 10206 a b^6 - 2187 b^7.
> $$
> Per esempio il termine in $a^4 b^3$ è $\binom 74 \cdot 2^4 \cdot (-3)^3 = 35 \cdot 16 \cdot (-27) = -15120$. I segni si alternano perché $b$ ha coefficiente negativo. (Verificato con sympy.)

**Esercizio 3** (libro, es. 2, p.17). Si risolva in $x \in \mathbb{N}$ l'equazione $4\binom x4 = 15\binom{x-2}{3}$.

> [!tip]- Indizio
> Scrivi i binomiali con la definizione $\binom nk = \frac{n(n-1)\cdots(n-k+1)}{k!}$ e semplifica i fattori comuni. Attenzione: $\binom{x-2}{3}$ ha senso e non è nullo solo per $x - 2 \geq 3$, cioè $x \geq 5$.

> [!example]- Soluzione
> Per $x \geq 5$ si ha $\binom x4 = \frac{x(x-1)(x-2)(x-3)}{24}$ e $\binom{x-2}{3} = \frac{(x-2)(x-3)(x-4)}{6}$. L'equazione diventa
> $$
> \frac{4x(x-1)(x-2)(x-3)}{24} = \frac{15(x-2)(x-3)(x-4)}{6}.
> $$
> I fattori $(x-2)(x-3)$ sono diversi da zero per $x \geq 5$ e si semplificano: $\frac{x(x-1)}{6} = \frac{5(x-4)}{2}$, cioè $x(x-1) = 15(x-4)$, quindi $x^2 - 16x + 60 = 0$, con soluzioni $x = 6$ e $x = 10$. Entrambe sono $\geq 5$: sono accettabili.
> La condizione $x \geq 5$ serve perché $\binom{x-2}{3}$ sia definito con $k \leq n$ e non nullo: le soluzioni sono $x = 6$ e $x = 10$. (Verificato con sympy: entrambe annullano la differenza dei due membri; per $x = 4$ i membri valgono $4$ e $0$.)

**Esercizio 4** (libro, es. 3, 4, 5, p.17). Si dimostrino, per $n \geq 1$: $\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$, $\sum_{k=0}^{n-1} (2k+1) = n^2$, $\sum_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6}$.

> [!tip]- Indizio
> Per la prima: scrivi la somma due volte, una in ordine crescente e una decrescente, e sommale colonna per colonna. Per la seconda e la terza, induzione su $n$.

> [!example]- Soluzione
> **Prima.** Sia $S = 1 + 2 + \dots + n$. Scritta al contrario, $S = n + (n-1) + \dots + 1$. Sommando colonna per colonna ogni coppia vale $n + 1$ e ci sono $n$ coppie: $2S = n(n+1)$, quindi $S = \frac{n(n+1)}{2}$.
>
> **Seconda.** Per induzione. Base $n = 1$: $\sum_{k=0}^{0}(2k+1) = 1 = 1^2$. Passo: se $\sum_{k=0}^{n-1}(2k+1) = n^2$, allora $\sum_{k=0}^{n}(2k+1) = n^2 + (2n+1) = (n+1)^2$.
>
> **Terza.** Per induzione. Base $n = 1$: $1 = \frac{1 \cdot 2 \cdot 3}{6}$. Passo: se vale per $n$,
> $$
> \sum_{k=1}^{n+1} k^2 = \frac{n(n+1)(2n+1)}{6} + (n+1)^2 = \frac{(n+1)\left[n(2n+1) + 6(n+1)\right]}{6} = \frac{(n+1)(2n^2 + 7n + 6)}{6}.
> $$
> Poiché $2n^2 + 7n + 6 = (n+2)(2n+3)$, si ottiene $\frac{(n+1)(n+2)(2n+3)}{6}$: la formula per $n + 1$. (Verificato con sympy.)

**Esercizio 5** (libro, es. 6 e 7, p.18). Si calcolino $\sum_{k=1}^{100}\left(\frac1k - \frac1{k+1}\right)$, $\sum_{k=0}^{30} (-1)^k \frac{2^{3k+1}}{3^k}$ e $\sum_{k=2}^{100} 3^{2-k}$.

> [!tip]- Indizio
> La prima è una somma telescopica: scrivi i primi termini e vedi cosa si cancella. Le altre due sono somme geometriche: riscrivile come $c \sum q^j$ e usa $\sum_{j=0}^{N} q^j = \frac{1 - q^{N+1}}{1 - q}$ per $q \neq 1$.

> [!example]- Soluzione
> **Prima.** I termini sono $\left(1 - \frac12\right) + \left(\frac12 - \frac13\right) + \dots + \left(\frac1{100} - \frac1{101}\right)$. Ogni $-\frac1k$ si cancella col $+\frac1k$ del termine dopo: resta $1 - \frac1{101} = \frac{100}{101}$.
>
> **Seconda.** Si scrive $(-1)^k \frac{2^{3k+1}}{3^k} = 2 \cdot \left(-\frac{8}{3}\right)^k$ (perché $2^{3k+1} = 2 \cdot 8^k$). Con ragione $q = -\frac83$ e $N = 30$:
> $$
> \sum_{k=0}^{30} 2 q^k = 2\,\frac{1 - \left(-\frac83\right)^{31}}{1 + \frac83} = \frac{6}{11}\left(1 + \left(\frac83\right)^{31}\right).
> $$
> Il valore esatto (verificato con sympy) è questa frazione, un numero molto grande, di ordine $10^{13}$.
>
> **Terza.** Con $j = k - 2$, $3^{2-k} = 3^{-j} = \left(\frac13\right)^j$, e $k$ da $2$ a $100$ diventa $j$ da $0$ a $98$:
> $$
> \sum_{j=0}^{98} \left(\tfrac13\right)^j = \frac{1 - 3^{-99}}{1 - \frac13} = \frac32\left(1 - 3^{-99}\right).
> $$
> (Verificato con sympy.)

### Induzione (libro, §7, p.34-35)

**Esercizio 6** (libro, es. 9, p.34). Si dimostri per induzione che per ogni $x \neq 1$ e $n \geq 0$: $\sum_{k=0}^{n} x^k = \frac{1 - x^{n+1}}{1 - x}$.

> [!tip]- Indizio
> Nel passo induttivo aggiungi $x^{n+1}$ a entrambi i membri e porta tutto a denominatore comune $1 - x$.

> [!example]- Soluzione
> Base $n = 0$: la somma vale $x^0 = 1$ e $\frac{1 - x}{1 - x} = 1$ (vero perché $x \neq 1$). Passo: se la formula vale per $n$,
> $$
> \sum_{k=0}^{n+1} x^k = \frac{1 - x^{n+1}}{1 - x} + x^{n+1} = \frac{1 - x^{n+1} + x^{n+1}(1 - x)}{1 - x} = \frac{1 - x^{n+2}}{1 - x},
> $$
> che è la formula per $n + 1$. Con $x = 1$ la formula non ha senso (si dividerebbe per zero): la somma vale semplicemente $n + 1$.

**Esercizio 7** (libro, es. 12, p.35). Si dimostri che un insieme $A$ con $n$ elementi ha $2^n$ sottoinsiemi: $\vert \mathcal{P}(A) \vert = 2^n$.

> [!tip]- Indizio
> Induzione su $n$. Passo da $A$ a $A' = A \cup \{a\}$ con $a \notin A$: dividi i sottoinsiemi di $A'$ in quelli che contengono $a$ e quelli che non lo contengono.

> [!example]- Soluzione
> Base $n = 0$: $A = \emptyset$ ha come unico sottoinsieme $\emptyset$, e $2^0 = 1$.
> Passo: sia $\vert A \vert = n$ con $\vert \mathcal{P}(A) \vert = 2^n$, e sia $A' = A \cup \{a\}$ con $a \notin A$, quindi $\vert A' \vert = n + 1$. I sottoinsiemi di $A'$ sono di due tipi disgiunti.
> 1. Quelli che non contengono $a$: sono esattamente i sottoinsiemi di $A$, cioè $2^n$ per l'ipotesi induttiva.
> 2. Quelli che contengono $a$: la corrispondenza $X \mapsto X \cup \{a\}$ è biunivoca tra i sottoinsiemi di $A$ e questi. Sono quindi altri $2^n$.
>
> In totale $2^n + 2^n = 2^{n+1}$.

**Esercizio 8** (libro, es. 13, p.35). Si dimostri la regola di Pascal $\binom{n+1}{k} = \binom{n}{k-1} + \binom nk$ per $1 \leq k \leq n$, per calcolo diretto.

> [!tip]- Indizio
> Usa $\binom nk = \frac{n!}{k!(n-k)!}$ e porta le due frazioni al denominatore comune $k!(n+1-k)!$.

> [!example]- Soluzione
> $$
> \binom{n}{k-1} + \binom nk = \frac{n!}{(k-1)!(n-k+1)!} + \frac{n!}{k!(n-k)!}.
> $$
> Il denominatore comune è $k!(n-k+1)!$. Il primo termine va moltiplicato sopra e sotto per $k$, il secondo per $(n-k+1)$:
> $$
> = \frac{n!\,\left[k + (n-k+1)\right]}{k!(n-k+1)!} = \frac{n!\,(n+1)}{k!(n+1-k)!} = \frac{(n+1)!}{k!(n+1-k)!} = \binom{n+1}{k}.
> $$

### Complementi (libro, p.48)

**Esercizio 9** (libro, Complementi 2). Si dimostri che $\log_2 3$ è irrazionale.

> [!tip]- Indizio
> Per assurdo: se fosse $\frac pq$ con $p, q$ interi positivi, scrivi $2^{p/q} = 3$ ed eleva alla $q$.

> [!example]- Soluzione
> Poiché $3 > 1$, $\log_2 3 > 0$. Per assurdo $\log_2 3 = \frac pq$ con $p, q \in \mathbb{N}$, $p, q \geq 1$. Per definizione di logaritmo $2^{p/q} = 3$; elevando alla $q$ (proprietà $E_4$ delle potenze) $2^p = 3^q$. Ma $2^p$ è pari (perché $p \geq 1$) e $3^q$ è dispari (prodotto di dispari): non possono essere uguali. Quindi $\log_2 3 \notin \mathbb{Q}$.

**Esercizio 10** (libro, Complementi 4). Si deduca dalla formula del binomio la disuguaglianza di Bernoulli $(1+x)^n \geq 1 + nx$ per $x \geq 0$.

> [!tip]- Indizio
> Scrivi $(1+x)^n$ con Newton ($a = x$, $b = 1$) e osserva i primi due termini e il segno degli altri.

> [!example]- Soluzione
> $(1+x)^n = \sum_{k=0}^{n} \binom nk x^k = 1 + nx + \sum_{k=2}^{n} \binom nk x^k$. Per $x \geq 0$ ogni termine della somma residua è $\geq 0$ (binomiale positivo per potenza non negativa), quindi la somma è $\geq 0$ e $(1+x)^n \geq 1 + nx$. Questa via vale solo per $x \geq 0$; il caso $-1 \leq x < 0$ richiede l'induzione del Teorema 1.8.

## Domande

- Cosa vuol dire che $\mathbb{R}$ è un campo ordinato, e quale assioma lo distingue da $\mathbb{Q}$?

- Enuncia la caratterizzazione con $\varepsilon$ dell'estremo superiore e dell'estremo inferiore. Cosa cambia se $s \in A$?

- Qual è la differenza tra massimo e estremo superiore? Fai un esempio di insieme con estremo superiore ma senza massimo.

- Enuncia la proprietà di Archimede. Perché serve per dimostrare che $\inf\{\frac1n\} = 0$?

- Cos'è la parte intera di $x$ e che disuguaglianza la definisce? Quanto vale $\lfloor -1{,}5 \rfloor$?

- Enuncia la densità di $\mathbb{Q}$ in $\mathbb{R}$. Ne segue che tra due reali c'è anche un irrazionale: perché?

- Perché $D = \{q \in \mathbb{Q} : q \geq 0, q^2 < 2\}$ non ha estremo superiore in $\mathbb{Q}$, ma lo ha in $\mathbb{R}$?

- Come si definisce il valore assoluto? Perché $\vert x + y \vert \leq \vert x \vert + \vert y \vert$ non può diventare un'uguaglianza in generale? Dai un controesempio.

- Traduci $\vert x - c \vert < r$ e $\vert x \vert \geq a$ (con $a > 0$) in disuguaglianze senza modulo.

- Quando vale $\sqrt{x^2} = x$? Quanto vale $\sqrt{x^2}$ in generale?

- Perché $(-2)^{3/4}$ non è definita in $\mathbb{R}$ mentre $(-2)^{2/5}$ sì?

- Enuncia le proprietà di cambio di base e della potenza dei logaritmi ($L_3$ e $L_5$). Per quali basi $a$ è definito $\log_a$?

- Cosa significa che un insieme è numerabile? $\mathbb{Z}$ e $\mathbb{Q}$ lo sono? E $\mathbb{R}$?

- Come si organizza una dimostrazione per induzione? Qual è l'errore concettuale tipico sul passo induttivo?

- Enuncia la disuguaglianza di Bernoulli con le sue ipotesi. Trova un controesempio quando $x < -1$.

- Enuncia la formula del binomio di Newton e la regola di Pascal. Quanto vale $\binom 52$?

- Qual è la cardinalità dell'insieme delle parti di un insieme con $n$ elementi? E il teorema di Cantor cosa dice per insiemi infiniti?
