## Worked Example: Organizing a Protest (Threshold Game)

### Problem Statement

In a small town, 100 people want to protest a new tax.
- The government will only cancel the tax if at least **50 people** show up to the protest ($K=50$).
- If the tax is cancelled, everyone saves **$1000**.
- The cost of attending the protest (taking a day off work, travel) is **$200**.

Analyze the Nash Equilibrium.

### Solution

**Case 1: Expectation that 0 people show up**
- If you decide to go, the tax isn't cancelled (since $1 < 50$).
- You pay $200 and save $0. **Net: -$200**.
- If you don't go, you save $0 and pay $0. **Net: $0**.
- Result: **Nobody goes**. (Stable Nash Equilibrium)

**Case 2: Expectation that exactly 49 people show up**
- You are the **Pivot**.
- If you go, the count hits 50. Tax is cancelled. You pay $200 and save $1000. **Net: +$800**.
- If you don't go, tax stays. Count is 49. **Net: $0**.
- Result: You **will go**. (Movement toward the 50-person equilibrium)

**Case 3: Expectation that 60 people show up**
- If you go, tax is cancelled. Net: +$800.
- If you don't go, tax is **still** cancelled (since 59 > 50). You save $200 in effort. Net: **+$1000**.
- Result: You **will NOT go**. (Movement back toward the 50-person equilibrium)

### Answer

This game has two stable points:
1.  **Mass Apathy**: 0 people show up.
2.  **Minimum Effort**: Exactly 50 people show up.

Any number between 51 and 100 is unstable because people will realize the protest will succeed without them and they'll choose to stay home (Free Ride). This is why collective action often feels "Fragile"—one small rumor that "enough people are already going" can cause a mass withdrawal and total failure.

---

## Connections

### Related to
- **Coordination Games (Stag Hunt)**: Collective action is essentially a large-scale version of the Stag Hunt.
- **Critical Mass**: The point $K$ where the "reaction" becomes self-sustaining.

---

## Applications

### Industry Context

**DAO Governance (MakerDAO)**
Real-world problem: A proposal needs 10 million "YES" votes to pass.
How game theory applies: Token holders are in a collective action game. Most wait until the final minute. If the vote is at 9.9 million, a "Whale" will jump in (Pivot). If the vote is at 11 million, people stop voting because it's guaranteed to pass.

**Standards Adoption (Python 2 to 3)**
Real-world problem: Moving millions of developers to a new version of a language.
How game theory applies: This is a collective action problem. One library switching is a loss (no users). But if $K$ libraries switch, the "Critical Mass" is reached, and everyone else is forced to move or be left behind.

---

## Interview Relevance

### Question Types

**Product Management / Community Interviews**
*   "How do you launch a new social network where the value is 0 until there are a thousand people?"
*   *Game Theory Angle*: This is a **Collective Action Problem**. You need to solve the $K=0$ equilibrium. You can do this through **Single-User Value** (features that work even alone) or **Invites** (making people feel like 'Pivots' in their own small friend groups).
