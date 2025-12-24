## Worked Example: Sharing a Taxi

### Problem Statement

Three friends, **Alice (A)**, **Bob (B)**, and **Charlie (C)**, are going home from a party. 
They live along the same road:
- Alice's house is 6 miles away.
- Bob's house is 12 miles away.
- Charlie's house is 20 miles away.

A taxi costs **$1 per mile**.
Alone, they would pay: $v(A) = 6, v(B) = 12, v(C) = 20$.
Together, the total cost for all three is **$20** (the distance to the furthest house).

What is the characteristic function $v(S)$ for this cost-sharing game? (Note: in cost games, we minimize $v(S)$).

### Solution

**Characteristic Function (Cost Savings)**:
Let's define $v(S)$ as the cost they *avoid* by teaming up.
- $v(A) = 0$ (No savings alone)
- $v(A, B) = 6 + 12 - 12 = \mathbf{6}$ (By riding together, the $6 charge for Alice is redundant).
- $v(B, C) = 12 + 20 - 20 = \mathbf{12}$.
- $v(A, C) = 6 + 20 - 20 = \mathbf{6}$.
- $v(A, B, C) = 6 + 12 + 20 - 20 = \mathbf{18}$.

**How to split the $20?**
One fair method is to split the shared segments:
- Segment 0-6: All three are in the car. Cost is $6. They pay $2 each.
- Segment 6-12: Bob and Charlie are in the car. Cost is $6. They pay $3 each.
- Segment 12-20: Only Charlie is in the car. Cost is $8. Charlie pays $8.

**Final Totals**:
- Alice: $2.
- Bob: $2 + 3 = $5.
- Charlie: $2 + 3 + 8 = $13.
- **Total**: $2 + 5 + 13 = $20.

### Answer

This distribution (2, 5, 13) is a stable way to split the cost. No group of friends can get a better deal by taking their own taxi. For example, Alice and Bob together pay $2 + 5 = 7$, which is better than their individual cost of $12.

---

## Connections

### Related to
- **The Core**: The set of all stable cost-sharing splits.
- **Nucleolus**: A solution concept that minimizes the "unhappiness" of the most dissatisfied coalition.

---

## Applications

### Industry Context

**Cloud Infrastructure (Multi-tenancy)**
Real-world problem: Three companies sharing a single high-bandwidth connection.
How game theory applies: This is a coalitional cost-sharing game. If the "Grand Coalition" (all three companies) pays for one big pipe, it's cheaper than three small pipes. The provider must use a coalitional game solution (like the Shapley value) to bill each company fairly.

**Insurance Risk Pooling**
Real-world problem: A group of 100 people pooling money to cover potential medical costs.
How game theory applies: No individual can afford a $1M surgery. Together, the coalition can. The "Premium" each person pays must be stable—if healthy people feel they are subsidizing sick people too much, they will leave the coalition (The Core), and the pool will collapse (Adverse Selection).
