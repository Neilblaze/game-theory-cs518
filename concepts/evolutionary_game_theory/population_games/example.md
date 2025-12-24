## Worked Example: Choosing Between a Mac and a PC

### Problem Statement

A population of 1 million users is choosing between two operating systems: **Platform A** and **Platform B**.
The utility of each platform depends on the percentage of other users ($x$) on that platform (Network Effects).
- $U_A(x) = 1.0 + 2x_A$
- $U_B(x) = 1.5 + x_B$

Find the possible Nash Equilibria for this population.

### Solution

**Step 1: Check for Monomorphic Equilibria (Everyone on one side)**
- **Case 1: Everyone on A ($x_A=1, x_B=0$)**
    - $U_A = 1.0 + 2(1) = \mathbf{3.0}$.
    - If a single person switches to B, their utility would be $U_B = 1.5 + 0 = \mathbf{1.5}$.
    - Since $3.0 > 1.5$, nobody wants to switch. **Equilibrium 1: 100% A.**
- **Case 2: Everyone on B ($x_A=0, x_B=1$)**
    - $U_B = 1.5 + 1.0 = \mathbf{2.5}$.
    - If a single person switches to A, their utility would be $U_A = 1.0 + 0 = \mathbf{1.0}$.
    - Since $2.5 > 1.0$, nobody wants to switch. **Equilibrium 2: 100% B.**

**Step 2: Check for a Polymorphic Equilibrium (A mix)**
In a mixed equilibrium, $U_A = U_B$.
Substitute $x_B = 1 - x_A$:
$$1.0 + 2x_A = 1.5 + (1 - x_A)$$
$$1.0 + 2x_A = 2.5 - x_A$$
$$3x_A = 1.5 \implies x_A = 0.5$$
So, **50% A, 50% B** is also a theoretical equilibrium.

**Step 3: Analyze Stability**
- If $x_A$ increases slightly to 51%:
    - $U_A = 1.0 + 2(0.51) = 2.02$.
    - $U_B = 1.5 + (0.49) = 1.99$.
    - Now $U_A > U_B$, so more people switch to A. The population "runs away" to the 100% A state.
- **Result**: The 50/50 equilibrium is **Unstable**.

### Answer

The population will eventually end up in one of two "Locked-in" states: **100% A** or **100% B**. Which one they reach depends on the starting conditions (historical accident).

---

## Connections

### Related to
- **Network Effects**: The driving force behind the instability in this example.
- **Phase Portraits**: Visualizing these dynamics using arrows moving toward the stable points.

---

## Applications

### Industry Context

**Social Media Dominance (Facebook vs. MySpace)**
Real-world problem: How did Facebook defeat an established incumbent?
How game theory applies: This is a population game. Once Facebook reached a certain "Tipping Point" (a threshold frequency $x^*$), the utility of being on Facebook surpassed the utility of MySpace. The population dynamics then caused a rapid migration that MySpace couldn't stop.

**Standardization (QWERTY vs. Dvorak)**
Real-world problem: Why do we use an inefficient keyboard layout?
How game theory applies: Keyboards are a population game. Even if Dvorak is "Better" (higher $t_0$), the network effect of everyone else using QWERTY makes the QWERTY-equilibrium incredibly stable. This is known as **Path Dependence**.

---

## Interview Relevance

### Question Types

**Product Strategy / Growth Interviews**
*   "We are launching a new communication app. How do we beat Slack?"
*   *Game Theory Angle*: Acknowledge this is a **Population Game with Network Effects**. Slack is in a stable 100% equilibrium. You either need to provide a massive individual utility ($t_0$) that overcomes the network effect, or you need to "Siphon off" a sub-population (like a single company or niche) and reach a stable local equilibrium first.
