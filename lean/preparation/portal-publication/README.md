# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Minimum order in Schütte’s tournament problem for pairs

## Original statement

    The smallest order of a tournament in which every set of $2$ vertices has a common external dominator is $7$. Order $7$ is attained and every admissible order is at least $7$.

## Source or original work

    Paul Erdős, On a Problem in Graph Theory, The Mathematical Gazette 47 (1963), 220–223. Section 1, pp. 220–221, the two-town question, the cyclic construction, and lower bound (1) proved in Sections 2–3

## Definitions and assumptions

    A tournament has no loops and exactly one directed edge between each pair of distinct vertices. Write $x\to y$ for an edge from $x$ to $y$. For a positive integer $k$, an order $m$ is admissible if $m\ge k$ and some tournament of order $m$ has Schütte's property $S_k$. This property is
    $$\forall E\subseteq V,\quad |E|=k\ \Longrightarrow\ \exists x\in V\setminus E,\ \forall y\in E,\ x\to y.$$
