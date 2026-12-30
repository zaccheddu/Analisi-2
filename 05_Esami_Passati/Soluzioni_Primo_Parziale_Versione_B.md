# Soluzioni — Prima Prova Parziale di Analisi Matematica 2 (Versione B)
**Docente**: Fatma Gamze Düzgün — Università degli Studi di Cagliari

---

## Esercizio 1 (i) — 5 punti
**Testo**: Determinare se la serie è convergente o divergente:
$$\sum_{n=1}^\infty \frac{n^2 - 1}{n^2 + n}.$$

### Svolgimento
Controlliamo la **condizione necessaria di convergenza**:
$$\lim_{n\to\infty} a_n = \lim_{n\to\infty} \frac{n^2 - 1}{n^2 + n} = \lim_{n\to\infty} \frac{n^2\left(1 - \frac{1}{n^2}\right)}{n^2\left(1 + \frac{1}{n}\right)} = 1 \neq 0.$$
Poiché $\lim_{n\to\infty} a_n \neq 0$, la serie **non converge**. Essendo $a_n \ge 0$ per ogni $n \ge 1$ (serie a termini non negativi), la serie **diverge a $+\infty$**.

---

## Esercizio 1 (ii) — 5 punti
**Testo**: Determinare l'insieme e il raggio di convergenza della serie di potenze:
$$\sum_{n=0}^\infty \frac{(x - 2)^n}{(n+1) 3^n}.$$

### Svolgimento
La serie è centrata in $x_0 = 2$ con coefficienti $a_n = \frac{1}{(n+1)3^n}$.

1. **Raggio di convergenza** (criterio del rapporto):
   $$L = \lim_{n\to\infty} \left|\frac{a_{n+1}}{a_n}\right| = \lim_{n\to\infty} \frac{(n+1) 3^n}{(n+2) 3^{n+1}} = \lim_{n\to\infty} \frac{1}{3} \cdot \frac{n+1}{n+2} = \frac{1}{3}.$$
   Quindi il **raggio di convergenza** è:
   $$R = \frac{1}{L} = 3.$$
   L'intervallo aperto di convergenza assoluta è $(x_0 - R, x_0 + R) = (2 - 3, 2 + 3) = (-1, 5)$.

2. **Studio degli estremi**:
   - Per $x = 5$:
     $$\sum_{n=0}^\infty \frac{(5 - 2)^n}{(n+1) 3^n} = \sum_{n=0}^\infty \frac{3^n}{(n+1) 3^n} = \sum_{n=0}^\infty \frac{1}{n+1}.$$
     È la **serie armonica** ($p = 1$), che **diverge** a $+\infty$.
   - Per $x = -1$:
     $$\sum_{n=0}^\infty \frac{(-1 - 2)^n}{(n+1) 3^n} = \sum_{n=0}^\infty \frac{(-3)^n}{(n+1) 3^n} = \sum_{n=0}^\infty \frac{(-1)^n}{n+1}.$$
     È una serie a segni alterni con $u_n = \frac{1}{n+1}$:
     - $u_n > 0$ per ogni $n \ge 0$,
     - $\{u_n\}$ è strettamente decrescente,
     - $\lim_{n\to\infty} u_n = 0$.
     Per il **criterio di Leibniz**, la serie **converge** (semplicemente).

**Conclusione**:
- **Raggio di convergenza**: $R = 3$
- **Insieme di convergenza**: $[-1, 5)$

---

## Esercizio 2 — 10 punti
**Testo**: Sia
$$f(x,y) = \begin{cases} \dfrac{x^2 - y^2}{x^2 + y^2}, & (x,y) \neq (0,0) \\ 0, & (x,y) = (0,0). \end{cases}$$

### (i) Continuità e differenziabilità in $(0,0)$ (5p)
Calcoliamo il limite lungo gli assi coordinati (o lungo le rette $y = mx$):
- Lungo l'asse $x$ ($y = 0, x \neq 0$):
  $$\lim_{x \to 0} f(x, 0) = \lim_{x \to 0} \frac{x^2}{x^2} = 1.$$
- Lungo l'asse $y$ ($x = 0, y \neq 0$):
  $$\lim_{y \to 0} f(0, y) = \lim_{y \to 0} \frac{-y^2}{y^2} = -1.$$

Poiché i due limiti sono diversi ($1 \neq -1$), $\lim_{(x,y)\to(0,0)} f(x,y)$ **non esiste**.
- $f$ **non è continua** in $(0,0)$.
- Poiché differenziabilità $\implies$ continuità, $f$ **non è differenziabile** in $(0,0)$.

### (ii) Calcolo di $f_x(0,0)$ e $f_y(0,0)$ tramite definizione (5p)
- Derivata parziale rispetto a $x$:
  $$f_x(0,0) = \lim_{h \to 0} \frac{f(h, 0) - f(0,0)}{h} = \lim_{h \to 0} \frac{1 - 0}{h} = \lim_{h \to 0} \frac{1}{h},$$
  che **non esiste** (vale $+\infty$ per $h \to 0^+$ e $-\infty$ per $h \to 0^-$).
- Derivata parziale rispetto a $y$:
  $$f_y(0,0) = \lim_{h \to 0} \frac{f(0, h) - f(0,0)}{h} = \lim_{h \to 0} \frac{-1 - 0}{h} = \lim_{h \to 0} \left(-\frac{1}{h}\right),$$
  che **non esiste** (vale $-\infty$ per $h \to 0^+$ e $+\infty$ per $h \to 0^-$).

**Conclusione**: Né $f_x(0,0)$ né $f_y(0,0)$ esistono.

---

## Esercizio 3 (i) — 5 punti
**Testo**: Trovare l'equazione del piano tangente alla superficie definita dalla funzione
$$f(x,y) = x^3 - x^2 y + y^2 - 2x + 3y - 2$$
nel punto $P_0 = (-1, 3)$.

### Svolgimento
La funzione è un polinomio, quindi di classe $C^\infty(\mathbb{R}^2)$. Calcoliamo il valore e le derivate parziali in $P_0 = (-1, 3)$:
- Valore della funzione:
  $$f(-1, 3) = (-1)^3 - (-1)^2(3) + 3^2 - 2(-1) + 3(3) - 2 = -1 - 3 + 9 + 2 + 9 - 2 = 14.$$
- Derivate parziali:
  $$f_x(x,y) = 3x^2 - 2xy - 2 \implies f_x(-1, 3) = 3(-1)^2 - 2(-1)(3) - 2 = 3 + 6 - 2 = 7,$$
  $$f_y(x,y) = -x^2 + 2y + 3 \implies f_y(-1, 3) = -(-1)^2 + 2(3) + 3 = -1 + 6 + 3 = 8.$$

Equazione del piano tangente:
$$z = f(-1, 3) + f_x(-1, 3)(x + 1) + f_y(-1, 3)(y - 3)$$
$$z = 14 + 7(x + 1) + 8(y - 3) = 14 + 7x + 7 + 8y - 24 = 7x + 8y - 3.$$

**Risposta**: $z = 7x + 8y - 3$ (oppure $7x + 8y - z - 3 = 0$).

---

## Esercizio 3 (ii) — 5 punti
**Testo**: Determinare gli estremi relativi della funzione
$$f(x,y) = -3 + 7x + 7x^2 + 3y + 6y^2.$$

### Svolgimento
1. **Punti critici** ($\nabla f(x,y) = (0,0)$):
   $$\begin{cases} f_x(x,y) = 7 + 14x = 0 \\ f_y(x,y) = 3 + 12y = 0 \end{cases} \implies \begin{cases} x = -\dfrac{1}{2} \\[6pt] y = -\dfrac{1}{4}. \end{cases}$$
   Unico punto critico: $P = \left(-\frac{1}{2}, -\frac{1}{4}\right)$.

2. **Matrice Hessiana**:
   $$f_{xx} = 14, \qquad f_{yy} = 12, \qquad f_{xy} = f_{yx} = 0.$$
   $$H_f\left(-\frac{1}{2}, -\frac{1}{4}\right) = \begin{pmatrix} 14 & 0 \\ 0 & 12 \end{pmatrix}.$$
   Poiché $\det H_f = 14 \cdot 12 = 168 > 0$ e $f_{xx} = 14 > 0$, il punto $P = \left(-\frac{1}{2}, -\frac{1}{4}\right)$ è un **punto di minimo relativo** (e anche globale).

3. **Valore del minimo**:
   $$f\left(-\frac{1}{2}, -\frac{1}{4}\right) = -3 - \frac{7}{2} + \frac{7}{4} - \frac{3}{4} + \frac{6}{16} = -3 - \frac{7}{4} - \frac{3}{8} = -\frac{24 + 14 + 3}{8} = -\frac{41}{8}.$$

**Conclusione**: Unico punto di minimo relativo in $\left(-\frac{1}{2}, -\frac{1}{4}\right)$ con valore $-\frac{41}{8}$.
