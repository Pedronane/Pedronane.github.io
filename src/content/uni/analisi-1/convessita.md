---
title: Convessità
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

Argomento di [Analisi Matematica 1](/uni/analisi-1/), capitolo 5, paragrafo 5.6, slide 58-68 di 75. Lezioni del 10/11 (<span class="src">slide 58-65, pagine 14-27</span>) e dell'11/11 (<span class="src">slide 66-68, pagine 1-4</span>). Viene dopo [Derivate](/uni/analisi-1/derivate/) e dopo De L'Hospital, già nel [ripassone 9](/uni/analisi-1/ripassone-9-rolle-lagrange-cauchy-e-de-l-hospital/). Le slide dell'11/11 dalla 69 in poi (asintoti obliqui, schema dello studio di funzione) sono un altro argomento.

> [!abstract] Per l'esame
> - **Saper enunciare**: derivata seconda e di ordine $n$, classe $C^k$; funzione convessa e concava (segmento sopra o sotto il grafico, forma con $\lambda$), convessità stretta; convessità e derivata prima (due caratterizzazioni); convessità e derivata seconda; definizione di flesso; $f''(x_0) = 0$ come condizione necessaria e non sufficiente.
> - **Saper fare**: stabilire dove una funzione è convessa o concava dal segno di $f''$; trovare i flessi e verificare il cambio di segno; usare la tangente di una funzione convessa per dimostrare una disuguaglianza; distinguere i casi in cui $f''$ non esiste nel flesso.
> - **Dove esce**: in ogni studio di funzione (punto 7 dello schema, slide 73) e nelle crocette su $x^4$, $\sqrt[3]{x}$, $x^{5/3}$ e sulla classe $C^k$. Il prof sottolinea in rosso "se esiste $f''(x_0)$" e "necessaria, non sufficiente" (slide 68) e riquadra $\ge$ e $\le$ (slide 65).

## Lezione

### Derivata seconda e derivate successive (slide 59)

(<span class="src">10/11, slide 59</span>.)

> [!abstract] Definizione (derivata seconda e di ordine $n$)
> Sia $f : (a,b) \to \mathbb{R}$ derivabile in $(a,b)$, cioè tale che in ogni $x \in (a,b)$ esista $f'(x)$. Resta definita la funzione derivata $f' : (a,b) \to \mathbb{R}$. Se $f'$ è a sua volta derivabile in $x_0 \in (a,b)$, la sua derivata si chiama **derivata seconda** di $f$ in $x_0$:
> $$
> f''(x_0) = D^2 f(x_0) = \frac{d^2 f}{dx^2}(x_0) := \lim_{x \to x_0} \frac{f'(x) - f'(x_0)}{x - x_0}.
> $$
> Iterando, se $f$ è derivabile $n$ volte in $(a,b)$ si ha la funzione derivata di ordine $n$, scritta $f^{(n)}(x)$, $D^n f(x)$ o $\frac{d^n f}{dx^n}(x)$.

**Leggila così**
- $f'$: la funzione che a ogni $x$ associa la derivata di $f$ in $x$. Per poterla derivare serve che esista in un intorno di $x_0$, non solo in $x_0$.
- Il limite: è il rapporto incrementale della funzione $f'$ (e non di $f$) nel punto $x_0$.
- $D^2 f$, $\frac{d^2 f}{dx^2}$, $f''$: tre modi di scrivere la stessa cosa. L'esponente $2$ conta quante volte si deriva.
- $f^{(n)}$: l'esponente è tra parentesi per non confonderlo con una potenza. Si ottiene derivando $f$ per $n$ volte di fila.

**Esempio** (numeri veri, non del prof). $f(x) = x^4$ nel punto $x_0 = 1$:
- $f'(x) = 4x^3$ e $f'(1) = 4$;
- il rapporto incrementale di $f'$ è $\frac{4x^3 - 4}{x - 1} = 4(x^2 + x + 1)$ per $x \neq 1$, che tende a $12$;
- quindi $f''(1) = 12$, lo stesso valore di $f''(x) = 12x^2$ calcolato in $1$.

> [!question]- Prova: quanto vale $f'''(x)$ per $f(x) = x^4$?
> $f''(x) = 12x^2$, quindi $f'''(x) = 24x$.

### Classe $C^k$ e le derivate di $\sin x$ (slide 60)

(<span class="src">10/11, slide 60</span>.)

> [!abstract] Definizione (funzione di classe $C^k$)
> Se $f : (a,b) \to \mathbb{R}$ è derivabile $k$ volte in $(a,b)$ e la derivata $f^{(k)}$ di ordine $k$ è una funzione continua in $(a,b)$, diciamo che $f$ è di **classe $C^k$** in $(a,b)$ e scriviamo $f \in C^k(a,b)$.
>
> Nota: $f \in C^k \Rightarrow \exists f^{(k)} \Rightarrow f^{(k-1)}$ continua $\Rightarrow \dots \Rightarrow f$ continua.

La derivata prima è il tasso di variazione di $f$; la seconda è il tasso di variazione di $f'$. Se la prima è una velocità, la seconda è un'accelerazione.

**Leggila così**
- $k$: un numero naturale, quante volte si deriva.
- $f^{(k)}$ continua: oltre a esistere, la derivata $k$-esima non ha salti né punti dove il limite è diverso dal valore.
- La catena di implicazioni: se esiste $f^{(k)}$, allora $f^{(k-1)}$ è derivabile, quindi continua; e così fino a $f$. Una funzione di classe $C^k$ è continua insieme a tutte le sue derivate fino all'ordine $k$.

**Esempio del prof.** $f(x) = \sin x$:
- $f'(x) = \cos x$, $f''(x) = -\sin x$, $f'''(x) = -\cos x$, $f^{(4)}(x) = \sin x$;
- poi il ciclo ricomincia, e ogni derivata è continua: $\sin x \in C^k(\mathbb{R})$ per ogni $k$.

> [!question]- Prova: se $f \in C^2(a,b)$, perché $f'$ è continua?
> Perché $f''$ esiste, quindi $f'$ è derivabile in ogni punto, e una funzione derivabile è continua.

### Esempi a mano sulla classe $C^k$ (slide 60)

(<span class="src">10/11, pagine 17-18</span>.) Il prof li scrive dopo la slide 60.

**Esempio 1 del prof.** $f(x) = x^3 \sin\frac1x$ per $x \neq 0$, con $f(0) = 0$ (il valore in $0$ non è scritto, ma serve). Annotazione in blu: per $x^\alpha \sin\frac1x$ la funzione è derivabile in $0$ se $\alpha > 1$, e per $\alpha = 2$ la derivata non è continua. La derivata per $x \neq 0$ è $\alpha x^{\alpha - 1}\sin\frac1x - x^{\alpha - 2}\cos\frac1x$ (il prof scrive $a$ al posto di $\alpha$).
- Per $x \neq 0$: $f'(x) = 3x^2 \sin\frac1x - x\cos\frac1x$.
- In $0$: $\frac{f(h) - f(0)}{h} = h^2 \sin\frac1h \to 0$ per i carabinieri ($\vert h^2 \sin\frac1h\vert \le h^2$), quindi $f'(0) = 0$.
- $\lim_{x \to 0} f'(x) = 0$, perché $\vert 3x^2 \sin\frac1x\vert \le 3x^2$ e $\vert x\cos\frac1x\vert \le \vert x\vert$. Quindi $f'$ è continua in $0$ e $f \in C^1$.
- Il prof conclude: la funzione **non è derivabile due volte** in $0$. Il rapporto incrementale di $f'$ è $\frac{f'(h) - f'(0)}{h} = 3h\sin\frac1h - \cos\frac1h$: il primo termine va a $0$, il secondo oscilla tra $-1$ e $1$, quindi il limite non esiste.

**Esempio 2 del prof.** $g(x) = \vert x^3\vert$, derivabile $k$ volte (per ogni $k$) se $x \neq 0$. In $x = 0$ si calcolano le derivate destra e sinistra:
- $g'(x) = 3x^2$ per $x > 0$ e $-3x^2$ per $x < 0$, entrambe $\to 0$: $g$ è derivabile in $0$ con derivata continua;
- $g''(x) = 6x$ per $x > 0$ e $-6x$ per $x < 0$, entrambe $\to 0$: $g$ è derivabile due volte in $0$ con derivata seconda continua;
- $g'''(x) = 6$ per $x > 0$ e $-6$ per $x < 0$: i due limiti sono diversi, quindi $g$ non è derivabile tre volte in $0$.
- Conclusione: $g \in C^2$ ma $g \notin C^3$.

Il passaggio "il limite di $g'(x)$ è $0$, quindi $g'(0) = 0$" va controllato col rapporto incrementale: $\frac{\vert h\vert^3}{h} = h\vert h\vert \to 0$. Lo stesso per $g''(0)$: $\frac{3h\vert h\vert}{h} = 3\vert h\vert \to 0$. Per $g'''$: $\frac{6\vert h\vert}{h} = \pm 6$ a seconda del segno di $h$, quindi nessun limite.

> [!question]- Prova: $x^3\sin\frac1x$ è di classe $C^1$ ma non $C^2$. Quale delle due condizioni di $C^1$ si usa in $0$?
> Si usano entrambe: la derivata esiste in $0$ ($f'(0) = 0$) ed è continua ($\lim_{x \to 0} f'(x) = 0 = f'(0)$). Per $C^2$ manca già l'esistenza di $f''(0)$.

### Significato geometrico delle derivate (slide 61)

(<span class="src">10/11, slide 61</span>.)

> [!abstract] Cosa dice la derivata seconda
> La derivata prima dà massimi e minimi (punti stazionari: $f'(x) = 0$) e intervalli di monotonia (segno di $f'(x)$). Lo studio della derivata seconda dà ulteriori informazioni sul comportamento qualitativo: riguardano la **curvatura** del grafico.

**Leggila così**
- Punti stazionari: i punti dove $f'(x) = 0$, cioè la tangente è orizzontale.
- Curvatura: quanto e da che parte il grafico si piega. La derivata seconda la misura perché dice come cambia la pendenza.

**Esempio** (numeri veri). $x^2$ e $\sqrt{x}$ su $(0, +\infty)$ sono entrambe crescenti, ma si piegano in modo opposto:
- $f(x) = x^2$ ha $f'(x) = 2x$, pendenza $2$ in $x = 1$ e $8$ in $x = 4$: cresce sempre più ripida, $f''(x) = 2 > 0$;
- $g(x) = \sqrt{x}$ ha $g'(x) = \frac{1}{2\sqrt{x}}$, pendenza $\frac12$ in $x = 1$ e $\frac14$ in $x = 4$: cresce sempre più piano, $g''(x) = -\frac{1}{4x^{3/2}} < 0$.

> [!question]- Prova: due funzioni con la stessa $f'$ nel segno hanno lo stesso grafico?
> No. $x^2$ e $\sqrt{x}$ hanno $f' > 0$ su $(0, +\infty)$ ma curvatura opposta: il segno di $f'$ non dice nulla sulla curvatura.

### Insiemi convessi ed epigrafico (slide 62)

(<span class="src">10/11, slide 62</span>.) La slide ha il disegno di un insieme $E$ convesso con due punti e il segmento, e il grafico di una $f$ su un intervallo $I$ con la zona sopra di essa colorata.

> [!abstract] Definizione (insieme convesso, epigrafico)
> Un insieme $E \subset \mathbb{R}^2$ si dice **convesso** se, comunque presi due suoi punti $p_1, p_2 \in E$, il segmento che li congiunge è tutto contenuto in $E$.
>
> Sia $f : I \to \mathbb{R}$, con $I \subset \mathbb{R}$ intervallo. L'**epigrafico** di $f$ è l'insieme $\mathrm{epi}(f) = \{(x,y) \in \mathbb{R}^2 : x \in I,\ y \ge f(x)\}$. Diremo che $f$ è **convessa** se il suo epigrafico è un insieme convesso.

**Leggila così**
- $p_1, p_2$: due punti del piano, con due coordinate ciascuno.
- Il segmento: tutti i punti $tp_1 + (1-t)p_2$ con $t \in [0,1]$ (combinazione convessa, scritta a mano dal prof). Per $t = 1$ si ha $p_1$, per $t = 0$ si ha $p_2$.
- $\mathrm{epi}(f)$: la parte di piano che sta sopra il grafico di $f$, grafico compreso, sopra l'intervallo $I$.
- La tesi: $f$ è convessa quando quella parte di piano non ha rientranze.

**Esempio del prof.** Tre disegni di insiemi **non convessi**: una forma con un'insenatura, una forma a nuvola e una stella. In ciascuno si trovano due punti il cui segmento esce dall'insieme.

**Esempio numerico.** Con $p_1 = (0,0)$, $p_2 = (4,2)$ e $t = \frac14$: $\frac14(0,0) + \frac34(4,2) = (3, \frac32)$, che sta sul segmento a tre quarti verso $p_2$.
- $f(x) = x^2$ è convessa: l'epigrafico è la parte sopra la parabola.
- $f(x) = -x^2$ non lo è: $(-1,-1)$ e $(1,-1)$ sono nell'epigrafico (infatti $-1 \ge -1$), ma il punto medio $(0,-1)$ no, perché $-1 \ge -0^2 = 0$ è falso.

> [!question]- Prova: il punto medio di $p_1 = (2,0)$ e $p_2 = (6,4)$?
> $t = \frac12$: $\frac12(2,0) + \frac12(6,4) = (4,2)$.

### Funzioni convesse e concave (slide 63)

(<span class="src">10/11, slide 63</span>.) Tre disegni: una funzione convessa (il segmento sta sopra), una concava (il segmento sta sotto), una né l'una né l'altra (il segmento attraversa il grafico).

> [!abstract] Definizione (funzione convessa e concava)
> Sia $I \subset \mathbb{R}$ un intervallo e $f : I \to \mathbb{R}$. La funzione $f$ si dice **convessa** in $I$ se
> $\forall x_1, x_2 \in I$ il segmento di estremi $(x_1, f(x_1))$ e $(x_2, f(x_2))$ sta **sopra** al grafico di $f$.
>
> La funzione $f$ si dice **concava** in $I$ se $-f$ è convessa, cioè se $\forall x_1, x_2 \in I$ il segmento di estremi $(x_1, f(x_1))$ e $(x_2, f(x_2))$ sta **sotto** al grafico di $f$.

Il prof scrive accanto "(epi($f$) convesso)": è la stessa condizione della slide 62.

**Leggila così**
- $x_1, x_2$: due punti qualunque dell'intervallo $I$.
- $(x_1, f(x_1))$ e $(x_2, f(x_2))$: i due punti del grafico sopra $x_1$ e $x_2$.
- "Sta sopra al grafico": in ogni $x$ tra $x_1$ e $x_2$ il segmento ha altezza maggiore o uguale a $f(x)$. Il segmento può toccare il grafico.
- Concava: si ribalta il grafico con $-f$ e si ripete la condizione, così il segmento sta sotto.

**Esempio.** $f(x) = x^2$ su $[-1,2]$, con $x_1 = -1$ e $x_2 = 2$:
- i punti sono $(-1,1)$ e $(2,4)$, il segmento è la retta $y = x + 2$;
- in $x = 0$ il segmento vale $2$ e il grafico vale $f(0) = 0$: il segmento sta sopra, e lo stesso accade in ogni altro punto.
- Invece $f(x) = x^3$ su $[-1,1]$ non è né convessa né concava: il segmento da $(-1,-1)$ a $(1,1)$ è $y = x$, che in $x = \frac12$ vale $\frac12$ contro $f(\frac12) = \frac18$ (sta sopra) e in $x = -\frac12$ vale $-\frac12$ contro $-\frac18$ (sta sotto).

> [!question]- Prova: $\sin x$ su $[0,\pi]$ è convessa o concava?
> Concava: il grafico è un arco in su, ogni segmento tra due suoi punti sta sotto al grafico.

### Convessità con $\lambda$ e convessità stretta (slide 63, pagine a mano)

(<span class="src">10/11, pagine 22-24</span>.) Il prof riscrive la definizione con una formula, dopo la slide 63.

> [!abstract] Convessità con $\lambda$ (prof a mano, 10/11)
> $f$ è **convessa** se $\forall \lambda \in [0,1]$ e $\forall x_1, x_2$ vale
> $$
> \lambda f(x_1) + (1-\lambda) f(x_2) \ge f(\lambda x_1 + (1-\lambda) x_2).
> $$
> $f$ è **strettamente convessa** se $\forall \lambda \in (0,1)$ vale la disuguaglianza stretta $>$.

Correzione: per la convessità stretta serve anche $x_1 \neq x_2$. Se $x_1 = x_2$ i due membri sono uguali e la disuguaglianza stretta non può valere.

**Leggila così**
- $\lambda$: un numero tra $0$ e $1$, il "peso" dato a $x_1$.
- $\lambda x_1 + (1-\lambda)x_2$: un punto tra $x_1$ e $x_2$. Con $\lambda = \frac12$ è il punto medio.
- $\lambda f(x_1) + (1-\lambda)f(x_2)$: l'altezza del segmento sopra quel punto.
- $f(\lambda x_1 + (1-\lambda)x_2)$: l'altezza del grafico sopra lo stesso punto. La formula dice di nuovo "il segmento sta sopra".
- Nel disegno del prof con $\lambda = \frac12$: sopra $\frac{x_1 + x_2}{2}$ il segmento vale $\frac12 f(x_1) + \frac12 f(x_2)$ e il grafico vale $f\big(\frac{x_1+x_2}{2}\big)$, più in basso.

**Esempio.** $f(x) = x^2$, $x_1 = 0$, $x_2 = 2$, $\lambda = \frac14$:
- il punto è $\frac14 \cdot 0 + \frac34 \cdot 2 = \frac32$;
- il segmento vale $\frac14 \cdot 0 + \frac34 \cdot 4 = 3$;
- il grafico vale $f(\frac32) = \frac94$, e $3 > \frac94$.

**Funzione affine** (osservazione del prof). $f(x) = ax + b$ è **sia concava che convessa**, perché nella formula vale l'uguaglianza: con $f(x) = 2x + 1$, $x_1 = 0$, $x_2 = 3$, $\lambda = \frac13$ il punto è $2$, il segmento vale $\frac13 \cdot 1 + \frac23 \cdot 7 = 5$ e $f(2) = 5$. Non è strettamente convessa né strettamente concava.

> [!question]- Prova: $f(x) = \vert x\vert$ è strettamente convessa?
> No. Su $[1,2]$ il grafico è un segmento di retta, quindi per $x_1 = 1$, $x_2 = 2$ la disuguaglianza è un'uguaglianza. È convessa ma non strettamente.

### Convessità e rapporti incrementali (slide 63, pagina a mano)

(<span class="src">10/11, pagina 25</span>.)

> [!abstract] Caratterizzazione equivalente della convessità (prof a mano, 10/11)
> Sia $f : [a,b] \to \mathbb{R}$ e $a \le x_1 < x_2 < x_3 \le b$. $f$ è convessa se e solo se
> $$
> \frac{f(x_2) - f(x_1)}{x_2 - x_1} \le \frac{f(x_3) - f(x_2)}{x_3 - x_2}.
> $$
> Se $f$ è derivabile, il primo rapporto vale $f'(\xi)$ con $\xi \in (x_1, x_2)$.

Il prof scrive $x_2 - x_2$ al denominatore di sinistra: è un refuso, deve essere $x_2 - x_1$. Scrive anche solo il primo $\xi$; per il secondo rapporto il teorema di Lagrange dà $f'(\xi')$ con $\xi' \in (x_2, x_3)$ e quindi $\xi < \xi'$.

**Leggila così**
- $x_1 < x_2 < x_3$: tre punti in fila nell'intervallo, "per ogni terna".
- Il primo rapporto: la pendenza della retta per $(x_1, f(x_1))$ e $(x_2, f(x_2))$.
- Il secondo: la pendenza della retta per $(x_2, f(x_2))$ e $(x_3, f(x_3))$.
- La tesi: in una funzione convessa le pendenze delle corde crescono andando verso destra. Con Lagrange è lo stesso fatto di $f'$ crescente, che la slide 64 enuncia.

**Esempio.** $f(x) = x^2$ con $x_1 = 0$, $x_2 = 1$, $x_3 = 3$: la prima pendenza è $\frac{1 - 0}{1 - 0} = 1$, la seconda $\frac{9 - 1}{3 - 1} = 4$, e $1 \le 4$. Per $f(x) = x^3$ con $x_1 = -2$, $x_2 = -1$, $x_3 = 0$: $\frac{-1 + 8}{1} = 7$ contro $\frac{0 + 1}{1} = 1$, e $7 \le 1$ è falso. Quindi $x^3$ non è convessa su $[-2,0]$.

> [!question]- Prova: se le pendenze delle corde diminuiscono andando a destra, la funzione com'è?
> Concava: è la condizione opposta, che si ottiene applicando la caratterizzazione a $-f$.

### Convessità e derivata prima (slide 64)

(<span class="src">10/11, slide 64</span>.) Il prof sottolinea in verde "se $f$ è derivabile". La figura mostra una parabola convessa con la tangente in $x_0$ sotto il grafico.

> [!abstract] Teorema (convessità e derivata prima)
> Sia $f : (a,b) \to \mathbb{R}$. Se $f$ è derivabile in $(a,b)$, allora
> $$
> f \text{ convessa} \iff f' \text{ è monotona crescente in } (a,b) \iff f(x) \ge f(x_0) + f'(x_0)(x - x_0) \quad \forall x, x_0 \in (a,b).
> $$
>
> Osservazioni: 1) la seconda condizione dice che il grafico di una funzione convessa è sempre al di sopra della retta tangente. 2) Vale anche: $f$ strettamente convessa $\iff$ $f'$ è monotona strettamente crescente.

**Leggila così**
- "Monotona crescente": nel linguaggio del corso $x < y \Rightarrow f'(x) \le f'(y)$. Se la disuguaglianza è stretta si dice "strettamente".
- $f(x_0) + f'(x_0)(x - x_0)$: l'equazione della retta tangente al grafico in $x_0$, calcolata in $x$.
- $\forall x, x_0$: la tangente può essere presa in qualunque punto, e il grafico la sta sopra ovunque.
- La tesi: per una $f$ derivabile le tre condizioni sono la stessa cosa, e si può passare dall'una all'altra.

**Esempio.** $f(x) = x^2$, $f'(x) = 2x$ è crescente, quindi $f$ è convessa. Tangente in $x_0 = 2$: $4 + 4(x - 2) = 4x - 4$, e $x^2 \ge 4x - 4$ equivale a $(x-2)^2 \ge 0$. Al contrario $f(x) = x^3$ su $(-1,1)$ ha $f'(x) = 3x^2$ che scende su $(-1,0)$: non è crescente, quindi $f$ non è convessa (come si vede già dalla slide 63).

> [!question]- Prova: l'ipotesi "derivabile" a cosa serve?
> Senza derivabilità non esiste $f'$ né la tangente, quindi due delle tre condizioni non hanno senso. $\vert x\vert$ è convessa ma in $0$ non ha tangente.

### Convessità e derivata seconda (slide 65)

(<span class="src">10/11, slide 65</span>.) Il prof sottolinea "derivabile due volte" e riquadra $\ge$ e $\le$ (★ del prof).

> [!abstract] Teorema (convessità e derivata seconda)
> Sia $f : (a,b) \to \mathbb{R}$. Se $f$ è derivabile due volte in $(a,b)$, allora
> $$
> f \text{ convessa} \iff f''(x) \ge 0 \quad \forall x \in (a,b), \qquad f \text{ concava} \iff f''(x) \le 0 \quad \forall x \in (a,b).
> $$
>
> Osservazioni: 1) il teorema segue dal precedente col test di monotonia applicato a $f'$: dato che $f$ è derivabile due volte, $f'$ monotona crescente $\iff f'' \ge 0$. 2) Nel caso di disuguaglianza stretta vale $f''(x) > 0\ \forall x \Rightarrow f$ strettamente convessa. L'implicazione inversa non vale (controesempio: $f(x) = x^4$).

**Leggila così**
- $f''(x) \ge 0$ ovunque in $(a,b)$: la derivata seconda non è mai negativa, cioè la pendenza non scende mai.
- Il $\ge$ riquadrato: la derivata seconda può annullarsi in qualche punto e la funzione restare convessa.
- La seconda osservazione: con $>$ si ottiene la convessità stretta, ma una funzione strettamente convessa può avere $f''(x_0) = 0$ in un punto.

**Esempio.** $f(x) = x^4$:
- $f''(x) = 12x^2 \ge 0$ ovunque, quindi $f$ è convessa su $\mathbb{R}$;
- $f''(0) = 0$, quindi l'ipotesi $f'' > 0$ non vale, ma $f'(x) = 4x^3$ è strettamente crescente, e per la slide 64 $f$ è strettamente convessa.

> [!note]- Dimostrazione (osservazione 1 della slide)
> Per la slide 64, $f$ è convessa se e solo se $f'$ è monotona crescente in $(a,b)$. Se $f$ è derivabile due volte, $f'$ è derivabile e vale il test di monotonia: una funzione derivabile in un intervallo è crescente se e solo se ha derivata $\ge 0$. Applicato a $f'$: $f'$ è monotona crescente se e solo se $f'' \ge 0$ in $(a,b)$. Per la concavità si applica tutto a $-f$.

> [!question]- Prova: $f(x) = x^3$ su $\mathbb{R}$ è convessa, concava o nessuna delle due?
> $f''(x) = 6x$ cambia segno: negativa per $x < 0$, positiva per $x > 0$. Né convessa né concava su $\mathbb{R}$; è concava su $(-\infty,0)$ e convessa su $(0,+\infty)$.

### Esempi: $a^x$ e $\log_a x$ (slide 66)

(<span class="src">11/11, slide 66</span>.)

> [!abstract] Esempi (slide 66)
> Il teorema precedente ci dice che lo studio del segno della derivata seconda dà informazioni sulla convessità e concavità di una funzione.
>
> $f(x) = a^x$ con $a > 0$, $a \neq 1$: $f'(x) = a^x \log a$ e $f''(x) = a^x (\log a)^2 > 0$, quindi $f$ è strettamente convessa. Usando la convessità di $e^x$ e dato che la tangente al suo grafico in $x = 0$ è la retta $y = 1 + x$, otteniamo $e^x \ge 1 + x$ per ogni $x \in \mathbb{R}$.
>
> $f(x) = \log_a x$ con $a > 0$, $a \neq 1$: $f'(x) = \frac{1}{x\log a}$ e $f''(x) = -\frac{1}{x^2 \log a}$, che è $> 0$ (convessa) se $0 < a < 1$ e $< 0$ (concava) se $a > 1$.

**Leggila così**
- $a^x (\log a)^2 > 0$: $a^x$ è positivo, e $(\log a)^2$ è un quadrato diverso da $0$ perché $a \neq 1$.
- La tangente di $e^x$ in $x = 0$: $f(0) = 1$ e $f'(0) = 1$, quindi $y = 1 + 1 \cdot (x - 0) = 1 + x$. La slide 64 dice che il grafico sta sopra la tangente, da cui $e^x \ge 1 + x$.
- $\log_a x$ è definita per $x > 0$. Il segno di $f''$ è quello di $-\frac{1}{\log a}$, perché $x^2 > 0$: se $a > 1$ si ha $\log a > 0$ e $f'' < 0$, se $0 < a < 1$ si ha $\log a < 0$ e $f'' > 0$.

**Esempio.** $3^x$ ha $f''(x) = 3^x(\log 3)^2 > 0$. $\log_2 x$ è concava (per $a = 2 > 1$), $\log_{1/2} x$ è convessa.

> [!question]- Prova: da $e^x \ge 1 + x$ che disuguaglianza segue in $x = 1$?
> $e \ge 2$.

### Punti di flesso, la definizione (slide 67)

(<span class="src">11/11, slide 67</span>, esempio a mano alla <span class="src">pagina 3</span>.) La figura mostra un grafico che attraversa la sua tangente (rossa) in $x_0$.

> [!abstract] Definizione (punto di flesso)
> Sia $f : (a,b) \to \mathbb{R}$, $x_0 \in (a,b)$. Supponiamo che $f$ sia derivabile in $x_0$, oppure che “$f'(x_0) = \pm\infty$". Il punto $x_0$ si dice **punto di flesso** se esiste un intorno destro $(x_0, x_0 + \delta)$ di $x_0$ in cui $f$ è convessa, ed esiste un intorno sinistro $(x_0 - \delta, x_0)$ di $x_0$ in cui $f$ è concava (o viceversa).
>
> Osservazioni: 1) per definizione, in un punto di flesso esiste la retta tangente al grafico (eventualmente verticale). 2) Il grafico di $f$ attraversa la retta tangente in $(x_0, f(x_0))$.

Il prof aggiunge a mano: “$\exists \delta > 0$ tale che" davanti a entrambi gli intorni, "cambio di convessità in $x_0$" accanto ai due elenchi, e "oppure $\lim f'(x) = \pm\infty$" accanto all'ipotesi.

**Leggila così**
- $f$ derivabile in $x_0$: allora esiste una tangente non verticale.
- $f'(x_0) = \pm\infty$: la scrittura va letta come il limite del rapporto incrementale uguale a $\pm\infty$. Il prof la riscrive col limite di $f'(x)$: nell'esempio sotto le due letture danno lo stesso risultato. In questo caso la tangente è verticale.
- $\delta$: un numero positivo, abbastanza piccolo da stare dentro $(a,b)$.
- "O viceversa": si può passare da concava a convessa oppure da convessa a concava.
- La tesi: un flesso è un punto con tangente (anche verticale) dove la convessità cambia.

**Esempio del prof (pagina 3).** $f(x) = \sqrt[3]{x}$, il cui grafico è sotto l'asse $x$ a sinistra, sopra a destra, con tangente verticale in $0$ (disegnata in rosso):
- per $x \neq 0$, $f'(x) = \frac{1}{3x^{2/3}}$, che tende a $+\infty$ per $x \to 0$: tangente verticale;
- $f''(x) = -\frac{2}{9x^{5/3}}$, positiva per $x < 0$ (convessa) e negativa per $x > 0$ (concava);
- quindi $0$ è un flesso a tangente verticale.

> [!question]- Prova: $x^3$ ha un flesso in $0$? Che tangente ha?
> Sì: $f''(x) = 6x$ è negativa a sinistra e positiva a destra (concava poi convessa). La tangente è $y = 0$, l'asse $x$, che il grafico attraversa in $0$.

### Flesso senza derivata seconda (slide 68)

(<span class="src">11/11, slide 68</span>.)

> [!abstract] Osservazione (slide 68)
> Non è detto che esista la derivata seconda in un punto di flesso: ad esempio $f(x) = \sqrt[3]{x^5}$.

**Leggila così**
- La definizione di flesso chiede solo che esista la tangente e che la convessità cambi. Non nomina $f''$.
- Dunque nel flesso $f''(x_0)$ può mancare.

**Esempio del prof.** $f(x) = \sqrt[3]{x^5} = x^{5/3}$, con $f'(x) = \frac53\sqrt[3]{x^2}$ e $f''(x) = \frac{10}{9}\cdot\frac{1}{\sqrt[3]{x}}$ per $x \neq 0$:
- in $0$: $f'(0) = \lim_{h \to 0} h^{2/3} = 0$, quindi $f$ è derivabile e la tangente è orizzontale;
- $f''(x)$ è negativa per $x < 0$ (concava) e positiva per $x > 0$ (convessa): il segno cambia;
- ma il rapporto incrementale di $f'$ è $\frac{f'(h) - 0}{h} = \frac53 h^{-1/3}$, che va a $\pm\infty$: $f''(0)$ non esiste.
- Quindi $0$ è un flesso senza derivata seconda.

> [!question]- Prova: da $f''(x_0)$ che non esiste si può concludere che $x_0$ non è un flesso?
> No. $x^{5/3}$ ha un flesso in $0$ e $f''(0)$ non esiste.

### Flesso e derivata seconda, il teorema (slide 68)

(<span class="src">11/11, slide 68</span>.) Il prof sottolinea in rosso "Se esiste $f''(x_0)$" e "necessaria, non sufficiente", e scrive in rosso a mano l'esempio $f(x) = x^4$.

> [!abstract] Teorema (flesso e derivata seconda)
> Sia $x_0$ un punto di flesso per $f$. Se esiste $f''(x_0)$, allora $f''(x_0) = 0$.
>
> Per trovare i punti di flesso di una funzione due volte derivabile possiamo cercare i punti in cui $f''$ si annulla. Questa è solo una condizione necessaria, non sufficiente: ci possono essere punti in cui $f''$ si annulla ma che non sono punti di flesso.

**Leggila così**
- "Se esiste $f''(x_0)$": l'ipotesi. Senza, il teorema non dice nulla (si veda $x^{5/3}$).
- $f''(x_0) = 0$: la tesi. È una condizione necessaria, cioè un flesso con $f''$ definita deve passarci.
- Non sufficiente: $f''(x_0) = 0$ non basta per dire "flesso". Si guarda il segno di $f''$ a destra e a sinistra: serve il cambio di segno.

**Esempio del prof.** $f(x) = x^4$: $f''(x) = 12x^2$ si annulla in $0$ ma resta $\ge 0$ ai due lati, quindi $f$ è convessa su tutto $\mathbb{R}$ e $0$ non è un flesso. Un caso che invece funziona: $f(x) = x^3$ con $f''(x) = 6x$, che si annulla in $0$ e cambia segno.

> [!note]- Dimostrazione (slide 68)
> Se $f$ è concava in $(x_0 - \delta, x_0)$, per la slide 64 $f'$ è decrescente lì. Se è convessa in $(x_0, x_0 + \delta)$, $f'$ è crescente lì. Poiché $f''(x_0)$ esiste, $f'$ è derivabile in $x_0$ e quindi continua in $x_0$: passando al limite nelle disuguaglianze di monotonia, $f'(x_0)$ sta sotto i valori di destra e sotto quelli di sinistra. Quindi $f'$ ha in $x_0$ un punto di minimo (con i ruoli scambiati, di massimo). Per ipotesi $f'$ è derivabile in $x_0$, e il teorema di Fermat applicato a $f'$ dà $f''(x_0) = 0$.
>
> La slide lascia implicito che $f'$ deve esistere in un intorno di $x_0$ (altrimenti $f''(x_0)$ non è definita).

> [!question]- Prova: $f(x) = x^4$ ha $f''(0) = 0$. Perché $0$ non è un flesso?
> Perché $f''(x) = 12x^2 \ge 0$ ai due lati di $0$: $f$ è convessa da entrambe le parti e la convessità non cambia.

## Dal libro

Integrazioni dal testo di Bramanti, Pagani, Salsa, *Analisi matematica 1*, cap. 4, §5 e §6. Il lessico e le dimostrazioni del prof restano quelli sopra; qui c'è ciò che le slide saltano.

### Curvatura e cerchio osculatore (libro, p. 195-196)

> [!abstract] Significato geometrico di $f''$
> Se $f(0) = f'(0) = 0$ e $f''(0) > 0$, tra le semicirconferenze $y = R - \sqrt{R^2 - x^2}$ (centro sull'asse $y$, tangenti all'asse $x$ nell'origine) ce n'è una sola con la stessa derivata seconda di $f$ in $0$, cioè quella di raggio $R$ con
> $$
> f''(0) = \frac{1}{R}.
> $$
> In un punto $x$ qualunque il cerchio che meglio approssima il grafico ha raggio $R(x)$ dato da
> $$
> \frac{1}{R(x)} = \frac{\vert f''(x)\vert}{\left(1 + f'(x)^2\right)^{3/2}}.
> $$
> Il numero $1/R$ si chiama curvatura del grafico, $R$ raggio di curvatura.

**Leggila così**
- La derivata prima è la pendenza, la derivata seconda è la velocità con cui la pendenza cambia: misura quanto il grafico si allontana da una retta.
- $y = R - \sqrt{R^2 - x^2}$ è la metà inferiore di una circonferenza di raggio $R$ e centro $(0, R)$. Ha $y(0) = 0$ e $y'(0) = 0$ per ogni $R$, quindi tutte queste circonferenze hanno la tangente di $f$ in $0$; $R$ si sceglie per far coincidere anche la derivata seconda.
- Si ha $y'(x) = \dfrac{x}{\sqrt{R^2 - x^2}}$ e $y''(x) = \dfrac{R^2}{(R^2 - x^2)^{3/2}}$, quindi $y''(0) = \dfrac{R^2}{R^3} = \dfrac1R$.
- Nel caso generale compare $(1 + f'^2)^{3/2}$ perché la tangente non è più orizzontale: si ruota il sistema di riferimento e la pendenza $f'$ entra nel denominatore.

**Esempio (libro, p. 196).** Per la parabola $y = ax^2$ è $y' = 2ax$ e $y'' = 2a$, quindi $\dfrac1{R(x)} = \dfrac{2\vert a\vert}{(1 + 4a^2x^2)^{3/2}}$. Con $a = 1$: nel vertice $x = 0$ la curvatura è $2$ e $R = \frac12$; in $x = 1$ è $\dfrac{2}{5^{3/2}} \approx 0.179$ e $R \approx 5.59$. La curvatura è massima nel vertice e decresce allontanandosi.

> [!question]- Prova: quanto vale la curvatura di $y = x^2$ nel vertice?
> $f''(0) = 2$ con $f'(0) = 0$, quindi $1/R = 2$ e il cerchio osculatore ha raggio $\frac12$.

### Convessità e continuità (libro, Teor. 4.10, p. 198)

> [!abstract] Teorema (libro)
> Una funzione convessa (o concava) su un intervallo $I$ è continua in ogni punto interno di $I$. Inoltre ha derivata destra e derivata sinistra in ogni punto interno di $I$.

**Leggila così**
- La definizione di convessità non chiede né continuità né derivabilità: è una condizione sulle corde. Il teorema dice che le corde bastano a escludere i salti all'interno.
- I soli comportamenti irregolari permessi sono i punti angolosi all'interno (derivata destra diversa dalla sinistra, come $\vert x\vert$ in $0$) e le discontinuità agli estremi dell'intervallo, se l'intervallo è chiuso.
- Se $I$ è aperto, una funzione convessa è sempre continua.

**Esempio (libro, fig. 4.39 b).** Su $[0,1]$ sia $f(0) = 1$ e $f(x) = 0$ per $x \in (0,1]$. Il segmento che unisce $(0,1)$ a un punto $(x_2, 0)$ sta sopra il grafico, e due punti con ascisse entrambe positive danno un segmento sull'asse $x$. Quindi $f$ è convessa su $[0,1]$ ma non continua in $0$, estremo dell'intervallo.

> [!question]- Prova: una funzione convessa su $\mathbb{R}$ può avere un salto?
> No. $\mathbb{R}$ non ha estremi, quindi ogni punto è interno e per il teorema $f$ è continua ovunque.

### Le potenze $x^\alpha$ (libro, p. 199)

> [!abstract] Convessità delle potenze con esponente reale
> Per $x > 0$ è $f(x) = x^\alpha$, $f'(x) = \alpha x^{\alpha-1}$, $f''(x) = \alpha(\alpha-1)x^{\alpha-2}$. Poiché $x^{\alpha-2} > 0$, il segno di $f''$ è quello di $\alpha(\alpha-1)$. Quindi $x^\alpha$ è convessa in $(0,+\infty)$ se $\alpha > 1$ oppure $\alpha < 0$, concava se $0 < \alpha < 1$, e per $\alpha = 0, 1$ è una retta.

**Leggila così**
- $\alpha(\alpha-1) > 0$ quando i due fattori hanno lo stesso segno: $\alpha > 1$ (entrambi positivi) oppure $\alpha < 0$ (entrambi negativi).
- Il libro tratta nello stesso modo $a^x$ (convessa per ogni $a > 0$, $a \neq 1$) e $\log_a x$, già nella slide 66.

**Esempio.** $\sqrt x$ ($\alpha = \frac12$) è concava: sta sotto la sua tangente in $x_0 = 1$, che è $y = 1 + \frac12(x-1)$. Si ottiene $\sqrt x \le \dfrac{1+x}{2}$ per $x > 0$. Per $\dfrac1x$ ($\alpha = -1$, $\alpha(\alpha-1) = 2 > 0$) la funzione è convessa e sta sopra la tangente in $1$: $\dfrac1x \ge 2 - x$ per $x > 0$.

> [!question]- Prova: $x^{3/2}$ è convessa o concava su $(0,+\infty)$?
> $\alpha = \frac32 > 1$, quindi convessa: $\alpha(\alpha-1) = \frac34 > 0$.

### Il triangolo: corde e tangenti insieme (libro, p. 199-200)

> [!abstract] Osservazione (libro)
> Una funzione derivabile convessa sta sopra le sue tangenti e sotto le sue corde. Quindi, presi due punti $A = (x_1, f(x_1))$ e $B = (x_2, f(x_2))$ del grafico, il tratto di grafico tra $A$ e $B$ è contenuto nel triangolo che ha per lati la corda $AB$ e le due tangenti in $A$ e in $B$.

**Leggila così**
- Sopra le tangenti: teorema della slide 64. Sotto la corda: definizione della slide 63. Messe insieme danno una finestra in cui il grafico deve stare.
- Serve a localizzare dove due curve si incontrano, o a stimare un valore, senza conoscere la funzione esattamente.

**Esempio.** $f(x) = e^x$ tra $x_1 = 0$ e $x_2 = 1$. La tangente in $0$ è $y = 1 + x$, la tangente in $1$ è $y = ex$, la corda è $y = 1 + (e-1)x$. Per $x \in [0,1]$ vale
$$
\max\{1 + x,\ ex\} \le e^x \le 1 + (e-1)x.
$$
In $x = \frac12$: $1.5 \le e^{1/2} \le 1.859$, e il valore vero è $1.6487$.

> [!question]- Prova: dove sta il grafico di una funzione convessa rispetto alle tangenti e alle corde?
> Sopra ogni tangente e sotto ogni corda.

### Il grafico attraversa la tangente nel flesso (libro, Teor. 4.14, p. 200-201)

> [!abstract] Teorema (libro)
> Se $f$ è derivabile in $(a,b)$ e $x_0 \in (a,b)$ è un punto di flesso, il grafico di $f$ attraversa la sua retta tangente in $(x_0, f(x_0))$: da un lato del punto sta sotto la tangente, dall'altro sta sopra.

> [!note]- Dimostrazione (libro, p. 201)
> Per definizione di flesso esiste $h > 0$ tale che $f$ è concava in $(x_0 - h, x_0)$ e convessa in $(x_0, x_0 + h)$ (oppure il contrario; trattiamo questo caso). Sia $r(x) = f(x_0) + f'(x_0)(x - x_0)$ la retta tangente in $x_0$, che esiste perché $f$ è derivabile.
> - Su $(x_0 - h, x_0)$ la funzione è concava e derivabile, quindi per il teorema sulla convessità e le tangenti sta sotto ogni sua tangente, in particolare sotto $r$: $f(x) \le r(x)$.
> - Su $(x_0, x_0 + h)$ la funzione è convessa e derivabile, quindi sta sopra ogni sua tangente: $f(x) \ge r(x)$.
> La retta $r$ è la tangente nell'estremo $x_0$ dei due intervalli, non in un punto interno, e il libro la usa senza commento. Lo si giustifica così sul lato sinistro: $f$ è continua in $x_0$ perché derivabile, quindi la concavità vale su $(x_0 - h, x_0]$. Per $x < t < x_0$ le pendenze delle corde che arrivano in $x_0$ decrescono col punto di partenza, dunque $\frac{f(x_0) - f(x)}{x_0 - x} \ge \frac{f(x_0) - f(t)}{x_0 - t}$. Per $t \to x_0$ il secondo membro tende a $f'(x_0)$, quindi $f(x_0) - f(x) \ge f'(x_0)(x_0 - x)$, cioè $f(x) \le r(x)$. Il lato destro è simmetrico.
>
> Il grafico passa quindi da sotto a sopra la retta $r$ in $x_0$, cioè la attraversa. Nel caso opposto (convessa a sinistra, concava a destra) i due versi sono scambiati.

**Leggila così**
- La slide 67 mette l'attraversamento come osservazione senza prova. Qui si vede perché: il flesso divide due zone di convessità opposta, e in ognuna il grafico sta da un lato della tangente.
- Nel flesso a tangente verticale, come $\sqrt[3]{x}$ in $0$, il grafico attraversa ugualmente la tangente, che è l'asse $y$; il teorema sopra assume però $f$ derivabile, quindi non lo copre e lì si verifica a mano (libro, p. 201).

**Esempio (libro, p. 201).** $f(x) = x^3$: $f''(x) = 6x$ cambia segno in $0$, la tangente è $y = 0$ e il grafico sta sotto per $x < 0$ e sopra per $x > 0$.

> [!question]- Prova: in un flesso il grafico sta tutto da una parte della tangente?
> No. Per il teorema la attraversa: sta da un lato a sinistra e dall'altro a destra.

### Due flessi del libro: $e^{-x^2}$ e $x\vert x\vert$ (libro, p. 201)

**Esempio $e^{-x^2}$.** $f'(x) = -2xe^{-x^2}$, $f''(x) = e^{-x^2}(4x^2 - 2)$. Il fattore $e^{-x^2}$ è positivo, quindi $f'' \ge 0$ quando $4x^2 \ge 2$, cioè $x \le -\frac1{\sqrt2}$ o $x \ge \frac1{\sqrt2}$. La funzione è convessa fuori da $\left(-\frac1{\sqrt2}, \frac1{\sqrt2}\right)$ e concava dentro, quindi ha due flessi in $x = \pm\frac1{\sqrt2}$, con pendenza della tangente
$$
f'\!\left(\pm\tfrac1{\sqrt2}\right) = \mp\sqrt2\, e^{-1/2} = \mp\sqrt{\tfrac2e} \approx \mp 0.858.
$$

**Esempio $x\vert x\vert$.** Per $x > 0$ è $x^2$, convessa. Per $x < 0$ è $-x^2$, concava. In $0$ la derivata esiste e vale $0$ (rapporto incrementale $\frac{h\vert h\vert}{h} = \vert h\vert \to 0$), quindi $0$ è un flesso. La derivata prima è $2\vert x\vert$, che in $0$ non è derivabile: $f''(0)$ non esiste. È un secondo esempio di flesso senza derivata seconda, accanto a $x^{5/3}$ della slide 68.

> [!question]- Prova: in quali punti $e^{-x^2}$ ha i flessi e quanto vale la pendenza lì?
> $x = \pm\frac1{\sqrt2}$, con pendenza $\mp\sqrt{2/e}$.

### Convessità nello studio di funzione (libro, p. 202-204)

> [!abstract] Quando conviene calcolare $f''$
> Il libro mette la derivata seconda all'ultimo posto dello schema (punto 9): serve a decidere concavità, convessità e flessi. Avverte che in molti casi $f''$ è troppo complicata per trovarne gli zeri; allora non si calcola, perché limiti, stime asintotiche e derivata prima dicono già abbastanza sull'andamento.

**Esempio (libro, p. 203-204).** $f(x) = e^{-\vert x\vert}\sqrt{x^2 - 5x + 6}$, definita per $x \le 2$ o $x \ge 3$. Il libro, senza calcolare $f''$, ricava dal grafico che ci sono due flessi, uno in $(0,2)$ e uno in $(3,+\infty)$: in $(0,2)$ la pendenza $f'$ parte da un valore finito in $0^+$ e va a $-\infty$ in $2^-$ (tangente verticale), e per andare a $-\infty$ deve aver prima smesso di crescere: la concavità cambia. Un controllo numerico con sympy conferma i due cambi di segno di $f''$, uno vicino a $x \approx 1.85$ e uno vicino a $x \approx 4.64$ (verificato da me, non dal libro).

> [!question]- Prova: quando si evita di calcolare $f''$ in uno studio di funzione?
> Quando l'espressione è troppo complessa per risolvere $f'' = 0$ e il comportamento del grafico (limiti, asintoti, segno di $f'$) permette già di dedurre dove cambia la concavità.

## Esercizi tipo esame

In una pagina a parte, dal più facile al livello del 30: [Convessità (esercizi)](/uni/analisi-1/convessita-esercizi/). Lo studio completo di funzione, che usa $f''$, sta nell'argomento successivo.

## Errori tipici

- Concludere “$f''(x_0) = 0$, quindi flesso": serve il cambio di segno di $f''$. $x^4$ ha $f''(0) = 0$ ed è convessa ovunque.
- Concludere "non esiste $f''(x_0)$, quindi non è un flesso": $x^{5/3}$ è un flesso e $f''(0)$ non esiste.
- Scambiare le implicazioni sulla stretta: $f'' > 0 \Rightarrow$ strettamente convessa, ma non il viceversa ($x^4$).
- Dire che $f \in C^1$ basta per avere $f''$: $x^3\sin\frac1x$ è $C^1$ e non è derivabile due volte in $0$.
- Dedurre “$f$ convessa" perché $f'' \ge 0$ in due intervalli separati da un punto dove $f$ non è derivabile: la convessità vale su un intervallo, e la funzione deve avere $f'$ crescente su tutto l'intervallo (vedi l'esercizio con $x^{2/3}(x-5)$ nella pagina degli esercizi).
- Confondere "sopra" e "sotto": convessa è segmento sopra il grafico, e quindi grafico sopra la tangente.
- Dimenticare $x_1 \neq x_2$ nella definizione di convessità stretta con $\lambda$.
- Dire “$\log_a x$ è concava" senza guardare $a$: è convessa per $0 < a < 1$.

## Domande

- Definisci la derivata seconda $f''(x_0)$ e la classe $C^k(a,b)$. Cosa implica $f \in C^k$ sulle derivate di ordine minore?

- Dai un esempio di funzione di classe $C^1$ ma non derivabile due volte in $0$, e uno di funzione $C^2$ ma non $C^3$.

- Definisci funzione convessa e concava con il segmento, poi con $\lambda$. Che cambia per la convessità stretta?

- Una funzione affine è convessa, concava, strettamente convessa? Perché?

- Enuncia il teorema convessità e derivata prima, con tutte le equivalenze. Che ipotesi ha, e cosa dice sulla retta tangente?

- Enuncia il teorema convessità e derivata seconda. A cosa serve l'ipotesi "derivabile due volte" e perché il teorema ha $\ge$ e non $>$?

- Se $f'' > 0$ in $(a,b)$, che cosa si può dire? Vale l'inverso? Dai il controesempio.

- Definisci punto di flesso. Che ipotesi serve su $f$ in $x_0$ e cosa vuol dire $f'(x_0) = \pm\infty$? Dai l'esempio con tangente verticale.

- Enuncia il teorema sui flessi e la derivata seconda. Perché "se esiste $f''(x_0)$"? Dai un esempio di flesso senza $f''$ e uno di $f''(x_0) = 0$ senza flesso.

- Come si impostano i flessi di una funzione due volte derivabile?

- Per quali $a$ la funzione $\log_a x$ è convessa? E $a^x$?

- Come si usa la convessità di $e^x$ per ottenere $e^x \ge 1 + x$?

- Come si legge la derivata seconda come curvatura? Scrivi la formula del raggio di curvatura $R(x)$ e calcolala per $y = ax^2$.

- Cosa dice il teorema di continuità delle funzioni convesse? Dove può essere discontinua una funzione convessa su $[a,b]$? Cosa cambia se l'intervallo è aperto?

- Per quali $\alpha$ la funzione $x^\alpha$ è convessa su $(0,+\infty)$? E concava? Perché il segno è quello di $\alpha(\alpha-1)$?

- In una funzione derivabile convessa tra due punti $A$ e $B$ del grafico, quale regione contiene il grafico? Come si usa per stimare $e^{1/2}$?

- Enuncia il teorema sul grafico di $f$ vicino a un flesso rispetto alla retta tangente. Che ipotesi usa?

- Trova i flessi di $e^{-x^2}$ e dì quanto valgono le pendenze delle tangenti. Perché $x\vert x\vert$ ha un flesso in $0$ pur non avendo $f''(0)$?
