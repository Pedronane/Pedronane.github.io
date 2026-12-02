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
> Ancora $15$: $x_0 = 3$ è un estremo, ma il lemma vale per ogni $x_0 \in [a,b]$.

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
> Il teorema della media (slide 24) vale per $f$ **continua su tutto** $[\bar x, \bar x + h]$. L'ipotesi del punto 2 è più debole: $f$ è continua solo nel punto $\bar x$, e può essere discontinua in ogni altro punto dell'intervallo. La dimostrazione del prof vale tale e quale nel caso «in particolare», con $f$ continua su $[a,b]$.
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

### Osservazione: la regolarità di $F$ (slide 30)

(<span class="src">30/11, slide 30, pagina 8</span>.)

> [!abstract] Osservazione
> - Se $f$ è continua in $[a,b]$, segue che $F \in C^1([a,b])$. Infatti $F$ è derivabile e $F' = f$, quindi $F'$ è continua.
> - Se $f \in C^1([a,b])$, allora $F \in C^2([a,b])$.
> - Se $f \in C^k([a,b])$, allora $F \in C^{k+1}([a,b])$.

**Leggila così**
- $C^k([a,b])$: funzioni derivabili $k$ volte con derivata $k$-esima continua (nota [Convessità](/uni/analisi-1/convessita/)).
- $F' = f$: derivare $F$ restituisce $f$, che è continua per ipotesi. Quindi $F$ ha derivata continua, cioè $F \in C^1$.
- Il passo successivo: se $f$ ha una derivata continua, $F'' = f'$ è continua, e $F \in C^2$. Ogni derivata in più di $f$ è una derivata in più di $F$ meno una, quindi si guadagna un grado: $F$ ha un ordine di regolarità in più di $f$.

**Esempio** (numeri veri). $f(t) = \lvert t \rvert$ su $[-1,1]$ è continua ma non derivabile in $0$:
- quindi $F \in C^1([-1,1])$ con $F' = \lvert t \rvert$;
- ma $F'' = f'$ non esiste in $0$, quindi $F \notin C^2$: $f \in C^0$ e $F \in C^1$ e non di più.

> [!question]- Prova: $f \in C^3([a,b])$. Di che classe è $F$?
> $F \in C^4([a,b])$: da $f \in C^k$ segue $F \in C^{k+1}$.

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
