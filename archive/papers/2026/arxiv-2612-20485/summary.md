<!-- Generated from data/. Do not edit by hand: edits are overwritten on the next render. Put hand-written notes in the wiki instead. -->

# One Concept, Three Vectors: How the Contrast Format Shapes Activation Steering

- **Authors**: Shuhe Wang, Yulia Otmakhova, Jey Han Lau, Eduard Hovy
- **Venue**: cs.CL
- **Published**: 2026-12-15
- **Source**: arxiv
- **Link**: <https://arxiv.org/abs/2612.20485>
- **PDF**: <https://arxiv.org/pdf/2612.20485>
- **Topics**: overthinking
- **Relevance score**: overthinking 0.62

## Summary

_Not summarized yet. A task is queued under `data/queue/pending/`._

## Abstract

A steering vector is as good as the contrastive prompts it is constructed from, but how those prompts are designed is rarely treated as a choice in its own right. We compare three contrast formats on the same source-target concept pairs: multiple-choice questions (MCQ), which varies a committed answer label; the Hangman format, which varies a list of related words; and Winograd-style contrasts, which we introduce, where the two prompts differ only in one event-structural variable such as the agent or the order of two compared entities. Across three lexical steering tasks (causal attribution, comparative magnitude and negation), we find that Winograd vectors generally perform the best in both steering success and minimal damage to unrelated contexts. To understand their nature, we experiment with sparse-autoencoders and a counterfactual completion metric, and find that all three vectors encode the core concept but each adds a component of its own: relational for Winograd, lexical for Hangman and an answer-label format for MCQ. Given these results, we suggest treating the contrast formats as a deliberate design choice, as they encode different signals that will be passed on to the steering vectors. The dataset and code can be found at https://github.com/ShuheWang1998/oneconcept_threevectors

---

Record id: `arxiv:2612.20485`
