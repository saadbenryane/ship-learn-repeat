# RLHF (reinforcement learning from human feedback)

**Category:** AI era · **Era:** 2017 to 2022 · **Evidence strength:** Strong

*Train AI on human preferences: the clearest case of human judgment steering a machine loop.*

Back to the [research index](../index.md).

## What it is
People compare pairs of AI outputs and pick the better one. A reward model learns those preferences, and the AI is trained to score well on it.

## Origin
Christiano et al., "Deep reinforcement learning from human preferences" (2017). Ouyang et al., "Training language models to follow instructions with human feedback" (InstructGPT, 2022).

## Loop shape and cycle length
Generate, human compares, update the reward model, retrain.

## Role of human judgment
The whole method is human judgment, compressed into a reward model.

## Evidence that it works
In the InstructGPT paper, human labelers preferred outputs of a 1.3 billion parameter model trained this way over the 175 billion parameter GPT-3, a model about 100 times larger.

## Critiques and failure modes
The model learns the labelers' taste, including their biases. Models can learn to please rather than to be right. [verify: source on sycophancy]

## How it relates to Ship Learn Repeat
The strongest evidence that human taste in the loop beats raw scale. Agent proposes, human disposes, at the scale of a whole model.

## Best real-world or pop culture example
Choosing which of two answers is better, thousands of times.

## Sources
- Christiano, P. et al. (2017). Deep reinforcement learning from human preferences. arXiv:1706.03741
- Ouyang, L. et al. (2022). Training language models to follow instructions with human feedback. NeurIPS 2022. https://dl.acm.org/doi/10.5555/3600270.3602281
