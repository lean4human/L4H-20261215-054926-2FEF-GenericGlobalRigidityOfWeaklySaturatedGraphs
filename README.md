# Generic global rigidity of weakly saturated graphs

## Original statement

Every generic placement in $\mathbb R^d$ is determined up to congruence by its edge lengths among placements in that space if and only if deleting at most $d$ vertices always leaves a connected graph.

## Source or original work

Oren Dubin and Yuval Peled, arXiv 2612.01128v1, Corollary 3.2.

## Definitions and assumptions

Let $d\ge2$, $n\ge d+2$, and let $G$ be a simple graph on $n$ vertices that can be completed by adding edges one at a time, each completing a new $K_{d+2}$. A placement is generic when its coordinates are algebraically independent over $\mathbb Q$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

On the structure of minimally weakly saturated graphs for cliques

https://arxiv.org/pdf/2612.01128v1

File SHA-256: 51c21ee4707a66bd6eb135613aa00a86d2664fbfb0854def745dc75ebb2b794b

p. 6, Corollary 3.2

Corollary 3.2. Fix r = d + 2≥ 4. Let G be a Kr-weakly saturated graph on at least r
vertices. Then G is generically globally rigid in Rd if and only if it is (d + 1)-connected
