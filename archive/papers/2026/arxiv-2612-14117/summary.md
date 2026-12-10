<!-- Generated from data/. Do not edit by hand: edits are overwritten on the next render. Put hand-written notes in the wiki instead. -->

# NETSTOP: Network-Aware Test-Time Scaling for LLM Reasoning at the Edge

- **Authors**: Beining Wu, Jun Huang, Liang Dong
- **Venue**: cs.NI
- **Published**: 2026-12-09
- **Source**: arxiv
- **Link**: <https://arxiv.org/abs/2612.14117>
- **PDF**: <https://arxiv.org/pdf/2612.14117v1>
- **Topics**: overthinking
- **Relevance score**: overthinking 0.67

## Summary

_Not summarized yet. A task is queued under `data/queue/pending/`._

## Abstract

Small reasoning models bring test-time scaling to the edge, where accuracy improves with longer reasoning while data remains on device. Yet on a weak embedded accelerator, every reasoning token costs time, while a far more capable frontier model is one call away over a variable-bandwidth link. Existing systems address only part of this problem. Efficient-reasoning methods stop a single model without considering the network, while routers commit each query before its difficulty is revealed. We propose NETSTOP, a network-aware optimal-stopping framework that decides after every reasoning token whether to continue locally, answer, or escalate the partial reasoning trace to a frontier model. NETSTOP measures reasoning progress through information velocity, defined as the rate at which step entropy decreases per token, using logits already produced during decoding. It then applies a bandwidth-adaptive two-threshold rule and a priced coordinator for shared-link contention. On a Jetson testbed, NETSTOP achieves the highest utility across all tested bandwidths, remains within five accuracy points of the frontier model while escalating only 58% of queries, and reduces service-level agreement violations under contention from 88% to 20%. We found that bandwidth not only filters the stopping decision after the fact, but also determines the stopping point itself.

---

Record id: `arxiv:2612.14117`
