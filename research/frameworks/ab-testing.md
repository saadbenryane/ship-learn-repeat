# A/B testing and online controlled experiments

**Category:** Measurement and growth · **Era:** 2000s · **Evidence strength:** Strong

*Randomly split real users between versions and let the data decide.*

Back to the [research index](../index.md).

## What it is
Show version A to one random group and version B to another, then compare a pre-chosen metric. Randomization makes the difference causal.

## Origin
Randomized experiments are old. Their large scale use online was led by companies such as Amazon, Microsoft, Google and Bing. Ronny Kohavi led experimentation at Microsoft.

## Loop shape and cycle length
Days to weeks per experiment, many running at once.

## Role of human judgment
Humans choose the metric (the overall evaluation criterion), the hypothesis and the stopping rule, and interpret results.

## Evidence that it works
See [Kohavi on Microsoft experiments](../evidence/kohavi-microsoft-experiments.md): about one third of ideas improve their metric.

## Critiques and failure modes
[Peeking](../critiques/johari-2017-peeking.md) inflates false positives. A narrow metric invites [specification gaming](../evidence/deepmind-specification-gaming.md). Tests polish locally ([hill climbing](../critiques/norman-verganti-2014-hill-climbing.md)).

## How it relates to Ship Learn Repeat
The measurement engine of Learn. Ship Learn Repeat insists the human writes the metric and the stopping rule before the agent runs anything.

## Best real-world or pop culture example
Two versions of a sign-up page, each shown to half the visitors for two weeks.

## Sources
- Kohavi, R., Thomke, S. (2017). The Surprising Power of Online Experiments. *Harvard Business Review*.
- Kohavi, R., Tang, D., Xu, Y. (2020). *Trustworthy Online Controlled Experiments*. Cambridge University Press. [verify]
