## Worked Example: Shortest Path Auction with Selfish Edges

### Problem Statement

A package delivery company needs to route a package from **City A** to **City D**.
The network has 4 roads, each owned by a different company:

```
A --[Road 1]--> B --[Road 3]--> D
 \                              /
  \--[Road 2]--> C --[Road 4]--/
```

**True Costs** (unknown to the delivery company):
- Road 1 (A→B): $10
- Road 2 (A→C): $15
- Road 3 (B→D): $20
- Road 4 (C→D): $12

Each road owner can lie about their cost to maximize their payment. Design a **strategyproof** mechanism.

### Solution

**Step 1: The VCG Mechanism for Shortest Path**

1. Ask each road to report their cost.
2. Compute the shortest path using reported costs.
3. Pay each road on the shortest path their **Marginal Contribution** (VCG payment).

**Step 2: Calculate with Truthful Reports**

Shortest path: A → B → D (Cost = $10 + $20 = $30)
Alternative path: A → C → D (Cost = $15 + $12 = $27)

Wait, the alternative is cheaper! Let me recalculate.

**Correct Shortest Path**: A → C → D (Cost = $15 + $12 = **$27**)

**Step 3: Calculate VCG Payments**

**Payment to Road 2 (A→C)**:
- Cost of shortest path without Road 2: A → B → D = $30
- Cost of shortest path with Road 2: A → C → D = $27
- Marginal contribution = $30 - $27 = **$3** (saved)
- Payment = Cost of path without you - Cost of path with you (excluding your cost)
- Payment = $30 - ($27 - $15) = $30 - $12 = **$18**

Actually, let me use the standard VCG formula:

**VCG Payment for Road $i$**:
$$p_i = \text{(Cost of best path without } i\text{)} - \text{(Cost of best path with } i \text{ excluding } i\text{)}$$

**Payment to Road 2**:
- Best path without Road 2: A → B → D = $30
- Best path with Road 2 (excluding Road 2's cost): $27 - $15 = $12
- Payment = $30 - $12 = **$18**

**Payment to Road 4**:
- Best path without Road 4: A → B → D = $30
- Best path with Road 4 (excluding Road 4's cost): $27 - $12 = $15
- Payment = $30 - $15 = **$15**

**Step 4: Verify Strategyproofness**

If Road 2 lies and reports $20 instead of $15:
- New shortest path: A → B → D = $30
- Road 2 is not selected, gets **$0**.
- By lying, Road 2 went from $18 to $0. **Lying hurts!**

If Road 2 lies and reports $10 instead of $15:
- New shortest path: Still A → C → D = $22
- Payment calculation changes, but Road 2 still gets paid based on the alternative path cost.
- The VCG mechanism ensures truthfulness is optimal.

### Answer

The **VCG mechanism** for shortest path is:
- ✅ **Strategyproof**: Truthful reporting is a dominant strategy.
- ✅ **Efficient**: Computes the optimal (shortest) path.
- ✅ **Polynomial Time**: Uses Dijkstra's algorithm (O(E log V)).

This is a rare case where all three goals align perfectly!

---

## Connections

### Related to
- **VCG Mechanism**: The general framework this uses.
- **Dijkstra's Algorithm**: The computational engine.

---

## Applications

### Industry Context

**Cloud Resource Allocation (AWS Spot Instances)**
Real-world problem: Allocating spare compute capacity to users who bid for it.
How game theory applies: AWS uses a mechanism similar to VCG. Users bid their true value for compute time. The system allocates resources to maximize social welfare and charges users based on the "Opportunity Cost" they impose on others.

**Blockchain Transaction Fees (Ethereum EIP-1559)**
Real-world problem: Users bidding for transaction inclusion in blocks.
How game theory applies: EIP-1559 uses a mechanism where users report their "Max Fee." The actual fee is set by the protocol (base fee + tip). This makes it incentive-compatible to report truthfully while being computationally efficient for miners to process.

---

## Interview Relevance

### Question Types

**Systems Design Interviews**
*   "Design a fair system for allocating shared resources (like meeting rooms) when people have different valuations."
*   *Game Theory Angle*: Use **Algorithmic Mechanism Design**. Implement a VCG-style auction where people bid for time slots. The system allocates slots to maximize total value and charges based on opportunity cost. Emphasize that this is both fair (strategyproof) and efficient (polynomial time).
