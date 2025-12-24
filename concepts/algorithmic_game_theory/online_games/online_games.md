# Online Games

- **Prerequisites**: `Regret Minimization`, `Learning in Games`
- **Related Notes**: `Competitive Analysis` | `Multi-Armed Bandits` | `No-Regret Learning`
- **Interview priority**: High (Ad-tech / Recommendation systems)
- **Tagged Companies**: Google, Meta, Amazon, TikTok
- **Last updated**: 24-12-2025

---

## Overview

**Online Games** (in the context of Algorithmic Game Theory) are games played over a sequence of rounds where a player must make a decision without knowing what the future inputs or the opponent's future moves will be. 

This model is critical for systems that operate in real-time, such as stock trading bots, ad-bidding systems, and packet routing on the internet. The goal is often to minimize **Regret** relative to the best fixed strategy in hindsight.

## Key Framework: The Expert Advice Problem

Imagine you have $N$ experts giving you stock tips. Every day, you pick one expert to follow. At the end of the day, you see how all the experts performed. 
- **The Goal**: Develop an algorithm that performs nearly as well as the *best* expert, even if that expert's Identity is unknown at the start.
- **Classic Algorithm**: **Multiplicative Weights Update (MWU)**.

## Core Concepts

### 1. External Regret
The difference between the total loss you incurred and the loss you *would have* incurred if you had chosen the best single action for all $T$ rounds.
$$R_T = \sum_{t=1}^T \text{loss}_t(a_t) - \min_{a \in A} \sum_{t=1}^T \text{loss}_t(a)$$

### 2. No-Regret Algorithm
An algorithm is "No-Regret" if its average regret goes to zero as time goes to infinity ($R_T / T \rightarrow 0$). This means the algorithm is "learning" enough to stay competitive with the best fixed strategy.

### 3. Adversarial vs. Stochastic
- **Stochastic**: The future is drawn from a fixed probability distribution.
- **Adversarial**: The future is chosen by an opponent who wants to make you fail. Online games are specifically designed to handle the **Adversarial** case.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
