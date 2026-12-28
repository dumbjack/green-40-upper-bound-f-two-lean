# Green's Open Problem 40 (Upper Bound f(2) <= 1.4238)

## Overview & Original Problem
Ben Green's Open Problem 40 asks for the asymptotic minimal covering density $f(r) = \liminf_{n \to \infty} \min_{V + H(r) = \mathbb{F}_2^n} \frac{|V| |H(r)|}{2^n}$ of binary linear codes of covering radius $r$, where $H(r) = \{x \in \mathbb{F}_2^n : \mathrm{wt}(x) \le r\}$ is the Hamming ball of radius $r$. For $r = 2$, the classical upper bound $f(2) \le 1.4238$ appears in Cohen–Honkala–Litsyn–Lobstein [CHL97], and Kohlmeyer and Kruer (2026) proved the optimal bound $f(2) \le 1$.

## Formalized Statement(s)
Target declaration adapted verbatim from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/blob/017f9f77ee753c7a00de0171c9f73a19832b4e89/FormalConjectures/GreensOpenProblems/40.lean) (commit `017f9f77ee753c7a00de0171c9f73a19832b4e89`):
- `Green40.green_40.upper_bound_f_two`: `f 2 ≤ (1.4238 : ℝ≥0∞)`

- **Scope**: Full proof of the upstream theorem `Green40.green_40.upper_bound_f_two` (via the sharper internal lemma `UpperBoundFTwo.f_two_le_one : f 2 ≤ 1`).
- **Conditionality**: Unconditional.

## Mathematical Sources & Existing Formalizations
- **Original Proof**: Jensen Kohlmeyer & Liam Kruer (2026), *Asymptotically optimal binary linear covering codes of radius two* ([proof.pdf](https://liamkruer.com/assets/work/conjectures/problems/green-40/paper/proof.pdf)), proving $f(2) \le 1$; classical bound $f(2) \le 1.4238$ cited from G. Cohen, I. Honkala, S. Litsyn, and A. Lobstein, *Covering Codes* (North-Holland Mathematical Library, Vol. 54, Elsevier, 1997).
- **Upstream Statement**: `google-deepmind/formal-conjectures`, `FormalConjectures/GreensOpenProblems/40.lean` (commit `017f9f77ee753c7a00de0171c9f73a19832b4e89`).
- **Existing Lean Formalizations**: None known for `Green40.green_40.upper_bound_f_two` in `google-deepmind/formal-conjectures`, open upstream PRs, or Palomar Registry at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89`.

## Proof Strategy
The proof in `Solution.lean` implements the Kohlmeyer–Kruer (2026) construction in four stages:
1. **Finite Interpolation Operator**: Over $\mathbb{F}_{2^c}$ and $Z = (\mathbb{F}_{2^c} \times \mathrm{Fin}\,m) \to \mathbb{F}_{2^c}$, define $(D t)(s, j) = s \cdot t(s, j) + \sum_u t(u, j)$, $\iota(h)(s, j) = h_j$, and $(P t)_j = \lambda(\sum_{s \ne 0} t(s, j))$ for an $\mathbb{F}_2$-linear functional $\lambda$ with $\lambda(1) = 1$. Show that $(D + \rho\,\mathrm{id}) t = \iota(h)$ uniquely forces $t(s, j) = h_j \mathbf{1}_{s = \rho}$, so $P t = 0$ if $\rho = 0$ and $P t = h$ otherwise.
2. **Admissible Quadratic Maps & Doubling**: Starting from the seed admissible quadratic map at $(n, c) = (1, 1)$, apply the doubling step $(n, c) \mapsto (n + c + c \cdot 2^c \cdot (n - 1), 2c)$ via $Q_+(u, v, z, t) = (uv, Q(u, z) + Q(v, z) + P(vt), ut + D(vt) + \iota(Q(v, z)))$ to produce a sequence of admissible maps with exceptional codimension $c_r = 2^{r+1}$.
3. **Graph Repair into a Sum Basis**: For an admissible map with $c = 2p$, prove that the polarization $B_Q(a, z)$ is surjective whenever $a \ne 0$, and repair the graph $\Gamma_Q \subseteq V \times H$ with two small subspaces $A, B$ inside $\{0\} \times K \times H$ to obtain a sum basis $S = \Gamma_Q \cup A \cup B$ satisfying $S + S = V \times H$ and $2^n \le |S| \le 2^n + 2^{n - p + 1}$.
4. **Parity-Check Code & Density Bound**: Take the binary linear code $C = \ker \varphi$ with parity-check columns indexed by $S$. Then $C$ is a radius-2 covering subspace of $\mathbb{F}_2^{|S|}$ with $|C| \cdot |V \times H| = 2^{|S|}$. Combining $2 |H_2(N)| \le N^2 + N + 2$ with the elementary inequality $2^p (N^2 + N + 2) \le (2^p + 10) (2^n)^2$ yields $\mathrm{minDensity}(N_r, 2) \le 1 + 10 / 2^{2^r}$ for arbitrarily large $N_r$, giving $f(2) \le 1 \le 1.4238$.

## Reproduction
- **Lean toolchain**: `leanprover/lean4:v4.36.0`
- **Mathlib revision**: `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`

```bash
lake build Challenge Solution
```

## Attribution & AI Disclosure
Hong Haomiao (@dumbjack) directed the project, established the research selection criteria and maintains the repository. Gemini Neon generated and refined the Lean formalization. The proof was mechanically checked using Lean 4 and Mathlib. No independent human review of the mathematical proof is claimed.

## License
Apache-2.0 (see `LICENSE`).
