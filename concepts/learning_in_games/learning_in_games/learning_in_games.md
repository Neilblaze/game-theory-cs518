# Learning in Games

- **Prerequisites**: **Repeated Games**, **Nash Equilibrium**
- **Related Notes**: **Fictitious Play** | **No-Regret Learning** | **CFR**
- **Interview priority**: High (AI/ML context)
- **Tagged Companies**: Google DeepMind, OpenAI, Microsoft, Meta
- **Last updated**: 24-12-2025

---

## Overview

**Learning in Games** is the study of how players (or algorithms) adapt their strategies over time as they play a game repeatedly. Instead of assuming players are "Born Rational" and move straight to a Nash Equilibrium, learning theory asks: **"Can they get there through trial and error?"**

This is the mathematical foundation of **Multi-Agent Reinforcement Learning (MARL)**.

## Key Learning Processes

### 1. Fictitious Play (Belief-Based)
Players track the frequency of their opponent's past moves. 
- **Assumption**: "My opponent is playing a fixed strategy, and their past actions represent their plan."
- **Action**: Always play the **Best Response** to the empirical distribution of the opponent's history.
- **Convergence**: Guaranteed to converge to a Nash Equilibrium in zero-sum games and 2x2 games.

### 2. Reinforcement Learning (Payoff-Based)
Players don't track what others did; they only track how much they liked their own results.
- **Action**: Increase the probability of actions that led to high rewards in the past.
- **Math**: Often modeled using **Replicator Dynamics** or **Q-Learning**.

### 3. No-Regret Learning (Regret-Based)
Players calculate "Regret": the difference between what they got and what they *would have gotten* if they had played a single fixed move every time.
- **Goal**: Minimize regret so that it grows slower than the number of rounds ($Regret/T \to 0$).
- **Convergence**: If all players use no-regret learning, their average play converges to a **Coarse Correlated Equilibrium**.

## Modern Breakthrough: CFR

**Counterfactual Regret Minimization (CFR)** is the engine behind superhuman Poker AIs (like Cepheus and Libratus).
- It breaks down complex, imperfect-information games into local "Information Sets."
- It minimizes regret at every single point in the game tree.
- By playing against itself billions of times, it eventually finds a near-perfect **Nash Equilibrium**.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
