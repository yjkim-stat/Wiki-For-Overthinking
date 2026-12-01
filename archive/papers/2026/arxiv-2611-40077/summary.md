<!-- Generated from data/. Do not edit by hand: edits are overwritten on the next render. Put hand-written notes in the wiki instead. -->

# Forget Faster, Think Shorter: Efficient Reasoning from Recurrent Memory in Hybrid Language Models

- **Authors**: Md Jueal Mia, M. Hadi Amini
- **Venue**: cs.CL
- **Published**: 2026-12-01
- **Source**: arxiv
- **Link**: <https://arxiv.org/abs/2611.40077>
- **PDF**: <https://arxiv.org/pdf/2611.40077>
- **Topics**: overthinking
- **Relevance score**: overthinking 0.62

## Summary

_Not summarized yet. A task is queued under `data/queue/pending/`._

## Abstract

Large reasoning models often keep thinking after they have reached an answer. Existing methods retrain the model, learn steering directions from curated data, or intervene during decoding. Hybrid language models offer a different route: in their recurrent layers, how fast each head forgets is set by a learned parameter stored in the checkpoint. We ask whether this decay rate affects how long the model reasons. Multiplying every decay rate by one factor $\kappa$ is a one-time checkpoint edit that requires no retraining or decoding change; we selected $\kappa=2$ on a development set (MATH-Dev) and kept it fixed for held-out evaluation. On Qwen3.5 Gated DeltaNet hybrids (2B-9B parameters), reasoning length followed the decay rate in both directions. At $\kappa=2$, thinking fell by 12.2-22.6% on MATH-Dev, by 11.7-18.6% on held-out MATH-500 and by 23.4-38.7% on MATH-Vision (testmini), with no detected loss of accuracy, while slower forgetting ($\kappa<1$) lengthened thinking in every text setting and lowered accuracy in 17 of 18. Accuracy gains, such as 66.5% to 76.0% for the 2B model on MATH-Dev, came mainly from more traces finishing within the budget. In these hybrids, memory decay is thus a simple, training-free control of reasoning length.

---

Record id: `arxiv:2611.40077`
