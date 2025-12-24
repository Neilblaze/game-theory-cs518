# Correlated Equilibrium

- **Prerequisites**: `Nash Equilibrium`, `Mixed Strategy Equilibrium`
- **Related Notes**: `Coordination Games` | `Battle of the Sexes` | `Traffic Signal`
- **Interview priority**: Medium (Unless in Algorithmic Game Theory)
- **Tagged Companies**: Google DeepMind, OpenAI
- **Last updated**: 24-12-2025

---

## Overview

A **Correlated Equilibrium** is a generalization of the Nash Equilibrium. In a Nash Equilibrium, players choose their strategies independently (randomizing their own coins). In a Correlated Equilibrium, players can coordinate their actions based on a **shared signal** (a "Correlating Device").

Think of a **Traffic Light**:
- Without the light, the intersection is a game of "Chicken."
- The light is a signal. It tells Player 1 "Go" and Player 2 "Stop."
- Because they both believe the other will follow the signal, they have no incentive to deviate. This is a Correlated Equilibrium.

## Formal Definition

A probability distribution $P$ over the possible action profiles $A$ is a **Correlated Equilibrium** if, for every player $i$, when they are told to take action $a_i$ (according to the distribution), they cannot improve their expected utility by choosing a different action $a_i'$, assuming all other players follow their suggested actions.

## Core Intuition: The Trusted Advisor

Imagine an Advisor who flips a coin in private and then whispers a suggestion to each player.
- The Advisor whispers: "Alice, you should play Heads."
- Alice now knows the Advisor's coin came up in a way that *favors* Heads.
- If Alice knowing this still finds Heads to be her best move (given Bob will also follow his whisper), then the Advisor's distribution is a Correlated Equilibrium.

## Why it Matters

Correlated Equilibrium is significant because:
1.  **Higher Payoffs**: It can achieve higher total social welfare than any Nash Equilibrium.
2.  **Computational Ease**: Finding a Correlated Equilibrium is a **Linear Programming** problem (easy), while finding a Nash Equilibrium is **PPAD-Complete** (hard).
3.  **Natural Learning**: Many simple learning algorithms (like **Regret Matching**) converge to a Correlated Equilibrium naturally.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
