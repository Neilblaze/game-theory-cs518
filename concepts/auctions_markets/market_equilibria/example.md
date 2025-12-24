## Worked Example: Finding Equilibrium Price in a Simple Market

### Problem Statement

A local farmers market has:
- **Demand**: $Q_D = 100 - 2P$ (quantity demanded at price $P$)
- **Supply**: $Q_S = 20 + 3P$ (quantity supplied at price $P$)

Find the equilibrium price and quantity.

### Solution

**Step 1: Set Supply Equal to Demand**

At equilibrium: $Q_D = Q_S$

$$100 - 2P = 20 + 3P$$

**Step 2: Solve for Price**

$$100 - 20 = 3P + 2P$$
$$80 = 5P$$
$$P^* = 16$$

**Step 3: Find Equilibrium Quantity**

Substitute $P^* = 16$ into either equation:

$$Q^* = 100 - 2(16) = 100 - 32 = 68$$

Verify with supply: $Q^* = 20 + 3(16) = 20 + 48 = 68$ ✓

### Answer

**Equilibrium Price**: $P^* = $16$
**Equilibrium Quantity**: $Q^* = 68$ units

At this price:
- Buyers want to purchase exactly 68 units.
- Sellers want to sell exactly 68 units.
- No shortage or surplus exists.

---

## Connections

### Related to
- **Nash Equilibrium**: Market equilibrium is a Nash Equilibrium where each buyer/seller is playing a best response.
- **Pareto Efficiency**: Competitive equilibria are Pareto efficient (First Welfare Theorem).

### Leads to
- **Comparative Statics**: How does equilibrium change when demand or supply shifts?
- **Deadweight Loss**: What happens when prices are fixed away from equilibrium (e.g., price ceilings)?

---

## Applications

### Industry Context

**Dynamic Pricing (Uber Surge)**
Real-world problem: Matching riders and drivers in real-time.
How game theory applies: Uber's algorithm searches for the market-clearing price. When demand spikes (Saturday night), the price rises until $Q_{\text{riders}} = Q_{\text{drivers}}$. This is a continuous tatonnement process happening every few seconds.

**Stock Markets (NYSE / NASDAQ)**
Real-world problem: Setting the opening price for a stock.
How game theory applies: Exchanges collect all buy and sell orders overnight. They compute the price that maximizes trading volume (clears the most orders). This is finding the market equilibrium price before the market opens.

**Electricity Markets (ISO / RTO)**
Real-world problem: Balancing power generation and consumption every 5 minutes.
How game theory applies: Grid operators run a market equilibrium calculation. Generators submit supply curves, utilities submit demand curves. The system finds the price where supply = demand and dispatches generators accordingly.

---

## Interview Relevance

### Question Types

**Product / Economics Interviews**
*   "We're launching a new marketplace. How do we set prices?"
*   *Game Theory Angle*: Explain that you don't "set" prices—you design a mechanism that lets the market find the equilibrium. Discuss using **Auctions** or **Dynamic Pricing** to discover the market-clearing price. Mention that if you set prices too high, you'll have excess supply (inventory). Too low, and you'll have shortages (angry customers).

**Quantitative Trading Interviews**
*   "What causes a stock price to move?"
*   *Game Theory Answer*: "A stock price moves when the previous equilibrium is disrupted. New information shifts the demand or supply curve. The market then searches for a new equilibrium through the tatonnement process (buyers and sellers adjusting their orders until the market clears)."

---

## Common Pitfalls

### Misconception: "Equilibrium means everyone is happy."
**Correction**: Equilibrium just means no one can improve by changing their action unilaterally. Some people might still be unhappy (e.g., buyers who value the good at $10 but the equilibrium price is $16 are excluded from the market). Equilibrium is about **stability**, not **satisfaction**.
