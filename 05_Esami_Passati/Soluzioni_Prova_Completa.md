# Soluzioni — Prova Scritta di Analisi Matematica 2 (Completa)
**Docente**: Fatma Gamze Düzgün — Università degli Studi di Cagliari

---

## Esercizio 1 — 5 punti
**Testo**: Determinare l'insieme e il raggio di convergenza della serie di potenze:
$$\sum_{n=1}^\infty \frac{2 + 4^n}{n^2 + n}(x + 2)^n.$$
*(Nota: nel testo stampato compare $n=0$, ma per $n=0$ il denominatore $n^2+n$ si annulla; la serie va intesa a partire da $n=1$.)*

### Svolgimento
La serie è centrata in $x_0 = -2$ con coefficienti $a_n = \frac{2 + 4^n}{n^2 + n}$.

1. **Raggio di convergenza** (criterio della radice):
   $$L = \lim_{n\to\infty} \sqrt[n]{\frac{2 + 4^n}{n^2 + n}} = \lim_{n\to\infty} \frac{\sqrt[n]{4^n\left(\frac{2}{4^n} + 1\right)}}{\sqrt[n]{n^2\left(1 + \frac{1}{n}\right)}} = \frac{4 \cdot 1}{1 \cdot 1} = 4.$$
   Quindi il **raggio di convergenza** è:
   $$R = \frac{1}{L} = \frac{1}{4}.$$
   La serie converge assolutamente per $|x + 2| < \frac{1}{4}$, cioè nell'intervallo aperto:
   $$\left(-2 - \frac{1}{4},\ -2 + \frac{1}{4}\right) = \left(-\frac{9}{4},\ -\frac{7}{4}\right).$$

2. **Studio degli estremi**:
   - Per $x = -\frac{7}{4} = \frac{1}{4} - 2$ (cioè $x + 2 = \frac{1}{4}$):
     $$\sum_{n=1}^\infty \frac{2 + 4^n}{n^2 + n} \cdot \frac{1}{4^n} = \sum_{n=1}^\infty \frac{\frac{2}{4^n} + 1}{n^2 + n}.$$
     Poiché $\frac{2}{4^n} + 1 \le 3$ e $n^2 + n \ge n^2$, abbiamo $0 < \frac{2+4^n}{4^n(n^2+n)} \le \frac{3}{n^2}$ (o asintoticamente $\sim \frac{1}{n^2}$). Poiché $\sum \frac{1}{n^2}$ converge (p-serie con $p = 2 > 1$), la serie **converge**.
   - Per $x = -\frac{9}{4} = -\frac{1}{4} - 2$ (cioè $x + 2 = -\frac{1}{4}$):
     $$\sum_{n=1}^\infty (-1)^n \frac{2 + 4^n}{4^n (n^2 + n)}.$$
     La serie dei valori assoluti è quella appena studiata per $x = -\frac{7}{4}$, che converge: quindi **converge assolutamente** (in alternativa, converge anche per il criterio di Leibniz).

**Conclusione**:
- **Raggio di convergenza**: $R = \dfrac{1}{4}$
- **Insieme di convergenza**: $\left[-\dfrac{9}{4},\ -\dfrac{7}{4}\right]$

---

## Esercizio 2 — 5 punti
**Testo**: Sia
$$f(x,y) = \begin{cases} \dfrac{2x^2 y}{x^4 + y^2}, & (x,y) \neq (0,0) \\ 0, & (x,y) = (0,0). \end{cases}$$

### a) Continuità e differenziabilità in $(0,0)$
Restringiamo $f$ alle parabole $y = m x^2$ ($x \neq 0$):
$$\lim_{\substack{x \to 0 \\ y = mx^2}} f(x, mx^2) = \lim_{x \to 0} \frac{2x^2 (mx^2)}{x^4 + m^2 x^4} = \lim_{x \to 0} \frac{2m x^4}{(1 + m^2)x^4} = \frac{2m}{1 + m^2}.$$
Poiché il limite dipende da $m$ (es. $m=0 \to 0$, $m=1 \to 1$), $\lim_{(x,y)\to(0,0)} f(x,y)$ **non esiste**.
- $f$ **non è continua** in $(0,0)$.
- Di conseguenza ($\text{diff.} \implies \text{cont.}$), $f$ **non è differenziabile** in $(0,0)$.

### b) Derivate parziali $f_x(0,0)$ e $f_y(0,0)$ tramite definizione
$$f_x(0,0) = \lim_{h \to 0} \frac{f(h, 0) - f(0,0)}{h} = \lim_{h \to 0} \frac{0 - 0}{h} = 0,$$
$$f_y(0,0) = \lim_{h \to 0} \frac{f(0, h) - f(0,0)}{h} = \lim_{h \to 0} \frac{0 - 0}{h} = 0.$$

### c) Derivata direzionale $D_{\mathbf{v}} f(0,0)$ con $\mathbf{v} = \left(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}\right)$
*(Poiché $f$ non è differenziabile in $(0,0)$, non si può usare $\nabla f(0,0) \cdot \mathbf{v}$, ma si deve applicare la definizione!)*
$$\begin{aligned}
D_{\mathbf{v}} f(0,0) &= \lim_{h \to 0} \frac{f\left(\frac{h}{\sqrt{2}}, \frac{h}{\sqrt{2}}\right) - f(0,0)}{h} \\
&= \lim_{h \to 0} \frac{1}{h} \cdot \frac{2 \left(\frac{h^2}{2}\right)\left(\frac{h}{\sqrt{2}}\right)}{\frac{h^4}{4} + \frac{h^2}{2}} = \lim_{h \to 0} \frac{\frac{h^2}{\sqrt{2}}}{h^2\left(\frac{h^2}{4} + \frac{1}{2}\right)} \\
&= \lim_{h \to 0} \frac{4}{\sqrt{2}(h^2 + 2)} = \frac{4}{2\sqrt{2}} = \sqrt{2}.
\end{aligned}$$

**Risposta**: a) né continua né differenziabile; b) $f_x(0,0) = f_y(0,0) = 0$; c) $D_{\mathbf{v}} f(0,0) = \sqrt{2}$.

---

## Esercizio 3 — 5 punti
**Testo**: Utilizzando il metodo dei moltiplicatori di Lagrange, determinare gli estremi della funzione $f(x,y) = 3x - 2y + 1$ vincolati all'ellisse $9x^2 + 4y^2 = 18$.

### Svolgimento
Poniamo $g(x,y) = 9x^2 + 4y^2 - 18 = 0$. Calcoliamo i gradienti:
$$\nabla f(x,y) = (3, -2), \qquad \nabla g(x,y) = (18x, 8y).$$
*(Nota: $\nabla g = (0,0)$ solo in $(0,0)$, che non appartiene al vincolo.)*

Impostiamo il sistema $\nabla f = \lambda \nabla g$:
$$\begin{cases} 3 = 18\lambda x \\ -2 = 8\lambda y \\ 9x^2 + 4y^2 = 18 \end{cases} \implies \begin{cases} 1 = 6\lambda x \\ -1 = 4\lambda y \\ 9x^2 + 4y^2 = 18. \end{cases}$$
Dalle prime due equazioni si osserva che $\lambda \neq 0$, $x \neq 0$, $y \neq 0$ e:
$$\lambda = \frac{1}{6x} = -\frac{1}{4y} \implies 4y = -6x \implies y = -\frac{3}{2}x.$$
Sostituiamo nel vincolo:
$$9x^2 + 4\left(-\frac{3}{2}x\right)^2 = 18 \implies 9x^2 + 9x^2 = 18 \implies 18x^2 = 18 \implies x = \pm 1.$$
I due punti candidati sono:
- $P_1 = \left(1, -\frac{3}{2}\right)$,
- $P_2 = \left(-1, \frac{3}{2}\right)$.

Poiché l'ellisse è un insieme **compatto** (chiuso e limitato) e $f$ è continua, per il teorema di Weierstrass $f$ ammette massimo e minimo globali sul vincolo. Valutiamo $f$ nei due punti:
$$f\left(1, -\frac{3}{2}\right) = 3(1) - 2\left(-\frac{3}{2}\right) + 1 = 3 + 3 + 1 = 7,$$
$$f\left(-1, \frac{3}{2}\right) = 3(-1) - 2\left(\frac{3}{2}\right) + 1 = -3 - 3 + 1 = -5.$$

**Conclusione**:
- **Massimo globale sul vincolo**: $7$ nel punto $\left(1, -\dfrac{3}{2}\right)$.
- **Minimo globale sul vincolo**: $-5$ nel punto $\left(-1, \dfrac{3}{2}\right)$.

---

## Esercizio 4 — 5 punti
**Testo**: Calcolare il volume del solido nel primo ottante sopra il cono $z = \sqrt{x^2+y^2}$ e all'interno della sfera $x^2+y^2+z^2 = 8$.

### Svolgimento
Questo esercizio coincide con l'**Esercizio 1 (i)** della [Seconda Prova Parziale](Soluzioni_Secondo_Parziale.md).
- Intersezione cono-sfera: $x^2 + y^2 = 4$ (raggio $r = 2$).
- In coordinate cilindriche ($\theta \in [0, \pi/2]$, $r \in [0, 2]$, $z \in [r, \sqrt{8 - r^2}]$):
  $$V = \int_0^{\pi/2} \int_0^2 r\left(\sqrt{8 - r^2} - r\right) dr\,d\theta = \frac{\pi}{2} \cdot \frac{16}{3}(\sqrt{2} - 1) = \frac{8\pi}{3}(\sqrt{2} - 1).$$

**Risposta**: $V = \dfrac{8\pi}{3}(\sqrt{2} - 1)$.

---

## Esercizio 5 — 5 punti
**Testo**: Sia $\omega = (2x + 3y)\,dx + (3x - 2y)\,dy$. a) Dire se $\omega$ è esatta; b) determinare un potenziale; c) calcolare $\int_\gamma \omega$ da $A = (-4, 6)$ a $B = (1, -2)$.

### Svolgimento
Questo esercizio coincide con l'**Esercizio 2** della [Seconda Prova Parziale](Soluzioni_Secondo_Parziale.md).
- **a)** $(F_1)_y = 3 = (F_2)_x$ su $\mathbb{R}^2$ (semplicemente connesso) $\implies \omega$ è **esatta**.
- **b)** $U(x,y) = x^2 + 3xy - y^2 + c$.
- **c)** $\int_\gamma \omega = U(1, -2) - U(-4, 6) = (-9) - (-92) = 83$.

---

## Esercizio 6 (i) — 3 punti
**Testo**: Utilizzando il Teorema di Green, calcolare $\oint_C (\sin(\tan x) - y^2)\,dx + (5x + e^{\cos y})\,dy$ sul bordo del triangolo di vertici $(0,0), (0,-6), (3,0)$ orientato positivamente.

### Svolgimento
Questo esercizio coincide con l'**Esercizio 3 (i)** della [Seconda Prova Parziale](Soluzioni_Secondo_Parziale.md).
- $Q_x - P_y = 5 + 2y$, dominio $D = \{0 \le x \le 3,\ 2x - 6 \le y \le 0\}$.
- $\int_0^3 \int_{2x-6}^0 (5 + 2y)\,dy\,dx = \int_0^3 (-4x^2 + 14x - 6)\,dx = 9$.

**Risposta**: $9$.

---

## Esercizio 6 (ii) — 2 punti
**Testo**: Utilizza il Teorema di Stokes per valutare $\iint_S \operatorname{curl}\mathbf{F} \cdot d\mathbf{S}$, con $\mathbf{F} = y\mathbf{i} - x\mathbf{j} + yx^3\mathbf{k}$ e $S$ emisfera $x^2+y^2+z^2=16, z \ge 0$ orientata verso l'alto.

### Svolgimento
Questo esercizio coincide con l'**Esercizio 3 (ii)** della [Seconda Prova Parziale](Soluzioni_Secondo_Parziale.md).
- Bordo $C$: $\mathbf{r}(t) = (4\cos t, 4\sin t, 0)$, $t \in [0, 2\pi]$.
- $\mathbf{F}(\mathbf{r}(t)) \cdot \mathbf{r}'(t) = -16 \implies \int_0^{2\pi} (-16)\,dt = -32\pi$.

**Risposta**: $-32\pi$.
