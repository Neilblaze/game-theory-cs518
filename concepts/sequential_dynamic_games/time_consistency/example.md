## Worked Example: The Kidnapper's Dilemma (Revisited)

### Problem Statement

A **Kidnapper** has a **Hostage**.
- **Stage 1**: The **Family** decides to **Pay** or **Not Pay**.
- **Stage 2**: If the Family pays, the Kidnapper decides to **Release** or **Kill** the hostage.

**Payoffs (Family, Kidnapper)**:
- If Family doesn't pay: **(0, 0)**.
- If Family pays and Kidnapper releases: **(-10, +10)**.
- If Family pays and Kidnapper kills: **(-100, +5)** (The Kidnapper prefers killing to avoid a witness, but hates getting no money).

Wait, let's look at the Kidnapper's payoffs:
- Release: **+10**.
- Kill: **+20** (Higher utility because they get the money AND destroy evidence).

What is the equilibrium?

### Solution

**Step 1: Backward Induction**
We look at the Kidnapper's move *after* the payment has been made.
- The Kidnapper chooses between Release (+10) and Kill (+20).
- Since $20 > 10$, the Kidnapper will **Kill**.

**Step 2: The Family's Choice**
The Family knows that if they pay, the Kidnapper will kill anyway.
- Option 1 (Don't Pay): 0.
- Option 2 (Pay): -100 (knowing they will be killed).
- Since $0 > -100$, the Family chooses **Don't Pay**.

### Answer

The equilibrium is **(No Payment, Kill)**. 
- The Kidnapper loses out on +10 units of utility because they cannot **Commit** to releasing the hostage. 
- Their "Promise" to release is **Time Inconsistent**. Once the money is in their pocket, the incentive to kill (to avoid jail) outweighs the promise. 
- This is why professional negotiators often insist on a "Proof of Life" and a "Third-Party Escrow" to solve the commitment problem.

---

## Connections

### Related to
- **Credible Threats**: The opposite of a non-credible promise.
- **Rules vs. Discretion**: This is the core problem of "Discretionary" policy.

---

## Applications

### Industry Context

**Government Tax Amnesties**
Real-world problem: A government tells tax evaders: "If you come forward now, we won't fine you."
How game theory applies: This is often time-inconsistent. Once the evaders reveal themselves, the government is tempted to collect the fines anyway. Thus, evaders don't trust the amnesty. To make it work, the amnesty must be written into a binding law that the tax agency cannot override.

**Software Tech Debt**
Real-world problem: "We'll write this messy code now to hit the deadline, and we'll fix it next week."
How game theory applies: This is time-inconsistent. Once next week arrives, there's a *new* deadline for a *new* feature. The incentive to fix the old code (which is currently "working") is always lower than the incentive to ship something new. The only way to solve it is a "Rule"—e.g., "Sprints must always include 20% refactoring," enforced by a manager (The Principal).

---

## Interview Relevance

### Question Types

**Strategic Consulting Interviews**
*   "Our client promised their workers a 10% bonus if they met a goal. The workers met the goal, but profits are down. Should our client pay?"
*   *Game Theory Angle*: Discuss **Time Consistency** and **Reputation**. Mathematically, the client might save money today by not paying. But in the **Repeated Game**, they will destroy their future credibility. If they don't pay, the next "Promise" will be ignored (Babbling). Thus, for the sake of the long-term game, the client **must** pay, even if it hurts today.
