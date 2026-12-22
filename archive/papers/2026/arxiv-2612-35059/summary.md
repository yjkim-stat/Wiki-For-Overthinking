<!-- Generated from data/. Do not edit by hand: edits are overwritten on the next render. Put hand-written notes in the wiki instead. -->

# PAP-ACE: Intra-Round Early Stopping for Token-Efficient Reasoning in Search Agents

- **Authors**: Enbo Wang, Xinpeng Liu, Bing Xu, Hailong Cao, Conghui Zhu, Tiejun Zhao, Muyun Yang, Wenhao Jiang
- **Venue**: cs.CL
- **Published**: 2026-12-21
- **Source**: arxiv
- **Link**: <https://arxiv.org/abs/2612.35059>
- **PDF**: <https://arxiv.org/pdf/2612.35059v1>
- **Topics**: overthinking
- **Relevance score**: overthinking 0.70

## Summary

_Not summarized yet. A task is queued under `data/queue/pending/`._

## Abstract

Reasoning models can spend very different numbers of tokens planning tool calls on the same tasks. A stopping rule that saves tokens on a model prone to overthinking may interrupt useful reasoning on a more concise model. We introduce PAP-ACE (Periodic Action Probing with Agreement and Cross-Entropy), a training-free rule that probes the complete next action at regular token intervals within each round. When consecutive proposals agree, PAP-ACE uses mean token-level cross-entropy to assess the model's current certainty and the stability of its preference. We use the same interval and threshold on Qwen3.5-9B and gpt-oss-20b across six question answering benchmarks. PAP-ACE improves macro F1 over native reasoning on both models while reducing generation by 70.8% and 30.5%, respectively. Of the six adaptive policies evaluated, only PAP-ACE lies on the F1--token Pareto frontier on both models. It also achieves the lowest mean latency among adaptive methods on both models.

---

Record id: `arxiv:2612.35059`
