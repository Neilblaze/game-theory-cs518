# Competitive Analysis

- **Prerequisites**: `Online Games`, `Algorithmic Game Theory`
- **Related Notes**: `Wait and See Strategy` | `Ski Rental Problem` | `Price of Anarchy`
- **Interview priority**: High (Systems / Algorithm interviews)
- **Tagged Companies**: Google, Amazon, Uber
- **Last updated**: 24-12-2025

---

## Overview

**Competitive Analysis** is a method for evaluating the performance of an **Online Algorithm**. Unlike standard algorithm analysis (which cares about runtime), competitive analysis cares about the **Quality** of the decision made under uncertainty.

It treats the problem as a game between an **Online Algorithm** and an **Omniscient Adversary**. The adversary knows the future and makes the optimal choices, while the algorithm must decide on the fly. 

## The Competitive Ratio

The standard metric for competitive analysis is the **Competitive Ratio**.
An algorithm $A$ is **$c$-competitive** if for all possible input sequences $I$:
$$\text{Cost}_A(I) \leq c \cdot \text{Cost}_{OPT}(I) + b$$
Where:
- $\text{Cost}_A(I)$ is the cost incurred by your online algorithm.
- $\text{Cost}_{OPT}(I)$ is the "Social Optimum" (the cost if you knew the future).
- $c \geq 1$ is the competitive ratio. The closer to 1, the better.

## Core Intuition: The Worst-Case Future

Competitive analysis assumes the future is being created by an adversary specifically to screw you over. 
- If you buy an umbrella after 3 days of rain, the adversary makes it sunny for the rest of the year. 
- If you didn't buy it, the adversary makes it rain for 100 days.

A good online algorithm finds the **Minimax** point: the strategy that minimizes the maximum possible ratio between your cost and the optimal cost.

## Classic Problem: The Ski Rental Problem
Should you rent skis for $50/day or buy them for $500?
- If you rent for too long and then buy, you wasted money.
- If you buy early and then stop skiing, you wasted money.
- **The Competitive Solution**: Rent until the total amount spent on rent equals the purchase price ($50 \times 10 = 500$), then buy. This ensures you never pay more than **2x** the optimal price (Competitive Ratio = 2).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
