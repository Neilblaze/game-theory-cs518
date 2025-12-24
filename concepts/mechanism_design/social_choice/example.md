## Worked Example: The Office Thermostat Paradox

### Problem Statement

Three employees, **Alice**, **Bob**, and **Charlie**, are deciding the temperature for their shared office.
Options: **Hot (H)**, **Warm (W)**, **Cold (C)**.

Preferences:
- **Alice**: $H \succ W \succ C$ (Loves the heat).
- **Bob**: $W \succ C \succ H$ (Prefers a mild office).
- **Charlie**: $C \succ H \succ W$ (Wants it cold, but would rather have it hot than lukewarm).

If they use **Majority Rule** between two options at a time, what happens?

### Solution

**Step 1: Check Warm vs. Cold**
- Alice prefers Warm.
- Bob prefers Warm.
- Charlie prefers Cold.
- **Winner: Warm (2-1)**.

**Step 2: Check Hot vs. Warm**
- Alice prefers Hot.
- Bob prefers Warm.
- Charlie prefers Hot.
- **Winner: Hot (2-1)**.

**Step 3: Check Cold vs. Hot**
- Alice prefers Hot.
- Bob prefers Cold.
- Charlie prefers Cold.
- **Winner: Cold (2-1)**.

### Answer: The Condorcet Paradox

The group prefers **Warm over Cold**, **Hot over Warm**, and **Cold over Hot**. 
There is no "best" temperature. Whoever gets to "set the agenda" (decide which two options to vote on first) wins the result. 
If we vote on Warm/Cold first, then the winner (Warm) vs. Hot, the final result is **Hot**. If we change the order, the result changes.

---

## Connections

### Related to
- **Voting Games**: The practical implementation of social choice.
- **Arrow's Impossibility Theorem**: The proof that these circles are often unavoidable.

### Leads to
- **Borda Count**: A different method (points-based) that helps avoid some paradoxes but violates IIA.

---

## Applications

### Industry Context

**Content Ranking (YouTube/TikTok)**
Real-world problem: A video is loved by Group A, hated by Group B, and slightly liked by Group C. 
How game theory applies: The algorithm must decide if it should maximize "total satisfaction" (Social Welfare) or "minimize the number of people who are angry" (Pareto Optimality).

**Feature Prioritization in Agile**
Real-world problem: Three stakeholders disagree on which feature to build first.
How game theory applies: Using a "Ranked Choice" or "Cumulative Voting" system (where stakeholders can put multiple votes on one item) to surface the most collectively beneficial feature.

---

## Interview Relevance

### Question Types

**Machine Learning / Data Ethics**
*   "If an AI is aggregating feedback from a million people, how do we know if it's being 'fair' to a minority view?"
*   *Solution*: Mention that a single "Average" value is often misleading due to Social Choice paradoxes. You might need to look for "Nash Bargaining" solutions or use "Pluralistic" objective functions.
