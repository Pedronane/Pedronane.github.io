---
title: Integrali generalizzati
materia: analisi-1
materiaNome: Analisi Matematica 1
materiaBreve: Analisi 1
cfu: 12
hub: false
tipo: teoria
stato: bozza
data: 2026-12-02
lezioni: []
ordine: 999
---

> [!warning] Nota scritta dal libro, non dalle slide
> Il prof non ha ancora fatto questo argomento (ultima lezione 1/12, ferma all'integrazione per parti). Le sezioni sono quindi prese dal libro di testo, Bramanti-Pagani-Salsa, *Analisi matematica 1*, cap. 6 §8, e si citano «libro, p. N». Quando arrivano le slide si integrano qui il lessico, le notazioni e gli esempi del prof.

Argomento di [Analisi Matematica 1](/uni/analisi-1/). Viene dopo [Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/), che dà gli strumenti di calcolo (primitive, sostituzione, parti), e usa l'integrale di Riemann di [Integrale di Riemann](/uni/analisi-1/integrale-di-riemann/). Le applicazioni dell'integrale sono in [Applicazioni degli integrali](/uni/analisi-1/applicazioni-degli-integrali/).

> [!abstract] Per l'esame
> - **Saper enunciare**: la definizione di integrale generalizzato per una funzione illimitata e per un intervallo illimitato, con i tre esiti (convergente, divergente, non esiste); il carattere di $\int \frac{dx}{x^\alpha}$ vicino a $0$ e all'infinito; il criterio del confronto e quello del confronto asintotico; l'assoluta integrabilità implica l'integrabilità.
> - **Saper fare**: riconoscere i punti dove l'integrale è improprio e spezzare lì; calcolare con una primitiva e un limite; decidere il carattere senza calcolare, scegliendo la funzione di confronto $\frac{1}{x^\alpha}$ giusta e dicendo quale criterio si usa.
> - **Dove esce**: argomento non ancora fatto dal prof, quindi è una supposizione, da verificare con le slide: un esercizio «studiare il carattere / calcolare gli integrali» sul modello degli esercizi 71-82 del libro.

## Lezione

### Che cosa sono e perché servono (libro, p. 296)

L'integrale di Riemann ([Integrale di Riemann](/uni/analisi-1/integrale-di-riemann/)) vale per una funzione limitata su un intervallo $[a,b]$ limitato. Ci sono due situazioni che questa definizione non copre, e che nelle applicazioni (probabilità, statistica) capitano di continuo:

> [!abstract] Le due situazioni (libro, p. 296)
> - la funzione è **illimitata** vicino a un estremo (per esempio $\frac{1}{\sqrt x}$ vicino a $0$);
> - l'intervallo è **illimitato** (per esempio $[1, +\infty)$).

**Leggila così**
- Funzione illimitata: l'area sotto il grafico sale verso l'infinito vicino a un punto, ma può comunque avere area totale finita.
- Intervallo illimitato: la regione è infinitamente lunga, e anche in questo caso l'area può essere finita.
- L'idea per entrambe: si integra sulla parte «buona», dove l'integrale di Riemann esiste, e poi si passa al limite avvicinandosi al punto cattivo.

### Funzione illimitata in un estremo: la definizione (libro, p. 296-297)

> [!abstract] Definizione 6.3 (libro, p. 296)
> Sia $f : [a, b) \to \mathbb{R}$ continua, con $\lim_{x \to b^-} f(x) = +\infty$ (o $-\infty$). Si pone
> $$
> \int_a^b f(x)\,dx = \lim_{\varepsilon \to 0^+} \int_a^{b-\varepsilon} f(x)\,dx. \tag{8.1}
> $$
> Se il limite esiste finito, $f$ si dice **integrabile** in $[a,b]$ e l'integrale è **convergente**. Se il limite è $+\infty$ o $-\infty$, l'integrale è **divergente**. Se il limite non esiste, l'integrale **non esiste**.
> Se invece $f : (a, b] \to \mathbb{R}$ è continua con $\lim_{x \to a^+} f(x) = \pm\infty$, si pone
> $$
> \int_a^b f(x)\,dx = \lim_{\varepsilon \to 0^+} \int_{a+\varepsilon}^b f(x)\,dx. \tag{8.2}
> $$

**Leggila così**
- $f$ continua su $[a,b)$: su ogni $[a, b-\varepsilon]$, con $\varepsilon > 0$, la funzione è continua su un intervallo chiuso e limitato, quindi integrabile secondo Riemann. Questo rende sensato il pezzo $\int_a^{b-\varepsilon} f$.
- $\lim_{x \to b^-} f(x) = +\infty$: è il punto cattivo. Il grafico va verso l'alto senza limite vicino a $b$.
- $\varepsilon$: un numero positivo piccolo, la distanza dal punto cattivo. Si ferma l'integrale a $b - \varepsilon$ e poi si fa tendere $\varepsilon$ a $0$ da destra.
- Tre esiti: il limite è un numero (converge), è $\pm\infty$ (diverge), non esiste (l'integrale non esiste). Il limite è l'oggetto, non la funzione.

**Esempio.** $\displaystyle\int_0^1 \frac{dx}{\sqrt x}$. Il punto cattivo è $0$ (la funzione tende a $+\infty$), quindi si usa (8.2):
- $\displaystyle\int_\varepsilon^1 x^{-1/2}\,dx = \Big[2\sqrt x\Big]_\varepsilon^1 = 2 - 2\sqrt\varepsilon$;
- per $\varepsilon \to 0^+$ il risultato tende a $2$: l'integrale **converge** e vale $2$.

**Esempio.** $\displaystyle\int_0^1 \log x\,dx$. Una primitiva è $x\log x - x$ (si verifica derivando: $\log x + 1 - 1$).
- $\displaystyle\int_\varepsilon^1 \log x\,dx = \big[x\log x - x\big]_\varepsilon^1 = -1 - \varepsilon\log\varepsilon + \varepsilon$;
- $\varepsilon\log\varepsilon \to 0$ per $\varepsilon \to 0^+$ (limite notevole), quindi il risultato tende a $-1$. Converge e vale $-1$ (è negativo perché $\log x < 0$ su $(0,1)$).

> [!question]- Prova: l'integrale $\int_0^1 \frac{dx}{x}$ converge?
> $\int_\varepsilon^1 \frac{dx}{x} = -\log\varepsilon \to +\infty$ per $\varepsilon \to 0^+$. Diverge a $+\infty$.

### Più punti critici: si spezza (libro, p. 301; estensione mia per gli estremi)

> [!abstract] Come si trattano più punti critici
> Il libro definisce un solo punto cattivo alla volta. Per $(-\infty, +\infty)$ lo spezza in un punto $c$ qualunque (p. 301, vedi sotto). Con lo stesso metodo: se i punti cattivi sono più di uno (estremi, o un punto interno dove la funzione esplode), si spezza l'intervallo in pezzi con **un solo** punto cattivo ciascuno e si calcola ogni pezzo con la sua definizione.

**Leggila così**
- Ogni pezzo deve convergere. Se tutti convergono, l'integrale converge e vale la somma.
- Se un pezzo diverge e gli altri convergono, l'integrale diverge.
- Se un pezzo vale $+\infty$ e un altro $-\infty$, la somma sarebbe $\infty - \infty$: l'integrale **non esiste**.

**Esempio.** $\displaystyle\int_{-1}^1 \frac{dx}{\sqrt[3]{x^2}}$ ha il punto cattivo $0$ in mezzo.
- Si spezza in $\int_{-1}^0 + \int_0^1$.
- $\int_0^1 x^{-2/3}\,dx = \big[3x^{1/3}\big]_0^1 = 3$.
- Per simmetria (la funzione è pari) $\int_{-1}^0 = 3$.
- Totale: $6$, converge.

> [!question]- Prova: perché $\int_{-1}^1 \frac{dx}{x^2} = \big[-\frac1x\big]_{-1}^{1} = -2$ è sbagliato?
> La funzione è positiva, quindi l'integrale non può essere negativo. La formula fondamentale vale se la primitiva e la funzione sono continue in tutto $[-1,1]$, e in $0$ non lo sono. Spezzando, $\int_0^1 \frac{dx}{x^2}$ diverge a $+\infty$ (vedi la sezione sull'esempio fondamentale), quindi l'integrale diverge a $+\infty$.

### L'esempio fondamentale: $\int \frac{dx}{(b-x)^\alpha}$ (libro, p. 297, Esempio 8.1)

> [!abstract] Formula (8.3) (libro, p. 297)
> Per $a < b$:
> $$
> \int_a^b \frac{dx}{(b-x)^\alpha} \text{ è } \begin{cases} \text{divergente a } +\infty & \text{se } \alpha \ge 1 \\[4pt] \text{convergente e uguale a } \dfrac{(b-a)^{1-\alpha}}{1-\alpha} & \text{se } \alpha < 1. \end{cases}
> $$
> Un risultato perfettamente analogo vale per $\displaystyle\int_a^b \frac{dx}{(x-a)^\alpha}$.

**Leggila così**
- $\alpha$: l'esponente. Più è grande, più in fretta la funzione esplode vicino al punto cattivo $b$.
- La soglia è $\alpha = 1$: per $\alpha < 1$ l'esplosione è abbastanza lenta da avere area finita, da $\alpha = 1$ in su l'area è infinita.
- Nel caso $\alpha < 1$ il valore è $\frac{(b-a)^{1-\alpha}}{1-\alpha}$. Per $\alpha \le 0$ la funzione è limitata e non c'è niente di improprio, la formula vale lo stesso.

**Esempio.** $\displaystyle\int_0^1 \frac{dx}{\sqrt x}$, scritto come $\int_0^1 \frac{dx}{(x-0)^{1/2}}$: $\alpha = \frac12 < 1$, $a=0$, $b=1$. Valore $\frac{1^{1/2}}{1/2} = 2$, come nel calcolo diretto sopra.

**Esempio.** $\displaystyle\int_0^2 \frac{dx}{(2-x)^{3/2}}$: $\alpha = \frac32 \ge 1$, diverge a $+\infty$.

> [!note]- Dimostrazione
> Sia $\varepsilon > 0$ piccolo. Si calcola $\int_a^{b-\varepsilon} \frac{dx}{(b-x)^\alpha}$.
> - **Caso $\alpha = 1$.** Una primitiva di $\frac{1}{b-x}$ è $-\log(b-x)$ (derivata: $-\frac{-1}{b-x} = \frac{1}{b-x}$). Quindi
>   $\int_a^{b-\varepsilon} \frac{dx}{b-x} = \big[-\log(b-x)\big]_a^{b-\varepsilon} = -\log\varepsilon + \log(b-a)$.
>   Per $\varepsilon \to 0^+$, $-\log\varepsilon \to +\infty$: diverge.
> - **Caso $\alpha \ne 1$.** Una primitiva di $(b-x)^{-\alpha}$ è $-\frac{(b-x)^{1-\alpha}}{1-\alpha}$. Si verifica derivando: la derivata di $(b-x)^{1-\alpha}$ è $(1-\alpha)(b-x)^{-\alpha}\cdot(-1)$, il $-1$ viene dalla derivata di $b-x$, e il segno meno davanti lo compensa. Quindi
>   $\displaystyle\int_a^{b-\varepsilon} \frac{dx}{(b-x)^\alpha} = \frac{1}{1-\alpha}\Big[-(b-x)^{1-\alpha}\Big]_a^{b-\varepsilon} = \frac{1}{1-\alpha}\Big[-\varepsilon^{1-\alpha} + (b-a)^{1-\alpha}\Big]$.
>   - Se $\alpha < 1$ l'esponente $1-\alpha$ è positivo e $\varepsilon^{1-\alpha} \to 0$: il limite è $\frac{(b-a)^{1-\alpha}}{1-\alpha}$.
>   - Se $\alpha > 1$ l'esponente $1-\alpha$ è negativo e $\varepsilon^{1-\alpha} \to +\infty$, quindi la parentesi quadra tende a $-\infty$. Il fattore davanti, $\frac{1}{1-\alpha}$, è negativo: il prodotto tende a $+\infty$. Diverge.

### Criterio del confronto al finito (libro, p. 297-298)

> [!abstract] Confronto (libro, p. 298)
> Siano $f, g : [a, b) \to \mathbb{R}$ continue, con $\lim_{x\to b^-} f(x) = \lim_{x\to b^-} g(x) = +\infty$. Se $0 \le f(x) \le g(x)$ in $[a,b)$, allora
> - $g$ integrabile $\Rightarrow$ $f$ integrabile;
> - $f$ non integrabile $\Rightarrow$ $g$ non integrabile.
> Il criterio permette di decidere se l'integrale converge o diverge senza calcolarlo.

**Leggila così**
- $f \le g$: la funzione piccola è $f$, la grande è $g$.
- Se la grande ha area finita, la piccola, che sta sotto, ha area finita.
- Se la piccola ha area infinita, la grande ha area infinita.
- Non si può concludere nei due versi opposti: se la piccola converge, la grande può fare qualunque cosa; se la grande diverge, la piccola può fare qualunque cosa.

**Esempio.** $\displaystyle\int_0^1 \frac{e^{-x}}{\sqrt x}\,dx$. Punto cattivo: $0$. Su $(0,1]$ vale $0 \le \frac{e^{-x}}{\sqrt x} \le \frac{1}{\sqrt x}$ perché $e^{-x} \le 1$.
- $\int_0^1 \frac{dx}{\sqrt x}$ converge (formula (8.3), $\alpha = \frac12 < 1$).
- Per il confronto, $\int_0^1 \frac{e^{-x}}{\sqrt x}\,dx$ converge.

**Esempio.** $\displaystyle\int_0^1 \frac{2 + \cos x}{x}\,dx$. Su $(0,1]$ vale $\frac{2+\cos x}{x} \ge \frac{1}{x} \ge 0$ perché $2 + \cos x \ge 1$.
- $\int_0^1 \frac{dx}{x}$ diverge ($\alpha = 1$).
- Per il confronto (piccola che diverge) l'integrale diverge a $+\infty$.

> [!note]- Dimostrazione
> Per la monotonia dell'integrale (si confrontano funzioni sullo stesso intervallo $[a, b-\varepsilon]$):
> $$
> 0 \le \int_a^{b-\varepsilon} f(x)\,dx \le \int_a^{b-\varepsilon} g(x)\,dx.
> $$
> Per $\varepsilon \to 0^+$ l'intervallo $[a, b-\varepsilon]$ cresce, e siccome $f \ge 0$ il termine a sinistra cresce (non decresce mai). Una funzione di $\varepsilon$ monotona e limitata ha limite finito.
> - Se $g$ è integrabile, il termine di destra tende a un numero finito $L$. Quello di sinistra è crescente e sempre $\le L$: ha limite finito, quindi $f$ è integrabile.
> - Se $f$ non è integrabile, il termine di sinistra cresce senza limite, e quindi anche quello di destra, che lo supera: $g$ non è integrabile.

### Confronto asintotico al finito (libro, p. 298, Esempio 8.2)

> [!abstract] Confronto asintotico (libro, p. 298)
> Se $f > 0$, $g > 0$ e $f \sim g$ per $x \to b^-$, allora
> $$
> f \text{ integrabile} \iff g \text{ integrabile}.
> $$
> Analoghi criteri valgono se $f, g \to +\infty$ per $x \to a^+$, o se $f, g \to -\infty$. In quest'ultimo caso le disuguaglianze del criterio del confronto devono valere tra i moduli di $f$ e $g$.

**Leggila così**
- $f \sim g$ per $x \to b^-$: il rapporto $\frac{f(x)}{g(x)}$ tende a $1$ quando $x \to b^-$. Vicino al punto cattivo le due funzioni sono praticamente uguali.
- La doppia freccia $\iff$: vale in tutti e due i versi, a differenza del confronto semplice.
- Se $f \sim c\,g$ con $c > 0$ costante (succede nell'esempio sotto), si confronta con $c\,g$: moltiplicare per una costante non cambia se l'integrale converge.
- Una funzione negativa si tratta cambiandole il segno: $-f$ è positiva e ha lo stesso carattere.
- Il valore numerico dei due integrali in generale **è diverso**: il criterio dice solo se convergono. Lo stesso accade per le serie.

**Esempio del libro (Esempio 8.2).** $\displaystyle I_1 = \int_0^1 \frac{dx}{\sqrt[3]{1-x^2}}$, $\displaystyle I_2 = \int_1^3 \frac{dx}{x^2 - 5x + 4}$.

$I_1$:
- $f(x) = \frac{1}{\sqrt[3]{1-x^2}} = \frac{1}{(1-x)^{1/3}(1+x)^{1/3}}$ è continua e positiva in $[0,1)$ e tende a $+\infty$ per $x \to 1^-$.
- Vicino a $1$ il fattore $(1+x)^{1/3}$ tende a $2^{1/3}$, quindi $f(x) \sim \frac{1}{\sqrt[3]{2}}\cdot\frac{1}{(1-x)^{1/3}}$ per $x \to 1^-$.
- $g(x) = \frac{1}{\sqrt[3]{2}\,(1-x)^{1/3}}$ è positiva e integrabile per (8.3) con $\alpha = \frac13 < 1$.
- Per il confronto asintotico $f$ è integrabile: $I_1$ **converge**.

$I_2$:
- $f(x) = \frac{1}{x^2 - 5x + 4} = \frac{1}{(x-1)(x-4)}$ è continua e **negativa** in $(1, 3]$ (su $(1,3]$ si ha $x - 1 > 0$ e $x - 4 < 0$) e tende a $-\infty$ per $x \to 1^+$.
- Il segno non è un problema: si guarda $-f$, che è positiva.
- Vicino a $1$, $x - 4 \to -3$, quindi $-f(x) \sim \frac{1}{3(x-1)}$ per $x \to 1^+$.
- $g(x) = \frac{1}{3(x-1)}$ è positiva e non integrabile (formula (8.3) analoga, con $\alpha = 1$).
- Quindi anche $-f$ e $f$ non sono integrabili: $I_2$ è **divergente a $-\infty$**.

> [!question]- Prova: $\int_0^1 \frac{dx}{\sqrt{\sin x}}$ converge?
> Su $(0,1]$ si ha $\sin x > 0$ e $\sin x \sim x$ per $x \to 0^+$, quindi $\frac{1}{\sqrt{\sin x}} \sim \frac{1}{\sqrt x}$. L'integrale di $\frac{1}{\sqrt x}$ converge ($\alpha = \frac12 < 1$): per il confronto asintotico converge.

### Assoluta integrabilità (libro, p. 299, Teorema 6.8)

I criteri precedenti chiedono segno costante. Una funzione come $f(x) = \frac{1}{\sqrt x}\sin\frac1x$ è illimitata per $x \to 0^+$, ma non tende a $\pm\infty$ e cambia segno in ogni intorno destro di $0$: né confronto né confronto asintotico si possono applicare.

> [!abstract] Teorema 6.8 (libro, p. 299)
> Sia $f$ continua in $[a, b)$ (punto cattivo $b$, o in $(a,b]$ con punto cattivo $a$). Allora
> $$
> \int_a^b |f(x)|\,dx \text{ convergente} \implies \int_a^b f(x)\,dx \text{ convergente.}
> $$
> Se $|f|$ è integrabile si dice che $f$ è **assolutamente integrabile**: il teorema afferma che una funzione assolutamente integrabile è anche integrabile.

**Leggila così**
- $|f|$: il valore assoluto di $f$. Rende positivo il grafico, quindi su $|f|$ si possono usare i criteri a segno costante.
- Ipotesi: l'area geometrica (tutta contata positiva) è finita.
- Tesi: allora esiste anche l'integrale con segno, perché le parti positive e negative non possono esplodere.
- Il viceversa è falso (vedi Errori tipici).

**Esempio del libro (p. 299).** $\displaystyle\int_0^1 \frac{1}{\sqrt x}\sin\frac1x\,dx$ converge.
- Il punto cattivo è $0$, e il segno di $\sin\frac1x$ oscilla.
- Si guarda il valore assoluto: $\left|\frac{1}{\sqrt x}\sin\frac1x\right| \le \frac{1}{\sqrt x}$ perché $|\sin| \le 1$.
- $\int_0^1 \frac{dx}{\sqrt x}$ converge (formula (8.3)), quindi per il confronto $\int_0^1 \left|\frac{1}{\sqrt x}\sin\frac1x\right| dx$ converge.
- Per il Teorema 6.8 l'integrale di partenza converge.

> [!note]- Dimostrazione
> Sia $b$ il punto cattivo. Per ipotesi esiste finito $M = \lim_{\varepsilon\to0^+}\int_a^{b-\varepsilon}|f(x)|\,dx$. Tutti i passaggi:
> 1. Si scrive $f = f^+ - f^-$ con $f^+ = \max(f, 0)$ (la parte positiva) e $f^- = \max(-f, 0)$ (la parte negativa). Sono funzioni continue, $\ge 0$, e soddisfano $f^+ \le |f|$ e $f^- \le |f|$.
> 2. Si definiscono $P(\varepsilon) = \int_a^{b-\varepsilon} f^+\,dx$ e $N(\varepsilon) = \int_a^{b-\varepsilon} f^-\,dx$.
> 3. **Limitate.** Siccome $|f| \ge 0$, $\int_a^{b-\varepsilon}|f|$ cresce quando $\varepsilon$ diminuisce, e il suo limite è $M$: quindi vale sempre $\int_a^{b-\varepsilon}|f| \le M$. Da $f^+ \le |f|$ si ha $0 \le P(\varepsilon) \le M$, e lo stesso per $N$.
> 4. **Monotone.** $f^+ \ge 0$, quindi quando $\varepsilon$ diminuisce l'intervallo $[a, b-\varepsilon]$ si allarga e $P(\varepsilon)$ non diminuisce: $P$ è decrescente in $\varepsilon$. Lo stesso vale per $N$.
> 5. Una funzione monotona e limitata ammette limite finito (libro, Teorema 3.31). Esistono quindi finiti $P_0 = \lim_{\varepsilon\to0^+}P(\varepsilon)$ e $N_0 = \lim_{\varepsilon\to0^+}N(\varepsilon)$.
> 6. $\int_a^{b-\varepsilon} f = P(\varepsilon) - N(\varepsilon) \to P_0 - N_0$: un numero finito. Quindi $f$ è integrabile.

### Integrazione su intervalli illimitati: la definizione (libro, p. 300-301)

> [!abstract] Definizione 6.4 (libro, p. 300-301)
> Sia $f : [a, +\infty) \to \mathbb{R}$ continua. Si pone
> $$
> \int_a^{+\infty} f(x)\,dx = \lim_{w \to +\infty} \int_a^w f(x)\,dx. \tag{8.4}
> $$
> Se il limite esiste finito, $f$ si dice integrabile in $[a, +\infty)$ e l'integrale è **convergente**. Se il limite è $\pm\infty$ è **divergente**. Se il limite non esiste, l'integrale **non esiste**.
> Analogamente, se $f : (-\infty, b] \to \mathbb{R}$ è continua, $\displaystyle\int_{-\infty}^b f = \lim_{w\to-\infty}\int_w^b f$. Se $f : (-\infty, +\infty) \to \mathbb{R}$ è continua,
> $$
> \int_{-\infty}^{+\infty} f(x)\,dx = \int_{-\infty}^{c} f(x)\,dx + \int_{c}^{+\infty} f(x)\,dx,
> $$
> dove $c$ è un punto qualunque.

**Leggila così**
- $w$: l'estremo destro mobile. Si calcola l'integrale su $[a, w]$, che è un normale integrale di Riemann, e poi si manda $w$ a $+\infty$.
- Gli esiti sono gli stessi tre della definizione 6.3.
- $c$ qualunque: il risultato non dipende dalla scelta di $c$ (si sposta un pezzo finito da una parte all'altra). Se i due pezzi sono convergenti, la somma converge. Se uno diverge, l'integrale diverge. Se un pezzo vale $+\infty$ e l'altro $-\infty$, l'integrale non esiste.

**Esempio.** $\displaystyle\int_0^{+\infty} e^{-x}\,dx$: $\displaystyle\int_0^w e^{-x}\,dx = 1 - e^{-w} \to 1$. Converge e vale $1$.

**Esempio.** $\displaystyle\int_{-\infty}^{+\infty}\frac{dx}{1+x^2}$. Si spezza in $c = 0$:
- $\int_0^w \frac{dx}{1+x^2} = \arctan w \to \frac\pi2$;
- $\int_w^0 \frac{dx}{1+x^2} = -\arctan w \to \frac\pi2$ per $w \to -\infty$;
- totale $\pi$, converge.

**Esempio.** $\displaystyle\int_0^{+\infty}\cos x\,dx$: $\int_0^w \cos x\,dx = \sin w$, che oscilla tra $-1$ e $1$ e non ha limite per $w \to +\infty$. L'integrale **non esiste**.

> [!question]- Prova: $\int_{-\infty}^{+\infty} x\,dx$ converge? (Tentazione: $\int_{-w}^{w} x\,dx = 0$.)
> No. Spezzando in $c=0$: $\int_0^w x\,dx = \frac{w^2}{2} \to +\infty$ e $\int_{-w}^0 x\,dx = -\frac{w^2}{2} \to -\infty$. Somma $\infty - \infty$: l'integrale non esiste. Il limite simmetrico $\int_{-w}^w$ è un altro limite, non quello della definizione.

### L'esempio fondamentale all'infinito: $\int_1^{+\infty} \frac{dx}{x^\alpha}$ (libro, p. 301)

> [!abstract] Formula (8.5) (libro, p. 301)
> Per $\alpha > 0$:
> $$
> \int_1^{+\infty} \frac{dx}{x^\alpha} \text{ è } \begin{cases} \text{divergente a } +\infty & \text{se } \alpha \le 1 \\[4pt] \text{convergente e uguale a } \dfrac{1}{\alpha - 1} & \text{se } \alpha > 1. \end{cases}
> $$

**Leggila così**
- La soglia è ancora $\alpha = 1$, ma i versi sono scambiati rispetto al punto cattivo finito: qui la funzione deve **scendere in fretta**, quindi serve $\alpha$ grande.
- Il caso $\alpha = 1$ ($\frac1x$) diverge, è il caso al limite.

| | vicino a $0$: $\int_0^1 \frac{dx}{x^\alpha}$ | all'infinito: $\int_1^{+\infty}\frac{dx}{x^\alpha}$ |
|---|---|---|
| converge se | $\alpha < 1$ | $\alpha > 1$ |
| diverge se | $\alpha \ge 1$ | $\alpha \le 1$ |

Conseguenza: $\int_0^{+\infty}\frac{dx}{x^\alpha}$ non converge per nessun $\alpha$. Spezzando in $c = 1$ servirebbe $\alpha < 1$ per il primo pezzo e $\alpha > 1$ per il secondo.

**Esempio.** $\displaystyle\int_1^{+\infty}\frac{dx}{x^2}$: $\alpha = 2 > 1$, converge e vale $\frac{1}{2-1} = 1$. $\displaystyle\int_1^{+\infty}\frac{dx}{\sqrt x}$: $\alpha = \frac12 \le 1$, diverge a $+\infty$.

> [!note]- Dimostrazione
> Si calcola $\int_1^w \frac{dx}{x^\alpha}$ con $w > 1$.
> - **Caso $\alpha = 1$.** $\int_1^w \frac{dx}{x} = \big[\log x\big]_1^w = \log w \to +\infty$ per $w \to +\infty$.
> - **Caso $\alpha \ne 1$.** Una primitiva di $x^{-\alpha}$ è $\frac{x^{1-\alpha}}{1-\alpha}$. Quindi $\int_1^w x^{-\alpha}\,dx = \frac{w^{1-\alpha} - 1}{1-\alpha}$.
>   - Se $\alpha < 1$: $1-\alpha > 0$, $w^{1-\alpha} \to +\infty$, e $\frac{1}{1-\alpha}>0$: il limite è $+\infty$.
>   - Se $\alpha > 1$: $1-\alpha < 0$, $w^{1-\alpha} \to 0$, il limite è $\frac{-1}{1-\alpha} = \frac{1}{\alpha-1}$.

### Integrali e serie: la serie armonica (libro, p. 301-303)

L'integrale permette di confrontare una serie con un integrale, usando le aree di rettangoli.

> [!abstract] Serie armonica e armonica generalizzata (libro, p. 301-302)
> - La serie armonica $\displaystyle\sum_{n=1}^\infty \frac1n$ diverge: per ogni intero $N$ vale $\displaystyle\int_1^N\frac{dx}{x} < \sum_{n=1}^{N-1}\frac1n$ (formula 8.6) e $\int_1^N\frac{dx}{x} = \log N \to +\infty$.
> - La serie $\displaystyle\sum_{n=1}^\infty\frac{1}{n^\alpha}$ converge per ogni $\alpha > 1$: per ogni intero $N$ vale $\displaystyle\sum_{n=2}^N\frac{1}{n^\alpha}\le\int_1^N\frac{dx}{x^\alpha}$.

**Leggila così**
- Ogni addendo $\frac{1}{n^\alpha}$ è l'area di un rettangolo di base $1$ e altezza $\frac{1}{n^\alpha}$.
- Nella (8.6) i rettangoli (base $[n, n+1]$, altezza $\frac1n$) stanno sopra il grafico di $\frac1x$: la somma supera l'area sotto il grafico.
- Nella seconda disuguaglianza i rettangoli (base $[n-1, n]$, altezza $\frac{1}{n^\alpha}$) stanno sotto il grafico: la somma è minore dell'area.
- Se l'area sotto il grafico va a $+\infty$, la somma che la supera va a $+\infty$. Se l'area resta limitata, la somma, che è crescente e limitata, converge.

**Esempio.** Per $\alpha = \frac32 > 1$: $\sum_{n=2}^N n^{-3/2} \le \int_1^N x^{-3/2}\,dx = 2 - \frac{2}{\sqrt N} < 2$. Le somme parziali di $\sum_{n=1}^N n^{-3/2}$ sono crescenti e minori di $1 + 2 = 3$: la serie converge.

> [!note]- Dimostrazione
> **Divergenza dell'armonica.** La funzione $\frac1x$ è decrescente. Su $[n, n+1]$ si ha $\frac1x \le \frac1n$, e integrando $\int_n^{n+1}\frac{dx}{x} \le \frac1n \cdot 1$. Sommando per $n = 1, \dots, N-1$ si ottiene $\int_1^N\frac{dx}{x} \le \sum_{n=1}^{N-1}\frac1n$ (il libro scrive $<$, e vale, perché $\frac1x < \frac1n$ per $x \in (n, n+1]$). Poiché $\int_1^N \frac{dx}{x} = \log N \to +\infty$, le somme parziali tendono a $+\infty$.
>
> **Convergenza per $\alpha > 1$.** Su $[n-1, n]$ si ha $\frac{1}{x^\alpha} \ge \frac{1}{n^\alpha}$, quindi $\int_{n-1}^n\frac{dx}{x^\alpha} \ge \frac{1}{n^\alpha}$. Sommando per $n = 2, \dots, N$ si ottiene $\sum_{n=2}^N\frac1{n^\alpha}\le\int_1^N\frac{dx}{x^\alpha}$. Per (8.5), $\int_1^N \frac{dx}{x^\alpha} = \frac{1 - N^{1-\alpha}}{\alpha - 1} \le \frac{1}{\alpha-1}$. Le somme parziali sono crescenti (gli addendi sono positivi) e limitate da $1 + \frac{1}{\alpha - 1}$, quindi convergono.

### Criteri di integrabilità all'infinito (libro, p. 303-304, Esempi 8.5 e 8.6, Teorema 6.9)

> [!abstract] Criteri all'infinito (libro, p. 303)
> Siano $f, g : [a, +\infty) \to \mathbb{R}$ continue.
> - **Confronto.** Se $0 \le f(x) \le g(x)$ in $[a, +\infty)$: $g$ integrabile $\Rightarrow$ $f$ integrabile; $f$ non integrabile $\Rightarrow$ $g$ non integrabile.
> - **Confronto asintotico.** Se $f > 0$, $g > 0$ e $f \sim g$ per $x \to +\infty$: $f$ integrabile $\iff$ $g$ integrabile.
>
> **Teorema 6.9** (libro, p. 304). $\displaystyle\int_a^{+\infty}|f(x)|\,dx$ convergente $\implies \displaystyle\int_a^{+\infty}f(x)\,dx$ convergente.

**Leggila così**
- Sono gli stessi criteri del caso finito, con il punto cattivo spostato a $+\infty$.
- Si confronta quasi sempre con $\frac{1}{x^\alpha}$ e si usa la (8.5): $\alpha > 1$ converge, $\alpha \le 1$ diverge.
- Il Teorema 6.9 dice che una funzione assolutamente integrabile in $[a,+\infty)$ è anche integrabile. La dimostrazione è la stessa del caso finito, con $w \to +\infty$ al posto di $\varepsilon \to 0^+$.

**Esempio del libro (Esempio 8.5).** $\displaystyle\int_0^{+\infty}e^{-x^2}\,dx$ converge.
- Si spezza: $\int_0^{+\infty}e^{-x^2}dx = \int_0^1 e^{-x^2}dx + \int_1^{+\infty}e^{-x^2}dx$. Il primo pezzo è un normale integrale di una funzione continua.
- Per $x > 1$ si ha $x^2 > x$, quindi $e^{-x^2} < e^{-x}$ (la funzione $e^{-t}$ è decrescente).
- $\int_1^{+\infty}e^{-x}dx = \lim_{w\to+\infty}\big[-e^{-x}\big]_1^w = \lim\big[-e^{-w} + e^{-1}\big] = \frac1e$.
- Per il confronto, $\int_1^{+\infty} e^{-x^2}dx$ converge.
- Il valore dell'integrale intero è $\frac{\sqrt\pi}{2}$ (verificato con sympy), ma questo non si ricava con gli strumenti di questa nota.

**Esempio del libro (Esempio 8.6).** $\displaystyle I_1 = \int_0^{+\infty}\frac{x^2+1}{x^4+x+1}\,dx$, $\displaystyle I_2 = \int_0^{+\infty}\frac{dx}{\sqrt{x^2+1}}$. In $0$ le funzioni sono continue: conta solo l'infinito.
- $I_1$: $f(x) = \frac{x^2+1}{x^4+x+1} \sim \frac{x^2}{x^4} = \frac{1}{x^2}$ per $x \to +\infty$, e $\int^{+\infty} \frac{dx}{x^2}$ converge ($\alpha = 2$ nella (8.5)). Quindi $I_1$ **converge**.
- $I_2$: $f(x) = \frac{1}{\sqrt{x^2+1}} \sim \frac1x$ per $x \to +\infty$, e $\int^{+\infty}\frac{dx}{x}$ diverge ($\alpha = 1$). Quindi $I_2$ **diverge a $+\infty$**.

> [!note]- Dimostrazione del Teorema 6.9
> Stessa struttura del Teorema 6.8, con $w \to +\infty$ al posto di $\varepsilon \to 0^+$. Per ipotesi $M = \lim_{w\to+\infty}\int_a^w|f|$ esiste finito. Con $f = f^+ - f^-$ e $P(w) = \int_a^w f^+$, $N(w) = \int_a^w f^-$:
> - $0 \le P(w), N(w) \le \int_a^w |f| \le M$, perché $\int_a^w |f|$ cresce con $w$ ed ha limite $M$;
> - $P$ e $N$ sono crescenti in $w$ (si integra una funzione $\ge 0$ su un intervallo che si allarga);
> - una funzione crescente e limitata ha limite finito, quindi $P(w) \to P_0$ e $N(w) \to N_0$ finiti;
> - $\int_a^w f = P(w) - N(w) \to P_0 - N_0$, finito: $f$ è integrabile.

> [!question]- Prova: $\int_1^{+\infty}\frac{\sin x}{x^2}dx$ converge? Con quale criterio?
> $\left|\frac{\sin x}{x^2}\right| \le \frac{1}{x^2}$ e $\int_1^{+\infty}\frac{dx}{x^2}$ converge. Per il confronto $\int_1^{+\infty}\left|\frac{\sin x}{x^2}\right|dx$ converge, quindi per il Teorema 6.9 l'integrale converge. Il confronto asintotico non si può usare: $\sin x$ cambia segno.

## Esercizi tipo esame

Tutti gli esercizi (calcolo diretto, confronto, confronto asintotico, parametro, assoluta integrabilità, punti critici interni) stanno in [Integrali generalizzati (esercizi)](/uni/analisi-1/integrali-generalizzati-esercizi/), con quelli del libro (71-82, p. 304).

## Errori tipici

- **Usare la formula fondamentale attraverso un punto cattivo.** $\int_{-1}^1\frac{dx}{x^2}$ non vale $-2$: l'integrando è positivo e la primitiva $-\frac1x$ non è continua in $0$. Si spezza, e ogni pezzo diverge a $+\infty$.
- **Il limite simmetrico non è l'integrale.** $\int_{-\infty}^{+\infty}x\,dx$ non è $0$: i due pezzi $\int_0^{+\infty}$ e $\int_{-\infty}^0$ divergono con segni opposti, quindi l'integrale non esiste.
- **Scambiare le soglie.** $\int_0^1\frac{dx}{x^\alpha}$ converge per $\alpha<1$, $\int_1^{+\infty}\frac{dx}{x^\alpha}$ converge per $\alpha>1$. In $\alpha = 1$ diverge sempre.
- **Dimenticare un punto critico.** $\int_0^{+\infty}\frac{e^{-\sqrt x}}{\sqrt x}dx$ ha due punti cattivi ($0$ e $+\infty$): si spezza e serve la convergenza di entrambi i pezzi.
- **Confronto nel verso sbagliato.** Se $0 \le f \le g$ e $f$ converge, su $g$ non si può dire niente. Funziona: $g$ converge $\Rightarrow$ $f$ converge, e $f$ diverge $\Rightarrow$ $g$ diverge.
- **Confronto asintotico su funzioni con segno variabile.** Richiede $f, g > 0$ (o entrambe negative). Con segno variabile si usa il valore assoluto e il Teorema 6.8 o 6.9.
- **Credere che $\int^{+\infty} f$ convergente imponga $f \to 0$.** È falso: $\int_0^{+\infty}\sin(x^2)\,dx$ converge (integrale di Fresnel, esercizio 82 del libro) ma $\sin(x^2)$ non tende a $0$. Anche il contrario è falso: $\frac1x \to 0$ e l'integrale diverge.
- **Pensare che il confronto dia il valore.** Dà solo il carattere. L'integrale di $f$ e quello di $g$ in generale sono numeri diversi.

## Domande

- Scrivi la definizione di $\int_a^b f(x)\,dx$ quando $f$ è continua su $[a, b)$ e tende a $+\infty$ per $x \to b^-$. Quali sono i tre esiti possibili?

- Quando un integrale generalizzato si dice convergente, divergente, non esistente?

- Per quali $\alpha$ converge $\int_0^1\frac{dx}{x^\alpha}$? E per quali $\int_1^{+\infty}\frac{dx}{x^\alpha}$? Quanto valgono nel caso convergente?

- Esiste un $\alpha$ per cui converge $\int_0^{+\infty}\frac{dx}{x^\alpha}$? Perché?

- Enuncia il criterio del confronto per integrali generalizzati. In quale verso si può concludere e in quale no?

- Enuncia il criterio del confronto asintotico. Che cosa vuol dire $f \sim g$ e quali ipotesi su $f$ e $g$ servono?

- Il confronto asintotico dice che $\int f$ e $\int g$ convergono insieme. Hanno anche lo stesso valore?

- Enuncia il teorema dell'assoluta integrabilità. Quando serve, visto che i criteri del confronto non funzionano con segno variabile?

- Come si definisce $\int_{-\infty}^{+\infty}f(x)\,dx$? Che cosa succede se un pezzo diverge a $+\infty$ e l'altro a $-\infty$?

- Come si calcola un integrale generalizzato con un punto critico dentro l'intervallo, per esempio $\int_{-1}^{1}\frac{dx}{x^{2/3}}$? Perché non basta la primitiva?

- Se $\int_a^{+\infty}f(x)\,dx$ converge, è vero che $f(x) \to 0$ per $x \to +\infty$? Porta un esempio o un controesempio.

- Come si usa un integrale per decidere se converge $\sum_{n=1}^\infty\frac{1}{n^\alpha}$?
