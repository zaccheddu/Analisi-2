# Formulario di Analisi Matematica 2

Riferimento rapido per esercizi e prove d'esame (corso Prof.ssa Fatma Gamze Düzgün).

---

## 1. Serie numeriche e di potenze

| Strumento | Formula / Condizione | Risultato |
|---|---|---|
| Condizione necessaria | $\lim_{n\to\infty} a_n \neq 0$ | Non converge (se $a_n\ge 0$: diverge) |
| Serie geometrica | $\sum_{n=0}^\infty q^n$ | Converge a $\frac{1}{1-q}$ se $|q|<1$ |
| p-serie | $\sum_{n=1}^\infty \frac{1}{n^p}$ | Converge $\iff p > 1$ |
| Rapporto / Radice | $L = \lim \left|\frac{a_{n+1}}{a_n}\right|$ oppure $\lim \sqrt[n]{|a_n|}$ | $L<1$ conv., $L>1$ div., $L=1$ ? |
| Leibniz | $\sum (-1)^n u_n$: $u_n \ge 0$, decrescente, $u_n \to 0$ | Converge |
| Serie di potenze | $\sum a_n (x - x_0)^n$ | $R = \frac{1}{L}$, intervallo aperto $(x_0-R, x_0+R)$ + **controllare gli estremi!** |

---

## 2. Limiti, continuità, derivate e differenziabilità

- **Test non esistenza limite in $(0,0)$**: provare $y = mx$ e $y = mx^2$; se il limite dipende da $m$, il limite **non esiste**.
- **Catena**: $C^1 \implies$ Differenziabile $\implies$ Continua (se non continua $\implies$ **non differenziabile**!).
- **Derivate parziali con definizione**:
  $$f_x(0,0) = \lim_{h\to 0}\frac{f(h,0)-f(0,0)}{h}, \qquad f_y(0,0) = \lim_{h\to 0}\frac{f(0,h)-f(0,0)}{h}.$$
- **Derivata direzionale** lungo versore $\mathbf{v}=(v_1,v_2)$ ($\|\mathbf{v}\|=1$):
  $$D_{\mathbf{v}} f(0,0) = \lim_{h\to 0}\frac{f(hv_1, hv_2)-f(0,0)}{h}.$$
- **Piano tangente** a $z = f(x,y)$ in $P_0 = (x_0, y_0)$:
  $$z = f(x_0, y_0) + f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0).$$

---

## 3. Ottimizzazione libera e vincolata

- **Estremi liberi**: risolvi $\nabla f = (0,0)$, poi calcola $D = f_{xx}f_{yy} - f_{xy}^2$:
  - $D > 0,\ f_{xx} > 0 \implies$ **minimo relativo**;
  - $D > 0,\ f_{xx} < 0 \implies$ **massimo relativo**;
  - $D < 0 \implies$ **punto di sella**.
- **Moltiplicatori di Lagrange** su vincolo $g(x,y) = 0$:
  $$\begin{cases} \nabla f(x,y) = \lambda \nabla g(x,y) \\ g(x,y) = 0 \end{cases}$$
  Su un vincolo compatto (es. ellisse), valuta $f$ nei punti trovati per identificare massimo e minimo globali.

---

## 4. Cambiamenti di variabili negli integrali multipli

- **Polari (2D)**: $x = r\cos\theta,\ y = r\sin\theta$, $\quad dx\,dy = r\,dr\,d\theta$.
- **Cilindriche (3D)**: $x = r\cos\theta,\ y = r\sin\theta,\ z = z$, $\quad dx\,dy\,dz = r\,dz\,dr\,d\theta$.
- **Sferiche (3D)**: $x = \rho\sin\phi\cos\theta,\ y = \rho\sin\phi\sin\theta,\ z = \rho\cos\phi$, $\quad dx\,dy\,dz = \rho^2\sin\phi\,d\rho\,d\phi\,d\theta$.

---

## 5. Curve, superfici e campi vettoriali

- **Integrale curvilineo 1ª specie**: $\int_\gamma f\,ds = \int_a^b f(\mathbf{r}(t))\,\|\mathbf{r}'(t)\|\,dt$.
- **Integrale curvilineo 2ª specie**: $\int_\gamma P\,dx + Q\,dy = \int_a^b \big(P(\mathbf{r}(t))x'(t) + Q(\mathbf{r}(t))y'(t)\big)\,dt$.
- **Forma esatta**: $P_y = Q_x$ su dominio semplicemente connesso $\implies \exists U : U_x = P,\ U_y = Q$, e $\int_\gamma \omega = U(B) - U(A)$.
- **Teorema di Green** ($C = \partial D$ antiorario):
  $$\oint_C P\,dx + Q\,dy = \iint_D \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) dx\,dy.$$
- **Teorema di Stokes** ($C = \partial S$ mano destra):
  $$\iint_S \operatorname{curl}\mathbf{F} \cdot d\mathbf{S} = \oint_C \mathbf{F} \cdot d\mathbf{r}.$$
- **Teorema della divergenza** ($\partial E$ normale uscente):
  $$\iint_{\partial E} \mathbf{F} \cdot d\mathbf{S} = \iiint_E \operatorname{div}\mathbf{F}\,dx\,dy\,dz.$$
