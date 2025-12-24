## Worked Example: Testing if an Allocation is in the Core

### Problem Statement

Three roommates (**A, B, C**) are sharing a 3-bedroom apartment.
- Total Rent: **$3000**.
- Value of 1-bedroom alone: $1500 (Expensive for one person).
- Value of 2-bedrooms together: $2200.
- Value of 3-bedrooms together: $3000.

Suppose they propose splitting the rent equally: **A: $1000, B: $1000, C: $1000**.
Is this allocation in the **Core**?

### Solution

**Step 1: Check Efficiency**
Total Rent = $1000 + $1000 + $1000 = $3000.
The total sum matches the cost of the Grand Coalition ($3000). **Pass**.

**Step 2: Check Individual Rationality**
- For Player A: Paying $1000. Alternative (alone) is $1500. $1000 < $1500. **Pass**.

**Step 3: Check Coalitional Rationality**
Consider the coalition of **{A, B}**.
- Their current combined cost is $1000 + $1000 = **$2000**.
- If they moved out and got a 2-bedroom alone, it would cost them **$2200**.
- Since $2000 < $2200, {A, B} have **no incentive to leave**.

Consider all other 2-person coalitions:
- {B, C}: Cost $2000 vs. $2200. **Pass**.
- {A, C}: Cost $2000 vs. $2200. **Pass**.

### Answer

Yes, the (1000, 1000, 1000) split is in the **Core**.
But what if the 2-bedroom was cheaper, say **$1800**?
- Now, {A, B} are paying $2000 but could pay $1800 elsewhere.
- {A, B} would "defect" and leave Player C alone.
- In that case, the (1000, 1000, 1000) split would **NOT** be in the core. To keep them, Player C would have to pay more of the rent (e.g., C: $1300, A: $850, B: $850).

---

## Connections

### Related to
- **Coalitional Rationality**: The core's main constraint.
- **Nucleolus**: A single point that is guaranteed to be in the core if the core is non-empty.

### Leads to
- **Bargaining Set**: A generalization of the core for more complex scenarios.

---

## Applications

### Industry Context

**Departmental Budgeting**
Real-world problem: A university gets a $10M grant to be shared between Math, Physics, and CS.
How game theory applies: If Math and Physics can prove they can get $8M by themselves from a different source, the university *must* give them at least $8M combined to keep them in the "Grand Coalition." The budget office uses Core logic to prevent departments from "spinning off" into private institutes.

**Airline Alliances (Star Alliance / Oneworld)**
Real-world problem: Airlines sharing flight codes and loyalty programs.
How game theory applies: Alliances are stable only if every member feels they are getting more value (reach/customers) than they would if they left and started a smaller alliance with someone else.

---

## Interview Relevance

### Question Types

**Strategy / Operations Roles**
*   "We are thinking of a partnership between our company (A), a supplier (B), and a distributor (C). How do we decide the profit split?"
*   *Game Theory Angle*: Mention the **Core**. You need to ensure that the split is stable. Calculate the "Standalone Value" of each pair (e.g., A+B). If A and B together can make more money by ignoring C, then your 3-way partnership is not in the core and will eventually collapse.
