---
title: Banco crocette 1 Fondamenti e derivate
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

Banco di allenamento per le crocette dello scritto di [Analisi Matematica 1](/uni/analisi-1/), costruito sugli **enunciati dei teoremi**: ipotesi tolte, controesempi, implicazioni scambiate. Ogni sezione ha un riquadro con gli enunciati esatti, otto domande a quattro opzioni (una sola giusta) e la correzione chiusa, che spiega perché ognuna delle altre tre è falsa. Si valuta come la prova vera: $+1{,}5$ per una risposta giusta, $0$ per una non data, $-0{,}5$ per una sbagliata.

Il metodo: leggi il riquadro, copri la correzione e rispondi alle otto domande in dieci minuti; poi apri la correzione e leggi anche le motivazioni delle risposte che hai azzeccato, perché spesso contengono il controesempio che serve alla domanda successiva.

## 1. Logica e insiemi

> [!abstract] Enunciati da sapere
> - **Negazione dei quantificatori**: $\neg(\forall x\ P(x)) \iff \exists x\ \neg P(x)$ e $\neg(\exists x\ P(x)) \iff \forall x\ \neg P(x)$. Si nega scambiando i quantificatori e negando la proprietà in fondo.
> - **Negazione di un'implicazione**: $\neg(P \Rightarrow Q) \iff P \wedge \neg Q$. Un'implicazione si nega con un caso in cui vale $P$ e non vale $Q$.
> - **Contronominale**: $P \Rightarrow Q$ equivale a $\neg Q \Rightarrow \neg P$. Non equivale all'inversa $\neg P \Rightarrow \neg Q$ né alla conversa $Q \Rightarrow P$.
> - **De Morgan**: $(A \cup B)^c = A^c \cap B^c$ e $(A \cap B)^c = A^c \cup B^c$.
> - **Ordine dei quantificatori**: $\forall x\ \exists y$ e $\exists y\ \forall x$ sono proposizioni diverse. La seconda implica la prima, mai il contrario.
> - **Principio di induzione**: se $P(n_0)$ è vera e per ogni $n \ge n_0$ vale $P(n) \Rightarrow P(n+1)$, allora $P(n)$ è vera per ogni $n \ge n_0$. Servono il passo base e il passo induttivo.

### Domanda 1.1

Si consideri la proposizione «ogni studente che ha superato Analisi 1 ha preso almeno $24$». La sua negazione è:

- a) ogni studente che ha superato Analisi 1 ha preso meno di $24$
- b) esiste uno studente che ha superato Analisi 1 e ha preso meno di $24$
- c) esiste uno studente che non ha superato Analisi 1 e ha preso meno di $24$
- d) esiste uno studente che non ha superato Analisi 1 e ha preso almeno $24$

### Domanda 1.2

Sia $f : \mathbb{R} \to \mathbb{R}$. La negazione di «$f$ è limitata superiormente», cioè di $\exists M \in \mathbb{R}\ \forall x \in \mathbb{R}\ f(x) \le M$, è:

- a) $\forall M \in \mathbb{R}\ \exists x \in \mathbb{R} : f(x) > M$
- b) $\exists M \in \mathbb{R}\ \forall x \in \mathbb{R} : f(x) > M$
- c) $\forall M \in \mathbb{R}\ \exists x \in \mathbb{R} : f(x) \ge M$
- d) $\exists x \in \mathbb{R}\ \forall M \in \mathbb{R} : f(x) > M$

### Domanda 1.3

La proposizione «se piove, la strada è bagnata» equivale a:

- a) se la strada è bagnata, piove
- b) se non piove, la strada non è bagnata
- c) piove e la strada non è bagnata
- d) se la strada non è bagnata, non piove

### Domanda 1.4

Per $n \in \mathbb{N}$ quale delle seguenti affermazioni è vera?

- a) $n$ è primo $\Rightarrow$ $n$ è dispari
- b) $n^2 > n$ per ogni $n \in \mathbb{N}$
- c) $n + 1$ è pari $\Rightarrow$ $n + 1$ è divisibile per $4$
- d) $n^2$ è pari $\Rightarrow$ $n$ è pari

### Domanda 1.5

Siano $A = \{x \in \mathbb{R} : x^2 < 4\}$ e $B = \{x \in \mathbb{R} : \vert x - 1\vert \ge 1\}$. Allora $A \cap B$ è:

- a) $[-2, 0]$
- b) $(-2, 0)$
- c) $(0, 2)$
- d) $(-2, 0]$

### Domanda 1.6

Quale delle seguenti proposizioni è vera?

- a) $\exists y \in \mathbb{R}\ \forall x \in \mathbb{R} : x + y = 0$
- b) $\exists x \in \mathbb{R}\ \forall y \in \mathbb{R} : x y = 1$
- c) $\forall x \in \mathbb{R}\ \exists y \in \mathbb{R} : x + y = 0$
- d) $\forall x \in \mathbb{R}\ \exists y \in \mathbb{R} : x y = 1$

### Domanda 1.7

Il complementare di $A \cup B$ è:

- a) $A^c \cap B^c$
- b) $A^c \cup B^c$
- c) $A \setminus B$
- d) $A^c \cap B$

### Domanda 1.8

Quale delle seguenti basta a concludere che $P(n)$ è vera per ogni $n \in \mathbb{N}$?

- a) $P(0)$ è vera e $P(n+1) \Rightarrow P(n)$ per ogni $n$
- b) $P(n) \Rightarrow P(n+1)$ per ogni $n$
- c) $P(0)$ è vera e $P(n) \Rightarrow P(n+1)$ per ogni $n$
- d) $P(0)$, $P(1)$ e $P(2)$ sono vere

> [!example]- Correzione
> **1.1 · b)** La proposizione ha la forma $\forall x\ (P(x) \Rightarrow Q(x))$, con $P$ «ha superato Analisi 1» e $Q$ «ha preso almeno $24$». Si nega in $\exists x\ (P(x) \wedge \neg Q(x))$, cioè la b). La a) cambia solo la proprietà in fondo e lascia il $\forall$. La c) nega anche l'ipotesi $P$: parla di chi non ha superato l'esame, che non c'entra con la promessa. La d) nega $P$ ma non $Q$ e descrive uno studente che non viola nulla.
>
> **1.2 · a)** Si scambiano i quantificatori e si nega la disuguaglianza: $\le$ diventa $>$. Resta la a). La b) tiene l'$\exists$ iniziale e dice che $f$ è limitata inferiormente da $M$ in modo stretto, un'altra proprietà. La c) nega male la disuguaglianza: $\ge$ non è la negazione di $\le$ (il caso $f(x)=M$ è escluso dalla negazione, mentre con $\ge$ verrebbe incluso). La d) scambia l'ordine in modo sbagliato: chiede un $x$ con $f(x)$ più grande di ogni reale, impossibile per qualsiasi funzione a valori reali.
>
> **1.3 · d)** L'equivalente di $P \Rightarrow Q$ è la contronominale $\neg Q \Rightarrow \neg P$, cioè la d). La a) è la conversa: la strada può essere bagnata perché è passato un camion. La b) è l'inversa: senza pioggia la strada può essere bagnata lo stesso, per lo stesso motivo. La c) è la negazione di $P \Rightarrow Q$, quindi dice l'opposto.
>
> **1.4 · d)** La d) è vera per contronominale: se $n$ è dispari, $n = 2k+1$ e $n^2 = 4k^2 + 4k + 1$ è dispari. La a) è falsa per $n = 2$, primo e pari. La b) è falsa per $n = 1$, dove $n^2 = n$. La c) è falsa per $n + 1 = 2$: è pari ma non divisibile per $4$.
>
> **1.5 · d)** Si ha $A = (-2, 2)$ e $B = (-\infty, 0] \cup [2, +\infty)$, perché $\vert x - 1\vert \ge 1$ vale per $x - 1 \le -1$ oppure $x - 1 \ge 1$. L'intersezione è $(-2, 0]$: $0 \in B$ per la disuguaglianza larga, $-2 \notin A$ per quella stretta. La a) include $-2$, che non sta in $A$. La b) esclude $0$, che sta in $B$. La c) è il complementare di $B$ dentro $A$, cioè $A \setminus B$.
>
> **1.6 · c)** La c) è vera: dato $x$ si sceglie $y = -x$, e $y$ può dipendere da $x$. La a) pretende un unico $y$ valido per ogni $x$: con $x = 0$ servirebbe $y = 0$, con $x = 1$ servirebbe $y = -1$. La b) chiede un $x$ con $xy = 1$ per ogni $y$, ma già $y = 0$ dà $0 \ne 1$. La d) è falsa per $x = 0$: nessun $y$ dà $0 \cdot y = 1$.
>
> **1.7 · a)** Per De Morgan $(A \cup B)^c = A^c \cap B^c$: un punto fuori dall'unione è fuori da entrambi. La b) è il complementare dell'intersezione $(A \cap B)^c$, scambio tipico dei simboli. La c) e la d) sono sottoinsiemi di $A$ e di $B$ rispettivamente, quindi contengono punti dell'unione.
>
> **1.8 · c)** La c) è il principio di induzione: base più passo induttivo. La a) usa il passo nel verso sbagliato: con $P(n) = $ «$n = 0$» l'implicazione $P(n+1) \Rightarrow P(n)$ è vera (la premessa è sempre falsa) e $P(0)$ è vera, ma $P(1)$ è falsa. La b) non ha il passo base: $P(n) = $ «$n \ne n$» è sempre falsa e soddisfa il passo induttivo a vuoto. La d) controlla tre valori e basta: $P(n) = $ «$n < 3$» li soddisfa e fallisce da $n = 3$.

## 2. Numeri reali, sup e inf

> [!abstract] Enunciati da sapere
> - **Estremo superiore**: $\sup A$ è il minimo dei maggioranti di $A$. **Caratterizzazione**: $L = \sup A$ se e solo se $L$ è un maggiorante di $A$ e $\forall \varepsilon > 0\ \exists x \in A : x > L - \varepsilon$. Analoga per l'$\inf$ con $x < L + \varepsilon$.
> - **Completezza di $\mathbb{R}$**: ogni $A \subseteq \mathbb{R}$ non vuoto e limitato superiormente ha un estremo superiore reale. Vale anche per l'inferiore se $A$ è limitato inferiormente.
> - **Massimo e sup**: se $A$ ha massimo, allora $\max A = \sup A$. Se $\sup A \in A$, allora $\sup A = \max A$. Se $\sup A \notin A$, $A$ non ha massimo.
> - **Proprietà di Archimede**: per ogni $x \in \mathbb{R}$ esiste $n \in \mathbb{N}$ con $n > x$. Quindi $\mathbb{N}$ non è limitato superiormente.
> - **Densità**: tra due reali distinti esistono un razionale e un irrazionale. $\mathbb{Q}$ non è completo: $\{q \in \mathbb{Q} : q^2 < 2\}$ non ha estremo superiore in $\mathbb{Q}$.
> - **Monotonia rispetto all'inclusione**: se $A \subseteq B$ allora $\sup A \le \sup B$ e $\inf A \ge \inf B$. Inoltre $\sup(-A) = -\inf A$.

### Domanda 2.1

Sia $A = \left\{ (-1)^n \dfrac{n}{n+1} : n \ge 1 \right\}$. Quale affermazione è vera?

- a) $\sup A = 1$ e $\inf A = -1$, ma $A$ non ha né massimo né minimo
- b) $\max A = 1$ e $\min A = -1$
- c) $\max A = \dfrac23$ e $\inf A = -1$
- d) $\sup A = \dfrac45$

### Domanda 2.2

Sia $A \subseteq \mathbb{R}$ non vuoto. Allora $L = \sup A$ se e solo se:

- a) $L$ è un maggiorante di $A$ e $\forall \varepsilon > 0\ \exists x \in A : x > L - \varepsilon$
- b) $L$ è un maggiorante di $A$ e $\forall \varepsilon > 0\ \exists x \in A : x < L + \varepsilon$
- c) $L \in A$ e $L$ è un maggiorante di $A$
- d) $\forall \varepsilon > 0\ \exists x \in A : \vert x - L\vert < \varepsilon$

### Domanda 2.3

Sia $A \subseteq \mathbb{R}$ non vuoto e limitato superiormente. Quale affermazione è vera?

- a) $A$ ha un estremo superiore reale
- b) $\sup A \in A$
- c) $A$ ha massimo
- d) $A$ ha anche un estremo inferiore reale

### Domanda 2.4

Quale delle seguenti affermazioni è vera?

- a) tra due numeri reali distinti esiste sempre un razionale
- b) ogni sottoinsieme limitato di $\mathbb{Q}$ ha estremo superiore in $\mathbb{Q}$
- c) esiste $x \in \mathbb{R}$ tale che $x > n$ per ogni $n \in \mathbb{N}$
- d) tra due razionali distinti non esistono irrazionali

### Domanda 2.5

Sia $A = \{x \in \mathbb{R} : x^2 - 2x - 3 < 0\} \cup \{4\}$. Allora:

- a) $\max A = 4$ e $\inf A = -1$, ma $A$ non ha minimo
- b) $\max A = 4$ e $\min A = -1$
- c) $\sup A = 3$ e $\inf A = -1$
- d) $\max A = 3$ e $\inf A = -1$

### Domanda 2.6

Siano $A \subseteq B \subseteq \mathbb{R}$ non vuoti e limitati. Quale affermazione è vera?

- a) $\sup A \ge \sup B$
- b) $\inf A \le \inf B$
- c) $\sup A < \sup B$
- d) $\sup A \le \sup B$

### Domanda 2.7

Sia $A \subseteq \mathbb{R}$ non vuoto e limitato. Quale affermazione è vera?

- a) se $\sup A \in A$ allora $\inf A \in A$
- b) $A$ ha sempre massimo
- c) se $\sup A \notin A$ allora $A$ non ha massimo
- d) se $A$ è finito allora $\sup A \notin A$

### Domanda 2.8

Sia $A \subseteq \mathbb{R}$ non vuoto e limitato, e sia $-A = \{-x : x \in A\}$. Allora $\sup(-A)$ è uguale a:

- a) $-\sup A$
- b) $\inf A$
- c) $\dfrac{1}{\sup A}$
- d) $-\inf A$

> [!example]- Correzione
> **2.1 · a)** I termini pari $\frac{2k}{2k+1}$ crescono verso $1$ senza raggiungerlo; i dispari $-\frac{2k+1}{2k+2}$ decrescono verso $-1$ senza raggiungerlo. Quindi $\sup A = 1$, $\inf A = -1$, entrambi fuori da $A$: la a). La b) li dichiara massimo e minimo ma $\pm 1 \notin A$. La c) prende $\frac23$ (il secondo termine) come massimo, mentre $\frac45 > \frac23$ sta in $A$. La d) si ferma al quarto termine: la successione dei pari continua a crescere oltre $\frac45$.
>
> **2.2 · a)** La a) è la caratterizzazione: $L$ maggiora e nessun numero più piccolo maggiora (sotto $L - \varepsilon$ c'è sempre un elemento). La b) è inutile: per un maggiorante $L$ ogni $x \in A$ soddisfa già $x \le L < L + \varepsilon$, quindi non distingue il minimo dei maggioranti da un maggiorante qualunque (con $A = [0,1]$ vale per $L = 5$). La c) dice che $L$ è il massimo: sufficiente, non necessaria, perché $\sup (0,1) = 1 \notin (0,1)$. La d) dice che $L$ è aderente ad $A$ ma non che maggiora: con $A = [0,1]$ e $L = 0$ è soddisfatta e $0 \ne \sup A$.
>
> **2.3 · a)** La a) è l'assioma di completezza di $\mathbb{R}$. La b) e la c) sono false per $A = (0,1)$, il cui sup è $1 \notin A$. La d) è falsa per $A = (-\infty, 0)$: limitato superiormente, ma non inferiormente.
>
> **2.4 · a)** La a) è la densità di $\mathbb{Q}$ in $\mathbb{R}$. La b) è falsa: $\{q \in \mathbb{Q} : q^2 < 2\}$ è limitato ma il suo sup è $\sqrt2 \notin \mathbb{Q}$. La c) contraddice la proprietà di Archimede. La d) è falsa: tra $0$ e $1$ c'è $\frac{\sqrt2}{2}$.
>
> **2.5 · a)** $x^2 - 2x - 3 = (x - 3)(x + 1) < 0$ per $x \in (-1, 3)$, quindi $A = (-1, 3) \cup \{4\}$. Il punto isolato $4$ è il massimo; l'estremo inferiore $-1$ non appartiene ad $A$: la a). La b) dichiara minimo $-1$, che non è in $A$. La c) dimentica il punto $4$. La d) prende $3$ come massimo ma $3 \notin A$, e comunque $4 > 3$.
>
> **2.6 · d)** Ogni maggiorante di $B$ maggiora anche $A$, quindi $\sup A \le \sup B$: la d). La a) è falsa in generale (con $A = [0,1]$, $B = [0,2]$ vale il contrario). La b) inverte il verso: più elementi abbassano l'inf, quindi $\inf A \ge \inf B$. La c) è falsa per $A = B$, che soddisfa le ipotesi.
>
> **2.7 · c)** La c) è vera perché un eventuale massimo coinciderebbe con il sup e starebbe in $A$. La a) è falsa per $A = (0, 1]$: $\sup A = 1 \in A$ ma $\inf A = 0 \notin A$. La b) è falsa per $A = (0,1)$. La d) è falsa: un insieme finito non vuoto ha massimo, che è il suo sup.
>
> **2.8 · d)** Cambiare segno rovescia l'ordine: il più grande tra gli $-x$ corrisponde al più piccolo tra gli $x$, quindi $\sup(-A) = -\inf A$. Con $A = [1,3]$: $-A = [-3,-1]$, $\sup(-A) = -1 = -\inf A$. La a) darebbe $-3$. La b) darebbe $1$, di segno sbagliato. La c) non ha senso se $\sup A = 0$ e non è un'operazione che commuti con il sup.

## 3. Funzioni

> [!abstract] Enunciati da sapere
> - **Iniettiva**: $f(x_1) = f(x_2) \Rightarrow x_1 = x_2$ per ogni $x_1, x_2$ nel dominio. **Invertibile** se e solo se è iniettiva; l'inversa è $f^{-1} : f(D) \to D$.
> - **Strettamente monotona $\Rightarrow$ iniettiva**. Il viceversa è falso in generale (per esempio $1/x$ su $\mathbb{R}\setminus\{0\}$); è vero se $f$ è continua su un intervallo.
> - **Composizione**: $g \circ f$ è definita nei punti $x$ del dominio di $f$ tali che $f(x)$ sta nel dominio di $g$. Se $g \circ f$ è iniettiva allora $f$ è iniettiva; non segue nulla su $g$.
> - **Pari e dispari**: $f$ pari se $f(-x) = f(x)$, dispari se $f(-x) = -f(x)$, su un dominio simmetrico. Una funzione pari non è iniettiva.
> - **Monotone e limiti**: se $f$ è monotona su $(a, +\infty)$, esiste $\lim_{x \to +\infty} f(x)$. Per $f$ crescente il limite è $\sup f$ ed è finito se $f$ è limitata superiormente; per $f$ decrescente è $\inf f$.
> - **Trasformazioni**: il grafico di $f(x - a) + b$ è quello di $f$ traslato di $a$ a destra e di $b$ in alto.

### Domanda 3.1

Il dominio della funzione $f(x) = \dfrac{\log(x-1)}{\sqrt{4 - x^2}}$ è:

- a) $(1, 2)$
- b) $(1, 2]$
- c) $(-2, 2) \setminus \{1\}$
- d) $[1, 2)$

### Domanda 3.2

Sia $f(x) = x^2 - 2x$. Su quale dei seguenti insiemi $f$ è invertibile?

- a) $[1, +\infty)$
- b) $\mathbb{R}$
- c) $[0, 3]$
- d) $[-1, 2]$

### Domanda 3.3

Siano $f(x) = e^x$ e $g(x) = \log(x^2)$. La funzione $f \circ g$ è:

- a) $x^2$ definita su $\mathbb{R}$
- b) $x^2$ definita su $(0, +\infty)$
- c) $x^2$ definita su $\mathbb{R} \setminus \{0\}$
- d) $\vert x\vert$ definita su $\mathbb{R} \setminus \{0\}$

### Domanda 3.4

Sia $f : D \to \mathbb{R}$ iniettiva. Quale affermazione è vera?

- a) $f$ è strettamente monotona
- b) $f$ ammette inversa $f^{-1} : f(D) \to D$
- c) $f(D) = \mathbb{R}$
- d) $f$ è dispari

### Domanda 3.5

Siano $f : A \to B$ e $g : B \to C$ tali che $g \circ f$ sia iniettiva. Quale affermazione è vera?

- a) $g$ è iniettiva
- b) $f$ è iniettiva
- c) $f$ è surgettiva
- d) $g \circ f$ è surgettiva

### Domanda 3.6

Sia $f : \mathbb{R} \to \mathbb{R}$ una funzione pari. Quale affermazione è vera?

- a) $f$ ammette massimo
- b) $f$ non è iniettiva
- c) $f$ è periodica
- d) $f(0) = 0$

### Domanda 3.7

Sia $f : \mathbb{R} \to \mathbb{R}$ decrescente e limitata. Allora:

- a) $\lim_{x \to +\infty} f(x)$ esiste finito e vale $\sup f$
- b) $f$ ammette minimo
- c) $\lim_{x \to +\infty} f(x) = 0$
- d) $\lim_{x \to +\infty} f(x)$ esiste finito e vale $\inf f$

### Domanda 3.8

Il grafico di $f$ ha un punto di massimo nel punto $(0, 3)$. Sia $g(x) = f(x + 1) - 2$. Il grafico di $g$ ha un massimo nel punto:

- a) $(1, 1)$
- b) $(-1, 1)$
- c) $(-1, 5)$
- d) $(1, 5)$

> [!example]- Correzione
> **3.1 · a)** Servono $x - 1 > 0$ per il logaritmo, cioè $x > 1$, e $4 - x^2 > 0$ per la radice al denominatore, cioè $-2 < x < 2$ (la radice non può annullarsi perché sta sotto frazione). L'intersezione è $(1, 2)$. La b) include $x = 2$, dove il denominatore si annulla. La c) ignora la condizione del logaritmo. La d) include $x = 1$, dove $\log 0$ non esiste.
>
> **3.2 · a)** $f(x) = (x-1)^2 - 1$ ha vertice in $x = 1$ ed è strettamente crescente su $[1, +\infty)$, quindi iniettiva lì: la a). Su $\mathbb{R}$ è una parabola, non iniettiva ($f(0) = f(2)$). Su $[0, 3]$ contiene il vertice con valori ripetuti ($f(0) = f(2)$). Su $[-1, 2]$ vale ancora $f(0) = f(2)$.
>
> **3.3 · c)** Si calcola $f(g(x)) = e^{\log(x^2)} = x^2$, ma $g$ esiste solo per $x \ne 0$ e il dominio della composta è quello di $g$ (poi $g(x) \in \mathbb{R}$ sta sempre nel dominio di $f$). Quindi la c). La a) semplifica la formula e dimentica il dominio. La b) restringe troppo: $x^2 > 0$ vale anche per $x < 0$. La d) confonde con $\log(x^2) = 2\log\vert x\vert$ e sbaglia la formula.
>
> **3.4 · b)** La b) è la definizione di invertibilità: l'inversa va dall'immagine al dominio. La a) è falsa: $f(x) = 1/x$ su $\mathbb{R} \setminus \{0\}$ è iniettiva ma non monotona. La c) è falsa: $e^x$ è iniettiva con immagine $(0, +\infty)$. La d) è falsa: $e^x$ non è dispari.
>
> **3.5 · b)** La b): se $f(x_1) = f(x_2)$ allora $g(f(x_1)) = g(f(x_2))$, e l'iniettività di $g \circ f$ dà $x_1 = x_2$. La a) è falsa: con $f(x) = e^x$ su $\mathbb{R}$ e $g(y) = y^2$ su $\mathbb{R}$ la composta $e^{2x}$ è iniettiva ma $g$ no, perché $f$ prende solo valori positivi. La c) è falsa per lo stesso $f$, la cui immagine è $(0, +\infty)$. La d) è falsa: $e^{2x}$ non assume valori negativi.
>
> **3.6 · b)** La b): $f(1) = f(-1)$ con $1 \ne -1$. La a) è falsa: $f(x) = x^2$ è pari e senza massimo. La c) è falsa: $x^2$ non è periodica. La d) è falsa: $\cos x$ è pari e $\cos 0 = 1$.
>
> **3.7 · d)** Teorema sul limite delle monotone: per $f$ decrescente a $+\infty$ il limite è l'estremo inferiore, finito perché $f$ è limitata: la d). La a) vale per $f$ crescente: scambiare $\sup$ e $\inf$ è l'errore tipico. Con $f$ decrescente il sup si raggiunge verso $-\infty$, non a $+\infty$. La b) è falsa: $f(x) = e^{-x}$ ha inf $0$ non raggiunto. La c) è falsa: $f(x) = 1 + e^{-x}$ tende a $1$.
>
> **3.8 · b)** Il grafico di $f(x + 1)$ si sposta di $1$ verso sinistra, quello di $f(x+1) - 2$ scende di $2$: il massimo $(0, 3)$ va in $(-1, 1)$. La a) sposta a destra, errore sul segno nell'argomento. La c) e la d) scambiano anche il verso verticale e salgono di $2$.

## 4. Numeri complessi

> [!abstract] Enunciati da sapere
> - **Forma esponenziale**: $z = \rho e^{i\theta}$ con $\rho = \vert z\vert$ e $\theta = \arg z$. **De Moivre**: $(\rho e^{i\theta})^n = \rho^n e^{in\theta}$.
> - **Radici $n$-esime**: per $w = \rho e^{i\theta} \ne 0$ l'equazione $z^n = w$ ha esattamente $n$ soluzioni $z_k = \rho^{1/n} e^{i(\theta + 2k\pi)/n}$, $k = 0, \dots, n-1$. Stanno su una circonferenza di raggio $\rho^{1/n}$, vertici di un poligono regolare. La loro somma è $0$ per $n \ge 2$.
> - **Teorema fondamentale dell'algebra**: un polinomio di grado $n \ge 1$ a coefficienti complessi ha $n$ radici in $\mathbb{C}$ contate con molteplicità. Se i coefficienti sono reali e $z_0$ è radice, lo è anche $\bar z_0$.
> - **Proprietà del modulo**: $\vert z w\vert = \vert z\vert \vert w\vert$, $\vert z\vert^2 = z \bar z$, $\vert z + w\vert \le \vert z\vert + \vert w\vert$ (disuguaglianza triangolare). $\vert z\vert = 0$ se e solo se $z = 0$.
> - **Luoghi**: $\vert z - a\vert = r$ è la circonferenza di centro $a$ e raggio $r$; $\vert z - a\vert = \vert z - b\vert$ è l'asse del segmento che unisce $a$ e $b$.

### Domanda 4.1

Il numero complesso $(1 + i)^8$ è uguale a:

- a) $256$
- b) $16$
- c) $16 i$
- d) $-16$

### Domanda 4.2

Le soluzioni di $z^3 = -8$ sono:

- a) $2$, $-1 + i\sqrt3$, $-1 - i\sqrt3$
- b) $-2$, $1 + i\sqrt3$, $1 - i\sqrt3$
- c) $-2$, $-1 + i\sqrt3$, $-1 - i\sqrt3$
- d) $-2$, $2i$, $-2i$

### Domanda 4.3

Sia $p$ un polinomio di grado $3$ a coefficienti reali con $p(1 + 2i) = 0$. Quale affermazione è vera?

- a) $p(-1 + 2i) = 0$
- b) $p(-1 - 2i) = 0$
- c) $p(1 - 2i) = 0$
- d) $p$ ha tre radici non reali

### Domanda 4.4

L'insieme dei $z \in \mathbb{C}$ con $\vert z - i\vert = \vert z + 1\vert$ è:

- a) la retta $y = x$
- b) la retta $y = -x$
- c) una circonferenza
- d) un punto

### Domanda 4.5

L'argomento principale del numero $z = -\sqrt3 + i$ è:

- a) $\dfrac{\pi}{6}$
- b) $-\dfrac{\pi}{6}$
- c) $\dfrac{5\pi}{6}$
- d) $\dfrac{7\pi}{6}$

### Domanda 4.6

Quale delle seguenti uguaglianze vale per ogni $z, w \in \mathbb{C}$?

- a) $\vert z + w\vert = \vert z\vert + \vert w\vert$
- b) $\vert z w\vert = \vert z\vert \vert w\vert$
- c) $\vert z + w\vert \ge \vert z\vert + \vert w\vert$
- d) $\operatorname{Re}(z w) = \operatorname{Re} z \cdot \operatorname{Re} w$

### Domanda 4.7

Quante soluzioni ha in $\mathbb{C}$ l'equazione $z^2 = \bar z$?

- a) $1$
- b) $2$
- c) $3$
- d) $4$

### Domanda 4.8

Sia $w \ne 0$. Le radici quinte di $w$ sono:

- a) $5$ numeri su una circonferenza di raggio $\vert w\vert$
- b) $5$ numeri solo se $w$ è reale
- c) $5$ numeri la cui somma è $w$
- d) $5$ numeri su una circonferenza di raggio $\vert w\vert^{1/5}$, vertici di un pentagono regolare

> [!example]- Correzione
> **4.1 · b)** $1 + i = \sqrt2 e^{i\pi/4}$, quindi $(1+i)^8 = (\sqrt2)^8 e^{2\pi i} = 16$. In alternativa $(1+i)^2 = 2i$, $(1+i)^4 = -4$, $(1+i)^8 = 16$. La a) eleva il modulo $2$ invece di $\sqrt2$ ($2^8$). La c) sbaglia l'argomento: $8 \cdot \pi/4 = 2\pi$ dà $1$, non $i$. La d) conta un giro mezzo in più.
>
> **4.2 · b)** $-8 = 8 e^{i\pi}$, quindi $z_k = 2 e^{i(\pi + 2k\pi)/3}$: $2e^{i\pi/3} = 1 + i\sqrt3$, $2e^{i\pi} = -2$, $2e^{i5\pi/3} = 1 - i\sqrt3$. La a) elenca le radici di $z^3 = 8$: già $2^3 = 8$. La c) mescola $-2$ con le radici di $8$: $(-1 \pm i\sqrt3)^3 = 8 \ne -8$. La d) non rispetta la regola dei tre vertici a distanza $120°$: $(2i)^3 = -8i$.
>
> **4.3 · c)** Con coefficienti reali $p(\bar z) = \overline{p(z)}$, quindi anche il coniugato $1 - 2i$ è radice: la c). La a) e la b) usano il simmetrico rispetto all'asse immaginario o all'origine, che non si deduce da nulla. La d) è falsa: le radici non reali vengono a coppie coniugate, quindi su tre radici ce n'è almeno una reale.
>
> **4.4 · b)** Sono i punti equidistanti da $i = (0,1)$ e da $-1 = (-1, 0)$: con $z = x + iy$ si ottiene $x^2 + (y-1)^2 = (x+1)^2 + y^2$, cioè $-2y + 1 = 2x + 1$ e $y = -x$. La a) è la bisettrice speculare, che si ottiene scambiando il segno di un termine. La c) è la forma di $\vert z - a\vert = r$, cioè la distanza da un solo punto fissata. La d) è sbagliata: due punti distinti hanno un'intera retta di punti equidistanti, non uno solo.
>
> **4.5 · c)** Il modulo è $\sqrt{3 + 1} = 2$, parte reale negativa e parte immaginaria positiva: secondo quadrante. $\cos\theta = -\frac{\sqrt3}{2}$, $\sin\theta = \frac12$ danno $\theta = \frac{5\pi}{6}$. La a) è l'angolo di riferimento nel primo quadrante. La b) viene da $\arctan(-1/\sqrt3)$, che restituisce il quarto quadrante senza correggere per il segno della parte reale. La d) è nel terzo quadrante, dove la parte immaginaria sarebbe negativa.
>
> **4.6 · b)** La b) è la moltiplicatività del modulo. La a) e la c) contraddicono la disuguaglianza triangolare $\vert z + w\vert \le \vert z\vert + \vert w\vert$: con $z = 1$, $w = -1$ si ha $0$ contro $2$. La d) è falsa: $z = w = i$ dà $\operatorname{Re}(i \cdot i) = -1$ mentre $\operatorname{Re} i \cdot \operatorname{Re} i = 0$.
>
> **4.7 · d)** Passando ai moduli, $\vert z\vert^2 = \vert z\vert$: o $z = 0$ oppure $\vert z\vert = 1$. In quel caso $\bar z = 1/z$ e l'equazione diventa $z^3 = 1$, con le tre radici $1$, $-\frac12 \pm i\frac{\sqrt3}{2}$. In totale $4$ soluzioni: la d). La a) conta una sola soluzione, per esempio $z = 1$ trovata a occhio. La b) conta le soluzioni reali ($0$ e $1$). La c) dimentica $z = 0$, che non è radice di $z^3 = 1$ ma risolve l'equazione di partenza.
>
> **4.8 · d)** La d) è la formula delle radici $n$-esime. La a) sbaglia il raggio: elevando alla quinta il modulo diventa $\vert w\vert$, quindi le radici hanno modulo $\vert w\vert^{1/5}$. La b) è falsa: ogni $w \ne 0$ ha cinque radici complesse. La c) è falsa: la somma delle radici è $0$, perché sono i vertici di un poligono regolare centrato nell'origine.

## 5. Successioni e limiti

> [!abstract] Enunciati da sapere
> - **Permanenza del segno**: se $a_n \to L > 0$ allora $a_n > 0$ definitivamente (e se $L<0$, $a_n<0$ definitivamente). Il verso opposto non vale con la disuguaglianza stretta: se $a_n > 0$ per ogni $n$ e $a_n \to L$, allora solo $L \ge 0$.
> - **Teorema del confronto (dei due carabinieri)**: se $a_n \le b_n \le c_n$ definitivamente e $a_n \to L$, $c_n \to L$, allora $b_n \to L$. Se serve solo un lato: $a_n \le b_n$ e $a_n \to +\infty$ dà $b_n \to +\infty$. Corollario: $\vert a_n\vert \le b_n$ e $b_n \to 0$ danno $a_n \to 0$.
> - **Passaggio al limite nelle disuguaglianze**: se $a_n \le b_n$ definitivamente, $a_n \to L$, $b_n \to M$, allora $L \le M$ (non $L < M$).
> - **Successioni monotone**: ogni successione monotona ha limite. Se è crescente il limite è $\sup a_n$, se è decrescente è $\inf a_n$. Converge se e solo se è limitata.
> - **Sottosuccessioni**: se $a_n \to L$ ogni sottosuccessione tende a $L$. Se due sottosuccessioni hanno limiti diversi, $a_n$ non ha limite. Se i termini pari e i dispari tendono allo stesso $L$, allora $a_n \to L$. **Bolzano-Weierstrass**: ogni successione limitata ha una sottosuccessione convergente.
> - **Numero di Nepero**: $\left(1 + \frac1n\right)^n \to e$, e più in generale $\left(1 + \frac{a}{n}\right)^n \to e^a$. Una successione limitata moltiplicata per una infinitesima tende a $0$.
> - **Gerarchia degli infiniti** per $n \to +\infty$: $\log n \ll n^a \ll b^n \ll n! \ll n^n$ per $a > 0$, $b > 1$.

### Domanda 5.1

Sia $(a_n)$ una successione reale con $a_n \to L$ e $L > 0$. Quale affermazione è vera?

- a) $a_n > 0$ per ogni $n$
- b) $a_n > 0$ definitivamente
- c) $a_n$ è crescente
- d) $a_n > L$ definitivamente

### Domanda 5.2

Sia $(a_n)$ una successione con $a_n > 0$ per ogni $n$ e $a_n \to L$ con $L \in \mathbb{R}$. Allora:

- a) $L \ge 0$
- b) $L > 0$
- c) $L = 0$
- d) $L \ge a_1$

### Domanda 5.3

Quale delle seguenti affermazioni è vera per successioni reali?

- a) se $a_n \le b_n$ e $b_n \to 0$ allora $a_n \to 0$
- b) se $a_n \le b_n \le c_n$ e $a_n \to 0$ allora $b_n \to 0$
- c) se $a_n \le b_n$, $a_n \to L$ e $b_n \to M$ allora $L < M$
- d) se $\vert a_n\vert \le b_n$ e $b_n \to 0$ allora $a_n \to 0$

### Domanda 5.4

Quale delle seguenti affermazioni è vera?

- a) se $a_{2n} \to 1$ e $a_{2n+1} \to 1$ allora $a_n \to 1$
- b) se $a_{2n} \to 1$ allora $a_n \to 1$
- c) se $(a_n)$ è limitata allora converge
- d) se $(a_n)$ è limitata ha una sola sottosuccessione convergente

### Domanda 5.5

Sia $(a_n)$ crescente con $a_n \to L \in \mathbb{R}$. Quale affermazione è vera?

- a) $a_n < L$ per ogni $n$
- b) $a_n \ge L$ definitivamente
- c) $a_n \le L$ per ogni $n$
- d) $L > a_1$

### Domanda 5.6

Il limite $\displaystyle\lim_{n \to \infty} \left(1 + \frac2n\right)^n$ vale:

- a) $e$
- b) $e^2$
- c) $2$
- d) $+\infty$

### Domanda 5.7

Il limite $\displaystyle\lim_{n \to \infty} \frac{2^n + n!}{n^n}$ vale:

- a) $0$
- b) $+\infty$
- c) $1$
- d) $e^{-1}$

### Domanda 5.8

Sia $(a_n)$ limitata e $b_n \to 0$. Quale affermazione è vera?

- a) $a_n / b_n$ è limitata
- b) $a_n$ converge
- c) $a_n b_n \to 0$
- d) $a_n + b_n$ converge

> [!example]- Correzione
> **5.1 · b)** È la permanenza del segno: la b). La a) vale solo da un certo indice in poi, non per ogni $n$ (i primi termini possono essere negativi). La c) non ha niente a che fare con il segno: $a_n = 1 + (-1)^n/n$ tende a $1$ senza essere monotona. La d) è falsa: se $a_n = 1 - 1/n \to 1$ i termini restano sotto $L$.
>
> **5.2 · a)** Passando al limite le disuguaglianze strette diventano larghe: $L \ge 0$, la a). La b) è falsa per $a_n = 1/n$, che è positiva e tende a $0$. La c) è falsa per $a_n = 1 + 1/n$. La d) è falsa per $a_n = 1/n$, dove $a_1 = 1 > 0 = L$.
>
> **5.3 · d)** La d) è il confronto con il modulo: $-b_n \le a_n \le b_n$ e i due estremi tendono a $0$. La a) manca del limite inferiore: $a_n = -n$ è sotto $b_n = 1/n$ e diverge. La b) manca del limite di $c_n$: $a_n = 0$, $b_n = 1$, $c_n = 2$. La c) è falsa nella forma stretta: $a_n = b_n$ dà $L = M$.
>
> **5.4 · a)** I pari e i dispari coprono tutti gli indici, quindi la a) è vera. La b) guarda solo metà dei termini: $a_n = (-1)^n + 1$ dà $a_{2n} = 2$ e non converge. La c) è falsa per $(-1)^n$, limitata senza limite. La d) è falsa: Bolzano-Weierstrass garantisce almeno una sottosuccessione convergente, e $(-1)^n$ ne ha due con limiti diversi.
>
> **5.5 · c)** Per una crescente il limite è il sup, e $\sup a_n$ maggiora ogni termine: la c). La a) vale solo se la successione non è costante da un certo indice: $a_n = 3$ costante è crescente con $a_n = L$. La b) è falsa: si avvicina a $L$ da sotto. La d) è falsa per la successione costante, dove $L = a_1$.
>
> **5.6 · b)** Con $a = 2$ nel limite di Nepero $(1 + a/n)^n \to e^a$ si ottiene $e^2$. Con la sostituzione $m = n/2$ si ha $(1 + 1/m)^{2m} = ((1 + 1/m)^m)^2 \to e^2$. La a) ignora il fattore $2$. La c) moltiplica la base $1$ per $2$ come se fosse un'esponenziale. La d) tratta la forma $1^\infty$ come se fosse $\infty$, ma è una forma indeterminata.
>
> **5.7 · a)** Il denominatore $n^n$ domina $n!$ e a maggior ragione $2^n$: $n!/n^n \to 0$ (il rapporto di termini consecutivi tende a $1/e < 1$) e $2^n/n^n = (2/n)^n \to 0$. Il limite è $0$: la a). La b) vale per $n!/2^n$, dove $n!$ prevale; qui prevale il denominatore. La c) mette numeratore e denominatore alla pari, ma $n^n$ cresce molto più in fretta. La d) è il limite del rapporto tra termini consecutivi di $n!/n^n$, non della successione.
>
> **5.8 · c)** Limitata per infinitesima dà infinitesima: la c), per confronto con $\vert a_n b_n\vert \le M \vert b_n\vert$. La a) è falsa: $a_n = 1$, $b_n = 1/n$ dà $n$. La b) è falsa per $(-1)^n$. La d) è falsa per la stessa $a_n = (-1)^n$ e $b_n = 1/n$: la somma oscilla.

## 6. Limiti di funzioni e asintotici

> [!abstract] Enunciati da sapere
> - **Limite destro e sinistro**: $\lim_{x \to x_0} f(x) = L$ se e solo se esistono e valgono $L$ sia il limite destro sia il sinistro. Il valore $f(x_0)$ non conta nel limite.
> - **Teorema ponte**: se $\lim_{x \to x_0} f(x) = L$ e $x_n \to x_0$ con $x_n \ne x_0$, allora $f(x_n) \to L$. Se due successioni $x_n, y_n \to x_0$ danno $f(x_n)$ e $f(y_n)$ con limiti diversi, il limite non esiste.
> - **Unicità, permanenza del segno e confronto** valgono anche per le funzioni, con la stessa forma dei teoremi sulle successioni.
> - **Limiti notevoli** per $x \to 0$: $\frac{\sin x}{x} \to 1$, $\frac{1 - \cos x}{x^2} \to \frac12$, $\frac{e^x - 1}{x} \to 1$, $\frac{\log(1+x)}{x} \to 1$, $\frac{\tan x}{x} \to 1$, $\frac{(1+x)^a - 1}{x} \to a$. Per $x \to \pm\infty$: $(1 + 1/x)^x \to e$.
> - **Asintotico**: $f \sim g$ per $x \to x_0$ se $f/g \to 1$. Si può sostituire solo nei prodotti e quozienti, mai nelle somme: $\sin x - x$ non è asintotico a $x - x = 0$.
> - **Asintoti**: verticale $x = x_0$ se $\lim_{x \to x_0^\pm} f = \pm\infty$; orizzontale $y = L$ se $\lim_{x \to \pm\infty} f = L$; obliquo $y = mx + q$ con $m = \lim f(x)/x \ne 0$ finito e $q = \lim (f(x) - mx)$.

### Domanda 6.1

Il limite $\displaystyle\lim_{x \to 0} \frac{e^{3x} - 1}{\sin 2x}$ vale:

- a) $\dfrac23$
- b) $3$
- c) $0$
- d) $\dfrac32$

### Domanda 6.2

Il limite $\displaystyle\lim_{x \to 0} \frac{1 - \cos 2x}{x \sin x}$ vale:

- a) $1$
- b) $4$
- c) $2$
- d) $\dfrac12$

### Domanda 6.3

Quale affermazione sul limite $\displaystyle\lim_{x \to 0} \sin\frac1x$ è vera?

- a) vale $0$, perché il seno è limitato
- b) vale $1$
- c) non esiste: lungo $x_n = \frac{1}{n\pi}$ il valore è $0$, lungo $y_n = \frac{2}{(4n+1)\pi}$ è $1$
- d) vale $+\infty$

### Domanda 6.4

La funzione $f(x) = \dfrac{2x^2 + 1}{x - 1}$ ha come asintoto obliquo per $x \to +\infty$ la retta:

- a) $y = 2x$
- b) $y = 2x - 2$
- c) $y = 2x + 2$
- d) non ha asintoto obliquo

### Domanda 6.5

Per $x \to 0$ quale delle seguenti relazioni asintotiche è vera?

- a) $e^x \sim x$
- b) $\tan x \sim x$
- c) $\sin x - x \sim x$
- d) $1 - \cos x \sim x^2$

### Domanda 6.6

Sia $f$ definita in un intorno di $x_0$ con $\lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = L$. Quale affermazione è vera?

- a) $f$ è continua in $x_0$
- b) $f(x_0) = L$
- c) $\lim_{x \to x_0} f(x) = L$
- d) $f$ è derivabile in $x_0$

### Domanda 6.7

Il limite $\displaystyle\lim_{x \to +\infty} \left(\sqrt{x^2 + x} - x\right)$ vale:

- a) $0$
- b) $1$
- c) $\dfrac12$
- d) $+\infty$

### Domanda 6.8

Il limite $\displaystyle\lim_{x \to 0^+} x^x$ vale:

- a) $0$
- b) $e$
- c) $+\infty$
- d) $1$

> [!example]- Correzione
> **6.1 · d)** Per $x \to 0$ si ha $e^{3x} - 1 \sim 3x$ e $\sin 2x \sim 2x$, quindi il rapporto tende a $\frac32$. La a) è il rapporto invertito. La b) usa solo il numeratore e dimentica il denominatore. La c) tratta $0/0$ come $0$.
>
> **6.2 · c)** $1 - \cos 2x \sim \frac{(2x)^2}{2} = 2x^2$ e $x \sin x \sim x^2$, quindi il limite è $2$. La a) usa $1 - \cos x$ e non $1 - \cos 2x$. La b) dimentica il fattore $\frac12$ del limite notevole e prende $(2x)^2 = 4x^2$. La d) è il valore del limite notevole $\frac{1 - \cos x}{x^2}$, applicato senza sostituire $x \to 2x$.
>
> **6.3 · c)** Due successioni che tendono a $0$ con immagini che tendono a valori diversi mostrano che il limite non esiste (teorema ponte): la c). La a) confonde con $x \sin(1/x) \to 0$: il fattore $x$ infinitesimo manca. La b) sceglie la sottosuccessione dei massimi. La d) è impossibile: il seno resta in $[-1, 1]$.
>
> **6.4 · c)** $m = \lim f(x)/x = 2$ e $q = \lim (f(x) - 2x) = \lim \frac{2x + 1}{x - 1} = 2$; con la divisione $f(x) = 2x + 2 + \frac{3}{x - 1}$. La a) trascura $q$. La b) sbaglia il segno di $q$. La d) è falsa perché grado numeratore e denominatore differiscono di uno.
>
> **6.5 · b)** $\tan x / x \to 1$: la b). La a) è falsa: $e^x \to 1$, e vale $e^x - 1 \sim x$. La c) è falsa: $\sin x - x \sim -\frac{x^3}{6}$, di ordine $3$, non $1$. La d) è falsa: $1 - \cos x \sim \frac{x^2}{2}$, il rapporto tende a $\frac12$.
>
> **6.6 · c)** Limite destro e sinistro uguali implicano il limite: la c). La a) e la b) richiedono anche $f(x_0) = L$: con $f(x) = 0$ per $x \ne 0$ e $f(0) = 1$ i limiti laterali sono $0$ e $f$ non è continua. La d) è ancora più forte: $\vert x\vert$ ha limiti laterali uguali in $0$ e non è derivabile.
>
> **6.7 · c)** È una forma $\infty - \infty$. Razionalizzando: $\frac{(x^2 + x) - x^2}{\sqrt{x^2 + x} + x} = \frac{x}{\sqrt{x^2 + x} + x} \to \frac{1}{1 + 1} = \frac12$. La a) cancella i due infiniti come se fossero uguali. La b) dimentica il fattore $2$ del denominatore. La d) somma gli infiniti ignorando il segno meno.
>
> **6.8 · d)** $x^x = e^{x \log x}$ e $x \log x \to 0$ (la potenza vince sul logaritmo), quindi il limite è $e^0 = 1$. La a) applica «la base tende a $0$» ignorando l'esponente. La b) confonde con la forma di Nepero. La c) scambia la forma $0^0$ con una divergenza: è indeterminata e va riscritta con l'esponenziale.

## 7. Continuità e teoremi sulle funzioni continue

> [!abstract] Enunciati da sapere
> - **Continuità**: $f$ è continua in $x_0$ (punto del dominio) se $\lim_{x \to x_0} f(x) = f(x_0)$. Somma, prodotto, quoziente (dove il denominatore non si annulla) e composizione di funzioni continue sono continue.
> - **Teorema di Weierstrass**: se $f$ è continua su $[a, b]$ (chiuso e limitato), allora $f$ ammette massimo e minimo assoluti su $[a, b]$, in particolare è limitata. Servono tutte e due le condizioni: intervallo chiuso e limitato.
> - **Teorema degli zeri (Bolzano)**: se $f$ è continua su $[a, b]$ e $f(a) f(b) < 0$, allora esiste $c \in (a, b)$ con $f(c) = 0$.
> - **Teorema dei valori intermedi**: se $f$ è continua su un intervallo $I$, allora $f(I)$ è un intervallo. Su $[a,b]$ ogni valore tra $f(a)$ e $f(b)$ è assunto.
> - **Continua e iniettiva su un intervallo $\Rightarrow$ strettamente monotona**, e l'inversa è continua.
> - **Discontinuità**: eliminabile (limite finito $\ne f(x_0)$ o $f$ non definita), di salto (limiti laterali finiti e diversi), essenziale o di seconda specie (almeno un limite laterale infinito o inesistente).

### Domanda 7.1

Sia $f : [-1, 1] \to \mathbb{R}$ con $f(-1) < 0 < f(1)$. Quale affermazione è vera?

- a) $f$ ha uno zero
- b) se $f$ è continua, $f$ ha almeno uno zero
- c) se $f$ è continua, $f$ ha uno e un solo zero
- d) se $f$ ha uno zero allora $f$ è continua

### Domanda 7.2

Quale delle seguenti funzioni NON ammette massimo sul proprio dominio?

- a) $\cos x$ su $\mathbb{R}$
- b) $x^2$ su $[-2, 1]$
- c) $\arctan x$ su $\mathbb{R}$
- d) $\vert x\vert$ su $[-3, 2]$

### Domanda 7.3

Sia $f : (0, 1) \to \mathbb{R}$ continua. Quale affermazione è vera?

- a) $f$ è limitata
- b) $f((0, 1))$ è un intervallo
- c) $f$ ammette massimo
- d) $f$ ammette sup finito

### Domanda 7.4

Sia $f : [0, 1] \to \mathbb{R}$ continua con $f(0) = 1$ e $f(1) = 3$. Quale affermazione è vera?

- a) $f$ è crescente
- b) $f(x) \in [1, 3]$ per ogni $x$
- c) l'equazione $f(x) = 0$ ha una soluzione
- d) esiste $x \in [0, 1]$ con $f(x) = 2$

### Domanda 7.5

Siano $f$ continua in $x_0$ e $g$ discontinua in $x_0$. Allora $f + g$ in $x_0$:

- a) è continua
- b) è discontinua
- c) può essere continua o discontinua, a seconda di $f$
- d) ammette sempre limite finito

### Domanda 7.6

La funzione $f(x) = \dfrac{\sin x}{x}$ per $x \ne 0$, con $f(0) = 2$, ha in $x = 0$:

- a) una discontinuità di salto
- b) una discontinuità essenziale
- c) una discontinuità eliminabile
- d) nessuna discontinuità

### Domanda 7.7

Sia $f$ continua e iniettiva su un intervallo $I$. Allora:

- a) $f$ è strettamente monotona
- b) $f$ è crescente
- c) $f$ è limitata
- d) $f(I)$ è un intervallo chiuso

### Domanda 7.8

Sia $f(x) = \dfrac{e^{2x} - 1}{x}$ per $x \ne 0$ e $f(0) = a$. Per quale valore di $a$ la funzione è continua in $0$?

- a) $0$
- b) $1$
- c) $2$
- d) $e^2$

> [!example]- Correzione
> **7.1 · b)** La b) è il teorema degli zeri. La a) è falsa senza continuità: $f(x) = -1$ per $x < 0$ e $f(x) = 1$ per $x \ge 0$ non ha zeri. La c) è falsa: $x^3 - x/2$ ha tre zeri in $[-1,1]$. La d) è un'inversione: la funzione precedente con $f(0) = 0$ ha uno zero ed è discontinua.
>
> **7.2 · c)** La c): $\arctan x < \frac{\pi}{2}$ per ogni $x$ ma si avvicina a $\frac{\pi}{2}$, quindi $\sup = \frac\pi2$ non raggiunto. Weierstrass non si applica perché $\mathbb{R}$ non è limitato. La a) ha massimo $1$ pur con dominio non limitato: la condizione del teorema è solo sufficiente. La b) e la d) sono funzioni continue su intervalli chiusi e limitati, con massimo $4$ e $3$ rispettivamente.
>
> **7.3 · b)** Su un intervallo l'immagine di una continua è un intervallo (valori intermedi): la b). La a) e la d) sono false per $f(x) = 1/x$, continua su $(0,1)$ con $\sup = +\infty$. La c) è falsa per $f(x) = x$, il cui sup $1$ non è raggiunto: Weierstrass non vale su intervalli aperti.
>
> **7.4 · d)** Per i valori intermedi $f$ assume ogni valore tra $1$ e $3$, quindi anche $2$: la d). La a) è falsa: $f$ può salire a $5$ e scendere. La b) è falsa per lo stesso motivo: $f$ può uscire dall'intervallo $[1,3]$ in mezzo. La c) è falsa: $f(x) = 1 + 2x$ non si annulla in $[0,1]$.
>
> **7.5 · b)** Se $f + g$ fosse continua, anche $g = (f + g) - f$ lo sarebbe: contraddizione. La b). La a) e la c) escludono questo ragionamento. La d) è falsa: con $g(x) = 1/x$ e $f = 0$ non esiste limite finito. (Per il prodotto invece $f \cdot g$ può essere continuo, con $f = 0$.)
>
> **7.6 · c)** Il limite per $x \to 0$ è $1$, finito, diverso da $f(0) = 2$: discontinuità eliminabile. Basta porre $f(0) = 1$. La a) richiederebbe limiti laterali diversi. La b) richiederebbe un limite infinito o inesistente. La d) vale solo con $f(0) = 1$.
>
> **7.7 · a)** Una continua iniettiva su un intervallo è strettamente monotona (crescente o decrescente): la a). La b) esclude il caso decrescente, per esempio $-x$. La c) è falsa per $f(x) = x$ su $\mathbb{R}$. La d) è falsa: $f(x) = x$ su $(0,1)$ ha immagine $(0,1)$ aperta.
>
> **7.8 · c)** La continuità richiede $a = \lim_{x \to 0} f(x) = \lim \frac{e^{2x} - 1}{x} = 2$, perché $e^{2x} - 1 \sim 2x$. La a) e la b) dimenticano il fattore $2$ nell'esponente. La d) è $e^{2x}$ calcolato in $x = 1$, nulla a che fare con il limite.

## 8. Derivate

> [!abstract] Enunciati da sapere
> - **Definizione**: $f'(x_0) = \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h}$, se il limite esiste finito. La retta tangente è $y = f(x_0) + f'(x_0)(x - x_0)$.
> - **Derivabile $\Rightarrow$ continua**. Il viceversa è falso: $\vert x\vert$ è continua e non derivabile in $0$. Anche una $f$ derivabile può avere $f'$ non continua.
> - **Derivata dell'inversa**: se $f$ è invertibile e derivabile in $x_0$ con $f'(x_0) \ne 0$, allora $(f^{-1})'(f(x_0)) = \frac{1}{f'(x_0)}$.
> - **Monotonia e derivata**: se $f$ è derivabile su un intervallo e $f' > 0$ allora $f$ è strettamente crescente. Se $f$ è crescente allora $f' \ge 0$ (non $>0$: $x^3$).
> - **Punti di non derivabilità**: punto angoloso (derivate laterali finite e diverse), cuspide (derivate laterali infinite di segno opposto), flesso a tangente verticale (rapporto incrementale $\to \pm\infty$ dallo stesso lato: $\sqrt[3]{x}$ in $0$).
> - **Regole**: $(fg)' = f'g + fg'$, $(f/g)' = (f'g - fg')/g^2$, $(g \circ f)' = g'(f)\, f'$.

### Domanda 8.1

Quale delle seguenti affermazioni è vera?

- a) se $f$ è continua in $x_0$ allora è derivabile in $x_0$
- b) se $f$ è derivabile in ogni punto allora $f'$ è continua
- c) se $f$ è continua in $x_0$ allora il suo grafico ha retta tangente in $x_0$
- d) se $f$ è derivabile in $x_0$ allora è continua in $x_0$

### Domanda 8.2

Il numero di punti in cui $f(x) = \vert x^2 - 1\vert$ non è derivabile è:

- a) $2$
- b) $0$
- c) $1$
- d) $3$

### Domanda 8.3

La retta tangente al grafico di $f(x) = x e^x$ nel punto di ascissa $1$ è:

- a) $y = 2e\,x - e$
- b) $y = e\,x$
- c) $y = 2e\,x + e$
- d) $y = 2e\,x - 2e$

### Domanda 8.4

Sia $f(x) = x^3 + x$, invertibile su $\mathbb{R}$. Il valore $(f^{-1})'(2)$ è:

- a) $4$
- b) $\dfrac12$
- c) $\dfrac13$
- d) $\dfrac14$

### Domanda 8.5

La funzione $f(x) = \sqrt[3]{x}$ in $x = 0$ è:

- a) derivabile con $f'(0) = 0$
- b) continua, non derivabile: il rapporto incrementale tende a $+\infty$
- c) discontinua
- d) derivabile con $f'(0) = 1$

### Domanda 8.6

Sia $f$ derivabile su un intervallo $I$. Quale affermazione è vera?

- a) se $f$ è strettamente crescente allora $f' > 0$ su $I$
- b) se $f'(x_0) > 0$ allora $f$ è crescente in un intorno di $x_0$
- c) se $f'(x_0) = 0$ allora $f$ non è monotona
- d) se $f' > 0$ su $I$ allora $f$ è strettamente crescente

### Domanda 8.7

La derivata di $f(x) = x^x$ per $x > 0$ è:

- a) $x \cdot x^{x-1}$
- b) $x^x(\log x + 1)$
- c) $x^x \log x$
- d) $x^{x} / x$

### Domanda 8.8

La derivata di $f(x) = \log(1 + \arctan x^2)$ è:

- a) $\dfrac{1}{1 + \arctan x^2}$
- b) $\dfrac{2x}{1 + x^4}$
- c) $\dfrac{2x}{(1 + x^4)(1 + \arctan x^2)}$
- d) $\dfrac{1}{(1 + x^4)(1 + \arctan x^2)}$

> [!example]- Correzione
> **8.1 · d)** La d) è la derivabilità che implica la continuità. La a) e la c) sono false per $f(x) = \vert x\vert$ in $0$: continua, senza tangente. La b) è falsa: $x^2 \sin(1/x)$ con valore $0$ in $0$ è derivabile ovunque, ma $f'$ non è continua in $0$.
>
> **8.2 · a)** Il modulo introduce un punto angoloso dove l'argomento cambia segno con derivata diversa da zero: $x^2 - 1 = 0$ per $x = \pm1$, e lì la derivata dell'argomento è $\pm 2 \ne 0$. Quindi $2$ punti. La b) dimentica i punti angolosi. La c) conta una sola radice. La d) aggiunge anche $x = 0$, dove $f(x) = 1 - x^2$ è liscia.
>
> **8.3 · a)** $f'(x) = e^x + x e^x$, quindi $f(1) = e$ e $f'(1) = 2e$. La tangente è $y = e + 2e(x - 1) = 2e\,x - e$. La b) usa $f'(1) = e$, derivando solo $x$ o solo $e^x$. La c) sbaglia il segno di $q$. La d) dimentica il termine $f(1)$.
>
> **8.4 · d)** $f(1) = 2$, quindi $f^{-1}(2) = 1$. Poi $f'(x) = 3x^2 + 1$, $f'(1) = 4$ e $(f^{-1})'(2) = 1/f'(1) = \frac14$. La a) dimentica l'inversione. La b) calcola $1/f(1)$, confondendo $f$ con $f'$. La c) deriva solo $x^3$ e trova $1/3$.
>
> **8.5 · b)** Il rapporto incrementale è $\frac{\sqrt[3]{h}}{h} = h^{-2/3} \to +\infty$: tangente verticale, non derivabile, mentre $f$ è continua. La a) e la d) danno una derivata finita che non c'è. La c) nega la continuità, che vale perché $\sqrt[3]{h} \to 0$.
>
> **8.6 · d)** La d) segue da Lagrange. La a) è falsa: $x^3$ è strettamente crescente con $f'(0) = 0$. La b) è falsa: $f(x) = \frac{x}{2} + x^2 \sin\frac1x$ (con $f(0) = 0$) ha $f'(0) = \frac12 > 0$ ma $f'$ oscilla e cambia segno in ogni intorno, quindi non è crescente vicino a $0$. La c) è falsa per $x^3$ in $0$.
>
> **8.7 · b)** Si scrive $x^x = e^{x \log x}$ e si deriva la composta: $x^x \cdot (\log x + 1)$. La a) applica la regola della potenza con esponente costante, e vale $x^x$. La c) applica la regola dell'esponenziale con base costante e perde il termine $+1$. La d) vale $x^{x-1}$, anche quella una regola per l'esponente fisso.
>
> **8.8 · c)** Tre catene: $(\log u)' = u'/u$ con $u = 1 + \arctan x^2$, poi $(\arctan v)' = v'/(1 + v^2)$ con $v = x^2$ e $v' = 2x$. Risultato $\frac{2x}{(1 + x^4)(1 + \arctan x^2)}$. La a) si ferma alla prima derivata. La b) dimentica il logaritmo. La d) dimentica la derivata di $x^2$, cioè il fattore $2x$.

## 9. Teoremi di derivabilità

> [!abstract] Enunciati da sapere
> - **Fermat**: se $f$ è definita in un intorno di $x_0$ (punto interno), $x_0$ è punto di massimo o minimo relativo e $f$ è derivabile in $x_0$, allora $f'(x_0) = 0$. Non si inverte: $f'(x_0) = 0$ non basta ($x^3$ in $0$).
> - **Rolle**: se $f$ è continua su $[a,b]$, derivabile su $(a,b)$ e $f(a) = f(b)$, allora esiste $c \in (a,b)$ con $f'(c) = 0$.
> - **Lagrange**: se $f$ è continua su $[a,b]$ e derivabile su $(a,b)$, allora esiste $c \in (a,b)$ con $f'(c) = \frac{f(b) - f(a)}{b - a}$.
> - **Cauchy**: se $f, g$ sono continue su $[a,b]$ e derivabili su $(a,b)$, allora esiste $c \in (a,b)$ con $(f(b) - f(a))\, g'(c) = (g(b) - g(a))\, f'(c)$.
> - **Conseguenza di Lagrange**: se $f' = 0$ su un **intervallo**, $f$ è costante; se $f'\ge 0$ su un intervallo, $f$ è crescente. La condizione di intervallo è essenziale.
> - **De L'Hospital**: se $f, g$ sono derivabili in un intorno di $x_0$ (escluso al più $x_0$), $g' \ne 0$, $\lim f = \lim g = 0$ oppure $\pm\infty$, e **esiste** $\lim f'/g' = L$ (anche infinito), allora $\lim f/g = L$. Se $\lim f'/g'$ non esiste non si può concludere nulla.

### Domanda 9.1

Sia $f$ derivabile in $x_0$ con $f'(x_0) = 0$. Quale affermazione è vera?

- a) se $x_0$ è un estremo relativo interno, allora $f'(x_0) = 0$
- b) $x_0$ è un punto di massimo o di minimo relativo
- c) $x_0$ è un punto di flesso
- d) $f''(x_0) \ne 0$

### Domanda 9.2

Quale delle seguenti funzioni ha un massimo assoluto in un punto $x_0$ in cui $f$ è derivabile con $f'(x_0) \ne 0$?

- a) $f(x) = -x^2$ su $\mathbb{R}$
- b) $f(x) = x$ su $[0, 1]$
- c) $f(x) = \cos x$ su $\mathbb{R}$
- d) $f(x) = -\vert x\vert$ su $\mathbb{R}$

### Domanda 9.3

Quale delle seguenti affermazioni è vera?

- a) se $f$ è continua su $[a,b]$ e $f(a) = f(b)$, esiste $c \in (a,b)$ con $f'(c) = 0$
- b) se $f$ è derivabile su $(a,b)$ e $f(a) = f(b)$, esiste $c \in (a,b)$ con $f'(c) = 0$
- c) se $f$ è derivabile su $\mathbb{R}$, esiste $c \in \mathbb{R}$ con $f'(c) = 0$
- d) se $f$ è continua su $[a,b]$, derivabile su $(a,b)$ e $f(a) = f(b)$, esiste $c \in (a,b)$ con $f'(c) = 0$

### Domanda 9.4

Sia $f$ derivabile su $\mathbb{R}$ con $f'(x) \le 3$ per ogni $x$ e $f(0) = 1$. Cosa si può concludere?

- a) $f(2) = 7$
- b) $f(2) \ge 7$
- c) $f(2) \le 3$
- d) $f(2) \le 7$

### Domanda 9.5

Sia $f$ derivabile con $f'(x) = 0$ per ogni $x \in D$. In quale dei seguenti insiemi $D$ si può concludere che $f$ è costante?

- a) $D = [0, 1]$
- b) $D = (-1, 0) \cup (0, 1)$
- c) $D = \mathbb{R} \setminus \{0\}$
- d) $D = (0, 1) \cup (2, 3)$

### Domanda 9.6

Quale delle seguenti affermazioni su De L'Hospital è vera?

- a) se $\lim f'/g'$ non esiste allora $\lim f/g$ non esiste
- b) se $\lim f/g$ esiste, allora $\lim f'/g' = \lim f/g$
- c) si può applicare anche se $f(x_0) \ne 0$ e $g(x_0) = 0$
- d) nel caso $0/0$, se $\lim f'/g'$ esiste, allora $\lim f/g$ esiste ed è uguale

### Domanda 9.7

Si applichi il teorema di Lagrange a $f(x) = x^3$ su $[0, 2]$. Il punto $c \in (0,2)$ trovato è:

- a) $\dfrac{2}{\sqrt3}$
- b) $1$
- c) $\sqrt2$
- d) $\dfrac43$

### Domanda 9.8

Quale è l'enunciato corretto del teorema di Cauchy per $f, g$ continue su $[a,b]$ e derivabili su $(a,b)$?

- a) esiste $c \in (a,b)$ con $(f(b) - f(a))\, f'(c) = (g(b) - g(a))\, g'(c)$
- b) esiste $c \in (a,b)$ con $f'(c)\, g'(c) = \frac{f(b) - f(a)}{g(b) - g(a)}$
- c) esiste $c \in (a,b)$ con $f(b)\, g'(c) = g(b)\, f'(c)$
- d) esiste $c \in (a,b)$ con $(f(b) - f(a))\, g'(c) = (g(b) - g(a))\, f'(c)$

> [!example]- Correzione
> **9.1 · a)** La a) è il teorema di Fermat letto nel verso corretto, con $f$ definita in un intorno di $x_0$. La b) è l'inversione tipica: $x^3$ ha $f'(0) = 0$ e non ha estremo in $0$. La c) è falsa per $x^2$, dove $f'(0) = 0$ e $0$ è un minimo. La d) è falsa per $x^4$, con $f'(0) = f''(0) = 0$.
>
> **9.2 · b)** Su $[0, 1]$ il massimo è in $x_0 = 1$, estremo dell'intervallo, dove $f'(1) = 1 \ne 0$: Fermat non si applica perché il punto non è interno. La a) e la c) hanno il massimo in punti interni con derivata nulla ($x = 0$, $x = 2k\pi$). La d) ha il massimo in $0$ interno, ma lì $f$ non è derivabile, quindi non vale nemmeno l'ipotesi.
>
> **9.3 · d)** La d) è Rolle con tutte le ipotesi. La a) toglie la derivabilità: $\vert x\vert$ su $[-1, 1]$ è continua con $f(-1) = f(1)$ e non ha punti a derivata nulla. La b) toglie la continuità agli estremi: $f(x) = x$ su $[0,1)$ con $f(1) = 0$ è derivabile in $(0,1)$ e $f(0) = f(1)$, ma $f' = 1$. La c) non ha l'ipotesi $f(a) = f(b)$: $e^x$ ha derivata sempre positiva.
>
> **9.4 · d)** Per Lagrange su $[0,2]$ esiste $c$ con $f(2) - f(0) = 2 f'(c) \le 6$, quindi $f(2) \le 7$: la d). La a) vale solo se $f' = 3$ ovunque, cioè $f(x) = 3x + 1$. La b) inverte la disuguaglianza. La c) scambia il limite $3$ sulla derivata con un limite sul valore di $f$.
>
> **9.5 · a)** La conseguenza di Lagrange richiede un intervallo: $[0,1]$ lo è. Negli altri tre casi $D$ è unione di intervalli disgiunti e la funzione può essere costante a tratti. Nella b) e nella c) basta $f(x) = \operatorname{sgn} x$, che ha derivata nulla e assume $\pm 1$. Nella d) basta $f = 0$ su $(0,1)$ e $f = 1$ su $(2,3)$.
>
> **9.6 · d)** La d) è l'enunciato. La a) è falsa: $\lim_{x \to +\infty} \frac{x + \sin x}{x} = 1$ ma $\frac{1 + \cos x}{1}$ non ha limite. La b) è l'inversione: nello stesso esempio $\lim f/g = 1$ e $\lim f'/g'$ non esiste. La c) manca dell'ipotesi di forma indeterminata: $\lim_{x \to 0} \frac{1 + x}{x}$ non è $0/0$ e Hôpital darebbe $1$, mentre il limite è infinito.
>
> **9.7 · a)** Il rapporto incrementale vale $\frac{8 - 0}{2 - 0} = 4$ e $f'(c) = 3c^2 = 4$ dà $c = \frac{2}{\sqrt3} \approx 1{,}15 \in (0,2)$. La b) è il punto medio, che coincide con $c$ solo per le parabole. La c) risolve $c^2 = 2$, errore sul coefficiente $3$. La d) risolve $3c = 4$, dimenticando il quadrato.
>
> **9.8 · d)** La d) è l'enunciato, la forma prodotto evita le divisioni. Per $g(x) = x$ riduce a Lagrange. Le altre tre sono manipolazioni sbagliate e falliscono su esempi semplici in $[0,1]$. Con $f(x) = x$ e $g(x) = 2x$ la a) diventa $1 = 4$, falsa. La b) moltiplica le derivate invece di confrontarle: con gli stessi $f, g$ dà $2 = \frac12$, falsa. La c) toglie $f(a)$ e $g(a)$: con $f(x) = x + 1$ e $g(x) = x$ dà $2 = 1$, falsa.

## 10. Convessità e studio di funzione

> [!abstract] Enunciati da sapere
> - **Convessa**: $f$ è convessa su un intervallo $I$ se $f(tx + (1-t)y) \le t f(x) + (1-t) f(y)$ per ogni $x, y \in I$ e $t \in [0,1]$. Il grafico sta sotto le corde, sopra le tangenti.
> - **Criteri**: se $f$ è derivabile, è convessa se e solo se $f'$ è crescente. Se è due volte derivabile, è convessa se e solo se $f'' \ge 0$. Se $f'' > 0$ allora $f'$ è strettamente crescente.
> - **Estremi**: se $f'(x_0) = 0$ e $f''(x_0) > 0$ allora $x_0$ è un minimo relativo (se $f''(x_0) < 0$, un massimo). Se $f''(x_0) = 0$ il criterio non decide. Un punto di flesso richiede che $f''$ cambi segno: $f''(x_0) = 0$ è necessaria, non sufficiente ($x^4$ in $0$).
> - **Convesse su intervalli aperti** sono continue, ma non sempre derivabili ($\vert x\vert$). La somma di convesse è convessa; la differenza e il prodotto no.
> - **Studio di funzione**: dominio, simmetrie, segno, limiti agli estremi e asintoti, derivata prima (crescenza, estremi), derivata seconda (convessità, flessi), grafico.

### Domanda 10.1

Sia $f : \mathbb{R} \to \mathbb{R}$ due volte derivabile con $f''(x) > 0$ per ogni $x$. Quale affermazione è vera?

- a) $f$ ammette minimo
- b) $f$ è limitata
- c) $f'$ è strettamente crescente
- d) $f(x) > 0$ per ogni $x$

### Domanda 10.2

Sia $f$ due volte derivabile in $x_0$. Quale affermazione è vera?

- a) se $f'(x_0) = 0$ e $f''(x_0) > 0$ allora $x_0$ è un minimo relativo
- b) se $f''(x_0) = 0$ allora $x_0$ è un flesso
- c) se $f'(x_0) = 0$ allora $x_0$ è un massimo o un minimo relativo
- d) se $f''(x_0) > 0$ allora $x_0$ è un minimo relativo

### Domanda 10.3

Quale delle seguenti affermazioni è vera?

- a) ogni funzione convessa su $\mathbb{R}$ è continua
- b) ogni funzione convessa su $\mathbb{R}$ è derivabile
- c) una funzione sia convessa sia concava è costante
- d) ogni funzione convessa su $\mathbb{R}$ è crescente

### Domanda 10.4

Sia $f(x) = x^3 - 3x^2$. Il punto di massimo relativo di $f$ è:

- a) $x = 2$
- b) $x = 0$
- c) $x = 1$
- d) non esiste

### Domanda 10.5

Il numero di punti di flesso di $f(x) = x^4 - 4x^3$ è:

- a) $0$
- b) $1$
- c) $2$
- d) $3$

### Domanda 10.6

La funzione $f(x) = x e^{-x}$ ha:

- a) asintoto orizzontale $y = 0$ per $x \to \pm\infty$
- b) asintoto obliquo $y = x$ per $x \to -\infty$
- c) asintoto orizzontale $y = 0$ solo per $x \to +\infty$
- d) asintoto verticale $x = 0$

### Domanda 10.7

Sia $f(x) = \dfrac{x}{1 + x^2}$ su $\mathbb{R}$. Quale affermazione è vera?

- a) $f$ ha massimo $1$ in $x = 1$
- b) $\sup f = \dfrac12$ non raggiunto
- c) $f$ è illimitata
- d) $f$ ha massimo $\dfrac12$ in $x = 1$

### Domanda 10.8

Siano $f, g : \mathbb{R} \to \mathbb{R}$ convesse. Quale delle seguenti funzioni è convessa?

- a) $f - g$
- b) $f + g$
- c) $f \cdot g$
- d) $f \circ g$

> [!example]- Correzione
> **10.1 · c)** $f'' > 0$ equivale a $f'$ strettamente crescente: la c). La a) è falsa per $e^x$, che ha estremo inferiore $0$ non raggiunto. La b) è falsa per $x^2$. La d) è falsa per $x^2 - 1$.
>
> **10.2 · a)** La a) è il criterio della derivata seconda. La b) è falsa per $x^4$: $f''(0) = 0$ ma $f'' \ge 0$ ovunque, nessun flesso. La c) è falsa per $x^3$ in $0$. La d) manca di $f'(x_0) = 0$: $f(x) = x + x^2$ ha $f''(0) = 2 > 0$ ma $f'(0) = 1$, non è un punto stazionario.
>
> **10.3 · a)** La a) è vera: una convessa su un intervallo aperto è continua. La b) è falsa per $\vert x\vert$. La c) è falsa: le funzioni affini $f(x) = mx + q$ sono convesse e concave e non costanti. La d) è falsa per $x^2$, decrescente su $(-\infty, 0)$.
>
> **10.4 · b)** $f'(x) = 3x^2 - 6x = 3x(x - 2)$ è positiva per $x < 0$, negativa in $(0, 2)$, positiva per $x > 2$: $x = 0$ è massimo relativo, $x = 2$ minimo relativo. La a) scambia massimo e minimo. La c) è il flesso ($f''(x) = 6x - 6$ si annulla in $1$ e cambia segno), non un punto stazionario. La d) ignora che un massimo relativo esiste anche quando $f$ è illimitata ($f \to \pm\infty$ agli estremi).
>
> **10.5 · c)** $f''(x) = 12x^2 - 24x = 12x(x - 2)$ cambia segno sia in $0$ (da positiva a negativa) sia in $2$ (da negativa a positiva): due flessi. La a) suppone che $f$ sia convessa ovunque come $x^4$, ma qui c'è un tratto concavo in $(0, 2)$. La b) trova solo uno dei due cambi di segno. La d) aggiunge $x = 3$, dove $f'$ si annulla ma $f''(3) = 36 \ne 0$: è un minimo, non un flesso.
>
> **10.6 · c)** Per $x \to +\infty$ l'esponenziale vince e $f \to 0$. Per $x \to -\infty$ si ha $f(x) \to -\infty$ e $f(x)/x = e^{-x} \to +\infty$, quindi nemmeno un asintoto obliquo. La a) estende il limite a $-\infty$. La b) non verifica $m = \lim f/x$, che è infinito. La d) è falsa perché $f$ è continua e definita in $0$.
>
> **10.7 · d)** $f'(x) = \frac{1 - x^2}{(1 + x^2)^2}$ si annulla in $\pm 1$ ed è positiva in $(-1, 1)$: $x = 1$ è un massimo, e $f(1) = \frac12$. Poiché $f \to 0$ a $\pm\infty$, quel valore è il massimo assoluto. La a) confonde il punto con il valore. La b) è falsa perché il valore $\frac12$ è assunto in $1$. La c) è falsa: poiché $1 + x^2 \ge 2\vert x\vert$ si ha $\vert f(x)\vert \le \frac12$ per ogni $x$.
>
> **10.8 · b)** La somma di convesse è convessa: la b). La a) è falsa: $x^2 - 2x^2 = -x^2$. La c) è falsa: $f(x) = x$ (affine, quindi convessa) e $g(x) = x^2$ danno $x^3$, non convessa su $\mathbb{R}$. La d) è falsa: $f(y) = e^{-y}$ e $g(x) = x^2$ danno $e^{-x^2}$, che ha una parte concava.

## Errori tipici sugli enunciati

I dieci scambi che le crocette sfruttano di più. Ognuno ha il controesempio da tenere a mente.

1. **Continua implica derivabile.** Falso: $f(x) = \vert x\vert$ è continua in $0$, il rapporto incrementale vale $\pm1$ a destra e a sinistra e non ha limite. Vale solo il verso opposto, derivabile $\Rightarrow$ continua.
2. **Derivabile ovunque implica $f'$ continua.** Falso: $f(x) = x^2 \sin\frac1x$ con $f(0) = 0$ è derivabile in $0$ con $f'(0) = 0$, ma per $x \ne 0$ la derivata contiene $-\cos\frac1x$, che oscilla e non tende a $0$.
3. **$f'(x_0) = 0$ implica estremo relativo.** Falso: $f(x) = x^3$ ha $f'(0) = 0$ ed è strettamente crescente. Fermat va letto da estremo interno a derivata nulla, mai al contrario.
4. **$f''(x_0) = 0$ implica flesso.** Falso: $f(x) = x^4$ ha $f''(0) = 0$ ma $f'' \ge 0$ ovunque, quindi nessun cambio di convessità.
5. **Strettamente crescente implica $f' > 0$.** Falso: $f(x) = x^3$ è strettamente crescente con $f'(0) = 0$. Si ha solo $f' \ge 0$. Il verso utile è $f' > 0 \Rightarrow$ strettamente crescente.
6. **$a_n > 0$ per ogni $n$ e $a_n \to L$ implicano $L > 0$.** Falso: $a_n = \frac1n$ tende a $0$. Le disuguaglianze strette passando al limite diventano larghe, e per la permanenza del segno serve $L > 0$ come ipotesi.
7. **Una sottosuccessione basta a decidere.** Falso: $a_n = (-1)^n + 1$ ha $a_{2n} = 2$ costante ma non converge. Per concludere servono sia i pari sia i dispari con lo stesso limite. Analogamente limitata non implica convergente: $(-1)^n$.
8. **Bolzano e Weierstrass senza le ipotesi.** Per gli zeri serve la continuità: $f(x) = 1/x$ su $[-1,1]$ ha $f(-1) f(1) < 0$ e nessuno zero (non è definita in $0$). Per Weierstrass servono intervallo chiuso e limitato: $1/x$ su $(0,1]$ e $\arctan x$ su $\mathbb{R}$ non hanno massimo.
9. **Hôpital si inverte.** Falso: $\lim_{x \to +\infty} \frac{x + \sin x}{x} = 1$, ma il rapporto delle derivate $1 + \cos x$ non ha limite. Se $\lim f'/g'$ non esiste, il teorema non dice niente su $\lim f/g$.
10. **$f' = 0$ implica $f$ costante su qualsiasi dominio.** Falso se il dominio non è un intervallo: $f(x) = \operatorname{sgn} x$ su $\mathbb{R} \setminus \{0\}$ ha $f' = 0$ e assume i valori $\pm1$. Lagrange richiede un intervallo.
