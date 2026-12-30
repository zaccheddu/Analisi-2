# Soluzioni — Prima Prova Parziale di Analisi Matematica 2 (Versione A)
**Docente**: Fatma Gamze Düzgün — Università degli Studi di Cagliari

---

## Esercizio 1 (i) — 5 punti
**Testo**: Determinare se la serie è convergente o divergente:
$$\sum_{n=0}^\infty \frac{4n^2 + n^3}{10 + 2n^3}.$$

### Svolgimento
Verifichiamo la **condizione necessaria di convergenza** calcolando il limite del termine generale $a_n$:
$$\lim_{n\to\infty} a_n = \lim_{n\to\infty} \frac{4n^2 + n^3}{10 + 2n^3} = \lim_{n\to\infty} \frac{n^3\left(\frac{4}{n} + 1\right)}{n^3\left(\frac{10}{n^3} + 2\right)} = \frac{1}{2} \neq 0.$$
Poiché $\lim_{n\to\infty} a_n \neq 0$, la serie **non converge**. Inoltre, essendo $a_n \ge 0$ per ogni $n \ge 0$ (serie a termini non negativi), la serie **diverge a $+\infty$**.

---

## Esercizio 1 (ii) — 5 punti
**Testo**: Determinare l'insieme e il raggio di convergenza della serie di potenze:
$$\sum_{n=1}^\infty \frac{1}{3^n (n+1)^3} x^n.$$

### Svolgimento
La serie è centrata in $x_0 = 0$ con coefficienti $a_n = \frac{1}{3^n (n+1)^3}$.

1. **Raggio di convergenza** (criterio del rapporto):
   $$L = \lim_{n\to\infty} \left|\frac{a_{n+1}}{a_n}\right| = \lim_{n\to\infty} \frac{3^n (n+1)^3}{3^{n+1} (n+2)^3} = \lim_{n\to\infty} \frac{1}{3} \left(\frac{n+1}{n+2}\right)^3 = \frac{1}{3}.$$
   Pertanto il **raggio di convergenza** è:
   $$R = \frac{1}{L} = 3.$$
   La serie converge assolutamente nell'intervallo aperto $(-3, 3)$ e non converge per $|x| > 3$.

2. **Studio degli estremi**:
   - Per $x = 3$:
     $$\sum_{n=1}^\infty \frac{3^n}{3^n (n+1)^3} = \sum_{n=1}^\infty \frac{1}{(n+1)^3}.$$
     È una serie armonica generalizzata (p-serie) traslata con $p = 3 > 1$, quindi **converge**.
   - Per $x = -3$:
     $$\sum_{n=1}^\infty \frac{(-3)^n}{3^n (n+1)^3} = \sum_{n=1}^\infty \frac{(-1)^n}{(n+1)^3}.$$
     La serie dei valori assoluti $\sum_{n=1}^\infty \frac{1}{(n+1)^3}$ converge (come appena visto), dunque la serie **converge assolutamente** (e quindi converge).

**Conclusione**:
- **Raggio di convergenza**: $R = 3$
- **Insieme di convergenza**: $[-3, 3]$

---

## Esercizio 2 — 10 punti
**Testo**: Sia
$$f(x,y) = \begin{cases} \dfrac{xy}{x^2 + y^2}, & (x,y) \neq (0,0) \\ 0, & (x,y) = (0,0). \end{cases}$$

### (i) Continuità e differenziabilità in $(0,0)$ (5p)
Studiamo il limite di $f(x,y)$ per $(x,y) \to (0,0)$ restringendo la funzione alle rette $y = mx$ ($x \neq 0$):
$$\lim_{\substack{x \to 0 \\ y = mx}} f(x, mx) = \lim_{x \to 0} \frac{x \cdot mx}{x^2 + m^2 x^2} = \lim_{x \to 0} \frac{m x^2}{(1 + m^2)x^2} = \frac{m}{1 + m^2}.$$
Poiché il risultato dipende da $m$ (ad esempio per $m = 0$ vale $0$, mentre per $m = 1$ vale $\frac{1}{2}$), il limite $\lim_{(x,y)\to(0,0)} f(x,y)$ **non esiste**.

- Dunque $f$ **non è continua** in $(0,0)$.
- Poiché la differenziabilità implica la continuità ($\text{diff.} \implies \text{cont.}$), segue immediatamente che $f$ **non è differenziabile** in $(0,0)$.

### (ii) Calcolo di $f_x(0,0)$ e $f_y(0,0)$ tramite definizione (5p)
- Derivata parziale rispetto a $x$:
  $$f_x(0,0) = \lim_{h \to 0} \frac{f(0+h, 0) - f(0,0)}{h} = \lim_{h \to 0} \frac{\frac{h \cdot 0}{h^2 + 0} - 0}{h} = \lim_{h \to 0} \frac{0}{h} = 0.$$
- Derivata parziale rispetto a $y$:
  $$f_y(0,0) = \lim_{h \to 0} \frac{f(0, 0+h) - f(0,0)}{h} = \lim_{h \to 0} \frac{\frac{0 \cdot h}{0 + h^2} - 0}{h} = \lim_{h \to 0} \frac{0}{h} = 0.$$

**Conclusione**: $f_x(0,0) = 0$ e $f_y(0,0) = 0$ (esistono entrambe pur non essendo $f$ continua!).

---

## Esercizio 3 (i) — 5 punti
**Testo**: Trovare l'equazione del piano tangente alla superficie definita dalla funzione
$$f(x,y) = 2x^2 - 3xy + 8y^2 + 2x - 4y + 4$$
nel punto $P_0 = (2, -1)$.

### Svolgimento
Poiché $f$ è un polinomio, è di classe $C^\infty(\mathbb{R}^2)$ (quindi differenziabile). Calcoliamo $f(P_0)$ e le derivate parziali in $P_0 = (2, -1)$:
- Valore della funzione:
  $$f(2, -1) = 2(2)^2 - 3(2)(-1) + 8(-1)^2 + 2(2) - 4(-1) + 4 = 8 + 6 + 8 + 4 + 4 + 4 = 34.$$
- Derivate parziali:
  $$f_x(x,y) = 4x - 3y + 2 \implies f_x(2,-1) = 4(2) - 3(-1) + 2 = 8 + 3 + 2 = 13,$$
  $$f_y(x,y) = -3x + 16y - 4 \implies f_y(2,-1) = -3(2) + 16(-1) - 4 = -6 - 16 - 4 = -26.$$

L'equazione del piano tangente è:
$$z = f(2,-1) + f_x(2,-1)(x - 2) + f_y(2,-1)(y + 1)$$
$$z = 34 + 13(x - 2) - 26(y + 1) = 34 + 13x - 26 - 26y - 26 = 13x - 26y - 18.$$

**Risposta**: $z = 13x - 26y - 18$ (oppure $13x - 26y - z - 18 = 0$).

---

## Esercizio 3 (ii) — 5 punti
**Testo**: Determinare gli estremi relativi della funzione
$$f(x,y) = 4x^2 + 9y^2 + 8x - 36y + 24.$$

### Svolgimento
1. **Ricerca dei punti critici** ($\nabla f(x,y) = (0,0)$):
   $$\begin{cases} f_x(x,y) = 8x + 8 = 0 \\ f_y(x,y) = 18y - 36 = 0 \end{cases} \implies \begin{cases} x = -1 \\ y = 2. \end{cases}$$
   L'unico punto critico è $P = (-1, 2)$.

2. **Classificazione tramite matrice Hessiana**:
   $$f_{xx} = 8, \qquad f_{yy} = 18, \qquad f_{xy} = f_{yx} = 0.$$
   $$H_f(-1, 2) = \begin{pmatrix} 8 & 0 \\ 0 & 18 \end{pmatrix}.$$
   Calcoliamo il determinante:
   $$\det H_f(-1, 2) = 8 \cdot 18 - 0^2 = 144 > 0, \qquad f_{xx}(-1, 2) = 8 > 0.$$
   Pertanto $P = (-1, 2)$ è un **punto di minimo relativo** (in realtà anche globale, dato che $f(x,y) = 4(x+1)^2 + 9(y-2)^2 - 16$).

3. **Valore del minimo**:
   $$f(-1, 2) = 4(-1)^2 + 9(2)^2 + 8(-1) - 36(2) + 24 = 4 + 36 - 8 - 72 + 24 = -16.$$

**Conclusione**: Unico punto di minimo relativo in $(-1, 2)$ con valore $f(-1, 2) = -16$.
