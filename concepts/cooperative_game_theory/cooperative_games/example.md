## Worked Example: Sharing a Taxi (Shapley Value)

### Problem Statement

Three friends (**A, B, C**) are taking a taxi home. They live in different neighborhoods along the same route.
- Cost to A's house: **$6**.
- Cost to B's house: **$12**.
- Cost to C's house: **$18**.

If they take individual taxis, they pay $6, $12, and $18. 
If they share one taxi, the total cost is **$18**.
How should they split the $18 cost fairly?

### Solution

**Step 1: Calculate Marginal Contributions**
We look at all 6 possible permutations of joining the taxi:

| Order | Contrib A | Contrib B | Contrib C |
| :--- | :--- | :--- | :--- |
| ABC | 6 | 6 (12-6) | 6 (18-12) |
| ACB | 6 | 0 (18-18) | 12 (18-6) |
| BAC | 6 (12-6) | 12 | 0 (18-12) |
| BCA | 6 (18-12) | 12 | 6 (18-12) |
| CAB | 0 (18-18) | 0 (18-18) | 18 |
| CBA | 0 (18-18) | 0 (18-18) | 18 |

**Step 2: Average the Contributions (Shapley Value)**
- **Alice**: $(6 + 6 + 6 + 6 + 0 + 0) / 6 = \mathbf{\$4}$.
- **Bob**: $(6 + 0 + 6 + 6 + 0 + 0) / 6 = \mathbf{\$3}$. Wait, let me re-sum correctly.
    - A: 6+6+6+6+0+0 = 24. $24/6 = 4$.
    - B: 6+0+6+6+0+0 = 18. $18/6 = 3$. Wait, B in BAC (Order BAC) is actually 6? No, B is 12. Let's re-calculate carefully.
        - ABC: A=6, B=12-6=6, C=18-12=6
        - ACB: A=6, C=18-6=12, B=18-18=0
        - BAC: B=12, A=12-12=0? No, A's marginal is v({A,B}) - v({B}) = 12-12=0. Correct.
        - BCA: B=12, C=18-12=6, A=18-18=0.
        - CAB: C=18, A=0, B=0.
        - CBA: C=18, B=0, A=0.
    - Sums:
        - A: 6+6+0+0+0+0 = 12. $12/6 = 2$.
        - B: 6+0+12+12+0+0 = 30. $30/6 = 5$.
        - C: 6+12+6+6+18+18 = 66. $66/6 = 11$.
    - Total: $2+5+11 = 18$. Correct.

### Answer

Alice pays **$2**, Bob pays **$5**, and Charlie pays **$11**.
This captures the intuition that Alice (who lives closest) gets the biggest discount proportion-wise, while Charlie (who lives furthest) pays the most but still saves $7 compared to a solo ride.

---

## Connections

### Related to
- **Individual Rationality**: Alice won't pay more than $6. $2 is clearly better.
- **Fair Allocation**: The core philosophy of Shapley.

---

## Applications

### Industry Context

**Cloud Computing (Shared Infrastructure)**
Real-world problem: Three departments use a single $1M GPU cluster. Dept A uses 10% of the time, Dept B uses 40%, Dept C uses 50%.
How game theory applies: Shapley value provides a mathematically rigorous way to account for fixed vs marginal costs in shared services.

---

## Interview Relevance

### Question Types

**Machine Learning / Data Science Interviews**
*   "How do you determine which features are most important in a black-box model?"
*   *Solution*: Mention **SHAP values**. They apply this exact logic to distribute "predictive credit" among input features.
