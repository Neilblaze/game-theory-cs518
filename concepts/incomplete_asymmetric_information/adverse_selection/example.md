## Worked Example: A Numerical "Market for Lemons"

### Problem Statement

In a used car market, there are two types of cars:
- **Peaches** (Good quality): The seller values them at **$8,000**.
- **Lemons** (Poor quality): The seller values them at **$4,000**.
- **Buyers** value Peaches at $10,000 and Lemons at $5,000.
- 50% of the cars are Peaches, and 50% are Lemons.
- Buyers cannot distinguish between them.

What is the equilibrium price and what cars are sold?

### Solution

**Step 1: Calculate the Buyer's Willingness to Pay**
If a buyer expects a 50/50 mix:
$E(\text{Value}) = 0.5(10,000) + 0.5(5,000) = \mathbf{\$7,500}$.
The buyer is willing to pay $7,500 for a random car.

**Step 2: Check the Sellers' Response**
- **Lemon Seller**: Their car is worth $4,000 to them. If the buyer offers $7,500, they are **Happy to Sell**.
- **Peach Seller**: Their car is worth $8,000 to them. If the buyer offers $7,500, they **Refuse to Sell**.

**Step 3: The Market Collapse**
The Buyer realizes that at $7,500, only Lemons are for sale. 
The Buyer updates their belief: "There is 100% chance this car is a Lemon."
The Buyer now only offers $5,000 (their value for a Lemon).

### Answer

The market **collapses**. No "Peaches" are sold, even though there are buyers willing to pay more ($10,000) than the sellers' cost ($8,000). This is a **Market Failure** caused by asymmetric information. The only cars remaining in the market are the "Lemons" sold at $5,000.

---

## Connections

### Related to
- **Bayesian Updating**: The process where buyers change their mind once they see who is willing to sell.
- **Signaling**: How a "Peach" seller could use a warranty to prove their quality and save the market.

---

## Applications

### Industry Context

**Airbnb (The Guest Perspective)**
Real-world problem: Is this apartment as nice as the photos?
How game theory applies: Without reviews, Airbnb would be a Market for Lemons. "Bad" hosts would take nice photos of bad apartments. "Good" hosts with nice apartments would be undercut on price. Airbnb solves this with **Verification** (Signaling) and **Mutual Reviews** (Public Information), allowing "Peaches" to command a premium price.

**Labor Markets (Hiring for a Technical Role)**
Real-world problem: Every candidate says they know Python.
How game theory applies: Hiring is an adverse selection problem. If a company offers an average salary, high-skill developers (Peaches) will look elsewhere for higher pay. The company is left with low-skill developers (Lemons) who overstate their abilities. Companies solve this with **Technical Screenings** (Screening) to filter out the Lemons.

---

## Interview Relevance

### Question Types

**Backend / System Design Interviews**
*   "You have a peer-to-peer network. Some nodes are reliable, some are flaky. How do you ensure the network stays fast?"
*   *Game Theory Angle*: This is **Adverse Selection**. If the protocol doesn't reward good behavior, only "Flaky" nodes (who don't want to spend bandwidth) will stay. You need to implement a **Rating** or **Staking** system (Signaling) where nodes "prove" their quality to get priority, preventing a network "Death Spiral."
