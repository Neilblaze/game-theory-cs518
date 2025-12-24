## Worked Example: Computing Mixed Nash Equilibrium in a 2×2 Game

### Problem Statement

Two players play the following game:

|           | Player 2: Left | Player 2: Right |
|-----------|----------------|-----------------|
| **Player 1: Up**   | (3, 2)         | (0, 3)          |
| **Player 1: Down** | (1, 0)         | (2, 1)          |

Find all Nash Equilibria (pure and mixed).

### Solution

**Step 1: Check for Pure Strategy Nash Equilibria**

Check each cell:
- **(Up, Left)**: If P1 plays Up, P2 prefers Right (3 > 2). Not an equilibrium.
- **(Up, Right)**: If P1 plays Up, P2 prefers Right (3 > 0). If P2 plays Right, P1 prefers Down (2 > 0). Not an equilibrium.
- **(Down, Left)**: If P1 plays Down, P2 prefers Right (1 > 0). Not an equilibrium.
- **(Down, Right)**: If P1 plays Down, P2 prefers Right (1 > 0). If P2 plays Right, P1 prefers Down (2 > 0). **This is a Nash Equilibrium!**

**Pure Strategy Equilibrium**: **(Down, Right)** with payoffs (2, 1).

**Step 2: Find Mixed Strategy Nash Equilibrium**

Let Player 1 play Up with probability $p$ and Down with probability $1-p$.
Let Player 2 play Left with probability $q$ and Right with probability $1-q$.

**For Player 2 to mix, they must be indifferent between Left and Right:**

$$E[\text{P2 payoff | Left}] = E[\text{P2 payoff | Right}]$$
$$2p + 0(1-p) = 3p + 1(1-p)$$
$$2p = 3p + 1 - p$$
$$2p = 2p + 1$$

Wait, this gives $0 = 1$, which is impossible. Let me recalculate.

$$E[\text{P2 | Left}] = 2p + 0(1-p) = 2p$$
$$E[\text{P2 | Right}] = 3p + 1(1-p) = 3p + 1 - p = 2p + 1$$

Setting equal: $2p = 2p + 1$ → $0 = 1$ (contradiction)

This means Player 2 will **never** be indifferent between Left and Right for any $p \in (0,1)$. Let me check if there's a mixed equilibrium where only one player mixes.

**Alternative: Player 1 mixes, Player 2 plays pure**

If Player 2 always plays Right, what's Player 1's best response?
- $E[\text{P1 | Up, Right}] = 0$
- $E[\text{P1 | Down, Right}] = 2$

Player 1 strictly prefers Down. So Player 1 won't mix if Player 2 plays Right.

If Player 2 always plays Left:
- $E[\text{P1 | Up, Left}] = 3$
- $E[\text{P1 | Down, Left}] = 1$

Player 1 strictly prefers Up. So if Player 2 plays Left, Player 1 plays Up. But then Player 2 would switch to Right (3 > 2). Not an equilibrium.

**Step 3: Verify the Pure Equilibrium is Unique**

For Player 1 to be indifferent between Up and Down:
$$3q + 0(1-q) = 1q + 2(1-q)$$
$$3q = q + 2 - 2q$$
$$3q = 2 - q$$
$$4q = 2$$
$$q = 0.5$$

For Player 2 to be indifferent:
$$2p + 0(1-p) = 3p + 1(1-p)$$
$$2p = 2p + 1$$

This is still impossible, confirming no fully mixed equilibrium exists.

### Answer

**Nash Equilibria**:
1.  **Pure Strategy**: (Down, Right) with payoffs (2, 1).

There is **no mixed strategy Nash Equilibrium** in this game because the payoff structure doesn't allow for mutual indifference.

**Computational Method Used**: 
- **Support Enumeration**: We checked all possible supports (pure strategies and mixed).
- **Indifference Equations**: We solved for probabilities that make players indifferent.

---

## Connections

### Related to
- **Support Enumeration**: The algorithm we used.
- **Best Response Dynamics**: We checked best responses to find pure equilibria.

---

## Applications

### Industry Context

**Game AI (Chess Engines, Poker Bots)**
Real-world problem: Computing optimal strategies in complex games.
How game theory applies: Modern game AIs use **Counterfactual Regret Minimization (CFR)** to compute approximate Nash Equilibria. For poker, the game tree has $10^{160}$ states, making exact computation impossible. CFR iteratively improves strategies until they converge to an equilibrium.

**Automated Trading (Market Making)**
Real-world problem: Setting bid-ask spreads in a competitive market.
How game theory applies: Market makers play a game against other market makers and informed traders. Computing the Nash Equilibrium tells you the optimal spread. Firms use **Fictitious Play** or **Q-Learning** to approximate this equilibrium in real-time.

---

## Interview Relevance

### Question Types

**Theoretical CS / Research Interviews**
*   "Why is finding a Nash Equilibrium hard if we know one exists?"
*   *Game Theory Answer*: "This is the essence of **PPAD-Completeness**. Unlike NP problems (where we don't know if a solution exists), Nash Equilibria are guaranteed to exist. But the proof is non-constructive—it uses a fixed-point theorem, not an algorithm. Finding the fixed point is the hard part. It's like knowing a maze has an exit but not knowing how to find it efficiently."

**AI / ML Interviews**
*   "How do you train an AI to play a two-player game optimally?"
*   *Game Theory Angle*: "Use **Self-Play** with a no-regret learning algorithm like CFR. The AI plays against itself millions of times. The average strategy over all iterations converges to a Nash Equilibrium. This is how AlphaGo and Pluribus were trained."
