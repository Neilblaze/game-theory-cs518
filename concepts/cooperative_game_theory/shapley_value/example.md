## Worked Example: Power in a Voting Game (Shapley-Shubik Index)

### Problem Statement

Three parties (**A, B, C**) in a parliament have the following number of seats:
- **A**: 45 seats
- **B**: 45 seats
- **C**: 10 seats
- **Winning Threshold**: 51 seats.

The value $v(S)$ is **1** if the coalition $S$ has $\geq 51$ seats, and **0** otherwise.
What is the **Shapley Value** (also known as the Shapley-Shubik Power Index) for each party?

### Solution

We look at all 6 permutations and identify which player is the "Pivot" (the one whose arrival pushes the total seats over 51).

| Order | First Player | Second Player | Third Player | **Pivot** |
| :--- | :--- | :--- | :--- | :--- |
| ABC | A (45) | **B (90)** | C (100) | **B** |
| ACB | A (45) | **C (55)** | B (100) | **C** |
| BAC | B (45) | **A (90)** | C (100) | **A** |
| BCA | B (45) | **C (55)** | A (100) | **C** |
| CAB | C (10) | **A (55)** | B (100) | **A** |
| CBA | C (10) | **B (55)** | A (100) | **B** |

**Frequencies**:
- **A** is pivot in 2/6 = **1/3**.
- **B** is pivot in 2/6 = **1/3**.
- **C** is pivot in 2/6 = **1/3**.

### Answer

The Shapley Values are **(1/3, 1/3, 1/3)**.
Even though Party C only has **10 seats** compared to A and B's **45 seats**, Party C is just as powerful! This is because any two parties together win, and no single party can win alone.

---

## Connections

### Related to
- **Banzhaf Index**: Another measure of voting power (based on "Critical Defections" rather than permutations).

### Leads to
- **Coalition Politics**: Explaining why small "Kingmaker" parties often hold disproportionate power in parliamentary systems.

---

## Applications

### Industry Context

**Credit Card Fraud Detection**
Real-world problem: A model uses 100 features (IP address, time of day, amount, etc.) to flag a transaction as "Fraud."
How game theory applies: To explain *why* a specific transaction was blocked, banks use **SHAP values**. They apply the Shapley calculation to show: "The High Amount contributed +$50 to the fraud score, but the Known IP address contributed -$30." This provides a "Fair" explanation for the model's decision.
