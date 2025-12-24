## Worked Example: Deterring Employee Theft

### Problem Statement

A warehouse manager (Inspector) is worried about an employee (Inspectee) stealing items.
- If the employee steals and is caught: Fine = **-$100**.
- If the employee steals and is NOT caught: Gain = **+$20**.
- If the employee does not steal: Payoff = **0**.

The manager incurs a cost of **$5** to perform an inspection.
- If the manager inspects and catches theft: Bonus = **+$10**.
- If the manager inspects and finds nothing: Payoff = **-$5** (Just the cost).
- If the manager does not inspect and theft occurs: Damage = **-$50**.

What is the optimal inspection frequency to **deter** the theft?

### Solution

**Step 1: Inspectee's Calculation**
The employee will steal if:
$E(\text{Steal}) > 0$
$p \cdot (-100) + (1-p) \cdot 20 > 0$
$-100p + 20 - 20p > 0$
$20 > 120p \implies p < 20/120 \implies \mathbf{p < 1/6}$.

**Step 2: Conclusion for Deterrence**
To ensure the employee does not steal, the manager must inspect with a probability $p \geq 1/6$.
- If $p = 17\%$, the employee's expected gain from stealing is negative, so they will choose the safe option (0).

**Step 3: Manager's Mixed Strategy**
In a true Nash Equilibrium, the employee might also randomize. If the employee randomizes, the manager chooses an inspection rate that makes the employee indifferent, and the employee chooses a stealing rate that makes the manager's inspection effort "break even."

### Answer

The manager should inspect **roughly 17% of the time (1 in 6 days)** at random. This is enough to tip the "Expected Value" of theft into the negative, effectively deterring it without the manager having to spend money on daily inspections.

---

## Connections

### Related to
- **Mixed Strategy Equilibrium**: The method used to find the threshold.
- **Cheap Talk**: If the manager says "I will inspect today," but doesn't, they lose credibility.

---

## Applications

### Industry Context

**Tax Audits (IRS)**
Real-world problem: The IRS cannot audit every tax return.
How game theory applies: They use an inspection game model. They audit a small percentage of returns based on "Score" (Discriminant Function System). By keeping the audit logic secret and randomized, they create a "Shadow of the Audit" that encourages millions of people to report truthfully even though their individual chance of being audited is $< 1\%$.

**Baggage Checks (Customs)**
Real-world problem: Checking every bag at an airport would stop all travel.
How game theory applies: Customs officers use randomized spot-checks. The "Cost" of being caught (Fine/Jail) is very high, while the "Inspection Frequency" is low. The game theory ensures that for most "Rational Smugglers," the risk is mathematically not worth the reward.

---

## Interview Relevance

### Question Types

**Governance / Risk / Compliance Interviews**
*   "We have 10,000 transactions a day and we can only manually review 100. How do we pick which ones?"
*   *Game Theory Angle*: Mention **Inspection Games**. Don't just pick the "Top 100 highest value" transactions (because then bad actors will just do many small transactions). You must use a **Stratified Random Sample**. You allocate some of your 100 checks to "Random" and some to "High Risk" to ensure that no part of the system is perceived as a "Safe Zone" for violations.
