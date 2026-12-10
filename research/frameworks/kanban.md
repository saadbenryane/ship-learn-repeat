# Kanban (Toyota and the Kanban Method)

**Category:** Software delivery · **Era:** 1940s and 2007 · **Evidence strength:** Moderate

*Make work visible on a board, limit work in progress, and pull new work only when there is room.*

Back to the [research index](../index.md).

## What it is
Two related things. At Toyota, kanban are signal cards: a downstream step pulls parts from upstream only when it needs them. In knowledge work, the Kanban Method uses a board with columns for each state of work, explicit WIP (work in progress) limits on columns, and pull: new work starts only when capacity opens. Little's Law links the averages: WIP equals throughput times lead time, so cutting WIP cuts lead time.

## Origin
Toyota named its WIP limiting systems kanban systems. David J. Anderson applied WIP limited pull to software teams at Microsoft and Corbis. The Kanban Method was named in 2007 and his book *Kanban: Successful Evolutionary Change for Your Technology Business* came out in 2010.

## Loop shape and cycle length
Continuous flow rather than fixed sprints. The improvement loop is regular review of flow metrics such as lead time and throughput.

## Role of human judgment
Humans set the WIP limits and the policies, and use the board to spot where work gets stuck.

## Evidence that it works
Little's Law is a mathematical result for stable flow systems. Lead time reduction from WIP limits is well documented in practitioner cases. [verify: controlled studies]

## Critiques and failure modes
Boards without WIP limits are just to-do lists. Reinertsen notes Toyota's rules were tuned for repeatable tasks, while product work has varied task sizes and delay costs.

## How it relates to Ship Learn Repeat
When agents make starting work nearly free, WIP explodes. Kanban's WIP limit is the antidote: few experiments in flight, each one finished and learned from. Ship less, learn faster.

## Best real-world or pop culture example
A supermarket shelf, which inspired Toyota: shelves are refilled only as customers take items. [verify: supermarket origin story]

## Sources
- Anderson, D. J. (2010). *Kanban: Successful Evolutionary Change for Your Technology Business*. Blue Hole Press.
- Anderson, D. J. A Brief History of Kanban for Knowledge Work. https://djaa.com/brief-history-kanban-knowledge-work/
- Anderson, D. J. Revisiting the Principles and General Practices of the Kanban Method. https://djaa.com/revisiting-the-principles-and-general-practices-of-the-kanban-method/
- Essential Kanban Condensed (Little's Law section). https://www.thescrummaster.co.uk/wp-content/uploads/2019/09/Essential-Kanban-Condensed-v1.0.0.pdf
