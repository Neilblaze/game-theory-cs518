## Worked Example: Entry-Deterrence Game

### Problem Statement

An **Incumbent (I)** firm has a monopoly in a city. A **Challenger (C)** is considering entering the market.
- **Stage 1**: Challenger decides to **Enter** or **Stay Out**.
- **Stage 2**: If C enters, the Incumbent decides to **Fight** (Price War) or **Accommodate** (Share the market).

**Payoffs (Challenger, Incumbent)**:
- If C stays out: **(0, 100)**.
- If C enters and I accommodates: **(50, 50)**.
- If C enters and I fights: **(-20, -20)**.

The Incumbent threatens: "If you enter, I will fight you until we both go bankrupt!" 
Should the Challenger believe them?

### Solution

**Step 1: Draw the Game Tree (Reasoning Backward)**
We start at the last decision point: **The Incumbent's move.**
- If the Challenger has already entered, the Incumbent chooses between Accommodate (50) and Fight (-20).
- Since $50 > -20$, the Incumbent's rational move is to **Accommodate**.
- The threat to "Fight" is **Non-Credible**.

**Step 2: The Challenger's Choice**
The Challenger looks forward. They know that if they enter, the Incumbent will accommodate (because the Incumbent is rational).
- Option 1 (Stay Out): 0 points.
- Option 2 (Enter): 50 points (knowing I will Accommodate).
- Since $50 > 0$, the Challenger chooses to **Enter**.

### Answer

The equilibrium is **(Enter, Accommodate)**. 
- The Incumbent's threat is empty because fighting hurts them just as much as it hurts the challenger. 
- Only by **committing** to fight (e.g., by signing a contract that triggers a massive penalty if they share the market) could the Incumbent make their threat credible and keep the monopoly.

---

## Connections

### Related to
- **Subgame Perfect Equilibrium**: The formal name for this type of solution.
- **Credible Threats**: The core strategic lesson here.

---

## Applications

### Industry Context

**Cloud Service Switching (AWS/Azure)**
Real-world problem: A company wants to move their data from AWS to Google Cloud. AWS "threatens" high egress fees.
How game theory applies: This is a sequential game. If the company enters the negotiation ("I am leaving"), AWS must decide whether to waive the fees (Accommodate) or lose the customer entirely and get bad PR (Fight). If the egress fee is just a bluff, a "Rational Challenger" will enter the negotiation anyway.

**Open Source "Forking" (Redis / Terraform)**
Real-world problem: A company takes an open-source project private. The community threatens to "Fork" it (create a free version).
How game theory applies: This is an entry game. If the company believes the community can successfully maintain a fork (has enough units), they might "Accommodate" by offering a more generous license. If they think the fork will fail, they "Fight."

---

## Interview Relevance

### Question Types

**Product Strategy / Leadership Interviews**
*   "A competitor is about to launch a copycat feature. How do you respond?"
*   *Game Theory Angle*: Mention that this is a **Sequential Game**. You are the "Incumbent." Explain that you need to decide if your response (e.g., lowering prices or adding more features) is a "Credible Deterrent." If the response costs you more in engineering resources than the lost revenue from the competitor, it is not a credible threat. Suggest looking for ways to **Commit** to the deterrent early (like pre-announcing a superior version) to prevent the competitor from even starting.
