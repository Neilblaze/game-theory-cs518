## Worked Example: Calculating the Optimal Reserve Price

### Problem Statement

A seller is auctioning a unique NFT.
- There are multiple bidders.
- Each bidder's value $V$ is independently and uniformly distributed between **$0$ and $100$**.
- The seller's own value for the NFT is **$0$**.

What is the optimal reserve price $R^*$ to maximize the seller's expected revenue?

### Solution

**Step 1: Identify the Distribution Functions**
For a uniform distribution on $[0, 100]$:
- $F(V) = V / 100$
- $f(V) = 1 / 100$

**Step 2: Calculate the Virtual Valuation**
$$\psi(V) = V - \frac{1 - F(V)}{f(V)}$$
$$\psi(V) = V - \frac{1 - V/100}{1/100}$$
$$\psi(V) = V - 100(1 - V/100)$$
$$\psi(V) = V - 100 + V$$
$$\psi(V) = 2V - 100$$

**Step 3: Find where Virtual Valuation is zero**
The optimal reserve price $R^*$ is where $\psi(R^*) = 0$.
$$2R^* - 100 = 0$$
$$2R^* = 100$$
$$R^* = 50$$

### Answer

The optimal reserve price is **$50**.
If the highest bid is below $50$, the seller should refuse to sell, even though the seller values the item at $0$. This is because the expected gain from "holding out" for a higher price from high-value types outweighs the risk of not selling at all to low-value types.

---

## Connections

### Related to
- **Second-Price Auction**: Usually, an optimal auction is implemented as a Second-Price auction with a reserve price.
- **Mechanism Design**: The broader framework.

### Leads to
- **Bulow-Klemperer Theorem**: A famous result showing that adding ONE extra bidder to a standard auction is usually more profitable for the seller than spending time perfectly calculating the optimal reserve price. **Competition beats optimization.**

---

## Applications

### Industry Context

**Google Ads (AdWords)**
Real-world problem: Setting the "Floor Price" for an ad slot.
How game theory applies: Google analyzes the distribution of bids for certain keywords and sets a reserve price (floor). If no one bids above the floor, the ad slot goes empty, which preserves the "High Quality" image and forces advertisers to bid higher next time.

**Real Estate Auctions**
Real-world problem: A bank auctioning a foreclosed home.
How game theory applies: The bank sets a reserve price to prevent the house from being "stolen" for a few dollars. The reserve is usually based on the bank's own valuation or the remaining debt.

---

## Interview Relevance

### Question Types

**Machine Learning / Economics Interviews**
*   "Would you rather have a perfect algorithm to set reserve prices or 10% more bidders?"
*   *Solution*: Mention the **Bulow-Klemperer Theorem**. 10% more bidders (or even just 1 extra) is almost always better than a perfect reserve price. This highlights the importance of **Market Liquidity** over **Mechanism Tuning**.
