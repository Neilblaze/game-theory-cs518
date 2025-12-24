# Resource Allocation

- **Prerequisites**: **Mechanism Design**, **Fair Allocation**
- **Related Notes**: **Congestion Games** | **VCG Mechanism** | **Knapsack Problem**
- **Interview priority**: High
- **Tagged Companies**: Google, Amazon, AWS, Azure, Akamai
- **Last updated**: 24-12-2025

---

## Overview

**Resource Allocation** is the study of how to distribute limited resources (bandwidth, CPU time, energy, or money) among competing agents who want as much as possible for as little cost as possible.

In game theory, we focus on **Strategic Resource Allocation**, where agents might lie about how much they "need" the resource to gain priority or a lower price.

## Key Allocation Rules

1.  **Max-Min Fairness**: The allocation where we maximize the minimum amount given to any agent. In networks, this ensures that no user is "starved" of bandwidth just because others are more powerful.
2.  **Proportional Fairness**: A balance between total throughput and individual fairness. It prioritizes users who can make the most "use" of the resource per unit cost.
3.  **Prioritized Allocation**: Using weights or prices to give more resources to those who value it most (e.g., Enterprise customers).

## Strategic Challenges

### 1. The Traget of the Commons
If a resource (like a shared office printer) is free, everyone will use it excessively, leading to congestion and breakage.

### 2. Strategic Under-reporting / Over-reporting
- **The "High-Priority" Lie**: An agent says their task is "Ultra-Urgent" to jump the queue.
- **The "Low-Value" Lie**: An agent says they don't value the resource much to pay a lower price.

## Solving Strategic Allocation: VCG Mechanism

The **Vickrey-Clarke-Groves (VCG)** mechanism is the gold standard for resource allocation.
- **Allocation**: Give the resource to whoever says they value it most.
- **Payment**: Each person pays the **cost they impose on society** (the "harm" of taking the resource away from someone else).
- **Result**: This makes truth-telling a dominant strategy.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
