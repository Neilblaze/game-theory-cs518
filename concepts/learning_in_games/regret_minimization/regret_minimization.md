# Regret Minimization

- **Prerequisites**: **Probability**, **Expected Utility**, **Nash Equilibrium**
- **Related Notes**: **No-Regret Learning** | **Multi-Armed Bandits** | **Expert Advice**
- **Interview priority**: High (ML / AI / Quant Trading)
- **Tagged Companies**: Google (Ads), Meta (Feed ranking), DeepMind, Citadel.
- **Last updated**: 24-12-2025

---

## Overview

**Regret Minimization** is a decision-making framework where the goal is to make choices that are "almost as good" as the best single choice you could have made if you had known the future. 

In game theory, it is the bridge between static one-shot games and learning in dynamic environments. Instead of assuming your opponent is rational and fixed, you assume they might be **Adversarial** and adapt your strategy to ensure that your "Regret" grows slowly over time.

## Formal Definition: Regret

Let $a_t$ be the action you took at time $t$, and $u(a, s_t)$ be the payoff given the state of the world $s_t$.
The **Total Regret** after $T$ rounds compared to a single best fixed action $a^*$ is:

$$R_T = \max_{a^*} \sum_{t=1}^T [u(a^*, s_t) - u(a_t, s_t)]$$

- **Positive Regret**: You wish you had played action $a^*$ instead.
- **Zero/Negative Regret**: You did at least as well as any fixed strategy.

## Core Intuition: The Stock Market Analogy

Imagine you are choosing between 3 stocks every day.
- At the end of the year, you look back and see that Stock A went up 50%, Stock B 10%, and Stock C -20%.
- If you had just held Stock A all year, you would have made $X.
- Your **Regret** is the difference between $X$ and what you actually made by jumping between stocks every day.
- A **No-Regret Algorithm** ensures that as $T \to \infty$, your average regret per day $\frac{R_T}{T} \to 0$.

## Key Algorithms

1.  **Follow the Perturbed Leader (FTPL)**: Pick the best action so far, but add a bit of random noise to keep the adversary from predicting you.
2.  **Multiplicative Weights Update (MWU)**: Maintain a weight for each action. Increase the weight of winners and decrease the weight of losers exponentially.
3.  **CFR (Counterfactual Regret Minimization)**: Used to solve massive games like Poker. It minimizes regret at every decision point in a game tree.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
