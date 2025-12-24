## Worked Example: A/B Testing with UCB

### Problem Statement

You're running an A/B test for **3 website designs** (A, B, C).
- True click-through rates (unknown to you): A = 5%, B = 8%, C = 3%.
- You have 100 visitors.
- Using **UCB**, which design should you show to maximize total clicks?

### Solution

**Step 1: Initialize**
- Show each design once to get initial estimates.
- Results: A = 0 clicks, B = 1 click, C = 0 clicks.
- Estimates: $\hat{\mu}_A = 0, \hat{\mu}_B = 1, \hat{\mu}_C = 0$.

**Step 2: Calculate UCB for t=4**
$$UCB_i = \hat{\mu}_i + \sqrt{\frac{2 \log 4}{n_i}}$$
- $UCB_A = 0 + \sqrt{\frac{2 \log 4}{1}} \approx 1.66$
- $UCB_B = 1 + \sqrt{\frac{2 \log 4}{1}} \approx 2.66$
- $UCB_C = 0 + \sqrt{\frac{2 \log 4}{1}} \approx 1.66$

**Pick B** (highest UCB).

**Step 3: After 20 rounds**
- Design A: Shown 5 times, 0 clicks. $\hat{\mu}_A = 0$.
- Design B: Shown 12 times, 1 click. $\hat{\mu}_B = 0.083$.
- Design C: Shown 3 times, 0 clicks. $\hat{\mu}_C = 0$.

UCB will continue to favor B because it has the highest empirical mean and the confidence bound shrinks as $n_B$ grows.

**Step 4: Final Result (after 100 visitors)**
- Design B is shown ~85 times.
- Total clicks ≈ 85 × 0.08 = **6.8 clicks**.

Compare to:
- **Pure Exploration** (33/33/33 split): 33×0.05 + 33×0.08 + 33×0.03 = **5.28 clicks**.
- **Oracle** (100% on B): 100×0.08 = **8 clicks**.

**Regret** = 8 - 6.8 = **1.2 clicks**.

### Answer

UCB achieves near-optimal performance with only **1.2 clicks** of regret. It quickly identifies that B is the best design and exploits it, while still occasionally exploring A and C to ensure it didn't miss anything.

---

## Connections

### Related to
- **A/B Testing**: The industry application of MAB.
- **Bayesian Optimization**: A more sophisticated version for continuous parameter spaces.

---

## Applications

### Industry Context

**Netflix (Content Recommendations)**
Real-world problem: Which thumbnail should we show for a movie?
How game theory applies: Netflix runs a MAB for each user. The "Arms" are different thumbnails. The "Reward" is whether the user clicks. They use **Contextual Bandits** (a variant) to personalize the choice based on user features.

**Clinical Trials (Adaptive Dosing)**
Real-world problem: Testing multiple drug dosages.
How game theory applies: Traditional trials split patients 50/50 between treatment and control. MAB allows "Adaptive Allocation"—more patients get the better treatment as the trial progresses, reducing harm while still learning which dose is best.

---

## Interview Relevance

### Question Types

**Data Science / ML Interviews**
*   "We want to test 5 new features. How do we decide which ones to roll out?"
*   *Game Theory Angle*: Frame this as a **Multi-Armed Bandit**. Discuss the trade-off between Exploration (testing all 5) and Exploitation (rolling out the best one). Mention **UCB** or **Thompson Sampling** as algorithms that balance this trade-off optimally.
