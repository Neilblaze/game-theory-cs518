## Worked Example: Allocating Radio Spectrum

### Problem Statement

The government is auctioning two frequency bands: **Band North (N)** and **Band South (S)**.
Three telecom companies are bidding:
- **T-Mobile**: Wants to cover the whole country. Values {N, S} at **$10B**. Individual bands are useless (Value $0).
- **AT&T**: Higher value for the North. Values {N} at **$4B**, {N, S} at **$7B**.
- **Verizon**: Higher value for the South. Values {S} at **$5B**, {N, S} at **$7B**.

Who wins what, and what do they pay under the **VCG Mechanism**?

### Solution

**Step 1: Determine the Winning Allocation**
Possible allocations:
1.  **Give both to T-Mobile**: Total Value = **$10B**.
2.  **Give N to AT&T, S to Verizon**: Total Value = $4B + $5B = **$9B**.
3.  **Give both to AT&T** (or Verizon): Total Value = **$7B**.

**The winner is T-Mobile** with an allocation value of **$10B**.

**Step 2: Calculate T-Mobile's VCG Payment**
T-Mobile's payment = (Social welfare if T-Mobile didn't exist) - (Social welfare of others in the actual allocation).
1.  **If T-Mobile didn't exist**:
    The best allocation would be N to AT&T and S to Verizon. Total Value = 4 + 5 = **$9B**.
2.  **In the actual allocation**:
    Others (AT&T and Verizon) get **$0**.

**T-Mobile Payment** = $9B - $0 = **$9B**.

### Answer

**T-Mobile wins both bands** and pays **$9 billion**.
Notice that even though they were willing to pay $10B, they only pay $9B (the amount required to "beat" the competing coalition of AT&T and Verizon).

---

## Connections

### Related to
- **VCG Mechanism**: The mathematical rule used for payments.
- **NP-Hard Complexity**: Why these auctions require powerful servers to solve.

### Leads to
- **Simultaneous Multi-Round Auctions (SMRA)**: A variation used in the real world (by the FCC) that approximates combinatorial auctions but is easier to manage.

---

## Applications

### Industry Context

**SpaceX / Satellite Launch**
Real-world problem: A company wanting to launch a constellation of 10 satellites. They only get value if all 10 reach orbit at certain intervals.
How game theory applies: Launch providers use combinatorial bidding. "I will launch 5 for $X per launch, but if you give me all 10, I will launch for $0.8X."

**Logistics (Truckload Procurement)**
Real-world problem: Amazon needs 100 delivery routes covered.
How game theory applies: Trucking companies bid on "loops." "Route A and Route B are cheap if I do them both, because Route B ends where Route A begins."

---

## Interview Relevance

### Question Types

**Backend / Strategy Interviews**
*   "We are building a marketplace for travel bundles (Flight + Hotel + Rental Car). Why can't we just sell them individually?"
*   *Game Theory Angle*: Mention the **Exposure Problem**. A customer who buys a flight but then finds all hotels are sold out has zero total utility. You need a system that treats the bundle as a single atomic unit (Combinatorial Auction logic).
