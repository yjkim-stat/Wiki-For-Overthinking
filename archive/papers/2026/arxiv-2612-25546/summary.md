<!-- Generated from data/. Do not edit by hand: edits are overwritten on the next render. Put hand-written notes in the wiki instead. -->

# Joint Routing and Reasoning-Budget Optimization for Heterogeneous LLM Services

- **Authors**: Emre Ozbas, Melih Bastopcu
- **Venue**: cs.NI
- **Published**: 2026-12-17
- **Source**: arxiv
- **Link**: <https://arxiv.org/abs/2612.25546>
- **PDF**: <https://arxiv.org/pdf/2612.25546>
- **Topics**: overthinking
- **Relevance score**: overthinking 0.62

## Summary

_Not summarized yet. A task is queued under `data/queue/pending/`._

## Abstract

Large language model (LLM) inference services must balance response quality against the latency caused by reasoning at inference time. We study queueing-aware allocation of reasoning tokens across heterogeneous LLM servers that process several task types. Each server is modeled as an $M/G/1$ queue in which the reasoning-token budget of a query determines both its service time and its response accuracy. We jointly optimize static routing probabilities and the budget of every task type at every server to maximize a utility that weighs average accuracy against mean system time under token and stability constraints. Although the budget problem of a single server is strictly concave, routing changes the task mix and the service-time moments of each server, and the joint problem is nonconvex. We develop an alternating method in which every iterate is feasible and the utility never decreases. For fixed budgets, the routing problem is a sum of quadratic-over-affine ratios that is solved globally by branch-and-bound. For fixed routing, the budget problem separates into strictly concave problems across the servers. In experiments with three reasoning models and six benchmarks, the optimized static policy outperforms random routing and join-the-shortest-queue routing, and its measured utility agrees with the model prediction. In the same experiments, a routing rule that also uses queue-state information achieves a further gain when its budgets are suitably initialized.

---

Record id: `arxiv:2612.25546`
