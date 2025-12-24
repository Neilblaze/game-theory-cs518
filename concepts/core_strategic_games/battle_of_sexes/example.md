## Worked Example: Silicon Valley Standards

### Problem Statement

Two smartphone manufacturers, **Pear** and **Droid**, are deciding on a new wireless charging frequency standard for the industry.

- If they both use **HighFreq**, Pear (who holds the patents) earns **$500M** and Droid earns **$300M**.
- If they both use **LowFreq**, Droid (who has existing hardware) earns **$500M** and Pear earns **$300M**.
- If they use different frequencies, the industry remains fragmented, and they both earn only **$50M** due to consumer confusion.

1. Find the pure-strategy Nash Equilibria.
2. Calculate the Mixed-Strategy Nash Equilibrium.
3. What is the "Fair" solution if they can negotiate?

### Solution

**Step 1: Payoff Matrix**

(Pear, Droid):

| Pear \ Droid | HighFreq | LowFreq |
|--------------|----------|---------|
| **HighFreq** | (500, 300) | (50, 50) |
| **LowFreq**  | (50, 50)   | (300, 500) |

**Step 2: Pure Nash Equilibria**

- **(HighFreq, HighFreq)**: Neither wants to deviate to $50.
- **(LowFreq, LowFreq)**: Neither wants to deviate to $50.

**Step 3: Mixed Strategy Equilibrium**

Let Pear choose HighFreq with probability $p$.
Droid is indifferent if:
$$300p + 50(1-p) = 50p + 500(1-p)$$
$$250p + 50 = -450p + 500$$
$$700p = 450$$
$$p = 45/70 = 9/14 \approx 0.64$$

In this mixed equilibrium, they only coordinate successfully $\approx 53\%$ of the time ($p^2 + (1-p)^2$).

**Step 4: The "Fair" Solution**

If they can communicate (Cooperative Game Theory), they might agree to:
- **Alternating Standards**: Use HighFreq for one generation and LowFreq for the next.
- **Side Payments**: Use HighFreq, but Pear pays Droid $100M to compensate for their lower profit.

### Answer

The pure equilibria are **(HighFreq, HighFreq)** and **(LowFreq, LowFreq)**. The mixed strategy indicates a high risk of coordination failure without a central authority or agreement.

---

## Applications

### Industry Context

**API Design**
When two teams at a company like Google or Meta are building services that need to talk to each other, they often face a Battle of the Sexes regarding which team's internal data format should be the standard.

**Movie Studios**
Two studios releasing summer blockbusters. Both want to avoid the same opening weekend (coordination), but both prefer the most lucrative holiday weekend (conflict).

---

## Interview Relevance

### Question Types

**Product Management Interviews**
*   "How do you decide which feature to prioritize when two different user segments want different things, but we can only build one platform?"
*   *Game Theory Angle*: This is a Battle of the Sexes. You need to find the "Payoff Dominant" solution or find a way to rotate priorities.

---

## Common Pitfalls

### Mistake: Thinking there is a "correct" equilibrium.
**Correction**: Mathematically, both pure equilibria are equally valid. The choice is determined by non-mathematical factors like **Bargaining Power**, **Brand Strength**, or **First-Mover Advantage**.
