# Modulo 6 — Campi vettoriali e forme differenziali (15 ore)

## 1. Operatori differenziali su campi vettoriali

Dato un campo vettoriale $\mathbf{F} = (F_1, F_2, F_3)$ in $\mathbb{R}^3$:
- **Divergenza** (scalare):
  $$\operatorname{div} \mathbf{F} = \nabla \cdot \mathbf{F} = \frac{\partial F_1}{\partial x} + \frac{\partial F_2}{\partial y} + \frac{\partial F_3}{\partial z}.$$
- **Rotore** (vettore):
  $$\operatorname{curl} \mathbf{F} = \nabla \times \mathbf{F} = \det \begin{pmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ \frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \\ F_1 & F_2 & F_3 \end{pmatrix} = \left(\frac{\partial F_3}{\partial y} - \frac{\partial F_2}{\partial z},\ \frac{\partial F_1}{\partial z} - \frac{\partial F_3}{\partial x},\ \frac{\partial F_2}{\partial x} - \frac{\partial F_1}{\partial y}\right).$$
- **Laplaciano** di una funzione scalare $f$:
  $$\Delta f = \operatorname{div}(\nabla f) = \frac{\partial^2 f}{\partial x^2} + \frac{\partial^2 f}{\partial y^2} + \frac{\partial^2 f}{\partial z^2}.$$

### Classificazione dei campi
- **Conservativo**: esiste un potenziale scalare $U$ tale che $\mathbf{F} = \nabla U$.
- **Irrotazionale**: $\operatorname{curl} \mathbf{F} = \mathbf{0}$ (in $\mathbb{R}^2$: $\frac{\partial F_1}{\partial y} = \frac{\partial F_2}{\partial x}$).
- **Solenoidale**: $\operatorname{div} \mathbf{F} = 0$.
- **Identità fondamentali**: $\operatorname{curl}(\nabla U) = \mathbf{0}$ e $\operatorname{div}(\operatorname{curl} \mathbf{F}) = 0$.

---

## 2. Integrali curvilinei di seconda specie e forme differenziali

Una **forma differenziale lineare** in $\mathbb{R}^2$ è $\omega = F_1(x,y)\,dx + F_2(x,y)\,dy$ (associata al campo $\mathbf{F} = (F_1, F_2)$).

### Integrale curvilineo di seconda specie (circuitazione / lavoro)
Data $\gamma$ parametrizzata da $\mathbf{r}(t) = (x(t), y(t))$, $t \in [a,b]$:
$$\int_\gamma \omega = \int_\gamma \mathbf{F} \cdot d\mathbf{r} = \int_a^b \Big(F_1(x(t), y(t)) x'(t) + F_2(x(t), y(t)) y'(t)\Big)\,dt.$$
*Nota*: invertendo l'orientamento di $\gamma$, l'integrale **cambia segno**.

### Forme chiuse ed esatte (domanda classica del secondo parziale!)
- $\omega$ è **chiusa** (campo irrotazionale) se $\frac{\partial F_1}{\partial y} = \frac{\partial F_2}{\partial x}$.
- $\omega$ è **esatta** (campo conservativo) se esiste $U$ (**potenziale**) tale che $\nabla U = (F_1, F_2)$, cioè $U_x = F_1$ e $U_y = F_2$.
- **Teorema fondamentale**:
  - Esatta $\implies$ Chiusa (sempre, per Schwarz).
  - **Lemma di Poincaré**: se $\omega$ è **chiusa** su un dominio **semplicemente connesso** (es. $\mathbb{R}^2$, un rettangolo, un cerchio, un semipiano), allora $\omega$ è **esatta**!

### Procedura per trovare il potenziale $U(x,y)$ e calcolare l'integrale
1. Integra $F_1$ rispetto a $x$: $U(x,y) = \int F_1(x,y)\,dx + \phi(y)$.
2. Deriva rispetto a $y$ e imponi $U_y(x,y) = F_2(x,y)$ per trovare $\phi'(y)$, poi integra in $y$ per ottenere $\phi(y) + c$.
3. **Teorema fondamentale del calcolo per integrali curvilinei**: se $\omega = dU$ è esatta e $\gamma$ va dal punto $A$ al punto $B$, allora l'integrale **non dipende dal percorso** e vale:
   $$\int_\gamma \omega = U(B) - U(A).$$
   In particolare, su ogni curva chiusa $\oint_\gamma \omega = 0$.

---

## 3. Integrali superficiali di seconda specie (flusso)

Dato un campo $\mathbf{F}$ in $\mathbb{R}^3$ e una superficie orientata $S$ con versore normale $\mathbf{n}$:
$$\iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_S \mathbf{F} \cdot \mathbf{n}\,dS = \pm \iint_D \mathbf{F}(\boldsymbol{\sigma}(u,v)) \cdot (\boldsymbol{\sigma}_u \times \boldsymbol{\sigma}_v)\,du\,dv,$$
dove il segno $\pm$ si sceglie in modo che $\pm(\boldsymbol{\sigma}_u \times \boldsymbol{\sigma}_v)$ punti nella stessa direzione della normale $\mathbf{n}$ richiesta.

---

## 4. I tre grandi teoremi del calcolo vettoriale

### 1. Teorema di Gauss-Green (nel piano $\mathbb{R}^2$)
Se $D \subset \mathbb{R}^2$ è un dominio regolare con bordo $C = \partial D$ orientato **positivamente** (senso antiorario: $D$ a sinistra):
$$\oint_C P\,dx + Q\,dy = \iint_D \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) dx\,dy.$$
*Quando usarlo*: quando $P(x,y)$ o $Q(x,y)$ hanno termini impossibili da integrare direttamente (es. $\sin(\tan x)$ o $e^{\cos y}$), che spariscono derivando $P_y$ e $Q_x$!

### 2. Teorema di Stokes (nello spazio $\mathbb{R}^3$)
Se $S$ è una superficie regolare orientata con bordo $C = \partial S$ orientato coerentemente (regola della mano destra):
$$\iint_S \operatorname{curl}\mathbf{F} \cdot d\mathbf{S} = \oint_C \mathbf{F} \cdot d\mathbf{r}.$$
*Quando usarlo*: per trasformare un integrale di flusso del rotore su una superficie curva (es. una semisfera) in un semplice integrale di linea sul suo bordo (es. una circonferenza nel piano $z=0$)!

### 3. Teorema della divergenza (Gauss, in $\mathbb{R}^3$)
Se $E \subset \mathbb{R}^3$ è un solido limitato con frontiera chiusa $S = \partial E$ orientata con la **normale uscente**:
$$\iint_{\partial E} \mathbf{F} \cdot d\mathbf{S} = \iiint_E \operatorname{div}\mathbf{F}\,dx\,dy\,dz.$$
