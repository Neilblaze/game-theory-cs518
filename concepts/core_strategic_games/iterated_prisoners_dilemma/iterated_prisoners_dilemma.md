# Iterated Prisoner's Dilemma

- **Prerequisites**: `Prisoner's Dilemma`, `Backward Induction`
- **Related Notes**: `Folk Theorem` | `Repeated Games` | `Learning in Games`
- **Interview priority**: Important
- **Tagged Companies**: Google, OpenAI, Jane Street
- **Last updated**: 24-12-2025

---

## Overview

The **Iterated Prisoner's Dilemma (IPD)** is a variation of the classic Prisoner's Dilemma where the game is played repeatedly between the same players. While defection is the only rational choice in a single-shot game, repetition allows for the emergence of **cooperation** through reciprocity, trust, and the threat of future retaliation.

It is a core model for studying why altruism and cooperation exist in biological and social systems where individuals are primarily self-interested.

## Formal Definition

**Definition**: A game where the stage game (Prisoner's Dilemma) is played for $T$ rounds (where $T$ can be finite or infinite). Players can condition their move in round $t$ on the history of moves in rounds $1, \ldots, t-1$.

### Mathematical Formulation

Let $s_{i,t} \in \{C, D\}$ be the move of player $i$ at time $t$.
The total payoff for player $i$ is typically calculated as the discounted sum:

$$U_i = \sum_{t=0}^{\infty} \delta^t u_i(s_{1,t}, s_{2,t})$$

Where:
- $\delta \in (0, 1)$ is the **discount factor**, representing the "patience" of the player or the probability that the game will continue for another round.
- If $\delta$ is high enough, future rewards from cooperation outweigh the immediate temptation to defect.

## Core Intuition

In a repeated setting, your current action has a **shadow of the future**. If you defect today, your partner might defect tomorrow in retaliation. 

The breakthrough in IPD research was the discovery that simple, "nice" strategies can outperform complex, "clever" ones. Robert Axelrod's tournaments showed that **Tit-for-Tat**—cooperating first and then mirroring the opponent's previous move—is remarkably effective.

## Classic Strategies

### 1. Tit-for-Tat (TFT)
*   **Rule**: Start with $C$. Then, at $t$, do what the opponent did at $t-1$.
*   **Why it works**: It is **nice** (never defects first), **retaliatory** (punishes defection), **forgiving** (returns to $C$ if the opponent does), and **clear** (easy to understand).

### 2. Grim Trigger
*   **Rule**: Start with $C$. If the opponent ever plays $D$, play $D$ for the rest of eternity.
*   **Why it works**: It provides the maximum possible threat of retaliation, making cooperation the only way to avoid mutually assured destruction.

### 3. Pavlov (Win-Stay, Lose-Shift)
*   **Rule**: If you got a high payoff ($T$ or $R$) last round, repeat your move. If you got a low payoff ($P$ or $S$), switch your move.
*   **Why it works**: It can correct accidental defections caused by "noise" (errors in communication).

### 4. Always Defect (All-D)
*   **Rule**: Always play $D$.
*   **Why it works**: It is the "safety" strategy that can't be exploited but fails to reap the rewards of cooperation.

## Key Theoretical Results

### The Folk Theorem
In an infinitely repeated game, if players are sufficiently patient ($\delta$ is close to 1), any payoff that is better than the mutual defection payoff can be sustained as a Nash Equilibrium. Essentially, **cooperation is possible if the future matters enough.**

### Finite vs. Infinite
If the number of rounds $T$ is known and finite, the game collapses via **backward induction**. In the last round ($T$), it's a single-shot game, so both defect. Knowing this, they both defect in $T-1$, and so on, until they both defect from round 1. Cooperation requires an **uncertain end point**.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
