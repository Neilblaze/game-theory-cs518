# Zero-Sum Games

- **Prerequisites**: `Game Basics`, `Payoff Matrices`
- **Related Notes**: `Minimax Theorem` | `Matching Pennies` | `Mixed Strategy Equilibrium`
- **Interview priority**: Must-know (for Trading/Quants)
- **Tagged Companies**: Jane Street, Citadel, Akuna Capital
- **Last updated**: 24-12-2025

---

## Overview

A **Zero-Sum Game** is a strictly competitive interaction where one player's gain is exactly equal to the other players' losses. The total utility among all players always sums to zero (or a constant). In these games, there is no "win-win" scenario; the interests of the players are diametrically opposed.

Zero-sum games are the mathematical backbone of gambling, many sports, and high-frequency trading.

## Formal Definition

**Definition**: A two-player game is zero-sum if the payoff functions $u_1$ and $u_2$ satisfy:

$$u_1(s_1, s_2) + u_2(s_1, s_2) = 0 \quad \forall s_1 \in S_1, s_2 \in S_2$$

More generally, a **Constant-Sum Game** satisfies $u_1 + u_2 = K$. These are strategically identical to zero-sum games because the constant $K$ doesn't change the best-response logic.

## Core Intuition: Pure Conflict

In a zero-sum game:
*   **No Cooperation**: There is no incentive to coordinate because any benefit you give to your opponent comes directly out of your pocket.
*   **Unpredictability**: Since your opponent is trying to minimize your payoff, you must be careful not to be predictable.
*   **Security Value**: Players often aim for the "Maximin" strategy—maximizing the worst possible outcome they can receive.

## Key Theoretical Results

### The Minimax Theorem
Developed by John von Neumann, this theorem states that for every finite two-player zero-sum game, there exists a unique **Value of the Game** ($V$). 
*   Player 1 can guarantee at least $V$.
*   Player 2 can guarantee that Player 1 gets no more than $V$.
*   This is achieved through a Nash Equilibrium, often involving mixed strategies.

## Why it Matters in the Real World

While many economic interactions are "positive-sum" (trade creates wealth), many tactical situations are zero-sum:
- **Market Share**: In a mature market with fixed customers, gaining 1% means your competitor lost 1%.
- **Poker**: The chips one person wins must come from others at the table.
- **Arbitrage**: In absolute terms, the profit from an arbitrage opportunity is a transfer of value from a "mispriced" entity to the trader.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
