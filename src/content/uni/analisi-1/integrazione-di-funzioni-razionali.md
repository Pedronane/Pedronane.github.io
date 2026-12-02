---
title: Integrazione di funzioni razionali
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

Argomento di [Analisi Matematica 1](/uni/analisi-1/), capitolo 7 «Integrali», paragrafo 7.5 (calcolo di integrali indefiniti). Viene dopo [Primitive e integrazione](/uni/analisi-1/primitive-e-integrazione/) e prima di [Integrazione di funzioni trigonometriche e irrazionali](/uni/analisi-1/integrazione-di-funzioni-trigonometriche-e-irrazionali/).

> [!warning] Nota scritta dal libro, non dalle slide
> Il prof non ha ancora fatto questo argomento a lezione (ultima lezione: 1/12, ferma all'integrazione per parti). Tutto quello che segue viene dal libro di testo (Bramanti-Pagani-Salsa, *Analisi matematica 1*, cap. 6, par. 5.2, p. 273-277), citato come «libro, p. N». Quando arrivano le slide si integra: il lessico e la notazione del prof hanno la precedenza, le sezioni prendono il numero di slide, e gli esempi del prof si aggiungono a quelli del libro. Dove il libro lascia un esempio a metà o usa una forma diversa da quella che si trova di solito, è detto.

> [!abstract] Per l'esame
> - **Saper enunciare**: la primitiva di $\frac{1}{ax+b}$; quella di $\frac{1}{x^2+a^2}$; la forma della scomposizione in fratti semplici per ogni tipo di fattore del denominatore (radice semplice, radice multipla, fattore di secondo grado con $\Delta < 0$).
> - **Saper fare**: dividere i polinomi quando il grado del numeratore non è minore; classificare il denominatore di secondo grado dal segno di $\Delta$; scomporre in fratti semplici e trovare i coefficienti; trattare $\Delta < 0$ con la derivata del denominatore più un arcotangente; integrare una funzione razionale di $e^x$.
> - **Dove esce**: esercizi da 7 punti con una funzione razionale (anche definito), crocette sulla forma della scomposizione.

## Lezione

### Il problema e la divisione tra polinomi (libro, p. 273)

Si vuole una primitiva di una **funzione razionale**, cioè un quoziente di polinomi $\frac{P_n(x)}{Q_m(x)}$, dove $P_n$ ha grado $n$ e $Q_m$ ha grado $m$.

> [!abstract] Primo passo (libro, p. 273)
> Se il grado del numeratore è maggiore o uguale a quello del denominatore ($n \ge m$), si esegue la divisione tra polinomi: $P_n = Q_m \cdot S + R$, con $S$ polinomio quoziente e $R$ resto di grado minore di $m$. Allora
> $$
> \int \frac{P_n(x)}{Q_m(x)}\,dx = \int S(x)\,dx + \int \frac{R(x)}{Q_m(x)}\,dx.
> $$

**Leggila così**
- $S$ è un polinomio, quindi si integra potenza per potenza.
- $\frac{R}{Q_m}$ ha lo stesso denominatore di partenza ma numeratore di grado più basso: è un problema più semplice, e da qui in poi si può supporre $n < m$.

**Esempio del libro (5.5, p. 273).** $\int \frac{x^3 + x}{x^2 + x + 1}\,dx$.
- La divisione dà $x^3 + x = (x^2 + x + 1)(x - 1) + (x + 1)$: quoziente $x - 1$, resto $x + 1$.
- Quindi $\int \frac{x^3 + x}{x^2 + x + 1}\,dx = \int (x - 1)\,dx + \int \frac{x + 1}{x^2 + x + 1}\,dx$.
- Il primo pezzo vale $\frac{x^2}{2} - x$. Il secondo ha il denominatore con $\Delta = 1 - 4 = -3 < 0$: lo chiudiamo più avanti, nella sezione sul caso C.

> [!question]- Prova: quanto vale $\int \frac{x^2}{x + 1}\,dx$?
> $x^2 = (x + 1)(x - 1) + 1$, quindi $\frac{x^2}{x+1} = x - 1 + \frac{1}{x+1}$ e l'integrale è $\frac{x^2}{2} - x + \log|x + 1| + c$.

### Denominatore di primo grado (libro, p. 273)

> [!abstract] Primitiva di $\frac{1}{ax + b}$ (libro, p. 273)
> Per $a \ne 0$, su ogni intervallo in cui $ax + b \ne 0$:
> $$
> \int \frac{dx}{ax + b} = \frac{1}{a}\log|ax + b| + c.
> $$

**Leggila così**
- $a, b$: due numeri fissi, con $a \ne 0$ (altrimenti il denominatore è una costante).
- Il $\frac{1}{a}$ davanti compensa la derivata di $ax + b$, che è $a$.
- Il modulo serve perché $ax + b$ può essere negativo, e il logaritmo vuole un argomento positivo.

**Esempio del libro (5.6).** $\int \frac{2}{3x + 5}\,dx = \frac{2}{3}\log|3x + 5| + c$: il $2$ esce dall'integrale e resta $\frac{1}{3}\log|3x+5|$.

> [!note]- Dimostrazione
> Si deriva il secondo membro. Per la regola della catena $\frac{d}{dx}\log|u(x)| = \frac{u'(x)}{u(x)}$ (vale anche per $u < 0$). Con $u = ax + b$ e $u' = a$:
> $$
> \frac{d}{dx}\left[\frac{1}{a}\log|ax + b|\right] = \frac{1}{a}\cdot\frac{a}{ax + b} = \frac{1}{ax + b}.
> $$
> Quindi il secondo membro è una primitiva, e per l'insieme delle primitive (nota precedente) tutte le altre differiscono per una costante.

> [!question]- Prova: $\int \frac{5}{2x - 3}\,dx$?
> $\frac{5}{2}\log|2x - 3| + c$.

### Denominatore di secondo grado: i tre casi (libro, p. 273)

Se il denominatore è $ax^2 + bx + c$ e il numeratore ha grado al più $1$, il tipo di primitiva dipende dal discriminante $\Delta = b^2 - 4ac$, il numero sotto la radice nella formula risolutiva.

| $\Delta$ | Radici del denominatore | Che cosa si fa | Risultato |
| --- | --- | --- | --- |
| $\Delta > 0$ (caso A) | due reali distinte $\alpha \ne \beta$ | fratti semplici $\frac{A}{x - \alpha} + \frac{B}{x - \beta}$ | somma di due logaritmi |
| $\Delta = 0$ (caso B) | una reale doppia $\alpha$ | si riscrive con $\frac{1}{x - \alpha}$ e $\frac{1}{(x - \alpha)^2}$ | un logaritmo e un termine $\frac{1}{x - \alpha}$ |
| $\Delta < 0$ (caso C) | nessuna reale | derivata del denominatore più un $\frac{1}{(x+b)^2 + a^2}$ | un logaritmo e un arcotangente |

> [!question]- Prova: di che caso sono $x^2 + x + 1$, $x^2 - 6x + 9$, $x^2 - 5x + 6$?
> $\Delta = 1 - 4 = -3$: caso C. $\Delta = 36 - 36 = 0$: caso B, è $(x - 3)^2$. $\Delta = 25 - 24 = 1 > 0$: caso A, radici $2$ e $3$.

### Caso A, due radici distinte: i fratti semplici (libro, p. 273-274)

> [!abstract] Fratti semplici, denominatore con due radici distinte
> Siano $\alpha \ne \beta$ due numeri reali e $p, q$ due numeri reali. Esistono due numeri $A, B$, e sono unici, tali che
> $$
> \frac{px + q}{(x - \alpha)(x - \beta)} = \frac{A}{x - \alpha} + \frac{B}{x - \beta}.
> $$
> Quindi $\int \frac{px + q}{(x-\alpha)(x-\beta)}\,dx = A\log|x - \alpha| + B\log|x - \beta| + c.$

**Leggila così**
- $(x - \alpha)(x - \beta)$: il denominatore già scomposto, con $\alpha$ e $\beta$ le sue radici.
- $A, B$: i coefficienti da trovare, uno per ogni radice.
- Il libro li determina facendo il denominatore comune a destra e imponendo che il numeratore sia uguale a $px + q$ per ogni $x$: si ottiene un sistema di due equazioni, una per il coefficiente di $x$ e una per il termine noto.

> [!note]- Dimostrazione (esistenza e unicità di $A, B$)
> Il denominatore comune a destra dà $\frac{A(x - \beta) + B(x - \alpha)}{(x-\alpha)(x-\beta)}$, quindi la richiesta è $A(x - \beta) + B(x - \alpha) = px + q$ per ogni $x$. Due polinomi di primo grado sono uguali se e solo se hanno gli stessi coefficienti:
> $$
> \begin{cases} A + B = p \\ -\beta A - \alpha B = q \end{cases}
> $$
> Dalla prima $B = p - A$; sostituendo nella seconda, $-\beta A - \alpha p + \alpha A = q$, cioè $(\alpha - \beta)A = q + \alpha p$. Siccome $\alpha \ne \beta$ si può dividere: $A = \frac{p\alpha + q}{\alpha - \beta}$, e $B = p - A$ è determinato. L'unica soluzione esiste perché il coefficiente $\alpha - \beta$ non è zero: è qui che serve l'ipotesi $\alpha \ne \beta$.

> [!tip] Scorciatoia (non è nel libro)
> $A$ si trova moltiplicando l'uguaglianza per $(x - \alpha)$ e ponendo $x = \alpha$: resta $A = \frac{p\alpha + q}{\alpha - \beta}$. Allo stesso modo $B = \frac{p\beta + q}{\beta - \alpha}$. Evita il sistema.

### Caso A, gli esempi del libro (5.7 e 5.8, p. 274)

**Esempio 5.7.** $\int \frac{x + 2}{(x - 2)(x + 3)}\,dx$.
- Si scrive $\frac{x + 2}{(x-2)(x+3)} = \frac{a}{x - 2} + \frac{b}{x + 3}$.
- Denominatore comune: $\frac{x(a + b) + (3a - 2b)}{(x-2)(x+3)}$. Si impone che coincida con il numeratore $x + 2$:
$$
\begin{cases} a + b = 1 \\ 3a - 2b = 2 \end{cases} \quad\Longrightarrow\quad a = \frac45, \; b = \frac15.
$$
- Quindi l'integrale vale $\frac45\log|x - 2| + \frac15\log|x + 3| + c$.
- Con la scorciatoia: $a = \frac{1\cdot 2 + 2}{2 - (-3)} = \frac{4}{5}$ e $b = \frac{1\cdot(-3) + 2}{-3 - 2} = \frac{-1}{-5} = \frac15$.

**Esempio 5.8.** $\int \frac{dx}{x^2 - 4}$. Il denominatore è una differenza di quadrati, $x^2 - 4 = (x - 2)(x + 2)$, e si verifica che $\frac{1}{(x-2)(x+2)} = \frac14\left[\frac{1}{x - 2} - \frac{1}{x + 2}\right]$. Quindi
$$
\int \frac{dx}{x^2 - 4} = \frac14\big[\log|x - 2| - \log|x + 2|\big] + c = \frac14\log\left|\frac{x - 2}{x + 2}\right| + c.
$$

**Un altro esempio (verificato).** $\int \frac{3x + 1}{x^2 - x - 6}\,dx$. Le radici di $x^2 - x - 6$ sono $3$ e $-2$, quindi $x^2 - x - 6 = (x - 3)(x + 2)$. Con la scorciatoia, $A = \frac{3\cdot 3 + 1}{3 - (-2)} = 2$ e $B = \frac{3\cdot(-2) + 1}{-2 - 3} = 1$. L'integrale vale $2\log|x - 3| + \log|x + 2| + c$.

> [!question]- Prova: $\int \frac{x}{x^2 - 3x + 2}\,dx$?
> Le radici sono $1$ e $2$. $A = \frac{1}{1 - 2} = -1$ e $B = \frac{2}{2 - 1} = 2$, quindi $\frac{x}{(x-1)(x-2)} = \frac{-1}{x - 1} + \frac{2}{x - 2}$ e l'integrale è $-\log|x - 1| + 2\log|x - 2| + c$.

### Caso B, il denominatore è un quadrato perfetto (libro, p. 274)

Quando $\Delta = 0$ il denominatore è $(x - \alpha)^2$ a meno di una costante, e il libro usa la sostituzione che porta il denominatore a una sola potenza.

> [!abstract] Quadrato perfetto (libro, p. 274)
> Se il denominatore è $(ux + v)^2$, si pone $t = ux + v$: il numeratore, di primo grado in $x$, diventa di primo grado in $t$, e la frazione diventa una somma di potenze di $t$ con esponente positivo o negativo, che si integra subito.

**Leggila così**
- $t = ux + v$: la nuova variabile è il termine che sta sotto il quadrato; $dt = u\,dx$ e $x = \frac{t - v}{u}$.
- Dopo la sostituzione il numeratore è $mt + n$ per due numeri $m, n$, e $\frac{mt + n}{t^2} = \frac{m}{t} + \frac{n}{t^2}$.
- Le primitive sono $m\log|t|$ e $-\frac{n}{t}$.

**Esempio del libro (5.9).** $\int \frac{x + 1}{(3x + 2)^2}\,dx$, con $t = 3x + 2$, $dt = 3\,dx$, $x = \frac{t - 2}{3}$:
- $x + 1 = \frac{t - 2}{3} + 1 = \frac{t + 1}{3}$ e $dx = \frac{dt}{3}$, quindi l'integrale diventa $\int \frac{\frac{t+1}{3}}{t^2}\cdot\frac{dt}{3} = \frac19\int \frac{t + 1}{t^2}\,dt$;
- $\frac{t + 1}{t^2} = \frac{1}{t} + \frac{1}{t^2}$, quindi $= \frac19\left(\log|t| - \frac1t\right) + c$;
- tornando a $x$: $\frac19\left(\log|3x + 2| - \frac{1}{3x + 2}\right) + c$.

**Un altro esempio (verificato).** $\int \frac{2x + 1}{(x - 1)^2}\,dx$. Con $x = (x - 1) + 1$ il numeratore è $2x + 1 = 2(x - 1) + 3$, quindi $\frac{2x+1}{(x-1)^2} = \frac{2}{x - 1} + \frac{3}{(x-1)^2}$ e l'integrale vale $2\log|x - 1| - \frac{3}{x - 1} + c$.

> [!question]- Prova: $\int \frac{dx}{(x + 4)^2}$?
> È la potenza $(x + 4)^{-2}$, con primitiva $-(x + 4)^{-1}$: $-\frac{1}{x + 4} + c$.

### Caso C, la primitiva di $\frac{1}{x^2 + a^2}$ (libro, p. 274-275)

Se il denominatore non si annulla mai ($\Delta < 0$) non si può scomporre in fattori reali di primo grado. Il caso più semplice è $x^2 + a^2$.

> [!abstract] Formula (5.4, libro, p. 275)
> Per $a \ne 0$:
> $$
> \int \frac{1}{x^2 + a^2}\,dx = \frac{1}{a}\arctan\frac{x}{a} + c.
> $$

**Leggila così**
- $a$: un numero non nullo, la radice quadrata del termine noto del denominatore ($a^2$).
- $\arctan\frac{x}{a}$: la primitiva di $\frac{1}{1 + t^2}$ con $t = \frac xa$ al posto di $x$.
- Il $\frac1a$ davanti compensa la derivata di $\frac{x}{a}$, che è $\frac1a$.

**Esempio del libro (5.10).** $\int \frac{dx}{x^2 + 3}$. Si mette in evidenza $3$ per riportarsi a $1 + t^2$:
$$
\int \frac{dx}{x^2 + 3} = \frac13\int \frac{dx}{\left(\frac{x}{\sqrt3}\right)^2 + 1} = \frac13\cdot\sqrt3\arctan\frac{x}{\sqrt3} + c = \frac{\sqrt3}{3}\arctan\frac{x}{\sqrt3} + c.
$$
Il fattore $\sqrt3$ viene dalla derivata della sostituzione $t = \frac{x}{\sqrt3}$. Con la formula (5.4) e $a = \sqrt3$ si ottiene lo stesso: $\frac{1}{\sqrt3}\arctan\frac{x}{\sqrt3}$.

> [!note]- Dimostrazione
> Si deriva il secondo membro, con la derivata di $\arctan u$ uguale a $\frac{u'}{1 + u^2}$ e $u = \frac xa$, $u' = \frac1a$:
> $$
> \frac{d}{dx}\left[\frac1a\arctan\frac xa\right] = \frac1a\cdot\frac{\frac1a}{1 + \frac{x^2}{a^2}} = \frac1a\cdot\frac1a\cdot\frac{a^2}{a^2 + x^2} = \frac{1}{x^2 + a^2}.
> $$

> [!question]- Prova: $\int \frac{dx}{x^2 + 25}$?
> $a = 5$: $\frac15\arctan\frac x5 + c$.

### Caso C, con $x$ al numeratore: la derivata del denominatore (libro, p. 275)

Se il numeratore contiene $x$, si spezza la frazione in due pezzi: uno con la derivata del denominatore al numeratore (che dà un logaritmo), uno con numeratore costante (che dà un arcotangente).

> [!abstract] Formula generale per $\Delta < 0$ (libro, p. 275)
> Per $a \ne 0$ e $b, d \in \mathbb{R}$:
> $$
> \int \frac{x + d}{(x + b)^2 + a^2}\,dx = \frac12\log\big(x^2 + 2bx + b^2 + a^2\big) + \frac{d - b}{a}\arctan\frac{x + b}{a} + c.
> $$

**Leggila così**
- $(x + b)^2 + a^2$: il denominatore scritto «completando il quadrato», cioè $x^2 + 2bx + b^2 + a^2$. Il termine $a^2$ è positivo, per questo non ci sono radici reali.
- $2x + 2b$ è la derivata del denominatore; il numeratore si scrive $x + d = \frac12(2x + 2b) + (d - b)$.
- Il primo pezzo, $\frac12\cdot\frac{2x + 2b}{\text{den.}}$, è della forma $\frac12\cdot\frac{f'}{f}$ e dà il logaritmo (senza modulo, il denominatore è sempre positivo).
- Il secondo pezzo ha numeratore costante $d - b$ e si porta a $\frac{1}{u^2 + a^2}$ con $u = x + b$.

**Esempio del libro (5.11).** $\int \frac{x}{x^2 + 2x + 4}\,dx$.
- Il denominatore ha $\Delta = 4 - 16 < 0$. La sua derivata è $2x + 2$.
- Il numeratore si scrive $x = \frac12(2x + 2) - 1$. Il libro avverte: non vale la pena scrivere $x = (2x + 2) - (x + 2)$, che è vero ma inutile, perché nel secondo integrale resterebbe ancora una $x$ al numeratore.
- Quindi $\int \frac{x}{x^2 + 2x + 4}\,dx = \frac12\int \frac{2x + 2}{x^2 + 2x + 4}\,dx - \int \frac{dx}{x^2 + 2x + 4}$.
- Completando il quadrato $x^2 + 2x + 4 = (x + 1)^2 + 3$, e con $u = x + 1$, $du = dx$ e la formula (5.4) con $a = \sqrt3$:
$$
= \frac12\log(x^2 + 2x + 4) - \frac{1}{\sqrt3}\arctan\frac{x + 1}{\sqrt3} + c.
$$

> [!note]- Dimostrazione
> Si deriva il secondo membro. La derivata di $\frac12\log\big((x + b)^2 + a^2\big)$ è $\frac12\cdot\frac{2(x + b)}{(x + b)^2 + a^2} = \frac{x + b}{(x + b)^2 + a^2}$. La derivata di $\frac{d - b}{a}\arctan\frac{x + b}{a}$ è $\frac{d - b}{a}\cdot\frac{1}{a}\cdot\frac{1}{1 + \frac{(x+b)^2}{a^2}} = \frac{d - b}{(x + b)^2 + a^2}$. La somma è $\frac{x + b + d - b}{(x + b)^2 + a^2} = \frac{x + d}{(x + b)^2 + a^2}$.

**Quando il coefficiente di $x^2$ non è $1$** (non è nel libro). Si mette in evidenza: $2x^2 + 2x + 1 = 2\left(x^2 + x + \frac12\right) = 2\left[\left(x + \frac12\right)^2 + \frac14\right]$, e il $2$ esce dall'integrale.

> [!question]- Prova: $\int \frac{x + 1}{x^2 + 4}\,dx$?
> $b = 0$, $a = 2$, $d = 1$: $\frac12\log(x^2 + 4) + \frac{1 - 0}{2}\arctan\frac x2 + c = \frac12\log(x^2 + 4) + \frac12\arctan\frac x2 + c$.

### Chiudere l'esempio 5.5 (libro, p. 273 e 275)

Nell'esempio 5.5 restava $\int \frac{x + 1}{x^2 + x + 1}\,dx$. Il denominatore ha $\Delta = -3 < 0$ e derivata $2x + 1$.
- $x + 1 = \frac12(2x + 1) + \frac12$.
- $\int \frac{x + 1}{x^2 + x + 1}\,dx = \frac12\log(x^2 + x + 1) + \frac12\int \frac{dx}{x^2 + x + 1}$.
- Completando il quadrato $x^2 + x + 1 = \left(x + \frac12\right)^2 + \frac34$, con $a = \frac{\sqrt3}{2}$: $\int \frac{dx}{x^2 + x + 1} = \frac{2}{\sqrt3}\arctan\frac{2x + 1}{\sqrt3} + c$.
- Quindi il secondo pezzo vale $\frac12\log(x^2 + x + 1) + \frac{1}{\sqrt3}\arctan\frac{2x + 1}{\sqrt3}$.

Il risultato completo (il libro lo lascia a metà), verificato per derivazione:
$$
\int \frac{x^3 + x}{x^2 + x + 1}\,dx = \frac{x^2}{2} - x + \frac12\log(x^2 + x + 1) + \frac{1}{\sqrt3}\arctan\frac{2x + 1}{\sqrt3} + c.
$$

### Denominatore di grado maggiore di due: la scomposizione (libro, p. 275-276)

Se il denominatore ha grado $m > 2$ si scompone, in teoria sempre, in un prodotto di fattori di primo grado e di fattori di secondo grado con $\Delta < 0$, ciascuno con la sua molteplicità. Poi si scrive la frazione come somma di fratti semplici.

> [!abstract] Forma della scomposizione (libro, p. 275-276; l'enunciato generale è lo standard, il libro lo usa sugli esempi)
> Sia $\deg P < \deg Q$ e $Q(x) = c\,(x - \alpha)^m \cdots (x^2 + px + q)^k \cdots$, con $p^2 - 4q < 0$. A ogni fattore corrisponde una somma di fratti semplici:
> - fattore $(x - \alpha)^m$: $\frac{A_1}{x - \alpha} + \frac{A_2}{(x - \alpha)^2} + \dots + \frac{A_m}{(x - \alpha)^m}$;
> - fattore $x^2 + px + q$ (con $\Delta < 0$, semplice): $\frac{Bx + C}{x^2 + px + q}$.
>
> Il numero totale dei coefficienti da trovare è uguale al grado di $Q$. Il criterio del libro: ogni numeratore incognito ha grado di uno minore del grado del suo denominatore.

**Leggila così**
- «Radice semplice» ($m = 1$): un solo termine, con numeratore costante $A$.
- «Radice multipla» ($m \ge 2$): un termine per ogni potenza da $1$ a $m$, tutti con numeratore costante. Il libro li scrive a volte in un solo termine, per esempio $\frac{ax + b}{x^2}$ al posto di $\frac{A}{x} + \frac{B}{x^2}$: sono equivalenti, perché $\frac{ax + b}{x^2} = \frac{a}{x} + \frac{b}{x^2}$.
- Fattore di secondo grado irriducibile: il numeratore è di primo grado, $Bx + C$.
- Il libro non tratta i fattori di secondo grado ripetuti, come $(x^2 + 1)^2$ nel denominatore: servirebbe una primitiva di $\frac{1}{(x^2 + a^2)^2}$, che non è nel libro e non è in questa nota.

> [!question]- Prova: che forma ha la scomposizione di $\frac{x + 3}{x(x - 1)^2(x^2 + x + 1)}$?
> $\frac{A}{x} + \frac{B}{x - 1} + \frac{C}{(x - 1)^2} + \frac{Dx + E}{x^2 + x + 1}$. I coefficienti sono $5$, come il grado del denominatore ($1 + 2 + 2$).

### Come si trovano i coefficienti (libro, p. 276)

Il libro usa un solo metodo: il **confronto dei coefficienti**. Si fa il denominatore comune a destra, si impone che il numeratore sia uguale a quello di partenza per ogni $x$, e si uguagliano i coefficienti di ciascuna potenza di $x$: viene un sistema lineare.

**Esempio del libro (5.12).** $\int \frac{2x^2 + 3x - 1}{x^3 + 2x^2 + x + 2}\,dx$.
- Il denominatore si scompone per raccoglimento parziale: $x^3 + 2x^2 + x + 2 = x^2(x + 2) + (x + 2) = (x + 2)(x^2 + 1)$. Il fattore $x^2 + 1$ ha $\Delta = -4 < 0$.
- Scomposizione: $\frac{2x^2 + 3x - 1}{(x+2)(x^2+1)} = \frac{a}{x + 2} + \frac{bx + c}{x^2 + 1}$.
- Numeratore: $a(x^2 + 1) + (bx + c)(x + 2) = (a + b)x^2 + (2b + c)x + (a + 2c)$. Uguagliando ai coefficienti di $2x^2 + 3x - 1$:
$$
\begin{cases} a + b = 2 \\ 2b + c = 3 \\ a + 2c = -1 \end{cases} \quad\Longrightarrow\quad a = \frac15,\; b = \frac95,\; c = -\frac35.
$$
- Verifica rapida di $a$: ponendo $x = -2$ nell'uguaglianza dei numeratori restano $a(4 + 1) = 8 - 6 - 1 = 1$, cioè $a = \frac15$.
- Integrale: $\frac15\int \frac{dx}{x + 2} + \frac15\int \frac{9x - 3}{x^2 + 1}\,dx$. Il pezzo con $x$ è $\frac{9}{10}\int \frac{2x}{x^2 + 1}\,dx = \frac{9}{10}\log(x^2 + 1)$; l'altro è $-\frac35\int \frac{dx}{x^2 + 1} = -\frac35\arctan x$.
$$
\int \frac{2x^2 + 3x - 1}{x^3 + 2x^2 + x + 2}\,dx = \frac15\log|x + 2| + \frac{9}{10}\log(x^2 + 1) - \frac35\arctan x + c.
$$

> [!tip] Il metodo dei valori (non è nel libro)
> Al posto del sistema si possono dare a $x$ dei valori comodi nell'uguaglianza dei numeratori. $x = -2$ (la radice) dà subito $a$. Per i coefficienti rimasti si usano altri valori, per esempio $x = 0$ e $x = 1$.

### Gli esempi 5.13 e 5.14, finiti (libro, p. 276)

Il libro imposta questi due esempi e li lascia a metà. Qui sono completati e verificati per derivazione.

**Esempio 5.13.** $\int \frac{x + 1}{x^2(x + 3)}\,dx$. Radice doppia in $0$ e radice semplice in $-3$.
- Forma: $\frac{x + 1}{x^2(x+3)} = \frac{A}{x} + \frac{B}{x^2} + \frac{C}{x + 3}$ (il libro scrive $\frac{ax + b}{x^2} + \frac{c}{x + 3}$, che è la stessa cosa).
- $x + 1 = Ax(x + 3) + B(x + 3) + Cx^2$. Con $x = 0$: $1 = 3B$, quindi $B = \frac13$. Con $x = -3$: $-2 = 9C$, quindi $C = -\frac29$. Il coefficiente di $x^2$ dà $A + C = 0$, quindi $A = \frac29$.
- $\int \left(\frac{2/9}{x} + \frac{1/3}{x^2} - \frac{2/9}{x + 3}\right)dx = \frac29\log|x| - \frac{1}{3x} - \frac29\log|x + 3| + c$.

**Esempio 5.14.** $\int \frac{x^2 + 1}{(x + 1)^2(x^2 - x + 1)}\,dx$. Il fattore $x^2 - x + 1$ ha $\Delta = -3 < 0$.
- Forma del libro: $\frac{ax + b}{(x+1)^2} + \frac{cx + d}{x^2 - x + 1}$, quattro equazioni in quattro incognite. Il risultato è $a = 0$, $b = \frac23$, $c = 0$, $d = \frac13$:
$$
\frac{x^2 + 1}{(x + 1)^2(x^2 - x + 1)} = \frac{2}{3(x + 1)^2} + \frac{1}{3(x^2 - x + 1)}.
$$
- Il primo pezzo dà $-\frac{2}{3(x + 1)}$. Il secondo, con $x^2 - x + 1 = \left(x - \frac12\right)^2 + \frac34$, dà $\frac13\cdot\frac{2}{\sqrt3}\arctan\frac{2x - 1}{\sqrt3}$.
- $\int \dots\,dx = -\frac{2}{3(x + 1)} + \frac{2}{3\sqrt3}\arctan\frac{2x - 1}{\sqrt3} + c$.

> [!question]- Prova: che cosa si ottiene da $\frac{ax + b}{(x + 1)^2}$ se si separa in due frazioni?
> $\frac{ax + b}{(x+1)^2} = \frac{a(x + 1) + (b - a)}{(x + 1)^2} = \frac{a}{x + 1} + \frac{b - a}{(x + 1)^2}$: la forma con numeratori costanti.

### Funzioni razionali di $e^x$ (libro, p. 277)

> [!abstract] Funzioni razionali di $e^x$ (libro, p. 277)
> Se l'integranda è una funzione razionale di $e^x$, si pone $e^x = t$, da cui $x = \log t$ e $dx = \frac{dt}{t}$. L'integrale diventa quello di una funzione razionale di $t$, e alla fine si torna a $x$ con $t = e^x$.

**Leggila così**
- «Razionale di $e^x$»: una frazione di polinomi in $e^x$; $e^{2x} = t^2$, $e^{-x} = \frac1t$.
- Il fattore $\frac1t$ che viene da $dx = \frac{dt}{t}$ va tenuto: è parte della nuova razionale.

**Esempio del libro (5.15).** $\int \frac{dx}{\cosh x} = 2\int \frac{dx}{e^x + e^{-x}}$, con $\cosh x = \frac{e^x + e^{-x}}{2}$:
- $= 2\int \frac{1}{t + \frac1t}\cdot\frac{dt}{t} = 2\int \frac{dt}{t^2 + 1} = 2\arctan t + c = 2\arctan(e^x) + c$.
- Lo stesso esempio, con $\varphi(x) = e^x$ e gli estremi cambiati, compare nella nota precedente come esempio «per casa» della slide 48.

**Un altro esempio (verificato).** $\int \frac{dx}{1 + e^x}$: con $t = e^x$ si ottiene $\int \frac{dt}{t(1 + t)}$ e $\frac{1}{t(1+t)} = \frac1t - \frac{1}{1+t}$. Quindi $\log t - \log(1 + t) = x - \log(1 + e^x) + c$.

> [!question]- Prova: quale sostituzione conviene per $\int \frac{e^x}{e^{2x} + 1}\,dx$, e che cosa viene?
> $t = e^x$, $dt = e^x\,dx$: $\int \frac{dt}{t^2 + 1} = \arctan(e^x) + c$.

### Schema riassuntivo

| Integranda | Che cosa si fa |
| --- | --- |
| grado numeratore $\ge$ grado denominatore | divisione tra polinomi |
| denominatore di primo grado | $\frac1a\log\vert ax + b\vert$ |
| $\Delta > 0$ | fratti semplici $\frac{A}{x-\alpha} + \frac{B}{x-\beta}$, logaritmi |
| $\Delta = 0$ | $\frac{A}{x - \alpha} + \frac{B}{(x-\alpha)^2}$: logaritmo e potenza $-\frac{B}{x-\alpha}$ |
| $\Delta < 0$ | numeratore $= \frac{p}{2}\cdot(\text{derivata di den.}) + \text{costante}$: logaritmo e arcotangente |
| grado denominatore $> 2$ | scomporre $Q$, un termine per ogni potenza di ogni fattore, coefficienti per confronto |
| razionale di $e^x$ | $t = e^x$, $dx = \frac{dt}{t}$ |

## Esercizi tipo esame

In una pagina a parte, dal più facile al livello del 30: [Integrazione di funzioni razionali (esercizi)](/uni/analisi-1/integrazione-di-funzioni-razionali-esercizi/).

## Errori tipici

- Dimenticare la divisione quando il grado del numeratore è maggiore o uguale a quello del denominatore: scomporre in fratti semplici una frazione «impropria» non funziona, manca la parte polinomiale.
- Scrivere un fattore di secondo grado con $\Delta < 0$ come $\frac{A}{x - \alpha}$: non ha radici reali, il numeratore giusto è $Bx + C$.
- Per una radice doppia, mettere solo $\frac{A}{(x-\alpha)^2}$ e dimenticare $\frac{A}{x - \alpha}$: servono tutte le potenze da $1$ a $m$.
- Usare $\log(ax + b)$ senza modulo: la primitiva di $\frac{1}{ax+b}$ è $\frac1a\log|ax + b|$.
- Scrivere $\int \frac{dx}{x^2 + a^2} = \arctan\frac xa$ senza il $\frac1a$: la derivata di $\arctan\frac{x}{a}$ ha un $\frac1a$ in più.
- Spezzare $x = (2x + 2) - (x + 2)$ nel caso C: vero ma inutile, resta una $x$ al numeratore. La scomposizione giusta ha la derivata del denominatore con un coefficiente, più una costante.
- Per $\frac{x}{x^2 + 2x + 4}$ scrivere subito $\log(x^2 + 2x + 4)$: la derivata del denominatore è $2x + 2$, quindi il numeratore $x$ ne è la metà (meno una costante) e il logaritmo va moltiplicato per $\frac12$.
- Il libro non tratta i fattori di secondo grado ripetuti (per esempio $(x^2 + 1)^2$ nel denominatore) né il metodo di Hermite: qui non sono sviluppati, e non vanno inventati.

## Domande

- Che cosa si fa come primo passo se il grado del numeratore di una funzione razionale è maggiore o uguale a quello del denominatore, e perché?

- Quanto vale $\int \frac{dx}{ax + b}$ per $a \ne 0$? A che cosa serve il $\frac1a$ e il modulo?

- Come si classificano i tre casi per un denominatore di secondo grado, e che tipo di primitiva danno?

- Scrivi la forma della scomposizione in fratti semplici per un fattore $(x - \alpha)^3$ nel denominatore e per un fattore $x^2 + 1$.

- Perché nel caso A servono radici distinte? Che cosa succede se le radici coincidono?

- Quanto vale $\int \frac{dx}{x^2 + a^2}$? E per $\int \frac{x + d}{(x + b)^2 + a^2}\,dx$, come si spezza il numeratore?

- Perché in $\int \frac{x}{x^2 + 2x + 4}\,dx$ si scrive $x = \frac12(2x + 2) - 1$ e non $x = (2x + 2) - (x + 2)$?

- Quanti coefficienti ha la scomposizione di una funzione razionale con denominatore di grado $m$? Come si sceglie il grado dei numeratori incogniti?

- Come si integra una funzione razionale di $e^x$? Che cosa diventa $dx$?

- Come si riconosce che una frazione con denominatore di grado $3$ ha un fattore di secondo grado con $\Delta < 0$, e come si tratta quel fattore?
