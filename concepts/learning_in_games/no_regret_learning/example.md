## Worked Example: Convergence in Penalty Kicks

### Problem Statement

A **Kicker** and a **Goalie** play a repeated penalty kick game.
- If the Kicker kicks Left (L) and Goalie dives L, Goalie saves.
- They both use a no-regret learning algorithm (like **Multiplicative Weights**) to decide where to kick/dive each day.

Show how this converges to a Nash Equilibrium.

### Solution

**Step 1: The Initial State**
- Day 1: Kicker kicks L (50%), R (50%). Goalie dives L (50%), R (50%).
- Result: Kicker gets a goal by kicking R while Goalie dives L.

**Step 2: The Weights Update**
- **Kicker**: Sees that kicking R was successful. The "Weight" for R increases.
- **Goalie**: Sees that diving L was a failure. The "Weight" for diving R (the successful strategy for the Goalie's side) increases.

**Step 3: The Long-Term Average**
- If the Kicker kick R too often, the Goalie's no-regret algorithm will start placing 90% weight on diving R.
- Seeing this, the Kicker's no-regret algorithm will start placing more weight back on L.
- **Convergence**: Because they are both minimizing regret, they won't just keep "chasing" each other in circles (like best-response dynamics might). Instead, the *average* frequencies of their kicks and dives will converge perfectly to the **Mixed Strategy Nash Equilibrium** (e.g., 50/50 for both).

### Answer

This example illustrates that **No-Regret Learning** is a "Simulated Evolution." By simply trying to not regret their past choices, the players accidentally discover the most sophisticated mathematical solution to the game: the Nash Equilibrium.

---

## Connections

### Related to
- **Multiplicative Weights Update**: The specific engine that drives the weight updates in this example.
- **CFR (Counterfactual Regret Minimization)**: The state-of-the-art version used to train Poker AIs like **Libratus** and **Pluribus**.

---

## Applications

### Industry Context

**Online Poker Bots**
Real-world problem: Solving a game with $10^{161}$ possible states.
How game theory applies: You cannot calculate a Nash Equilibrium directly. Instead, you create two "Virtual Agents" who play against each other trillions of times using **CFR (a no-regret learning algorithm)**. Over time, their strategies become so good (zero regret) that they are effectively unexploitable by any human player.

**Dynamic Pricing (Amazon / Uber)**
Real-world problem: Setting prices in a market where competitors also change prices.
How game theory applies: Pricing algorithms are often no-regret learners. They don't try to predict the "Perfect" price. Instead, they try a price, observe the regret (lost sales or lost margin), and adjust. If all major competitors use no-regret algorithms, the entire market converges to a stable price equilibrium.

---

## Interview Relevance

### Question Types

**AI / Reinforcement Learning Interviews**
*   "What happens if you train an RL agent against itself?"
*   *Game Theory Angle*: Discuss **Self-Play**. If the learning algorithm is "No-Regret," the self-play will converge to a Nash Equilibrium. If the algorithm is NOT no-regret (e.g., simple Gradient Descent in some non-convex spaces), the agents might get stuck in infinite loops or dive into "Strategy Collapse."
