## Worked Example: Calculating the Clearing Price

### Problem Statement

A local farmer's market is running a **Call Market (Periodic Double Auction)** for apple bushels.
- **Bids (Buyers)**:
    - Alice: $50 (Willing to buy 1 bushel)
    - Bob: $40 (Willing to buy 1 bushel)
    - Charlie: $30 (Willing to buy 1 bushel)
- **Asks (Sellers)**:
    - Farmer Dan: $20 (Willing to sell 1 bushel)
    - Farmer Eve: $35 (Willing to sell 1 bushel)
    - Farmer Fay: $45 (Willing to sell 1 bushel)

What is the Market-Clearing Price, and how many bushels are traded?

### Solution

**Step 1: Construct the Demand Curve**
- At $50: 1 bushel (Alice)
- At $40: 2 bushels (Alice, Bob)
- At $30: 3 bushels (Alice, Bob, Charlie)

**Step 2: Construct the Supply Curve**
- At $20: 1 bushel (Dan)
- At $35: 2 bushels (Dan, Eve)
- At $45: 3 bushels (Dan, Eve, Fay)

**Step 3: Find the Intersection**
- At price **$35 to $40**:
    - Demand = 2 (Alice and Bob)
    - Supply = 2 (Dan and Eve)
- At price **$45**:
    - Demand = 1, Supply = 3.
- At price **$30**:
    - Demand = 3, Supply = 1.

**Market Equilbrium**: The price will be in the range **[$35, $40]**. Most exchanges would pick the midpoint, e.g., **$37.50**.

### Answer

The **Clearing Price is $37.50**, and **2 bushels are traded**.
- Alice and Bob buy.
- Dan and Eve sell.
- Charlie and Fay don't trade because their prices were "out of the money."

---

## Connections

### Related to
- **Supply and Demand**: Double auctions are the physical mechanism that creates these curves.
- **Limit Order Book**: The data structure used to track these bids and asks in real-time.

### Leads to
- **Market Impact**: How a very large bid (e.g., buying 1,000,000 bushels) shifts the price.

---

## Applications

### Industry Context

**Stock Trading (Jane Street / Citadel)**
Real-world problem: Executing a trade for a client without moving the market price.
How game theory applies: High-frequency traders use "Limit Orders" (Asks) to provide liquidity, earning a small spread, while "Market Orders" (Bids) pay a premium for instant execution.

**Electricity Markets**
Real-world problem: Matching power generators with utility companies every hour.
How game theory applies: ISOs (Independent System Operators) run periodic double auctions to set the "Locational Marginal Price" of electricity.

---

## Interview Relevance

### Question Types

**Trading / Finance Interviews**
*   "What is the difference between a Limit Order and a Market Order?"
*   *Game Theory Angle*: A Limit Order is a "Static Strategy" (you set a price and wait). A Market Order is a "Reactive Strategy" (you take whatever price the current double auction offers). Market orders trade **Certainty of execution** for **Potential loss on price**.
