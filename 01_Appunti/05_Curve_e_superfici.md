# Modulo 5 — Curve e superfici (15 ore)

## 1. Curve in $\mathbb{R}^2$ e $\mathbb{R}^3$

Una **curva parametrizzata** è una funzione continua $\mathbf{r}: [a,b] \to \mathbb{R}^n$ ($n=2,3$).
- **Sostegno** (o traccia): l'immagine $\gamma = \mathbf{r}([a,b])$.
- **Curva semplice**: $\mathbf{r}$ è iniettiva (al più $\mathbf{r}(a) = \mathbf{r}(b)$ se è chiusa).
- **Curva chiusa**: $\mathbf{r}(a) = \mathbf{r}(b)$.
- **Curva di Jordan**: curva piana semplice e chiusa (divide il piano in una regione interna limitata e una esterna illimitata).
- **Curva regolare**: $\mathbf{r} \in C^1([a,b])$ e $\mathbf{r}'(t) \neq \mathbf{0}$ per ogni $t \in [a,b]$.
- **Curva regolare a tratti**: unione finita di curve regolari.

### Retta tangente
Nel punto $\mathbf{r}(t_0)$ (con $\mathbf{r}'(t_0) \neq \mathbf{0}$):
$$\mathbf{p}(s) = \mathbf{r}(t_0) + s\,\mathbf{r}'(t_0), \qquad s \in \mathbb{R}.$$
Versore tangente: $\mathbf{T}(t) = \frac{\mathbf{r}'(t)}{\|\mathbf{r}'(t)\|}$.

### Parametrizzazioni standard
- Segmento da $A$ a $B$: $\mathbf{r}(t) = (1-t)A + tB$, $t \in [0,1]$.
- Circonferenza di raggio $R$ centrata in $(x_0, y_0)$ (senso antiorario): $\mathbf{r}(t) = (x_0 + R\cos t, y_0 + R\sin t)$, $t \in [0, 2\pi]$.
- Ellisse $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$: $\mathbf{r}(t) = (a\cos t, b\sin t)$, $t \in [0, 2\pi]$.
- Curva in coordinate polari $r = r(\theta)$: $\mathbf{r}(\theta) = (r(\theta)\cos\theta, r(\theta)\sin\theta)$, con $\|\mathbf{r}'(\theta)\| = \sqrt{r(\theta)^2 + r'(\theta)^2}$.

### Lunghezza, ascissa curvilinea e integrale curvilineo di prima specie
- **Lunghezza** di una curva regolare:
  $$L(\gamma) = \int_a^b \|\mathbf{r}'(t)\|\,dt.$$
- **Ascissa curvilinea** (elemento d'arco): $s(t) = \int_a^t \|\mathbf{r}'(\tau)\|\,d\tau$, quindi $ds = \|\mathbf{r}'(t)\|\,dt$.
- **Integrale curvilineo di prima specie** di una funzione scalare $f$:
  $$\int_\gamma f\,ds = \int_a^b f(\mathbf{r}(t))\,\|\mathbf{r}'(t)\|\,dt.$$
  *Nota*: non dipende dall'orientamento della curva!

---

## 2. Superfici in $\mathbb{R}^3$

Una **superficie parametrizzata** è $\boldsymbol{\sigma}: D \subseteq \mathbb{R}^2 \to \mathbb{R}^3$, $\boldsymbol{\sigma}(u,v) = (x(u,v), y(u,v), z(u,v))$.
- **Superficie regolare**: $\boldsymbol{\sigma} \in C^1(D)$ e i vettori tangenti $\boldsymbol{\sigma}_u, \boldsymbol{\sigma}_v$ sono linearmente indipendenti, cioè il **vettore normale** soddisfa:
  $$\mathbf{N}(u,v) = \boldsymbol{\sigma}_u(u,v) \times \boldsymbol{\sigma}_v(u,v) \neq \mathbf{0}.$$
- **Superficie semplice**: $\boldsymbol{\sigma}$ è iniettiva nell'interno di $D$.

### Piano tangente
Nel punto $P_0 = \boldsymbol{\sigma}(u_0, v_0)$:
$$\mathbf{N}(u_0, v_0) \cdot \big((x,y,z) - P_0\big) = 0.$$
Per una superficie in **forma cartesiana** $z = f(x,y)$ (parametrizzazione $\boldsymbol{\sigma}(x,y) = (x, y, f(x,y))$):
$$\boldsymbol{\sigma}_x \times \boldsymbol{\sigma}_y = (-f_x, -f_y, 1), \qquad \|\boldsymbol{\sigma}_x \times \boldsymbol{\sigma}_y\| = \sqrt{1 + f_x^2 + f_y^2}.$$

### Orientamento di una superficie e del suo bordo
- Una superficie è **orientabile** se ammette un campo continuo di versori normali $\mathbf{n} = \pm \frac{\boldsymbol{\sigma}_u \times \boldsymbol{\sigma}_v}{\|\boldsymbol{\sigma}_u \times \boldsymbol{\sigma}_v\|}$.
- **Orientamento indotto sul bordo $\partial S$** (regola della mano destra): camminando sul bordo con la testa nella direzione della normale $\mathbf{n}$, la superficie $S$ resta **a sinistra** (es. per la calotta sferica $z \ge 0$ orientata verso l'alto, il bordo $z=0$ è percorso in senso **antiorario** visto dall'alto).

### Integrale superficiale di prima specie e area
- **Elemento d'area**: $dS = \|\boldsymbol{\sigma}_u \times \boldsymbol{\sigma}_v\|\,du\,dv$.
- **Integrale di prima specie** di $f$:
  $$\iint_S f\,dS = \iint_D f(\boldsymbol{\sigma}(u,v))\,\|\boldsymbol{\sigma}_u \times \boldsymbol{\sigma}_v\|\,du\,dv.$$
- **Area di $S$**: $\operatorname{Area}(S) = \iint_S 1\,dS$.
- Per una superficie cartesiana $z = f(x,y)$: $\operatorname{Area}(S) = \iint_D \sqrt{1 + f_x^2 + f_y^2}\,dx\,dy$.
- **Superficie di rotazione** ottenuta ruotando $x = g(z) \ge 0$ ($a \le z \le b$) attorno all'asse $z$:
  $$\operatorname{Area}(S) = 2\pi \int_a^b g(z)\sqrt{1 + (g'(z))^2}\,dz.$$
