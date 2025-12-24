## Worked Example: Refining Nash to Subgame Perfect

### Problem Statement

Consider the **Entry Game** between a Challenger (C) and an Incumbent (I).
1.  Challenger moves first: **Enter** or **Stay Out**.
2.  If Challenger enters, Incumbent moves: **Acquiesce** or **Fight**.

**Payoffs (C, I)**:
- Stay Out: **(0, 10)**
- Enter & Acquiesce: **(2, 6)** (They share the market)
- Enter & Fight: **(-2, -5)** (A price war hurts both)

Find all Nash Equilibria and identify which one is a **Subgame Perfect Equilibrium**.

### Solution

**Step 1: Write the Game in Normal Form (Matrix)**
Even though it's sequential, we can write it as a matrix to find Nash.
The Incumbent must have a strategy for "If the Challenger Enters."

| C \ I | Acquiesce | Fight |
| :--- | :---: | :---: |
| **Enter** | **(2, 6)** | (-2, -5) |
| **Stay Out** | (0, 10) | **(0, 10)** |

**Nash Equilibria**:
1.  **(Enter, Acquiesce)**: $2 > 0$ for C, and $6 > -5$ for I. (Stable).
2.  **(Stay Out, Fight)**: $0 > -2$ for C, and $10 = 10$ for I. (Wait, is it stable? If C enters, I loses by fighting, but since C doesn't enter in this equilibrium, I's choice doesn't matter. It *is* a Nash Equilibrium).

**Step 2: Apply Backward Induction (Subgame Perfection)**
- **Subgame (Start at I's decision node)**: 
    - I chooses between Acquiesce ($6$) and Fight ($-5$).
    - Rational choice: **Acquiesce**.
- **The Whole Game (C's decision node)**:
    - C knows that if they Enter, I will Acquiesce (profit 2).
    - If C stays out, profit 0.
    - Since $2 > 0$, C will **Enter**.

### Answer

- **Nash Equilibria**: {(Enter, Acquiesce), (Stay Out, Fight)}.
- **Subgame Perfect Equilibrium**: Only **(Enter, Acquiesce)**.

The equilibrium (Stay Out, Fight) is "perfectly" balanced but is based on a **Non-Credible Threat**. If the Challenger actually walked into the store, the Incumbent wouldn't blow up the store (Fight); they would sigh and share the profits (Acquiesce). Subgame Perfection filters out the "empty threats."

---

## Connections

### Related to
- **Credible Threats**: The core concept tested here.
- **Sequential Games**: The class of games where SPE is the primary solution concept.

---

## Applications

### Industry Context

**Patent Litigation "Patent Trolls"**
Real-world problem: A small company sues a giant (like Google) for patent infringement.
How game theory applies: This is a sequential game. The giant says, "We never settle, we will fight you in court for 10 years." If the cost of the 10-year fight is $50M for the giant but a settlement is only $5M, the threat to "Fight" is **Non-Credible**. A smart "Challenger" (the troll) knows the giant's **Subgame Perfect** response is to settle, and so they sue anyway.

**On-Call Incident Management**
Real-world problem: An engineer ignores an automated alert at 3 AM.
How game theory applies: This is a game between the On-Call Engineer (Follower) and the Manager (Leader). If the manager says "If you miss an alert, you are fired," but firing the only engineer who knows the system would crash the whole company, the threat is **Non-Credible**. The subgame perfect behavior of the engineer is to sleep. The manager should instead use a credible incentive, like a "No-Blame Post-Mortem" or a bonus for fast response.

---

## Interview Relevance

### Question Types

**Backend / Strategy Interviews**
*   "You have two services, A and B. A sends a request to B. If B is overloaded, should it drop the request or try to process it and risk crashing?"
*   *Game Theory Angle*: Discuss the **Subgame Perfect Equilibrium** of the service. Service A is the Challenger. Service B is the Incumbent. If Service A knows that Service B will *always* try to process the request (Acquiesce), Service A will keep sending them (Enter). To prevent this, Service B must make a **Credible Commitment** to drop requests (Fight) when a certain CPU threshold is hit, perhaps by returning a hard "429 Too Many Requests" immediately.
