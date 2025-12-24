## Worked Example: From Complex Haggling to Truthful Reporting

### Problem Statement

A seller and a buyer are haggling over a used bike. 
- **Complex Mechanism**: They play a game where they alternate offers for 5 minutes. If they don't agree, the deal is off. 
- **Equilibrium**: In this game, a buyer who values the bike at $100 will typically start at $40, wait, and eventually pay $70.

Describe the **Direct Mechanism** equivalent to this 5-minute haggling game.

### Solution

**Step 1: Identify the Mapping**
The complex game maps a "Type" (Buyer Value of $100) to an "Outcome" (Price of $70).

**Step 2: Construct the Direct Mechanism**
1.  The Buyer sends a private message to a "Bot" stating their true value ($R$).
2.  The "Bot" knows that in the haggling game, a player with value $R$ would eventually agree to pay $0.7 \times R$.
3.  The Bot automatically sets the price at **$0.7 \times R$** and closes the deal instantly.

**Step 3: Check for Incentive Compatibility**
- If the Buyer tells the truth ($R=100$): They pay $70. (Gain = $30).
- If the Buyer lies ($R=80$): They pay $56. (Gain = $44).
- **Wait!** In this simple bot, the buyer *still* wants to lie! 
- The Revelation Principle says there *exists* a mechanism, but we didn't add the right "incentive constraints." 
- For the revelation principle to work, the Direct Mechanism must match the **equilibrium logic** of the complex game. If in the real world, the seller would have walked away if you bid too low, the Bot must also "refuse the deal" with the same probability as the real seller.

### Answer

The direct equivalent of a complex haggling game is a system where you provide your value, and the system **simulates the entire haggling process** (including the risk of failure) based on your report. If the original game was in equilibrium, you will have no incentive to lie to the Bot.

---

## Connections

### Related to
- **Mechanism Design**: The foundational tool for exploring the design space.
- **Incentive Compatibility**: The property the principle aims to preserve.

### Leads to
- **Myerson-Satterthwaite Theorem**: A proof that shows even with the best mechanism, you can't have perfect efficiency in bilateral trade with private information.

---

## Applications

### Industry Context

**Government Allocation of Resources**
Real-world problem: Allocating housing to low-income families.
How game theory applies: Instead of a complex "first-come, first-served" system that people "game" by lining up at 4 AM, the Revelation Principle suggests a system where people report their needs and location preferences truthfully, and a central algorithm determines the optimal assignment.

**Insurance Claims**
Real-world problem: Reporting the value of stolen goods.
How game theory applies: Adjusters "simulate" a complex investigation. An IC direct mechanism would be one where a truthful report is always the best move because the "fraud detection algorithm" (acting as the complex game) is included in the settlement logic.

---

## Common Pitfalls

### Misconception: "Does this mean the designer should actually be a Bot?"
**Correction**: Not necessarily. The Revelation Principle is a **mathematical convenience**. It tells us that we only need to *study* truthful mechanisms to know what is possible. In the real world, a "complicated" mechanism might be more fun, feel more fair, or be easier to explain to humans than a "truth-telling Bot."
