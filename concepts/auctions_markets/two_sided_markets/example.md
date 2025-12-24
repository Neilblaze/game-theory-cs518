## Worked Example: Pricing a New Game Console

### Problem Statement

A company, **Zeno**, is launching a new gaming console. 
- **Gamers** want the console if there are many games.
- **Developers** will only make games for the console if there are many gamers.

Data:
- Cost to manufacture the console: **$400**.
- Gamers are very price-sensitive. 
- Developers are willing to pay for "Dev Kits" and "Licensing Fees" to reach a large audience.

How should Zeno price the console?

### Solution

**Step 1: The One-Sided Approach (Standard Retail)**
If Zeno prices the console at $450 (making $50 profit):
- Few gamers will buy it because it's expensive and has no games.
- Developers won't build games.
- **Result**: The console fails.

**Step 2: The Two-Sided Market Approach**
Zeno decides to **Subsidize** the gamers. 
- Price the console at **$299** (losing $101 per console).
- This "buys" a massive user base quickly.
- Developers see 10 million gamers and are eager to join.

**Step 3: The "Money Side" Capture**
- Zeno charges developers a **30% royalty fee** on every game sold. 
- If a typical gamer buys 10 games at $60 over the console's life, Zeno makes $18 per game.
- Total Revenue from Games = $180.
- Net Profit = $180 (Game royalties) - $101 (Console subsidy) = **$79**.

### Answer

By treating the console as a **Two-Sided Platform** rather than a product, Zeno maximizes total profit by losing money on one side (the hardware) to make it back on the other (the software ecosystem).

---

## Connections

### Related to
- **Network Effects**: The reason the subsidy works.
- **Adverse Selection**: Why platforms need "Review systems" to ensure side B won't get scammed by side A.

### Leads to
- **Winner-Take-All**: Because of network effects, two-sided markets often lead to monopolies (e.g., Google for Search, Amazon for Retail).

---

## Applications

### Industry Context

**Uber (Dynamic Pricing)**
Real-world problem: Not enough drivers on a rainy Saturday.
How game theory applies: Uber raises prices for riders (**Money side**) and passes that money to drivers (**Subsidy side**) to entice them to "get on the road." This balances the two-sided market in real-time.

**Credit Cards (Amex)**
Real-world problem: Getting stores to accept a high-fee card.
How game theory applies: Amex offers better perks (Subsidizes) high-income individuals. Merchants (Money side) pay the high merchant fee because they want access to those "Big Spender" individuals.

---

## Interview Relevance

### Question Types

**Strategy / BizOps Interviews**
*   "We want to start a 'Tinder for Tutors.' Which side should we charge? The tutors or the students?"
*   *Game Theory Angle*: Identify the **Subsidy Side**. Students are usually the constrained resource (tutors are plenty, students are hard to find/convince). You should probably offer free trials to students and charge tutors a "Commission" on successful matches.
