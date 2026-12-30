# Soluzioni — Seconda Prova Parziale di Analisi Matematica 2
**Docente**: Fatma Gamze Düzgün — Università degli Studi di Cagliari

---

## Esercizio 1 (i) — 5 punti
**Testo**: Calcolare il volume del solido nel primo ottante sopra il cono $z = \sqrt{x^2 + y^2}$ e all'interno della sfera $x^2 + y^2 + z^2 = 8$.

### Svolgimento
Il solido si trova nel **primo ottante** ($x \ge 0, y \ge 0, z \ge 0$), delimitato inferiormente dal cono $z = \sqrt{x^2 + y^2}$ e superiormente dalla semisfera $z = \sqrt{8 - x^2 - y^2}$.

1. **Intersezione tra cono e sfera**:
   $$x^2 + y^2 + \left(\sqrt{x^2 + y^2}\right)^2 = 8 \implies 2(x^2 + y^2) = 8 \implies x^2 + y^2 = 4.$$
   La proiezione sul piano $xy$ nel primo quadrante è il quarto di cerchio di raggio $2$: $x^2 + y^2 \le 4,\ x \ge 0,\ y \ge 0$.

2. **Metodo 1 — Coordinate cilindriche** ($x = r\cos\theta, y = r\sin\theta, z = z$, con $dx\,dy\,dz = r\,dz\,dr\,d\theta$):
   $$\theta \in \left[0, \frac{\pi}{2}\right], \qquad r \in [0, 2], \qquad r \le z \le \sqrt{8 - r^2}.$$
   $$V = \int_0^{\pi/2} \int_0^2 \int_r^{\sqrt{8 - r^2}} r\,dz\,dr\,d\theta = \int_0^{\pi/2} \int_0^2 r\left(\sqrt{8 - r^2} - r\right) dr\,d\theta.$$
   Calcoliamo l'integrale in $r$ (ponendo $u = 8 - r^2 \implies r\,dr = -\frac{1}{2}du$ per il primo termine):
   $$\int_0^2 r\sqrt{8 - r^2}\,dr = \left[-\frac{1}{3}(8 - r^2)^{3/2}\right]_0^2 = -\frac{1}{3}(4^{3/2} - 8^{3/2}) = \frac{16\sqrt{2} - 8}{3},$$
   $$\int_0^2 r^2\,dr = \left[\frac{r^3}{3}\right]_0^2 = \frac{8}{3}.$$
   Sottraendo:
   $$\int_0^2 r\left(\sqrt{8 - r^2} - r\right) dr = \frac{16\sqrt{2} - 8 - 8}{3} = \frac{16}{3}(\sqrt{2} - 1).$$
   Integrando in $\theta$ da $0$ a $\frac{\pi}{2}$:
   $$V = \frac{\pi}{2} \cdot \frac{16}{3}(\sqrt{2} - 1) = \frac{8\pi}{3}(\sqrt{2} - 1).$$

3. **Metodo 2 (alternativo) — Coordinate sferiche** ($dx\,dy\,dz = \rho^2\sin\phi\,d\rho\,d\phi\,d\theta$):
   - Cono: $z^2 = x^2 + y^2 \implies \cos\phi = \sin\phi \implies \phi = \frac{\pi}{4}$ (quindi $0 \le \phi \le \frac{\pi}{4}$).
   - Sfera: $\rho^2 = 8 \implies 0 \le \rho \le 2\sqrt{2}$.
   - Primo ottante: $0 \le \theta \le \frac{\pi}{2}$.
   $$V = \int_0^{\pi/2} d\theta \int_0^{\pi/4} \sin\phi\,d\phi \int_0^{2\sqrt{2}} \rho^2\,d\rho = \frac{\pi}{2} \cdot \left(1 - \frac{\sqrt{2}}{2}\right) \cdot \frac{16\sqrt{2}}{3} = \frac{8\pi}{3}(\sqrt{2} - 1).$$

**Risposta**: $V = \dfrac{8\pi}{3}(\sqrt{2} - 1)$.

---

## Esercizio 1 (ii) — 5 punti
**Testo**: Calcolare l'integrale curvilineo
$$\int_\gamma (x^2 + y^2)\,dx + (x^2 - y^2)\,dy, \qquad \gamma:\ x = \cos t,\ y = \sin t,\quad 0 \le t \le \frac{\pi}{2}.$$

### Svolgimento
Calcoliamo i differenziali lungo la parametrizzazione:
$$dx = -\sin t\,dt, \qquad dy = \cos t\,dt.$$
Sostituendo nell'integrale (ricordando che $\cos^2 t + \sin^2 t = 1$ e $\cos^2 t - \sin^2 t = 1 - 2\sin^2 t$):
$$\begin{aligned}
\int_\gamma (x^2 + y^2)\,dx + (x^2 - y^2)\,dy &= \int_0^{\pi/2} \Big[(\cos^2 t + \sin^2 t)(-\sin t) + (\cos^2 t - \sin^2 t)\cos t\Big]\,dt \\
&= \int_0^{\pi/2} \Big[-\sin t + (1 - 2\sin^2 t)\cos t\Big]\,dt \\
&= \int_0^{\pi/2} (-\sin t + \cos t)\,dt - 2\int_0^{\pi/2} \sin^2 t \cos t\,dt.
\end{aligned}$$
Per il secondo integrale poniamo $u = \sin t \implies du = \cos t\,dt$, ottenendo $-2 \cdot \frac{\sin^3 t}{3}$. Quindi:
$$= \left[\cos t + \sin t - \frac{2}{3}\sin^3 t\right]_0^{\pi/2} = \left(0 + 1 - \frac{2}{3}\right) - (1 + 0 - 0) = -\frac{2}{3}.$$

**Risposta**: $-\dfrac{2}{3}$.

---

## Esercizio 2 — 10 punti
**Testo**: Sia $\omega = (2x + 3y)\,dx + (3x - 2y)\,dy$.
a) Dire se $\omega$ è esatta nel suo dominio.
b) Determinare una funzione potenziale per $\omega$.
c) Calcolare l'integrale curvilineo $\int_\gamma \omega$ dove $\gamma$ ha punto iniziale $A = (-4, 6)$ e punto finale $B = (1, -2)$.

### Svolgimento
Indichiamo $F_1(x,y) = 2x + 3y$ e $F_2(x,y) = 3x - 2y$.

**a) Esattezza**:
Il dominio di $\omega$ è $\mathbb{R}^2$, che è un insieme **semplicemente connesso**, e $F_1, F_2 \in C^1(\mathbb{R}^2)$. Controlliamo la condizione di chiusura:
$$\frac{\partial F_1}{\partial y} = 3, \qquad \frac{\partial F_2}{\partial x} = 3.$$
Poiché $\frac{\partial F_1}{\partial y} = \frac{\partial F_2}{\partial x}$, $\omega$ è chiusa su un dominio semplicemente connesso, dunque **$\omega$ è esatta** in $\mathbb{R}^2$.

**b) Funzione potenziale $U(x,y)$**:
Cerchiamo $U$ tale che $U_x = F_1$ e $U_y = F_2$:
$$U(x,y) = \int (2x + 3y)\,dx + \phi(y) = x^2 + 3xy + \phi(y).$$
Deriviamo rispetto a $y$ e imponiamo $U_y = F_2$:
$$U_y(x,y) = 3x + \phi'(y) = 3x - 2y \implies \phi'(y) = -2y \implies \phi(y) = -y^2 + c.$$
Pertanto tutti i potenziali sono della forma:
$$U(x,y) = x^2 + 3xy - y^2 + c \qquad (c \in \mathbb{R}).$$
(Possiamo scegliere $c = 0$: $U(x,y) = x^2 + 3xy - y^2$.)

**c) Integrale curvilineo da $A = (-4, 6)$ a $B = (1, -2)$**:
Essendo $\omega$ esatta, l'integrale non dipende dalla curva $\gamma$:
$$\begin{aligned}
\int_\gamma \omega &= U(B) - U(A) = U(1, -2) - U(-4, 6) \\
&= \big(1^2 + 3(1)(-2) - (-2)^2\big) - \big((-4)^2 + 3(-4)(6) - 6^2\big) \\
&= (1 - 6 - 4) - (16 - 72 - 36) = (-9) - (-92) = 83.
\end{aligned}$$

**Risposta**: a) Sì, è esatta; b) $U(x,y) = x^2 + 3xy - y^2 + c$; c) $83$.

---

## Esercizio 3 (i) — 5 punti
**Testo**: Utilizzando il Teorema di Green, calcolare
$$\oint_C \big(\sin(\tan x) - y^2\big)\,dx + \big(5x + e^{\cos y}\big)\,dy,$$
dove $C$ è il bordo del triangolo con vertici $(0,0)$, $(0,-6)$, $(3,0)$ e orientazione positiva.

### Svolgimento
Poniamo $P(x,y) = \sin(\tan x) - y^2$ e $Q(x,y) = 5x + e^{\cos y}$. Calcoliamo le derivate parziali incrociate:
$$\frac{\partial P}{\partial y} = -2y, \qquad \frac{\partial Q}{\partial x} = 5.$$
Per il **Teorema di Green** (essendo $C = \partial D$ orientato positivamente):
$$\oint_C P\,dx + Q\,dy = \iint_D \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) dx\,dy = \iint_D (5 + 2y)\,dy\,dx.$$

Descriviamo il triangolo $D$ di vertici $(0,0), (0,-6), (3,0)$:
- La retta passante per $(0,-6)$ e $(3,0)$ ha equazione $y = 2x - 6$.
- Dunque $D = \{(x,y) : 0 \le x \le 3,\ 2x - 6 \le y \le 0\}$.

Calcoliamo l'integrale doppio:
$$\begin{aligned}
\int_0^3 \left(\int_{2x-6}^0 (5 + 2y)\,dy\right) dx &= \int_0^3 \Big[5y + y^2\Big]_{2x-6}^0 dx \\
&= \int_0^3 \Big(0 - \big(5(2x - 6) + (2x - 6)^2\big)\Big)\,dx \\
&= \int_0^3 \Big(30 - 10x - (4x^2 - 24x + 36)\Big)\,dx \\
&= \int_0^3 (-4x^2 + 14x - 6)\,dx \\
&= \left[-\frac{4}{3}x^3 + 7x^2 - 6x\right]_0^3 = -36 + 63 - 18 = 9.
\end{aligned}$$

**Risposta**: $9$.

---

## Esercizio 3 (ii) — 5 punti
**Testo**: Utilizza il Teorema di Stokes per valutare $\iint_S \operatorname{curl}\mathbf{F} \cdot d\mathbf{S}$, dove $\mathbf{F} = y\mathbf{i} - x\mathbf{j} + yx^3\mathbf{k}$ e $S$ è la porzione della sfera di raggio $4$, centrata sull'origine, con $z \ge 0$ e orientamento verso l'alto.

### Svolgimento
Per il **Teorema di Stokes**:
$$\iint_S \operatorname{curl}\mathbf{F} \cdot d\mathbf{S} = \oint_C \mathbf{F} \cdot d\mathbf{r},$$
dove $C = \partial S$ è la circonferenza $x^2 + y^2 = 16$ nel piano $z = 0$.
Poiché $S$ è orientata verso l'alto (normale uscente con componente $z > 0$), per la regola della mano destra $C$ è orientata in **senso antiorario** (vista dall'alto):
$$\mathbf{r}(t) = (4\cos t,\ 4\sin t,\ 0), \qquad t \in [0, 2\pi],$$
$$\mathbf{r}'(t) = (-4\sin t,\ 4\cos t,\ 0).$$
Valutiamo $\mathbf{F}$ lungo $C$:
$$\mathbf{F}(\mathbf{r}(t)) = \big(4\sin t,\ -4\cos t,\ (4\sin t)(4\cos t)^3\big) = \big(4\sin t,\ -4\cos t,\ 256\sin t\cos^3 t\big).$$
Calcoliamo il prodotto scalare $\mathbf{F}(\mathbf{r}(t)) \cdot \mathbf{r}'(t)$:
$$\mathbf{F}(\mathbf{r}(t)) \cdot \mathbf{r}'(t) = (4\sin t)(-4\sin t) + (-4\cos t)(4\cos t) + 0 = -16(\sin^2 t + \cos^2 t) = -16.$$
Integrando su $[0, 2\pi]$:
$$\oint_C \mathbf{F} \cdot d\mathbf{r} = \int_0^{2\pi} (-16)\,dt = -32\pi.$$

**Risposta**: $-32\pi$.
