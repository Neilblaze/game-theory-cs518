## Worked Example: The Warranty Signal

### Problem Statement

A startup, **NeoAuto**, is launching a new electric vehicle.
- The car is either **High Reliability (H)** or **Low Reliability (L)**.
- Only NeoAuto knows the true reliability (type).
- Consumers believe it's $H$ with 50% probability.
- Consumers will pay **$50,000** for an $H$-car and **$30,000** for an $L$-car.

NeoAuto can choose to offer a **5-Year Warranty**.
- The cost of servicing the warranty is **$2,000** for an $H$-car (rarely breaks).
- The cost of servicing the warranty is **$15,000** for an $L$-car (frequent repairs).

1. Can a **Separating Equilibrium** exist?
2. What happens if NeoAuto offers no warranty?

### Solution

**Step 1: Check if the L-type wants to mimic H**

If the L-type offers a warranty and mimics the H-type:
- Revenue increases from $30K to $50K (Gain: **$20K**).
- Cost of warranty is **$15K**.
- Net Gain: $20K - $15K = **$5K**.
- Since the gain is positive, the L-type **will** mimic the H-type if the H-type tries to use a warranty to separate.

**Step 2: Check if this creates a "Pooling Equilibrium"**

If both types offer a warranty:
- Consumers learn nothing. They pay the average value: $0.5(50K) + 0.5(30K) = **$40,000**.
- H-type Profit: $40K - $2K = **$38,000**.
- L-type Profit: $40K - $15K = **$25,000**.
- Without a warranty, the L-type gets $30,000. So the L-type actually prefers NOT offering a warranty if it leads to pooling at $40K.

**Step 3: Finding the threshold**

For a signal to be effective, the price difference ($\Delta P$) must be:
$$Cost(H) < \Delta P < Cost(L)$$
In this case: $2,000 < 20,000 < 15,000$. 
Wait, $20,000$ is NOT less than $15,000$. This means the incentive to "cheat" is too high.

### Answer

In this specific scenario, a **Separating Equilibrium does not exist** because the price premium ($20,000) is greater than the cost of lying ($15,000) for the L-type. The market will likely collapse into a **Pooling Equilibrium** where consumers pay a lower average price, and high-quality manufacturers are underpaid.

---

## Connections

### Related to
- **Asymmetric Information**: The reason the game exists.
- **Pooling Equilibrium**: The outcome when signals aren't costly enough.

### Leads to
- **Adverse Selection**: If high-quality firms leave the market because they can't signal, only "lemons" remain.

---

## Applications

### Industry Context

**Venture Capital**
Real-world problem: A founder (Sender) claiming their startup will be a unicorn.
How game theory applies: VCs look for "Costly Signals" like the founder quitting a high-paying job or investing their own life savings. "Talk is cheap," but loss of a $500k salary is a signal of true belief.

**E-commerce**
Real-world problem: Sellers on Amazon using badges like "Amazon's Choice."
How game theory applies: If the badge is easy to get (cheap), it means nothing. If it requires a 99% satisfaction rate (costly for bad sellers), it becomes a credible signal.

---

## Interview Relevance

### Question Types

**Product Management Interviews**
*   "We want to add a 'VIP' badge to users. What criteria should we use?"
*   *Game Theory Angle*: If you make the criteria too easy, everyone is a VIP (Pooling), and the signal is worthless. You must make it "costly" (in time, engagement, or money) so it truly separates high-value users.
