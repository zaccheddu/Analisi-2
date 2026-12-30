# Modulo 1 — Serie numeriche e di funzioni (10 ore)

## 1. Serie numeriche

Data una successione $\{a_n\}_{n \ge 0}$, la **serie numerica** $\sum_{n=0}^\infty a_n$ è definita tramite la successione delle **somme parziali** $S_N = \sum_{n=0}^N a_n$:
- **Convergente** se $\lim_{N\to\infty} S_N = S \in \mathbb{R}$ ($S$ è la somma della serie).
- **Divergente** se $\lim_{N\to\infty} S_N = \pm\infty$.
- **Indeterminata** (o oscillante) se il limite di $S_N$ non esiste.

### Condizione necessaria di convergenza (e criterio di Cauchy)
- **Criterio di Cauchy**: $\sum a_n$ converge $\iff \forall \varepsilon > 0\ \exists \bar{n}$ tale che $\left|\sum_{k=n+1}^{n+p} a_k\right| < \varepsilon$ per ogni $n > \bar{n}$ e $p \ge 1$.
- **Condizione necessaria** (importantissima nei parziali!):
  $$\sum_{n=0}^\infty a_n \text{ converge} \implies \lim_{n\to\infty} a_n = 0.$$
  *Contronominale (test di divergenza)*: se $\lim_{n\to\infty} a_n \neq 0$ (o non esiste), la serie **non converge** (se $a_n \ge 0$, diverge a $+\infty$).

### Serie notevoli
- **Serie geometrica**: $\sum_{n=0}^\infty q^n$ converge a $\frac{1}{1-q}$ se $|q| < 1$, diverge a $+\infty$ se $q \ge 1$, è indeterminata se $q \le -1$.
- **Serie armonica generalizzata (p-serie)**: $\sum_{n=1}^\infty \frac{1}{n^p}$ converge $\iff p > 1$, diverge a $+\infty$ se $p \le 1$.

---

## 2. Serie a termini positivi ($a_n \ge 0$)

Una serie a termini non negativi non può essere indeterminata: o converge o diverge a $+\infty$.

1. **Criterio del confronto**: se $0 \le a_n \le b_n$ definitivamente:
   - $\sum b_n$ converge $\implies \sum a_n$ converge;
   - $\sum a_n$ diverge $\implies \sum b_n$ diverge.
2. **Criterio del confronto asintotico**: se $a_n, b_n > 0$ e $\lim_{n\to\infty} \frac{a_n}{b_n} = \ell \in (0, +\infty)$, le due serie hanno lo stesso carattere.
3. **Criterio del rapporto (D'Alembert)**: se $a_n > 0$ e $\lim_{n\to\infty} \frac{a_{n+1}}{a_n} = L$:
   - $L < 1 \implies$ converge;
   - $L > 1 \implies$ diverge;
   - $L = 1 \implies$ inconcludente.
4. **Criterio della radice (Cauchy)**: se $a_n \ge 0$ e $\lim_{n\to\infty} \sqrt[n]{a_n} = L$:
   - $L < 1 \implies$ converge;
   - $L > 1 \implies$ diverge;
   - $L = 1 \implies$ inconcludente.
5. **Criterio di condensazione di Cauchy**: se $a_n \ge 0$ è decrescente, allora $\sum_{n=1}^\infty a_n$ ha lo stesso carattere di $\sum_{k=0}^\infty 2^k a_{2^k}$ (utile per serie con $\ln n$, es. $\sum \frac{1}{n(\ln n)^p}$).

---

## 3. Serie a termini di segno variabile

- **Convergenza assoluta**: $\sum a_n$ converge assolutamente se converge $\sum |a_n|$.
  - Teorema: **convergenza assoluta $\implies$ convergenza semplice** (il viceversa non vale).
- **Criterio di Leibniz** (per serie a segni alterni $\sum (-1)^n u_n$ con $u_n \ge 0$):
  Se:
  1. $u_n \ge 0$,
  2. $\{u_n\}$ è definitivamente decrescente ($u_{n+1} \le u_n$),
  3. $\lim_{n\to\infty} u_n = 0$,
  allora $\sum (-1)^n u_n$ **converge** (e l'errore troncando a $N$ è $|R_N| \le u_{N+1}$).

---

## 4. Successioni di funzioni

Sia $f_n : I \to \mathbb{R}$.
- **Convergenza puntuale** a $f$ su $I$: $\forall x \in I,\ \lim_{n\to\infty} f_n(x) = f(x)$.
- **Convergenza uniforme** a $f$ su $I$: $\lim_{n\to\infty} \sup_{x \in I} |f_n(x) - f(x)| = 0$.
- **Criterio di Cauchy uniforme**: $f_n$ converge uniformemente su $I \iff \forall \varepsilon > 0\ \exists \bar{n}$ tale che $\sup_{x\in I} |f_n(x) - f_m(x)| < \varepsilon$ per ogni $n,m > \bar{n}$.

### Teoremi di passaggio al limite
Se $f_n \to f$ **uniformemente** su $[a,b]$:
1. **Continuità**: se le $f_n$ sono continue, anche $f$ è continua.
2. **Integrazione**: $\lim_{n\to\infty} \int_a^b f_n(x)\,dx = \int_a^b f(x)\,dx$.
3. **Derivazione**: se le $f_n \in C^1([a,b])$, esiste $x_0$ in cui $f_n(x_0)$ converge, e $f_n' \to g$ **uniformemente**, allora $f_n \to f$ uniformemente, $f \in C^1$ e $f' = g$.

---

## 5. Serie di funzioni e serie di potenze

- **Convergenza totale** (Criterio di Weierstrass / M-test): $\sum f_n(x)$ converge totalmente su $I$ se esistono $M_n \ge 0$ tali che $|f_n(x)| \le M_n\ \forall x \in I$ e $\sum M_n < +\infty$.
  - Catena di implicazioni: **totale $\implies$ uniforme e assoluta $\implies$ puntuale**.

### Serie di potenze (argomento ricorrente in tutti i compiti!)
Forma generale centrata in $x_0$:
$$\sum_{n=0}^\infty a_n (x - x_0)^n.$$

**Procedura d'esame per trovare raggio $R$ e insieme di convergenza:**
1. Calcola $L = \lim_{n\to\infty} \left|\frac{a_{n+1}}{a_n}\right|$ oppure $L = \lim_{n\to\infty} \sqrt[n]{|a_n|}$ (formula di Cauchy-Hadamard: $L = \limsup \sqrt[n]{|a_n|}$).
2. Il **raggio di convergenza** è $R = \frac{1}{L}$ (con $R = +\infty$ se $L = 0$, $R = 0$ se $L = +\infty$).
3. La serie converge assolutamente nell'intervallo aperto $(x_0 - R, x_0 + R)$ (e totalmente su ogni compatto $[a,b] \subset (x_0-R, x_0+R)$), e non converge per $|x - x_0| > R$.
4. **Controlla sempre gli estremi** $x = x_0 - R$ e $x = x_0 + R$ sostituendoli nella serie e studiando le due serie numeriche risultanti (usando p-serie, confronto, Leibniz, ecc.).

---

## 6. Serie di Taylor e funzioni analitiche

Una funzione $f \in C^\infty(I)$ è **analitica** in $x_0 \in I$ se in un intorno di $x_0$ coincide con la sua serie di Taylor:
$$f(x) = \sum_{n=0}^\infty \frac{f^{(n)}(x_0)}{n!}(x - x_0)^n.$$

Sviluppi fondamentali (per $x_0 = 0$):
- $e^x = \sum_{n=0}^\infty \frac{x^n}{n!}$ ($R = +\infty$)
- $\sin x = \sum_{n=0}^\infty (-1)^n \frac{x^{2n+1}}{(2n+1)!}$ ($R = +\infty$)
- $\cos x = \sum_{n=0}^\infty (-1)^n \frac{x^{2n}}{(2n)!}$ ($R = +\infty$)
- $\frac{1}{1-x} = \sum_{n=0}^\infty x^n$ ($|x| < 1$)
- $\ln(1+x) = \sum_{n=1}^\infty (-1)^{n-1} \frac{x^n}{n}$ ($x \in (-1, 1]$)
