## Worked Example: Pricing in a Dynamic Market (Stochastic Game)

### Problem Statement

Two phone companies, **A** and **B**, compete for a customer pool.
- Each round, a company can set a **High Price** or a **Low Price**.
- **The State**: Who currently has the customer? 
- If Company A has the customer:
    - They keep the customer if they play "Low." 
    - If they play "High," the customer flips a coin: 50% stay, 50% switch to Company B.
- The game continues indefinitely.
- Discount factor $\delta = 0.9$ (future money is worth 90% of today's).

Is it a Nash Equilibrium for both companies to always play "High Price"?

### Solution

**Step 1: Calculate the Value of the State**
Suppose both always play "High." Let $V_A$ be the value to Company A when they have the customer.
$V_A = \text{Revenue(High)} + \delta [0.5 \cdot V_A + 0.5 \cdot 0]$
$V_A = 100 + 0.9(0.5V_A)$
$V_A = 100 + 0.45V_A$
$0.55V_A = 100 \implies \mathbf{V_A \approx 181}$.

**Step 2: Check for a profitable deviation**
What if Company A switches to "Low Price" for one round?
- Revenue today becomes **50** (Low price profit).
- Probability of keeping the customer becomes **100%**.
- Value = $50 + \delta(1.0 \cdot V_A)$
- Value = $50 + 0.9(181) = 50 + 162.9 = \mathbf{212.9}$.

**Step 3: Compare**
Since $212.9 > 181$, the "Always High" strategy is **NOT** a Nash Equilibrium. Company A has a rational incentive to lower their price to "Lock In" the customer for the future.

### Answer

In this dynamic game, firms cannot maintain a high-price equilibrium because the "State" (Customer Loyalty) is too valuable. To reach a high-price equilibrium, they would need a **Trigger Strategy** (e.g., "If you lower your price once, I will lower mine forever"), turning the dynamic game into a **Repeated Game**.

---

## Connections

### Related to
- **Markov Decision Process (MDP)**: The mathematical framework for this "Value" calculation.
- **Lock-in Effect**: The state-based advantage of having a customer today.

---

## Applications

### Industry Context

**Subscription Retention (Netflix/Adobe)**
Real-world problem: Should we offer a 1-month discount to a user about to cancel?
How game theory applies: This is a dynamic game. The value of the "State" (Active User) is huge because of the lifetime value (LTV). Netflix's AI models the probability of the state transitioning to "Churned" and offers the minimum "Price" needed to keep the state "Active."

**Inventory Management (Amazon)**
Real-world problem: Setting a price for an item that is about to go out of stock.
How game theory applies: This is a dynamic game. If Amazon sells the last item at a low price today, the "State" tomorrow is "Out of Stock," leading to 0 profit while competitors raise prices. Thus, dynamic pricing algorithms raise prices as stock levels drop to maximize the total value across all rounds.

---

## Interview Relevance

### Question Types

**Machine Learning / AI Interviews (DeepMind/OpenAI)**
*   "Explain the difference between a static game and a stochastic game."
*   *Answer*: In a static game, the payoffs are fixed. In a stochastic game, actions affect the state of the world, which in turn changes the future payoffs. This requires solving for a **Policy** (using the Bellman Equation) rather than a single action.
*   *Follow-up*: "Why is MARL (Multi-Agent RL) harder than single-agent RL in dynamic games?"
*   *Answer*: Because the state transitions depend on the actions of *everyone*. As other agents learn and change their policies, the environment effectively "changes its rules" (Non-Stationarity), making convergence difficult.
