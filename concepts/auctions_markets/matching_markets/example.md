## Worked Example: Matching Interns to Hospitals

### Problem Statement

Two hospitals (**General** and **City**) and two interns (**Alice** and **Bob**) need to be matched.
Each hospital has 1 slot.

**Preferences**:
- **Alice**: General $\succ$ City
- **Bob**: General $\succ$ City
- **General**: Alice $\succ$ Bob
- **City**: Bob $\succ$ Alice

Using the **Gale-Shapley Algorithm** with **Interns Proposing**, find the stable matching.

### Solution

**Step 1: Round 1 Proposals**
- Alice proposes to **General** (her top choice).
- Bob proposes to **General** (his top choice).

**Step 2: Hospital Decision**
- **General** has two offers: Alice and Bob.
- General prefers Alice.
- General "Tentatively Accepts" Alice and **Rejects Bob**.

**Step 3: Round 2 Proposals**
- Alice is still tentatively with General.
- Bob, having been rejected by his 1st choice, proposes to his 2nd choice: **City**.

**Step 4: Final Hospital Decision**
- **City** has one offer: Bob. 
- City accepts Bob.

**Final Matching**: (Alice, General), (Bob, City).

### Answer

This matching is **Stable**.
- Alice is with her 1st choice. She won't leave.
- Bob is with his 2nd choice. He would leave for General, but General prefers Alice, so they are not a "Blocking Pair."

Notice that if **Hospitals Proposed**:
- General would propose to Alice.
- City would propose to Bob.
- They would both be accepted immediately. In this specific case, the result is the same.

---

## Connections

### Related to
- **Two-Sided Markets**: Matching is the core logic of marketplaces like Uber.
- **Kidney Exchange**: A version of matching where triplets or cycles of donors/recipients are matched (Top Trading Cycles).

### Leads to
- **TTC (Top Trading Cycles)**: Used when you already have something and want to "trade" for something better (e.g., swapping student dorms).

---

## Applications

### Industry Context

**Uber / Lyft (Ride Matching)**
Real-world problem: Which driver should get which passenger?
How game theory applies: It's not just "closest driver." You want a matching that is stable so that drivers don't cancel to pick up a different passenger "off-app."

**Dating Apps (Tinder/Hinge)**
Real-world problem: Showing people to each other.
How game theory applies: Apps use matching algorithms (like ELO or relative preferences) to avoid the "Paradox of Choice" and ensure high-value users are matched with high-value users to keep them on the platform.

---

## Interview Relevance

### Question Types

**Backend / Logistics Interviews**
*   "How would you assign 100 delivery trucks to 100 warehouses optimally?"
*   *Game Theory Angle*: This is a **Bipartite Matching** problem. If warehouses have preferences (e.g., they prefer certain truck sizes), use Gale-Shapley. If it's just about distance, use the **Hungarian Algorithm**.
