# DECOMPOSITION — the task in named parts, before any code

**Task:** given the shop, obtain an ordering policy by each of three routes (order-up-to sweep,
value iteration, Q-learning), score all three by one rule, see what changes when one condition
of the shop changes, and recommend one route in writing.

Notation: S = 11 stock levels (0..10), A = 11 order sizes (0..10). An order is legal if
stock + order ≤ 10.

## 1. The subproblems

| # | Subproblem | What it does |
|---|---|---|
| S1 | Shop model | Turns the shop parameters into a transition table, an expected-reward table, a legal-order mask and a simulator. Supplied in `lab07_core.py`; I do not change it. |
| S2 | Scoring rule | Gives one number per policy: exact expected discounted return from stock 5 in an endless shop, γ = 0.95. Regret = optimum − score. |
| S3 | Route A: order-up-to sweep | Tries every rule "order up to L" (L = 0..10) in simulation and keeps the level with the best mean return. |
| S4 | Route B: value iteration | Repeats the Bellman optimality backup on the full model until values stop moving, then acts greedily. My part: `bellman_backup`. |
| S5 | Route C: Q-learning | Learns Q(stock, order) from simulated days only, with ε-greedy choice among legal orders. My part: `epsilon_greedy`, `q_update`. |
| S6 | Comparison harness | Runs the three routes on the same shop and seeds and puts score, regret and cost (days, backups, time) in one table. |
| S7 | Condition change | Adds a fixed delivery fee K per order, chooses one K, and repeats S1–S6 on the changed shop. |
| S8 | Equal-budget test | Gives Q-learning and the sweep the same number of days and compares their regret. |
| S9 | Justification | Turns the tables into a recommendation: which route, for which manager, when it reverses, limits. |

**Complete and no overlap.** Each phrase of the task maps to exactly one part: "obtain a policy by
three routes" → S3, S4, S5; "score by one rule" → S2 (S6 only collects the scores); "one condition
changes" → S7; "recommend in writing" → S9. S1 is the shared input of all of them, and S8 is the
cost question that S9 needs ("for which manager"). A reader can check this by ticking off the task
sentence word by word: every part is used once.

**Why not fewer parts.** S2 could be merged into each route, but then a route would grade itself
(see section 3). S7 and S8 could be one "experiments" part, but they change different things: S7
changes the shop, S8 changes the budget of experience. Keeping them apart means a result can be
traced to one cause.

## 2. Inputs, outputs and data flow

| # | Input | Output |
|---|---|---|
| S1 | `ShopParams` (price, unit cost, holding cost, shortage cost, demand probabilities, capacity 10, start stock 5, fee K) | `p_next` float (A, S, S) = (11, 11, 11), rows sum to 1; `reward` float (S, A); `mask` bool (S, A); simulator `env` (reset/step, 100-day episodes) |
| S2 | `policy` (table S × A, each row a distribution over legal orders), `params`, `gamma` | `score`: float, tenge |
| S3 | `env`, `n_episodes`, `seed` | best level L (int), its `policy` |
| S4 | `p_next`, `reward`, `mask`, `gamma`; `bellman_backup(p_next, reward, mask, v (S,), gamma) → q (S, A)` | optimal `policy`; its score is the **optimum** |
| S5 | `env` and `mask` only (never `p_next` or `reward`), `n_steps` days, `seed`, α = 0.5 (halves every 50 visits of a pair), ε = 0.2; `epsilon_greedy(q, state, ε, mask, rng) → order`; `q_update(q, s, a, r, s2, α, γ, mask)` changes `q[s, a]` in place | greedy `policy` from `q` (S, A) |
| S6 | the three routes, seeds 0–9, S2 | table: mean / sd / min / max score, regret, days, backups, seconds |
| S7 | list of fees K → one chosen K | regret of the best order-up-to rule per K; S6 table at the chosen K |
| S8 | day budgets 1,000 … 100,000 | Q-learning regret vs sweep regret at equal days |
| S9 | tables from S6–S8, lecture principles | `results.json`, `JUSTIFICATION.md` |

**Data flow (order to follow):**
1. `ShopParams` → S1 → `p_next`, `reward`, `mask`, `env`.
2. `p_next`, `reward`, `mask` → S4 → optimum policy.
3. `env` → S3 → policy; `env` + `mask` → S5 → policy.
4. Every policy → S2 → score; regret = S4 score − score.
5. S2–S5 over seeds → S6 table.
6. Change K in `ShopParams` → repeat steps 1–5 → S7.
7. S3 and S5 with fixed day budgets → S2 → S8.
8. S6 + S7 + S8 → S9.

**Can each part be built alone?** Yes. The only contract between parts is the shapes above and
the policy table. S2 does not care which route made the policy.

**When input is wrong or the result is not usable:**
- S4: if `bellman_backup` returns the wrong shape or a non-finite value on a legal order, the run
  stops with an error. If values still move after 10,000 sweeps, it stops with an error instead
  of returning a policy that has not converged. My backup must pass `check_bellman_backup` first.
- S5: Q holds −∞ on illegal orders, and `epsilon_greedy` only draws from `mask[state]`, so an
  illegal order is never chosen. Pairs that were never visited keep Q = 0; the result is still a
  legal policy, just possibly a bad one, and the score shows that. Must pass `check_q_learning`.
- S2: a policy that puts weight on an order that does not fit is rejected with an error, so no
  route can score an illegal policy.
- S3: when two levels are close, noise can make the sweep pick the wrong one; this is reported
  as regret, not hidden.

## 3. Constraints, assumptions and the reason for the split

**Constraints:**
- All parts: same shop, γ = 0.95, start stock 5, seeds 0–9. I do not edit `lab07_core.py` or
  change α, ε, the half-life.
- S2: the same scorer for every route; exact, not simulated, so scoring adds no noise.
- S3 may use only simulated returns, and only rules of the form "order up to L".
- S4 may use the full model (P and R).
- S5 may use only experience from the simulator, never P or R; legal orders only; at the 100-day
  cut it still bootstraps from the next stock (truncation, not termination: the shop goes on).
- S7: K is chosen from the fee table by a rule written before the final comparison: the smallest
  fee where the best order-up-to rule loses clearly.
- S8: both routes get the same number of days.
- S9: every number quoted must be printed by my notebook.

**Assumptions and where they matter:**
- Demand is the same distribution every day and days are independent (S1, all routes).
- Zero lead time, unmet demand is lost (S1).
- The endless shop with γ = 0.95 is a fair stand-in for the 100-day shop (S2; the notebook
  prints the gap).
- Without a fee, the best rule has the form "order up to L" (S3). With a fee this should break,
  because each delivery costs the same however big it is, so ordering in larger, rarer batches
  pays; that is why I expect S7 to hurt route A.
- 100,000 days is enough for Q-learning to visit every legal pair many times (S5).

**Why this split.** Every route is a separate box with the same output (a policy), so routes can
be swapped and judged by one scorer. Scoring is separate from learning, so no route grades
itself. Value iteration uses the full model, so it is both a route and the reference optimum. The
fee change and the budget test reuse the same boxes; only one input changes each time.

**Rejected alternative split.** Split by "planning vs learning" and let each route report its own
measure: the sweep its mean simulated return, Q-learning its average reward during training,
value iteration V(5). I rejected it because these numbers are not on the same scale: training
reward includes the cost of exploration, simulated means are noisy, and each route would be
judging itself. One shared exact scorer gives regrets that can be compared directly.

**The assumption that would hurt most if wrong:** that the model (P, R) matches the real shop. The
optimum and every regret are measured against value iteration on that model. If real demand
differs, value iteration finds the best policy for the wrong shop, and the regret numbers say
nothing about the real one. Routes that learn from experience (Q-learning, the sweep) would be
hurt less, because they learn from the shop itself.
