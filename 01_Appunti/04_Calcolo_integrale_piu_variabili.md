# Modulo 4 — Calcolo integrale in più variabili (15 ore)

## 1. Integrali doppi

Sia $f: D \subseteq \mathbb{R}^2 \to \mathbb{R}$ continua su un insieme misurabile $D$.

### Formule di riduzione (Fubini-Tonelli)
- **Dominio $y$-semplice** (normale rispetto a $x$): $D = \{(x,y) : a \le x \le b,\ g_1(x) \le y \le g_2(x)\}$:
  $$\iint_D f(x,y)\,dx\,dy = \int_a^b \left(\int_{g_1(x)}^{g_2(x)} f(x,y)\,dy\right) dx.$$
- **Dominio $x$-semplice** (normale rispetto a $y$): $D = \{(x,y) : c \le y \le d,\ h_1(y) \le x \le h_2(y)\}$:
  $$\iint_D f(x,y)\,dx\,dy = \int_c^d \left(\int_{h_1(y)}^{h_2(y)} f(x,y)\,dx\right) dy.$$

### Area e teorema della media
- **Area** di $D$: $\operatorname{Area}(D) = \iint_D 1\,dx\,dy$.
- **Teorema della media integrale**: se $D$ è compatto e connesso e $f \in C(D)$, esiste $(x_0, y_0) \in D$ tale che
  $$\iint_D f(x,y)\,dx\,dy = f(x_0, y_0) \cdot \operatorname{Area}(D).$$

### Cambiamento di variabili negli integrali doppi
Se $\Phi(u,v) = (x(u,v), y(u,v))$ è un diffeomorfismo da $D^*$ a $D$:
$$\iint_D f(x,y)\,dx\,dy = \iint_{D^*} f(x(u,v), y(u,v))\, |\det J_\Phi(u,v)|\,du\,dv.$$
- **Coordinate polari**: $x = r\cos\theta,\ y = r\sin\theta$, con $|\det J| = r$:
  $$dx\,dy = r\,dr\,d\theta.$$

---

## 2. Integrali tripli

### Formule di riduzione
- **Integrazione per fili** (proiezione sul piano $xy$): $E = \{(x,y,z) : (x,y) \in D,\ g_1(x,y) \le z \le g_2(x,y)\}$:
  $$\iiint_E f(x,y,z)\,dx\,dy\,dz = \iint_D \left(\int_{g_1(x,y)}^{g_2(x,y)} f(x,y,z)\,dz\right) dx\,dy.$$
- **Integrazione per strati** (sezioni a $z$ fissato): $E = \{(x,y,z) : a \le z \le b,\ (x,y) \in E_z\}$:
  $$\iiint_E f(x,y,z)\,dx\,dy\,dz = \int_a^b \left(\iint_{E_z} f(x,y,z)\,dx\,dy\right) dz.$$
- **Volume** di $E$: $\operatorname{Vol}(E) = \iiint_E 1\,dx\,dy\,dz$.

---

## 3. Cambiamenti di variabili in $\mathbb{R}^3$ (fondamentali all'esame!)

### Coordinate cilindriche
$$\begin{cases} x = r\cos\theta \\ y = r\sin\theta \\ z = z \end{cases} \qquad r \ge 0,\ \theta \in [0, 2\pi),\ z \in \mathbb{R}, \qquad dx\,dy\,dz = r\,dz\,dr\,d\theta.$$
- Ideali per **cilindri**, **paraboloidi** ($z = x^2+y^2 = r^2$) e **coni** ($z = \sqrt{x^2+y^2} = r$).

### Coordinate sferiche
$$\begin{cases} x = \rho\sin\phi\cos\theta \\ y = \rho\sin\phi\sin\theta \\ z = \rho\cos\phi \end{cases} \qquad \rho \ge 0,\ \phi \in [0, \pi],\ \theta \in [0, 2\pi),$$
$$dx\,dy\,dz = \rho^2 \sin\phi\,d\rho\,d\phi\,d\theta.$$
- Qui $\phi$ è l'angolo rispetto al semiasse positivo $z$ (colatitudine) e $\theta$ è l'angolo nel piano $xy$.
- Relazioni utili:
  - Sfera $x^2+y^2+z^2 = R^2 \iff \rho = R$.
  - Cono $z = \sqrt{x^2+y^2} \iff \rho\cos\phi = \rho\sin\phi \iff \phi = \frac{\pi}{4}$.
  - Primo ottante ($x,y,z \ge 0$): $\theta \in \left[0, \frac{\pi}{2}\right]$, $\phi \in \left[0, \frac{\pi}{2}\right]$.

---

## 4. Solidi di rotazione

- Ruotando attorno all'asse $z$ il dominio piano $D = \{(x,z) : a \le z \le b,\ 0 \le f(z) \le x \le g(z)\}$:
  $$V = \pi \int_a^b \left(g(z)^2 - f(z)^2\right) dz.$$
- **Teorema di Guldino (volumi)**: il volume ottenuto ruotando una regione piana $D$ di un angolo $2\pi$ attorno a una retta esterna al dominio è
  $$V = 2\pi \cdot d_G \cdot \operatorname{Area}(D),$$
  dove $d_G$ è la distanza del baricentro $G$ di $D$ dall'asse di rotazione.
