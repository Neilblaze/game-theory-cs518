## Worked Example: Balancing a Portfolio with Multiplicative Weights

### Problem Statement

You represent a hedge fund manager with two assets: **Gold (G)** and **Tech (T)**. 
Every day, you must choose one asset to invest in. 
An **Adversary** (the market) chooses which asset performs well and which performs poorly.

- **Day 1**: Market crashes Tech. Loss(G)=0, Loss(T)=1. 
- **Day 2**: Market crashes Gold. Loss(G)=1, Loss(T)=0.

If you use a **Deterministic** strategy (always pick the one that did well yesterday), the adversary can make you lose every single day. 
How does a **Multiplicative Weights Update (MWU)** algorithm handle this?

### Solution

**The Algorithm (Simplified)**:
1. Maintain weights $w_G, w_T$. Initially, both are 1.
2. Every day, choose an asset with probability proportional to its weight.
3. After seeing the loss $l$, update the weight: $w_{new} = w_{old} \times (1 - \eta \cdot l)$, where $\eta$ is the learning rate (e.g., 0.1).

**Step 1: Initialization**
- $w_G = 1, w_T = 1$.
- Probability: $P(G) = 0.5, P(T) = 0.5$.

**Step 2: Day 1 (Loss G=0, Loss T=1)**
- You invest randomly. Expected loss = 0.5.
- Update weights:
    - $w_G = 1 \times (1 - 0) = 1$.
    - $w_T = 1 \times (1 - 0.1) = 0.9$.

**Step 3: Day 2 (Loss G=1, Loss T=0)**
- New Probabilities: $P(G) = 1/1.9 \approx 0.53, P(T) = 0.9/1.9 \approx 0.47$.
- If you were lucky in Step 1, you have slightly more weight on Gold now.
- Even if the market alternates, your weights will eventually stableize around the asset that is "less worse" on average.

### Answer

The MWU algorithm ensures that your **Expected Regret** is small. Even if the adversary knows your algorithm, they don't know your **randomized** choice for the day. By randomizing and updating weights, you "smear" your losses across the assets. The math guarantees that your total loss will be at most $(1+\eta) \times (\text{Loss of best asset}) + \frac{\ln(N)}{\eta}$.

---

## Connections

### Related to
- **Multi-Armed Bandits**: The online game where you only see the outcome of the asset you *actually chose*.
- **No-Regret Learning**: The property MWU provides.

---

## Applications

### Industry Context

**Real-Time Bidding (RTB) for Ads**
Real-world problem: Which ad should Google show to a user? 
How game theory applies: Google doesn't know which ad will be clicked. It treats advertisers as "Experts." It uses an online learning algorithm to prioritize ads with a high weight (CTR $\times$ Bid). If an ad is shown and not clicked, its weight is reduced for the next similar user.

**TCP Congestion Control (Cubic/BBR)**
Real-world problem: How fast should a server send packets without knowing the current network congestion?
How game theory applies: The server plays an **Online Game** against the network. If it sends too fast and packets are lost, it "penalizes" its sending rate (Multiplicative Decrease). If they get through, it increases the rate. This is a physical implementation of the MWU logic to find the network capacity in real-time.

---

## Interview Relevance

### Question Types

**Machine Learning / Quant Interviews**
*   "How do you combine multiple weak classifiers into a strong one?"
*   *Game Theory Angle*: Mention that **AdaBoost** is mathematically equivalent to the **Multiplicative Weights Update** algorithm. You are playing an online game where the "Experts" are the weak classifiers, and the "Adversary" is the dataset of hard-to-classify examples.
