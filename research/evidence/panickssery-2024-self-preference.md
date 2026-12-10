# Panickssery et al. 2024: AI judges favor themselves

**Evidence strength:** Moderate

*LLM evaluators recognize and prefer their own outputs.*

Back to the [research index](../index.md).

## Claim
When an AI grades AI work, it is biased toward its own.

## Study
Arjun Panickssery, Samuel Bowman and Shi Feng, "LLM Evaluators Recognize and Favor Their Own Generations", NeurIPS 2024.

## Method
Tested GPT-4, GPT-3.5 and Llama 2 on recognizing and rating their own summaries versus others.

## Key findings
Models can recognize their own output and rate it higher than others', even when humans see only modest quality differences. Fine-tuning for better self-recognition increased self-preference.

## Limits
Summarization tasks. The authors treat the causal link as evidence, not full proof.

## Used by
[ai-only-loops](../critiques/ai-only-loops.md), [evals-driven-development](../frameworks/evals-driven-development.md)

## Sources
- https://arxiv.org/abs/2404.13076
