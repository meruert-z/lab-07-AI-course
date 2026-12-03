# JUSTIFICATION — which route, and why

All numbers come from my run of `lab07_three_routes.ipynb` (also in `results.json`): γ = 0.95,
seeds 0–9, score = exact discounted return from stock 5 in the endless shop, regret = optimum − score.

## 1. What was held identical

(Dimension: Correct Application of the Candidate Strategies.)

I wrote `bellman_backup`, `epsilon_greedy` and `q_update`. The shop, the drivers, the sweep and the
scorer were supplied in `lab07_core.py` and I did not change them. Both checks passed. They test the
backup against the shop rules (v = 0, constant v, uneven v), that only legal orders are chosen, that
ε works, and that one update gives the right number. They do not test whether learning actually
reaches a good policy.

The shop, γ, the seeds and the scorer were the same for all routes (cells 3, 12, 17). The days were
not: value iteration used 0 days but the full model, the sweep 33,000, Q-learning 100,000. In Part 4c
the sweep needs at least 2 episodes, so at 1,000 days it really used 2,200.

## 2. Why each route behaves as it does

(Dimension: Grounding in Computational Principles.)

**Value iteration** uses the Bellman optimality equation. With γ < 1 each sweep makes the error
smaller, so it must converge to the optimum. It did: 386 sweeps, 0.01 s, score 8,460.2, and with the
fee it still found the optimum 7,123.3, because it looks at all policies. It stops working when the
transition table is unknown or wrong, or when the state space is too big.

**The order-up-to sweep** only searches rules "order up to L". Without a fixed cost this kind of rule
is optimal, so I expected zero regret, and got it: value iteration's own policy was "order up to 4
when stock ≤ 3" and the sweep picked level 4 on every seed. With a delivery fee it is better to order
less often in bigger batches. At K = 100 the best policy was "order up to 5 when stock ≤ 2", which the
sweep cannot express. So it has a floor: regret 352.1 at both 30,000 and 100,000 days. More data does
not help.

**Q-learning** learns the same Bellman equation from single days, without the table. It needs many
visits to every (stock, order) pair. With the fee it did much better than the sweep (regret 81.8 vs
352.1), but it needs a lot of days: regret 844.1 at 1,000 days, 136.0 at 10,000, 81.1 at 30,000, and
it stopped improving (81.8 at 100,000), because the step size gets small and high stock levels are
rarely visited. It stops being useful when days are few or expensive, or when demand changes over time.

## 3. What was measured

(Dimension: Empirical Evidence for the Choice.)

Settings: Q-learning α = 0.5 (halves every 50 visits), ε = 0.2, 100,000 days; sweep 30 episodes per
level; 10 seeds. Running the notebook again gives the same numbers.

| shop | optimum | sweep regret (sd) | VI regret | Q-learning regret (sd) |
|---|---|---|---|---|
| no fee | 8,460.2 | 0.0 (0.0) | 0.0 | 39.2 (41.5) |
| fee K = 100 | 7,123.3 | 352.1 (0.0) | 0.0 | 81.8 (86.7) |

Equal days with K = 100 (mean regret): 1,000 days Q 844.1 vs sweep 370.9; 3,000 days 330.4 vs 370.9;
10,000 days 136.0 vs 370.9; 30,000 days 81.1 vs 352.1; 100,000 days 81.8 vs 352.1.

I chose K = 100 because it is the smallest fee in the 4a table where the order-up-to rule clearly
loses. At K = 50 its regret is only 54.3, close to Q-learning's own spread (sd 41.5), so that test
could not separate the routes.

I compare regret, not score, because the optimum is different in the two shops (8,460.2 vs 7,123.3).
I use the same seeds so every route sees the same demand, and a difference comes from the route,
not from luck.

## 4. The choice, and what would reverse it

(Dimension: Defence of the Selected Solution.)

I recommend **value iteration** for a manager who knows the costs and the demand distribution (it can
be estimated from past sales). It needs 0 days of experience, ran in 0.02 s and had regret 0.0 in both
shops. The sweep lost 352.1 with the fee, and Q-learning lost 81.8 after 100,000 days. For a real shop
one day of experience is one real day of trading, so needing tens of thousands of days is not
practical.

Other cases:
- Demand unknown and no fee: the sweep is enough (regret 0.0).
- Demand unknown, a fee, and a large budget (30,000+ days, e.g. a simulator): Q-learning. At 30,000
  days even its worst seed (233.2) beat the sweep (352.1).
- Demand unknown, a fee, and a small budget (~1,000 days): the sweep (370.9 vs 844.1).
- The model is probably wrong, or the state space is large: value iteration loses its advantage.

## 5. What this comparison cannot settle

(Dimension: Limits and Sensitivity of the Conclusion.)

There were only 10 seeds, one shop and one fee in the full comparison, and I did not vary α, ε or
the half-life. Some differences are within the spread: on the no-fee shop Q-learning's regret 39.2 is
smaller than its sd 41.5; 81.1 vs 81.8 at 30,000 and 100,000 days is no real change; at 3,000 days
Q-learning (330.4) is not reliably better than the sweep (370.9), since its sd is 286.2. The score
also ignores the money lost while Q-learning explores, and value iteration was given the true model.

Next I would run value iteration with a demand distribution estimated from limited data against
Q-learning with the same days, and use more seeds. So my recommendation holds only if the manager's
model is close to correct, and "Q-learning beats the sweep" holds only for large budgets.

## 6. AI-use declaration

I used Claude (Anthropic) as an assistant in this lab, and I directed and checked the work at every
step. I planned the order of work from the README (decomposition first, then the notebook, then this
file). I asked Claude to draft the decomposition text, the code for the three functions and a first
draft of this justification. I then ran the whole notebook myself in Colab, top to bottom, confirmed
that both checks passed, and read every output.

I made the decisions: I kept K = 100 after looking at the fee table, I compared every number in this
document with my own outputs and `results.json`, and I asked for parts that were too long or
unclear to be shortened and simplified. I did all the commits myself and checked the final repository.

I understand the ideas behind the results (why the Bellman backup converges, why a delivery fee breaks
the order-up-to rule, why Q-learning needs many days) and can explain them. The submitted work is
my responsibility.
