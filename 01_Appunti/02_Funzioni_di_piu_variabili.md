# Modulo 2 — Funzioni di più variabili (10 ore)

## 1. Topologia in $\mathbb{R}^2$ e $\mathbb{R}^3$

Distanza euclidea in $\mathbb{R}^n$: $\|x - y\| = \sqrt{\sum_{i=1}^n (x_i - y_i)^2}$.
Intorno sferico (palla aperta) di centro $x_0$ e raggio $r > 0$: $B_r(x_0) = \{x \in \mathbb{R}^n : \|x - x_0\| < r\}$.

Dato $A \subseteq \mathbb{R}^n$:
- **Punto interno**: $\exists r > 0$ tale che $B_r(x_0) \subseteq A$.
- **Punto esterno**: $\exists r > 0$ tale che $B_r(x_0) \subseteq A^c$.
- **Punto di frontiera** ($\partial A$): ogni $B_r(x_0)$ contiene sia punti di $A$ sia punti di $A^c$.
- **Punto di accumulazione**: ogni $B_r(x_0)$ contiene almeno un punto di $A$ diverso da $x_0$.

Proprietà degli insiemi:
- **Aperto**: tutti i suoi punti sono interni ($A \cap \partial A = \emptyset$).
- **Chiuso**: il suo complementare è aperto (equivalente: $\partial A \subseteq A$, ovvero contiene tutti i suoi punti di accumulazione).
- **Limitato**: esiste $M > 0$ tale che $\|x\| \le M$ per ogni $x \in A$.
- **Compatto**: chiuso e limitato (Teorema di Heine-Borel in $\mathbb{R}^n$).
- **Connesso (per archi)**: ogni coppia di punti di $A$ può essere unita da una curva continua contenuta in $A$.
- **Convesso**: per ogni $x, y \in A$, il segmento che li unisce è contenuto in $A$ (convesso $\implies$ connesso).

---

## 2. Coordinate polari nel piano

$$\begin{cases} x = \rho \cos\theta \\ y = \rho \sin\theta \end{cases}, \qquad \rho = \sqrt{x^2 + y^2} \ge 0,\quad \theta \in [0, 2\pi).$$

Sono fondamentali sia per studiare i **limiti in $(0,0)$** sia per gli **integrali doppi**.

---

## 3. Funzioni reali di più variabili

Per $f : D \subseteq \mathbb{R}^2 \to \mathbb{R}$:
- **Dominio** $D$: insieme dei punti $(x,y)$ in cui $f$ è ben definita (denominatori $\neq 0$, argomenti di radici pari $\ge 0$, argomenti di logaritmi $> 0$, ecc.).
- **Immagine**: $f(D) = \{z \in \mathbb{R} : \exists (x,y)\in D,\ z = f(x,y)\}$.
- **Grafico**: $G_f = \{(x, y, f(x,y)) \in \mathbb{R}^3 : (x,y) \in D\}$ (è una superficie in $\mathbb{R}^3$).
- **Insiemi (curve) di livello**: $L_c = \{(x,y) \in D : f(x,y) = c\}$.

---

## 4. Limiti e continuità

$$\lim_{(x,y)\to(x_0,y_0)} f(x,y) = \ell \iff \forall \varepsilon > 0\ \exists \delta > 0 : 0 < \|(x,y)-(x_0,y_0)\| < \delta \implies |f(x,y) - \ell| < \varepsilon.$$

### Come risolvere un limite in $(0,0)$ all'esame
1. **Per dimostrare che il limite NON esiste** (molto frequente nei compiti della Prof.ssa Düzgün!):
   - Prova lungo le **rette** $y = mx$: se il limite dipende da $m$, il limite **non esiste** (es. $\frac{xy}{x^2+y^2}$ o $\frac{x^2-y^2}{x^2+y^2}$).
   - Se lungo tutte le rette il limite è uguale (es. $0$), prova lungo **parabole** $y = mx^2$ o curve $x = my^2$ (es. $\frac{2x^2y}{x^4+y^2}$ lungo $y = mx^2$ dà $\frac{2m}{1+m^2}$, che dipende da $m$!).
2. **Per dimostrare che il limite ESISTE e vale $\ell$**:
   - Passa a **coordinate polari** $x = \rho\cos\theta, y = \rho\sin\theta$ e cerca una maggiorazione **indipendente da $\theta$**:
     $$|f(\rho\cos\theta, \rho\sin\theta) - \ell| \le g(\rho) \xrightarrow[\rho\to 0^+]{} 0.$$
   - Attenzione: il fatto che $\lim_{\rho\to 0^+} f(\rho\cos\theta, \rho\sin\theta) = \ell$ per ogni $\theta$ fissato **NON basta**; serve la convergenza uniforme in $\theta$ (cioè la maggiorazione con $g(\rho)$)!

### Continuità e teoremi globali
$f$ è **continua** in $(x_0, y_0) \in D$ se $\lim_{(x,y)\to(x_0,y_0)} f(x,y) = f(x_0, y_0)$.
- **Teorema di Weierstrass**: se $K \subset \mathbb{R}^n$ è **compatto** (chiuso e limitato) e $f: K \to \mathbb{R}$ è continua, allora $f$ ammette **massimo e minimo assoluti (globali)** su $K$.
- **Teorema dei valori intermedi**: se $A \subseteq \mathbb{R}^n$ è **connesso** e $f: A \to \mathbb{R}$ è continua, allora $f(A)$ è un intervallo (assume tutti i valori compresi tra due qualsiasi suoi valori).

---

## 5. Funzioni vettoriali

Una funzione $\mathbf{f}: D \subseteq \mathbb{R}^n \to \mathbb{R}^m$ ha componenti $\mathbf{f}(\mathbf{x}) = (f_1(\mathbf{x}), \dots, f_m(\mathbf{x}))$.
- $\lim_{\mathbf{x}\to\mathbf{x}_0} \mathbf{f}(\mathbf{x}) = \mathbf{L} \iff \lim_{\mathbf{x}\to\mathbf{x}_0} f_i(\mathbf{x}) = L_i$ per ogni $i = 1, \dots, m$.
- $\mathbf{f}$ è continua in $\mathbf{x}_0 \iff$ tutte le sue componenti $f_i$ sono continue in $\mathbf{x}_0$.
