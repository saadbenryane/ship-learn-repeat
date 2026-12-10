# Evals-driven development

**Category:** AI era · **Era:** 2024 · **Evidence strength:** Practitioner

*Write tests for AI output (evals) first, then iterate on prompts and models against them.*

Back to the [research index](../index.md).

## What it is
For AI products, define evaluations: quick assertions, human and model review of real traces, and later A/B tests. Iterate against the evals.

## Origin
Popularized by practitioners such as Hamel Husain, "Your AI Product Needs Evals" (March 29, 2024).

## Loop shape and cycle length
Minutes to days.

## Role of human judgment
Writing the eval is writing down taste. Reviewing real traces by hand keeps the eval honest.

## Evidence that it works
Practitioner reports.

## Critiques and failure modes
An LLM judge can prefer its own style. See [self-preference](../evidence/panickssery-2024-self-preference.md).

## How it relates to Ship Learn Repeat
Evals are the human disposes step, written down so the agent can check against it. They are the test-first idea from [XP](extreme-programming.md) for AI.

## Best real-world or pop culture example
A support bot with 200 real questions and the answers a human expert would accept. [illustrative]

## Sources
- Husain, H. (2024). Your AI Product Needs Evals. https://hamel.dev/blog/posts/evals/index.html
