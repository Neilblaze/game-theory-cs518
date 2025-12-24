## Worked Example: The Niche Market Entry

### Problem Statement

Two logistics startups, **SwiftLoad** and **CargoGen**, are considering expanding into a small remote island that can only support one major provider.

- If both enter, the market is over-saturated, resulting in a loss of **-$5M** for each due to high overhead and low volume.
- If only one enters, that company enjoys a monopoly and earns **$12M** profit, while the other earns **$0**.
- If neither enters, both earn **$0**.

1. Construct the payoff matrix.
2. Find all Nash Equilibria.
3. What is the Mixed Strategy Nash Equilibrium?

### Solution

**Step 1: Identify the game structure**

This is an **Anti-coordination Game**. The best outcomes occur when the firms choose different actions (one enters, one stays out).

**Step 2: Determine payoffs**

(SwiftLoad, CargoGen):

| SwiftLoad \ CargoGen | Enter | Stay Out |
|----------------------|-------|----------|
| **Enter**            | (-5, -5) | (12, 0) |
| **Stay Out**         | (0, 12)  | (0, 0) |

**Step 3: Find Pure Nash Equilibria**

1.  **Check (Enter, Stay Out)**:
    *   SwiftLoad won't switch to Stay Out ($12 > 0$).
    *   CargoGen won't switch to Enter ($0 > -5$).
    *   **NE Found.**
2.  **Check (Stay Out, Enter)**:
    *   SwiftLoad won't switch to Enter ($0 > -5$).
    *   CargoGen won't switch to Stay Out ($12 > 0$).
    *   **NE Found.**

**Step 4: Find Mixed Strategy Nash Equilibrium**

Let SwiftLoad enter with probability $p$.
CargoGen is indifferent if:
$$12(1-p) + (-5)(p) = 0(1-p) + 0(p)$$
$$12 - 12p - 5p = 0$$
$$12 = 17p$$
$$p = 12/17 \approx 0.706$$

By symmetry, $q = 12/17$.

### Answer

- **Pure Nash Equilibria**: (Enter, Stay Out) and (Stay Out, Enter).
- **Mixed Strategy**: Both firms enter with a probability of **~70.6%**. Note that in this mixed state, there is a $\approx 50\%$ chance ($(12/17)^2$) that they both enter and lose money!

---

## Applications

### Industry Context

**Food Delivery Apps**
In smaller cities, having DoorDash, UberEats, and GrubHub all operating can lead to none of them being profitable. Often, companies wait for others to "burn out" or exit (anti-coordinate) to achieve profitability.

**Spectrum Auctions**
Telecom companies bidding for frequency bands. If two companies bid for the exact same narrow band, they interfere with each other. They must anti-coordinate to pick non-overlapping frequencies.

---

## Interview Relevance

### Question Types

**Business Case Interviews**
*   "We are looking to launch a new feature that matches our competitor's perfectly. Is this a good idea?"
*   *Game Theory Angle*: If the market is a "Winner-Take-All" (Anti-coordination), matching them might lead to mutual loss. You might be better off differentiating.

---

## Common Pitfalls

### Misconception: "Anti-coordination means being mean."
**Correction**: It simply means that your best response to a certain strategy is to do something else. It's about optimizing resource usage, not emotional conflict.
