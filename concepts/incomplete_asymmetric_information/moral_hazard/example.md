## Worked Example: Moral Hazard in Corporate Bailouts

### Problem Statement

A large bank, **RiskBank**, is considering an investment.
- **Investment A (Safe)**: Returns $1.1 Billion for certain.
- **Investment B (Gambling)**: 50% chance of returning $3 Billion, 50% chance of losing everything ($0).

The bank's shareholders want whichever maximizes expected value.
However, the government has a policy: "If a major bank goes to $0, we will bail them out so they have at least **$0.5 Billion** to prevent a crisis."

How does this policy create **Moral Hazard**?

### Solution

**Step 1: Expected Value without a Bailout**
- EV(Safe) = $1.1 Billion.
- EV(Gambit) = $0.5(3.0) + 0.5(0) = **$1.5 Billion**.
- *Result*: The bank would choose Gambit anyway because it has higher EV. (Wait, let's change the numbers to make it more interesting).

**Step 1 (Revised): Expected Value without a Bailout**
- EV(Safe) = $1.1 Billion.
- EV(Gambit) = $0.3(3.0) + 0.7(0) = **$0.9 Billion**.
- *Result*: Without a bailout, the bank chooses the **Safe** investment.

**Step 2: Expected Value WITH the $0.5B Bailout**
- EV(Safe) = $1.1 Billion.
- EV(Gambit) = $0.3(3.0) + 0.7(0.5) [The Bailout]
- EV(Gambit) = $0.9 + $0.35 = **$1.25 Billion**.
- *Result*: With the bailout, the bank now chooses the **Gambit**.

### Answer

The bailout policy has introduced **Moral Hazard**. The bank's behavior changed *after* the safety net was established. They shifted from a safe project to a risky one because the government is effectively "subsidizing" their losses. This is why "Too Big to Fail" is a core concern for financial regulators.

---

## Connections

### Related to
- **Systemic Risk**: When moral hazard at one firm threatens the whole system.
- **Incentive Alignment**: The government failed to align the bank's incentives with public safety.

---

## Applications

### Industry Context

**Gig Economy (Uber/DoorDash)**
Real-world problem: A driver (Agent) might take a long route to charge the customer more.
How game theory applies: This is moral hazard. Uber solves this by using **Upfront Pricing**. Since the price is locked *before* the ride, the moral hazard is removed—the driver now has an incentive to take the *shortest* route to save time and gas.

**Open Source Software Maintenance**
Real-world problem: A company uses a free open-source library.
How game theory applies: There is moral hazard in maintenance. The company might find a bug but not fix it, expecting someone else in the "Community" to do the work. Because they are insulated from the "cost" of the library failing (they can always switch or let someone else fix it), the library becomes under-maintained (related to the **Tragedy of the Commons**).

---

## Interview Relevance

### Question Types

**FinTech / Banking Interviews**
*   "Why do insurance companies have a maximum coverage limit?"
*   *Answer*: To combat **Moral Hazard**. If you could insure your house for $10 million when it's only worth $1 million, you would have a positive incentive to burn it down. By limiting coverage to market value (or less), they ensure you still have a rational interest in the property's safety.
