## Worked Example: Testing Stability in a 3-Player Game

### Problem Statement

Three players (**1, 2, 3**) are playing a coalitional game with the following values:
- $v(1) = 0, v(2) = 0, v(3) = 0$
- $v(1, 2) = 0.6$
- $v(2, 3) = 0.8$
- $v(1, 3) = 0.2$
- $v(1, 2, 3) = 1.0$

Is the payoff distribution **x = (0.1, 0.5, 0.4)** in the Core?

### Solution

To be in the Core, the distribution must satisfy all coalitional constraints.

1.  **Check Individual Rationality**:
    - $x_1 = 0.1 \geq 0$ (Pass)
    - $x_2 = 0.5 \geq 0$ (Pass)
    - $x_3 = 0.4 \geq 0$ (Pass)

2.  **Check Pairwise Rationality**:
    - **{1, 2}**: $x_1 + x_2 = 0.1 + 0.5 = 0.6$. 
        - $v(1, 2) = 0.6$. Since $0.6 \geq 0.6$, they have no incentive to leave. (Pass)
    - **{2, 3}**: $x_2 + x_3 = 0.5 + 0.4 = 0.9$.
        - $v(2, 3) = 0.8$. Since $0.9 > 0.8$, they are better off in the grand coalition. (Pass)
    - **{1, 3}**: $x_1 + x_3 = 0.1 + 0.4 = 0.5$.
        - $v(1, 3) = 0.2$. Since $0.5 > 0.2$, they have no incentive to leave. (Pass)

3.  **Check Efficiency**:
    - $x_1 + x_2 + x_3 = 0.1 + 0.5 + 0.4 = 1.0$.
    - $v(1, 2, 3) = 1.0$. (Pass)

### Answer

Yes, **x = (0.1, 0.5, 0.4)** is in the Core. The grand coalition is stable under this split. 

Note: If we tried to give Player 1 more (e.g., $x = (0.2, 0.4, 0.4)$), the coalition {1, 2} would only get $0.2 + 0.4 = 0.6$. This is still stable. However, if we tried $x = (0, 0.5, 0.5)$, Player 1 gets nothing, but {1, 2} only gets 0.5, which is *less* than the 0.6 they could get alone. So (0, 0.5, 0.5) is **NOT** in the Core.

---

## Connections

### Related to
- **Nash Equilibrium**: The Core is the multi-player coalitional version of a Nash Equilibrium.
- **Pareto Optimality**: Every payoff in the Core is necessarily Pareto Optimal for the players within the grand coalition.

---

## Applications

### Industry Context

**Consortium Blockchain (Hyperledger / Libra)**
Real-world problem: 10 banks are sharing a private ledger. 
How game theory applies: The governance and fee-sharing rules must be in the Core. If one bank feels the fees they pay are higher than the cost of running their own private database ($v(S)$), they will leave the consortium. The designer must ensure that as more banks join ($N$ grows), the marginal value $v(N)$ grows fast enough to keep everyone in the Core.

**Gig Economy (Multi-Apping)**
Real-world problem: A driver works for both Uber and Lyft.
How game theory applies: The driver is part of two coalitions. If the "Grand Coalition" (Total income from both) doesn't provide a Core-level profit after gas and time, the driver will "Revolt" by switching to a different job entirely or only focusing on the one app that provides the most stable value.

---

## Interview Relevance

### Question Types

**Backend / Architect Interviews**
*   "How do you design a system where multiple independent services share a single database connection pool fairly?"
*   *Game Theory Angle*: Discuss the **Core**. If one service (Player 1) is starving the others, the system is unstable. You need to implement **Quotas** or **Rate Limits** to ensure that every service gets at least its $v(S)$ (its minimum required performance) so it doesn't "break" its own SLAs and impact the whole system stability.
