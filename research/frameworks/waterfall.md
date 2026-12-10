# Waterfall (and Royce's misread paper)

**Category:** Software delivery · **Era:** 1970 · **Evidence strength:** Theory

*The famous foil: a one-pass sequence of phases, drawn by a man who warned against it.*

Back to the [research index](../index.md).

## What it is
Requirements, design, code, test, deploy, in one pass, each phase finished before the next starts.

## Origin
Usually traced to Winston Royce, "Managing the Development of Large Software Systems" (1970). The twist: Royce never used the word waterfall. He drew the one-pass sequence and wrote that it "is risky and invites failure", because testing at the end is the first time reality is experienced instead of analyzed. He then proposed fixes, including doing the job twice: build an early version of the critical parts first, learn from it, then build the real one.

## Loop shape and cycle length
Barely a loop. One long pass, often months or years, with feedback only at the end.

## Role of human judgment
Front loaded. Humans decide everything early, when they know least.

## Evidence that it works
Royce's own paper is the best evidence against the naive version.

## Critiques and failure modes
The naive version fails when requirements are uncertain. The deeper lesson is how a nuanced idea got flattened into a slogan.

## How it relates to Ship Learn Repeat
The cautionary tale. It is what any process becomes when reality gets a vote only at the end. It is also a warning that Ship Learn Repeat could be flattened into a slogan too.

## Best real-world or pop culture example
A team that spends a year on specs and learns in the first week of testing that the core assumption was wrong.

## Sources
- Royce, W. W. (1970). Managing the Development of Large Software Systems. *Proceedings, IEEE WESCON*. https://iihm.imag.fr/blanch/ens/2010-2011/M1/TLI/cours/1970-royce-waterfall.pdf
- Hogarth, S. (2023). Re-reading Royce. https://samhogy.co.uk/2023/07/re-reading-royce/
