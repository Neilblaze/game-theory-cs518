## Worked Example: Bidding in a First-Price Auction

### Problem Statement

You are bidding on a vintage camera in a **First-Price Sealed-Bid Auction**.
- There is only one other bidder.
- You believe their valuation $V_{other}$ is uniformly distributed between **$0$ and $100$**.
- Your own valuation is **$V = 80$**.
- If you bid $b$, you win if $b > V_{other}$.
- Your profit if you win is $V - b = 80 - b$.

What is your optimal bid $b^*$ to maximize your expected profit?

### Solution

**Step 1: Calculate the Probability of Winning**
Since the other bidder's value is uniform $[0, 100]$, we assume they will bid some fraction of their value. In equilibrium for 2 symmetric bidders, the other person will bid $1/2$ of their value.
So their bid $b_{other}$ is uniform on $[0, 50]$.
$P(Win) = P(b > b_{other}) = b / 50$ (for $b \leq 50$).

**Step 2: Set up the Expected Profit function**
$$E[Profit] = P(Win) \times (V - b)$$
$$E[Profit] = \frac{b}{50} \times (80 - b)$$
$$E[Profit] = \frac{80b - b^2}{50}$$

**Step 3: Maximize using Calculus**
Take the derivative and set to zero:
$$\frac{d}{db} \left( \frac{80b - b^2}{50} \right) = \frac{80 - 2b}{50} = 0$$
$$80 - 2b = 0 \implies b = 40$$

### Answer

Your optimal bid is **$40**.
Notice that this is exactly half of your valuation ($V=80$). In a 2-bidder first-price auction with uniform distributions, the general rule is to **bid $V/2$**. If there were $N$ bidders, the rule would be to bid $\frac{N-1}{N} V$.

---

## Connections

### Related to
- **Bayesian Nash Equilibrium**: The solution concept used to find the $V/2$ rule.
- **Revenue Equivalence**: If this were a second-price auction, you would bid $80 and expect to pay $40 on average, resulting in the same $40 profit!

### Leads to
- **Winner's Curse**: How this changes if you don't know the camera's true condition.

---

## Applications

### Industry Context

**Government Procurement**
Real-world problem: A city wants to build a bridge and asks for sealed bids from contractors.
How game theory applies: Contractors must "shade" their bids up (bid higher costs) to ensure profit, but low enough to beat competitors. The city must decide if "Lowest Price" is the best rule or if it leads to low-quality work (Adverse Selection).

**AdSense / Real-Time Bidding (RTB)**
Real-world problem: Choosing which ad to show in 100ms.
How game theory applies: Ad exchanges moved from Second-Price to First-Price auctions recently. This forced advertisers to change their bidding algorithms from "Truthful" to "Strategic Shading."

---

## Interview Relevance

### Question Types

**Quant Researcher Interviews**
*   "In a 1st price auction with N bidders and uniform valuations [0, 1], what is the equilibrium bid?"
*   *Solution*: $\frac{N-1}{N} V$. Discuss how as $N \to \infty$, you are forced to bid closer and closer to your true value because the competition is so fierce.
