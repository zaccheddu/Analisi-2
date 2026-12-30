# Modulo 3 — Calcolo differenziale in più variabili (15 ore)

## 1. Derivate parziali, direzionali e gradiente

Sia $f: A \subseteq \mathbb{R}^2 \to \mathbb{R}$ con $A$ aperto e $P_0 = (x_0, y_0) \in A$.

### Derivate parziali (tramite definizione!)
$$f_x(x_0, y_0) = \frac{\partial f}{\partial x}(x_0, y_0) = \lim_{h\to 0} \frac{f(x_0 + h, y_0) - f(x_0, y_0)}{h},$$
$$f_y(x_0, y_0) = \frac{\partial f}{\partial y}(x_0, y_0) = \lim_{h\to 0} \frac{f(x_0, y_0 + h) - f(x_0, y_0)}{h}.$$
- **Gradiente**: $\nabla f(x_0, y_0) = \big(f_x(x_0, y_0),\, f_y(x_0, y_0)\big)$.

### Derivata direzionale
Dato un **versore** $\mathbf{v} = (v_1, v_2)$ con $\|\mathbf{v}\| = \sqrt{v_1^2 + v_2^2} = 1$:
$$D_{\mathbf{v}} f(x_0, y_0) = \lim_{h\to 0} \frac{f(x_0 + h v_1, y_0 + h v_2) - f(x_0, y_0)}{h}.$$
> **Attenzione d'esame**: la formula $D_{\mathbf{v}} f(P_0) = \nabla f(P_0) \cdot \mathbf{v}$ vale **solo se $f$ è differenziabile** in $P_0$! Se $f$ non è differenziabile (come nell'esercizio 2 della Prova Completa), bisogna usare per forza la **definizione**!

---

## 2. Differenziabilità e piano tangente

$f$ è **differenziabile** in $(x_0, y_0)$ se esistono $f_x(x_0, y_0)$ e $f_y(x_0, y_0)$ e vale:
$$\lim_{(h,k)\to(0,0)} \frac{f(x_0+h, y_0+k) - f(x_0, y_0) - f_x(x_0, y_0)h - f_y(x_0, y_0)k}{\sqrt{h^2 + k^2}} = 0.$$

### Relazioni fondamentali (chieste quasi sempre nei parziali!)
- **Differenziabile $\implies$ Continua** (quindi se NON è continua, NON è differenziabile!).
- **Differenziabile $\implies$ Esistono tutte le derivate direzionali** e $D_{\mathbf{v}} f(P_0) = \nabla f(P_0) \cdot \mathbf{v}$.
- **Teorema del differenziale totale**: se $f_x$ e $f_y$ esistono in un intorno di $P_0$ e sono **continue** in $P_0$ ($f \in C^1$), allora $f$ è differenziabile in $P_0$.
- **Attenzione**: l'esistenza delle derivate parziali (o di tutte le derivate direzionali) NON implica né continuità né differenziabilità!

### Piano tangente al grafico $z = f(x,y)$ in $P_0 = (x_0, y_0)$
Se $f$ è differenziabile in $P_0$:
$$z = f(x_0, y_0) + f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0).$$

---

## 3. Derivate di ordine superiore, matrice Hessiana e Taylor

- **Teorema di Schwarz**: se $f \in C^2(A)$, allora $f_{xy} = f_{yx}$.
- **Matrice Hessiana** in $\mathbb{R}^2$:
  $$H_f(x, y) = \begin{pmatrix} f_{xx}(x,y) & f_{xy}(x,y) \\ f_{yx}(x,y) & f_{yy}(x,y) \end{pmatrix}.$$
- **Formula di Taylor al secondo ordine** (con resto di Peano) centrata in $P_0 = (x_0, y_0)$ con $\mathbf{h} = (x-x_0, y-y_0)$:
  $$f(P_0 + \mathbf{h}) = f(P_0) + \nabla f(P_0) \cdot \mathbf{h} + \frac{1}{2} \mathbf{h}^T H_f(P_0) \mathbf{h} + o(\|\mathbf{h}\|^2).$$

---

## 4. Ottimizzazione libera (estremi relativi)

1. **Condizione necessaria (Teorema di Fermat)**: se $P_0$ è punto di estremo relativo interno e $f$ è differenziabile, allora $\nabla f(P_0) = \mathbf{0}$ (**punto critico** o stazionario), cioè:
   $$\begin{cases} f_x(x,y) = 0 \\ f_y(x,y) = 0 \end{cases}$$
2. **Test della matrice Hessiana** in un punto critico $P_0$: calcola $D = \det H_f(P_0) = f_{xx} f_{yy} - (f_{xy})^2$:
   - $D > 0$ e $f_{xx}(P_0) > 0 \implies$ **minimo relativo**;
   - $D > 0$ e $f_{xx}(P_0) < 0 \implies$ **massimo relativo**;
   - $D < 0 \implies$ **punto di sella**;
   - $D = 0 \implies$ test inconcludente (studiare il segno di $f(x,y) - f(P_0)$ vicino a $P_0$).

---

## 5. Ottimizzazione vincolata: Moltiplicatori di Lagrange

Per trovare gli estremi di $f(x,y)$ sul vincolo $g(x,y) = 0$ (con $f, g \in C^1$ e $\nabla g \neq \mathbf{0}$ sul vincolo):
1. Imposta il sistema $\nabla f(x,y) = \lambda \nabla g(x,y)$ insieme al vincolo:
   $$\begin{cases} f_x(x,y) = \lambda g_x(x,y) \\ f_y(x,y) = \lambda g_y(x,y) \\ g(x,y) = 0 \end{cases}$$
2. Trova tutte le soluzioni $(x, y)$ (eventualmente controllando i punti critici del vincolo dove $\nabla g = \mathbf{0}$).
3. Se il vincolo è **compatto** (es. circonferenza, ellisse), per Weierstrass esistono massimo e minimo globali: basta valutare $f$ in tutti i punti trovati e confrontare i valori!

---

## 6. Funzioni vettoriali: Matrice Jacobiana

Per $\mathbf{f} = (f_1, \dots, f_m) : A \subseteq \mathbb{R}^n \to \mathbb{R}^m$, la **matrice Jacobiana** è la matrice $m \times n$ delle derivate parziali:
$$J_{\mathbf{f}}(\mathbf{x}) = \begin{pmatrix} \frac{\partial f_1}{\partial x_1} & \cdots & \frac{\partial f_1}{\partial x_n} \\ \vdots & \ddots & \vdots \\ \frac{\partial f_m}{\partial x_1} & \cdots & \frac{\partial f_m}{\partial x_n} \end{pmatrix}.$$
- **Regola della catena**: $J_{\mathbf{g} \circ \mathbf{f}}(\mathbf{x}_0) = J_{\mathbf{g}}(\mathbf{f}(\mathbf{x}_0)) \cdot J_{\mathbf{f}}(\mathbf{x}_0)$.
