---
title: Funzione integrale e Teorema Fondamentale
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

Argomento di [Analisi Matematica 1](/uni/analisi-1/), capitolo 7, paragrafo 7.3, slide 25-31 di 79. Lezioni del 24-25/11 (<span class="src">slide 25-29, pagine 28-43</span>) e del 30/11 (<span class="src">slide 28-31, pagine 1-9</span>). Viene dopo [Integrale di Riemann](/uni/analisi-1/integrale-di-riemann/); la formula fondamentale del calcolo (paragrafo 7.4) è un'altra nota. Le pagine 1-5 del 30/11 ripetono le pagine 39-43 del 24-25/11, quindi la dimostrazione compare una volta sola. Sulle pagine di questa parte non ci sono segni ★ o ? di Pietro.

> [!abstract] Per l'esame
> - **Saper enunciare**: la funzione integrale $F(x) = \int_{x_0}^x f(t)\,dt$ con le sue tre osservazioni; il Teorema Fondamentale (F continua, e $F'(\bar x) = f(\bar x)$ dove $f$ è continua); l'osservazione sulle classi $C^k$.
> - **Saper fare**: scrivere $F$ per tratti quando $f$ cambia espressione (additività, estremi scambiati, segno meno); dire dove $F$ è continua e dove è derivabile; derivare $F(x)$ anche con un estremo $g(x)$ che non è $x$ (con la regola della catena, negli esercizi); calcolare limiti con una funzione integrale con De L'Hospital.
> - **Dove esce**: crocette sul Teorema Fondamentale (F continua ma non derivabile dove $f$ salta) e un esercizio con una funzione integrale nei temi; è il collegamento con il calcolo degli integrali del paragrafo 7.4.

## Lezione

### La funzione integrale (slide 26)

(<span class="src">24-25/11, slide 26</span>.)

> [!abstract] Definizione (funzione integrale)
> Sia $f : [a,b] \to \mathbb{R}$ una funzione integrabile, e sia $x_0 \in [a,b]$. La **funzione integrale** di $f$ (con punto base $x_0$) è la funzione $F : [a,b] \to \mathbb{R}$ definita da
> $$
> F(x) = \int_{x_0}^x f(t)\,dt \qquad \forall x \in [a,b].
> $$
> Osservazioni:
> - $\int_a^b f(x)\,dx$ è un *numero reale*;
> - $x \mapsto \int_{x_0}^x f(t)\,dt$ è una *funzione* (dipende dal secondo estremo di integrazione, che è la variabile indipendente);
> - $F(x_0) = 0$.

Il prof scrive a mano sotto la definizione: $t \in [x_0, x]$, cioè la variabile $t$ corre tra $x_0$ e $x$.

**Leggila così**
- $f$ integrabile: ha integrale di Riemann su $[a,b]$ (nota [Integrale di Riemann](/uni/analisi-1/integrale-di-riemann/)).
- $x_0$: il punto base, fissato una volta per tutte. Cambiarlo somma a $F$ una costante.
- $t$: la variabile che scorre sotto il segno di integrale. È muta: serve solo a dire quale funzione si integra. La $x$ sta solo nell'estremo.
- $F(x)$: l'area con segno tra il grafico di $f$ e l'asse delle ascisse, da $x_0$ fino a $x$. Se $x < x_0$ si inverte il verso e l'area cambia segno.
- $F(x_0) = 0$: l'integrale tra due estremi uguali è zero.

**Esempio** (numeri veri, non del prof). $f(t) = 2$ su $[0,5]$ e punto base $x_0 = 1$:
- $F(x) = \int_1^x 2\,dt = 2(x - 1)$, perché l'integrale di una costante $c$ è $c$ per la lunghezza dell'intervallo;
- $F(1) = 0$, $F(3) = 4$, e $F(0) = -2$, perché per $x < x_0$ l'integrale si legge con gli estremi scambiati e un segno meno.

> [!question]- Prova: con $f(t) = 3$ su $[0,4]$ e punto base $x_0 = 2$, quanto vale $F(0)$?
> $F(0) = \int_2^0 3\,dt = -\int_0^2 3\,dt = -3 \cdot 2 = -6$.

### Tre oggetti da non confondere (libro, p. 305-306)

Il libro mette in fila tre concetti che si scrivono con lo stesso simbolo $\int$ e sono cose diverse.

> [!note] I tre concetti (libro, p. 305)
> 1. L'integrale definito $\int_a^b f(x)\,dx$ è un **numero**, definito come limite di somme.
> 2. La funzione integrale $F(x) = \int_{x_0}^x f(t)\,dt$ è una **funzione**: a ogni $x$ associa il numero che si ottiene calcolando un integrale definito.
> 3. L'integrale indefinito $\int f(x)\,dx$ è un **insieme di funzioni**: tutte le primitive di $f$, cioè le funzioni $G$ con $G'(x) = f(x)$ per ogni $x$ (nota [Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/)).

**Leggila così**
- Il numero (1) ha due estremi fissi; la funzione (2) ha un estremo fisso $x_0$ e uno mobile $x$; l'insieme (3) non ha estremi.
- Il libro motiva la funzione integrale con tre applicazioni: in meccanica lo spazio percorso fino all'istante $t$ è la funzione integrale della velocità, $s(t) = \int_{t_0}^t v(\tau)\,d\tau$; in probabilità la funzione degli errori è la funzione integrale di una gaussiana; in ottica le funzioni di Fresnel $C(x) = c_1\int_0^x\cos(t^2)\,dt$ e $S(x) = c_2\int_0^x\sin(t^2)\,dt$ ($c_1, c_2$ costanti di normalizzazione) descrivono l'interferenza della luce.
- Le funzioni di Fresnel non si scrivono con le funzioni elementari, ma sono ben definite e, per il teorema che segue, derivabili.

**Esempio** (numeri veri, non del libro). Una particella ha velocità $v(\tau) = 6\tau$ metri al secondo e parte da $t_0 = 0$:
- lo spazio percorso è $s(t) = \int_0^t 6\tau\,d\tau = 3t^2$ metri;
- $s'(t) = 6t = v(t)$: la velocità è la derivata dello spazio, che è il Teorema Fondamentale visto da fisico.

> [!question]- Prova: $\int_0^1 x\,dx$, $\int_0^x t\,dt$ e $\int x\,dx$ sono un numero, una funzione o un insieme?
> Il primo è un numero ($\frac12$), il secondo una funzione ($\frac{x^2}{2}$), il terzo l'insieme $\{\frac{x^2}{2} + c : c \in \mathbb{R}\}$.

### Lemma: cambiare $f$ in un punto non cambia l'integrale (pagine 30-34)

(<span class="src">24-25/11, pagine 30-34</span>, scritto a mano dal prof tra la slide 26 e la 27.)

> [!abstract] Lemma
> Sia $f : [a,b] \to \mathbb{R}$ integrabile. Sia $x_0 \in [a,b]$ e sia $p \in \mathbb{R}$. Definiamo la funzione $g : [a,b] \to \mathbb{R}$ tale che
> $$
> g(x) = \begin{cases} f(x) & x \neq x_0 \\ p & x = x_0 \end{cases}
> $$
> Allora $g$ è integrabile su $[a,b]$ e
> $$
> \int_a^b g(x)\,dx = \int_a^b f(x)\,dx.
> $$

**Leggila così**
- $g$: la stessa funzione $f$, tranne che in un solo punto $x_0$, dove si mette un valore $p$ qualsiasi.
- La tesi: un punto solo non pesa. Cambiare il valore in $x_0$ non fa perdere l'integrabilità e non cambia il numero. L'area sotto il grafico non vede un segmento di larghezza zero.

**Esempio** (numeri veri, non del prof). $f(x) = 2$ su $[0,4]$ e $x_0 = 1$, $p = 7$:
- $g$ vale $2$ ovunque tranne in $1$, dove vale $7$;
- per il lemma $g$ è integrabile e $\int_0^4 g = \int_0^4 2\,dx = 2 \cdot 4 = 8$.

> [!question]- Prova: se $f(x) = 5$ su $[0,3]$ e si cambia il valore in $x = 3$ in $-100$, quanto vale l'integrale?
> Ancora $15$: $x_0 = 3$ è un estremo, ma il lemma vale per ogni $x_0 \in [a,b]$. La dimostrazione scritta dal prof usa $x_0$ interno ad $(a,b)$; se $x_0$ è un estremo basta la suddivisione $\{a,\ a + \frac1q,\ b\}$ (per $x_0 = a$) o $\{a,\ b - \frac1q,\ b\}$ (per $x_0 = b$), con lo stesso conto: $s^+ = (f(x_0) - p)\cdot\frac1q$ e $s^- = 0$.

> [!note]- Dimostrazione (prof, pagine 31-34)
> Si pone $h(x) = f(x) - g(x)$. Allora $h(x) = 0$ per $x \neq x_0$ e $h(x_0) = f(x_0) - p$.
>
> Caso $f(x_0) > p$. Sia $\mathcal{D} = \{y_0, \dots, y_N\}$ una suddivisione di $[a,b]$.
> - Ogni intervallo $[y_{i-1}, y_i]$ contiene punti dove $h = 0$, quindi $m_i = 0$ per ogni $i$ e $s^-(\mathcal{D}, h) = 0$ (annotazione del prof: «perché tutti gli $m_i$ sono 0»).
> - Se $x_0 \neq y_i$ per ogni $i$, solo l'intervallo $[y_k, y_{k+1}]$ che contiene $x_0$ ha $M_k = f(x_0) - p$, gli altri hanno $M_i = 0$. Quindi $s^+(\mathcal{D}, h) = (f(x_0) - p)(y_{k+1} - y_k)$.
> - Per $q \in \mathbb{N}$ grande si prende $\widetilde{\mathcal{D}}_q = \{a,\ x_0 - \frac1q,\ x_0 + \frac1q,\ b\}$. Allora $s^-(\widetilde{\mathcal{D}}_q, h) = 0$ e $s^+(\widetilde{\mathcal{D}}_q, h) = (f(x_0) - p)\cdot\frac2q$.
> - $\inf_{q} (f(x_0) - p)\frac2q = 0$, e poiché $\inf_{\mathcal{D}} s^+(\mathcal{D}, h) \le \inf_q s^+(\widetilde{\mathcal{D}}_q, h)$ si ha $\inf_{\mathcal{D}} s^+(\mathcal{D}, h) = 0$.
> - Allora $\sup_{\mathcal{D}} s^-(\mathcal{D}, h) = \inf_{\mathcal{D}} s^+(\mathcal{D}, h) = 0$, cioè $h$ è integrabile e $\int_a^b h\,dx = 0$.
>
> Nota 1 del prof: se $f(x_0) < p$ si procede allo stesso modo, ma i ruoli di $s^+$ e $s^-$ si scambiano.
> Nota 2 del prof: se si prende una suddivisione che contiene $x_0$ tra gli estremi, la dimostrazione è praticamente uguale.
>
> Il prof si ferma qui. Manca l'ultimo passo, aggiunto: $g = f - h$, quindi per linearità $g$ è integrabile e $\int_a^b g = \int_a^b f - \int_a^b h = \int_a^b f$.
> Correzione di scrittura: sulle pagine 32-33 il prof scrive $s^\pm(\mathcal{D}, f)$ dove intende $s^\pm(\mathcal{D}, h)$. Le $\widetilde{\mathcal{D}}_q$ richiedono $x_0$ interno ad $(a,b)$ e $q$ abbastanza grande da avere $x_0 \pm \frac1q \in [a,b]$.

### Esempio: la funzione integrale di una funzione a scalini (slide 27)

(<span class="src">24-25/11, slide 27, pagine 35-38</span>.)

> [!abstract] Esempio (slide 27)
> $$
> f(x) = \begin{cases} -1 & x \in [0,1] \\ 3 & x \in (1,3] \end{cases}
> $$
> Calcoliamo la funzione integrale di $f$ con punto base $x_0 = 2$.

Il prof annota che $f$ è integrabile per il criterio 3 dei criteri di integrabilità (due funzioni integrabili incollate in un punto: una funzione limitata con un salto è integrabile).

**Leggila così**
- Il punto base è $x_0 = 2$, quindi $F(x) = \int_2^x f(t)\,dt$ per ogni $x \in [0,3]$.
- $f$ cambia espressione in $x = 1$, quindi $F$ si scrive con due formule, una per $x \geq 1$ e una per $x \leq 1$. Per i $x$ minori di $1$ bisogna spezzare l'integrale nel punto $1$.
- Il prof richiama tre fatti: l'integrale di una costante $c$ è $c(b - a)$; l'additività $\int_a^b = \int_a^d + \int_d^b$ per $d \in (a,b)$; e $\int_a^b = -\int_b^a$.

**Esempio del prof.** Tre casi:
- $x \in [2,3]$: $F(x) = \int_2^x 3\,dt = 3(x - 2)$.
- $x \in (1,2]$: $F(x) = \int_2^x 3\,dt = -\int_x^2 3\,dt = -3(2 - x) = 3(x - 2)$.
- In $x = 1$ il lemma precedente permette di dire che $F(1) = \int_2^1 3\,dt = -3$, anche se $f(1) = -1$.
- $x \in [0,1]$: per additività $F(x) = \int_2^1 f(t)\,dt + \int_1^x f(t)\,dt = -3 + \int_1^x (-1)\,dt$. Il primo pezzo è $F(1) = -3$.
- Il secondo vale $-1\cdot(x - 1)$, quindi $F(x) = -3 - (x - 1) = -2 - x$.
- Risultato: $F(x) = -2 - x$ per $x \in [0,1]$ e $F(x) = 3(x - 2)$ per $x \in [1,3]$. Il prof cerchia gli estremi $1$ in entrambe le righe: «perché $F$ risulta continua», cioè le due formule danno lo stesso valore, $-3$.
- Grafico (a mano, pagina 38): spezzata che parte da $(0,-2)$, scende a $(1,-3)$, poi sale passando per $(2,0)$ fino a $(3,3)$. In $x = 1$ ha uno spigolo.

> [!question]- Prova: stessa $f$, ma punto base $x_0 = 0$. Quanto vale $F(1)$ e quanto $F(3)$?
> $F(1) = \int_0^1 (-1)\,dt = -1$. $F(3) = F(1) + \int_1^3 3\,dt = -1 + 6 = 5$.

### Teorema Fondamentale del Calcolo Integrale, enunciato (slide 28)

(<span class="src">24-25/11, slide 28, pagina 39</span>; stessa slide in <span class="src">30/11, pagina 1</span>.)

> [!abstract] Teorema Fondamentale del Calcolo Integrale
> Sia $f : [a,b] \to \mathbb{R}$ una funzione integrabile (a mano il prof aggiunge: «e limitata») e sia $x_0 \in [a,b]$. Sia poi $F(x) = \int_{x_0}^x f(t)\,dt$ la funzione integrale di $f$. Allora:
> 1. $F$ è **continua** in $[a,b]$;
> 2. se $f$ è continua in un punto $\bar x \in (a,b)$, allora $F$ è **derivabile** in $\bar x$ e
> $$
> F'(\bar x) = f(\bar x).
> $$
>
> In particolare, dal teorema segue che se $f : [a,b] \to \mathbb{R}$ è continua in $[a,b]$, allora $F$ è derivabile in $[a,b]$ e
> $$
> F'(x) = f(x) \qquad \forall x \in [a,b].
> $$

**Leggila così**
- «Integrabile e limitata»: $f$ ha integrale di Riemann e non è illimitata. Chi è integrabile secondo Riemann è già limitato per definizione (slide 14), quindi l'aggiunta del prof serve a ricordare che la dimostrazione userà un $M$ con $\lvert f \rvert \le M$.
- Punto 1: l'integrale come funzione dell'estremo non fa salti, qualunque sia $f$. Anche se $f$ ha un salto, $F$ no.
- Punto 2: dove $f$ è continua, la pendenza di $F$ è proprio il valore di $f$. Derivare una funzione integrale annulla l'integrale.
- «In particolare»: se $f$ è continua ovunque, $F' = f$ in tutto l'intervallo (agli estremi $a$ e $b$ la derivata è da intendere unilaterale).
- Il punto 2 è locale: non dice nulla nei punti dove $f$ salta.

**Esempio** (numeri veri). $f(t) = e^{t^2}$ è continua su $[0,3]$ e $F(x) = \int_1^x e^{t^2}\,dt$:
- per il punto 2 (nella forma «in particolare»), $F'(x) = e^{x^2}$ per ogni $x \in [0,3]$;
- quindi $F'(2) = e^4$, senza calcolare nessun integrale.

> [!question]- Prova: $F(x) = \int_0^x \cos(t^2)\,dt$. Quanto vale $F'(\sqrt\pi)$?
> $\cos(t^2)$ è continua, quindi $F'(x) = \cos(x^2)$ e $F'(\sqrt\pi) = \cos\pi = -1$.

### Il teorema nel libro: il «secondo teorema fondamentale» (libro, p. 267, 307-309)

Il libro usa nomi diversi dal prof, e conviene saperli perché le crocette e altri testi li mescolano.

> [!note] Due teoremi, due nomi
> - «Teorema fondamentale del calcolo integrale» (Teor. 6.6, libro p. 267): per $f$ continua e $G$ primitiva, $\int_a^b f(x)\,dx = G(b) - G(a)$. È la **formula fondamentale** del prof ([Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/), slide 37).
> - «Secondo teorema fondamentale del calcolo integrale» (Teor. 6.10, libro p. 307): quello di questa nota, su $F(x) = \int_{x_0}^x f(t)\,dt$. Il prof lo chiama Teorema Fondamentale.

**Enunciato del libro.** $f : [a,b] \to \mathbb{R}$ integrabile, $x_0 \in [a,b]$. (1) $F$ è continua in $[a,b]$. (2) Se inoltre $f$ è **continua in $[a,b]$**, allora $F$ è derivabile in $[a,b]$ e $F'(x) = f(x)$ per ogni $x \in [a,b]$.

**Confronto col prof**
- Il punto 1 è identico.
- Il punto 2 del libro è il caso «in particolare» del prof: ipotesi su tutto l'intervallo. La versione del prof, con $f$ continua solo nel punto $\bar x$, è più forte; il libro la dà solo come raffinamento senza dimostrazione (p. 309, sezione più sotto).
- Il libro dimostra il punto 2 col teorema della media (Teor. 6.5, p. 265), che richiede $f$ continua su tutto $[\bar x, \bar x + h]$. È la dimostrazione del prof: per il libro è corretta, perché la sua ipotesi è globale; per l'enunciato puntuale del prof serve l'argomento con $\varepsilon$ del riquadro di avvertenza più sotto. Nessun conflitto sui risultati.
- Il libro enuncia il teorema anche per $f$ integrabile in senso generalizzato (p. 296, non ancora nel corso): qui $f$ è limitata.

**Attenzione al nome** (libro, p. 267). Dire che «integrazione e derivazione sono operazioni inverse» non va equivocato: l'integrale è definito come limite di somme, il rapporto incrementale non c'entra. Il teorema le lega solo perché calcolare un integrale diventa cercare una primitiva.

> [!question]- Prova: per il libro, che ipotesi su $f$ servono per avere $F'(x) = f(x)$ in ogni punto di $[a,b]$?
> $f$ continua in tutto $[a,b]$ (e integrabile, che per le continue è automatico). Per il prof basta la continuità nel punto $\bar x$ per avere $F'(\bar x) = f(\bar x)$.

### Dimostrazione della parte 1: $F$ è continua (slide 29)

(<span class="src">24-25/11, pagine 40-43</span>; stesse pagine in <span class="src">30/11, pagine 2-5</span>.)

**Leggila così**
- Si fissa un punto $\bar x \in [a,b]$ e si mostra che $F$ è continua lì; siccome $\bar x$ è qualunque, $F$ è continua su tutto $[a,b]$.
- Il trucco è scrivere $F(x) = F(\bar x) + \int_{\bar x}^x f$ (additività). La distanza $\lvert F(x) - F(\bar x) \rvert$ diventa il valore assoluto di un integrale su un intervallo corto.
- Il valore assoluto dell'integrale si stima con $M$ per la lunghezza dell'intervallo: se l'intervallo è piccolo, la stima è piccola.

**Esempio** (con la $f$ della slide 27, $\lvert f \rvert \le M = 3$, $\bar x = 1$). Si vuole $\lvert F(x) - F(1) \rvert < 0{,}3$:
- $\delta = \frac{\varepsilon}{2M} = \frac{0{,}3}{6} = 0{,}05$; per $\lvert x - 1 \rvert < 0{,}05$ si ha $\lvert F(x) - F(1) \rvert \le 3 \cdot 0{,}05 = 0{,}15 < 0{,}3$.
- Controllo numerico con $F$ trovata sopra: $F(1{,}05) = 3(1{,}05 - 2) = -2{,}85$, e $\lvert -2{,}85 - (-3) \rvert = 0{,}15$.

> [!question]- Prova: dove la dimostrazione usa che $f$ è limitata?
> Nel passo $\int_{\bar x}^x \lvert f \rvert \le \int_{\bar x}^x M\,dt = M(x - \bar x)$: serve un $M > 0$ con $\lvert f(t) \rvert \le M$ per ogni $t$.

> [!note]- Dimostrazione (prof, pagine 40-43)
> **Passo 1.** Sia $\bar x \in [a,b]$. Per ogni $x \in [a,b]$, per additività,
> $$
> F(x) = \int_{x_0}^x f(t)\,dt = \int_{x_0}^{\bar x} f(t)\,dt + \int_{\bar x}^x f(t)\,dt = F(\bar x) + \int_{\bar x}^x f(t)\,dt.
> $$
> (il prof sottolinea che il primo pezzo è $F(\bar x)$ «per definizione»). Serve dimostrare, con le definizioni:
> - $F$ continua in $\bar x$ $\iff$ $\lim_{x \to \bar x} F(x) = F(\bar x)$ (definizione di continuità);
> - $\iff$ $\forall \varepsilon > 0\ \exists \delta > 0 : 0 < \lvert x - \bar x \rvert < \delta \Rightarrow \lvert F(x) - F(\bar x) \rvert < \varepsilon$ (definizione di limite);
> - $\iff$ la stessa cosa con $\left\lvert \int_{\bar x}^x f(t)\,dt \right\rvert < \varepsilon$, per il passo precedente.
>
> **Passo 2, caso $x > \bar x$.** Per la proprietà 5 dell'integrale, $\left\lvert \int_{\bar x}^x f \right\rvert \le \int_{\bar x}^x \lvert f \rvert$. Per ipotesi $f$ è limitata: $\exists M > 0$ con $\lvert f(t) \rvert \le M$ per ogni $t \in [a,b]$. Per la proprietà 4 (monotonia), $\int_{\bar x}^x \lvert f \rvert \le \int_{\bar x}^x M\,dt = M(x - \bar x)$. Quindi per ogni $x > \bar x$:
> $$
> 0 \le \left\lvert \int_{\bar x}^x f(t)\,dt \right\rvert \le M(x - \bar x).
> $$
> Se $\delta \le \frac{\varepsilon}{M}$ e $0 < x - \bar x < \delta$, allora $\left\lvert \int_{\bar x}^x f \right\rvert \le M\delta \le \varepsilon$.
>
> **Caso $x < \bar x$.** $\int_{\bar x}^x f = -\int_x^{\bar x} f$, quindi $\left\lvert \int_{\bar x}^x f \right\rvert = \left\lvert \int_x^{\bar x} f \right\rvert \le \int_x^{\bar x} \lvert f \rvert \le M(\bar x - x)$ (proprietà 5 e 4), e con la stessa scelta $\delta \le \frac{\varepsilon}{M}$ si ottiene di nuovo $\le M\delta \le \varepsilon$.
>
> **Conclusione.** Scegliendo $\delta \le \frac{\varepsilon}{M}$ vale, per ogni $x$ con $0 < \lvert x - \bar x \rvert < \delta$, $\lvert F(x) - F(\bar x) \rvert \le \varepsilon$. Il prof scrive $\delta = \frac{\varepsilon}{2M}$ (annotazione: «è un modo diverso di dire $\delta < \frac{\varepsilon}{M}$»), che dà il $<\varepsilon$ stretto. Quindi $\lim_{x \to \bar x} F(x) = F(\bar x)$: $F$ è continua in $\bar x$. Per l'arbitrarietà di $\bar x \in [a,b]$, $F$ è continua in tutto l'intervallo.

### La stima della parte 1: $F$ è lipschitziana (libro, p. 307)

Nella dimostrazione della parte 1 il libro scrive la costante $k$ al posto di $M$ e si ferma alla stima, senza passare agli $\varepsilon$. Quella stima dice di più della continuità.

> [!note] Osservazione (libro, p. 307)
> Sia $f$ integrabile su $[a,b]$ con $\lvert f(t) \rvert \le k$ per ogni $t$. Allora per ogni $x$ e ogni $x + h$ in $[a,b]$
> $$
> \lvert F(x + h) - F(x) \rvert \le k\,\lvert h \rvert.
> $$

**Leggila così**
- $k$: un numero che maggiora $\lvert f \rvert$; esiste perché $f$ è limitata.
- La disuguaglianza è la riga $\left\lvert \int_x^{x+h} f \right\rvert \le \int \lvert f \rvert \le k\lvert h \rvert$ della dimostrazione (proprietà 5 e 4), con il valore assoluto di $h$ per coprire anche $h < 0$.
- Una funzione che soddisfa questa stima si dice **lipschitziana** di costante $k$: ogni secante del grafico ha pendenza in valore assoluto al più $k$. Per fare $\lvert F(x + h) - F(x) \rvert < \varepsilon$ basta $\lvert h \rvert < \frac{\varepsilon}{k}$, lo stesso per ogni $x$.

**Esempio** (con la $F$ della slide 27, dove $\lvert f \rvert \le 3$). $F(x) = -2 - x$ su $[0,1]$ e $F(x) = 3(x - 2)$ su $[1,3]$:
- $F(0{,}5) = -2{,}5$ e $F(2{,}5) = 1{,}5$, quindi la secante ha pendenza $\frac{1{,}5 - (-2{,}5)}{2} = 2$, in valore assoluto minore di $3$;
- le pendenze delle due semirette sono $-1$ e $3$, mai oltre $k = 3$.

> [!question]- Prova: se $\lvert f \rvert \le 2$ su $[0,5]$, quanto può variare al massimo $F$ tra $x = 1$ e $x = 5$?
> $\lvert F(5) - F(1) \rvert \le 2 \cdot 4 = 8$. Il valore $8$ si raggiunge con $f \equiv 2$.

### Dimostrazione della parte 2: $F'(\bar x) = f(\bar x)$ (slide 29)

(<span class="src">30/11, pagine 6-7</span>.)

**Leggila così**
- Si deve far vedere che il rapporto incrementale $\frac{F(\bar x + h) - F(\bar x)}{h}$ tende a $f(\bar x)$ per $h \to 0$.
- Per additività il numeratore è un integrale su un intervallo corto di larghezza $h$: $\int_{\bar x}^{\bar x + h} f(t)\,dt$.
- Dividere per $h$ dà il valor medio di $f$ sull'intervallo. Se $f$ è continua in $\bar x$, il valor medio su un intervallino intorno a $\bar x$ si avvicina a $f(\bar x)$.

**Esempio** (numeri veri). $f(t) = t$, $\bar x = 1$, $h > 0$:
- $F(1 + h) - F(1) = \int_1^{1+h} t\,dt$ è l'area di un trapezio di altezza $h$ e basi $1$ e $1 + h$, cioè $\frac{h(2 + h)}{2}$;
- il rapporto incrementale è $\frac{1}{h}\cdot\frac{h(2 + h)}{2} = 1 + \frac h2$, che tende a $1 = f(1)$ per $h \to 0^+$.

> [!question]- Prova: nell'esempio della slide 27, $F$ è derivabile in $x = 1$?
> No. $f$ non è continua in $1$ (salta da $-1$ a $3$), quindi il punto 2 non si applica. Infatti il rapporto incrementale a sinistra tende a $-1$ e a destra a $3$: $F$ ha uno spigolo in $1$, con tangenti di pendenza $-1$ e $3$.

> [!note]- Dimostrazione (prof, pagine 6-7)
> Si deve dimostrare che $\lim_{h \to 0}\frac{F(\bar x + h) - F(\bar x)}{h} = f(\bar x)$.
>
> Per $\lvert h \rvert$ sufficientemente piccolo, per additività dell'integrale:
> $$
> F(\bar x + h) - F(\bar x) = \int_{x_0}^{\bar x + h} f(t)\,dt - \int_{x_0}^{\bar x} f(t)\,dt = \int_{\bar x}^{\bar x + h} f(t)\,dt.
> $$
> Sia $h > 0$. Il prof invoca il teorema della media: esiste $x_h \in [\bar x, \bar x + h]$ tale che $\frac1h \int_{\bar x}^{\bar x + h} f(t)\,dt = f(x_h)$, cioè $\frac{F(\bar x + h) - F(\bar x)}{h} = f(x_h)$. Poi:
> - $\bar x \le x_h \le \bar x + h$, quindi $x_h \to \bar x$ per $h \to 0^+$ (confronto);
> - $\lim_{x_h \to \bar x} f(x_h) = f(\bar x)$ perché $f$ è continua.
>
> Quindi $\lim_{h \to 0^+}\frac{F(\bar x + h) - F(\bar x)}{h} = f(\bar x)$. Per $h < 0$ un ragionamento analogo dà lo stesso limite da sinistra. Quindi $F$ è derivabile in $\bar x$ e $F'(\bar x) = f(\bar x)$.

> [!warning] Errore nella dimostrazione del prof, corretto qui
> Il teorema della media (slide 24; libro, Teor. 6.5, p. 265) vale per $f$ **continua su tutto** $[\bar x, \bar x + h]$. L'ipotesi del punto 2, come la scrive la slide 28, è più debole: $f$ è continua solo nel punto $\bar x$, e può essere discontinua in ogni altro punto dell'intervallo. La dimostrazione del prof vale tale e quale nel caso «in particolare», con $f$ continua su $[a,b]$: è l'enunciato del libro (Teor. 6.10, p. 307), che dimostra proprio così (p. 308).
>
> Per il caso generale basta non usare il teorema della media. Per additività e linearità
> $$
> \frac{F(\bar x + h) - F(\bar x)}{h} - f(\bar x) = \frac1h\int_{\bar x}^{\bar x + h}\big(f(t) - f(\bar x)\big)\,dt.
> $$
> Fissato $\varepsilon > 0$, per la continuità di $f$ in $\bar x$ esiste $\delta > 0$ con $\lvert f(t) - f(\bar x) \rvert < \varepsilon$ per $\lvert t - \bar x \rvert < \delta$. Per $0 < h < \delta$, con le proprietà 5 e 4:
> $$
> \left\lvert \frac1h\int_{\bar x}^{\bar x + h}\big(f(t) - f(\bar x)\big)\,dt \right\rvert \le \frac1h\int_{\bar x}^{\bar x + h}\varepsilon\,dt = \varepsilon.
> $$
> Per $h < 0$ si ragiona allo stesso modo con $\lvert h \rvert$. Quindi il limite del rapporto incrementale è $f(\bar x)$.

### Valor medio e funzione integrale (libro, p. 266, 313)

Nella dimostrazione della parte 2 compare $\frac1h\int_{\bar x}^{\bar x + h} f(t)\,dt$: è un valor medio. Il libro lo definisce a p. 266, prima della formula fondamentale.

> [!note] Valor medio e valore efficace (libro, p. 266)
> Sia $f$ integrabile su $[a,b]$. Il **valor medio** di $f$ su $[a,b]$ è
> $$
> f_M = \frac{1}{b - a}\int_a^b f(x)\,dx,
> $$
> il **valore efficace** è
> $$
> f_E = \left(\frac{1}{b - a}\int_a^b [f(x)]^2\,dx\right)^{1/2}.
> $$

**Leggila così**
- $f_M$: l'altezza del rettangolo di base $b - a$ che ha la stessa area con segno del grafico. Generalizza la media aritmetica: con una somma di Cauchy-Riemann di $n$ addendi, $f_M = \lim_{n \to +\infty}\frac1n\sum_{j=1}^n f(\xi_j)$, la media aritmetica di $n$ valori di $f$ ($\xi_j$ è un punto del $j$-esimo intervallino).
- $f_E$: la radice quadrata del valor medio di $f^2$. Serve dove interessa l'energia e il segno non conta, per esempio nei circuiti elettrici.
- Il legame con $F$: $\frac{F(\bar x + h) - F(\bar x)}{h}$ è il valor medio di $f$ su $[\bar x, \bar x + h]$. La parte 2 dice che questo valor medio tende a $f(\bar x)$ quando l'intervallo si stringe; il libro (p. 313) lo scrive come $\lim_{\varepsilon \to 0}\frac1\varepsilon\int_{x-\varepsilon}^x f(t)\,dt = f(x)$ per $f$ continua.

**Esempio del libro** (p. 266, con $I_0$ al posto di $I$). Corrente $I(t) = I_0\sin\omega t$ di periodo $T = \frac{2\pi}{\omega}$:
- $f_E^2 = \frac1T\int_0^T I_0^2\sin^2\omega t\,dt$ e $\sin^2 x = \frac{1 - \cos 2x}{2}$, quindi $f_E^2 = \frac{I_0^2}{T}\int_0^T\left(\frac12 - \frac12\cos 2\omega t\right)dt$;
- $\int_0^T\cos 2\omega t\,dt = 0$, perché su due periodi interi le aree sopra e sotto l'asse si compensano (libro, p. 266, per simmetria);
- resta $f_E^2 = \frac{I_0^2}{T}\cdot\frac T2 = \frac{I_0^2}{2}$, cioè $f_E = \frac{I_0}{\sqrt2}$, mentre $f_M = 0$. Con $I_0 = 10$ ampere, $f_E \approx 7{,}07$ ampere.

> [!question]- Prova: valor medio e valore efficace di $f(x) = x$ su $[0,2]$?
> $f_M = \frac12\int_0^2 x\,dx = \frac12\cdot 2 = 1$. $f_E = \sqrt{\frac12\int_0^2 x^2\,dx} = \sqrt{\frac12\cdot\frac83} = \frac{2}{\sqrt3} \approx 1{,}155$.

### Osservazione: la regolarità di $F$ (slide 30)

(<span class="src">30/11, slide 30, pagina 8</span>.)

> [!abstract] Osservazione
> - Se $f$ è continua in $[a,b]$, segue che $F \in C^1([a,b])$. Infatti $F$ è derivabile e $F' = f$, quindi $F'$ è continua.
> - Se $f \in C^1([a,b])$, allora $F \in C^2([a,b])$.
> - Se $f \in C^k([a,b])$, allora $F \in C^{k+1}([a,b])$.

**Leggila così**
- $C^k([a,b])$: funzioni derivabili $k$ volte con derivata $k$-esima continua (nota [Convessità](/uni/analisi-1/convessita/)).
- $F' = f$: derivare $F$ restituisce $f$, che è continua per ipotesi. Quindi $F$ ha derivata continua, cioè $F \in C^1$.
- Il passo successivo: se $f$ ha una derivata continua, $F'' = f'$ è continua, e $F \in C^2$. Ogni derivata di $f$ è la derivata di ordine successivo di $F$, e in più $F$ ha già una derivata ($F' = f$): $F$ ha un ordine di regolarità in più di $f$. Il libro (p. 308) lo scrive proprio così: «la funzione integrale ha sempre un grado di regolarità in più rispetto alla funzione integranda».

**Esempio** (numeri veri). $f(t) = \lvert t \rvert$ su $[-1,1]$ è continua ma non derivabile in $0$:
- quindi $F \in C^1([-1,1])$ con $F' = \lvert t \rvert$;
- ma $F'' = f'$ non esiste in $0$, quindi $F \notin C^2$: $f \in C^0$ e $F \in C^1$ e non di più.

> [!question]- Prova: $f \in C^3([a,b])$. Di che classe è $F$?
> $F \in C^4([a,b])$: da $f \in C^k$ segue $F \in C^{k+1}$.

### Conseguenza: una funzione continua ha sempre una primitiva (libro, p. 267-268, 308)

Il libro ricava dal teorema una terza conseguenza (p. 308), oltre alle due della slide 30, e la lega a ciò che dice a p. 267 sulle primitive.

> [!note] Conseguenza (libro, p. 308)
> Se $f$ è continua su un intervallo $I$, allora $f$ ha in $I$ una primitiva: la sua funzione integrale $F$. Tutte le primitive sono $F + c$, quindi
> $$
> \int f(x)\,dx = \int_{x_0}^x f(t)\,dt + c, \qquad c \in \mathbb{R}.
> $$

**Leggila così**
- Per il teorema $F' = f$ in ogni punto di $I$, e questa è proprio la definizione di primitiva. Che le altre siano $F + c$ viene dal fatto che due primitive differiscono per una costante (nota [Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/)).
- Il contrario vale in una direzione sola, e il libro (p. 267) lo dice senza dimostrarlo: una funzione con un punto di discontinuità a salto in $[a,b]$ **non** ha primitiva. È per questo che nelle slide 27 e 31 la funzione integrale $F$ non è una primitiva di $f$: in $x = 1$ e in $x = 0$ non vale $F' = f$, e nessun'altra funzione la sostituisce.
- Esistere non vuol dire poterla scrivere (libro, p. 268): per molte $f$ continue la primitiva non è una composizione di funzioni elementari, e il libro cita come caso tipico $e^{-t^2/2}$.

**Esempio** (numeri veri). $f(t) = e^{-t^2}$ è continua su $\mathbb{R}$:
- ha una primitiva, per esempio $F(x) = \int_0^x e^{-t^2}\,dt$, con $F'(x) = e^{-x^2}$ per il teorema;
- non esiste però una formula con funzioni elementari per $F$: per calcolare $F(1)$ si usano metodi numerici ($F(1) \approx 0{,}7468$).

> [!question]- Prova: $f(t) = \operatorname{sgn}(t)$ su $[-1,1]$ ha una primitiva?
> No: ha un salto in $0$. La sua funzione integrale è $\lvert x \rvert$ (con punto base $0$), che non è derivabile in $0$, quindi non è una primitiva su tutto $[-1,1]$.

### Derivare una funzione integrale con estremi variabili (deduzione, non nel libro)

Né le slide né il libro scrivono questa regola, ma negli esercizi serve di continuo: la si ricava dal teorema e dalla regola della catena.

> [!note] Regola (dedotta dal teorema)
> Sia $f$ continua su un intervallo $I$, e siano $a(x)$, $b(x)$ funzioni derivabili a valori in $I$. Allora $G(x) = \int_{a(x)}^{b(x)} f(t)\,dt$ è derivabile e
> $$
> G'(x) = f(b(x))\,b'(x) - f(a(x))\,a'(x).
> $$

**Leggila così**
- Si valuta l'integranda negli estremi, $f(b(x))$ e $f(a(x))$, non in $x$.
- Ogni valore si moltiplica per la derivata del proprio estremo: è il fattore della regola della catena che di solito si dimentica.
- L'estremo superiore entra col segno più, quello inferiore col segno meno.

**Esempio.** $G(x) = \int_x^{x^2}\ln(1 + t^2)\,dt$, con $a(x) = x$ e $b(x) = x^2$:
- $f(b(x)) = \ln(1 + x^4)$ e $b'(x) = 2x$; $f(a(x)) = \ln(1 + x^2)$ e $a'(x) = 1$;
- $G'(x) = 2x\ln(1 + x^4) - \ln(1 + x^2)$, e $G'(1) = 2\ln 2 - \ln 2 = \ln 2$.

> [!note]- Dimostrazione
> Sia $x_1 \in I$ un punto fisso e $H(u) = \int_{x_1}^u f(t)\,dt$ per $u \in I$. Per il teorema, $f$ è continua e quindi $H'(u) = f(u)$.
> Per additività $\int_{a(x)}^{b(x)} f(t)\,dt = \int_{x_1}^{b(x)} f(t)\,dt - \int_{x_1}^{a(x)} f(t)\,dt = H(b(x)) - H(a(x))$.
> Per la regola della catena (nota [Regole di derivazione](/uni/analisi-1/regole-di-derivazione/)), $\frac{d}{dx}H(b(x)) = H'(b(x))\,b'(x) = f(b(x))\,b'(x)$, e lo stesso con $a$. Sottraendo si ha la tesi.

> [!question]- Prova: $G(x) = \int_0^{x^2}\sqrt{1 + t^2}\,dt$. Quanto vale $G'(x)$?
> Qui $a(x) = 0$ ha derivata $0$, quindi $G'(x) = \sqrt{1 + x^4}\cdot 2x$.

### Studio di una funzione integrale (libro, p. 308)

Il libro studia una funzione integrale senza calcolare l'integrale, leggendo tutto da $F' = f$.

**Metodo**
1. Dominio e continuità: dove $f$ è continua, $F$ è derivabile con $F' = f$.
2. Monotonia: il segno di $F'$ è il segno di $f$; i punti dove $f$ cambia segno sono estremi relativi di $F$.
3. Convessità: se $f$ è derivabile, $F'' = f'$; il segno di $f'$ dice dove $F$ è convessa o concava, e i punti dove $F''$ cambia segno sono flessi.
4. Valori e simmetrie: $F(x_0) = 0$; con $x_0 = 0$, se $f$ è pari $F$ è dispari e se $f$ è dispari $F$ è pari (esercizio 87 del libro, nella pagina degli esercizi).
5. Limiti a $\pm\infty$: il valore esatto richiede gli integrali generalizzati (libro, p. 296), non ancora nel corso. Spesso si può già dire se $F$ è limitata con una disuguaglianza tra integrali propri (esercizio 88 del libro).

**Esempio del libro** (p. 308, esempio 9.1, adattato). Il libro usa la funzione degli errori $F(x) = \int_{-\infty}^x\frac{1}{\sqrt{2\pi}}e^{-t^2/2}\,dt$, con un integrale generalizzato. Si porta all'integrale proprio $G(x) = \int_0^x\frac{1}{\sqrt{2\pi}}e^{-t^2/2}\,dt$: $F$ e $G$ differiscono per la costante $F(0) = \frac12$, quindi hanno le stesse derivate.
- $G'(x) = \frac{1}{\sqrt{2\pi}}e^{-x^2/2} > 0$ per ogni $x$: $G$ è sempre crescente.
- $G''(x) = -\frac{x}{\sqrt{2\pi}}e^{-x^2/2}$, positiva per $x < 0$ e negativa per $x > 0$: $G$ è convessa per $x < 0$, concava per $x > 0$, con un flesso in $x = 0$ (dove $G(0) = 0$).
- $f$ è pari, quindi $G$ è dispari. I limiti a $\pm\infty$ sono $\pm\frac12$ (valore noto, che richiede gli integrali generalizzati): il libro dice che $F$ ha asintoto $y = 1$ a destra e tende a $0$ a sinistra.

> [!warning] Errore nel libro, corretto qui
> A p. 308 il libro scrive $F''(x) = -\frac{2x}{\sqrt{2\pi}}e^{-t^2/2}$ con un fattore $2$ in più: la derivata di $e^{-x^2/2}$ è $-xe^{-x^2/2}$, non $-2xe^{-x^2/2}$. Il segno, e quindi tutte le conclusioni sulla convessità, restano quelle del libro.

> [!question]- Prova: $F(x) = \int_0^x e^{-t^2}\,dt$. Dove è convessa?
> $F'' = -2xe^{-x^2}$, che è $\ge 0$ per $x \le 0$: $F$ è convessa su $(-\infty, 0]$, concava su $[0, +\infty)$, con un flesso in $0$.

### Esempio: $f$ discontinua in $0$, $F$ con uno spigolo (slide 31)

(<span class="src">30/11, slide 31, pagina 9</span>.)

> [!abstract] Esempio (slide 31)
> $$
> f(x) = \begin{cases} +1 & \text{se } x \ge 0 \\ -1 & \text{se } x < 0 \end{cases} \qquad (\text{discontinua in } x = 0)
> $$
> Punto base $x_0 = 2$, $F(x) = \int_2^x f(t)\,dt$.

**Leggila così**
- $f$ salta in $0$ da $-1$ a $+1$, quindi il punto 2 del teorema non vale in $0$. Il punto 1 vale: $F$ deve essere continua anche lì.
- Il punto base $2$ sta a destra di $0$: per $x \ge 0$ l'integrale non incontra il salto, per $x < 0$ sì e va spezzato in $0$.

**Esempio del prof.**
- $x \ge 0$: $F(x) = \int_2^x 1\,dt = x - 2$.
- $x < 0$: per additività $F(x) = \int_2^0 f(t)\,dt + \int_0^x f(t)\,dt = \int_2^0 1\,dt + \int_0^x (-1)\,dt$.
- Il primo integrale vale $-2$ (estremi scambiati), il secondo $-x$. Quindi $F(x) = -2 - x$.
- In sintesi $F(x) = \lvert x \rvert - 2$. Grafico a mano: due semirette, una a pendenza $-1$ a sinistra e una a pendenza $+1$ a destra, che si incontrano nel vertice $(0,-2)$ e tagliano l'asse in $x = \pm 2$.
- $F$ è continua in $0$ (punto 1) ma non derivabile: la derivata sinistra è $-1$, la destra $+1$. Fuori da $0$ vale $F' = f$ (punto 2).

> [!question]- Prova: se si cambia il valore di $f$ in $0$ da $+1$ a $-5$, cambia $F$?
> No. Per il lemma l'integrale non cambia, quindi $F$ è la stessa $\lvert x \rvert - 2$. Resta senza derivata in $0$.

### Dove $f$ non è continua: il raffinamento del libro (libro, p. 309)

Il libro (p. 309) enuncia dopo il teorema il caso della slide 28, senza dimostrarlo, con due esempi.

> [!note] Raffinamento (libro, p. 309)
> Se $f$ non è continua su tutto $I$ ma è integrabile, in ogni punto dove $f$ è continua $F$ è derivabile e $F'(x) = f(x)$. Dove $f$ è discontinua, $F$ è ancora continua ma, scrive il libro, «non sarà derivabile».

**Leggila così**
- La prima frase è il punto 2 della slide 28, con la continuità puntuale.
- L'ultima frase è corretta per un **salto**, ma non per una discontinuità eliminabile (controesempio sotto). Regola esatta, dedotta con lo stesso argomento con $\varepsilon$ del riquadro di avvertenza, usato da un lato solo: se in $\bar x$ esistono i limiti $f(\bar x^-)$ e $f(\bar x^+)$, le derivate laterali di $F$ sono $F'_-(\bar x) = f(\bar x^-)$ e $F'_+(\bar x) = f(\bar x^+)$.
- Quindi $F$ è derivabile in $\bar x$ se e solo se i due limiti coincidono, e allora $F'(\bar x) = f(\bar x^\pm)$, che può essere diverso da $f(\bar x)$.

**Esempio del libro** (esempio 9.2, p. 309). $f(t) = \operatorname{sgn}(t)$ e punto base $0$: $F(x) = x$ per $x > 0$ e $F(x) = -x$ per $x < 0$, cioè $F(x) = \lvert x \rvert$, con un punto angoloso in $0$. È la slide 31: con punto base $2$ la funzione è $\lvert x \rvert - 2$, e un altro punto base somma solo una costante.

**Esempio del libro** (esempio 9.3, p. 309). $f(t) = \frac{1}{\sqrt[3]{t}}$ e punto base $0$: $F(x) = \left[\frac32 t^{2/3}\right]_0^x = \frac32 x^{2/3}$.
- $f$ è illimitata in $0$ ma integrabile in senso generalizzato (libro, p. 296), quindi questo esempio esce dall'ipotesi «$f$ limitata» del prof; lo si tiene per vedere che $F$ resta continua.
- $F$ ha in $0$ una **cuspide**: $F'(x) = x^{-1/3}$ tende a $+\infty$ per $x \to 0^+$ e a $-\infty$ per $x \to 0^-$.

**Controesempio all'ultima frase del libro** (con il lemma). $f(x) = 1$ per $x \neq 0$ e $f(0) = 5$ su $[-1,1]$, punto base $0$:
- per il lemma $F(x) = \int_0^x 1\,dt = x$, quindi $F'(0) = 1$: $F$ è derivabile in $0$ anche se $f$ è discontinua lì, e $F'(0) = 1 \neq f(0) = 5$.

> [!question]- Prova: $f(x) = x$ per $x < 1$ e $f(x) = 2$ per $x \ge 1$ su $[0,2]$, punto base $0$. $F$ è derivabile in $1$?
> No. $f(1^-) = 1$ e $f(1^+) = 2$ sono diversi, quindi $F'_-(1) = 1$ e $F'_+(1) = 2$. Infatti $F(x) = \frac{x^2}{2}$ su $[0,1]$ e $F(x) = \frac12 + 2(x - 1)$ su $[1,2]$.

## Esercizi tipo esame

Gli esercizi stanno in [Funzione integrale e Teorema Fondamentale (esercizi)](/uni/analisi-1/funzione-integrale-e-teorema-fondamentale-esercizi/).

## Errori tipici

- Trattare $\int_{x_0}^x f(t)\,dt$ come un numero: è una funzione di $x$, e la variabile sotto l'integrale è $t$, muta. Scrivere $\int_0^x f(x)\,dx$ confonde i due ruoli.
- Dire che $F' = f$ ovunque: vale solo dove $f$ è continua. Con $f$ a scalini $F$ è continua e ha spigoli nei salti (esempi delle slide 27 e 31).
- Ricavare $F$ per tratti e non controllare che le formule si raccordino: $F$ è sempre continua, quindi i valori nei punti di raccordo devono coincidere.
- Dimenticare il segno meno quando $x < x_0$ (estremi scambiati), come nel caso $x \in (1,2]$ dell'esempio della slide 27.
- Credere che cambiare $f$ in un punto cambi $F$: per il lemma non cambia, ma cambia il legame $F' = f$ in quel punto.
- Derivare $\int_0^{x^2} g(t)\,dt$ come $g(x^2)$ e perdere il fattore $2x$ della regola della catena.
- Applicare il teorema della media a una $f$ continua solo in un punto, come fa la dimostrazione della parte 2 alla lavagna: serve la continuità sull'intero intervallo.
- Credere che $F$ sia derivabile perché $f$ è integrabile: l'integrabilità dà solo la continuità di $F$.
- Confondere i tre oggetti: l'integrale definito è un numero, la funzione integrale una funzione, l'integrale indefinito un insieme di primitive (libro, p. 305).
- Leggere «F non è derivabile dove $f$ è discontinua» come una regola: vale per un salto, non per una discontinuità eliminabile, dove $F'$ esiste e vale il limite di $f$ (libro, p. 309, e controesempio sopra).
- Cercare una primitiva elementare di $\sin t^2$, $e^{-t^2}$ o simili per studiare $F$: non c'è e non serve, si studia $F$ da $F' = f$ (libro, es. 88, p. 310).
- Estremi variabili: derivare $\int_0^{g(x)} f(t)\,dt$ come $f(g(x))$ senza il fattore $g'(x)$, o scambiare il segno quando l'estremo mobile è quello inferiore.
- Credere che il valor medio $\frac{1}{b-a}\int_a^b f$ sia sempre un valore assunto da $f$: vale se $f$ è continua (teorema della media), non per una $f$ a scalini (nota [Integrale di Riemann](/uni/analisi-1/integrale-di-riemann/)). Il valore efficace non è il valor medio: è la radice del valor medio di $f^2$ (libro, p. 266).

## Domande

- Definisci la funzione integrale di $f$ con punto base $x_0$. Quanto vale $F(x_0)$ e che cosa è $t$ nell'integrale?

- Enuncia il Teorema Fondamentale del Calcolo Integrale: ipotesi e le due tesi. Dove serve che $f$ sia limitata e dove che sia continua?

- Se $f$ è integrabile ma ha un salto in $x_1$, che cosa si può dire di $F$ in $x_1$? Dai l'esempio con $f$ a scalini.

- Il lemma sui punti: se si cambia il valore di una funzione integrabile in un punto, che cosa cambia nell'integrale e che cosa nella funzione integrale?

- Se $f$ è continua in $[a,b]$, che cosa vale per $F'(x)$ e di che classe è $F$? Se $f \in C^k$, di che classe è $F$?

- Come si imposta il calcolo di $F(x) = \int_{x_0}^x f(t)\,dt$ quando $f$ è definita per tratti? Che cosa cambia per $x < x_0$?

- $F$ è continua, derivabile o nessuna delle due, quando $f$ è solo integrabile? E quando $f$ è continua in un punto $\bar x$?

- Perché $F$ ha uno spigolo in $x = 1$ nell'esempio della slide 27? Quali sono le pendenze delle due semirette?

- Come si controlla che le formule di $F$ trovate per tratti siano compatibili?

- Quali sono i tre oggetti che si scrivono con $\int$ (definito, funzione integrale, indefinito)? Di ciascuno dì se è un numero, una funzione o un insieme.

- Come si chiamano nel libro la formula $\int_a^b f = G(b) - G(a)$ e il teorema su $F(x) = \int_{x_0}^x f(t)\,dt$? Qual è la differenza di ipotesi sul punto 2 tra libro e slide del prof?

- Se $\lvert f \rvert \le k$ su $[a,b]$, che stima vale per $\lvert F(x + h) - F(x) \rvert$? Che cosa significa che $F$ è lipschitziana?

- Definisci il valor medio e il valore efficace di $f$ su $[a,b]$. Qual è il legame tra il valor medio e il rapporto incrementale di $F$?

- Quando una funzione ha una primitiva su un intervallo? Che cosa si può dire se $f$ ha un salto, e che cosa se $f$ è continua ma non ha una primitiva elementare?

- Se $G(x) = \int_{a(x)}^{b(x)} f(t)\,dt$ con $f$ continua, quanto vale $G'(x)$? Quali errori si fanno di solito?

- Come si studia una funzione integrale senza calcolare l'integrale (monotonia, convessità, simmetrie)? Se $f$ è pari, $F$ con punto base $0$ è pari o dispari?

- In un punto dove $f$ è discontinua, $F$ è sempre non derivabile? Distingui il salto dalla discontinuità eliminabile e dì quali sono le derivate laterali di $F$.

- Come si imposta un limite del tipo $\lim_{x \to 0}\frac{\int_0^x g(t)\,dt}{h(x)}$? Quando si può usare De L'Hôpital e che cosa si deriva al numeratore?
