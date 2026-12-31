---
layout: post
title: "The Landscape of Computational Complexity"
description: "An inclusion-hierarchy guide to computational complexity classes—from all languages and undecidability down to regular languages—with canonical problems, collapses, separations, and the open frontier."
image: /assets/computational-complexity-landscape.png
math: true
---

[![The Landscape of Computational Complexity](/assets/computational-complexity-landscape.png)](/assets/computational-complexity-landscape.png)

## Part 1: The Inclusion Hierarchy

Every decision problem is a *language* $$L \subseteq \Sigma^*$$ over a finite alphabet $$\Sigma$$. Below, we descend strictly from the universe of all languages down to constant-memory finite automata.

### 1. All Languages ($$\mathcal{P}(\Sigma^*)$$)

Every conceivable yes/no problem over finite strings. This set is uncountably infinite ($$2^{\aleph_0}$$), while there are only countably many Turing machines ($$\aleph_0$$), so almost all languages cannot even be recognized.

| Problem | Definition | Status & Intuition |
| :--- | :--- | :--- |
| $$EQ_{\mathrm{TM}}$$ | Whether two TMs accept the same language — $$\{\langle M_1, M_2 \rangle : L(M_1) = L(M_2)\}$$ | **Not in $$\mathrm{RE} \cup \mathrm{co}\text{-}\mathrm{RE}$$.** Neither equivalence nor non-equivalence is semi-decidable: both $$A_{\mathrm{TM}} \le_m EQ_{\mathrm{TM}}$$ and $$\overline{A}_{\mathrm{TM}} \le_m EQ_{\mathrm{TM}}$$ hold, ruling out membership in $$\mathrm{co}\text{-}\mathrm{RE}$$ and $$\mathrm{RE}$$ respectively. |

---

### 2. $$\mathrm{RE}$$ and $$\mathrm{co}\text{-}\mathrm{RE}$$

At the outer boundary of computability sit two dual classes of *semi-decidable* problems.

#### $$\mathrm{RE}$$ (Turing-Recognizable / Recursively Enumerable)
Problems where some TM halts and says "yes" on every yes-instance, though it may loop forever on no-instances. Equivalently, yes-instances admit finite halting witnesses. By **$$\mathrm{MIP}^* = \mathrm{RE}$$** (Ji, Natarajan, Vidick, Wright, and Yuen, 2020), multi-prover interactive proofs with quantumly entangled provers can verify *every* language in $$\mathrm{RE}$$—including the Halting Problem—refuting Connes' Embedding Problem in operator algebras.

| Problem | Definition | Status & Intuition |
| :--- | :--- | :--- |
| $$A_{\mathrm{TM}}$$ | Whether TM $$M$$ accepts input $$w$$ — $$\{\langle M, w \rangle : M \text{ accepts } w\}$$ | **Undecidable ($$\in \mathrm{RE} \setminus \mathrm{R}$$).** Recognized by simulating $$M$$ on $$w$$ with a universal TM; undecidable by diagonalization. |
| $$\mathrm{HALT}_{\mathrm{TM}}$$ | Whether TM $$M$$ halts on input $$w$$ — $$\{\langle M, w \rangle : M \text{ halts on } w\}$$ | **Undecidable ($$\in \mathrm{RE} \setminus \mathrm{R}$$).** Recognized by direct simulation; undecidable via $$A_{\mathrm{TM}} \le_m \mathrm{HALT}_{\mathrm{TM}}$$. |
| $$\mathrm{PCP}$$ | Post Correspondence Problem: whether a finite set of top/bottom string dominoes $$\{(t_i, b_i)\}$$ has a nonempty sequence with $$t_{i_1}\cdots t_{i_k} = b_{i_1}\cdots b_{i_k}$$ | **Undecidable ($$\in \mathrm{RE} \setminus \mathrm{R}$$).** Recognized by enumerating finite sequences; undecidable by encoding accepting TM computation histories ($$A_{\mathrm{TM}} \le_m \mathrm{PCP}$$). |

#### $$\mathrm{co}\text{-}\mathrm{RE}$$ (co-Turing-Recognizable)
Problems where some TM halts and says "no" on every no-instance, though it may loop forever on yes-instances. Equivalently, complements of $$\mathrm{RE}$$ ($$\overline{L} \in \mathrm{RE}$$): *no-instances* have finite refutations.

| Problem | Definition | Status & Intuition |
| :--- | :--- | :--- |
| $$\overline{A}_{\mathrm{TM}}$$ | Whether TM $$M$$ fails to accept input $$w$$ — $$\{\langle M, w \rangle : M \text{ does not accept } w\}$$ | **Undecidable ($$\in \mathrm{co}\text{-}\mathrm{RE} \setminus \mathrm{R}$$).** Complement of $$A_{\mathrm{TM}}$$; cannot be in $$\mathrm{RE}$$ without making $$A_{\mathrm{TM}}$$ decidable. |
| $$E_{\mathrm{TM}}$$ | Whether TM $$M$$ accepts no strings at all — $$\{\langle M \rangle : L(M) = \emptyset\}$$ | **Undecidable ($$\in \mathrm{co}\text{-}\mathrm{RE} \setminus \mathrm{R}$$).** $$\overline{E}_{\mathrm{TM}} \in \mathrm{RE}$$ by dovetailing $$M$$ across all inputs; undecidable via $$\overline{A}_{\mathrm{TM}} \le_m E_{\mathrm{TM}}$$. |
| $$\mathrm{ALL}_{\mathrm{CFG}}$$ | Whether context-free grammar $$G$$ generates every possible string — $$\{\langle G \rangle : L(G) = \Sigma^*\}$$ | **Undecidable ($$\in \mathrm{co}\text{-}\mathrm{RE} \setminus \mathrm{R}$$).** Refutable by finding one string $$w \notin L(G)$$ (since $$A_{\mathrm{CFG}}$$ is decidable); undecidable by building a CFG generating all *non-accepting* TM computation histories. |

---

### 3. $$\mathrm{DECIDABLE}$$ ($$\mathrm{R} = \mathrm{RE} \cap \mathrm{co}\text{-}\mathrm{RE}$$)

Problems solved by an algorithm (total TM) that always halts with a definite yes or no on every input. By **Post's Theorem**, $$\mathrm{R} = \mathrm{RE} \cap \mathrm{co}\text{-}\mathrm{RE}$$: running recognizers for $$L$$ and $$\overline{L}$$ in parallel guarantees termination. Strict separation $$\mathrm{EXPSPACE} \subsetneq \mathrm{R} \subsetneq \mathrm{RE}$$ holds via diagonalization (e.g., decidable theories like Presburger arithmetic or tower-time problems lie far above $$\mathrm{EXPSPACE}$$).

| Problem | Definition | Decision Procedure |
| :--- | :--- | :--- |
| $$A_{\mathrm{DFA}}$$ | Whether DFA $$B$$ accepts string $$w$$ — $$\{\langle B, w \rangle : B \text{ accepts } w\}$$ | Simulate $$B$$ on $$w$$ in $$O(\lvert w \rvert)$$ steps. |
| $$A_{\mathrm{CFG}}$$ | Whether CFG $$G$$ generates string $$w$$ — $$\{\langle G, w \rangle : G \text{ generates } w\}$$ | Convert $$G$$ to Chomsky Normal Form and search bounded-length derivations (at most $$2\lvert w \rvert - 1$$ steps for $$w \neq \varepsilon$$, or $$O(n^3)$$ via $$\mathrm{CYK}$$). |
| $$EQ_{\mathrm{DFA}}$$ | Whether two DFAs accept the same language — $$\{\langle A, B \rangle : L(A) = L(B)\}$$ | Build the product DFA for the symmetric difference $$(L(A)\setminus L(B)) \cup (L(B)\setminus L(A))$$ and test emptiness via graph reachability. |
| $$E_{\mathrm{CFG}}$$ | Whether CFG $$G$$ generates no strings — $$\{\langle G \rangle : L(G) = \emptyset\}$$ | Bottom-up mark terminals and generating nonterminals; accept iff start symbol $$S$$ is unmarked. |

*(Sharp contrast: for DFAs, membership, emptiness, and equivalence are all decidable; for CFGs, $$A_{\mathrm{CFG}}$$ and $$E_{\mathrm{CFG}}$$ remain decidable, whereas $$\mathrm{ALL}_{\mathrm{CFG}}$$ and $$EQ_{\mathrm{CFG}}$$ become undecidable.)*

---

### 4. $$\mathrm{EXPSPACE}$$

Problems solvable using exponential working memory, $$\mathrm{EXPSPACE} = \bigcup_{k \ge 1} \mathrm{SPACE}(2^{n^k})$$ (and by Savitch's Theorem, $$\mathrm{NEXPSPACE} = \mathrm{EXPSPACE}$$). By the Space Hierarchy Theorem, **$$\mathrm{PSPACE} \subsetneq \mathrm{EXPSPACE}$$**, making every $$\mathrm{EXPSPACE}$$-complete problem **provably intractable** (unconditionally outside $$\mathrm{PSPACE}$$ and $$\mathrm{P}$$).

| Problem | Definition | Status & Intuition |
| :--- | :--- | :--- |
| $$EQ_{\mathrm{REX}\uparrow}$$ | Whether two regular expressions extended with binary exponentiation ($$R^k$$, repeating $$R$$ exactly $$k$$ times) match the same language | **$$\mathrm{EXPSPACE}$$-complete** (Meyer–Stockmeyer, 1972). Expanding binary exponents blows up expression size exponentially; provably outside $$\mathrm{P}$$ and $$\mathrm{PSPACE}$$. |

---

### 5. $$\mathrm{EXPTIME}$$

Problems solvable deterministically in exponential time, $$\mathrm{EXPTIME} = \bigcup_{k \ge 1} \mathrm{TIME}(2^{n^k})$$. Trivially $$\mathrm{PSPACE} \subseteq \mathrm{EXPTIME} \subseteq \mathrm{EXPSPACE}$$ (a space-$$s$$ TM has $$2^{O(s)}$$ configurations, and a time-$$t$$ TM visits at most $$t$$ tape cells). By the Time Hierarchy Theorem, **$$\mathrm{P} \subsetneq \mathrm{EXPTIME}$$**, so $$\mathrm{EXPTIME}$$-complete problems are provably outside $$\mathrm{P}$$; whether $$\mathrm{PSPACE} \stackrel{?}{=} \mathrm{EXPTIME}$$ remains open.

| Problem | Definition | Status & Intuition |
| :--- | :--- | :--- |
| Generalized Chess & Go | Whether the first player has a forced win from an $$n \times n$$ board position (standard rules without polynomial move caps; Japanese ko rules for Go) | **$$\mathrm{EXPTIME}$$-complete** (Fraenkel–Lichtenstein 1981; Robson 1983). Unlike polynomially bounded games in $$\mathrm{PSPACE}$$, non-repeating game trees can reach exponential depth. |

---

### 6. $$\mathrm{PSPACE} = \mathrm{NPSPACE} = \mathrm{IP}$$

Problems solvable with polynomial working memory, even if they take exponential time ($$\mathrm{PSPACE} = \bigcup_{k \ge 1} \mathrm{SPACE}(n^k)$$). Because tape space is reusable, this tier hosts two dramatic collapses:
- **Savitch's Theorem (1970):** $$\mathrm{NSPACE}(f(n)) \subseteq \mathrm{SPACE}(f(n)^2)$$ for space-constructible $$f(n) \ge \log n$$, proving $$\mathrm{PSPACE} = \mathrm{NPSPACE}$$.
- **Shamir's Theorem (1992):** $$\mathrm{IP} = \mathrm{PSPACE}$$—interactive proof systems (a poly-time randomized verifier conversing with an unbounded prover) capture all of $$\mathrm{PSPACE}$$, via polynomial arithmetization and the sum-check protocol.

| Problem | Definition | Status & Intuition |
| :--- | :--- | :--- |
| $$\mathrm{TQBF}$$ | True Quantified Boolean Formulas: whether an alternating quantified formula $$\exists x_1 \forall x_2 \cdots Q_m x_m\,\phi(x_1,\dots,x_m)$$ is true | **$$\mathrm{PSPACE}$$-complete** (Stockmeyer–Meyer). Canonical problem capturing alternating quantification. |
| $$\mathrm{GG}$$ | Generalized Geography: whether the first player wins a two-player game of extending a simple path on a directed graph (first unable to move loses) | **$$\mathrm{PSPACE}$$-complete.** Direct reduction from $$\mathrm{TQBF}$$; archetype of polynomially bounded two-player strategy games. |
| $$EQ_{\mathrm{REX}}$$ | Whether two standard regular expressions (without exponentiation) match the same language | **$$\mathrm{PSPACE}$$-complete.** Convert to NFAs and test non-equivalence on-the-fly in $$\mathrm{NPSPACE} = \mathrm{PSPACE}$$ without materializing the exponentially large DFA. |
| $$\#\mathrm{SAT}$$ | Whether Boolean formula $$\phi$$ has exactly $$k$$ satisfying assignments — $$\{\langle \phi, k \rangle : \#\text{sat}(\phi) = k\}$$ | **In $$\mathrm{IP}$$** (LFKN, 1990). Proved via arithmetization + sum-check; establishes $$\mathrm{coNP} \subseteq \mathrm{IP}$$ and paved the way for $$\mathrm{IP} = \mathrm{PSPACE}$$. |

---

### 7. $$\mathrm{NP}$$ (Nondeterministic Polynomial Time)

Problems whose **yes-answers** have short certificates that can be checked in polynomial time (equivalently, decidable by a nondeterministic TM in polynomial time). By the **Cook–Levin Theorem (1971)**, $$\mathrm{SAT}$$ is $$\mathrm{NP}$$-complete under polynomial-time mapping reductions ($$\le_p$$): solving any $$\mathrm{NP}$$-complete problem in $$\mathrm{P}$$ collapses $$\mathrm{P} = \mathrm{NP}$$.

| Problem | Definition | Status & Intuition |
| :--- | :--- | :--- |
| $$\mathrm{SAT}$$ | Whether a Boolean formula $$\phi$$ admits a satisfying truth assignment | **$$\mathrm{NP}$$-complete** (Cook–Levin). Encodes poly-time TM computation tableaux directly into Boolean clauses. |
| $$\mathrm{3SAT}$$ | Whether a 3-CNF Boolean formula (clauses of $$\le 3$$ literals) is satisfiable | **$$\mathrm{NP}$$-complete.** Primary source problem for combinatorial $$\mathrm{NP}$$-hardness reductions. |
| $$\mathrm{CLIQUE}$$ | Whether an undirected graph $$G$$ contains $$k$$ mutually connected vertices | **$$\mathrm{NP}$$-complete** (Karp, 1972). Direct gadget reduction from $$\mathrm{3SAT}$$. |
| $$\mathrm{HAMPATH}$$ | Whether graph $$G$$ has a simple path from $$s$$ to $$t$$ visiting every vertex once | **$$\mathrm{NP}$$-complete** (Karp, 1972). Archetypal routing/ordering constraint problem. |
| $$\mathrm{SUBSET}\text{-}\mathrm{SUM}$$ | Whether some subset of binary integers $$\{a_1,\dots,a_n\}$$ sums to target $$t$$ | **Weakly $$\mathrm{NP}$$-complete.** Solvable in $$O(nt)$$ pseudo-polynomial DP time, which is exponential in the input bit-length $$\log t$$. |

---

### 8. $$\mathrm{coNP}$$ (Complement of $$\mathrm{NP}$$)

Problems whose **no-answers** have short counterexamples that can be checked in polynomial time (equivalently, complements of $$\mathrm{NP}$$: $$\overline{L} \in \mathrm{NP}$$). We know $$\mathrm{P} \subseteq \mathrm{coNP} \subseteq \mathrm{IP} = \mathrm{PSPACE}$$, while $$\mathrm{NP} \stackrel{?}{=} \mathrm{coNP}$$ is open (any $$\mathrm{coNP}$$-complete problem landing in $$\mathrm{NP}$$ collapses $$\mathrm{NP} = \mathrm{coNP}$$).

| Problem | Definition | Status & Intuition |
| :--- | :--- | :--- |
| $$\mathrm{UNSAT}$$ | Whether Boolean formula $$\phi$$ is false under *every* assignment ($$\overline{\mathrm{SAT}}$$) | **$$\mathrm{coNP}$$-complete.** A single satisfying assignment refutes membership. |
| $$\mathrm{TAUT}$$ | Whether Boolean formula $$\phi$$ is true under *every* assignment | **$$\mathrm{coNP}$$-complete.** Dual of $$\mathrm{UNSAT}$$ ($$\phi \in \mathrm{TAUT} \iff \neg\phi \in \mathrm{UNSAT}$$). |
| $$EQ_{\mathrm{BP}}$$ | Whether two general Boolean branching programs (DAGs branching on input bits) compute the same function | **$$\mathrm{coNP}$$-complete.** A single disagreeing input $$x$$ refutes equivalence; $$\mathrm{TAUT}$$ reduces to equivalence with the constant-$$1$$ branching program. |
| $$\mathrm{GNI}$$ | Graph Non-Isomorphism: whether two graphs $$G_1, G_2$$ are *not* structurally identical | **In $$\mathrm{coNP} \subseteq \mathrm{IP}$$, NOT believed $$\mathrm{coNP}$$-complete.** Refuted by exhibiting an isomorphism $$\pi$$. Crucially, $$\mathrm{GNI}$$ admits a 2-round interactive proof ($$\mathrm{IP}[2] / \mathrm{AM}$$, Goldreich–Micali–Wigderson 1986), so $$\mathrm{coNP}$$-completeness would collapse the Polynomial Hierarchy to $$\Sigma_2^p$$; Babai's (2015) quasipolynomial-time algorithm further points away from $$\mathrm{coNP}$$-completeness. |

---

### 9. $$\mathrm{NP} \cap \mathrm{coNP}$$

Problems where *both* yes-answers and no-answers have short, efficiently checkable proofs ("good characterizations"). Clearly $$\mathrm{P} \subseteq \mathrm{NP} \cap \mathrm{coNP}$$, and no problem here is $$\mathrm{NP}$$-complete unless $$\mathrm{NP} = \mathrm{coNP}$$. Several historic residents (Linear Programming, $$\mathrm{PRIMES}$$) eventually graduated into $$\mathrm{P}$$.

| Problem | Definition | Status & Intuition |
| :--- | :--- | :--- |
| $$\mathrm{FACTORING}$$ | Whether integer $$N$$ has a nontrivial factor $$d \le k$$ — $$\{\langle N, k \rangle : 1 < d < N,\ d \mid N,\ d \le k\}$$ | **In $$\mathrm{NP} \cap \mathrm{coNP}$$** (believed outside $$\mathrm{P}$$). The prime factorization of $$N$$—with each factor's primality certified in $$\mathrm{P}$$ via AKS (or Pratt certificates)—verifies both yes- and no-instances. Solvable in quantum polynomial time ($$\mathrm{BQP}$$) via Shor's algorithm. |

---

### 10. $$\mathrm{BPP}$$ *(Dashed Oval)*

Problems solvable in polynomial time by a randomized algorithm that is right at least 2/3 of the time on every input (two-sided error $$\le 1/3$$: $$\Pr[M(x)=1] \ge 2/3$$ if $$x \in L$$, and $$\le 1/3$$ if $$x \notin L$$). Repeating $$O(n)$$ independent trials and taking the majority vote drives error down to **$$2^{-n}$$** (by Chernoff bounds) at polynomial cost.

**Why the dashed oval straddles $$\mathrm{NP}$$ and $$\mathrm{coNP}$$:** We know $$\mathrm{P} \subseteq \mathrm{BPP} \subseteq \mathrm{PSPACE}$$ (tightened to $$\mathrm{BPP} \subseteq \Sigma_2^p \cap \Pi_2^p$$ by Sipser–Gács–Lautemann), yet both $$\mathrm{P} \stackrel{?}{=} \mathrm{BPP}$$ and the relationship between $$\mathrm{BPP}$$ and $$\mathrm{NP}/\mathrm{coNP}$$ remain open (neither $$\mathrm{BPP} \subseteq \mathrm{NP}$$ nor $$\mathrm{NP} \subseteq \mathrm{BPP}$$ is proven). Under standard hardness-vs-randomness assumptions (Impagliazzo–Wigderson, 1997), the entire dashed bubble is widely conjectured to collapse to $$\mathrm{P} = \mathrm{BPP}$$.

| Problem | Definition | Status & Intuition |
| :--- | :--- | :--- |
| $$EQ_{\mathrm{ROBP}}$$ | Whether two **Read-Once Branching Programs** (each input variable queried at most once per path) compute the same function | **In $$\mathrm{BPP}$$** (in fact $$\mathrm{coRP} \subseteq \mathrm{BPP} \cap \mathrm{coNP}$$, matching its dot on the diagram). Solved via **polynomial arithmetization** + the **Schwartz–Zippel lemma**: interpret each ROBP as a multilinear polynomial over a large finite field $$\mathbb{F}_q$$ and test equality at a random point in $$\mathbb{F}_q^n$$. Contrast with general $$EQ_{\mathrm{BP}}$$, which is $$\mathrm{coNP}$$-complete. |

---

### 11. $$\mathrm{P}$$ (Deterministic Polynomial Time)

Problems solvable efficiently by a deterministic algorithm in polynomial time, $$\mathrm{P} = \bigcup_{k \ge 1} \mathrm{TIME}(n^k)$$—the standard mathematical proxy for tractable computation. Closed under complement ($$\mathrm{P} = \mathrm{coP}$$), Boolean operations, and polynomial-time reductions.

| Problem | Definition | Algorithm & Significance |
| :--- | :--- | :--- |
| $$\mathrm{2SAT}$$ | Whether a 2-CNF Boolean formula (clauses of $$\le 2$$ literals) is satisfiable | Rewrite $$(a \lor b)$$ as $$(\neg a \to b) \land (\neg b \to a)$$ and check strongly connected components in linear time (in fact $$\mathrm{NL}$$-complete). Sharp phase transition from $$\mathrm{3SAT}$$. |
| $$\mathrm{CYK}$$ | Whether string $$w$$ belongs to a fixed context-free grammar $$G$$ (Cocke–Younger–Kasami parsing) | Bottom-up dynamic programming over substrings in $$O(n^3)$$ time, proving $$\mathrm{CFL} \subseteq \mathrm{P}$$. |
| $$\mathrm{PRIMES}$$ | Whether binary integer $$N$$ is prime | Unconditionally in $$\mathrm{P}$$ via **AKS** (Agrawal–Kayal–Saxena, 2002)—graduated from $$\mathrm{NP} \cap \mathrm{coNP} \cap \mathrm{coRP}$$ into deterministic polynomial time. |

---

### 12. $$\mathrm{CFL}$$ *(Dashed Oval)*

Languages generated by context-free grammars—equivalently, recognized by a finite-state machine equipped with one LIFO stack (nondeterministic pushdown automaton), capturing nested structure such as balanced parentheses and syntax trees.

**Why the dashed oval crosses $$\mathrm{L}$$ and $$\mathrm{NL}$$:**
- **Proven strict chain:** $$\mathrm{REG} \subsetneq \mathrm{CFL} \subsetneq \mathrm{P}$$, separating $$\mathrm{REG}$$ via $$\{0^n 1^n : n \ge 0\}$$ (Regular Pumping Lemma) and $$\mathrm{P}$$ via $$\{a^n b^n c^n : n \ge 0\}$$ (Context-Free Pumping Lemma) together with $$\mathrm{CYK}$$ in $$O(n^3)$$.
- **Incomparability / open overlap:** $$\{a^n b^n c^n : n \ge 0\}$$ is easily decided in deterministic log-space using three $$O(\log n)$$-bit counters, proving $$\mathrm{L} \not\subseteq \mathrm{CFL}$$ (hence $$\mathrm{NL} \not\subseteq \mathrm{CFL}$$). Conversely, whether $$\mathrm{CFL} \stackrel{?}{\subseteq} \mathrm{NL}$$ remains **open** (the tightest known general space upper bound is $$\mathrm{CFL} \subseteq \mathrm{SPACE}(\log^2 n)$$).

---

### 13. $$\mathrm{NL} = \mathrm{coNL}$$ (Nondeterministic Logarithmic Space)

Problems solvable by a nondeterministic machine using only logarithmic working memory—a read-only input tape plus $$O(\log n)$$ scratch space, i.e., just a constant number of pointers into the input ($$\mathrm{NL} = \mathrm{NSPACE}(\log n)$$). Because a log-space machine has at most $$2^{O(\log n)} = \mathrm{poly}(n)$$ configurations, $$\mathrm{L} \subseteq \mathrm{NL} \subseteq \mathrm{P}$$. By the **Immerman–Szelepcsényi Theorem (1987/1988)**, **$$\mathrm{NL} = \mathrm{coNL}$$** via *inductive counting* (computing exact reachable-node counts layer-by-layer in log-space to certify non-reachability).

| Problem | Definition | Status & Intuition |
| :--- | :--- | :--- |
| $$\mathrm{PATH}$$ | Whether a directed graph $$G$$ has a path from vertex $$s$$ to vertex $$t$$ | **$$\mathrm{NL}$$-complete** under **log-space reductions ($$\le_L$$)** (poly-time reductions would trivialize classes inside $$\mathrm{P}$$). Directly models reachability in an $$\mathrm{NL}$$ machine's configuration graph. *(Undirected reachability lies in $$\mathrm{L}$$ by Reingold, 2008.)* |

---

### 14. $$\mathrm{L}$$ (Deterministic Logarithmic Space)

Problems solvable deterministically using only logarithmic working memory—a constant number of counters or pointers into a read-only input ($$\mathrm{L} = \mathrm{SPACE}(\log n)$$), capturing integer arithmetic, $$\{a^n b^n c^n\}$$, and undirected graph connectivity. By the Space Hierarchy Theorem, **$$\mathrm{L} \subsetneq \mathrm{PSPACE} \subsetneq \mathrm{EXPSPACE}$$**, guaranteeing that at least one inclusion in the chain $$\mathrm{L} \subseteq \mathrm{NL} \subseteq \mathrm{P} \subseteq \mathrm{NP} \subseteq \mathrm{PSPACE}$$ is strict—even though every individual link remains open.

---

### 15. $$\mathrm{REG}$$ (Regular Languages)

Languages recognized with fixed, constant memory regardless of input length ($$\mathrm{REG} = \mathrm{SPACE}(O(1))$$)—finite automata (DFAs/NFAs) and standard regular expressions, processed in a single streaming pass. Strictly contained in both $$\mathrm{L}$$ and $$\mathrm{CFL}$$ ($$\{0^n 1^n\} \notin \mathrm{REG}$$ by the Pumping Lemma), with every standard decision problem ($$A_{\mathrm{DFA}}, E_{\mathrm{DFA}}, EQ_{\mathrm{DFA}}$$) decidable.

---

## Part 2: Reference Panels

### I. Proven Collapses & Equalities

| Equality | Theorem / Authors | Mechanism |
| :--- | :--- | :--- |
| $$\mathrm{NL} = \mathrm{coNL}$$ | Immerman–Szelepcsényi (1987–88) | Inductive counting of reachable configurations in $$O(\log n)$$ space. |
| $$\mathrm{PSPACE} = \mathrm{NPSPACE}$$ | Savitch (1970) | Divide-and-conquer midpoint reachability: $$\mathrm{NSPACE}(f(n)) \subseteq \mathrm{SPACE}(f(n)^2)$$. |
| $$\mathrm{IP} = \mathrm{PSPACE}$$ | Shamir (1992), building on LFKN | Arithmetization + sum-check protocol (also yielding $$\mathrm{coNP} \subseteq \mathrm{IP}$$). |
| $$\mathrm{MIP}^* = \mathrm{RE}$$ | Ji, Natarajan, Vidick, Wright, Yuen (2020) | Multi-prover interactive proofs sharing quantum entanglement verify all of $$\mathrm{RE}$$. |
| $$\mathrm{R} = \mathrm{RE} \cap \mathrm{co}\text{-}\mathrm{RE}$$ | Post's Theorem | Dovetail recognizers for $$L$$ and $$\overline{L}$$ in parallel; one must halt. |

---

### II. Proven Separations & Recent Bounds

| Result | Proof / Citation | Core Implication |
| :--- | :--- | :--- |
| $$\mathrm{REG} \subsetneq \mathrm{CFL} \subsetneq \mathrm{P}$$ | Pumping Lemmas · $$\mathrm{CYK}$$ $$O(n^3)$$ | Strict progression from finite state to stacks to general poly-time. |
| $$\mathrm{P} \subsetneq \mathrm{EXPTIME}$$ | Time Hierarchy Theorem | Exponential time strictly beats polynomial time (generalized games $$\notin \mathrm{P}$$). |
| $$\mathrm{L} \subsetneq \mathrm{PSPACE} \subsetneq \mathrm{EXPSPACE}$$ | Space Hierarchy Theorem | Strict memory ladder; $$EQ_{\mathrm{REX}\uparrow}$$ is provably outside $$\mathrm{PSPACE}$$. |
| $$\mathrm{EXPSPACE} \subsetneq \mathrm{R} \subsetneq \mathrm{RE}$$ | Diagonalization · $$A_{\mathrm{TM}}$$ | Arbitrarily hard decidable languages exist; halting is strictly beyond decidability. |
| $$\mathrm{TIME}(t) \subseteq \mathrm{SPACE}(\sqrt{t \log t})$$ | **Ryan Williams** (STOC 2025 / *J. ACM* 2026) | Multitape time-$$t$$ simulation in square-root space (details below). |
| $$\mathrm{VP} \neq \mathrm{VNP}$$ *(algebraic)* | **Valiant's Conjecture** (Lean 4 proofs, Nov 2026) | Algebraic separation of permanent vs. determinant (status note below). |

**Spotlight — Square-Root Space Simulation (Williams, STOC 2025 / *J. ACM* 2026):**
Every multitape Turing machine running in time $$t(n) \ge n$$ can be simulated in space $$O(\sqrt{t \log t})$$, dramatically breaking the 50-year-old $$O(t / \log t)$$ bound of Hopcroft–Paul–Valiant (1975/1977). Williams reduces time-bounded multitape simulation to implicitly defined instances of **Tree Evaluation** and invokes the Cook–Mertz $$O(\log n \cdot \log\log n)$$-space Tree Evaluation algorithm (STOC 2024). By the Space Hierarchy Theorem, this yields explicit problems in linear space $$O(n)$$ requiring $$\Omega(n^{2-\varepsilon})$$ multitape time for every $$\varepsilon > 0$$.

**Spotlight — Valiant's Conjecture $$\mathrm{VP} \neq \mathrm{VNP}$$ (Nov 2026):**
$$\mathrm{VP}$$ and $$\mathrm{VNP}$$ are Leslie Valiant's (1979) *algebraic* analogues of $$\mathrm{P}$$ and $$\mathrm{NP}$$ for families of polynomials computed by arithmetic circuits (archetypes: determinant $$\in \mathrm{VP}$$ vs. permanent, which is $$\mathrm{VNP}$$-complete). In November 2026, two independent AI-generated proofs formalized in Lean 4 were released (Anthropic/Claude and OpenAI), claiming $$\mathrm{VP} \neq \mathrm{VNP}$$ over every field. Both proofs are kernel-checked in Lean 4, with human mathematical review of the formal definitions and refereed peer verification underway as of December 2026. **Crucially:** algebraic $$\mathrm{VP} \neq \mathrm{VNP}$$ is a separation in the arithmetic circuit model and does **not** imply Boolean $$\mathrm{P} \neq \mathrm{NP}$$.

---

### III. The Open Frontier & Relativization Barrier

The central open inclusions of classical complexity theory:

$$\mathrm{L} \stackrel{?}{=} \mathrm{NL} \stackrel{?}{=} \mathrm{P} \stackrel{?}{=} \mathrm{NP} \stackrel{?}{=} \mathrm{coNP} \stackrel{?}{=} \mathrm{PSPACE}$$

$$\mathrm{P} \stackrel{?}{=} \mathrm{BPP} \qquad \mathrm{CFL} \stackrel{?}{\subseteq} \mathrm{NL} \qquad \mathrm{PSPACE} \stackrel{?}{=} \mathrm{EXPTIME}$$

*(Note: $$\mathrm{L} \subsetneq \mathrm{PSPACE}$$ ensures at least one inequality in the first chain is strict; for $$\mathrm{CFL}$$ vs. $$\mathrm{NL}$$, we already know $$\mathrm{NL} \not\subseteq \mathrm{CFL}$$ via $$\{a^n b^n c^n\}$$, so the open question is $$\mathrm{CFL} \stackrel{?}{\subseteq} \mathrm{NL}$$.)*

**Relativization Barrier (Baker–Gill–Solovay, 1975):**

$$\exists A:\ \mathrm{P}^A = \mathrm{NP}^A \qquad \text{and} \qquad \exists B:\ \mathrm{P}^B \neq \mathrm{NP}^B$$

There exist oracles $$A$$ (e.g., $$A = \mathrm{TQBF}$$) under which $$\mathrm{P}$$ and $$\mathrm{NP}$$ collapse, and oracles $$B$$ (built via diagonalization) under which they separate. Any proof technique that **relativizes**—i.e., remains valid when every Turing machine is granted black-box oracle access, as standard diagonalization and simulation arguments do—**cannot resolve $$\mathrm{P}$$ vs. $$\mathrm{NP}$$**. Breaking past relativization requires inspecting the *structure* of computation itself (such as arithmetization, which yielded $$\mathrm{IP} = \mathrm{PSPACE}$$). And as noted above, even a confirmed resolution of algebraic $$\mathrm{VP} \neq \mathrm{VNP}$$ does not imply Boolean $$\mathrm{P} \neq \mathrm{NP}$$.
