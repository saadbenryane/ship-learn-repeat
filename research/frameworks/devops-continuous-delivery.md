# DevOps and continuous delivery

**Category:** Software delivery · **Era:** 2009 to 2010 · **Evidence strength:** Moderate

*Make releasing boring: automate build, test and deploy so changes can ship any time.*

Back to the [research index](../index.md).

## What it is
Continuous delivery means every change goes through an automated pipeline that can deploy to any environment at any time. DevOps is the wider movement that removes the wall between people who build software and people who run it, so lessons from production flow back fast.

## Origin
Patrick Debois founded the first DevOpsDays conference in 2009. Jez Humble and David Farley published *Continuous Delivery* in 2010.

## Loop shape and cycle length
From commit to production in minutes or hours, many times a day for strong teams.

## Role of human judgment
Humans decide what to build and what to release to whom. Pipelines remove manual drudgery.

## Evidence that it works
See [DORA and Accelerate](dora-accelerate.md).

## Critiques and failure modes
Tooling without culture change. Speed without measurement of user value. [verify]

## How it relates to Ship Learn Repeat
The plumbing that makes a daily ship possible. Ship Learn Repeat assumes this kind of cheap release exists.

## Best real-world or pop culture example
A web team that deploys dozens of times a day and can roll back in minutes.

## Sources
- Humble, J., Farley, D. (2010). *Continuous Delivery*. Addison-Wesley.
- Continuous Deployment, chapter 1 (history of XP, DevOps and CD). https://www.thoughtworks.com/content/dam/thoughtworks/documents/books/continuous_deployment_ch1.pdf
