# War of Attrition

- **Prerequisites**: `Zero-Sum Games`, `Dynamic Games`
- **Related Notes**: `Evolutionary Game Theory` | `All-Pay Auction` | `Escalation`
- **Interview priority**: High (Strategy/Finance roles)
- **Tagged Companies**: Uber, Lyft, Softbank, Amazon
- **Last updated**: 24-12-2025

---

## Overview

A **War of Attrition** is a game of endurance. Two players compete for a resource by choosing a time to **concede** (give up).
- As long as the game continues, both players pay a cost (time, money, or effort).
- The moment one player concede, the other player wins the entire resource.
- The loser pays the accumulation of costs and gets $0$.
- The winner pays the *same* accumulation of costs but gets the resource.

This is a "Negative-Sum" game while it is being played, but the final outcome is zero-sum in terms of the resource distribution. It models price wars, labor strikes, and evolutionary battles for territory.

## The Mathematical Trap

The paradox of the War of Attrition is that the **Value of the prize** is often less than the **Cost of the battle**.
- If a prize is worth $100, and both players spend $60 fighting for it, the "Winner" actually lost $60 (leaving them with a net gain of +$40), and the loser lost $60. Total Social Welfare: -$20.

## The Solution: Mixed Strategy (Hazard Rate)

The only stable strategy is a randomized one. Each player chooses a "Hazard Rate"—a probability of conceding at any given moment.
- In equilibrium, the probability of conceding must be such that your opponent is indifferent to waiting one more second.
- **Result**: You should stay in the game for a time $t$ that follows an **Exponential Distribution**.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
