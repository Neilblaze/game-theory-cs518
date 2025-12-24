# Decentralized Games

- **Prerequisites**: **Nash Equilibrium**, **Information Theory**
- **Related Notes**: **Multi-Agent Systems** | **DecPOMDPs** | **Distributed Algorithms**
- **Interview priority**: High (Distributed Systems / Crypto / Robotics)
- **Tagged Companies**: Amazon (AWS), Google (Infra), Ethereum, Solana.
- **Last updated**: 24-12-2025

---

## Overview

A **Decentralized Game** is a game where players must make decisions based only on **Local Information**. Unlike most standard game theory where players are assumed to know the "State of the World," decentralized agents can only see their immediate neighbors or sensors.

This is the mathematical foundation for **Distributed Systems**, where independent nodes must achieve a global goal (like reaching consensus) without a central leader or a shared global clock.

## Key Concept: Dec-POMDP

The most formal model of a decentralized game is the **Decentralized Partially Observable Markov Decision Process (Dec-POMDP)**.
1.  **Partial Observability**: Each agent gets a "Signal" or "Observation" $o_i$, not the full state $s$.
2.  **Lack of Communication**: Agents cannot talk to each other for free. If they want to communicate, they must use an action that has its own cost.
3.  **Joint Reward**: Usually, agents have a shared goal (maximizing the group's total reward), but they don't know what others are doing to help achieve it.

## The Complexity of Cooperation

Decentralized games are notoriously hard to solve. 
- Finding the optimal policy for a 2-agent Dec-POMDP is **NEXP-Complete** (even harder than NP-Hard).
- This is because each agent must reason about what the other agent *thinks* they are doing, leading to an infinite "Hierarchy of Beliefs."

## Solutions: From Game Theory to Distributed Systems

- **Consensus Protocols (Paxos / Raft / Byzantine Fault Tolerance)**: These are "Standardized" games. We design the rules so that even if nodes are selfish or malicious, the decentralized game eventually reaches a stable equilibrium (Consensus).
- **Incentive Alignment**: In Blockchain systems, we use **Cryptography** to track actions and **Tokens** to reward nodes for playing the "Helpful" strategy, turning a difficult decentralized game into a stable Nash Equilibrium.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
