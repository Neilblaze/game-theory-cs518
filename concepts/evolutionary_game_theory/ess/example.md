## Worked Example: ESS in the Hawk-Dove Game

### Problem Statement

In a population of animals, individuals compete for a resource worth **V = 100**.
The cost of a serious fight is **C = 150**.

There are two strategies:
1.  **Hawk (H)**: Aggressive. Fight until injured or the opponent retreats.
2.  **Dove (D)**: Peaceful. Retreat if the opponent is aggressive. Share the resource if the opponent is also a Dove.

**Payoff Matrix**:

| | Opponent: Hawk | Opponent: Dove |
| :--- | :---: | :---: |
| **Hawk** | (V-C)/2 = -25 | V = 100 |
| **Dove** | 0 | V/2 = 50 |

Is "All Hawks" an ESS? Is "All Doves" an ESS?

### Solution

**Step 1: Test "All Hawks"**
- For H to be an ESS, it must beat a Dove invader.
- $u(H, H) = -25$.
- $u(D, H) = 0$.
- Since $0 > -25$, a Dove invader actually does **better** than the resident Hawks! 
- **Result: "All Hawks" is NOT an ESS.**

**Step 2: Test "All Doves"**
- For D to be an ESS, it must beat a Hawk invader.
- $u(D, D) = 50$.
- $u(H, D) = 100$.
- Since $100 > 50$, a Hawk invader does much better than the resident Doves.
- **Result: "All Doves" is NOT an ESS.**

**Step 3: Finding the Mixed ESS**
Since neither pure strategy is stable, the ESS must be a **Mixed Strategy**. 
Let $p$ be the percentage of Hawks. In equilibrium, the payoff of H must equal the payoff of D:
$-25p + 100(1-p) = 0p + 50(1-p)$
$-25p + 100 - 100p = 50 - 50p$
$-125p + 100 = 50 - 50p$
$50 = 75p \implies p = 50/75 = \mathbf{2/3}$.

### Answer

The ESS is a population with **66% Hawks and 33% Doves**. 
This is the only stable point. If there are more Hawks, the cost of fighting becomes too high, and Doves do better. If there are fewer Hawks, the benefit of being aggressive is too high, and Hawks do better.

---

## Connections

### Related to
- **Mixed Strategy Equilibrium**: The standard Nash version of this result.
- **Ecological Balance**: How different species can coexist in the same niche.

---

## Applications

### Industry Context

**Content Platforms (Toxic Behavior)**
Real-world problem: A community (StackOverflow, Reddit) starts friendly (Doves). Then, a few "Toxic" users (Hawks) arrive and get more attention/influence.
How game theory applies: If the "Benefit" of toxicity is high and the "Cost" of being blocked is low, the platform will inevitably shift toward the Hawk-Dove equilibrium. To maintain a "Dove" platform, moderators must increase the **Cost** (C) of being a Hawk (e.g., permanent bans) until $V/2 > V$ (Impossible) or until Dove is no longer exploitable.

**Competitive Pricing (Amazon)**
Real-world problem: Thousands of small sellers and a few aggressive price-cutters.
How game theory applies: This is an ESS. If everyone prices high, one "Hawk" cleans up. If everyone prices low, everyone goes bankrupt. A stable market reached a "Price-Match" equilibrium where no one can easily gain market share without losing profit.

---

## Interview Relevance

### Question Types

**Game Design Interviews (Balancing)**
*   "We have two characters in our game. If the Warrior is too strong, everyone plays Warrior. If the Mage is too strong, everyone plays Mage. How do we find the 'Sweet Spot'?"
*   *Game Theory Angle*: You are looking for a **Mixed ESS**. Use the Hawk-Dove math. Adjust the "Cooldowns" (Costs) and "Damage" (Values) until the stable equilibrium has a healthy mix of both classes. If your math shows a "Pure ESS" exists, it means your game is **Broken**—everyone will eventually play only one character.
