# Approximate Equilibria

- **Prerequisites**: `Nash Equilibrium`, `PPAD-Completeness`
- **Related Notes**: `Correlated Equilibrium` | `Regret Minimization` | `Alpha-Beta Pruning`
- **Interview priority**: High (AI / Engineering)
- **Tagged Companies**: OpenAI, DeepMind, Tesla, Waymo
- **Last updated**: 24-12-2025

---

## Overview

Since finding a perfect Nash Equilibrium is **PPAD-Complete** (computationally hard), many real-world systems and AIs settle for an **Approximate Equilibrium** (or $\epsilon$-Nash). 

An approximate equilibrium is a strategy profile where no player can improve their payoff by more than a tiny amount $\epsilon$ by switching strategies. In practice, if $\epsilon$ is small enough (e.g., $0.0001), the players are "satisfied enough" to stop changing their behavior.

## Formal Definition: $\epsilon$-Nash Equilibrium

A strategy profile $s$ is an **$\epsilon$-Nash Equilibrium** if for every player $i$ and every possible strategy $s_i'$:
$$u_i(s_i, s_{-i}) \geq u_i(s_i', s_{-i}) - \epsilon$$

In plain English: **"Changing my mind might help me, but it's only worth a few cents, so I won't bother."**

## Why it's the Standard for AI

In complex games like **Poker** or **StarCraft II**, the number of possible states is larger than the number of atoms in the universe.
1.  **Impossible to solve**: We can never find the true $0$-Nash point.
2.  **Statistically indistinguishable**: If an AI plays with a regret ($ \epsilon $) that is smaller than the luck/variance of the game, it is effectively perfect in human eyes.
3.  **Stability**: Learning algorithms (like CFR) naturally converge toward $\epsilon$-Nash as they reduce their "Regret" over time.

## Approximate vs. Exact Complexity

- Finding an **Exact** Nash Equilibrium: **PPAD-Complete**.
- Finding an **Approximate** Nash Equity: We believe it might be easier, but for very small $\epsilon$, it remains a significant computational challenge.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
