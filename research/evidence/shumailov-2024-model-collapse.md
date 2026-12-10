# Shumailov et al. 2024: model collapse

**Evidence strength:** Strong

*Models trained on model output lose the rare parts of reality.*

Back to the [research index](../index.md).

## Claim
Training AI on AI-generated data degrades it over generations.

## Study
Ilia Shumailov and colleagues, *Nature* 631, 755-759, July 2024.

## Method
Theory plus experiments on language models, variational autoencoders and Gaussian mixture models trained recursively on generated data.

## Key findings
Model collapse: the tails of the original distribution disappear first, and later models converge on something with much lower variance that resembles the original little. Keeping a share of original human data reduces the damage. The authors conclude that genuine human data will become more valuable.

## Limits
About training data, not about product decision loops. Applying it to product loops is an analogy.

## Used by
[ai-only-loops](../critiques/ai-only-loops.md)

## Sources
- https://doi.org/10.1038/s41586-024-07566-y
