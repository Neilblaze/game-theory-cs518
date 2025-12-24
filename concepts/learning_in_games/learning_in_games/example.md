## Worked Example: Fictitious Play in Matching Pennies

### Problem Statement

Two players play **Matching Pennies**:
- Alice wins if they match (HH or TT).
- Bob wins if they differ (HT or TH).

They use **Fictitious Play**.
- **Initial Beliefs**: 
    - Alice thinks Bob plays Heads with probability 1.
    - Bob thinks Alice plays Heads with probability 1.

How do their strategies evolve over the first 3 rounds?

### Solution

**Round 1**:
- Alice responds to "Bob = 100% H". Her best response is **H**.
- Bob responds to "Alice = 100% H". His best response is **T**.
- **Result**: (H, T). Bob wins.

**Round 2**:
- Alice updates history: Bob has played {T}. Frequency: H=0, T=1. 
    - Best response to T is **T**. Alice plays **T**.
- Bob updates history: Alice has played {H}. Frequency: H=1, T=0. 
    - Best response to H is **T**. Bob plays **T**.
- **Result**: (T, T). Alice wins.

**Round 3**:
- Alice updates history: Bob has played {T, T}. Frequency: H=0, T=1. 
    - Best response to T is **T**. Alice plays **T**.
- Bob updates history: Alice has played {H, T}. Frequency: H=0.5, T=0.5. 
    - Since Bob wins on differences, and Alice is 50/50, Bob is indifferent. He flips a coin and plays **H**.
- **Result**: (T, H). Bob wins.

### Answer

In Fictitious Play, the players' strategies will "orbit" around the Nash Equilibrium (50/50 H/T). As they play more rounds, their historical frequencies will get closer and closer to 0.5, representing a **Mixed Strategy Nash Equilibrium**.

---

## Connections

### Related to
- **Mixed Strategy Equilibrium**: The target that learning algorithms usually aim for.
- **Monte Carlo Tree Search (MCTS)**: Another common way AI learns games, used in AlphaZero.

### Leads to
- **Multi-Agent Reinforcement Learning (MARL)**: The modern version where we use Neural Networks to perform the "Learning."

---

## Applications

### Industry Context

**Algorithmic Trading (Market Making)**
Real-world problem: A trading bot needs to set a "Bid" and "Ask."
How game theory applies: The bot uses a form of fictitious play. It observes the history of other participants' trades and adjusts its "belief" about the fair price. If it sees that competitors are always undercutting its bid, it learns to shift its own bid lower to remain competitive.

**Recommendation Engines (ByteDance/TikTok)**
Real-world problem: Which video should be shown next?
How game theory applies: This is a learning game between the Algorithm and the User. The user "responds" to the video (Watch time/Like). The algorithm uses **No-Regret Learning** (specifically Multi-Armed Bandits) to maximize the "Payoff" (Engagement), continuously updating its strategy based on the user's history.

---

## Interview Relevance

### Question Types

**AI / Machine Learning Engineer Interviews**
*   "Why is training a GAN (Generative Adversarial Network) so difficult?"
*   *Game Theory Angle*: A GAN is a 2-player zero-sum game between a Generator and a Discriminator. You are effectively performing high-speed **Learning in Games**. The difficulty arises because standard optimization (Stochastic Gradient Descent) can cause the "Orbiting" or "Mode Collapse" seen in Fictitious Play rather than converging to a stable equilibrium point.
