# Allocations envy-free up to any two goods for at most four agents with additive valuations

## Original statement

Every instance with a set $N$ of $n$ agents, $1\le n\le 4$, a finite set $M$ of indivisible goods and nonnegative additive valuations admits a complete allocation that is EF2X, that is, EF$k$X with $k=2$.

## Source or original work

Arash Ashuri, Vasilis Gkatzelis and Alkmini Sgouritsa, EF2X exists for four agents, AAAI 2025, Theorems 3.1 and 4.1, as cited in Section 6, Conclusion, third paragraph, page 24, of arXiv 2612.02868 version 1 by Georgios Amanatidis, Anna Korfiati, Spyridon Matiatos and Alexandros A. Voudouris.

## Definitions and assumptions

Each $v_i$ is additive, $v_i(T)=\sum_{g\in T}v_i(g)$ with real $v_i(g)\ge 0$. A complete allocation partitions $M$ into pairwise disjoint bundles $X_i$, some possibly empty. $X$ is EF2X if for all $i,j\in N$ and every $D\subseteq X_j$ with $|D|=\min\{2,|X_j|\}$ we have $v_i(X_i)\ge v_i(X_j\setminus D)$; as in Definition 2.1, goods of value zero to agent $i$ may belong to $D$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 6, Conclusion, third paragraph

https://arxiv.org/pdf/2612.02868v1

Paper 6b2a254fc055d8e48efa9a53 / 3 / s6p3

SHA-256: 6e138cba9e3a9656870e4155ba87fe85ae40e856b172c07a79f16401132e11b5

Page 24, Section 6, Conclusion, third paragraph, third sentence, allocations envy-free up to any two goods for up to four agents

Still, already for k = 2 and general additive valuations, the existence of EF2X allocations alone is known only for up to four agents [Ashuri et al., 2025].
