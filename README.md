# Magic Kingdom — Personalized Route Optimization

**🏰 Try the planner: [semi-entirety.github.io/Magic-Kingdom-Optimization](https://semi-entirety.github.io/Magic-Kingdom-Optimization/)**

Plan a day at Magic Kingdom that collects as much *personal enjoyment* as possible within a time window, given time-varying queues, Lightning Lane passes, and a visitor's own preferences.

- [`report/Magic_Kingdom_Route_Optimization_Report.pdf`](report/Magic_Kingdom_Route_Optimization_Report.pdf) — the final report (AM 115 individual project)
- `DisneyRouteOptimization.ipynb` — the full model, the optimizer, and the sensitivity analyses
- `index.html` — an interactive web version of the route optimizer

## Problem

We model the park as a graph of attractions (coordinates estimated from the 2026 park map, edge weight = walking time) and solve a **time-dependent orienteering problem**:

> Choose an ordered route of attractions that maximizes total preference score, subject to the visitor's start/end time.

Each visitor has:

- a **preference score** `p(i) ∈ [0, 1]` for each attraction
- a **time window** `[t_start, t_end]`
- a **Lightning Lane (LL) budget**
- **revisits**: the top-5 attractions can be ridden up to 3 times, with diminishing returns
  `score(i, k) = p(i) · α^k` (k = number of earlier visits, default α = 0.5)

## Model components

**1. Dynamic wait times.** Each attraction has an hourly wait profile: rising after open, peaking midday, dipping at dinner, rising again in the evening. The wait when you arrive at time *t* is drawn from
`wait(i, t) ~ N(μ(i, h(t)), σ(i, h(t)))`, clipped to `[0, 3μ]`. Attractions covered by a Lightning Lane pass have little or no wait.

**2. Time propagation.** Wait time is computed at the *actual arrival time*, so the order of the route matters:

```
t_{j+1} = t_j + wait(v_j, t_j) + ride(v_j) + walk(v_j, v_{j+1})
```

**3. Lightning Lane selection.** Before routing, we enumerate every LL option that fits the budget (Individual LL for Seven Dwarfs / TRON, or a Multi-Pass covering any 3 eligible rides). Each bundle is scored by the expected queue time it saves on attractions the visitor cares about, and the best bundle is picked.

## Algorithm

**Greedy baseline.** At each step, go to the feasible attraction with the best *score per minute*:

```
ratio = p(i) · α^k / (walk + wait + ride)
```

It's fast, but short-sighted: it can't give up a little now to gain more later (for example, riding a popular ride early before its queue peaks).

**Beam search (main method).** Keep the best `B` partial routes (default B = 200). At each step:

1. Extend every route in the beam by every feasible next attraction. A move is feasible if it finishes before `t_end` and stays under the visit cap.
2. Rank each new partial route with
   `priority(s) = R(s) + λ · V̂(s)`
   where `R(s)` is the score collected so far and `V̂(s)` is a look-ahead: the score the greedy policy would still collect from state `s`, using mean wait times. The default is λ = 0.8.
3. Keep the top-B routes and repeat until no route can be extended. Return the best complete route seen. Ties go to the longer route.

Using greedy as the look-ahead lets beam search avoid routes that look good now but leave the rest of the day poorly placed.

**Result (sample visitor, 9-hour window, $40 LL budget):**

| Method | Score | Attractions |
|---|---|---|
| Greedy | 8.075 | 14 |
| Beam search | **9.525** | 16 |

Beam search scores **+18%** over greedy.

## Sensitivity analysis

The notebook also tests how robust the solution is:

- **Beam width B and decay α**: effect on solution quality
- **Preference structure**: all-zero, uniform, sparse, and winner-take-all preferences. With uniform preferences the model reduces to a "maximize ride count" heuristic.
- **Wait-time noise**: each route is replayed 300 times (Monte Carlo) with fresh wait-time draws, and σ/μ is swept from 0 to 1.2. Beam search beats greedy in nearly 100% of replays.
- **Time budget**: `t_end` from 4 h to 12 h, to find where extra time stops helping
- **Look-ahead weight λ**

The report covers the full formulation, the results, and the model's limitations.

## Running

```bash
pip install numpy networkx matplotlib
jupyter notebook DisneyRouteOptimization.ipynb
```

Set your preferences in `custom_prefs`, your LL budget in `LL_BUDGET`, and the time window in `VisitorProfile` (Section 10), then run all cells.
