## Worked Example: Combining Weather Forecasts

### Problem Statement

You have **3 weather forecasting models** (Experts A, B, C).
Each day, they predict if it will rain (1) or not (0).
Over 5 days, their predictions and the actual outcomes are:

| Day | Expert A | Expert B | Expert C | Actual |
| :--- | :---: | :---: | :---: | :---: |
| 1 | 1 | 0 | 1 | 1 |
| 2 | 1 | 1 | 0 | 1 |
| 3 | 0 | 1 | 1 | 0 |
| 4 | 1 | 0 | 1 | 1 |
| 5 | 0 | 1 | 0 | 0 |

Using **Weighted Majority** with $\beta = 0.5$, what are the final weights?

### Solution

**Step 1: Initialize**
$w_A = w_B = w_C = 1$.

**Day 1**: Actual = 1 (Rain)
- A predicts 1 (Correct). $w_A = 1$.
- B predicts 0 (Wrong). $w_B = 1 \times 0.5 = 0.5$.
- C predicts 1 (Correct). $w_C = 1$.

**Day 2**: Actual = 1 (Rain)
- A predicts 1 (Correct). $w_A = 1$.
- B predicts 1 (Correct). $w_B = 0.5$.
- C predicts 0 (Wrong). $w_C = 1 \times 0.5 = 0.5$.

**Day 3**: Actual = 0 (No Rain)
- A predicts 0 (Correct). $w_A = 1$.
- B predicts 1 (Wrong). $w_B = 0.5 \times 0.5 = 0.25$.
- C predicts 1 (Wrong). $w_C = 0.5 \times 0.5 = 0.25$.

**Day 4**: Actual = 1 (Rain)
- A predicts 1 (Correct). $w_A = 1$.
- B predicts 0 (Wrong). $w_B = 0.25 \times 0.5 = 0.125$.
- C predicts 1 (Correct). $w_C = 0.25$.

**Day 5**: Actual = 0 (No Rain)
- A predicts 0 (Correct). $w_A = 1$.
- B predicts 1 (Wrong). $w_B = 0.125 \times 0.5 = 0.0625$.
- C predicts 0 (Correct). $w_C = 0.25$.

### Answer

**Final Weights**: $w_A = 1.0, w_B = 0.0625, w_C = 0.25$.

Expert A made **0 mistakes** and has the highest weight. If you need to make a prediction on Day 6, you would heavily favor Expert A's forecast.

**Total Mistakes**:
- Expert A: 0
- Expert B: 4
- Expert C: 2
- **Weighted Majority**: Made mistakes on days where the majority (by weight) was wrong. Total ≈ 1 mistake.

The algorithm's regret is $O(\log 3) \approx 1.1$ mistakes, which matches the observed performance.

---

## Connections

### Related to
- **Ensemble Learning**: Random Forests and Gradient Boosting use similar weighting ideas.
- **Boosting**: AdaBoost is essentially a Weighted Majority algorithm for classification.

---

## Applications

### Industry Context

**Quantitative Trading (Portfolio Allocation)**
Real-world problem: You have 10 trading strategies. How much capital should you allocate to each?
How game theory applies: Treat each strategy as an "Expert." Use the **Hedge Algorithm** to allocate capital proportionally to each strategy's recent performance. This ensures you don't over-commit to a strategy that's currently failing.

**Ensemble Models (Kaggle Competitions)**
Real-world problem: Combining predictions from 50 different models.
How game theory applies: Instead of simple averaging, use **Multiplicative Weights** to give more weight to models that have been more accurate on the validation set. This is how winning Kaggle teams often achieve the final 0.1% improvement.

---

## Interview Relevance

### Question Types

**Machine Learning Interviews**
*   "How do you combine predictions from multiple models?"
*   *Game Theory Angle*: Discuss **Expert Advice Algorithms**. Mention that simple averaging assumes all models are equally good. If some models are better, you should use **Weighted Majority** or **Hedge** to dynamically adjust the weights based on recent performance.
