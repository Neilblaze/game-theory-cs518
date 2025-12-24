# No-Regret Learning

- **Prerequisites**: **Regret Minimization**, **Mixed Strategies**
- **Related Notes**: **Correlated Equilibrium** | **Coarse Correlated Equilibrium** | **Multiplicative Weights**
- **Interview priority**: High (AI / ML infrastructure)
- **Tagged Companies**: Google (Research), DeepMind, OpenAI, Microsoft.
- **Last updated**: 24-12-2025

---

## Overview

**No-Regret Learning** refers to a class of learning algorithms that guarantee that, regardless of how the environment (or an adversary) behaves, the algorithm's average regret per step will vanish as time goes to infinity.

The most profound result in game theory is that **if all players in a game use no-regret learning algorithms, their collective behavior converges to a Correlated Equilibrium.** This means that even without a central coordinator, selfish learning agents can reach a state of sophisticated coordination.

## Numerical Definition

An algorithm is **No-Regret** (or "Hannan Consistent") if:

$$\lim_{T \to \infty} \frac{R_T}{T} = 0$$

Note: This doesn't mean you don't make mistakes. It means the *average* cost of your mistakes becomes negligible compared to the total payoff of the best possible fixed strategy.

## Key Properties

1.  **Adversarial Robustness**: No-regret algorithms are designed for the "Worst Case." Even if your opponent knows exactly how your algorithm works and tries to exploit you, they cannot force your regret above $o(T)$.
2.  **Convergence to Equilibrium**: 
    - In **Zero-Sum Games**, no-regret learners converge to the **Minimax (Nash) Equilibrium**.
    - In **General-Sum Games**, they converge to a **Coarse Correlated Equilibrium**.
3.  **No-Regret vs. Best Response**: A no-regret learner is more "Patient" than a best-responder. They don't immediately switch to the current best move; they gradually shift their probability distribution (Mixed Strategy) based on cumulative performance.

## The "Hannan" Insight
James Hannan proved in 1957 that no-regret is possible even in a fully adversarial setting. This was shocking because it implies you can "beat" or "match" an adversary who is trying to prevent you from having low regret.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
