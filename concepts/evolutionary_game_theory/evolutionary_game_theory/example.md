## Worked Example: Stability in the Hawk-Dove Game

### Problem Statement

In a population of animals:
- A resource (food) is worth **$V = 50$**.
- A fight costs **$C = 100$** (injury).
- **Hawks (H)**: Fight until injured or winner.
- **Doves (D)**: Threaten but retreat if the other fights.

**Payoff Matrix**:
- (H, H): Average payoff is $(V - C)/2 = (50 - 100)/2 = \mathbf{-25}$.
- (H, D): Hawk gets all. Payoff (**50**, **0**).
- (D, H): Dove gets nothing. Payoff (**0**, **50**).
- (D, D): They split. Payoff (**25**, **25**).

Is "Pure Dove" an ESS? Is "Pure Hawk" an ESS?

### Solution

**Step 1: Test "Pure Dove" (D)**
Can a single Hawk mutant invade a population of Doves?
- Payoff to Dove against Dove: $E(D, D) = 25$.
- Payoff to Hawk against Dove: $E(H, D) = 50$.
Since $50 > 25$, the Hawk mutant will reproduce much faster than the Doves.
**Pure Dove is NOT an ESS.**

**Step 2: Test "Pure Hawk" (H)**
Can a single Dove mutant invade a population of Hawks?
- Payoff to Hawk against Hawk: $E(H, H) = -25$.
- Payoff to Dove against Hawk: $E(D, H) = 0$.
Since $0 > -25$, the Dove "Pacifist" actually does better than the Hawks (who are killing each other).
**Pure Hawk is NOT an ESS.**

**Step 3: Find the Mixed ESS**
The ESS occurs when the fitness of Hawks and Doves is equal. Let $p$ be the fraction of Hawks.
- Fitness of Hawk: $f_H = p(-25) + (1-p)(50)$.
- Fitness of Dove: $f_D = p(0) + (1-p)(25)$.
Set $f_H = f_D$:
$-25p + 50 - 50p = 25 - 25p$
$-75p + 50 = 25 - 25p$
$50p = 25 \implies \mathbf{p = 0.5}$.

### Answer

The Evolutionary Stable Strategy is a population of **50% Hawks and 50% Doves**. 
This is an example of a **Stable Polymorphism**. If there are too many Hawks, being a Dove is safer. If there are too many Doves, being a Hawk is more profitable. The population naturally gravitates to the 50/50 split.

---

## Connections

### Related to
- **Mixed Strategy Nash Equilibrium**: In this case, the ESS is the same as the Nash Equilibrium.
- **Biotic Competition**: The fundamental idea of biological survival.

### Leads to
- **Natural Selection**: How these strategies are "implemented" in the real world through DNA.

---

## Applications

### Industry Context

**Flash Crashes (Algorithm Evolution)**
Real-world problem: Hundreds of trading algorithms competing for the same liquidity.
How game theory applies: Algorithms are "Strategies." If an "Aggressive" algorithm (Hawk) is too common, they all lose money in price wars. If "Passive" algorithms (Doves) are common, an aggressive one can make a killing. Markets often reach an evolutionary equilibrium in the "Type" of algorithms running at any given time.

**Social Media Content (Clickbait)**
Real-world problem: A platform full of high-quality articles vs. low-quality clickbait.
How game theory applies: Clickbait is the "Hawk." It gets more views (payoff) in a "clean" environment. But if every post is clickbait, users leave (Cost $C$ becomes very high). The platform eventually reaches an equilibrium "Clickbait-to-Value" ratio.

---

## Interview Relevance

### Question Types

**Hedge Fund / HFT Interviews**
*   "Describe a system that reaches equilibrium without any of the participants being conscious."
*   *Game Theory Angle*: Mention **Evolutionary Game Theory** and **Replicator Dynamics**. Explain that even if agents are just "simple rules," the ones that are better at surviving (making profit) will naturally grow in population share, moving the whole system towards an **Evolutionary Stable Strategy (ESS)**.
