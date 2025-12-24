## Worked Example: The Protocol War

### Problem Statement

Two software companies, **AlphaCode** and **BetaSoft**, are developing competing data serialization formats.
- Format **JSON+** is developed by AlphaCode.
- Format **ProtoMax** is developed by BetaSoft.

If they both use the same format, their products interoperate perfectly, increasing the market size.
- If both use **JSON+**, AlphaCode earns **$10M** (first-mover advantage) and BetaSoft earns **$7M**.
- If both use **ProtoMax**, BetaSoft earns **$10M** and AlphaCode earns **$7M**.
- If they use different formats, they only earn **$2M** each because users find it too difficult to integrate their systems.

Find all Nash Equilibria and discuss how they might decide.

### Solution

**Step 1: Identify the game structure**

This is a **Battle of the Sexes** coordination game. Players want to coordinate but have conflicting preferences over the standard.

**Step 2: Define strategy spaces**

*   $S_{Alpha} = \{JSON+, ProtoMax\}$
*   $S_{Beta} = \{JSON+, ProtoMax\}$

**Step 3: Determine payoffs**

(AlphaCode, BetaSoft):

| Alpha \ Beta | JSON+ | ProtoMax |
|--------------|-------|----------|
| **JSON+**    | (10, 7) | (2, 2) |
| **ProtoMax** | (2, 2) | (7, 10) |

**Step 4: Find Nash Equilibria**

1.  **Pure Strategy 1**: $(JSON+, JSON+)$. Payoffs $(10, 7)$.
    *   Alpha won't switch to ProtoMax ($10 > 2$).
    *   Beta won't switch to ProtoMax ($7 > 2$).
    *   **Result**: Nash Equilibrium.

2.  **Pure Strategy 2**: $(ProtoMax, ProtoMax)$. Payoffs $(7, 10)$.
    *   Alpha won't switch to JSON+ ($7 > 2$).
    *   Beta won't switch to JSON+ ($10 > 2$).
    *   **Result**: Nash Equilibrium.

3.  **Mixed Strategy Equilibrium**:
    Let Alpha play JSON+ with probability $p$.
    Let Beta play JSON+ with probability $q$.
    Alpha is indifferent if: $7q + 2(1-q) = 2q + 10(1-q) \implies 8q - 2 = 10 - 10q \implies 18q = 12 \implies q = 2/3$.
    By symmetry, $p = 1/3$ (since the payoffs are flipped).
    **Result**: There is a mixed equilibrium where they fail to coordinate frequently.

### Answer

The pure Nash Equilibria are **$(JSON+, JSON+)$** and **$(ProtoMax, ProtoMax)$**.

---

## Connections

### Related to
- `Stag Hunt`: Another coordination game but with a clear "best" outcome.
- `Network Effects`: Why certain standards become dominant as more people use them.

### Leads to
- `Mixed Strategy Equilibrium`: Calculating the probability of coordination failure.
- `Evolutionary Stable Strategies`: How one standard might eventually "win" over time.

---

## Applications

### Industry Context

**Operating Systems**
Real-world problem: App developers deciding whether to build for iOS or Android.
How game theory applies: Developers want to be where the users are, and users want to be where the apps are. This creates two stable coordination equilibria.

**EV Charging Standards**
Real-world problem: Companies deciding between NACS (Tesla) and CCS.
How game theory applies: Once Ford and GM coordinated on NACS, it became a focal point (Schelling Point) for the rest of the industry to avoid coordination failure.

### Technical Applications

**Distributed Consensus**
In **Paxos** or **Raft**, the nodes in a cluster must coordinate on who the "Leader" is. Coordination failure (multiple leaders) leads to data corruption, while no leader leads to unavailability.

---

## Interview Relevance

### Question Types

**System Design Problems**
1. **Uber System Design (2023)**
   *   Question: "In a ride-sharing app, how do you handle matching when both the rider and driver are moving?"
   *   Connection: This is a real-time coordination problem. You use GPS pings as a "Schelling Point" or a central matching engine to force the $(Match, Match)$ equilibrium.

---

## Common Pitfalls

### Misconception: "The Nash Equilibrium is the middle ground (Mixed Strategy)."
**Correction**: The mixed strategy equilibrium in this game usually results in **lower expected payoffs** than either pure equilibrium because of the high chance of mis-coordination (Alpha plays JSON+ while Beta plays ProtoMax).

### Mistake: Ignoring "Focal Points".
**Correction**: In reality, if AlphaCode is 100x larger than BetaSoft, $(JSON+, JSON+)$ becomes the Focal Point because BetaSoft knows they are more likely to lose the "game of chicken" if they hold out.
