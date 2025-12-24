## Worked Example: Dividing Startup Equity Using Shapley Value

### Problem Statement

Three co-founders (**Alice**, **Bob**, **Charlie**) are starting a company.
- **Alice** (CEO): Can generate $50k in revenue alone.
- **Bob** (CTO): Can generate $30k in revenue alone.
- **Charlie** (Designer): Can generate $20k in revenue alone.

When they work together:
- Alice + Bob: $100k
- Alice + Charlie: $80k
- Bob + Charlie: $60k
- Alice + Bob + Charlie: $150k

How should they split the equity using the **Shapley Value**?

### Solution

The Shapley Value calculates each person's **Average Marginal Contribution** across all possible orderings of coalition formation.

**Step 1: List All Orderings (Permutations)**

There are $3! = 6$ possible orderings:

1. **A → B → C**: 
   - A joins empty: contributes $50k
   - B joins {A}: contributes $100k - 50k = $50k
   - C joins {A,B}: contributes $150k - 100k = $50k

2. **A → C → B**:
   - A joins empty: contributes $50k
   - C joins {A}: contributes $80k - 50k = $30k
   - B joins {A,C}: contributes $150k - 80k = $70k

3. **B → A → C**:
   - B joins empty: contributes $30k
   - A joins {B}: contributes $100k - 30k = $70k
   - C joins {A,B}: contributes $150k - 100k = $50k

4. **B → C → A**:
   - B joins empty: contributes $30k
   - C joins {B}: contributes $60k - 30k = $30k
   - A joins {B,C}: contributes $150k - 60k = $90k

5. **C → A → B**:
   - C joins empty: contributes $20k
   - A joins {C}: contributes $80k - 20k = $60k
   - B joins {A,C}: contributes $150k - 80k = $70k

6. **C → B → A**:
   - C joins empty: contributes $20k
   - B joins {C}: contributes $60k - 20k = $40k
   - A joins {B,C}: contributes $150k - 60k = $90k

**Step 2: Calculate Average Marginal Contribution**

**Alice's contributions**: $50k, $50k, $70k, $90k, $60k, $90k
- Average = $(50 + 50 + 70 + 90 + 60 + 90) / 6 = 410 / 6 ≈ **$68.33k**

**Bob's contributions**: $50k, $70k, $30k, $30k, $70k, $40k
- Average = $(50 + 70 + 30 + 30 + 70 + 40) / 6 = 290 / 6 ≈ **$48.33k**

**Charlie's contributions**: $50k, $30k, $50k, $30k, $20k, $20k
- Average = $(50 + 30 + 50 + 30 + 20 + 20) / 6 = 200 / 6 ≈ **$33.33k**

**Step 3: Verify**
Total = $68.33k + $48.33k + $33.33k = **$150k** ✓

### Answer

**Equity Split**:
- **Alice**: 45.5% ($68.33k / $150k)
- **Bob**: 32.2% ($48.33k / $150k)
- **Charlie**: 22.2% ($33.33k / $150k)

This is "fair" because it accounts for each person's value both individually and in combination with others. Alice gets the most because she's valuable alone AND creates the most synergy with the team.

---

## Connections

### Related to
- **Coalitional Games**: The framework where Shapley Value is defined.
- **Fairness**: Shapley Value satisfies axioms of fairness (Efficiency, Symmetry, Null Player, Additivity).

### Leads to
- **Voting Power**: Shapley-Shubik index measures political power in voting systems.
- **SHAP Values**: The ML explainability method is based on Shapley Values.

---

## Applications

### Industry Context

**Machine Learning (SHAP Explanations)**
Real-world problem: Which features contributed most to a model's prediction?
How game theory applies: Treat each feature as a "Player." The "Coalition Value" is the model's accuracy when using a subset of features. SHAP (SHapley Additive exPlanations) uses Shapley Values to fairly attribute the prediction to each feature.

**Cost Allocation (Airport Runway)**
Real-world problem: Three airlines share a runway. Small planes need 1km, medium planes need 2km, large planes need 3km. The runway costs $3M to build.
How game theory applies: Use Shapley Value to determine how much each airline should pay. The large airline doesn't pay the full $3M because the smaller airlines also benefit from the runway.

---

## Interview Relevance

### Question Types

**Product / Strategy Interviews**
*   "Three teams collaborated on a feature that increased revenue by $1M. How do you allocate the bonus?"
*   *Game Theory Angle*: Use **Shapley Value**. Calculate each team's marginal contribution in all possible orderings. This prevents the "Last Mover" from claiming all the credit and ensures teams that enabled others are fairly rewarded.

**Data Science Interviews**
*   "Explain how SHAP values work."
*   *Game Theory Answer*: "SHAP is based on the Shapley Value from cooperative game theory. For each feature, we calculate its average marginal contribution to the model's prediction across all possible subsets of features. This gives a fair attribution that satisfies mathematical axioms of consistency."
