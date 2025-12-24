## Worked Example: Evolution of Cooperation

### Problem Statement

A population of birds is playing the **Prisoner's Dilemma** for food resources.
- **Strategies**: **C (Cooperate)** or **D (Defect)**.
- **Payoffs**:
    - Both C: **3** units of energy each.
    - Both D: **1** unit of energy each.
    - C vs D: Cooperate gets **0**, Defector gets **5**.

Initially, the population is 99% Cooperators and 1% Defectors (mutants).
Describe how the population will evolve over several generations.

### Solution

**Step 1: Calculate Initial Average Fitness**
- **Fitness of C** ($F_C$): $0.99(3) + 0.01(0) = \mathbf{2.97}$.
- **Fitness of D** ($F_D$): $0.99(5) + 0.01(1) = \mathbf{4.96}$.

**Step 2: Apply Selection Pressure**
Because $F_D > F_C$, the defectors will grow faster than the cooperators. In the next generation, the proportion of defectors will be higher than 1%.

**Step 3: Analyze the Limit**
As the number of defectors increases, $F_C$ drops (they get exploited more) and $F_D$ also drops (they find fewer victims). 
- When the population is mostly Defectors (e.g., 99% D, 1% C):
    - $F_C = 0.01(3) + 0.99(0) = 0.03$.
    - $F_D = 0.01(5) + 0.99(1) = 1.04$.
- Since $1.04 > 0.03$ still holds, the Defectors will continue to grow until the population is 100% Defectors.

### Answer

In the standard Prisoner's Dilemma, **Defection is an ESS**. A population of Cooperators can be "Invaded" by a single Defector, but a population of Defectors cannot be invaded by a single Cooperator. Evolution will naturally lead the population to the worst possible social outcome (1 unit of energy each).

---

## Connections

### Related to
- **Hawk-Dove Game**: A more complex evolutionary game where a stable mix of strategies can exist.
- **Replicator Dynamics**: The mathematical equations used to plot this graph over time.

---

## Applications

### Industry Context

**Virus Evolution**
Real-world problem: A virus that kills its host too fast can't spread. A virus that is too mild is outcompeted by aggressive ones.
How game theory applies: This is an evolutionary game. The "Strategies" are different mutation levels. Success is measured by $R_0$ (Reproductive number). Evolutionary game theory helps scientists predict which strain of a virus (like COVID or Flu) will become "Dominant" in the next season.

**Algorithmic Trading (HFT)**
Real-world problem: Many different trading algorithms (strategies) are competing in the same market.
How game theory applies: The market is a replicator system. Algorithms that make money (high fitness) are given more capital (reproduction). Over time, "predatory" algorithms might drive out "liquidity providers," changing the market's "ecology."

---

## Interview Relevance

### Question Types

**AI / Reinforcement Learning Interviews**
*   "How do you train an agent for a multi-player environment where the other players are also changing?"
*   *Game Theory Angle*: Discuss **Evolutionary Stable Strategies**. Mention that if you only train against a static opponent, your agent might converge to a strategy that is easily "invaded" by a new type of opponent. You should use **Population-Based Training (PBT)**, where a whole set of agents (like an ecosystem) evolve together to ensure the final strategy is robust against many types of "mutants."
